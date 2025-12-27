
<img width="850" height="300" alt="reactor title" src="https://github.com/user-attachments/assets/fe7193f1-0314-4b40-b657-8be63aff26bc" />


# This page is a usage guide for the Croparium reactor core
_This page is currently under construction_

# Basic Properties
## Obtaining
|Materials  | Recipe |
| --- | --- |
| Iron Ingot + Diamond + Nether Star | <img width="260" height="160" alt="反应核心" src="https://github.com/user-attachments/assets/7ad9ccb2-5e46-4e3a-a7f1-bd2994f82919" /> |

## Breaking
The appropriate tool for mining the Reactor Core is a pickaxe. The Reactor Core requires a stone pickaxe or a better-quality pickaxe to mine; otherwise, the mining time will be prolonged and no item will drop.

## Activation
The Reactor Core must be placed on top of a pyramid structure composed of Iron Blocks, Gold Blocks, Emerald Blocks, Diamond Blocks, or Netherite Blocks, similar to the activation method of Beacons.

The pyramid is the required structure to activate the Reactor Core. Pyramids have 4 different levels. The more layers the pyramid has, the wider the effective range of the Reactor Core will be. Using different types of mineral blocks to build the pyramid only serves a decorative purpose; it has no actual effect and does not affect the function of the Reactor Core. If the pyramid is damaged, the Reactor Core will become inactive.

The base level of the activated Reactor Core will be displayed in its interface.

Multiple Reactor Cores can share the mineral blocks underneath them. Merged pyramids do not need to be symmetrical.

Adding blocks to `#minecraft:beacon_base_blocks` allows them to be used as blocks for the Reactor Core pyramid base.

## Functions
### Crop Accelerating and Harvesting
Once activated, the Reactor Core will periodically accelerate the growth of crops from this mod and its add-ons in the surrounding area at a specific frequency. The default cycle is 180 ticks.

If the pyramid base is at level 4, the efficiency of each growth acceleration by the Reactor Core will be doubled.

When the Reactor Core attempts to accelerate the growth of crops from this mod and its add-ons, if the crop is already mature, it will automatically harvest 1 unit of the crop's product and reset the crop to its initial growth stage. If the Auto-Collection Module is not installed, the harvested product will spawn as a dropped item at the crop's coordinates.

#### Modifying the Reactor Core Cycle in the Configuration File

