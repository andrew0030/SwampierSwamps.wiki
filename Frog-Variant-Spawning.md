# Frog Variant System

The Frog Variant System determines which frog variant spawns in a given [biome](https://minecraft.wiki/w/Biome).

## How It Works
The system checks each frog variant sequentially and assigns it to a biome if there is a match. Once a variant finds a valid biome, it is used for spawning. If multiple variants share the same biome, the one that appears first in the check order will be selected.

### Check Order
The variants are checked in the following order:
1. [White](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variant-Spawning#white-frogs)
2. [Orange](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variant-Spawning#orange-frogs)
3. [Magenta](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variant-Spawning#magenta-frogs)
4. Light Blue
5. Yellow
6. Lime
7. Pink
8. Gray
9. Light Gray
10. Cyan
11. Purple
12. Blue
13. Brown
14. Green
15. Red
16. Black

### Default Behavior (Vanilla Minecraft)
If no matches are found inside the [swampier swamps frog tags](https://github.com/andrew0030/SwampierSwamps/tree/main/src/main/resources/data/swampier_swamps/tags/worldgen/biome/frog_variants), the system falls back to the default configuration:
- **#spawns_cold_variant_frogs** (for cold biomes)
- **#spawns_warm_variant_frogs** (for warm biomes)
- If the biome is not on either list, the **Temperate (Orange) Frog** is selected as the default variant.

***

# Frog Biomes:

## White Frogs
<img src="https://github.com/user-attachments/assets/10e88711-3a6c-4e27-815a-f56197449f67" alt="White Frog Image" width="300">

### Vanilla Biomes:
* Snowy Plains
* Snowy Taiga
* Grove
* Snowy Slopes
* Snowy Beach

## Orange Frogs

## Magenta Frogs
<img src="https://github.com/user-attachments/assets/4278a82d-3fe1-494c-a208-7f953885acf0" alt="Magenta Frog Image" width="300">

### Vanilla Biomes:
* Mushroom Fields
* Cherry Grove
