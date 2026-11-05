### 1. How do I install the mod?
This mod has 2 hard dependencies, both of which must already be installed for this mod to work.
* [REFramework](https://www.nexusmods.com/monsterhunterwilds/mods/93)
* [REFramework Direct2D](https://www.nexusmods.com/monsterhunterwilds/mods/142)

1. Install [REFramework](https://www.nexusmods.com/monsterhunterwilds/mods/93).
2. Install [REFramework Direct2D](https://www.nexusmods.com/monsterhunterwilds/mods/142).
3. Download [this mod](https://www.nexusmods.com/monsterhunterwilds/mods/721) from Nexus Mods.
4. I personally recommend using [Fluffy Mod Manager](https://www.nexusmods.com/site/mods/818) to manage the actual installation. If you choose to manually extract the files and install them yourself, refer to the next section in regards to the correct location of the mod.

***

### 2. How do I manually install the mod?
This is not recommended, but if you really want to install manually you will have to:
1. Open the downloaded mod (`.zip`) file.
2. Go into the `Achievement Progress Tracker` folder inside the archive.
![image](https://github.com/user-attachments/assets/a3812562-fd03-4ea1-b7f9-d707145ba36b)
3. Click on and select the `reframework` folder (only this folder, not any of the other files) and extract into your Monster Hunter Wilds install directory.
![image](https://github.com/user-attachments/assets/b1be6f3a-9f63-40f7-87cd-ad1c638360af)
![image](https://github.com/user-attachments/assets/becc1624-7d9f-4b0b-acba-0153974d7574)


There should be no file conflicts (unless you are updating this mod specifically, which in that case you can replace them all) besides maybe some font files, which you can ignore since they should be the same file.

***

### 3. What files are included with the mod? / Where are the files for this mod?
You can see the full tree of files that are included with the mod below.

```
📦reframework
 ┣📂autorun
 ┃ ┣📜achievement_progress_tracker.lua
 ┃ ┗📂Achievement_Progress_Tracker
 ┃   ┣📜config_manager.lua
 ┃   ┣📜constants.lua
 ┃   ┣📜draw_manager.lua
 ┃   ┣📜language_manager.lua
 ┃   ┣📜sdk_manager.lua
 ┃   ┣📜tracking_manager.lua
 ┃   ┣📜ui_manager.lua
 ┃   ┣📂classes
 ┃   ┃ ┣📜achievement_tracker.lua
 ┃   ┃ ┣📜managed_instances.lua
 ┃   ┃ ┣📂config
 ┃   ┃ ┃ ┣📜achievement_tracking_config.lua
 ┃   ┃ ┃ ┣📜config_data.lua
 ┃   ┃ ┃ ┣📜display_color_config.lua
 ┃   ┃ ┃ ┗📜display_config.lua
 ┃   ┃ ┗📂language
 ┃   ┃   ┣📜achievement_detail_language.lua
 ┃   ┃   ┣📜achievement_language.lua
 ┃   ┃   ┣📜language_data.lua
 ┃   ┃   ┣📜modal_language.lua
 ┃   ┃   ┣📜tracker_language.lua
 ┃   ┃   ┣📜ui_button_language.lua
 ┃   ┃   ┣📜ui_checkbox_language.lua
 ┃   ┃   ┣📜ui_color_picker_language.lua
 ┃   ┃   ┣📜ui_combo_box_language.lua
 ┃   ┃   ┣📜ui_dropdown_language.lua
 ┃   ┃   ┣📜ui_dropdown_size_language.lua
 ┃   ┃   ┣📜ui_header_language.lua
 ┃   ┃   ┣📜ui_language.lua
 ┃   ┃   ┣📜ui_misc_language.lua
 ┃   ┃   ┣📜ui_selector_language.lua
 ┃   ┃   ┣📜ui_slider_language.lua
 ┃   ┃   ┗📜ui_tooltip_language.lua
 ┃   ┣📂enums
 ┃   ┃ ┗📜resource_type.lua
 ┃   ┗📂extensions
 ┃     ┣📜d2d_extensions.lua
 ┃     ┣📜imgui_extensions.lua
 ┃     ┣📜math_extensions.lua
 ┃     ┣📜sdk_extensions.lua
 ┃     ┣📜string_extensions.lua
 ┃     ┗📜table_extensions.lua
 ┣📂data
 ┃ ┗📂Achievement_Progress_Tracker
 ┃   ┗📂languages
 ┃     ┣ 📜de-DE.json
 ┃     ┣ 📜el-GR.json
 ┃     ┣ 📜en-US.json
 ┃     ┣ 📜es-ES.json
 ┃     ┣ 📜es-MX.json
 ┃     ┣ 📜fr-FR.json
 ┃     ┣ 📜it-IT.json
 ┃     ┣ 📜ja-JP.json
 ┃     ┣ 📜ko-KR.json
 ┃     ┣ 📜pt-BR.json
 ┃     ┣ 📜ru-RU.json
 ┃     ┣ 📜th-TH.json
 ┃     ┣ 📜vi-VN.json
 ┃     ┣ 📜zh-CN.json
 ┃     ┣ 📜zh-HK.json
 ┃     ┗ 📜zh-TW.json
 ┣📂fonts
 ┃ ┣ 📜NotoSans-Bold.otf
 ┃ ┣ 📜NotoSansKR-Bold.otf
 ┃ ┣ 📜NotoSansSC-Bold.otf
 ┃ ┣ 📜NotoSansThai-Bold.otf
 ┃ ┗ 📜OFL.txt
 ┗📂images
   ┗📂Achievement_Progress_Tracker
     ┣🖼️0f18f43711c4e9da3613d86de9db805bf9441f58.jpg
     ┣🖼️1e9e0612ec6b1e5d5bc155a30c99cb6a578cef5e.jpg
     ┣🖼️2cdfdb7492d15bcc0918d1cee247e95e7a9273b0.jpg
     ┣🖼️6ea636fdce68821645862756f6917bd3099a7233.jpg
     ┣🖼️10fdc7f671bae8b203d76d728d2ce2d0506fd4cf.jpg
     ┣🖼️19a29baf3cc204ecbba1b03bbd417fc095a8121e.jpg
     ┣🖼️86dac2d987165a8815edaaefecd00edb053bf973.jpg
     ┣🖼️4892108fcf89dec2e32ab155629ab1621c7ecc0d.jpg
     ┣🖼️b7056102c53d59596a8797081cc7c31a39304d51.jpg
     ┣🖼️ba000c3c6d49e99493bc49a64478bd53c043743c.jpg
     ┣🖼️bbf15074c8d8d6e21cab3ccbebb62fc43f33b50f.jpg
     ┣🖼️bce9d2d9ec6ab11405634a04ecd0d2a0f6147466.jpg
     ┣🖼️c3b6b63d98ed79d376c8533a090477e763674c56.jpg
     ┣🖼️c22a0cec096d9a007161db3b3ecd5bc06600b1c6.jpg
     ┣🖼️c3823eeb0df771379c01db04da7bec6fb01af7a7.jpg
     ┣🖼️cd4e28ed9ae42fe93d2e30c7fac88f6fd85c61f6.jpg
     ┣🖼️e2a8d70bfd30df982e7766eb39f3e3d2032a9679.jpg
     ┣🖼️e7da4f45efb6e089c2c4da9219d2029c16fa9fd2.jpg
     ┣🖼️ee560f5141c63b678c2a817e950bc9d453228d90.jpg
     ┗🖼️fedb517d9fc971e72138b220de9df59e049e63b6.jpg
```

***

### 4. Where is the config file located?
You can find the config file here: `.../MonsterHunterWilds/reframework/data/Achievement_Progress_Tracker`

***

### 5. Where are the language files located?
You can find the language files here: `.../MonsterHunterWilds/reframework/data/Achievement_Progress_Tracker/languages`

***

### 6. Where are the font files located?
You can find the font files here: `.../MonsterHunterWilds/reframework/fonts`

***

### 7. Where are the image files located?
You can find the font files here: `.../MonsterHunterWilds/reframework/images/Achievement_Progress_Tracker`

***

### 8. Can I change the way the mod looks or behaves?
Yes! There are a bunch of options in the REFramework UI mod menu that can change the look of the mod as well as how it behaves. See more on the [Configuration](Configuration) wiki page.

***

### 9. Can I change the text or translations?
Yes! This mod uses language resource files to load and display all the text in the menus and notifications. English was the default language for this mod but others whom are native speakers have translated it into their native languages, while the rest have been machine translated with Google Translate so they very likely they not the best translations. See more on the [Language](Language) wiki page.