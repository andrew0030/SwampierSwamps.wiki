# Frog Variant System

The Frog Variant System determines which frog variant spawns in a given [biome](https://minecraft.wiki/w/Biome).  
It's important to note that **Swampier Swamps does not change the biomes where frogs naturally spawn**. Just like in vanilla Minecraft, frogs will only spawn in **Swamp** and **Mangrove Swamp** biomes. To obtain other frog variants, you need to **catch a tadpole and bring it to the desired biome**, where it will grow into the corresponding variant.

## How It Works
The system checks each frog variant sequentially and assigns it to a biome if there is a match. Once a variant finds a valid biome, the selected variant will be used for spawning. If multiple variants share the same biome, the one that appears first in the check order will be selected.

### Check Order
The variants are checked in the following order:
1. [White](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#white-frogs)
2. [Orange](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#orange-frogs)
3. [Magenta](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#magenta-frogs)
4. [Light Blue](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#light-blue-frogs)
5. [Yellow](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#yellow-frogs)
6. [Lime](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#lime-frogs)
7. [Pink](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#pink-frogs)
8. [Gray](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#gray-frogs)
9. [Light Gray](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#light-gray-frogs)
10. [Cyan](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#cyan-frogs)
11. [Purple](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#purple-frogs)
12. [Blue](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#blue-frogs)
13. [Brown](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#brown-frogs)
14. [Green](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#green-frogs)
15. [Red](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#red-frogs)
16. [Black](https://github.com/andrew0030/SwampierSwamps/wiki/Frog-Variants-&-Spawning#black-frogs)

### Default Behavior (Vanilla Minecraft)
If no matches are found inside the [swampier swamps frog tags](https://github.com/andrew0030/SwampierSwamps/tree/main/src/main/resources/data/swampier_swamps/tags/worldgen/biome/frog_variants), the system falls back to the default configuration:
- **#spawns_cold_variant_frogs** (for cold biomes)
- **#spawns_warm_variant_frogs** (for warm biomes)
- If the biome is not on either list, the **Temperate (Orange) Frog** is selected as the default variant.

***

# Getting Them With a Command
In order to spawn a frog with a certain variant you simply need to specify the variant when using the `summon` command.  
Here is an example on how a white frog can be spawned:  
`/summon minecraft:frog ~ ~ ~ {variant:"swampier_swamps:white_variant"}`  
For other variants (except the 3 vanilla ones) simply replace _**white**_ with the color you want.  
For the vanilla ones use the vanilla variants:
* `minecraft:temperate` - For the Orange Frogs
* `minecraft:warm` - For the Light Gray Frogs
* `minecraft:cold` - For the Green Frogs

***

# Frog Variants:

Below are the different frog variants and the biomes that determine their appearance when they grow up.

## White Frogs
<img src="https://github.com/user-attachments/assets/10e88711-3a6c-4e27-815a-f56197449f67" alt="White Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Snowy Plains</li>
    <li>Snowy Taiga</li>
    <li>Grove</li>
    <li>Snowy Slopes</li>
    <li>Snowy Beach</li>
  </ul>
</details>

## Orange Frogs

> **Note:** This is the `minecraft:temperate` frog, but with adjusted spawn biomes.

<img src="https://github.com/user-attachments/assets/cde94c3e-ba1a-4ae7-a8a8-6d5f9752cc1f" alt="Orange Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Meadow</li>
    <li>Birch Forest</li>
    <li>Old Growth Birch Forest</li>
    <li>Swamp</li>
    <li>Beach</li>
    <li>Desert</li>
  </ul>
</details>

## Magenta Frogs
<img src="https://github.com/user-attachments/assets/4278a82d-3fe1-494c-a208-7f953885acf0" alt="Magenta Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Mushroom Fields</li>
    <li>Cherry Grove</li>
  </ul>
</details>

## Light Blue Frogs
<img src="https://github.com/user-attachments/assets/2e2b22c0-85e7-4d4a-995f-7130ac584cb5" alt="Light Blue Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Warm Ocean</li>
    <li>Ice Spikes</li>
  </ul>
</details>

## Yellow Frogs
<img src="https://github.com/user-attachments/assets/5124a28c-f8ff-43cb-978c-e6654292b4bd" alt="Yellow Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Badlands</li>
    <li>Wooded Badlands</li>
    <li>Eroded Badlands</li>
    <li>Savanna</li>
    <li>Savanna Plateau</li>
    <li>Windswept Savanna</li>
  </ul>
</details>

## Lime Frogs
<img src="https://github.com/user-attachments/assets/bc3eb8af-d9d5-4d03-9cb9-988c60e234b7" alt="Lime Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Mangrove Swamp</li>
    <li>Lush Caves</li>
  </ul>
</details>

## Pink Frogs
<img src="https://github.com/user-attachments/assets/0c67a796-37d8-4d52-b768-aeb8071304f6" alt="Pink Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Flower Forest</li>
    <li>Sunflower Plains</li>
  </ul>
</details>

## Gray Frogs
<img src="https://github.com/user-attachments/assets/5670fade-1bb0-4711-98ff-2a25f5bb89fc" alt="Gray Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Windswept Gravelly Hills</li>
    <li>Stony Peaks</li>
    <li>Stony Shore</li>
    <li>Windswept Hills</li>
    <li>Windswept Forest</li>
  </ul>
</details>

## Light Gray Frogs

> **Note:** This is the `minecraft:warm` frog, but with adjusted spawn biomes.

<img src="https://github.com/user-attachments/assets/26928461-a63d-4cec-9253-adb09edee498" alt="Light Gray Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Frozen Peaks</li>
    <li>Frozen River</li>
    <li>Jagged Peaks</li>
  </ul>
</details>

## Cyan Frogs
<img src="https://github.com/user-attachments/assets/fcb3ccb2-bf60-4091-ae45-86d4f6cfeaed" alt="Cyan Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Lukewarm Ocean</li>
    <li>Deep Lukewarm Ocean</li>
    <li>Ocean</li>
    <li>Deep Ocean</li>
  </ul>
</details>

## Purple Frogs
<img src="https://github.com/user-attachments/assets/1d57f708-ba7f-48c8-a468-4190698b388d" alt="Purple Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>The End</li>
    <li>End Highlands</li>
    <li>End Midlands</li>
    <li>Small End Islands</li>
    <li>End Barrens</li>
  </ul>
</details>

## Blue Frogs
<img src="https://github.com/user-attachments/assets/ceb50900-e8f3-47ea-bd37-3ad7b778430c" alt="Blue Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Cold Ocean</li>
    <li>Deep Cold Ocean</li>
    <li>Frozen Ocean</li>
    <li>Deep Frozen Ocean</li>
  </ul>
</details>

## Brown Frogs
<img src="https://github.com/user-attachments/assets/a591f13d-ea12-4c05-91b5-d8d66ebe74a3" alt="Brown Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Old Growth Pine Taiga</li>
    <li>Old Growth Spruce Taiga</li>
    <li>Taiga</li>
    <li>Dripstone Caves</li>
  </ul>
</details>

## Green Frogs

> **Note:** This is the `minecraft:cold` frog, but with adjusted spawn biomes.

<img src="https://github.com/user-attachments/assets/841ef71f-d7ec-4cb4-b809-8ace0649bb6f" alt="Green Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Forest</li>
    <li>Plains</li>
    <li>River</li>
  </ul>
</details>

## Red Frogs
<img src="https://github.com/user-attachments/assets/2ab19441-9167-4577-8ca3-29600d83367f" alt="Red Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Jungle</li>
    <li>Sparse Jungle</li>
    <li>Bamboo Jungle</li>
  </ul>
</details>

## Black Frogs
<img src="https://github.com/user-attachments/assets/e98146df-37b9-42f6-85bb-0d6a08f62c85" alt="Black Frog Image" width="300" loading="lazy">

<details>
  <summary><strong>Vanilla Biomes</strong></summary>
  <ul>
    <li>Deep Dark</li>
    <li>Dark Forest</li>
  </ul>
</details>