# Immich sync + JPEG XL conversion for Fossify Gallery (fork) — design

Status: approved · 2026-12-10

## 1. Intent

Turn this Fossify Gallery fork into a client for the user's own Immich server:

- **Sync:** chosen folders on the phone stay in two-way sync with one Immich album each.
- **Convert:** in chosen folders (a separate set), still images are re-encoded to JPEG XL **before** they are ever uploaded. The JXL file replaces the original on the phone.

The point is to keep only space-efficient JXL copies, on both the phone and the server, for the folders the user picks, while Fossify stays the gallery they use every day.

## 2. Goals / non-goals / anti-goals

**Goals**
- **Per-folder choices:** "sync with Immich" and "convert to JXL" are two independent per-folder toggles.
- **Ordering guarantee:** a file in a folder that is both converted and synced is **never** uploaded in its original format.
- **Two-way sync** between each folder and its linked Immich album:
  - photos added on either side appear on the other;
  - trash propagates both ways and stays recoverable.
- **Works in the background,** with Wi-Fi and charging constraints the user can set.

**Non-goals (for now)**
- **Edits:** syncing favorites, descriptions, faces or edits.
- **Videos:** videos in synced folders are uploaded and downloaded but never converted.
- **Albums outside the chosen folders:** whole-library backup, shared albums, partner assets.
- **Upstream:** contributing this to Fossify, which is offline by design. This stays fork-only.

**Anti-goals (a failure even if it "works")**
- **Data loss:** a converted original is deleted before its JXL has been verified and confirmed uploaded.
- **Silent metadata loss:** losing capture date, GPS or orientation during conversion without noticing.
- **Mass deletion:** a missing folder, a revoked permission, an unmounted SD card or a server reset is read as "everything was deleted" and propagated.
- **Duplicates:** the same photo ends up in Immich twice, once as the original and once as JXL.
- **Conversion loops:** the app re-converts its own JXL output, or converts files it downloaded from Immich.

## 3. Decisions made with the user

| Topic | Decision |
|---|---|
| Sync direction | Two-way |
| Folder ↔ server mapping | One Immich album per synced folder. The album is auto-created; its id is stored per folder (two folders may share a name) |
| Original after conversion | Replaced by the JXL file on the phone |
| Target format | JPEG XL |
| Conversion mode | **Lossy re-encode of all still images** (JPEG, PNG, WebP, HEIC, AVIF) at a configurable quality, default 90 |
| What gets converted | Only files that **originate on the phone** and are not yet on the server. Anything downloaded from Immich is never converted |
| Deletes | Trash both ways: phone delete → Immich trash; Immich trash → Gallery recycle bin. Replacing an original after conversion is **not** a delete |
| Removal from an Immich album | Does not touch the phone; only trash or delete propagates |
| Server version | Immich ≥ 3.4.0 (JXL support). Checked on login; older servers are refused with a message |
| Server login | Both: session login (change feed) **or** API key (album polling); see §11 |

## 4. Approaches considered

1. **Change feed** (used with session login, §11). Server changes come from `POST /sync/stream` + `/sync/ack`, filtered locally to the linked albums. **These endpoints require a login session; in v3.4.0 they refuse API keys** (`sync.service.ts`: "Sync endpoints cannot be used with API keys"). Phone changes come from the existing MediaStore content trigger plus a periodic rescan of the chosen folders.
   - *For:* incremental. It reports **trash** (an `AssetsV2` upsert with `deletedAt` set), **permanent delete** (`AssetDeleteV1`) and **album removal** (`AlbumToAssetDeleteV1`) as different events, which the delete rules need. That trash arrives as `deletedAt` is read from the schema and still has to be confirmed on a live server.
   - *Against:* the feed is account-wide, so the client filters it, and its schema varies with the server version.
2. **Polling album contents** diffed against a local table. In v3.4.0 `AlbumResponseDto` no longer contains its assets, so polling uses `POST /search/metadata {albumIds:[id], withDeleted:true, updatedAfter}`, which returns `isTrashed` and `checksum` per asset and makes the polling incremental.
   - *For:* simple.
   - *Against:* an asset that disappears could be trashed or merely removed from the album, so every disappearance needs an extra lookup. It rescans everything on every run. This approach works with a plain API key. A trashed asset can be told apart from an album removal with `GET /assets/{id}` (`isTrashed` / `deletedAt`, or 404 if gone). Used with API-key login (§11), and as the fallback if the feed proves unreliable.
