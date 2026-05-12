# Clone Restore Key Logic Deep Dive

## Position Management

### Position Type Enum

```cpp
// Defined in userfile_manager_types.h (implied)
enum class PhotoPositionType {
    LOCAL = 1,           // Only local copy exists
    CLOUD = 2,           // Only cloud copy (cleaned local)
    LOCAL_AND_CLOUD = 3  // Both local and cloud copies exist
};
```

### Position Update Scenarios

**Scenario A: Old device LOCAL (1) → New device CLOUD (2)**
- `IsSameFileForClone()` detects duplicate
- `isDstPureCloud = true`
- `fileInfo.position != CLOUD` → set to `LOCAL_AND_CLOUD (3)`
- `needUpdatePositionToLocalAndCloud = true`
- `needMove = IsSameAssetForCloudIdMove()` (checks displayName, size, orientation)
- After `MergeDuplicateAsset()`: if origin imported, `needUpdatePositionToLocalAndCloud` confirmed
- `UpdatePositionForMergedCloudDuplicates()` → UPDATE Photos SET position=3 WHERE file_id=fileIdNew

**Scenario B: Old device CLOUD (2) → New device CLOUD (2)**
- Cloud clone path (`RestorePhotoForCloud`)
- Inserted with `position = fileInfo.position` (from old DB)
- `GetCloudInsertValue()` sets `position` explicitly

**Scenario C: Old device LOCAL_AND_CLOUD (3) → New device CLOUD (2)**
- Same as Scenario A, but `fileInfo.position == LOCAL_AND_CLOUD`
- `MergeDuplicateAsset()`: `needUpdatePositionToLocalAndCloud = true`
- Position update executed

### UpdatePositionForMergedCloudDuplicates Conditions

```cpp
void UpdatePositionForMergedCloudDuplicates(vector<FileInfo> &fileInfos)
{
    for (FileInfo &fileInfo : fileInfos) {
        if (fileInfo.fileIdNew <= 0 ||      // Must have been inserted/merged
            fileInfo.isNew ||               // Must be duplicate (not new)
            !fileInfo.needVisible ||        // Must be visible (move succeeded)
            !fileInfo.needUpdatePositionToLocalAndCloud) {
            continue;  // SKIP
        }
        // UPDATE position = LOCAL_AND_CLOUD
    }
}
```

**Critical**: `needVisible` must be `true`. It becomes `false` when:
- `MoveMigrateFile`: file doesn't exist or move fails
- `HandleFailData`: dentry creation failed

## Thumbnail Handling

### Insert-Time Thumbnail Status

```cpp
void GetThumbnailInsertValue(const FileInfo &fileInfo, NativeRdb::ValuesBucket &values)
{
    if (!hasCloneThumbnailDir_) {
        // No thumbnail dir → all thumbnail statuses = initial
        lcdVisitTime = RESTORE_LCD_VISIT_TIME_NO_LCD (0)
        thumbnailReady = RESTORE_THUMBNAIL_READY_NO_THUMBNAIL (0)
        thumbnailVisible = RESTORE_THUMBNAIL_VISIBLE_FALSE (0)
    } else {
        // LCD status same as origin
        lcdVisitTime = fileInfo.lcdVisitTime
        if (!isInitKvstoreSuccess_ || fileInfo.thumbnailReady < SUCCESS) {
            // No KVDB or no THM → THM = initial
            thumbnailReady = 0, thumbnailVisible = 0
        } else {
            // KVDB exists and THM ready
            thumbnailReady = fileInfo.thumbnailReady
            thumbnailVisible = RESTORE_THUMBNAIL_VISIBLE_TRUE (1)
        }
    }
}
```

### Cloud Thumbnail Insert Value

```cpp
void GetCloudThumbnailInsertValue(const FileInfo &fileInfo, NativeRdb::ValuesBucket &values)
{
    values.PutInt(PHOTO_POSITION, fileInfo.position);
    values.PutString(PHOTO_CLOUD_ID, fileInfo.uniqueId);
    values.PutInt(PHOTO_CLOUD_VERSION, fileInfo.cloudVersion);
    values.PutInt(PHOTO_DIRTY, 0);
    values.PutInt(PHOTO_CLEAN_FLAG, 0);
    values.PutInt(PHOTO_THUMB_STATUS, RESTORE_THUMBNAIL_STATUS_NOT_ALL (3));
    values.PutLong(PHOTO_THUMBNAIL_READY, 0);
    values.PutInt(PHOTO_THUMBNAIL_VISIBLE, RESTORE_THUMBNAIL_VISIBLE_FALSE (0));
    values.PutInt(PHOTO_LCD_VISIT_TIME, 0);
}
```

### MergeDuplicateThumbnail

