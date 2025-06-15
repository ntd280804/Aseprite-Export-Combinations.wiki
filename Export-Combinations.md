# 🎨 Aseprite Export Layer × Tag Combinations

Export combinations of layers and tags for modular characters — perfect for Unity!

---

## 📋 Description

This Aseprite script allows you to export each **individual layer** into separate image files. It supports:

- ✅ Export as **spritesheets** or **individual images**
- ✅ Organizing by **tags** and **structured layer groups** (e.g., `Head`, `Torso`, `Leg`, etc.)
- ✅ Parsing **tag names** as Parent_Child (e.g., idle_sword, idle_staff)
- ✅ Splitting tags into **rows** or **columns**

> Great for Unity modular skin systems — easily swap weapons, body parts, effects.

---

## ⚠️ Requirements & Notes

- ⚠️ No **duplicate names** between:
  - Layer groups and child **tags**
  - Layer groups and child **layers**
- ⚠️ Tags should follow this format: Parent_Child
  - Example: idle_sword → **Parent tag name** = idle, **Child tag name** = sword
- ❌ Layers **outside any tag range** will be skipped.
- ✅ All body skins must be inside a **named layer group**.
- ✅ Only layers **inside tags** will be exported.
- ✅ Layer groups should be **well-structured**.

![Aseprite GUI](https://github.com/ntd280804/Aseprite-Export-Combinations/blob/main/Aseprite.png)

---

## 📁 Layer & Tag Structure (Example)

To maintain a clean and modular export structure, this script follows the pattern:

LayerGroups/ParentTag/ChildTag/Layer.png

Examples:

- Front Arm/Idle/Sword/Golden.png
- Front Arm/Idle/Staff/Wooden.png
- Head/Idle/Staff/ReadHair.png

## Why This Structure?

This path format is ideal for modular asset pipelines in game engines like Unity, Godot, or Unreal.

It enables:

🔄 Easy swapping of components (e.g., different armors or hairstyles)

🧩 Plug-and-play combination of character parts

📦 Automatic loading using Resources.Load or addressable paths

🛠️ Cleaner ScriptableObject definitions matching asset paths

---

## 🛠️ Configuration Options

You can customize the export with the following:

| Option                | Description                                              |
|-----------------------|----------------------------------------------------------|
| 📁 Output Directory    | Where to save the exported files                         |
| 🏷 File Name Format     | Use placeholders: `{layergroups}`, `{tagname}`, `{layername}` |
| 🖼 Format              | PNG, GIF, JPG                                            |
| 🔗 Group Separator     | For nested layer names (`/`)             |
| 🔍 Tag Split Mode      | Choose between splitting tags into **Rows** or **Columns** |
| 🔄 Scale               | Export scale multiplier (1x to 10x)                      |
| 💾 Save Sprite         | Optionally save the original `.aseprite` after export    |

![Export UI](https://github.com/ntd280804/Aseprite-Export-Combinations/blob/main/Configuration.png)

---

## 👨‍💻 Author & Credits

- 🔧 Script by: **Nguyễn Trần Dinh**
- 🧭 Based on: [PKGaspi's Aseprite Scripts](https://github.com/PKGaspi/AsepriteScripts)

---
