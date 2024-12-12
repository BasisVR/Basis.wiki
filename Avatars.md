# Creating Your Avatar
## Set up the Unity Editor
- As per the [Getting Started](https://github.com/dooly123/Basis/wiki/Getting-Started#installing-unity) section for installing the Unity editor, please obtain the latest supported version required by the project.
- Once Installed, go to Installs, click the Gear Icon of the one installed.
- Select Add Modules
- Add "Windows Build Support (IL2CPP)" to project via the "Add modules"
- Create a Universal 3D project.
- Copy in Avatar Files [FBX/Materials/etc]
- Visit https://github.com/dooly123/Basis | Select 'Code' dropdown then **Download ZIP**.
- Unpack ZIP to any folder or destination you like.
- In Unity Project find 'Assets' | Inside 'Assets' right click any empty space and select 'Show in Explorer'

_This should bring you to your projects folder where you will see a list of folders | Assets, Data, Images, etc_

- Copy contents of the unpacked ZIP into this main folder, NOT the 'Assets' Folder.

_It may prompt you to overwrite some data, do so_
- Restart Unity Project if you haven't already

## Animators & Eyes
- Add Animator Component to Parent Object
- On the Parent Object of the Avatar | click 'Add Component' | add 'Basis Avatar'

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