3. **Gallery converts, the official Immich app uploads.**
   - *Rejected:* nothing guarantees conversion finishes before upload, there is no two-way sync, and it needs two apps.

Conversion mode: the user chose **lossy re-encode, all formats** over lossless JPEG-only transcoding (about 20% smaller, reversible) and a hybrid. Section 6 lists the safeguards this choice requires.

## 5. Facts established during design

- **App today:**
  - No `INTERNET` permission. `ACCESS_NETWORK_STATE` is explicitly removed (`tools:node="remove"`). okhttp is `compileOnly` and excluded elsewhere (`app/build.gradle.kts:199-201`).
  - Networking needs three changes: the permission, keeping the network-state permission, and a runtime HTTP client.
- **Storage:** `MANAGE_EXTERNAL_STORAGE` and `MANAGE_MEDIA` are already declared, so replacing files in place is possible with all-files access.
- **Recycle bin:** exists, controlled by `Config.useRecycleBin`, default on.
- **Existing building blocks:**
  - background jobs: `jobs/NewPhotoFetcher.kt`, a JobScheduler content-URI trigger;
  - database: Room;
  - folder pickers: `IncludedFoldersActivity`, `PickDirectoryDialog`;
  - JXL decoding: `jxl-coder` is already present, pulled in by `jxl-coder-glide`; `ViewPagerFragment` uses `JxlCoder`.
- **jxl-coder encoder API** (from master source, still to verify against the shipped artifact):
  - `JxlCoder.encode(bitmap, exif: ByteBuffer?, compressionOption = LOSSY, effort = FAST, quality: Int = 90)`;
  - gain maps (Ultra HDR) are preserved on Android 14+;
  - whether EXIF actually lands in the JXL file is **unverified**;
  - licence headers disagree: MIT in the source, Apache/BSD in the README.
- **Immich API** (checked against the **v3.4.0** spec and source):
  - REST endpoints accept an `x-api-key`; the **sync stream and ack endpoints require a session** (`/auth/login`, sessions);
  - sync request types in 3.4: `AlbumsV2`, `AlbumToAssetsV1`, `AssetsV2`, `AssetExifsV1`; no `AlbumsV3` (that is in 4.0-rc);
  - upload (`AssetMediaCreateDto`) requires `assetData`, `fileCreatedAt`, `fileModifiedAt`; optional `filename`, `metadata`, `sidecarData`. There is no `deviceAssetId` field;
  - `DELETE /assets` has `force` ("force delete even if in use"); without it the asset goes to trash, which is the behaviour this design relies on and still to be confirmed live;
  - `POST /assets/bulk-upload-check` takes SHA1 checksums;
  - `POST /assets` uploads;
  - `PUT /albums/{id}/assets` adds to an album;
  - `DELETE /assets` deletes, with trash as the default;
  - `POST /trash/restore/assets` restores from trash;
  - `GET /assets/{id}/original` downloads;
  - `GET /server/version` needs no auth;

## 6. Design

### 6.1 Components (all new code in `org.fossify.gallery.immich`)

- **Server settings:**
  - server URL and API key, with the key encrypted under an Android Keystore key;
  - "Test connection" checks the version (≥ 3.4) and that the key is valid;
  - optional permission for plain HTTP and user-trusted CAs, for LAN or self-signed servers, via `network_security_config`.
- **Folder settings:**
  - one list of folders with two toggles each: *Sync* and *Convert to JXL*;
  - quality slider for conversion (default 90);
  - sync conditions: Wi-Fi only (default on), charging only (default off).
- **ImmichClient:** a thin okhttp client covering the endpoints in §5, with DTOs written against the v3.4.0 spec. The local `SyncItem` id, not a server field, links a local file to its asset.
- **Room tables:**
  - `SyncFolder(path, albumId, sync, convert, lastScan)`
  - `SyncItem(localPath, folderPath, origin {PHONE|SERVER}, originalSha1, convertedSha1, remoteAssetId, size, mtime, state, attempts, lastError)`
  - `SyncCursor` holds the stream acks; alternatively these stay server-side.
- **Workers (WorkManager, a new dependency):**
  - `LocalScanWorker`: triggered by the existing content observer and by a periodic job;
  - `PipelineWorker`: runs the state machine below;
  - `RemotePullWorker`: reads the change feed and applies downloads and trash.
