# Wanderer Creator Guide/Documentation

Welcome to the **Wanderer Creator**, a powerful tool designed to help you create custom wanderers (companions) for Mount & Blade II: Bannerlord with ease. This tool allows you to design unique characters, customize their appearance, define their skills and traits, and equip them with specific loadouts, all without needing to write complex XML files manually.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Creating a Project](#creating-a-project)
3. [Saving and Opening a Project](#saving-and-opening-a-project)
4. [Managing Templates](#managing-templates)
    - [Equipment Templates](#equipment-templates)
    - [Skill Templates](#skill-templates)
    - [Trait Templates](#trait-templates)
    - [Body Templates](#body-templates)
5. [Creating Wanderers](#creating-wanderers)
    - [General Info](#general-info)
    - [Assigning Equipment](#assigning-equipment)
    - [Writing Dialogs](#writing-dialogs)
6. [Dependencies](#dependencies)
7. [Exporting Your Mod](#exporting-your-mod)
8. [Closing the Editor](#closing-the-editor)
9. [Testing Your Mod](#testing-your-mod)

---

## Getting Started

To launch the Wanderer Creator:

1.  Start **Mount & Blade II: Bannerlord** with the **Bannerlord Expanded - Wanderer Creator** mod enabled.
2.  In the Main Menu, you will see a new button labeled **"Wanderer Creator"**.
3.  Click this button to initialize the creator environment.

> **Note:** The tool requires the game to run in **Windowed** or **Borderless Windowed** mode to function correctly. If you are in Exclusive Fullscreen mode, the tool will ask you to switch.

<img width="342" height="600" alt="image" src="https://github.com/user-attachments/assets/bce35e7d-3405-4ff2-92bb-21e2b68d7a06" />

---

## Creating a Project

When the tool opens, you'll start on the main interface.

<img width="1130" height="621" alt="image" src="https://github.com/user-attachments/assets/eddf8836-26d5-411a-a33b-38b5634a13b9" />

1.  Go to **File > New Project**.
2.  This will reset the workspace for a fresh mod.
3.  Navigate to the **"Project Info"** tab.


<img width="1121" height="622" alt="image" src="https://github.com/user-attachments/assets/d4608cf7-fe21-4b0e-990b-664940a32621" />

Here you must fill in the essential details for your mod:
*   **Module ID**: A unique identifier for your mod (e.g., `MyCustomWanderers`). **Do not use spaces.**
*   **Project Name**: The display name of your mod.
*   **Version**: Your mod's version number (e.g., `1.0.0`).
*   **Project URL**: (Optional) A link to your mod page (e.g., Nexus Mods).

>   **Note:** For Detected Mod Dependencies, you will only need to worry about it after you design your wanderers. You can ignore it for now.

---

## Saving and Opening a Project
This project uses **.wcproj** as the file extension to identify/save/load your wanderer mod projects. You can share this file with your friends so that they can open your project on their Wanderer Creator tool! 



### Saving a Project

<img width="1120" height="608" alt="image" src="https://github.com/user-attachments/assets/58dc0efb-d904-4a55-aae1-bd306ece081e" />

1.  Click on **File > Save Project** to save a project.
2.  You will be prompted by your file explorer to name your file and choose where to save.
3.  Upon successful saving, this menu will popup!

<img width="240" height="222" alt="image" src="https://github.com/user-attachments/assets/6570d35f-5321-416e-9563-c9cc7dc1f056" />



### Open a Project
1.  Click on **File > Open Project** to open a previously saved project.
2.  You will be prompted by your file explorer to select a **.wcproj** file.
3.  Select the **wcproj** that you want to open and it will appear on the tool instantly! 

<img width="1471" height="540" alt="image" src="https://github.com/user-attachments/assets/ddf47aec-da2a-4827-a605-90ba2eff58a4" />

---

## Managing Templates

Templates allow you to create reusable sets of stats, equipment, and appearances. This is the most efficient way to manage multiple wanderers as wanderers can share the same stats, equipment and even appearances! 

<img width="690" height="94" alt="image" src="https://github.com/user-attachments/assets/32bacf63-155e-4bcd-b342-ae0b107939b0" />

> **Tip**: If you don't have a rough idea of what your wanderers should look like, you can skip to [Creating Wanderers](#creating-wanderers) first and create the templates later.

### Equipment Templates

Navigate to the **"Equipment Templates"** tab. Here you can define loadouts for Battle and Civilian outfits.

1.  **Create a Template**: Click **"New Battle Template"** or **"New Civilian Template"** and give it a unique ID.
>   **Note**: It is best to name your template so that it does not clash with vanilla game or other mods. Ideally you should name it as "ModId_Equip_TemplateName".

<img width="1109" height="605" alt="image" src="https://github.com/user-attachments/assets/5de28dd4-3c32-44d1-b043-74980b380e37" />

2.  **Edit In-Game**: After naming your new equipment template or clicking "Edit Selected" on an existing template:
    *   This will open the actual Bannerlord Inventory screen.
    *   Equip the character with the items you want in this template.
    *   Click **Done** to save the loadout back to the tool.
    *   Click **Cancel** to revert changes and go back to the tool.

<img width="1430" height="600" alt="image" src="https://github.com/user-attachments/assets/2ad46898-2631-496f-9c55-a0ab4d3feace" />

> **Note:** Don't be alarmed when it seems frozen on a black screen. It is just loading all of the game's equipment. Panic only when there is an error or a crash popup!

### Skill Templates

Navigate to the **"Skill Templates"**.

<img width="685" height="512" alt="image" src="https://github.com/user-attachments/assets/c9bd9fe0-7c92-4eff-8666-27344e2100f0" />

1.  Click on **Create New Template** to create a new template or **Edit Skills** to see/edit an existing one.
    * Unlike body equipments, you don't have to worry about conflicting names. Though it is still good practice to follow naming conventions ("ModId_Skill_TemplateName")!
2.  Under the **Skill ID** column, click on the dropdown arrow and select the Skill you want to add.
3.  Under the **Level** column, click and type the number to represent the level of the Skill.
4.  Click on the **save** button once you are done. Closing the menu with the **X** button will not save your changes!

It should look something like this before you save!

<img width="480" height="586" alt="image" src="https://github.com/user-attachments/assets/c9039bbf-c5d3-4585-acc7-0e6c25981a55" />



### Trait Templates

Navigate to the **"Trait Templates"**.

<img width="699" height="289" alt="image" src="https://github.com/user-attachments/assets/c2bc7b9b-c875-4c92-8d87-dc9f042a72ce" />

1.  Click on **Create New Template** to create a new template or **Edit Traits** to see/edit an existing one.
    * Unlike body equipments, you don't have to worry about conflicting names. Though it is still good practice to follow naming conventions ("ModId_Trait_TemplateName")!
2.  Under the **Trait ID** column, click on the dropdown arrow and select the Traits you want to add.
    * For normal wanderers, you will just want to look at **Calculating**, **Generosity**, **Honor**, **Mercy**, **Valor**. The other traits are for advanced modding purposes only.
    * You can the traits and corresponding value on the [Official Wiki](https://mountandblade.fandom.com/wiki/Personality_Traits#List_of_Personality_Traits)
3.  Under the **Value** column, click and type the number to represent the value of the Trait.
4.  Click on the **save** button once you are done. Closing the menu with the **X** button will not save your changes!

It should look something like this before you save!

<img width="405" height="504" alt="image" src="https://github.com/user-attachments/assets/eb096380-78a3-47d1-bd05-098f29e78dcf" />


### Body Templates

The **"Body Templates"** tab allows you to design the physical appearance of your characters using the detailed FaceGen editor in game.

<img width="1109" height="609" alt="image" src="https://github.com/user-attachments/assets/e4377b97-8a9d-4243-a830-5a7653df4e32" />

1.  **Create a Template**: Click **"New Body Template"** and specify if it's for a Male or Female character. (Ticked means female!)
    * Body Min is the key containing YOUR minimum values for every editable part of the body.
    * Body max is the key containing YOUR maximum values for every editable part of the body.
    * The Min and Max defines a range so that the wanderers generated will have a variety of appearances defined by your Min/Max. 
    * If your Min and Max is the same body key, your wanderers will look the same!
2.  **Edit Appearance**: Select the template and click **"Edit Appearance"**.
3.  This launches the in-game **FaceGen** editor (Barber interface).

<img width="1236" height="700" alt="image" src="https://github.com/user-attachments/assets/a9be68bc-c43a-47c7-a2a3-85278b214a30" />

> ^ The FaceGen Editor aka your character designer!

4.  Customize the face, hair, voice and body markings.
    * **Tip:** You can press "ctrl + c" to copy the Body Min/Max property key. If you open the FaceGen editor again to edit another body property, you can press "ctrl + v" to paste and apply the property key you copied earlier! Useful if you want Min and Max to have the same property key.
5.  Click **Done** to save the appearance data.







---

## Creating Wanderers

Now that you have your templates, you can create the actual characters. If you skipped the templates section above, you can still easily create a new one on the go while editing your Wanderer. Look below for more information.

Navigate to the **"Wanderers"** tab.

<img width="863" height="515" alt="image" src="https://github.com/user-attachments/assets/449460e8-05ed-43c8-92e0-e234028af8cd" />

### General Info

1.  Click **"Add New"** to create a blank wanderer entry.
2.  **ID**: A unique internal ID for this character.
3.  **Name**: The name that will appear in-game.
    * {FIRSTNAME} is a placeholder that the game will automatically generate for you, and will be replaced when spawning your wanderers.
    * For example, "{FIRSTNAME} the Great" will create wanderers named like "Axel the Great" and "Cawe the Great".
    * If you don't have the {FIRSTNAME} placeholder and typed an actual name like "Derthert the Dummy", every wanderer generated from this template will be named "Derthert the Dummy" and have no other names.
4.  **Culture**: Select the character's culture (affects voice lines and background).
5.  **Default Group**: Helps the game to classify your wanderer. Infantry? Ranged? Cavalry? Horse Archer?
6.  **Templates**: Use the **"Set..."** buttons to assign Skill, Trait, and Body templates.


<img width="1119" height="622" alt="image" src="https://github.com/user-attachments/assets/39f182ed-2415-4906-9b13-f3ce3b7986da" />

<img width="790" height="262" alt="image" src="https://github.com/user-attachments/assets/833d48c3-1083-4b05-bb06-53a5b8971f9b" />

> **Pro Tip**: You can conveniently create new reusable templates directly from these menus by selecting **"Create New Template"** in the popup dialog. Templates created will show up in the respective template tabs (eg. Skill Templates, Trait Templates etc.).

### Assigning Equipment

Switch to the **"Equipments"** sub-tab for your selected wanderer.

<img width="308" height="27" alt="image" src="https://github.com/user-attachments/assets/49e51e01-5045-45b8-844e-43f83dec0845" />


*   You will see sections for **Civilian Outfits** and **Battle Outfits**.
*   Click **"Add New Set"** ,choose from your existing Equipment Templates (or create a new one on the go).
    * Creating a new equipment here will automatically open the inventory editor. Don't panic!
*   You can assign multiple templates (e.g., 3 different Battle sets) to give the wanderer variety each time they spawn.
*   Just like the other templates, you can also create a new template on the go. **Add New Set > Create New Set** and give it a good name. Refer to [Equipment Templates](#equipment-templates) 1st pointer for equipment template naming conventions.

<img width="1092" height="591" alt="image" src="https://github.com/user-attachments/assets/2153a641-cca2-4fe4-96b6-76e036f59b02" />

### Writing Dialogs

Switch to the **"Dialogs"** sub-tab. Here you define what the wanderer says when met in the tavern.

*   **Intro**: The first greeting.
*   **Backstory A**: Their life story, broken into three parts. A is the first part.
*   **Backstory B**: The second part of their life story.
*   **Backstory C**: The third part of their life story.
*   **Response 1**: First response to Backstory C.
*   **Response 2**: Second response to Backstory C.
*   **Backstory D**: Wanderer has just finished their story, and now trying to get you to hire them.
*   **Generic Backstory**: If the player has met a wanderer of the same type before, game will skip Backstory A-D and provide a shorter backstory text instead (this).

**Important:** For translation/localization purposes, it's highly recommended that you replace {=!} with {=ModId_WanderName_DialogType} so that Wanderer Creator can auto-generate translation files for other modders to translate. 

For example: 

<img width="1038" height="127" alt="image" src="https://github.com/user-attachments/assets/367a910d-db1e-4eb3-8f24-d6d05c7fd46e" />

<br><br>
The below is an example taken from the game on what the dialogs are. {FIRSTNAME} the Bull.

<img width="662" height="481" alt="image" src="https://github.com/user-attachments/assets/e699d939-6e06-47b7-b5b8-46b960354cbc" />
<img width="662" height="485" alt="image" src="https://github.com/user-attachments/assets/937c64a4-7c1f-4354-99be-2dfcac4d8936" />



---

## Dependencies

If you equip items from *other* mods (e.g., Open Source Armory), you need to list them as dependencies so the game loads them first. This helps to warn your players that they should download those mods first before they can use your wanderer mod.

1.  Go to the **"Project Info"** tab.
2.  Click **"Scan Now"** under Detected Mod Dependencies.
3.  The tool will check all your equipment templates and list any required mods.
4.  Leaving **"Auto-scan on Load/Save/Export"** ensures your dependencies is always up to date during saving/export. You won't ever need to touch the **"Scan Now"** button.
5.  Hovering your mouse above the Mod that was detected will show which items are being used.

<img width="749" height="258" alt="image" src="https://github.com/user-attachments/assets/d747ad92-0d05-4dea-a13c-4fc09f31b5a0" />

---

## Exporting Your Mod

Once your project is ready:

1.  Go to **File > Save Project** to save your work file. (Not needed but recommended!)
2.  Go to **File > Export Mod**.
    * Don't panic if it says "Export Failed". It means you forgot to set something important. The error will show what is missing.
3.  Select an output directory. The default is your game's Modules directory, so that it will install automatically to your game.
    * You can change the output directory, but remember to copy and paste the generated mod folder into your game's Module folder so that you can use it in your game!
4.  After confirming your output directory, it will generate and open the exported mod folder that is named after your Module ID (which you defined in the **Project Info** tab).

<img width="859" height="259" alt="image" src="https://github.com/user-attachments/assets/0060508a-a09e-49c7-ba8e-65561ceef894" />

---

## Closing the Editor

Just click the X button on the Wanderer Creator tool. It will return you back to main menu.

---

## Testing Your Mod

This shows the quickest way to see your creations in game using this mod's integration features.

1.  Ensure you have a copy of your exported mod in your game's Modules folder. It should appear in your game launcher's load order. Also make sure it's enabled!
<img width="881" height="588" alt="image" src="https://github.com/user-attachments/assets/198a5167-74ec-435d-ad3a-70b7ccc814aa" />
<br>

2.  Start any campaign (preferably Sandbox as it is the fastest). Quickly setup your character until you load into the world map.
<img width="299" height="350" alt="image" src="https://github.com/user-attachments/assets/69eca608-1213-46e5-8dcc-38864a33f93e" />
<br>

3.  Open the game's console (alt + ~) via your keyboard.
3.  Type in the console "wanderercreator.reveal_all_wanderers" and press (Enter) on your keyboard. This reveals all wanderers and their current location in-game to your encyclopedia.

<img width="653" height="621" alt="image" src="https://github.com/user-attachments/assets/53328e3d-0cc9-416f-b965-b8da6ed483f4" />

4.  Close the game's console (alt + ~) via your keyboard.
5.  Open the game's encyclopedia by pressing (N) via your keyboard.
6.  On the top right of the encyclopedia, search for your wanderers by name. 
    * For example, if your wanderer name is "{FIRSTNAME} the new wanderer", you should search "the new wanderer".

<img width="933" height="600" alt="image" src="https://github.com/user-attachments/assets/9f8ac7cd-852f-47d2-846e-a9f3bb4b23cc" />

7.  Click on any wanderer from the search results. It should show the selected wanderer's location on the top right.

<img width="956" height="600" alt="image" src="https://github.com/user-attachments/assets/b8b90ab6-61e2-44a4-8b0c-f6b6688ac7ab" />

8.  Go to that location and speak to your creation! They should be in the tavern waiting for you.

<img width="1716" height="250" alt="image" src="https://github.com/user-attachments/assets/26a78996-34f9-4119-b579-1034f65c6b95" />
<br><br>

 > **Note:** If you hate using the console, you can open up the mod settings menu (MCM) and click on the *"Reveal Wanderers"* button instead.

---

That is all for my guide! Thanks for reading.
