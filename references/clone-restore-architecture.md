# Clone Restore Architecture & Flow

## Entry Point

```cpp
CloneRestore::StartRestore(backupRestorePath, upgradePath)
  └── CloneRestore::Init()
        ├── Open mediaRdb_ (old device backup DB)
        ├── Open mediaLibraryRdb_ (new device target DB)
        └── photosClone_.OnStart(mediaLibraryRdb_, mediaRdb_)
              └── LoadBasicInfo()  // maxFileId for duplicate detection scope
```

## Phase 1: Normal Photo Clone (Local Photos)

```cpp
CloneRestore::RestorePhoto()
  ├── PrepareCommonColumnInfoMap(Photos)   // align src/dst column schemas
  ├── photosClone_.LoadPhotoAlbums()       // cache target PhotoAlbum
  ├── Phase 1a: Photos in PhotoMap
  │     └── for offset in [0, totalInPhotoMap, CLONE_QUERY_COUNT)
  │           ffrt::submit(RestorePhotoBatch(offset, RELEATED_TO_PHOTO_MAP))
  ├── ProcessPhotosBatchFailedOffsets(RELEATED_TO_PHOTO_MAP)
  ├── Phase 1b: Photos not in PhotoMap
  │     └── for offset in [0, totalNotInPhotoMap, CLONE_QUERY_COUNT)
  │           ffrt::submit(RestorePhotoBatch(offset))
  └── ProcessPhotosBatchFailedOffsets()
```

## Phase 2: Cloud Photo Clone (Optional)

Only when `IsCloudRestoreSatisfied() == true` (account valid + switch status match):

```cpp
CloneRestore::RestorePhotoForCloud()
  ├── Phase 2a: Cloud photos in PhotoMap
  │     └── for offset in [0, totalCloudInPhotoMap, CLONE_QUERY_COUNT)
  │           ffrt::submit(RestoreBatchForCloud(offset, RELEATED_TO_PHOTO_MAP))
  ├── ProcessCloudPhotosFailedOffsets(RELEATED_TO_PHOTO_MAP)
  ├── Phase 2b: Cloud photos not in PhotoMap
  │     └── for offset in [0, totalCloudNotInPhotoMap, CLONE_QUERY_COUNT)
  │           ffrt::submit(RestoreBatchForCloud(offset))
  └── ProcessCloudPhotosFailedOffsets()
```

## Phase 3: Analysis Data Clone

```cpp
RestoreAnalysisTablesData()
  ├── RestoreAnalysisData()         // generic analysis data
  ├── RestoreAssetMapData()
  ├── RestoreSearchIndexData()
  ├── RestorePortraitNickNameData()
  ├── RestoreAnalysisClassify()
  ├── RestoreAnalysisPortrait()
  ├── RestoreAnalysisPet()
  ├── RestoreAnalysisGeo()
  ├── RestoreGroupPhoto()
  ├── RestoreBeautyScoreData()
  └── RestoreVideoFaceData()
```

## Per-Batch Insert Flow

### Normal Insert (`InsertPhoto`)

```cpp
InsertPhoto(fileInfos)
  ├── GetInsertValues(CLONE_RESTORE_ID, fileInfos, SourceType::PHOTOS)
  │     ├── IsFileValid(filePath) → skip invalid
  │     ├── PrepareCloudPath() → find/assign cloudPath, detect duplicates
  │     └── if isNew: GetInsertValue() → build ValuesBucket
  ├── UpdateRiskStatusForSamePhotos()
  ├── UpdatePackageNameForSamePhotos()
  ├── PrevailUUIDForSamePhotos()
  ├── BatchInsertWithRetry(Photos, values) → photoRowNum
  ├── InsertPhotoRelated(fileInfos, SourceType::PHOTOS)
  │     ├── BatchQueryPhoto(fileInfos) → query new fileId by cloudPath
  │     ├── AddToPhotoInfoMaps(fileInfos)
  │     └── BatchInsertMap(fileInfos, mapRowNum)
  ├── MoveMigrateFile(fileInfos, fileMoveCount, videoFileMoveCount)
  │     └── for each: MoveAsset() or skip if !needMove
  ├── UpdateMergedThumbnailStatusForSamePhotos()
  ├── UpdatePositionForMergedCloudDuplicates()
  └── UpdatePhotosByFileInfoMap()
```

### Cloud Insert (`InsertCloudPhoto`)

```cpp
InsertCloudPhoto(sceneCode, fileInfos, SourceType::PHOTOS)
  ├── GetCloudInsertValues(sceneCode, fileInfos, sourceType)
  │     ├── PrepareCloudPath()
  │     └── if isNew: GetCloudInsertValue() → sets position/cloud_id/sync_status
  ├── BatchInsertWithRetry(Photos, values)
  ├── InsertPhotoRelated()
  ├── BatchCreateDentryFile(fileInfos, failCloudIds, DENTRY_INFO_ORIGIN)
  ├── HandleFailData(fileInfos, failCloudIds, DENTRY_INFO_ORIGIN)
  └── MoveMigrateCloudFile(fileInfos, fileMoveCount, videoFileMoveCount, sceneCode)
```

## Key Component Relationships

```
CloneRestore (orchestrator)
  ├── PhotosClone    → Query old DB, find albums, map file paths
  ├── PhotosDao      → Find same file in target DB (duplicate detection)
  ├── PhotoAlbumClone → Album mapping and creation
  ├── BaseRestore    → Shared restore utilities (InsertValue, BatchInsert, etc.)
  └── Various analysis data cloners
```

## Data Flow Summary

| Step | Source | Target | Key Operation |
|------|--------|--------|---------------|
| Query | `mediaRdb_` (old device) | `FileInfo` vector | SELECT with position filter |
| Insert | `FileInfo` | `mediaLibraryRdb_` (new device) | Batch INSERT Photos |
| Map | `FileInfo` + album mapping | `mediaLibraryRdb_` | INSERT PhotoMap |
| Move | Backup dir files | New device paths | Copy/Move file system |
| Dentry | Cloud IDs | Dentry storage | Create dentry files for cloud sync |
