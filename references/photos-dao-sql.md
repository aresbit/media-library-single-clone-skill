# PhotosDao SQL Query Patterns

## Duplicate Detection SQLs

### SQL_PHOTOS_FIND_SAME_FILE_IN_ALBUM

Find same file within a specific album (by lPath).

**Parameters**: `[lPath, maxFileId, displayName, fileSize, pictureFlag, orientation]`

**Key columns in result**: `file_id, data, display_name, size, orientation, clean_flag, position, file_source_type`

**Inner query** (from Photos): selects `file_id, data, display_name, clean_flag, position, file_source_type, size, orientation, owner_album_id` with filters on `file_id, display_name, size, orientation`.

**Outer query**: JOINs with PhotoAlbum subquery on `album_id = owner_album_id`, orders by `clean_flag ASC`, LIMIT 1.

**⚠️ Pitfall**: Both inner and outer SELECT must include `display_name`, `size`, `orientation`. If only outer SELECT has them, SQL errors. If neither has them, `ParseResultSetOfSameFile` reads empty defaults, breaking `IsSameAssetForCloudIdMove`.

### SQL_PHOTOS_FIND_SAME_FILE_WITHOUT_ALBUM

Find same file NOT in any album (`owner_album_id IS NULL OR 0`).

**Parameters**: `[maxFileId, displayName, fileSize, pictureFlag, orientation]`

**Direct query on Photos table** — no subquery wrapper. Must include `display_name, size, orientation` in SELECT.

**⚠️ Pitfall**: This is the simplest of the three but easiest to miss column additions since there's no inner/outer split.

### SQL_PHOTOS_FIND_SAME_FILE_BY_SOURCE_PATH

Find same file for hidden/trashed photos by `source_path` match.

**Parameters**: `[sourcePath, maxFileId, displayName, fileSize, pictureFlag, orientation]`

**Inner MISS subquery**: Selects from Photos LEFT JOIN PhotoAlbum where `PhotoAlbum.album_id IS NULL` AND `source_path <> ''` AND (`hidden=1` OR `date_trashed<>0`). Includes `display_name, size, orientation`.

**Outer query**: SELECT from MISS with `display_name, size, orientation` included.

**⚠️ Pitfall**: The LEFT JOIN with INPUT subquery (ON 1=1) means all INPUT params are exposed. Ensure INPUT subquery SELECT list matches what's needed.

### SQL_PHOTOS_FIND_SAME_FILE_WITH_CLOUD_ID

Find same file by `cloud_id` match (most precise).

**Parameters**: `[maxFileId, uniqueId(cloud_id)]`

**Already includes**: `display_name, size, orientation` — no fix needed.

**Used when**: `fileInfo.uniqueId` is not empty. This is checked first in `FindSameFile()`.

## Clone Query SQLs (from photos_clone.h)

### Normal Clone Queries

| SQL | Where Clause | Position Filter |
|-----|-------------|-----------------|
| `SQL_PHOTOS_TABLE_COUNT_IN_PHOTO_MAP` | `position IN (1, 3)` | Local + dual |
| `SQL_PHOTOS_TABLE_QUERY_IN_PHOTO_MAP` | `position IN (1, 3)` | Local + dual |
| `SQL_PHOTOS_TABLE_COUNT_NOT_IN_PHOTO_MAP` | `position IN (1, 3)` | Local + dual |
| `SQL_PHOTOS_TABLE_QUERY_NOT_IN_PHOTO_MAP` | `position IN (1, 3)` | Local + dual |

### Cloud Clone Queries

| SQL | Where Clause | Position Filter |
|-----|-------------|-----------------|
| `SQL_CLOUD_PHOTOS_TABLE_COUNT_IN_PHOTO_MAP` | `position = 2` | Cloud only |
| `SQL_CLOUD_PHOTOS_TABLE_QUERY_IN_PHOTO_MAP` | `position = 2` | Cloud only |
| `SQL_CLOUD_PHOTOS_TABLE_COUNT_NOT_IN_PHOTO_MAP` | `position = 2` | Cloud only |
| `SQL_CLOUD_PHOTOS_TABLE_QUERY_NOT_IN_PHOTO_MAP` | `position = 2` | Cloud only |

### Common Filters (all clone queries)

```sql
COALESCE(sync_status, 0) = 0        -- Not syncing
COALESCE(clean_flag, 0) = 0          -- Not cleaned
COALESCE(time_pending, 0) = 0        -- Not pending
COALESCE(is_temp, 0) = 0             -- Not temporary
file_source_type IN (0, 3)           -- MEDIA or MEDIA_HO_LAKE
album_type != 2048 OR album_name != '.hiddenAlbum'  -- Exclude hidden album
```

## Other Important SQLs

### SQL_PHOTOS_BASIC_INFO

```sql
SELECT MAX(file_id) AS max_file_id, COUNT(1) AS count FROM Photos
```

`max_fileId` defines the scope for duplicate detection — only files already in target DB before clone starts.

### SQL_PHOTOS_GET_EXISTING_STORAGE_PATHS

```sql
SELECT storage_path FROM Photos
WHERE file_id <= ? AND file_source_type = ? AND storage_path IN (...)
```

Used for lake file deduplication — checks if a lake file's storage path already exists in target DB.

### SQL_PHOTOS_GET_EXISTING_DATA

```sql
SELECT data FROM Photos WHERE file_id <= ? AND data IN (...)
```

Checks if cloud path (`data` column) already exists in target DB.

## Column Mapping in ParseResultSetOfSameFile

```cpp
void ParseResultSetOfSameFile(PhotosRowData &rowData, shared_ptr<ResultSet> resultSet)
{
    rowData.fileId         = GetInt32Val("file_id", resultSet);
    rowData.data           = GetStringVal("data", resultSet);
    rowData.displayName    = GetStringVal("display_name", resultSet);
    rowData.fileSize       = GetInt64Val("size", resultSet);
    rowData.orientation    = GetInt32Val("orientation", resultSet);
    rowData.cleanFlag      = GetInt32Val("clean_flag", resultSet);
    rowData.position       = GetInt32Val("position", resultSet);
    rowData.fileSourceType = GetInt32Val("file_source_type", resultSet);
}
```

**ResultSet column names expected**: `file_id, data, display_name, size, orientation, clean_flag, position, file_source_type`

## IsValid() Logic

```cpp
bool PhotosRowData::IsValid()
{
    return !cleanFlag && !data.empty() && fileId != 0;
}
```

A row is valid only if:
- `cleanFlag == 0` (not cleaned)
- `data` (cloud path) is not empty
- `fileId != 0`

Note: `displayName`, `fileSize`, `orientation` are NOT part of validity check. Invalid values here cause subtle bugs in `IsSameAssetForCloudIdMove`.
