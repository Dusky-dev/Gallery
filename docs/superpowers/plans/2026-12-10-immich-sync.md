# Immich Sync + JPEG XL Conversion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Chosen folders in this Fossify Gallery fork stay in two-way sync with one Immich album each. In chosen folders, still images are lossy re-encoded to JPEG XL (and the original replaced) before they are ever uploaded.

**Architecture:** All new code lives in `org.fossify.gallery.immich` with its own Room database, so upstream merges stay clean. Work flows through three pieces:
- **Local scanner:** produces events.
- **Pipeline state machine:** hash → server dedupe → convert → verify → upload → album.
- **Remote change source:** polling for API-key logins, the sync stream for session logins. It produces server-side events.

The pieces are wired together by WorkManager workers. Pure logic sits behind small interfaces so it can be unit-tested on the JVM; Android- and JNI-bound pieces are thin and verified on a device.

**Tech Stack:**
- Kotlin, Room (KSP), WorkManager, OkHttp 5 + kotlinx.serialization;
- jxl-coder (`com.awxkee.jxlcoder.JxlCoder`, already on the classpath through `jxl-coder-glide`), `androidx.exifinterface`;
- tests: JUnit4, Robolectric, OkHttp MockWebServer, kotlinx-coroutines-test, work-testing.

**Spec:** `docs/superpowers/specs/2026-12-10-immich-sync-design.md` (approved). Read it alongside this plan; section references (§) point into it.

**Shape:** one plan, four deliverables, each usable on its own: **Spike** (Task 0) → **Part 1: connect and upload** (Tasks 1–10) → **Part 2: JXL conversion** (Tasks 11–14) → **Part 3: two-way sync** (Tasks 15–19). Do not start a part until the previous one is merged and the spike has passed.

## Global Constraints

- **Server version:** minimum Immich **3.4.0**. `GET /server/version` must report `major > 3 || (major == 3 && minor >= 4)`, otherwise the login is refused with a message.
- **Two login modes:**
  - **Session:** `POST /auth/login {email,password}` → `accessToken`, sent as `Authorization: Bearer <token>`. The password is never persisted.
  - **API key:** sent as `x-api-key: <key>`.
  - Both secrets are encrypted with an Android Keystore AES-GCM key.
- **Sync endpoints refuse API keys:** `/sync/stream` and `/sync/ack` work only with a session login ("Sync endpoints cannot be used with API keys"). API-key logins use `PollingChangeSource`.
- **API key permissions** (shown in the settings screen): `server.about`, `asset.read`, `asset.upload`, `asset.delete`, `asset.download`, `album.read`, `album.create`, `albumAsset.create`.
- **Hashes:** SHA1 of the file bytes, sent as hex. That is what `bulk-upload-check` and the `x-immich-checksum` header take.
- **Server deletes:** `DELETE /assets` is sent with `{ids}` only. **Never** send `force: true`.
- **Ordering:** in a Convert folder, a file is only uploaded from state `VERIFIED` or `SKIPPED_CONVERT`. Nothing with `origin = SERVER` is ever converted.
- **Recycle bin:** an original moves to the Gallery recycle bin only after its JXL reached `UPLOADED`. If `config.useRecycleBin` is false, originals stay in place and are listed in the status screen as "awaiting removal".
- **Mass-deletion guard:** a batch that would delete more than **20** items, or more than **10%** of a folder, is paused for confirmation. An unreadable or missing folder pauses that folder and never produces deletes.
- **Conversion defaults:** quality default **90** (slider 50–100), `JxlEffort` default value, `JxlCompressionOption.LOSSY`.
- **Network defaults:** Wi-Fi only ON, charging only OFF.
- **Upstream files this work may touch, and nothing else outside `org.fossify.gallery.immich`:**
  - `app/src/main/AndroidManifest.xml`;
  - `app/build.gradle.kts`, `gradle/libs.versions.toml`;
  - `app/src/main/res/xml/network_security_config.xml` (new);
  - `jobs/NewPhotoFetcher.kt` (one call);
  - `activities/SettingsActivity.kt` + its layout (one entry row);
  - `app/src/main/res/values/strings.xml` (new strings only, prefixed `immich_`).
- **Tests:** JVM tests are named `*Test.kt` under `app/src/test/kotlin/org/fossify/gallery/immich/` and run with `./gradlew :app:testFossDebugUnitTest`, which is what CI runs. Device tests are named `*DeviceTest.kt` under `app/src/androidTest/kotlin/org/fossify/gallery/immich/` and run with `./gradlew :app:connectedFossDebugAndroidTest`. Each task is labelled **[JVM]**, **[Device]** or **[Manual]**.
- **Environment:** this cloud container has no Android SDK, so tasks must be executed on a machine with one (or verified through CI).

## Review Focus

1. **Process killed mid-conversion or mid-upload.** Expected: on restart, a half-written `.jxl.part` is deleted, the item re-enters `CONVERTING` or `UPLOADING`, the original is never lost and no duplicate asset is created. Tests: `PipelineTest.resumesAfterKillInConverting`, `PipelineTest.resumesAfterKillInUploading` (Task 7).
2. **Name collision:** `IMG_1.jpg` and `IMG_1.png`, or an existing `IMG_1.jxl`, in the same folder. Expected: the second becomes `IMG_1_1.jxl` and nothing is overwritten. Test: `JxlFileNamesTest.collisionGetsSuffix` (Task 12).
3. **The app's own recycle-bin moves echoing back as user deletes.** Expected: a file the pipeline moved to the bin after conversion is never sent to Immich trash. Test: `LocalScannerTest.ownBinMoveIsNotUserDelete` (Task 6).
4. **Session expires or token revoked (401) mid-run.** Expected: the run stops cleanly, items keep their state, the account is marked `NEEDS_LOGIN` and the user gets one notification. Test: `PipelineTest.unauthorizedStopsRunAndFlagsLogin` (Task 7).
5. **Low storage while the original, the JXL and the bin copy coexist.** Expected: conversion is skipped for that run when free space is below 3× the original's size; the item stays `HASHED` and nothing is half-written. Test: `PipelineTest.lowStorageDefersConversion` (Task 7).

---

## Task 0: Spike — prove the two unverified assumptions [Manual]

