# Wanderer Creator Guide

Welcome to the **Wanderer Creator**, a powerful tool designed to help you create custom wanderers (companions) for Mount & Blade II: Bannerlord with ease. This tool allows you to design unique characters, customize their appearance, define their skills and traits, and equip them with specific loadouts, all without needing to write complex XML files manually.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Creating a Project](#creating-a-project)
3. [Managing Templates](#managing-templates)
    - [Equipment Templates](#equipment-templates)
    - [Skill & Trait Templates](#skill--trait-templates)
    - [Body Templates](#body-templates)
4. [Creating Wanderers](#creating-wanderers)
    - [General Info](#general-info)
    - [Assigning Equipment](#assigning-equipment)
    - [Writing Dialogs](#writing-dialogs)
5. [Dependencies](#dependencies)
6. [Exporting Your Mod](#exporting-your-mod)

---

## Getting Started

To launch the Wanderer Creator:

1.  Start **Mount & Blade II: Bannerlord** with the **Bannerlord Expanded - Wanderer Creator** mod enabled.
2.  In the Main Menu, you will see a new button labeled **"Wanderer Creator"**.
3.  Click this button to initialize the creator environment.

> **Note:** The tool requires the game to run in **Windowed** or **Borderless Windowed** mode to function correctly. If you are in Exclusive Fullscreen mode, the tool will ask you to switch.

[Insert Image - The Bannerlord Main Menu showing the "Wanderer Creator" button]

---

## Creating a Project

When the tool opens, you'll start on the main interface.

1.  Go to **File > New Project**.
2.  This will reset the workspace for a fresh mod.
3.  Navigate to the **"Project Info"** tab.

Here you must fill in the essential details for your mod:
*   **Module ID**: A unique identifier for your mod (e.g., `MyCustomWanderers`). **Do not use spaces.**
*   **Project Name**: The display name of your mod.
*   **Version**: Your mod's version number (e.g., `1.0.0`).
*   **Project URL**: (Optional) A link to your mod page (e.g., Nexus Mods).

[Insert Image - The Project Info tab filled with example data]

---

## Managing Templates

Templates allow you to create reusable sets of stats, equipment, and appearances. This is the most efficient way to manage multiple wanderers.

### Equipment Templates

Navigate to the **"Equipment Templates"** tab. Here you can define loadouts for Battle and Civilian outfits.

1.  **Create a Template**: Click **"New Battle Template"** or **"New Civilian Template"** and give it a unique ID.
[Insert Image - The Equipment Templates tab showing lists of Battle and Civilian templates]

2.  **Edit In-Game**: Select your new template and click **"Edit Selected (In-Game)"**.
    *   This will open the actual Bannerlord Inventory screen.
    *   Equip the character with the items you want in this template.
    *   Click **Done** to save the loadout back to the tool.
    *   Click **Cancel** to revert changes and go back to the tool.

[Insert Image - The In-Game Inventory screen being used to edit a template]

### Skill & Trait Templates

Navigate to the **"Skill Templates"** or **"Trait Templates"** tabs.

*   **Skill Templates**: Define starting skill levels (e.g., One Handed: 150, Athletics: 120).
*   **Trait Templates**: Define personality traits (e.g., Mercy: 1, Honor: -1).

Create a new template, then use the side panel to add skills or traits and set their values.

[Insert Image - The Skill Templates tab showing a list of skills and their values]

### Body Templates

The **"Body Templates"** tab allows you to design the physical appearance of your characters using the detailed FaceGen editor.

1.  **Create a Template**: Click **"New Body Template"** and specify if it's for a Male or Female character.
2.  **Edit Appearance**: Select the template and click **"Edit Appearance"**.
3.  This launches the in-game **FaceGen** editor (Barber interface).
4.  Customize the face, hair, and body markings.
5.  Click **Done** to save the appearance data.

[Insert Image - The FaceGen / Barber interface while editing a body template]

---

## Creating Wanderers

Now that you have your templates, you can create the actual characters. Navigate to the **"Wanderers"** tab.

### General Info

1.  Click **"Add New"** to create a blank wanderer entry.
2.  **ID**: A unique internal ID for this character.
3.  **Name**: The name that will appear in-game.
4.  **Culture**: Select the character's culture (affects voice lines and background).
5.  **Default Group**: Helps the game to classify your wanderer. Infantry? Ranged? Cavalry?
6.  **Templates**: Use the **"Set..."** buttons to assign Skill, Trait, and Body templates.
    *   **Pro Tip**: You can conveniently create new reusable templates directly from these menus by selecting **"Create New Template"** in the popup dialog. Templates created will show up in the respective template tabs (eg. Skill Templates, Trait Templates etc.).

[Insert Image - The Wanderers tab showing the "General & Appearance" sub-tab]

### Assigning Equipment

Switch to the **"Equipments"** sub-tab for your selected wanderer.

*   You will see sections for **Civilian Outfits** and **Battle Outfits**.
*   Click **"Add New Set"** and choose from your Shared Equipment Templates.
*   You can assign multiple templates (e.g., 3 different Battle sets) to give the wanderer variety each time they spawn.

[Insert Image - The Equipments sub-tab showing assigned templates]

### Writing Dialogs

Switch to the **"Dialogs"** sub-tab. Here you define what the wanderer says when met in the tavern.

*   **Intro**: The first greeting.
*   **Backstory**: Their life story, broken into three parts.
*   **Recruitment**: The offer to join the player.
*   **Cost**: How much gold they charge to hire.

[Insert Image - The Dialogs sub-tab filled with text]

---

## Dependencies

If you equip items from *other* mods (e.g., Open Source Armory), you need to list them as dependencies so the game loads them first.

1.  Go to the **"Project Info"** tab.
2.  Click **"Scan Now"** under Detected Mod Dependencies.
3.  The tool will check all your equipment templates and list any required mods.
4.  Checking **"Auto-scan on Load/Save/Export"** ensures this is always up to date.

[Insert Image - The Dependencies section showing detected mods]

---

## Exporting Your Mod

Once your project is ready:

1.  Go to **File > Save Project** to save your work file.
2.  Go to **File > Export Mod**.
3.  Select an output directory. The tool will generate the full folder structure (`SubModule.xml`, `Wanderers.xml`, etc.).
4.  Copy the generated folder to your Bannerlord `Modules` directory and enable it in the launcher!

[Insert Image - The Export Mod dialog or successful export message]