Copies thumbnail files from backup dir to target dir if target doesn't exist:
- `LCD.jpg`
- `THM.jpg`
- `THM_EX/LCD.jpg`
- `THM_EX/THM.jpg`

Sets `hasMergedLcdThumbnail` / `hasMergedThmThumbnail` flags.

### UpdateMergedThumbnailStatusForSamePhotos

After move/merge, updates thumbnail status columns for merged duplicates based on `hasMergedLcdThumbnail` / `hasMergedThmThumbnail` flags.

## Dentry File Management

### Dentry Types

```cpp
DENTRY_INFO_ORIGIN = "CONTENT"   // Original media file dentry
DENTRY_INFO_LCD = "LCD"          // LCD thumbnail dentry
DENTRY_INFO_THM = "THM"          // THM thumbnail dentry
```

### Dentry Paths

```cpp
RESTORE_CLOUD_DIR = "/storage/cloud/files/Photo"
RESTORE_DENTRY_DIR = "/storage/media/cloud/files/Photo"
RESTORE_THUMB_DENTRY_DIR = "/storage/media/cloud/files/.thumbs/Photo"
```

### Cleanup After Merge

```cpp
RemoveMergedDentryForSamePhoto(fileInfo)
  ├── if hasMergedOriginAsset && origin exists:
  │     DeleteOriginDentryByCloudPath(cloudPath)
  │       // cloudPath /storage/cloud/files/... → /storage/media/cloud/files/...
  └── if hasMergedLcdThumbnail || hasMergedThmThumbnail:
        DeleteThumbDentryByCloudPath(cloudPath)
          // cloudPath /storage/cloud/files/Photo/... → /storage/media/cloud/files/.thumbs/Photo/...
```

## Lake File Handling

### Lake File Detection

```cpp
bool FileAdapter::IsLakeFile(const FileInfo &fileInfo)
{
    return fileInfo.fileSourceType == FileSourceType::MEDIA_HO_LAKE
        && !fileInfo.storagePath.empty();
}
```

### Lake File Path Resolution

```cpp
// In PhotosClone::SetFilePath()
SetIsStoragePathExistInDb(fileInfos)    // Check if storagePath already in target DB
SetIsCloudPathExistInDb(fileInfos)      // Check if oldPath already in target DB
SetFilePathForLakeFile(fileInfo)
  ├── FindStoragePath(fileInfo)
  │     ├── First try: fileInfo.storagePath (if not in DB and size matches)
  │     └── Then: FindStoragePathByFile() → try numbered variants like "test(1).jpg"
  └── SetLakeFileInfo() → filePath = storagePath, inode = stat.st_ino
```

### Lake File Move Behavior

In `MovePicture()`:
```cpp
if (FileAdapter::IsLakeFile(fileInfo)) {
    MediaFileUtils::UpdateModifyTimeInMsec(fileInfo.filePath, fileInfo.dateModified);
    return E_OK;  // NO actual file move for lake files
}
```

Lake files only update modify time; the actual file stays at `storagePath`.

## PhotoAlbum Mapping

### Album Resolution

```cpp
PhotosClone::FindAlbumInfo(fileInfo)
  ├── If lPath empty AND (hidden || trashed):
  │     lPath = ParseSourcePathToLPath(sourcePath)
  ├── If lPath == "/Pictures/ScreenShots" AND video:
  │     Redirect to "/Pictures/Screenrecords"
  └── BuildAlbumInfoByCondition(lPath)
        └── photoAlbumDao_.GetOrCreatePhotoAlbum(albumInfo)
```

### Album ID Assignment

```cpp
PhotosClone::FindAlbumId(fileInfo)
  ├── If album is valid source album → return album.albumId
  ├── If trashed → return TRASH album id
  └── If hidden → return HIDDEN album id
```

## Sync Status & Cloud Version

### Cloud Photo Sync Status

New cloud photos get `sync_status = TYPE_BACKUP` (value from SyncStatusType enum).

### South Device Type

If `PHOTO_SYNC_OPTION_SOUTH_DEVICE_TYPE_MAP` contains the dst switch status, set `south_device_type` on cloud insert.

## Failure Handling

### Failed Offsets

```cpp
vector<int> photosFailedOffsets_;   // Tracks which offset batches failed
ffrt::mutex photosFailedMutex_;

AddToPhotosFailedOffsets(offset)     // Called on InsertPhoto/InsertCloudPhoto failure
ProcessPhotosBatchFailedOffsets()    // Retry failed offsets sequentially
```

### Invalid Local Files

```cpp
unordered_map<int32_t, FileInfo> invalidLocalFiles_;  // Files that existed in DB but not on disk
mutex invalidLocalFilesMutex_;

IsInvalidLocalFile(errCode, fileInfo)
  // Returns true if E_NO_SUCH_FILE and position == LOCAL_AND_CLOUD
  // These are files that were marked dual-location but local copy is missing
```
