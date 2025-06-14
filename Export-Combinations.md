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

<ul>
  <li><b>Sprite</b>
    <ul>
      <li><b>Head</b> <i>← Layer Group</i>
        <ul>
          <li>bare <i>← Variant</i></li>
          <li>Red</li>
          <li>Blue</li>
        </ul>
      </li>
      <li><b>Torso</b>
        <ul>
          <li>bare</li>
          <li>leather</li>
          <li>iron</li>
        </ul>
      </li>
      <li><b>Hand</b>
        <ul>
          <li>bare</li>
          <li>metal</li>
        </ul>
      </li>
      <li><b>Leg</b>
        <ul>
          <li>bare</li>
          <li>armored</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>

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
