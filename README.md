# Earth Pro Classic

Independent Android globe-app prototype inspired by classic desktop globe navigation.

## Milestone 0.1.0
- Android scaffold, minimum Android 6.0 (API 23).
- OpenGL ES 2.0 procedural sphere renderer.
- GitHub Actions workflow builds a debug APK in the cloud.
- Universal APK configuration targeting ARMv7 and ARM64.

## Not implemented yet
This is not Google's proprietary Google Earth engine and contains no Google Earth private servers or imagery. The sphere is a renderer test only. Online satellite imagery, terrain, labels, search, KML/KMZ, measurement tools and other Pro features are future work requiring documented and appropriately licensed data sources.

ABI filters do not convert old ARMv7 native libraries into ARM64. No old Google Earth native libraries are included.

## Build in GitHub
Push these files to the `main` branch. GitHub Actions runs automatically. When the workflow finishes, download the APK from its **Artifacts** section. You can also run it manually under **Actions → Android APK → Run workflow**.
