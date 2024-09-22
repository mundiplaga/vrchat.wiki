- Download and install [Unity Hub](https://unity.com/download)
- Clone the [LanternUnityTools Repo](https://github.com/LanternEQ/LanternUnityTools)
- Open Unity Hub and add a Project and select the cloned LanternUnityTools directory. I am using `v0.1.6` which runs on Unity `2020.3.25f1`
- Open the Unity Project and open up the `EQ Assets` folder and drag the zone directory you extracted into it to import.
- Click on the EQ Menu Bar at the top of your Unity Project and select Import -> Zone
- Type in your zone shortname and select any options desired and click Import.
- In the Unity Project, navigate to Assets -> Content -> AssetBundleContent -> Zones and you should see a prefab here named after your zone `shortname`
- Right click the prefab and select Export Package. For the purposes of VRChat, you can unselect the Shaders.

## Character Animations

- Click on the EQ menu Bar and select Import -> Characters
- Type in "characters"
- You will need to open animation files, copy all the frames, and create new animations in your VRChat project and paste the frames there. 
- You will also need to delete any frames related to the ROOT of the model.
- Turn on Loop Time in the new animation created