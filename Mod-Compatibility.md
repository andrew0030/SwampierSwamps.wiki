## ✅ General Compatibility
Swampier Swamps is designed to be compatible with most mods. Since it primarily adds new features to the swamp biome rather than modifying existing ones, it should work seamlessly alongside other mods. Even if another mod changes aspects of the swamp, Swampier Swamps will still inject its additional content without conflict.

The only potential issue arises with swamp trees. 🌳

***

## ⚠️ Swamp Trees and Potential Conflicts
Swampier Swamps introduces **swamp vines**, which are vines that can grow into water. To integrate these properly, the mod **replaces** the vanilla swamp trees with a modified version that includes swamp vines.

If another mod modifies the default swamp trees—such as changing their shape—then only one mod’s version of the trees will take effect, potentially leading to conflicts where one mod’s changes overwrite the other’s.

***

## 🛠️ Resolving Conflicts via Datapacks
Fortunately, most modern mods handle world generation in a **data-driven** way. This means that conflicts between Swampier Swamps and another mod modifying swamp trees can often be **resolved using a datapack**.

By examining the world generation files of Swampier Swamps and the conflicting mod, you can create a custom datapack that merges both mods’ features—for example, allowing custom-shaped trees **with** swamp vines.

***

## 🔧 Example: Combining Swampier Swamps and Terralith Trees

This setup will be a bit more complex than [Modifying Frog Biomes](https://github.com/andrew0030/SwampierSwamps/wiki/Modifying-Frog-Biomes). If you are unfamiliar with creating datapacks, refer to [📂 Creating a Data Pack](https://github.com/andrew0030/SwampierSwamps/wiki/Modifying-Frog-Biomes#-creating-a-data-pack) for basic instructions.

### 📁 Finding the Swampier Swamps JSON
For this example, we will combine **Terralith trees** with **Swampier Swamps' swamp vines**. The [relevant file](https://github.com/andrew0030/SwampierSwamps/blob/main/src/main/resources/data/minecraft/worldgen/configured_feature/swamp_oak.json) in Swampier Swamps is located at:

```
data/minecraft/worldgen/configured_feature/swamp_oak.json
```

> 📝 **Note:** Since we are replacing a vanilla feature, notice how the path is targeting `minecraft:` instead of `swampier_swamps:`.

### 🌱 Understanding Vine Placement
Inside this JSON file, you will find the vanilla `swamp_oak` feature. What we are after is the **vine placement**.

#### 🔹 Vanilla Vine Placement
In vanilla Minecraft, vines are placed using this configuration:

```json
"decorators": [
      {
        "type": "minecraft:leave_vine",
        "probability": 0.25
      }
    ],
```

#### 🔹 Swampier Swamps Vine Placement
Swampier Swamps replaces vanilla vines with **swamp vines**, modifying the configuration as follows:

```json
"decorators": [
      {
        "type": "swampier_swamps:leave_swamp_vine",
        "probability": 0.25,
        "length": 4
      }
    ],
```

> 📝 **Note:** The `length` property is a unique addition from Swampier Swamps. It allows for customizing vine length, with values between **1 and 8**. Taller trees, like **Bald Cypress**, use a length of `8` for longer vines.

### 📂 Locating the Terralith Tree Feature JSONs
To add **swamp vines** to Terralith trees, we first need to find all the relevant tree feature JSON files.  
Based on which mod version is used, **the number of files and their location may vary**, at the time of writing this I found the following files:

```
1.  data/terralith/worldgen/configured_feature/swamp/ice/small/swamp_small.json
2.  data/terralith/worldgen/configured_feature/swamp/ice/small/swamp_special_small.json
3.  data/terralith/worldgen/configured_feature/swamp/orchid/small/swamp_small.json
4.  data/terralith/worldgen/configured_feature/swamp/orchid/small/swamp_special_small.json
5.  data/terralith/worldgen/configured_feature/swamp/orchid/tiny/swamp_special_tiny.json
6.  data/terralith/worldgen/configured_feature/swamp/vanilla/mid/swamp_mid.json
7.  data/terralith/worldgen/configured_feature/swamp/vanilla/mid/swamp_special_mid.json
8.  data/terralith/worldgen/configured_feature/swamp/vanilla/small/swamp_small.json
9.  data/terralith/worldgen/configured_feature/swamp/vanilla/small/swamp_special_small.json
10. data/terralith/worldgen/configured_feature/swamp/vanilla/tall/swamp_giant_tall.json
11. data/terralith/worldgen/configured_feature/swamp/vanilla/tall/swamp_special_tall.json
12. data/terralith/worldgen/configured_feature/swamp/vanilla/tall/swamp_tall.json
13. data/terralith/worldgen/configured_feature/swamp/vanilla/tall/swamp_willow.json
14. data/terralith/worldgen/configured_feature/swamp/vanilla/tiny/swamp_special_tiny.json
```

> 📝 **Note:** Finding the JSON files can be a tedious process, but they are usually located in a **logical** directory based on their function. The number of files you need to modify depends on how many trees you want to update.

### 🔄 Modifying the Terralith Tree JSONs
Just like with the vanilla `swamp_oak` feature, all we need to do is locate where these Terralith trees use the **vine decorator** and replace it with the **Swampier Swamps vine decorator**.

For each tree JSON, look for a section similar to this:

```json
"decorators": [
      {
        "type": "minecraft:leave_vine",
        "probability": 0.25
      }
    ],
```

Replace it with:

```json
"decorators": [
      {
        "type": "swampier_swamps:leave_swamp_vine",
        "probability": 0.25,
        "length": 4
      }
    ],
```

This will allow **Terralith trees** to generate **with swamp vines**, ensuring full compatibility between the two mods! 🌿✨

***

## 🌍 Conclusion: A Universal Approach

In this example, we used **Terralith** as a case study for adding **Swampier Swamps' swamp vines** to custom trees. However, this method is **not limited to Terralith**—you can apply the same approach to any mod that modifies swamp trees.

The key takeaway is understanding how **tree features** are defined in a mod’s `configured_feature` JSON files and replacing the standard `minecraft:leave_vine` decorator with `swampier_swamps:leave_swamp_vine`. Once you locate the right files, the process is straightforward.

Rather than following these steps exactly, use this guide as a **framework** to analyze different mods and adapt swamp vines to any custom tree generation. With some experimentation and tweaking, you can seamlessly integrate **Swampier Swamps' swamp vines** into a variety of mods.