**Purpose:** a throwaway build, not merged. The user runs it on their own phone and their Immich 3.4 server. It answers spec §7.1. Each check has a pass/fail result and a named fallback.

**Files:** a scratch branch `spike/immich-jxl`, with one debug-only activity `SpikeActivity.kt` holding three buttons.

- [ ] **Step 1: EXIF survives.**
  - **Do:** pick a JPEG with GPS, a date and orientation 6. Decode it, then call `JxlCoder.encode(bitmap, exif = <EXIF bytes from ExifInterface>, compressionOption = LOSSY, quality = 90)` and write the `.jxl`. Read it back with `ExifInterface`, and upload it with curl to Immich.
  - **Pass:** the date, GPS and orientation appear both in `ExifInterface` and in Immich's info panel.
  - **Fallback if it fails:** write EXIF into the JXL container (`Exif` box) ourselves after encoding (a new task in Part 2), or, if that is impossible, rely on upload-time `fileCreatedAt` and tell the user that GPS is lost.
- [ ] **Step 2: MediaStore indexes `.jxl`.**
  - **Do:** after `MediaScannerConnection.scanFile`, query `MediaStore.Images` for the file and open Gallery.
  - **Pass:** the file has a row with the correct `DATE_TAKEN` and shows in the folder.
  - **Fallback if it fails:** keep only Gallery's own file scan (it already lists `.jxl` through `MANAGE_EXTERNAL_STORAGE`), and write `DATE_TAKEN` into Gallery's `DateTaken` table from EXIF.
- [ ] **Step 3: what else survives.**
  - **Do:** on the user's Android version, encode an Ultra HDR JPEG, a Display-P3 photo, and a JPEG with XMP (a rating).
  - **Record:** whether the gain map, the colour space and the XMP survive. The results become the wording of the Convert toggle's warning (Task 14).
- [ ] **Step 4: server semantics.**
  - **Do:** with curl against the user's server, call `bulk-upload-check` with an existing checksum, then `DELETE /assets {ids}`, then `POST /search/metadata {"albumIds":[...],"withDeleted":true}`, then `POST /trash/restore/assets`.
  - **Pass:**
    - the dedupe reply is `reject` / `duplicate` with an `assetId`;
    - the deleted asset appears with `isTrashed: true`;
    - the restore works.
  - **Fallback if it fails:** stop and revise spec §6.4–6.5.
- [ ] **Step 5: record and decide.** Paste the results into the spec under a new "§12 Spike results" section and commit. Part 2 starts only if Steps 1–2 pass or their fallbacks are accepted.

---

## Part 1 — connect and upload

### Task 1: Dependencies, test harness, network permissions [JVM]

**Files:**
- Modify: `gradle/libs.versions.toml`, `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`
- Create: `app/src/main/res/xml/network_security_config.xml`
- Test: `app/src/test/kotlin/org/fossify/gallery/immich/HarnessTest.kt`

**Interfaces:**
- Produces: these dependencies on the classpath:
  - runtime: `okhttp` (change `compileOnly` → `implementation`), `kotlinx-serialization-json`, `androidx.work:work-runtime-ktx`, `androidx.exifinterface`;
  - test: `junit:4.13.2`, `robolectric`, `mockwebserver`, `kotlinx-coroutines-test`, `androidx.work:work-testing`, `androidx.room:room-testing`;
  - plugin: Kotlin serialization at the `kotlin` version.

- [ ] **Step 1:** Write `HarnessTest.harnessRuns()`, which asserts `1 + 1 == 2`, plus `HarnessTest.robolectricContext()` (`@RunWith(RobolectricTestRunner::class)`), which asserts `ApplicationProvider.getApplicationContext<Context>().packageName` starts with `org.fossify.gallery`.
- [ ] **Step 2:** Run `./gradlew :app:testFossDebugUnitTest`. Expected: it fails to compile, because the test dependencies are missing.
- [ ] **Step 3:** Add the catalog entries and dependencies; set `testOptions.unitTests.isIncludeAndroidResources = true`.
- [ ] **Step 4: manifest.**
  - add `INTERNET`;
  - **delete** the `ACCESS_NETWORK_STATE` `tools:node="remove"` block and declare that permission normally;
  - add `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_DATA_SYNC`;
  - declare `androidx.work.impl.foreground.SystemForegroundService` with `android:foregroundServiceType="dataSync"` and `tools:node="merge"`;
  - add `android:networkSecurityConfig="@xml/network_security_config"`.
- [ ] **Step 5: network security config:** cleartext permitted and `<certificates src="user"/>` trusted in `base-config`. Spec §6.1 lists LAN and self-signed servers as supported.
- [ ] **Step 6:** Run `./gradlew :app:testFossDebugUnitTest :app:assembleFossDebug`. Expected: PASS, and the build succeeds.
- [ ] **Step 7:** Commit `build: add network, WorkManager and test harness for Immich sync`.

### Task 2: ImmichClient — auth, version, errors [JVM]

**Files:**
- Create: `immich/api/ImmichClient.kt`, `immich/api/Dtos.kt`, `immich/api/ImmichAuth.kt`, `immich/api/ImmichException.kt`
- Test: `immich/api/ImmichClientAuthTest.kt`

**Interfaces:**
- Produces:
  - `sealed interface ImmichAuth { data class Session(val token: String) : ImmichAuth; data class ApiKey(val key: String) : ImmichAuth }`
  - `class ImmichClient(baseUrl: HttpUrl, auth: ImmichAuth?, http: OkHttpClient = defaultHttp())`
  - `suspend fun serverVersion(): ServerVersion` (`data class ServerVersion(major:Int, minor:Int, patch:Int)`, plus `fun isSupported(): Boolean`)
  - `suspend fun login(email: String, password: String): LoginResult` (`accessToken`, `userId`, `userEmail`)
  - `sealed class ImmichException : Exception { object Unauthorized; data class Http(code:Int, body:String); data class Network(cause:IOException) }`
  - All JSON: `Json { ignoreUnknownKeys = true }`.

- [ ] **Step 1: write the tests** (MockWebServer):
  - `sessionSendsBearer`: the request header is `Authorization: Bearer t1`;
  - `apiKeySendsHeader`: the request header is `x-api-key: k1`;
  - `versionBelow34Unsupported`: `{major:3,minor:3,...}` gives `isSupported() == false`, and `3.4.0` gives `true`;
  - `loginParsesToken`: a 201 response yields `accessToken`;
  - `http401MapsToUnauthorized`: a 401 throws `ImmichException.Unauthorized`.