- **UI:**
  - a status screen with counts per state, last error and a "sync now" button;
  - a notification while running;
  - a small cloud badge on synced folders (optional).

### 6.2 Phone-originated photo: state machine

```
DISCOVERED → HASHED(original sha1)
  → same sha1 already in SyncItem under another path?  → MOVED (update path; no upload, no delete)
  → server already has sha1?  → LINKED (add to album, done; never convert)
  → !folder.convert                → UPLOAD_AS_IS
  → folder.convert && !convertible → SKIPPED_CONVERT (video, motion photo, ...) → UPLOAD_AS_IS
  → folder.convert &&  convertible → CONVERTING
        → VERIFIED (decode ok, dims match, EXIF read back, JXL smaller than original) → REPLACED_LOCAL*
        → NOT_SMALLER   → keep original, mark SKIPPED_CONVERT → UPLOAD_AS_IS
        → CONVERT_FAILED → HELD (never uploaded; shown to user with error; retry/accept-as-is buttons)
  UPLOAD_AS_IS | VERIFIED → UPLOADING → UPLOADED (assetId) → IN_ALBUM → DONE
* REPLACED_LOCAL writes the .jxl next to the original and keeps the original
  hidden/pending; the original moves to the recycle bin only after UPLOADED.
```

- **Ordering:** in a convert folder, the UPLOADING step only accepts a file in state VERIFIED or SKIPPED_CONVERT. A file in CONVERTING, CONVERT_FAILED or HELD is never uploaded. Enforce this in code and cover it with a test.
- **Backlog** (my call): switching *Convert* on for a folder that already holds photos shows "N photos will be re-encoded and the originals moved to the recycle bin" and asks for confirmation; only then does it queue them. Photos already on the server (matched by hash) are skipped.
- **Moves and renames:** a file that disappears from one path is matched by hash against new files before it is treated as deleted.
- **Conversion trigger:**
  - the new `.jxl` triggers MediaStore again; that path is recognised as `convertedSha1` in `SyncItem` and is not treated as new;
  - nothing with `origin = SERVER` is ever converted.
- **Upload metadata:** `fileCreatedAt` and `fileModifiedAt` come from the **original's** EXIF date or mtime, so the Immich timeline stays correct. `filename` is the new `.jxl` name.

### 6.3 Conversion rules (lossy, all formats)

- **Convert:** JPEG, PNG, WebP (static), HEIC/HEIF (API 28+, via `ImageDecoder`), AVIF (via the existing decoder).
- **Skip and leave untouched:**
  - videos and GIFs;
  - animated WebP, PNG or AVIF;
  - RAW and DNG files, SVGs, files already in JXL;
  - **motion photos** (JPEGs with embedded video, detected through XMP `MotionPhoto` / `MicroVideo`);
  - files below a size threshold;
  - HEIC on API 26–27;
  - HDR / Ultra HDR images below Android 14 (the gain map would be lost).
- **Size check:** if the JXL is not smaller than the original, which can happen when a low-quality JPEG is re-encoded at quality 90, keep the original.
- **Metadata:**
  - EXIF is read from the original and passed to `encode(exif=...)`;
  - orientation is applied to pixels and the EXIF orientation reset to 1, so there is no double rotation;
  - GPS needs `ACCESS_MEDIA_LOCATION`, which is already declared, to read unredacted values;
  - the JXL file's mtime is set to the original's.
- **XMP and colour profile:** XMP (edit history, motion-photo markers, ratings) is not carried over by `JxlCoder.encode`; the colour space comes from the decoded bitmap. The spike checks what survives; whatever is lost goes in the user-facing description of the Convert toggle.
- **Verification:** decode the JXL, check its dimensions, read EXIF back and confirm the date, GPS and orientation tags. If any check fails, mark the file `CONVERT_FAILED`, keep the original and upload nothing in a convert folder.
- **Memory:** decode large images with sampling guards, and fail the file cleanly rather than crashing the worker.

### 6.4 Server → phone (two-way)

- **New asset in a linked album:** download the original into the folder and record it as `origin=SERVER`. It is never converted.
- **Asset trashed or deleted on the server:**
  - if it maps to a local file, move that file to Gallery's recycle bin;
  - if the recycle bin is off, show a review list instead of deleting.
