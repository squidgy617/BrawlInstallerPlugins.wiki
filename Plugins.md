Each plugin can be accessed from the Plugins menu in BrawlCrate by hovering over the "BrawlInstaller Plugins" option. Plugins may prompt the user for input. When plugins prompt the user to enter IDs such as fighter IDs or cosmetic IDs, these IDs can almost always be entered as either a hex value (e.g. "0x21") or an integer value (e.g. "33") - the plugins will convert them as needed.

On first run of any plugin, the user will be prompted to [configure their settings](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Plugins#configure-settings) if they have not done so already.

All plugins attempt to create backups of files that they modify, replace, or delete. These backups are stored in `/Backups/` in the BrawlCrate root directory. The plugins will also create a log of the work they are doing. The most recent log file created by one of the plugins can be found in `/Logs/log.txt` in the BrawlCrate root folder.
<details>
<summary><h1>Configuration</h1></summary>

## Settings
**Usage:** Plugins menu > BrawlInstaller Plugins > Settings
<details>
<summary><b>Summary:</b> Allows the user to configure their build settings and saves these settings to a <code>settings.ini</code> file in the build's root folder.</summary>

***

This plugin opens a form allowing the user to configure build settings. A detailed breakdown of the settings featured on this form can be found [here](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Guide:-Configuring-Settings). After setting configuration is complete, a settings.ini file will be created in the root folder of the build directory.

For a detailed breakdown of the settings configured by this plugin, see the section on the [settings.ini](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Settings#settingsini) file.
</details>

</details>

<details>
<summary><h1>Installer Plugins</h1></summary>

## Install Character
**Usage:** Plugins menu > BrawlInstaller Plugins > Install > Install Character
<details>
<summary><b>Summary:</b> Installs a character into your build and adds them to the roster for all modes the build supports.</summary>

***

This plugin allows you to select the files for a Brawl character packaged in a .zip file and automatically performs all the necessary work to add the character to your build. It is primarily designed for installing brand-new characters to a build, but it also attempts to resolve issues if you attempt to overwrite an existing character within a build as well.

When used, the plugin will first prompt you to select a .zip file of your character package. It will then display a form allowing you to choose between several modes - "Auto", "Fighter IDs", and "All IDs". In "Auto" mode, all IDs will be chosen for you automatically, requiring no further input. In "Fighter IDs" mode, you must enter a fighter ID and cosmetic ID of your choosing. In "All IDs" mode, you will enter the fighter ID and cosmetic ID, as well as IDs for the slot config, cosmetic config, and CSS slot config. All IDs must be in either decimal or hexadecimal format, and if they are not, you will receive an error when you attempt to install. This form also contains a checkbox that you can enable to install the character as a sub character, which requires you to enter a CSS slot ID for the base fighter for which you want the character to be a sub character. If this is enabled, the character will not be added to the roster, and will instead be selected by holding "L" on your base character in standard modes, or by moving the C-stick over the base character in SSE, assuming your build supports these features. Once you have chosen your options, you may click "Install" to begin installation. If any conflicts on the chosen IDs are found, the plugin will inform you as such, allowing you to either cancel or to overwrite.

If "Auto" is selected, the fighter ID and all config IDs will be set to the first available ID, starting with "0x3F". The cosmetic ID will be set to the first available cosmetic ID as well, starting with "52".

If the fighter comes with a franchise icon, it will also ask if you wish to install it and prompt you for a franchise icon ID if you elect to do so. If the user elects not to install a franchise icon, they may enter an alternate franchise icon ID for the fighter to use instead. If the fighter comes with a victory theme, it will also ask if you wish to install it and, if you elect not to, it will ask if you wish to enter an alternative victory theme ID. All IDs can be entered in either hexadecimal (e.g. "0x21") or decimal (e.g. "33") format.

If existing fighter files are overwritten, the plugin will attempt to remove files associated with that fighter ID before installing, though it will not remove existing cosmetics. This should only be used when reinstalling the same character over a specific ID - if you are trying to remove another character and replace them, you should use the "Uninstall Character" plugin first instead. Overwriting an existing character will not account for any redirects in their config files.

If existing cosmetics are overwritten, the plugin will attempt to remove all cosmetics associated with that ID before installing.

If the fighter has the same internal name as an existing fighter, the user will be prompted to either overwrite the files or input a different fighter name. If files are overwritten, the plugin will remove the old files and replace them with the contents of the character package.

If the fighter has the same soundbank ID as one that already exists in the build and you have QuickLava's Sawnd ID Replace Assist and Codes' porting tools, and if you did not select "Auto", you will be prompted to change the soundbank ID for the fighter, in which case you will want to enter the soundbank ID as it would appear in your fighter's config file. In "Auto" mode, this ID is chosen automatically in the event of a conflict. If you elect not to do this, the old soundbank will be overwritten. If you do not have these tools, you may only choose to overwrite, or else installation will be aborted.

If the fighter has the same Effect.pac ID as one that already exists in the build and you have Codes' porting tools, and if you did not select "Auto", you will be prompted to change the Effect.pac ID for the fighter, in which case you will want to enter the Effect.pac ID as it would appear in the fighter's moveset (e.g. "0x2A" as it would appear in "ef_custom2A"). In "Auto" mode, this ID is chosen automatically in the event of a conflict. If you elect not to do this, the old Effect.pac ID will continue to be used, which could create conflicts unless you are just reinstalling an existing character. If you do not have these tools, this part of the process will be skipped and the old Effect.pac ID will always be used.

After the initial setup is finished, the plugin will install the character's files based on the user's [configured settings](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Plugins#configure-settings). Files will be moved to the appropriate destinations in the user's build and modifications will be made to both the fighter files and build files as necessary to add the character to the roster. The fighter will automatically be added to the end of the character select screen if the user's build has a CSSRoster.dat. Cosmetic files such as stock icons and CSPs are imported in alphabetical order, so mod authors should ensure their files are named appropriately.

If you chose "All IDs" in the first prompt, the plugin will ensure all config files have the IDs you entered, and will join them using Ex config redirects.

The installer primarily supports Ex modules currently, but also supports a few other modules, including: Lucario's module, Marth's module, Sonic's module, and Pit's patched Project M module.

If the user has QuickLava's Kirby Hat manager installed, the plugin will add an entry (or modify an existing entry if one exists for the supplied ID) to the EX_KirbyHats.txt file and run the Kirby Hat manager.

If the user has QuickLava's Code Menu fork installed, the plugin will add an entry (or modify an existing entry if one exists for the supplied ID) to the EX_Characters.txt file and run the code menu .exe.

The plugin will also modify certain Gecko codes as needed if it finds them, and at the end it will build the GCT files in the build. The following Gecko codes are modified automatically:
- ThrowN Fix and Throw Release Points v1.1c (Throw Animation Fix) [Magus]
- Lucario Clone Aura Sphere GFX Fix [Dantarion, ds22, DesiacX]
- Kirby Lucario Clone Aura Sphere GFX Fix [ds22, DesiacX, Eon]
- Lucario Clone Aura Sphere Bone ID Fix [Dantarion, ds22, PyotrLuzhin, Yohan1044, KingJigglypuff, Desi]
- Jigglypuff Clone Rollout Bone Fix [codes, DesiacX]
- Jigglypuff Clone Rollout Max Charge GFX Fix [Codes, DesiacX]
- Jigglypuff Clone Rollout SFX Fix [codes, DesiacX]
- Dedede Clones Fix [MarioDox]
- Bowser Clone Fire Breath Bone Fix [KingJigglypuff]
- Classic and All-Star Ending Choice Engine v1.1d [DukeItOut]
- Classic and All-Star Results Music Table [DukeItOut]
- BrawlEX Hold Shield Rewrite v4 Clone Fix [codes, ChaseMcDizzle, HyperL!nk, PyotrLuzhin, ds22, Desi]
- Clone Classic & All-Star Result Data V1.21 [ds22, Dantarion, DukeItOut]

If you choose to install the character as a sub character, the following additional modifications are made:
- Characters are not added to the character select screen.
- The hold shield rewrite code is modified to add an entry for the character.
- The sora_adv_stage.rel file is modified to add a sub character entry.

Once fighter installation has completed, the user will receive a message indicating a successful installation, and then they may use their updated build as they please.

The plugin attempts to back up any files in your build before modifying, replacing, or deleting them, and these backups are then stored in the `/Backups/` directory in your BrawlCrate root folder. If an error occurs during execution, an error message is displayed and the backups are restored automatically. However, any files that were *added* to the build during execution are not cleaned up, so keep that in mind.

**NOTE:** The sub character functionality does not work in SSE mode if you select a base character who already has or is a sub character. For instance, assigning your character as a sub character of Pokemon Trainer or any of his Pokemon will not work. This is a limitation of Subspace Emissary Ex.

</details>

## Install Costume
**Usage:** Plugins menu > BrawlInstaller Plugins > Install > Install Costume
<details>
<summary><b>Summary:</b> Allows you to select cosmetics and costume .pac files and install them into your build as a costume for an existing fighter.</summary>

***

This plugin installs cosmetics and fighter .pac files into a build and makes the necessary changes to add them as a new costume for an existing fighter.

When run, a form will be displayed allowing the user to input the fighter ID, cosmetic ID, and CSS slot config ID of the fighter they wish to add a costume to. Below these, there are buttons the user can use to select CSPs, BPs, stock icons, and fighter .pac files for their costume. Multiple files can be selected at a time, but note that this is intended to be used for costumes with recolors - you shouldn't select completely different costumes in one install, as any cosmetics you choose will be color smashed. All files will be read by the plugin in the order provided by Windows, so it is recommended to put them in alphabetical order before selecting them, otherwise you may have mismatched files.

Once you have chosen your files, you can select "Install". If you did not fill in all file select fields, you will be warned as such, at which point you can either cancel and add the missing files or continue anyway at your own risk. If any of the IDs are not in decimal or hexadecimal format, nothing will happen and the respective erroneous text boxes will turn red.

After you move on, you will be presented with another form which allows you to click through the chosen fighters' costumes using left and right arrow buttons. Costumes are displayed based on the color smash groups of both the fighters' CSPs and their stock icons, so installing a costume should not break color smash groups. You can click through the costumes to find the position where you wish to install your new costume, then select either "Insert Before" to insert your new costume before the currently displayed costume, "Insert After" to insert them after it, or "Replace" to replace it.

Once you have made your decision, the plugin will attempt to install the files and set up a costume at the chosen position. Costume .pac files will be installed with the first available ID not used in the chosen fighters' CSSSlotConfig. Costume .pac files ending in a color listed below will be automatically set to that color internally:
- Red
- Blue
- Yellow
- Green
- Purple
- LightBlue
- Pink
- Brown
- Black
- White
- Orange
- Grey

If a costume .pac file does not end in one of the colors listed, the user will be prompted to select a color for that file instead, using the corresponding CSP as an image.

The plugin will also find any related Final, Result, Entry, MotionEtc, or Etc files for the selected costume .pac files and rename them to match. If you included Kirby hat .pacs for Falco, Donkey Kong, Mewtwo, Olimar, Jigglypuff, or Snake, these will also be renamed to match their corresponding .pac file. Note that these files are grouped with the costume .pac files based on their name, so the name should match _exactly_ other than the added suffix - e.g. if you have FitIke00.pac and want an entry to match it, it should be named FitIkeEntry00.pac - the only difference between these is the "Entry" at the end.

As with the other plugins, the costume installer also creates backups of any files it modifies or deletes.

If Ex configs cannot be found, this plugin will use the FightersList.txt file located in BrawlCrate's CustomLists folder to determine IDs and names instead. In such a case, it will also look for the appropriate `.masq` file in `pf/info/costumeslots` and modify it accordingly. This ensures compatibility with standard Project+ builds. 

Once the installer has completed it's work, you will receive a message indicating as such, at which point the costume should display in the selected position in-game.

</details>

## Install Franchise Icon
**Usage:** Plugins menu > BrawlInstaller Plugins > Install > Install Franchise Icon
<details>
<summary><b>Summary:</b> Allows you to select images and/or a model for a franchise icon and install it into all screens used in your build.</summary>

***

This plugin installs franchise icons to all locations defined for use in a build.

When run, the user is prompted to first select a franchise icon with a black background, then to select one with a transparent background, and finally to select a MDL0 file of their franchise icon. After choosing (or skipping) the files, the user is prompted to enter their desired franchise icon ID. The plugin then installs the selected image and model files to the appropriate locations in the build based on the build settings. If a model file is imported, the transparent background icon will be skipped. If the chosen franchise icon ID is already in use, the user will be prompted to enter a different one.

Once the franchise icons are installed in all locations, the user will receive a message indicating such. To actually use the franchise icon, the user must set a fighter's Ex config to use the chosen franchise icon ID.

</details>

</details>

<details>
<summary><h1>Uninstaller Plugins</h1></summary>

## Uninstall Character
**Usage:** Plugins menu > BrawlInstaller Plugins > Uninstall > Uninstall Character
<details>
<summary><b>Summary:</b> Uninstalls a character completely from your build.</summary>

***

This plugin allows you to enter a fighter ID for a character you wish to uninstall from your build. Like other prompts, the fighter ID can be entered in either hexadecimal (e.g. "0x21") or decimal (e.g. "33") format. The user will also be prompted on whether or not they want to uninstall the fighter's victory theme or franchise icon.

After the user has input their selections, the plugin will attempt to remove all existing files and cosmetics associated with the supplied fighter ID. It will also remove the fighter's entry from CSSRoster.dat if the user's build uses it.

If the user has QuickLava's Kirby Hat manager installed, the plugin will remove any existing entry from EX_KirbyHats.txt and then run the hat manager.

If the user has QuickLava's Code Menu fork installed, the plugin will remove any existing entry from EX_Characters.txt and then run the code menu .exe.

This plugin will also modify the same codes that the "Install Character" plugin does as needed to remove entries added.

After the fighter is successfully uninstalled, the user will receive a message indicating such, and then they may use their updated build as they please.

The plugin attempts to back up any files in your build before modifying, replacing, or deleting them, and these backups are then stored in the `/Backups/` directory in your BrawlCrate root folder. If an error occurs during execution, an error message is displayed and the backups are restored automatically. However, any files that were *added* to the build during execution are not cleaned up, so keep that in mind.
</details>

## Uninstall Costume
**Usage:** Plugins menu > BrawlInstaller Plugins > Uninstall > Uninstall Costume
<details>
<summary><b>Summary:</b> Allows you to uninstall a selected costume from a fighter of your choosing.</summary>

***

This plugin uninstalls cosmetics and fighter .pac files from a build and makes the necessary changes to remove a costume from an existing fighter.

When run, the user will be prompted to enter the fighter ID, cosmetic ID, and CSS slot config ID for the fighter they wish to remove a costume from. Afterward, a form will populate which allows you to click through the chosen fighters' costumes using left and right arrow buttons. Costumes are displayed based on the color smash groups of both the fighters' CSPs and their stock icons, so uninstalling a costume should not break color smash groups. You can click through the costumes to find the costume you wish to uninstall, and then select the "Uninstall" button to remove the costume from your build. The plugin will then attempt to remove all cosmetics and files associated with the costume, as well as update files as needed to remove the costume from the build.

If Ex configs cannot be found, this plugin will use the FightersList.txt file located in BrawlCrate's CustomLists folder to determine IDs and names instead. In such a case, it will also look for the appropriate `.masq` file in `pf/info/costumeslots` and modify it accordingly. This ensures compatibility with standard Project+ builds. 

Once the costume is uninstalled, you will receive a message indicating such, at which point the costume should no longer appear in-game.

</details>

## Uninstall Franchise Icon
**Usage:** Plugins menu > BrawlInstaller Plugins > Install > Uninstall Franchise Icon
<details>
<summary><b>Summary:</b> Allows you to enter a franchise icon ID and have the corresponding franchise icon removed from your build.</summary>

***

This plugin uninstalls franchise icons from all locations defined for use in a build.

When run, the user is prompted to enter their chosen franchise icon ID. The plugin then uninstalls the selected franchise icon from the appropriate locations in the build based on the build settings.

Once the franchise icons are uninstalled in all locations, the user will receive a message indicating such.

</details>

</details>

<details>
<summary><h1>Extraction Plugins</h1></summary>

## Extract Character
**Usage:** Plugins menu > BrawlInstaller Plugins > Extract > Extract Character
<details>
<summary><b>Summary:</b> Prompts you to select a character and directory of your choosing, then extracts a character package from your build of that character at the specified location. This character package can then be modified or installed into other builds as desired.</summary>

***

This plugin allows you to enter a fighter ID for a charater you wish to extract from your build. Like other prompts, the fighter ID can be entered in either hexadecimal (e.g. "0x21") or decimal (e.g. "33") format. The user will then be asked to select a directory to extract the character to.

After the user has input their selections, the plugin will attempt to gather up all assets and settings for the character within the build set in the user's build path. It will read through various files in the build to achieve this.

After the fighter is successfully extracted, the user will receive a message indicating such, and they can use the extracted character package as they please.

**NOTE:** Characters extracted with this plugin will only contain assets present in the build, since it is impossible to create new assets for other build types. To work with builds of all settings, missing assets will need to be added manually.
</details>

## Extract All characters
**Usage:** Plugins menu > BrawlInstaller Plugins > Extract > Extract All Characters
<details>
<summary><b>Summary:</b> Allows you to select a directory, then extracts character packages from your build to that directory for every valid character in the build.</summary>

***

This plugin performs the same tasks as "Extract Character", but it does so for every single valid character in your build. Characters are only considered valid if they have all necessary Ex configs, and the plugin does know how to identify Ex redirects as well.

The user will first be prompted to select a directory to extract the character packages to. Afterward, the plugin will perform the operations used in "Extract Character" on every character in the build.

Once all characters have been extracted, the user will receive a message indicating such, and they can use the extracted character packages as they please.

**NOTE:** This process can take some time. Also note that some vanilla characters might be extracted as well, but since vanilla characters work differently from Ex characters, these are unlikely to work correctly.
</details>

</details>

<details>
<summary><h1>Manager Plugins</h1></summary>

## Manage Music
**Usage:** Plugins menu > BrawlInstaller Plugins > Manage > Manage Music
<details>
<summary><b>Summary:</b> Opens the tracklists form, which allows you to add, edit, and remove tracklists, updating the parameters and .brstm files associated with them. Only supports builds using the modern Project+ tracklist system.</summary>

***

This plugin uses forms with a variety of controls, which are too extensive to detail here. For more detailed information, [see the guide on managing music](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Guide:-Managing-Music).
</details>

## Manage Stages
**Usage:** Plugins menu > BrawlInstaller Plugins > Manage > Manage Stages
<details>
<summary><b>Summary:</b> Opens the stage list form, which allows you to re-order, add, edit, and remove stage slots, updating their cosmetics, parameters, and more. Only supports builds using the modern Project+ stage system.</summary>

***

This plugin uses forms with a variety of controls, which are too extensive to detail here. For more detailed information, [see the guide on managing stages](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Guide:-Managing-Stages).
</details>

</details>

<details>
<summary><h1>Packaging Plugins</h1></summary>

## Package Character
**Usage:** Plugins menu > BrawlInstaller Plugins > Package Character
<details>
<summary><b>Summary:</b> Guides you through the process of selecting all files and entering all necessary values to create a character package for your fighter, then creates the package at a specified location.</summary>

***

This plugin allows you to package a character into a .zip file with the correct directory structure to be installed via the "Install Character" plugin. When run, the plugin will give the user various prompts to browse their computer for files for their character such as cosmetics, EX configs, and other character files. If the user does not have the files requested, they can simply select "Cancel" instead of choosing a file, but users should bear in mind that some files, such as EX configs and fighter files, are essential and not supplying them will make the character package not work properly.

All images packaged with the character should be the size they are expected to be in-game, with the exception of franchise icons which will be resized upon character installation.

When selecting multiple files, they will be read into the plugin in the order that you select them in. The plugin will automatically rename cosmetic files such as stock icons, battle portraits, and CSPs to ensure they are in alphabetical order so the installer plugins will order them correctly.

While the character installer plugin attempts to modify files as needed, users should ensure their .pac files are named using the same name as what is listed in the fighter's FighterConfig file.

For CSPs and stock icons, users will be repeatedly prompted to select files. Each set of CSPs or stock icons selected is considered a group and will be color smashed on installation. Once the user has selected all of the image groups they want they may simply respond "No" to the onscreen prompt to move on to the next section.

If the user has Kirby hat files to package with the fighter, they will be prompted to enter a fighter ID for the Kirby hat. This is the fighter ID that the modded Kirby hat is cloned from, so for example if the Kirby hat is based on Lucario's, it should use Lucario's fighter ID of 0x21. As with most ID fields, this prompt accepts both hexadecimal and decimal formats.

After the user has selected all files, they will be prompted to select an output directory and to enter a name for the file. The character package will be output to the directory chosen by the user as "{name}.zip", where {name} is the name the user entered. They will then receive a message indicated successful package creation, and this .zip can be used with the "Install Character" plugin to install the character to a build.
</details>

</details>

<details>
<summary><h1>Other Plugins</h1></summary>

## Output Fighter Info To Text
**Usage:** Plugins menu > BrawlInstaller Plugins > Output Fighter Info To Text
<details>
<summary><b>Summary:</b> Creates a <code>fighter_info.txt</code> file in <code>BrawlAPI/Resources/BrawlInstaller</code> containing useful IDs for every character in your build.</summary>

***

This plugin will iterate through all of the EX configs in your build and print the fighter ID, name, cosmetic ID, franchise icon ID, soundbank ID, and victory theme ID of each fighter found to a fighter_info.txt file located in your `/BrawlAPI/Resources/BrawlInstaller/` directory in the BrawlCrate root folder. This can be useful if you need a reference for what IDs are available.

All IDs printed are in decimal format except for EffectID, which is printed in hexadecimal format.
</details>

## Restore Backup
**Usage:** Plugins menu > BrawlInstaller Plugins > Restore Backup
<details>
<summary><b>Summary:</b> Allows you to restore a backup of your choosing, restoring all files that were modified or erased during execution of any of the plugins.</summary>

***

This plugin allows you to restore backups created when running the other plugins, such as installing or uninstalling characters. The plugins attempt to create backups of any file they modify, delete, or replace during execution, and these backups can be found in the `/Backups/` folder in your BrawlCrate root directory. The last nine backups are stored - older backups are deleted when one of the plugins attempt to back something up.

When this plulgin is run, it will first check if any backups exist. If they do not, it simply displays a message and ends execution. If backups are found, the user will be displayed a list of options and prompted to enter a number associated with one of the backups in the list. Whichever backup the user selects will be restored to the user's build by copying every file within to it's respective directory into the build. Once execution completes, a message will be displayed indicating such.
</details>

</details>