- [ ] **Step 2:** Run `./gradlew :app:testFossDebugUnitTest --tests '*ImmichClientAuthTest'`. Expected: FAIL, because the classes are missing.
- [ ] **Step 3:** Implement. An OkHttp interceptor adds the auth header; timeouts are 30 s connect and 5 min write (for uploads).
- [ ] **Step 4:** Run the same command. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): API client auth and version check`.

### Task 3: ImmichClient — assets, albums, search, trash [JVM]

**Files:**
- Modify: `immich/api/ImmichClient.kt`, `immich/api/Dtos.kt`
- Test: `immich/api/ImmichClientAssetsTest.kt`

**Interfaces:**
- Consumes: `ImmichClient` (Task 2).
- Produces (all `suspend`):
  - `bulkUploadCheck(items: List<Pair<String /*localId*/, String /*sha1 hex*/>>): Map<String, UploadCheck>`, where `UploadCheck(accept: Boolean, existingAssetId: String?, isTrashed: Boolean)` comes from `POST /assets/bulk-upload-check`;
  - `upload(file: File, filename: String, sha1: String, fileCreatedAt: Instant, fileModifiedAt: Instant): UploadResult(assetId: String, duplicate: Boolean)`, a multipart `POST /assets` with fields `assetData`, `fileCreatedAt`, `fileModifiedAt`, `filename` and header `x-immich-checksum: <sha1>`;
  - `listAlbums(): List<AlbumRef(id, name)>`, `createAlbum(name: String): AlbumRef`;
  - `addToAlbum(albumId: String, assetIds: List<String>): Map<String, Boolean>` via `PUT /albums/{id}/assets`; an error of `duplicate` counts as success;
  - `searchAlbumAssets(albumId: String, updatedAfter: Instant?, page: Int, size: Int = 500): SearchPage(items: List<RemoteAsset>, nextPage: Int?)` via `POST /search/metadata {albumIds:[id], withDeleted:true, updatedAfter, page, size}`;
  - `RemoteAsset(id, checksum, originalFileName, fileCreatedAt: Instant, isTrashed: Boolean, type, updatedAt: Instant)`;
  - `getAsset(id): RemoteAsset?`, which returns null on 404;
  - `trash(ids: List<String>)` sends `DELETE /assets {ids}` with **no `force` key**;
  - `restoreFromTrash(ids)` via `POST /trash/restore/assets`;
  - `downloadOriginal(id: String, dest: File)` via `GET /assets/{id}/original`, streamed to `dest`.

- [ ] **Step 1: write the tests:**
  - `bulkCheckMapsRejectDuplicate`: `action: reject, reason: duplicate, assetId: A` gives `accept=false, existingAssetId=A`;
  - `uploadSendsChecksumHeaderAndFields`: the multipart body contains the field names above and the `x-immich-checksum` header;
  - `uploadStatusDuplicate`: `{status:"duplicate"}` gives `duplicate=true`;
  - `trashBodyHasNoForce`: the request JSON has exactly the key `ids`;
  - `searchSendsWithDeletedAndAlbum`: the request JSON contains `withDeleted:true` and `albumIds`, and `nextPage:"2"` parses to `2`;
  - `getAsset404IsNull`;
  - `addToAlbumDuplicateIsSuccess`.
- [ ] **Step 2:** Run `--tests '*ImmichClientAssetsTest'`. Expected: FAIL.
- [ ] **Step 3:** Implement. DTO field names come from the v3.4.0 spec: `AssetBulkUploadCheckResult{action,assetId,id,isTrashed,reason}`, `AssetMediaResponseDto{id,status}`, `SearchResponseDto.assets{items,nextPage}`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): asset, album, search and trash endpoints`.

### Task 4: Account storage (Keystore) [Device + JVM]

**Files:**
- Create: `immich/account/SecretBox.kt`, `immich/account/ImmichAccount.kt`, `immich/account/AccountStore.kt`
- Test: `AccountStoreTest.kt` [JVM, using a fake `SecretBox`], `SecretBoxDeviceTest.kt` [Device]

**Interfaces:**
- Produces:
  - `interface SecretBox { fun seal(plain: ByteArray): ByteArray; fun open(sealed: ByteArray): ByteArray }`, and `KeystoreSecretBox(alias = "immich_secret")` (AES/GCM/NoPadding, IV prepended);
  - `data class ImmichAccount(val serverUrl: String, val auth: ImmichAuth, val userId: String, val needsLogin: Boolean)`;
  - `class AccountStore(prefs: SharedPreferences, box: SecretBox)`, with `fun load(): ImmichAccount?`, `fun save(a: ImmichAccount)`, `fun markNeedsLogin()` and `fun clear()`;
  - `fun ImmichAccount.client(): ImmichClient`.

- [ ] **Step 1: write the tests:**
  - `AccountStoreTest.roundTripSession`;
  - `roundTripApiKey`;
  - `secretNotStoredInPlaintext`: the raw prefs strings do not contain the token;
  - `markNeedsLoginPersists`;
  - `SecretBoxDeviceTest.sealOpenRoundTrip`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The prefs file is `immich_account`, separate from Gallery's `Config`.