- **Restored from Immich trash:** restore it from the recycle bin if it is still there.
- **Removed from the album only:** ignored, per the user's decision.

### 6.5 Phone → server deletes

- **User delete:** a local file with `remoteAssetId` that the user deleted, or moved to the recycle bin, goes to `DELETE /assets` (trash, never `force`).
- **Restore:** restoring it from the recycle bin restores it from Immich trash.
- **Not a delete:** replacing the original after conversion.

### 6.6 Mass-deletion guards

- **Folder unavailable:** if a folder is missing or unreadable, or permission was revoked, the scan pauses that folder; nothing is marked deleted.
- **Threshold:** a scan or feed batch that would delete more than N items (default 20, or more than 10% of a folder) pauses and asks the user to confirm.
- **Server reset:** a `PendingResetV1` or sync reset rebuilds the mapping and never emits deletes.

## 7. Phasing

1. **Spike (throwaway)** to settle the two unverified claims:
   - does `JxlCoder.encode` with EXIF produce a JXL whose EXIF Immich reads?
   - does Android's MediaStore index `.jxl` so the file shows up in Gallery with the right date?
   - do XMP, the ICC colour profile and gain maps survive on the user's Android version?
   - does `POST /assets/bulk-upload-check`, then upload, then `DELETE /assets` (no `force`), go to trash on the user's 3.4 server, and does trash show up as `deletedAt` in the feed?
   - Run it on the user's device or OS version. If any check fails, return to the design before Phase 2.
2. **Phase 1 — connect and upload:** settings, keystore, client, folder list, album creation, phone → server upload with dedupe. Usable as a selective backup.
3. **Phase 2 — conversion:** the state machine, verification, replacement with a delayed recycle-bin step.
4. **Phase 3 — two-way:** change-feed pull, downloads, trash both ways, mass-deletion guards.

## 8. Testing

- **Pure units:** the ImmichClient against a fake server (okhttp `MockWebServer`), the state machine, dedupe, and conversion filters such as motion-photo detection.
- **Room DAO tests.**
- **Device instrumentation:** a conversion round trip on a fixture set (JPEG with GPS, rotated JPEG, PNG, HEIC, motion photo, animated WebP), asserting skips, metadata and the ordering guarantee.
- **Manual:** against a real Immich 3.4+ instance, for both an API key and a LAN plain-HTTP server.

## 9. Left to the builder

- **Library choices:** WorkManager vs extending JobScheduler (WorkManager proposed), and the exact Room schema and migration.
- **Encoder settings:** JXL effort level (start with the default and measure battery and time), the threshold values, and notification wording.
- **API code:** generate the DTOs vs hand-write the small subset used.
- **Licensing:** confirm jxl-coder's licence and the version that ships in the app's dependency tree.

## 10. Risks

- **Metadata:** jxl-coder's EXIF write path is unverified, and lossy conversion makes metadata the main risk. Section 7.1 covers it.
- **Server API drift:** Immich's sync stream schema changes between versions. The client pins and checks the server version, and approach 2 is the fallback.
- **Fork maintenance:** keeping the new code isolated in its own package reduces merge pain with upstream Fossify.
- **Official Immich app:** if it also backs up the same folders, originals reach the server before conversion and are then never converted, because they are already on the server. The settings screen warns about this, and the user should exclude those folders in the Immich app.
- **Battery and time:** lossy JXL encoding of large images on the phone is CPU-heavy, which is why the charging-only option exists.

## 11. Login (decided: both)

The user chose to support **both** login methods, picked on the server settings screen:

- **Session login (email + password).** Credentials are exchanged once via `/auth/login` for a session token. The token is stored encrypted under an Android Keystore key; the password is never stored. Server-side remote changes come from the change feed (approach 1). If the session expires or is revoked, the app asks the user to log in again.
- **API key.** The key is stored encrypted under the Keystore. Server-side remote changes come from album polling (approach 2). The key needs permissions for assets, albums and trash; the settings screen lists the exact set.

Both sit behind one `RemoteChangeSource` interface (`StreamChangeSource`, `PollingChangeSource`) that emits the same events (asset added to linked album, asset trashed, asset restored, asset permanently deleted, album removal ignored). Everything after that point — the state machine, downloads, trash handling and the guards — is shared. Phase 3 builds polling first, because the spike can test it with either login method, then the stream source.
