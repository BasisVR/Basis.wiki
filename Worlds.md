# Creating Your World
## Set up the Unity Editor
- As per the [Getting Started](https://github.com/dooly123/Basis/wiki/Getting-Started#installing-unity) section for installing the latest supported Unity editor version and acquiring the Basis framework.
- Open Unity Hub and add an existing project, choose the extracted/cloned Basis project folder.
- Once the Unity Project has loaded, you can now load your Avatar files:
- Either,
  - Find 'Assets' in the Project hirarchy, inside 'Assets' right click any empty space and select 'Show in Explorer'.
  - Copy in your World files [Mesh/Materials/Textures etc].
- or
  - Import a .unity package containing your files, from the Assets menu, Import Package > Custom Package.
- Bring back the Unity window and allow the import process to finish.

## Minimum Requirements for a functional Basis Scene
- Import your world meshes or create a new 3D object, such as a Plane or Cube. Ensure a Collider is present.
- Create a gameObject, give it a suitable name, on the Inspector click 'Add Component' and find/select the Basis Scene component.

![image](https://github.com/user-attachments/assets/cb323840-90d8-4e66-a717-32c6e2c6f355)

![image](https://github.com/user-attachments/assets/0e03cf92-15ec-4844-aafe-ac4ba8d38a4c)

- At this point you can create another gameObject, name it Spawn, and then place it somewhere in the world that you would like players to spawn in to the world at, or simply use the same gameObject that was created for the Basis Scene component.

![image](https://github.com/user-attachments/assets/86fef879-867e-4311-880d-f6544616ba28)

- Either way, make sure you place the gameObject of your spawn position of choice in to the 'Spawn Point' field and then it will you the transform of that gameObject.

![image](https://github.com/user-attachments/assets/659b8e35-3417-48ce-9134-277eb227a63e)

## Build the AssetBundle
- Choose from the 'Basis' drop-down menu, the 'Build AssetBundle From Scene' option.

![image](https://github.com/user-attachments/assets/2262e3ba-2188-445d-9763-cbebd12b4e1f)

- The results will be opened automatically as shown below.

![image](https://github.com/user-attachments/assets/c4d22f17-5ebd-448e-a9d3-9aa5dec89ba7)

## Test the scene
- Once the AssetBundle has been created then you can load this via the 'BootManager' prefab found at 'Assets > Prefabs > Boot'.

![image](https://github.com/user-attachments/assets/109741ec-3086-4479-8824-3c9f165acac4)

- You can place the location of the new AssetBunndle under the 'Meta URL' & 'Bundle URL' fields, along with the 'Unlock Password' provided in the 'dontuploadmepassword.txt' file generated at in the '/AssetBundles/' directory.

![image](https://github.com/user-attachments/assets/f998b12f-af66-42eb-988e-c5c41cf98e7b)

- Load the 'Initialization' scene from 'Assets > Scenes', and then hit Play.

- You should then load in at the spawn location of your world.