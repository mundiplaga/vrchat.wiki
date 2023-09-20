- Open your VRChat World and import the package you made.
- The objects should auto import into Assets -> Content -> AssetBundleContent -> Zones -> `shortname`
- Grab the prefab named after your `shortname` and drag it into the scene. Make sure its position is 0,0,0
- It will display pink because the Shaders are missing. 
  - Go into the Objects -> Materials directory and select all materials and set the Shader to Standard
  - Go into the Zone -> Materials directory and select all materials and set the Shader to Standard
  - Set the smoothness of all the shaders to 0
- Click on the Console tab and click Clear to remove all the previous import errors. You should now see some compile errors. You will have to fix those by converting the C# to not use shortcuts. I use ChatGPT for this 🤓
<img src="https://github.com/mundiplaga/mundiplaga/blob/main/images/unity_convert.PNG" width="800px">