- [ ] **Step 4:** Run the JVM tests and `./gradlew :app:connectedFossDebugAndroidTest --tests '*SecretBoxDeviceTest'`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): encrypted account storage`.

### Task 5: Immich database (separate Room DB) [JVM]

**Files:**
- Create: `immich/db/ImmichDatabase.kt`, `immich/db/SyncFolder.kt`, `immich/db/SyncItem.kt`, `immich/db/SyncState.kt`, `immich/db/SyncDao.kt`
- Test: `immich/db/SyncDaoTest.kt` (Robolectric, in-memory database)

**Interfaces:**
- Produces:
  - `ImmichDatabase` (name `immich.db`, version 1, schema exported to `app/schemas`). It must **not** touch `GalleryDatabase`.
  - `@Entity SyncFolder(@PrimaryKey path: String, albumId: String?, sync: Boolean, convert: Boolean, quality: Int = 90, paused: Boolean = false, pauseReason: String? = null, lastScan: Long = 0)`
  - `@Entity SyncItem(@PrimaryKey(autoGenerate) id: Long, localPath: String /*unique index*/, folderPath: String, origin: Origin, originalSha1: String?, convertedSha1: String?, convertedPath: String?, remoteAssetId: String? /*index*/, size: Long, mtime: Long, state: SyncState, attempts: Int = 0, lastError: String? = null, updatedAt: Long)`
  - `enum Origin { PHONE, SERVER }`
  - `enum SyncState { DISCOVERED, HASHED, LINKED, UPLOAD_AS_IS, SKIPPED_CONVERT, CONVERTING, VERIFIED, CONVERT_FAILED, HELD, UPLOADING, UPLOADED, IN_ALBUM, DONE, ORIGINAL_BINNED, TRASHED_REMOTE, TRASHED_LOCAL }`
  - `@Entity RemoteCursor(albumId: String @PrimaryKey, updatedAfter: Long)`, used by polling.
  - `SyncDao`:
    - `suspend` functions `upsertFolder`, `folders()`, `itemsInFolder(path)`, `itemByPath(path)`, `itemsBySha1(sha1)` (matches original or converted), `itemByRemoteId(id)`, `itemsInState(vararg s)`, `update(item)`, `insert(item): Long`;
    - `cursor(albumId)` and `setCursor(c)`.

- [ ] **Step 1: write the tests:**
  - `insertAndFindByPath`;
  - `sha1MatchesOriginalOrConverted`;
  - `itemsInStateFilters`;
  - `uniqueLocalPathRejectsDuplicate`;
  - `cursorRoundTrip`.
- [ ] **Step 2:** Run `--tests '*SyncDaoTest'`. Expected: FAIL.
- [ ] **Step 3:** Implement. Add `ksp { arg("room.schemaLocation", "$projectDir/schemas") }` only if the project doesn't already set it.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): sync database`.

### Task 6: Local scanner [JVM]

**Files:**
- Create: `immich/local/LocalScanner.kt`, `immich/local/LocalFile.kt`, `immich/local/LocalEvent.kt`, `immich/local/FileSystemPort.kt`
- Test: `immich/local/LocalScannerTest.kt`

**Interfaces:**
- Consumes: `SyncDao`, `SyncFolder`, `SyncItem` (Task 5).
- Produces:
  - `data class LocalFile(path: String, size: Long, mtime: Long, isDir: Boolean = false)`;
  - `interface FileSystemPort`, with `fun list(folder: String): List<LocalFile>?` (**null means unreadable or missing**), `fun sha1(path: String): String`, `fun existsInRecycleBin(path: String): Boolean`, `fun freeBytes(path: String): Long`;
  - `sealed interface LocalEvent`, with these cases:
    - `New(file)`;
    - `Changed(item, file)`;
    - `Moved(item, newPath)`;
    - `Copied(item, file)`;
    - `UserTrashed(item)`: the file is gone and is in the recycle bin;
    - `UserDeleted(item)`: the file is gone and is not in the bin;
    - `Restored(item)`: a `TRASHED_LOCAL` item reappeared at its path;
    - `FolderUnavailable(folder)`;
    - `NeedsConfirmation(folder, deletes: List<LocalEvent>)`.
  - `class LocalScanner(dao: SyncDao, fs: FileSystemPort)`, with `suspend fun scan(folder: SyncFolder): List<LocalEvent>`.
  - Scan rules, in order. An item's **tracked path** is `convertedPath ?: localPath`. A listed file that equals an item's `localPath` or `convertedPath` is known, so the pipeline's own `.jxl` output never becomes `New`.
    1. `list == null` → only `FolderUnavailable`.
    2. A file in the listing that matches no item's `localPath` or `convertedPath` → hash it. If an existing item with that hash has a missing path, emit `Moved`. If an existing item's path still exists, emit `Copied`. Otherwise emit `New`.
    3. A DB item whose **tracked path** is missing from the listing:
       - a missing original of an item that has a `convertedPath` is never a delete, because the pipeline moved it; only a missing `convertedPath` counts;
       - skip items in `HELD` or `CONVERTING`;
       - otherwise emit `UserTrashed` or `UserDeleted`, depending on `existsInRecycleBin`.
    4. If the delete events number more than 20, or more than 10% of the folder's items, return a single `NeedsConfirmation`.
    5. Ignore `*.jxl.part` files and dotfiles.

- [ ] **Step 1: write the tests** (with a `FakeFileSystem`):
  - `unreadableFolderYieldsOnlyUnavailable`;
  - `newFileYieldsNew`;
  - `renameYieldsMovedNotDelete`;
  - `copyYieldsCopied`;
  - `missingInBinIsUserTrashed`;
  - `missingNotInBinIsUserDeleted`;
  - `ownBinMoveIsNotUserDelete` (Review Focus 3);
  - `ownJxlOutputIsNotNew`;
  - `deletingConvertedJxlIsUserTrashed`;
  - `twentyOneDeletesNeedConfirmation`;
  - `tenPercentDeletesNeedConfirmation`;
  - `partFilesIgnored`;
  - `reappearedTrashedItemIsRestored`.
