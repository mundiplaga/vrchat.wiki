Welcome to my VRChat wiki!

## Version Control
I use [Git for Unity](https://github.com/spoiledcat/git-for-unity#git-for-unity) and push to a local [Gitea](https://docs.gitea.com/installation/install-from-binary) instance.

## Everquest Files
- I use the [Imperium RoF2 client](https://imperium-eq.com/pages/install.html)

## World Creation
- [Set up your VRChat World Project](https://creators.vrchat.com/worlds/creating-your-first-world/)
- [Extracting Zone assets from Everquest using LanternExtractor](https://github.com/mundiplaga/vrchat/wiki/Extracting-Zone-assets-from-Everquest-using-LanternExtractor)
- [Importing/Exporting assets into Unity using LanternUnityTools](https://github.com/mundiplaga/vrchat/wiki/Importing-Exporting-assets-into-Unity-using-LanternUnityTools)
- Open your VRChat World and import the package you made.
- The mesh should auto import into Assets -> Content -> AssetBundleContent -> Zones -> `shortname`
- Because you didn't export Shaders and Scripts, you will have to fix those by Opening the Prefab and removing any scripts.

## Avatar Creation
- Settings up VRChat Avatar Project
- Extracting Models from Everquest using LanternExtractor
- Importing into Blender
- Using Mixamo
- Blender CATS Plugin Fixes
- Importing into VRChat Avatar Project
- Publishing

## Sound Extraction
- Download [EQ-ZIP](https://github.com/Shendare/EQZip/releases)
- Open the archive for your `everquest_rof2` files.
- Go through the various `snd*.pfs` files to find the sound you want to extract.