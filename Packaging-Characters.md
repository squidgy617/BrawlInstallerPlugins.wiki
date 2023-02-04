This serves as a guide for creating character packages using the BrawlInstaller plugin suite.

To start with this guide, you'll first want to follow the installation instructions on the main page. Afterward, open BrawlCrate and navigate to `Plugins > BrawlInstaller Plugins > Package Character`.

If preferred, you can also use this plugin to edit existing character packages. You can find some [here](http://forums.kc-mm.com/Gallery/BrawlView.php?ByUserID=28848&Moderated=All).

# Package Character Form

Upon opening the `Package Character` plugin, you will be presented with the `Package Character` form.

![image](https://user-images.githubusercontent.com/25260326/216789074-84529ca0-711f-4070-b971-6c980a14899f.png)

_Note: this is the form filled in with a character package. When creating a new one, it will look different._

This form has numerous components, which will be detailed below. Also, every control group here has a caption - if you click the caption, you can expand or collapse the entire group.

## Cosmetics

## CSPs and Stocks

This section lets you customize the CSPs and stocks that will come with your character package.

![img](https://user-images.githubusercontent.com/25260326/216789293-98595a1d-1b17-4f31-8116-d09890049143.png)

Controls here include:
- **Groups** - A list of the color-smash groups associated with your character. Any stock icons or CSPs placed into a group will be color smashed together with other stock icons or CSPs in the same group. You should create groups for each separate _costume_ included with your character, and each group should contain the _recolors_ of that costume's cosmetics.
- **Colors** - A list of the individual colors in the group selected in the "Groups" box. Whichever color you select will have its CSPs and stock icons displayed on the right-hand side.
- **CSP** - The CSP for the chosen color. This is the portrait displayed when you select a character on the character select screen.

<p align="center"><img src="https://user-images.githubusercontent.com/25260326/216789746-9fadadcb-86d1-42f8-8e6d-3cb63ba3f2e2.png"></p>

- **HD CSP** - The HD version of the CSP for the chosen color.
- **Stock** - The stock icon for the chosen color. In most builds, this is displayed in battle to represent your stocks. It is also used in other places, such as to denote how many KOs or falls occurred on the result screen.

<p align="center"><img src="https://user-images.githubusercontent.com/25260326/216789771-eed21f3a-e4c7-4c74-addb-0a1d247e31ad.png"></p>

- **HD Stock** - The HD version of the stock icon for the chosen color.

The "Browse" buttons here allow you to choose a .png file to use for the image above them. If you choose only a single image, only the currently selected color will have the image updated. If you choose multiple image files when browsing, the plugin will attempt to update **every** color in the "Colors" list with your newly selected image, starting with the first color in the list. If there are more colors than the number of images you chose, it will only update a number of colors equal to the number of images you selected. If no color is selected, new colors will be created upon selecting images.

This means you can use "Browse" to pick multiple images all at once *or* to simply update a single image, if you prefer.

## BPs

This section lets you customize the battle portraits that will be included with your character package.

![image](https://user-images.githubusercontent.com/25260326/216789720-5b6f736a-5f75-4c65-b72e-a7f5aa05f36f.png)

- **Tabs** - This section has multiple tabs to switch between. At this time, these tabs are "vBrawl", for vanilla-Brawl styled battle portraits, and "REMIX", for battle portraits in the style of PMEX REMIX.

<p align="center"><img src="https://user-images.githubusercontent.com/25260326/216789875-6c0264cc-10da-45a2-a111-09631fff3819.png"><img src="https://user-images.githubusercontent.com/25260326/216789953-d68d609b-4e77-4298-b7fb-2ba482f6c3d4.png"></p>
<p align="center"><i>vBrawl and REMIX style BPs.</i></p>

- **BP List** - A listbox on the left-hand side serves as a list of the BPs being included in the package.
- **BP** - The BP image for the chosen list item. The BP is the battle portrait, and appears on the UI during a match.
- **HD BP** - The HD version of the BP for the chosen list item.
- **BP Name** - The name that appears beneath the battle portrait during a match. This is not used in most modern builds, but is used in vanilla Brawl. REMIX does not use this, so you shouldn't include it on the REMIX tab.

<p align="center"><img src="https://user-images.githubusercontent.com/25260326/216790019-e1494a60-b6fe-410f-bb20-cab10b15c67e.png"></p>

- **HD BP Name** - The HD version of the BP name for the chosen list item.

The browse buttons here work similarly to the browse buttons in the CSPs section - you can select one file to modify the currently selected image, or select multiple to modify multiple images starting from the first.

## CSS Icons

This section lets you customize the character select screen icons that will be included with your character package.

![image](https://user-images.githubusercontent.com/25260326/216790080-2a227058-38d8-4fff-bd2c-518c5b2e2fd4.png)

- **Tabs** - This section has multiple tabs for the different styles of character select screen icons. They are as follows:
    - **vBrawl** - The style of icon used in vanilla Brawl.
    - **PM** - The style of icon used in Project M.
    - **P+** - The style of icon used in Project+.
    - **REMIX** - The style of icon used in REMIX.

<p align="center">
<img src="https://user-images.githubusercontent.com/25260326/216790163-da316add-720e-4f8c-833a-99af57122b0a.png">
<img src="https://user-images.githubusercontent.com/25260326/216790166-dddc42b9-3c02-40a8-93b2-4885bbddb0b0.png">
<img src="https://user-images.githubusercontent.com/25260326/216790170-06d1700e-3ccd-47a2-ab20-6ef6b713573c.png">
<img src="https://user-images.githubusercontent.com/25260326/216790173-e1402116-01fa-4a70-b2a4-dd94c459ce6a.png">
</p>
<p align="center"><i>vBrawl, PM, P+, and REMIX style icons.</i></p>

- **CSS Icon** - The icon that appears on the character select screen.
- **HD CSS Icon** - The HD version of the CSS icon.
- **Name** - The name that appears above the CSS icon on the character select screen. This is typically only used for vBrawl and PM style icons.

<p align="center"><img src="https://user-images.githubusercontent.com/25260326/216790294-c7dddd32-2b26-4ad5-bbb9-e2474f8fa8f2.png"></p>

- **HD Name** - The HD version of the CSS icon name.