- [ ] **Step 2:** Run `--tests '*LocalScannerTest'`. Expected: FAIL.
- [ ] **Step 3:** Implement, plus `AndroidFileSystem : FileSystemPort`:
  - `java.io.File` listing, non-recursive (one folder = one album);
  - streaming SHA1 with a 64 KiB buffer;
  - `existsInRecycleBin` = `File(context.recycleBinPath, path).exists()`, using `org.fossify.commons.extensions.recycleBinPath`;
  - `freeBytes` = `StatFs`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): local folder scanner with move/copy/delete detection and guards`.

### Task 7: Pipeline state machine [JVM]

**Files:**
- Create: `immich/pipeline/Pipeline.kt`, `immich/pipeline/Ports.kt`
- Test: `immich/pipeline/PipelineTest.kt`

**Interfaces:**
- Consumes: `SyncDao` (5), `ImmichClient` methods (3) through a port, `FileSystemPort` (6), `AccountStore.markNeedsLogin` (4).
- Produces:
  - `interface RemotePort`: `bulkUploadCheck`, `upload`, `addToAlbum`, `trash`, `restoreFromTrash`, with the same signatures as Task 3 (`ImmichClient` implements it).
  - `interface ConvertPort`:
    - `fun convertibility(path: String): Convertibility`, where `sealed Convertibility { object Convertible; data class Skip(reason: String) }`;
    - `suspend fun convert(src: String, quality: Int): ConvertResult`, where `sealed ConvertResult { data class Ok(jxlPath: String, sha1: String); object NotSmaller; data class Failed(reason: String) }`. The result is already verified (Task 13).
    - **Part 1 ships with `NoConvert : ConvertPort`, which always returns `Skip("conversion disabled")`.**
  - `interface LocalTrashPort { fun moveToBin(path: String): Boolean }`, implemented in Task 14; Part 1 uses a no-op.
  - `class Pipeline(dao, remote: RemotePort, convert: ConvertPort, fs: FileSystemPort, bin: LocalTrashPort, onUnauthorized: () -> Unit)`, with:
    - `suspend fun handle(event: LocalEvent, folder: SyncFolder)`, which creates or updates items;
    - `suspend fun advance(item: SyncItem, folder: SyncFolder): SyncItem`, which moves an item one step;
    - `suspend fun runFolder(folder: SyncFolder)`, which advances every non-terminal item until each is `DONE`, `HELD` or blocked.
  - **Transitions:** spec §6.2, plus:
    - from `HASHED`: if `freeBytes < 3 × size`, stay in `HASHED` (Review Focus 5);
    - `CONVERTING` on resume: delete any stale `<convertedPath>.part`, then convert again;
    - `UPLOADING` on resume: call `bulkUploadCheck` on the sha1 being uploaded. A `reject`/`duplicate` result adopts `existingAssetId` and moves to `UPLOADED`;
    - `UPLOADED` → `IN_ALBUM` (`addToAlbum(folder.albumId)`) → if `convertedPath != null`, `bin.moveToBin(original)`, then `ORIGINAL_BINNED`; otherwise `DONE`. `ORIGINAL_BINNED` is terminal, like `DONE`;
    - `Moved` updates `localPath` only. `Copied` creates an item for the new path with the same `remoteAssetId`, state `IN_ALBUM`, and adds it to this folder's album;
    - `UserTrashed` / `UserDeleted` with a `remoteAssetId` → `remote.trash`, then `TRASHED_LOCAL`. `Restored` → `restoreFromTrash`, then `DONE`;
    - `ImmichException.Unauthorized` anywhere → call `onUnauthorized()` and stop the run without changing the item's state (Review Focus 4);
    - other exceptions → `attempts++` and `lastError` set; after 5 attempts the item goes to `HELD`.

- [ ] **Step 1: write the tests** (fakes for every port; assert the call log and the final states):
  - `serverAlreadyHasSha1Links`: `reject`/`duplicate` → `LINKED` → `IN_ALBUM` → `DONE`, with no upload;
  - `syncOnlyFolderUploadsAsIs`;
  - `convertFolderNeverUploadsBeforeVerified`: the convert fake suspends; assert no upload call happens while the item is in `CONVERTING`;
  - `convertFailedIsHeldAndNeverUploaded`;
  - `notSmallerUploadsOriginal`;
  - `skippedConvertUploadsOriginal`;
  - `originalBinnedOnlyAfterUploaded`;
  - `serverOriginItemNeverConverted`;
  - `resumesAfterKillInConverting`;
  - `resumesAfterKillInUploading`;
  - `unauthorizedStopsRunAndFlagsLogin`;
  - `lowStorageDefersConversion`;
  - `copiedLinksExistingAssetToSecondAlbum`;
  - `userTrashedSendsTrashWithoutForce`;
  - `fiveFailuresHold`.
- [ ] **Step 2:** Run `--tests '*PipelineTest'`. Expected: FAIL.
- [ ] **Step 3:** Implement `advance` as a single `when (item.state)`. Persist after each transition, so a kill leaves the state durable.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): sync pipeline state machine`.

### Task 8: Album linking [JVM]

**Files:**
- Create: `immich/pipeline/AlbumLinker.kt`
- Test: `AlbumLinkerTest.kt`

**Interfaces:**
- Consumes: `listAlbums`, `createAlbum` (3); `SyncDao.upsertFolder` (5).
- Produces: `suspend fun AlbumLinker.ensureAlbum(folder: SyncFolder): SyncFolder`. It keeps an existing `albumId` if the album still exists; otherwise it creates an album named after the folder's last path segment and stores its **id**. It never matches on name alone, because two folders can share a name (spec §3).

- [ ] **Step 1: write the tests:**
  - `createsAlbumWhenNone`;
  - `keepsExistingAlbumId`;
  - `recreatesWhenAlbumDeletedOnServer`;
  - `twoFoldersSameNameGetTwoAlbums`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `ensureAlbum`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): one album per synced folder`.

### Task 9: Workers and triggers [JVM]

**Files:**
- Create: `immich/work/SyncWorker.kt`, `immich/work/SyncScheduler.kt`, `immich/ImmichGraph.kt` (a hand-wired service locator: db, account, client, pipeline)
- Modify: `jobs/NewPhotoFetcher.kt` (one line: `SyncScheduler.onMediaChanged(context)` after the existing work in `onStartJob`)
- Test: `immich/work/SyncSchedulerTest.kt` (work-testing)

**Interfaces:**
- Consumes: `LocalScanner` (6), `Pipeline` (7), `AlbumLinker` (8), `AccountStore` (4).
- Produces:
  - `object SyncScheduler`, with:
    - `fun onMediaChanged(ctx)`: a unique one-time work item `immich_sync`, `ExistingWorkPolicy.KEEP`, 30 s initial delay as a debounce;
    - `fun schedulePeriodic(ctx)`: unique periodic work `immich_periodic`, every 6 h;
    - `fun syncNow(ctx)`;
    - `fun cancelAll(ctx)`.
  - Constraints from settings: `NetworkType.UNMETERED` when Wi-Fi only is on, otherwise `CONNECTED`; `setRequiresCharging` when charging only is on.
  - `SyncWorker : CoroutineWorker`:
    - no account, or `needsLogin` → `Result.success()` with no work;
    - otherwise it runs `setForeground(ForegroundInfo(id, notification, FOREGROUND_SERVICE_TYPE_DATA_SYNC))`;
    - then for each folder with `sync && !paused`: `ensureAlbum` → `scan` → `handle` each event → `runFolder`;
    - `NeedsConfirmation` / `FolderUnavailable` → set `folder.paused = true` and `pauseReason`, and post one notification.

- [ ] **Step 1: write the tests:**
  - `wifiOnlyUsesUnmetered`;
  - `chargingFlagApplied`;
  - `mediaChangeIsUniqueKeep`;
  - `workerNoAccountSucceedsNoop`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement the scheduler and the worker.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): background sync worker and triggers`.

