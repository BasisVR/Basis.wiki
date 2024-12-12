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

## Animators & Eyes
- The steps above should automatically add an Animator componnent to your Avatar prefab when you pull it in to the Scene.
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

## Jiggles
**To add Jiggle Physics:**

_At the very bottom of 'Basis Avatar' you will find 'jiggle configuration'_
- Click 'Add New Basis Jiggle Strain'

_A new 'Jiggle Strains' dropdown will appear below it, follow the dropdowns until you see settings_

- Ensure to add a 'Root Transform'

Once this is all complete, you should be ready to click 'Create Avatar Bundle'.
If all has been done correctly, you should be prompted with a folder, with 3 files:

**Bundle File**<br>
**Meta File**<br>
&<br>
_dontuploadmepassword_ - Thanks Dooly

# Uploading Your Avatar
This Example uses Google Drive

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