# 🎮 What is UE4SS
As described by their [Github](https://github.com/UE4SS-RE/RE-UE4SS), its a "Lua scripting system platform, C++ Modding API, SDK generator, blueprint mod loader, live property editor and other dumping utilities for UE4/5 games." If this don't make sense, it allows modders to inject code into Unreal Engine 4 games like Escape the Backrooms and these make the mods you play!

## 📦 Downloads
- Download Escape the Backrooms on [Steam](https://store.steampowered.com/app/1943950/Escape_the_Backrooms/)
- From the UE4SS [Github](https://github.com/UE4SS-RE/RE-UE4SS/releases/) download the `UE4SS_Xinput_v2.5.2.zip` zip file
- In our official [Discord](https://discord.gg/UyeNM24tck) download some mods from the `🎨｜mod-downloads` channel
- Download [GE Proton](https://github.com/GloriousEggroll/proton-ge-custom) or use [ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt/releases/tag/v2.8.1) that has a great GUI to do it fast
- Download [Protontricks](https://github.com/Matoking/protontricks) on the GitHub or on [Flathub](https://flathub.org/apps/com.github.Matoking.protontricks)

## ⚙️ Setting Up UE4SS
1. Using ProtonUp-Qt, install the latest version of GE-Proton and follow the guide in its GitHub page (make sure to restart Steam)
2. Open Steam and navigate over to Escape the Backrooms
3. Click on the gear icon and navigate to `Manage > Properties... > Installed Files > Browse...` this will open your file explorer
4. Navigate over to `EscapeTheBackrooms > Binaries > Win64`
5. Unzip the `UE4SS_Xinput_v2.5.2.zip` zip file and enter it
6. Move the contents of the `UE4SS_Xinput_v2.5.2.zip` zip file into the `Win64` folder
7. Open the `UE4SS-settings.ini` file and navigate to the debug section,set `GuiConsoleVisible` to `1`, and `ConsoleEnabled` to `1` 
8. Open the `Mods` folder and open `Mods.txt` and set `BPModLoaderMod` to `1`

## 🍷 Protontricks
9. Once you finish downloading Protontricks open the program
10 Navigate to `Escape the Backrooms: 1943950 > Select the default wineprefix > Run winecfg`
11. Go to the `libraries` tab and add `xinput1_3` as `Windows (Native)`

## 🖥️ Installing Different Mods
Unlike other traditional mods for different games like Minecraft, UE4SS has many types of mods and they are installed in different places. You can find your mod type in `🎨｜mod-downloads` under the tags of the post or in the description of the post.

### 🧠 Logic Mods
1. Navigate to `EscapeTheBackrooms > Content > Paks > LogicMods` if the folder is not there create it
2. Paste your `LogicMod.pak` file in 
3. Start your game and click on the `UE4SS Debugging Tools (OpenGL 3)` popup and on the `BP Mods` tab check if your mod is loaded
4. If the mod is configured correctly it should contain information under the mod tab and maybe the buttons it uses
5. Read the mod post in `🎨｜mod-downloads` for further instructions 

### 🦾 DLL Mods (C++)
1. Navigate to `EscapeTheBackrooms > Binaries > Win64 > Mods` if the folder is not there restart the guide
2. Paste your mod folder `DLLModFolder` into the `Mods` folder (you might need to unzip it), this will contain a folder named `dlls` with the mod's `main.dll` in it. There's other example mods in the folder that show how its done too 
3. In the `mods.txt` add `DLLModFolder = 1` on its own line. Change `DLLModFolder` to the name of the mod folder
4. Download the `UE4SS-cppsdk.dll` from the UE4SS GitHub releases page and put it in the `Mods` folder
5. Start your game and click on the `UE4SS Debugging Tools (OpenGL 3)` popup and check in the console if the mod loaded
6. Read the mod post in `🎨｜mod-downloads` for further instructions

### 📜 Lua Mods 
1. Navigate to `EscapeTheBackrooms > Binaries > Win64 > Mods` if the folder is not there restart the guide
2. Paste your mod folder `LuaModFolder` into the `Mods` folder (you might need to unzip it), this will contain a folder named `Scripts` with the mod's `main.lua` in it. There's other example mods in the folder that show how its done too
3. In the `mods.txt` add `LuaModFolder = 1` on its own line. Change `LuaModFolder` to the name of the mod folder
4. Start your game and click on the `UE4SS Debugging Tools (OpenGL 3)` popup and check in the console if the mod loaded
5. Read the mod post in `🎨｜mod-downloads` for further instructions

### 📦 Installing Patch Paks (Texture Replacement Mods)
1. Navigate to `EscapeTheBackrooms > Content > Paks > ~mods` if the folder is not there create it
2. Paste your `ModName_P.pak` file in 
3. Start your game and check it the mod worked. There’s no drop-down in the menu to check if they worked so these are not supported but you don’t need the UE4SS mod loader for these mods
4. Read the mod post in `🎨｜mod-downloads` for further instructions

## ☕ Video Installation Guide
Video coming soon when I got time :) 

## 📋 Credits
Here's a few people who made this guide and modding for Escape the Backrooms possible
- Giuca002: Writing this guide
- Mythical: Helping with the guide a lot
- Contributors of UE4SS: Their GitHub is [here](https://github.com/UE4SS-RE/RE-UE4SS)