### Task 10: Settings and status UI [Manual]

**Files:**
- Create:
  - `immich/ui/ImmichSettingsActivity.kt` and its layout;
  - `immich/ui/ImmichFoldersAdapter.kt`;
  - `immich/ui/ImmichStatusActivity.kt`;
  - `immich/ui/LoginDialog.kt`.
- Modify:
  - `activities/SettingsActivity.kt` and `activity_settings.xml`: one "Immich sync" row that opens `ImmichSettingsActivity`;
  - `strings.xml` (`immich_*`);
  - the manifest (declare the activities).

**Interfaces:**
- Consumes: Tasks 2–9.
- **The settings screen** (follow the existing settings rows' look and Fossify commons dialogs):
  - **Server URL.**
  - **Login mode** radio:
    - **Email & password:** opens `LoginDialog` → `login()`. The password is never stored.
    - **API key:** a field, plus the required-permission list from Global Constraints.
  - **Test connection** → `serverVersion().isSupported()`. Below 3.4 it shows "Immich 3.4 or newer is required".
  - **Folders:** a list from `PickDirectoryDialog` with toggles *Sync* and *Convert to JXL*. The Convert toggle stays hidden until Part 2.
  - **Conditions:** Wi-Fi only and charging only.
  - A **static warning** that the official Immich app must not back up these folders.
  - A **link to the status screen**.
- **The status screen:**
  - counts per `SyncState` per folder;
  - the list of `HELD` items with `lastError` and buttons **Retry** (reset to `HASHED`, `attempts = 0`) and **Upload as-is** (→ `SKIPPED_CONVERT`);
  - paused folders with their reason and buttons **Confirm** / **Resume**;
  - **Sync now**.

- [ ] **Step 1:** Implement the screens.
- [ ] **Step 2:** Run `./gradlew :app:assembleFossDebug :app:testFossDebugUnitTest`. Expected: PASS.
- [ ] **Step 3: manual check** against an Immich 3.4 server, once with each login mode: add a folder, take a photo, and within about a minute it appears in an album with the folder's name. Run it a second time: no duplicate appears.
- [ ] **Step 4:** Commit `feat(immich): settings and status screens`. **Part 1 is complete:** open a PR.

---

## Part 2 — JPEG XL conversion

### Task 11: Convertibility policy [JVM]

**Files:**
- Create: `immich/convert/ConvertibilityPolicy.kt`
- Test: `ConvertibilityPolicyTest.kt`, with byte fixtures under `app/src/test/resources/immich/`

**Interfaces:**
- Produces: `class ConvertibilityPolicy(sdkInt: Int, minBytes: Long = 50 * 1024)`, with `fun check(path: String, header: ByteArray /*first 64 KiB*/, size: Long, isAnimated: Boolean, hasGainmap: Boolean): Convertibility`.
- **Convertible:** JPEG, PNG, static WebP, HEIC/HEIF (only when `sdkInt >= 28`), AVIF.
- **Skip with these reasons:**
  - `video`;
  - `gif`;
  - `animated`;
  - `raw` (dng, cr2, nef, arw, raf, orf, rw2);
  - `svg`;
  - `already-jxl`;
  - `motion-photo`: XMP contains `GCamera:MotionPhoto="1"`, `GCamera:MicroVideo="1"` or `Camera:MotionPhoto`;
  - `hdr-below-14`: `hasGainmap && sdkInt < 34`;
  - `heic-below-28`;
  - `too-small`;
  - `unknown`.

- [ ] **Step 1: write the tests:** one test per reason above, plus `plainJpegConvertible`, `pngConvertible` and `heicOn28Convertible`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `check`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): conversion eligibility rules`.

### Task 12: JXL converter [Device + JVM]

**Files:**
- Create: `immich/convert/JxlConverter.kt`, `immich/convert/JxlFileNames.kt`, `immich/convert/ExifCarrier.kt`
- Test: `JxlFileNamesTest.kt` [JVM], `ExifCarrierTest.kt` [JVM, Robolectric], `JxlConverterDeviceTest.kt` [Device]

**Interfaces:**
- Produces:
  - `fun jxlTargetPath(src: String, exists: (String) -> Boolean): String`, which gives `a.jpg` → `a.jxl`, then `a_1.jxl`, `a_2.jxl`, and so on;
  - `ExifCarrier`:
    - `fun read(src: String): ByteArray?`: the EXIF block, with orientation forced to 1;
    - `fun orientationDegrees(src): Int`;
    - `fun dateTaken(src): Instant?`.
  - `class JxlConverter(policy: ConvertibilityPolicy, verifier: ConversionVerifier /*Task 13*/) : ConvertPort`. `convert` does the following:
    1. decode with `ImageDecoder` (API 28+) or `BitmapFactory`, capped at 100 MP (otherwise `Failed("too-large")`);
    2. apply the orientation to the pixels;
    3. call `JxlCoder.encode(bitmap, ByteBuffer.wrap(exif), JxlCompressionOption.LOSSY, quality = folder.quality)`;
    4. write `<target>.part`, then run the verifier; on success, rename it to `<target>` and set its mtime to the original's;
    5. `MediaScannerConnection.scanFile`.
  - Catch `OutOfMemoryError` and return `Failed("oom")`.

- [ ] **Step 1: write the tests:**
  - `JxlFileNamesTest.collisionGetsSuffix` (Review Focus 2);
  - `existingJxlNotOverwritten`;
  - `ExifCarrierTest.orientationResetToOne`;
  - `JxlConverterDeviceTest`:
    - `rotatedJpegProducesUprightJxl`;
    - `gpsAndDatePreserved` (its expected values depend on the spike's Step 1 outcome);
    - `partFileRemovedOnFailure`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement the converter, file naming and EXIF carrier.
- [ ] **Step 4:** Run the JVM tests and `connectedFossDebugAndroidTest --tests '*JxlConverterDeviceTest'`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): JPEG XL converter`.

