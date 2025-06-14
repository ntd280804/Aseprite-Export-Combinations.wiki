## 📋 Description:
This script allows you to export each individual layer of your Aseprite file into separate image files. It supports:

Exporting as spritesheets or individual images.

Organizing by tags and structured layer groups (e.g., head, torso, legs, etc.).

Features like splitting tags into rows or columns.

## ⚠️ Important Requirements:

No duplicate names between parent layer groups and child tags.

Layers without any associated tag will be skipped.

✅ Only layers that exist within a tag range will be exported.

✅ Layer groups must be clearly structured (e.g., head, torso, etc.).

![Aseprite GUI](https://github.com/ntd280804/Aseprite-Export-Combinations/blob/main/Aseprite.png)

## 🛠️ How It Works:
You can configure:

Output directory.

File name format (e.g., {layergroups}{tagname}{layername})

Export format: PNG, GIF, JPG.

Group separator for nested layer names: -, _, /, etc.

Scale of the exported image.

Options:

Split tags into rows or columns.

Save the original .aseprite file after exporting.

![Configuration of Export](https://github.com/ntd280804/Aseprite-Export-Combinations/blob/main/Configuration.png)