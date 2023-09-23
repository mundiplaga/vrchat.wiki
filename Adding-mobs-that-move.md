- Download the latest release of [Centauri2442's SimpleAI](https://github.com/Centauri2442/SimpleAI/releases)
- Import the package into your Unity Project, and drag the `Synced AI` prefab into your scene. Located in Assets->SimpleAI->TLX AI->Sycned AI->Prefabs
- Click the Window Menu Bar in Unity, goto AI, then click Navigation.
  - Click the Object tab and select the base mesh for your world.
  - Select Navigation Static
  - Click the Bake tab and click Bake. This will generate a Navmesh.
<img src="https://github.com/mundiplaga/mundiplaga/blob/main/images/navmesh.PNG" width="800px">

- Drag the prefab for the mob you want to animate into the scene.
  - Remove any components except for the transform
- Copy and paste the following components from the Synced AI prefab onto your mob
  - Animator
  - Nav Mesh Agent
  - VRC Object Sync
  - Basic Synced AI
- Expand the Synced AI prefab in the scene and duplicate the Synced Detection Sphere and drag it into your mob prefab.
- Ensure all the references in the components are pointing to your mob prefab.
  - AI Animator, Guard Detection Trigger
- Edit the Wolf Controller Animator, rename it to something that makes sense based on your mob, and edit it to look like this for the most basic config:
<img src="https://github.com/mundiplaga/mundiplaga/blob/main/images/animator.PNG" width="800px">

- Assign the extracted mob animations to the appropriate walk or idle states.
- Note: you will have to edit those animations and remove any root transforms to ensure the animation doesn't override the model's transform. If you don't do this, the mob will walk sideways.