### Task 13: Conversion verifier [Device + JVM]

**Files:**
- Create: `immich/convert/ConversionVerifier.kt`
- Test: `ConversionVerifierTest.kt` [JVM, with a fake decoder], `ConversionVerifierDeviceTest.kt`

**Interfaces:**
- Produces:
  - `class ConversionVerifier(decode: (File) -> Size?, readExif: (File) -> ExifSummary?)`;
  - `fun verify(original: File, jxl: File, expected: Size, origExif: ExifSummary?): VerifyResult`, where `ExifSummary(dateTaken: Instant?, lat: Double?, lon: Double?, orientation: Int)`.
  - `sealed VerifyResult { object Ok; object NotSmaller; data class Failed(reason) }`.
  - **Checks, in order:**
    1. the file decodes;
    2. its size matches `expected` (after rotation);
    3. `jxl.length() < original.length()`, otherwise `NotSmaller`;
    4. if `origExif.dateTaken != null`, the read-back date is equal; if the GPS is non-null, it matches within 1e-5; the orientation is 1.

- [ ] **Step 1: write the tests:**
  - `undecodableFails`;
  - `dimensionMismatchFails`;
  - `largerIsNotSmaller`;
  - `missingDateFails`;
  - `gpsDriftFails`;
  - `allGoodOk`;
  - device: `realJxlVerifies`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `verify`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): verify converted files before upload`.

### Task 14: Replace originals, backlog confirmation, Convert toggle [JVM + Manual]

**Files:**
- Create: `immich/local/RecycleBinMover.kt` (`LocalTrashPort`)
- Modify:
  - `immich/ImmichGraph.kt`: swap `NoConvert` for `JxlConverter`;
  - `immich/ui/ImmichSettingsActivity.kt`: show the Convert toggle, the quality slider and the warning text;
  - `strings.xml`.
- Test: `RecycleBinMoverTest.kt` (Robolectric, temp directories)

**Interfaces:**
- Produces: `class RecycleBinMover(ctx: Context) : LocalTrashPort`. It mirrors `Activity.movePathsInRecycleBin`'s non-OTG branch without an Activity or toasts:
  - copy to `File(ctx.recycleBinPath, path)` and keep the mtime;
  - `ctx.mediaDB.updateDeleted("$RECYCLE_BIN$path", now, path)`;
  - delete the source, then call `MediaScannerConnection.scanFile`;
  - return false and leave the source untouched if any step fails.
  - If `config.useRecycleBin` is false, it does nothing and returns false; the item stays `IN_ALBUM` with `lastError = "awaiting removal"` (Global Constraints).
- **Backlog dialog:** turning Convert on counts that folder's `PHONE` items that are not on the server (`remoteAssetId == null`) and are convertible, and shows "N photos will be re-encoded to JPEG XL and the originals moved to the recycle bin" with **Convert** / **Cancel**.
- **Warning text:** "Lossy conversion — originals are replaced." Add the lost-metadata list from the spike's Step 3.

- [ ] **Step 1: write the tests:**
  - `movesAndDeletesSource`;
  - `copyFailureKeepsSource`;
  - `recycleBinOffDoesNothing`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement the mover, the backlog dialog and the toggle.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5: manual check.** Use a folder holding a rotated JPEG with GPS, a motion photo and an animated WebP.
  - **The JPEG:** becomes an upright `.jxl` in Immich, with its date and location. The original is in the recycle bin.
  - **The motion photo and the WebP:** uploaded unchanged.
  - **Re-run:** no re-conversion and no duplicates.
- [ ] **Step 6:** Commit `feat(immich): replace originals after verified JXL upload`. **Part 2 is complete:** open a PR.

---

## Part 3 — two-way sync

### Task 15: Remote change source interface + polling [JVM]

**Files:**
- Create: `immich/remote/RemoteChangeSource.kt`, `immich/remote/RemoteEvent.kt`, `immich/remote/PollingChangeSource.kt`
- Test: `PollingChangeSourceTest.kt`

**Interfaces:**
- Consumes: `searchAlbumAssets` (3), `SyncDao.cursor` / `setCursor` (5).
- Produces:
  - `sealed interface RemoteEvent { val assetId: String }`, with these cases:
    - `Added(asset: RemoteAsset, albumId)`;
    - `Trashed(assetId)`;
    - `Restored(assetId)`;
    - `Deleted(assetId)`, for permanent deletion.
    - Album removal produces **no event** (spec §3).
  - `interface RemoteChangeSource { suspend fun pull(albumIds: Set<String>): List<RemoteEvent>; suspend fun commit() }`
  - `PollingChangeSource(client, dao, now: () -> Instant)`:
    - for each album, page through `searchAlbumAssets(albumId, updatedAfter = cursor - 60 s overlap)`;
    - an asset that is `isTrashed` and is known with state ≠ `TRASHED_REMOTE` → `Trashed`;
    - an asset that is not trashed and is known as `TRASHED_REMOTE` → `Restored`;
    - an asset that is not trashed and is unknown → `Added`;
    - `commit()` stores `cursor = max(updatedAt)`, only after the events have been applied.
  - Permanent deletes are not visible to polling. They need no action, because the local copy already went to the bin at trash time.

- [ ] **Step 1: write the tests:**
  - `unknownAssetIsAdded`;
  - `trashedKnownIsTrashed`;
  - `untrashedIsRestored`;
  - `pagesUntilNoNextPage`;
  - `cursorOnlyAdvancesOnCommit`;
  - `overlapDoesNotDuplicateEvents` (the same asset in two runs gives one `Added`).
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `PollingChangeSource`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): polling remote change source`.

### Task 16: Stream change source (session logins) [JVM]

