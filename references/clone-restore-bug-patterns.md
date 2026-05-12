# Clone Restore Bug Patterns

## Pattern 1: SQL Column Missing in FindSameFile (Critical)

### Symptoms
- Old device LOCAL photo (position=1) cannot clone to new device and update position to 3
- `IsSameAssetForCloudIdMove` always returns `false`
- Origin asset not moved, position not updated to `LOCAL_AND_CLOUD`

### Root Cause

`PhotosDao::ParseResultSetOfSameFile` reads `display_name`, `size`, `orientation` from result set. But `SQL_PHOTOS_FIND_SAME_FILE_IN_ALBUM`, `SQL_PHOTOS_FIND_SAME_FILE_WITHOUT_ALBUM`, and `SQL_PHOTOS_FIND_SAME_FILE_BY_SOURCE_PATH` did not include these columns in their outer SELECT.

When columns are missing:
- `GetStringVal("display_name")` → empty string
- `GetInt64Val("size")` → 0
- `GetInt32Val("orientation")` → 0

Then in `IsSameAssetForCloudIdMove`:
```cpp
if (rowData.displayName != fileInfo.displayName ||  // "" != "IMG_xxx.jpg" → TRUE
    rowData.fileSize != fileInfo.fileSize) {         // 0 != 1024000 → TRUE
    return false;  // ALWAYS FALSE
}
```

### Fix

Add `display_name, size, orientation` to both inner and outer SELECT of affected SQLs:

**SQL_PHOTOS_FIND_SAME_FILE_IN_ALBUM**:
```sql
-- Inner: add display_name
SELECT file_id, data, display_name, clean_flag, ..., size, orientation, owner_album_id

-- Outer: add p.display_name, p.size, p.orientation
SELECT p.file_id, p.data, p.display_name, p.size, p.orientation, p.clean_flag, ...
```

**SQL_PHOTOS_FIND_SAME_FILE_WITHOUT_ALBUM**:
```sql
-- Direct query, just add to SELECT
SELECT P.file_id, P.data, P.display_name, P.size, P.orientation, P.clean_flag, ...
```

**SQL_PHOTOS_FIND_SAME_FILE_BY_SOURCE_PATH**:
```sql
-- Outer SELECT: add display_name, size, orientation
SELECT file_id, data, display_name, size, orientation, clean_flag, ...
-- Inner already has them
```

### Prevention

When modifying SQLs that feed `ParseResultSetOfSameFile`, always verify the SELECT list includes ALL columns read by the parser.

---

## Pattern 2: NeedVisible Flag Blocking Position Update

### Symptoms
- Position update not executed even though duplicate detection succeeded
- `UpdatePositionForMergedCloudDuplicates` skips the file

### Root Cause

```cpp
void UpdatePositionForMergedCloudDuplicates(vector<FileInfo> &fileInfos)
{
    for (FileInfo &fileInfo : fileInfos) {
        if (fileInfo.fileIdNew <= 0 ||
            fileInfo.isNew ||
            !fileInfo.needVisible ||        // ← THIS CHECK
            !fileInfo.needUpdatePositionToLocalAndCloud) {
            continue;
        }
        // UPDATE position...
    }
}
```

`needVisible` is set `false` in multiple places:

1. **MoveMigrateFile** — when file doesn't exist or move fails:
   ```cpp
   if (!MediaFileUtils::IsFileExists(fileInfos[i].filePath)) {
       fileInfos[i].needVisible = false;
       continue;
   }
   ```

2. **HandleFailData** — when dentry creation fails:
   ```cpp
   iteration->needVisible = false;
   iteration->needMove = false;
   ```

### Fix

If position update is critical regardless of move success, the condition `needVisible` may need to be relaxed or the position update should happen before the move phase. This is a design decision, not a simple bug fix.

---

## Pattern 3: MergeDuplicateAsset Position Update Logic

### Symptoms
- After merging duplicate, position not updated even though origin asset was imported

### Root Cause

```cpp
if (needImportOrigin) {
    MovePicture(fileInfo);  // success
    fileInfo.hasMergedOriginAsset = true;
    fileInfo.needUpdatePositionToLocalAndCloud =
        fileInfo.position == static_cast<int32_t>(PhotoPositionType::LOCAL_AND_CLOUD);
    // ↑ Only true if original position was already 3!
}
```

If old device photo was `LOCAL (1)`, `fileInfo.position == 1`, so `needUpdatePositionToLocalAndCloud = false`.

