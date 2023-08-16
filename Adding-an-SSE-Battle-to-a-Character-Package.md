One use of [build patches](https://github.com/squidgy617/BrawlInstallerPlugins/wiki/Build-Patches) included in a character package is to automatically add a battle to SSE mode when the character is installed. In combination with setting a door ID for your character package, you can make it so that installing your character also makes them unlockable in SSE mode through normal play! This guide explains what steps need to be taken to ensure your SSE mods work as expected when included in a character package.

There are a few prerequisites to this guide:
- You must have a build with [Subspace Emissary Ex](https://github.com/Sammi-Husky/BrawlEx/releases), By Kapedani. [P+Ex](https://docs.google.com/document/d/1mAoVGymOkL3FwiMxfEt1V24qxnAWiO8I66G3zlU0ij8/edit#heading=h.weh3o6dvtdmq) comes with this by default, but other builds may require it to be installed manually.
- If you do not already know how to add level content to Subspace Emissary, you should read [this guide](https://docs.google.com/document/d/1sV2OOMpN8RueWW9MU3qsPCyx5NSoPS7sbuQsGDFTWQI/edit#heading=h.20fhpnk1ljj4).

This guide does not cover how to create an SSE level in the first place - see the above guide for how to do that. Instead, this guide covers what specific changes you need to keep in mind for it to work correctly when included as a build patch in a character package, and how to package it up.

# Preventing Conflicts
The first thing to keep in mind when creating an SSE mod intended for a character package is that some values you use need to be unique. The build patch tools have some ability to ensure certain properties, such as bone indexes, are unique, but they are limited. For SSE mods, consider the following.

### Door ID/Index
A typical SSE battle will be added as a door to a stage that exists in vBrawl. When doing this, you have the opportunity to choose your door index. Typically, the door index is just one higher than the previous door index in a given GDOR node. However, this isn't a hard rule - the door index can theoretically be anything.

![image](https://github.com/squidgy617/BrawlInstallerPlugins/assets/25260326/6cd69138-9b43-4e85-b8f1-2788fc1027b6)

_This door has an index of 8, even though there is only one other door with an index of 1. This functions normally in-game._

When choosing your door index, if you think there's a chance the number you're picking might be taken, consider a different one. Alternatively, if you prefer, you can actually change the LevelID, LevelSequenceID, or LevelSegmentID fields to pick something unique, but these should typically match your level so this is not recommended.

### File IDs
When adding to SSE mode, you will find yourself creating stepjumps. Every stepjump has a corresponding GDOR, which typically represents the door you came from to get to it, as well as a File ID, which is a series of hex bytes that represent the name of the file for the level to jump to. When you're configuring your stepjump, you want to make sure your file ID is unique - if not, when someone installs your mod, they may find your stepjump taking them to the wrong location.

The first byte of the file ID typically matches the first byte of the ID of the stage you came from, but with the other bytes, you have more freedom. Each byte consists of two hex digits. Here are the values you can use for the bytes:
- **Byte 1** - Should typically match the stage ID (e.g. Skyworld uses 04)
- **Byte 2** - For a regular stage, can be anything from 00 to 44. For savepoint, set to 45. For a match Vs. Enemies, can be 46 to 4F. For a match Vs. Boss, can be 50 to 59. For a match Vs. Fighter (usually the case for a character package), can be 5A to 63.
- **Byte 3** - This byte can be anything between 00 and 63.
- **Byte 4** - The substage ID, can be anything from 00 to 1A.

Like with a door ID, when choosing these bytes for the file ID, try to choose a combination that isn't likely to already be used in someone's build.

As long as you ensure both the door ID and any referenced file IDs are unique, there should be no conflicts when the patch is installed.

# Setting Fighter IDs
The other thing to keep in mind when configuring your SSE mod is that, during installation, the character being installed may have their ID changed. If you intend to add a Vs. battle with this character, you've likely already set up the IDs for the fighter in whichever location they are fought. Fortunately, when you include a build patch with a character package, it is able to automatically detect and update these IDs during installation.

Ensuring IDs are updated correctly is simple. When creating a character package, you include a set of ExConfigs, each of which ends with an ID. For example, you might have a fighter config of ID B8 named `FighterB8.dat`. To ensure IDs are updated appropriately, all you have to do is make sure that anywhere you specify a fighter, slot, cosmetic, or CSS slot ID, you select the ID matching the config file in the ExConfigs in the character package.

For example, if I have a character package with `FighterB8.dat` included, and I'm creating a Vs. Battle against them, I would set the fighter ID for this Vs. Battle to 0xB8.

![image](https://github.com/squidgy617/BrawlInstallerPlugins/assets/25260326/d286088b-2294-4b7c-9948-262c46e1435b)

_This battle is against a fighter configured with ID 0xB8. If the fighter's ExConfigs are named with ID B8, the IDs here can automatically be updated during character installation._

As long as you follow this simple rule and check a specific box when creating your build patch (see below), your character's IDs should be updated appropriately during installation.

# Creating the Build Patch