**Files:**
- Create: `immich/remote/StreamChangeSource.kt`, `immich/api/SyncStream.kt`
- Modify: `ImmichClient.kt`: add `syncStream(types: List<String>, reset: Boolean): Sequence<SyncLine>` (JSON Lines from `POST /sync/stream`) and `syncAck(acks: List<String>)` (`POST /sync/ack`).
- Test: `StreamChangeSourceTest.kt`, with JSONL fixtures in `app/src/test/resources/immich/stream/`

**Interfaces:**
- Produces: `StreamChangeSource(client, dao) : RemoteChangeSource`.
  - It requests the types `AlbumsV2`, `AlbumToAssetsV1`, `AssetsV2`.
  - It keeps an in-memory map album → asset ids from `AlbumToAssetV1`, persisted in a new `RemoteMembership(albumId, assetId)` table (a migration from version 1 to 2, plus a migration test).
  - Event mapping, for assets in a linked album or a known `remoteAssetId`:
    - an `AssetV2` with `deletedAt != null` → `Trashed`;
    - `deletedAt == null` while known as `TRASHED_REMOTE` → `Restored`;
    - an unknown asset in a linked album → `Added`;
    - `AssetDeleteV1` → `Deleted`;
    - `AlbumToAssetDeleteV1` → membership removed, no event;
    - `SyncResetV1` / `PendingResetV1` → clear the membership and re-stream with `reset=true`, **emitting no `Trashed` or `Deleted` events**.
  - `commit()` acks every line's `ack`.
- If `Unauthorized` occurs while the account uses an API key (a misconfiguration), fall back to `PollingChangeSource`.

- [ ] **Step 1: write the tests:**
  - `deletedAtMeansTrashed`;
  - `assetDeleteMeansDeleted`;
  - `albumRemovalNoEvent`;
  - `unlinkedAlbumIgnored`;
  - `resetEmitsNoDeletes`;
  - `acksSentOnlyOnCommit`;
  - `migration1To2`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement. Because the payload schema can drift between server versions, parse every field leniently and skip any line type that isn't recognised.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): sync-stream remote change source`.

### Task 17: Apply remote events [JVM]

**Files:**
- Create: `immich/remote/RemoteApplier.kt`
- Test: `RemoteApplierTest.kt`

**Interfaces:**
- Consumes: `RemoteEvent` (15), `SyncDao`, `downloadOriginal` (3), `LocalTrashPort` (14), `FileSystemPort` (6).
- Produces: `class RemoteApplier(...)`, with `suspend fun apply(events: List<RemoteEvent>, folders: List<SyncFolder>): ApplyOutcome(paused: List<SyncFolder>)`.
- **Event handling:**
  - **`Added`:**
    - if an item with the same checksum exists, link its `remoteAssetId` and stop;
    - otherwise download to `<folder>/<originalFileName>`, using a `_n` suffix on collision, set the mtime to `fileCreatedAt`, scan it, and insert an item with `origin = SERVER`, state `DONE`.
  - **`Trashed`:** `bin.moveToBin(localPath)` → `TRASHED_REMOTE`. If the bin is off, put the item in the status screen's review list (`HELD`, `lastError = "trashed on server"`).
  - **`Restored`:** restore from the bin using the existing restore logic, adapted to a Context the same way as Task 14 → `DONE`.
  - **`Deleted`:** if the item is still local, treat it like `Trashed`; otherwise drop the row.
  - **Guard:** if more than 20 `Trashed`/`Deleted` events, or more than 10% of a folder, apply nothing for that folder and pause it.
- **The own-echo rule:** after `Trashed` moves a file to the bin, the next local scan must not send `UserTrashed`. Items in `TRASHED_REMOTE` are skipped by the scanner; add that skip to Task 6's rule 3 and a test there, `remoteTrashedIsNotUserDelete`.

- [ ] **Step 1: write the tests:**
  - `addedDownloadsAsServerOrigin`;
  - `addedWithKnownChecksumOnlyLinks`;
  - `downloadNameCollisionSuffixed`;
  - `trashedMovesToBin`;
  - `trashedWithBinOffHolds`;
  - `restoredRestores`;
  - `massTrashPausesFolder`;
  - plus `LocalScannerTest.remoteTrashedIsNotUserDelete`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `apply` and the scanner skip.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit `feat(immich): apply server changes locally`.

### Task 18: Wire two-way sync into the worker [JVM + Manual]

**Files:**
- Modify: `immich/work/SyncWorker.kt`, `immich/ImmichGraph.kt`
- Test: `SyncWorkerTest.kt`

**Interfaces:**
- Consumes: Tasks 9, 15–17.
- Run order for each worker run:
  1. **remote first:** `source.pull(linkedAlbumIds)` → `applier.apply` → `source.commit()`;
  2. then the local scan and pipeline (Task 9).
  - The source is chosen by `account.auth`: a `Session` uses `StreamChangeSource`, an `ApiKey` uses `PollingChangeSource`.
  - A thrown `Unauthorized` → `markNeedsLogin()`, one notification "Log in to Immich again", and `Result.success()`, so the run isn't retried endlessly.

- [ ] **Step 1: write the tests:**
  - `sessionUsesStream`;
  - `apiKeyUsesPolling`;
  - `remoteAppliedBeforeLocalScan`;
  - `commitNotCalledWhenApplyThrows`;
  - `unauthorizedFlagsLoginOnce`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement the run order and source selection.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5: manual check**, with both login modes:
  - add a photo to the album in Immich's web UI → it appears in the folder and is **not** converted;
  - trash it in Immich → it is in Gallery's recycle bin;
  - restore it in Immich → it is back;
  - delete a photo in Gallery → it is in Immich's trash;
  - remove a photo from the album in Immich → the phone is unchanged.
- [ ] **Step 6:** Commit `feat(immich): two-way sync`.

### Task 19: Finish — docs and final review [Manual]

- [ ] **Step 1:** Add an "Immich sync (fork feature)" section to `README.md`. It covers:
  - the minimum server version (3.4.0);
  - the two login modes and the API-key permissions;
  - the warnings that conversion is lossy and that the Immich app must not back up these folders.
- [ ] **Step 2:** Run `./gradlew :app:testFossDebugUnitTest :app:detekt :app:lintFossDebug`. Expected: PASS. Update the detekt and lint baselines **only** for pre-existing upstream issues.
- [ ] **Step 3:** Commit `docs: Immich sync usage`. **Part 3 is complete:** open a PR.