But wait — in `IsSameFileForClone`, the position was already changed:
```cpp
if (fileInfo.position != static_cast<int32_t>(PhotoPositionType::CLOUD)) {
    fileInfo.position = static_cast<int32_t>(PhotoPositionType::LOCAL_AND_CLOUD);  // ← Changed to 3
    fileInfo.needUpdatePositionToLocalAndCloud = true;
}
```

So by the time `MergeDuplicateAsset` runs, `fileInfo.position` should already be 3. The check `fileInfo.position == LOCAL_AND_CLOUD` should be true. This pattern is actually correct in the current code flow but is fragile — if `IsSameFileForClone` logic changes, this could break.

### Fix

Ensure `fileInfo.position` is set before `MergeDuplicateAsset` is called. The current code does this in `IsSameFileForClone`, so no fix needed unless that code changes.

---

## Pattern 4: Lake File ShouldDeleteDuplicateLakeFile Logic

### Symptoms
- Lake file source deleted when it shouldn't be, or kept when it should be deleted

### Root Cause

```cpp
bool PhotosClone::ShouldDeleteDuplicateLakeFile(const FileInfo &fileInfo)
{
    CHECK_AND_RETURN_RET(FileAdapter::IsLakeFile(fileInfo), true);
    bool keepSource = (fileInfo.needMove || fileInfo.isStoragePathExistInDb);
    return !keepSource;
}
```

For a lake file duplicate:
- If `needMove = true` → keep source (don't delete)
- If `isStoragePathExistInDb = true` → keep source (don't delete)
- Otherwise → delete source

### Bug History

The test `ShouldDeleteDuplicateLakeFile_Test_001` was changed from:
```cpp
// OLD: fileSourceType = MEDIA (not lake), expected true
// NEW: fileSourceType = MEDIA_HO_LAKE, needMove = true, expected false
```

This reflects the correct behavior: lake files with `needMove=true` should keep their source.

---

## Pattern 5: BatchQueryPhoto After Insert

### Symptoms
- `fileIdNew` not populated after insert
- PhotoMap insertion fails because file IDs are missing

### Root Cause

`BatchQueryPhoto` queries target DB by `cloudPath`:
```sql
SELECT file_id, data, date_taken FROM Photos WHERE data IN (...)
```

If `cloudPath` was not set correctly or the INSERT failed silently, `BatchQueryPhoto` won't find the record.

### Fix

- Ensure `cloudPath` is set before `BatchInsertWithRetry`
- Check `BatchInsertWithRetry` return value and rowNum
- `BatchQueryPhoto` has `LIMIT fileIndexMap.size()` which may be too small if duplicates exist

---

## Pattern 6: ExtraCheckForCloneSameFile cleanFlag Logic Removed

### Historical Bug (Fixed in PR 11779)

Before PR 11779, `ExtraCheckForCloneSameFile` had this logic:
```cpp
bool isInCloud = rowData.cleanFlag == 1 && rowData.position == CLOUD;
if (rowData.fileId > 0 && isInCloud) {
    fileInfo.needUpdate = true;
    return false;  // Don't treat as duplicate
}
```

This was REMOVED in PR 11779 because the new cloud clone flow handles this differently. The old logic would incorrectly skip duplicates for cloud photos.

### Fix

The removal was correct. The new flow uses `IsSameFileForClone` → `isDstPureCloud` check instead.

---

## Pattern 7: GetInsertValues vs GetCloudInsertValues Divergence

### Symptoms
- Cloud photos inserted with wrong column values
- Missing `cloud_id`, `sync_status`, or `position`

### Difference

| Aspect | GetInsertValues (Normal) | GetCloudInsertValues (Cloud) |
|--------|-------------------------|------------------------------|
| Prepare | `PrepareCloudPath()` | `PrepareCloudPath()` |
| Value builder | `GetInsertValue()` | `GetCloudInsertValue()` |
| Sets position | No (uses default 1) | Yes (`fileInfo.position`) |
| Sets cloud_id | No | Yes (`fileInfo.uniqueId`) |
| Sets sync_status | No | Yes (`TYPE_BACKUP`) |
| Sets thumbnail | `GetThumbnailInsertValue()` | `GetCloudThumbnailInsertValue()` |

### Fix

When modifying insert value logic, check BOTH `GetInsertValue` and `GetCloudInsertValue` for consistency if the change applies to both paths.
