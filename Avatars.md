# Creating Your Avatar
## Set up the Unity Editor
- As per the [Getting Started](https://github.com/dooly123/Basis/wiki/Getting-Started#installing-unity) section for installing the latest supported Unity editor version and acquiring the Basis framework.
- Open Unity Hub and add an existing project, choose the extracted/cloned Basis project folder
- Once the Unity Project has loaded, you can now load your Avatar files:
- Either,
  - Find 'Assets' in the Project hirarchy, inside 'Assets' right click any empty space and select 'Show in Explorer'
  - Copy in your Avatar files [Mesh/Materials/Textures etc]
- or
  - Import a .unity package containing your files, from the Assets menu, Import Package > Custom Package
- Bring back the Unity window and allow the import process to finish

## Import Model
- Find the location of your Avatar model (usually provided in .FBX format).
- Click the file and then navigate to the 'Model' section of the Import Settings window.
- Ensure that 'Red/Write' and 'Legacy Blend Shape Normals' are selected as below.

![image](https://github.com/user-attachments/assets/dd36dce1-2f95-4f78-a71c-88910c62adfb)

- Navigate to the 'Rig' section of the Import Settings window.
- Click the 'Animation Type' drop-down menu and select 'Humanoid', press 'Apply' as shown below.

![image](https://github.com/user-attachments/assets/5268a6d0-c475-4b95-836a-412d981d83e9)

- Afterward the 'Configure' button above 'Apply' is now selectable, click this and then check your bone mappings.

![image](https://github.com/user-attachments/assets/4918e91e-33f6-4221-87e9-719ff99e3579)

- This should show all mandatory bones as selected, make sure this looks correct for your Armature.
- Lastly, click on the 'Head' button in the 'Mapping' window and remove the assignment for the 'Jaw', this is usually incorrect.

![image](https://github.com/user-attachments/assets/a1d2e074-4614-4289-8a7f-f8e5242a1102)

## Skinned Mesh Setup
- There are currently no requirements to name your Avatar's Skinned Mesh as 'Body' or other variantion used on Virtual Platforms.
- If you have multiple skinned meshes, consider pinning them to all use the same reference point on the body, for inheriting light probes in the scene. You can do this by assigning a bone from the Armature (Usually Hips)it to the 'Anchor Override' field.

![image](https://github.com/user-attachments/assets/22cd021c-58d0-4c66-a4bd-b07648d533ec)

- Another consideration for Avatars with multiple Skinned Meshes, is when different bounding box sizes cause individual meshes to pop in and out, whilst the rest of the Avatar is visible to remote viewers, due to frustrum culling.
- You can override the Center X,Y,Z & Extent X,Y,Z values in the section named 'Bounds' at the top of the Skinned Mesh Renderer component, usually it is a good idea to set this the same across the separate Skinnned Meshes.

![image](https://github.com/user-attachments/assets/59d92a67-2374-4a47-a76c-fa82ee486777)

## Basis Avatar Setup
- The steps above should automatically add an Avatar mapping component to your Avatar prefab when you pull it in to the Scene.

![image](https://github.com/user-attachments/assets/9d961dad-0407-45c7-b459-04bac05632d2)

- _You MUST leave the Controller field empty otherwise there may be undesirable results when building your assetbundle._

- On the Parent gameObject of the Avatar | click 'Add Component' | add 'Basis Avatar'

_If you're struggling to find the view ball or indicator for the Eye Position follow these steps:_

- Top Right next to XYZ, click the Eye.
- Enable "Eye Position Gizmo" inside of the 'Basis Avatar' component.

_You should now see a green Gizmo for your eyes, move this up between your eyes, and on the same plane as your eyes_

**Ensure you have assigned each of the following:**
- Animator
- Face Viseme
- Face Blink
- Avatar Name
- Avatar Description

## Jiggles (Optional)
**To add Jiggle Physics:**

_At the very bottom of 'Basis Avatar' you will find 'jiggle configuration'_
- Click 'Add New Basis Jiggle Strain'

_A new 'Jiggle Strains' dropdown will appear below it, follow the dropdowns until you see settings_

- Ensure to add a 'Root Transform'

## Eye & Face Tracking (optional)
***Integrating VRCFT to drive bone rotation via OSC:***

Hai has prepared a fantastic guide which can be found [here](https://docs.hai-vr.dev/docs/basis/avatar-customization/face-tracking) if you would like to add Eye and Face Tracking capability to your Avatar for use in Basis.

## Avoid Duplicate gameObjects
- Ensure that there are **NO** duplicate named gameObjects within the hierarchy of your avatar, including armature, as this will cause your avatar to fail to load after building the AssetBundle

## Build the AssetBundle
- Navigate to the bottom of the Basis Avatar component on your Avatar prefab and select the 'Create Avatar Bundle' button.

![image](https://github.com/user-attachments/assets/d1a13fff-945e-4fa6-821b-950ef10eeda9)

- The results will created under the AssetBundle directory in your project as shown below.

![image](https://github.com/user-attachments/assets/c4d22f17-5ebd-448e-a9d3-9aa5dec89ba7)

## Test the Avatar
- Once the AssetBundle has been created then you can load this via the 'BootManager' prefab found at 'Assets > Prefabs > Boot'.

![image](https://github.com/user-attachments/assets/109741ec-3086-4479-8824-3c9f165acac4)

- You can place the location of the new AssetBunndle under the 'Meta URL' & 'Bundle URL' fields, along with the 'Unlock Password' provided in the 'dontuploadmepassword.txt' file generated at in the '/AssetBundles/' directory.
- Make sure to tick 'Is Local' if the file is not a URL.

![image](https://github.com/user-attachments/assets/ad62077e-5b0b-4bd4-b8f5-e814dd97a80c)

- Load the 'Initialization' scene from 'Assets > Scenes', and then hit Play.

# Uploading Your Avatar
Basis allows you to load an Avatar AssetBundle from a remote URL location, which is also required for other users in a networked session to also load the assets.

In order to support this, you will need to be able to direct link to a remote location, for this example we will use Google Drive

_(Google Drive supports direct link of files up to 100MB due to their Virus Scanning policy)_

Upload the **Bundle File** & **Meta File** to Google Drive, or any hosting provider that allows direct links to files without login.
- Create a Folder on your Drive and set its sharing settings to Anyone with the link.

_Now when you drag your files into this Folder, you will not individually need to set that permission_

- Click the Hamburger Menu on the Top Right of the asset you have just uploaded into the folder.
- Find Share and click Copy Link

_Do this for both files_

_We will need to look into the URL to grab the information we need_

Example:<br>
`https://drive.google.com/file/d/YourIDBringsAllTheLagToMyYard/view?usp=sharing`<br>
We want to copy the unique identifier inside of the URL, and add it to the following:<br>
`https://drive.google.com/uc?export=download&id=`<br>
Example:<br>
`https://drive.google.com/uc?export=download&id=YourIDBringsAllTheLagToMyYard`

Do this for Bundle & Meta File.<br>
**DO NOT UPLOAD YOUR GENERATED PASSWORD FILE OR SHARE IT**

Load up Basis, open the menu select Avatars<br>
Paste the **Meta Link** into the Meta field.<br>
Paste the **Bundle Link** into the Bundle field.<br>
Paste your **SUPER SECRET ENCRYPTED PASSWORD** into the Password field.

Load!
🥱

# Remove Avatars
By default Basis will save the details of Avatars added through the game menu for convenience. After a while this can grow the avatar list or keep old Avatar information, which may not be desirable. To remove this, you can do the following:

- Delete `%appdata%\..\LocalLow\Basis Unity\Basis Unity\VerySafePasswordStore.json`

When you start the game after this step the previously stored Avatars will now be gone.