# 🎨 Aseprite Export Layer × Tag Combinations

Export combinations of layers and tags for modular characters — perfect for Unity!

---

## 📋 Description

This Aseprite script allows you to export each **individual layer** into separate image files. It supports:

- ✅ Export as **spritesheets** or **individual images**
- ✅ Organizing by **tags** and **structured layer groups** (e.g., `Head`, `Torso`, `Leg`, etc.)
- ✅ Splitting tags into **rows** or **columns**

> Great for Unity modular skin systems — easily swap weapons, body parts, effects.

---

## ⚠️ Requirements & Notes

- ⚠️ No **duplicate names** between:
  - Layer groups and child **tags**
  - Layer groups and child **layers**
- ❌ Layers **outside any tag range** will be skipped.
- ✅ All body skins must be inside a **named layer group**.
- ✅ Only layers **inside tags** will be exported.
- ✅ Layer groups should be **well-structured**.

![Aseprite GUI](https://github.com/ntd280804/Aseprite-Export-Combinations/blob/main/Aseprite.png)

---

## 📁 Layer & Tag Structure (Example)

Use this structure for a clean modular export:

{layer_group_name}/{layer_name}/{tag_name}.png

Examples: Character/Body/Idle.png or Weapon/Sword/Attack.png

With this path structure, in Unity, you can easily create ScriptableObjects that mirror these exported paths. This allows for highly flexible and customizable modular components for characters, items, or any other assets, making it simple to swap and combine different parts.

---

## 🛠️ Configuration Options

You can customize the export with the following:

| Option                | Description                                              |
|-----------------------|----------------------------------------------------------|
| 📁 Output Directory    | Where to save the exported files                         |
| 🏷 File Name Format     | Use placeholders: `{layergroups}`, `{tagname}`, `{layername}` |
| 🖼 Format              | PNG, GIF, JPG                                            |
| 🔗 Group Separator     | For nested layer names (`-`, `_`, `/`, etc.)             |
| 🔍 Tag Split Mode      | Choose between splitting tags into **Rows** or **Columns** |
| 🔄 Scale               | Export scale multiplier (1x to 10x)                      |
| 💾 Save Sprite         | Optionally save the original `.aseprite` after export    |

![Export UI](https://github.com/ntd280804/Aseprite-Export-Combinations/blob/main/Configuration.png)

---

## 👨‍💻 Author & Credits

- 🔧 Script by: **Nguyễn Trần Dinh**
- 🧭 Based on: [PKGaspi's Aseprite Scripts](https://github.com/PKGaspi/AsepriteScripts)

---
