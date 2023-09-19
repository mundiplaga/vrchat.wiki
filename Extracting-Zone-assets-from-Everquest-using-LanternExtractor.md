- Download [LanternExtractor](https://github.com/LanternEQ/LanternExtractor/wiki)
- Use the following for your settings.txt:
```text
EverQuestDirectory = C:\Everquest\path_to_everquest_dir
RawS3DExtract = false
ModelExportFormat = 0
ExportZoneMeshGroups = false
ExportHiddenGeometry = false
ExportCharacterToSingleFolder = true
ExportEquipmentToSingleFolder = true
ExportSoundsToSingleFolder = true
ExportAllAnimationFrames = true
ExportZoneWithObjects = true
ExportGltfVertexColors = false
ExportGltfInGlbFormat = false
ClientDataToCopy = spells.eff,spdat.eff
LoggerVerbosity = 2
```
- Depending on the zone you want to extract, find the shortname [here](https://github.com/LanternEQ/LanternExtractor/wiki/Archives)
- In this documentation, I will be building `unrest` and running the command `./LanternExtractor.exe unrest`