In the configuration file `config/croparium/English Config.json`, you can customize the working cycle of the Reactor Core by modifying the value of "This value determines how frequently the reactor core refreshes, and setting this value too low may cause lag (Default: 180.0)"`. This value should be a positive integer greater than 10.

### Effective Range
The effective range of the Reactor Core is a cuboid area centered on the Reactor Core itself. The distance that this area extends downward and horizontally in all directions depends on the size of the pyramid (see the table below). The calculation formulas are as follows:
- Length/Width: `Base Level × Horizontal Multiplier × 2 + 1`
- Height: `Base Level × Vertical Multiplier × 2 - 1`
- The default Horizontal Multiplier is 6, and the default Vertical Multiplier is 1.

In the configuration file `config/croparium/English Config.json`, you can customize the effective range of the activated Reactor Core by modifying the values of ` "This value determines the horizontal range multiplier when the reactor core takes effect  (Default: 6.0)"` and `"This value determines the vertical range multiplier when the reactor core takes effect  (Default: 1.0)"`.

If the effective range is set to the default values (Horizontal Multiplier = 6, Vertical Multiplier = 1), the corresponding relationship between the pyramid base level and the effective range of the Reactor Core is shown in the table below:

| Pyramid Base Level| Horizontal Radius| Horizontal Side Length| Vertical Height|
| --- | --- | --- | --- |
| 1 | 6 | 13 | 1|
| 2 |  12| 25 | 3|
| 3 | 18 |  37|5 |
| 4 | 24 | 49 | 7|

### Special Properties
In certain versions of Minecraft, an activated Reactor Core will keep the chunk where it is located force-loaded.

## Module System
Expansion modules can be installed in the Reactor Core to enhance its functionality. A single Reactor Core can be equipped with a maximum of 2 modules at the same time.
### Obtaining
|Blank Reactor Module| AutoSmelting Reactor Module |AutoCollecting Reactor Module|
| :---:| :---: |:---:|
| <img width="260" height="160" alt="空白反应模块" src="https://github.com/user-attachments/assets/bae34d1c-be81-429b-a0b6-445b529b1112" /> | <img width="260" height="160" alt="自动熔炼反应模块" src="https://github.com/user-attachments/assets/64adfb56-80da-4d6c-a1cb-eb38084e9b6d" /> |<img width="260" height="160" alt="自动收集反应模块" src="https://github.com/user-attachments/assets/31040b16-c1ff-4e14-a0dd-0ed487327c35" /> |

|Fortune Reactor Module|Experience Reactor Module|Agriculture Reactor Module|
| :---:| :---: |:---:|
|<img width="260" height="160" alt="时运反应模块" src="https://github.com/user-attachments/assets/024abc4d-3f93-45ec-8ee6-43a4a0ac9ce0" />|<img width="260" height="160" alt="经验反应模块" src="https://github.com/user-attachments/assets/3c903965-b1db-46f0-97da-a6b34abf0646" /> |<img width="260" height="160" alt="农业反应模块" src="https://github.com/user-attachments/assets/a34466c5-7b63-4dc7-9344-441947fd5336" />|

### Effects of Installed Modules

#### <img width="16" height="16" alt="module furnace" src="https://github.com/user-attachments/assets/50c0a198-7e64-4c6e-873e-dd8c3ef15a8a" /> AutoSmelting Reactor Module
Automatically converts resources harvested within the Reactor Core's range into their smelted products.

Installing multiple copies of this module has no additional effect.

#### <img width="16" height="16" alt="module gather" src="https://github.com/user-attachments/assets/03a803cb-aee9-4016-82b4-a7031594ff8f" /> AutoCollecting Reactor Module
Automatically collects dropped items within the Reactor Core's range and transports them to the location of the Reactor Core.

Installing multiple copies of this module has no additional effect.

##### Core Barrel
A "Reactor Barrel" can be crafted in any order using a Barrel and an AutoCollecting Reactor Module. When a Reactor Core equipped with an AutoCollecting Reactor Module harvests crops, if there is a Reactor Barrel within a 9×9×5 area centered on the Reactor Core, the Reactor Core will automatically store the collected resources in the Reactor Barrel.

#### <img width="16" height="16" alt="module fortune" src="https://github.com/user-attachments/assets/beaa8eaa-8bd8-4fc9-a703-a4a130ebcca5" /> Fortune Reactor Module
Grants a 1/3 chance to drop an additional unit of the product when harvesting crops.

The effect stacks when multiple copies of this module are installed, with each module calculated independently.

#### <img width="16" height="16" alt="module xp" src="https://github.com/user-attachments/assets/d934493a-a375-47eb-a662-282d9448a109" /> Experience Reactor Module
Generates 3 experience points at the Reactor Core's location each time a mature crop is successfully collected.

When multiple copies of this module are installed, the experience output is tripled compared to the original value, but no resource products will be dropped.

#### <img width="16" height="16" alt="module agriculture" src="https://github.com/user-attachments/assets/abaf01ad-72c1-4773-b1d0-df904302c252" /> Agriculture Reactor Module
_This module has poor compatibility with crops from other mods (e.g., Farmer's Delight)._

Once installed, it can automatically accelerate the growth and harvest products of crops such as Wheat, Carrots, and Potatoes.

It supports synergy with other modules (e.g., when paired with the Auto-Smelting Reactor Module, the harvested products will be the direct result of furnace smelting).




