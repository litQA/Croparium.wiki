# This Page details the growing environment requirements and growth mechanisms of mod crops
_Some readers may find it difficult to understand certain specialized content on this page._

The crop entities of the "Ore Planting Technology" mod share similarities but are not entirely identical to the growth mechanisms of the original farmland crop entities. The growth rates of both types of crops are associated with the state of surrounding farmland blocks. However, the key differences are as follows: the growth determination of mod crops is not affected by the occupation of other adjacent crop entities, and their growth rate is constrained by environmental conditions within a 27-block range (3×3×3 cubic area) surrounding the crop, rather than the 9-block range (3×3 planar area) of the original crops. In addition, unlike the original crops, the crops of this mod can grow normally under any light level without meeting the minimum light threshold requirement. Furthermore, the mod crops must be planted on the corresponding type of farmland to survive.

When the mod-specific farmland blocks (hereinafter referred to as mod farmland) trigger an update, they will synchronously invoke the growth determination logic of the crops above them. This is a design consideration of the mod based on performance optimization: farmland blocks inherently rely on the game's random ticks to determine the switch between moist states or degradation back to the original blocks. Therefore, the mod migrates the random-tick-driven growth update logic of crops to the block update process of mod farmland. This means that the crops of this mod are no longer directly driven by the game's random ticks for updates. However, to conform to the conventional narrative paradigm of crop mechanisms, this article still uses the expression of "crop random tick update".

In summary, the growth of the mod crops complies with the following principles:

- Mod crops must be planted on the corresponding farmland to survive. Players cannot plant crops on mismatched farmland.

- Crops planted on mismatched farmland will be destroyed after a random tick update.

- Crops have a probability to advance one growth stage during a random tick. The changes in "growth speed" mentioned below actually refer to the changes in this probability.

- Crops require random ticks to grow, which means that the game rule randomTickSpeed must be greater than or equal to 1 for crops to grow.

- In Java Edition, crops will only grow if they are within a 128-block range of a player.

- The more mod farmland there is within the 3×3×3 cubic area centered on the crop, the faster the growth speed will be.

- Within the aforementioned farmland range, the more soaked farmland there is, the faster the growth speed will be.

## Farmland Conditions

The mod crops must be planted on the corresponding farmland blocks to grow and survive normally. The types of embryo shards required for synthesizing farmland blocks, crop entities themselves, and seeds are completely consistent with those consumed during the ripening stage. For example, the Overworld mineral crops must be planted on Overworld farmland blocks; their seeds are synthesized using Overworld embryo shards, and the same type of Overworld embryo shards are also used as ripening materials.

Right-clicking the corresponding base blocks with designated tools can reclaim and generate the exclusive farmland blocks. The reclaiming tools required for different types of farmland vary: for example, Overworld farmland, Nether farmland and some other types can be reclaimed using any pickaxe; while Biomass farmland requires any shovel for reclaiming.

Different farmland blocks require different fluids to activate the soaked state. Most farmland blocks follow the same mechanism as the original farmland and can maintain the soaked state if there is a water block within a horizontal radius of 4 blocks. However, Nether farmland, Biomass farmland and Tough farmland need lava fluid to activate the soaked state. Sweet farmland requires sweet fluid for soaking, such as honey fluid and royal jelly fluid from the Bomblezone mod; the mod also provides "oversweet water" for soaking Sweet farmland.

The following lists the specific farmland types included in each farmland category, along with their corresponding reclaiming base blocks, required tools, and exclusive fluids for activating the soaked state.

### Overworld Mineral Crops - Overworld Farmland
- Right-clicking common Overworld stones (such as Cobblestone, Granite, Tuff, etc.) with any pickaxe can reclaim "Overworld Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_overworld` are regarded as "Overworld Farmland".
- It needs water within a horizontal radius of 4 blocks to maintain the soaked state.

<img width="850" height="80" alt="主世界农田" src="https://github.com/user-attachments/assets/02c257b9-cf94-45d4-b383-a85731c915d0" />


### Nether Mineral Crops - Nether Farmland
- Right-clicking common Nether stones (Blackstone, Basalt) with any pickaxe can reclaim "Nether Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_nether` are regarded as "Nether Farmland".
- It needs lava within a horizontal radius of 4 blocks to maintain the soaked state.

<img width="850" height="80" alt="下界农田" src="https://github.com/user-attachments/assets/6e206177-a164-4c46-acb8-5c1839154ada" />


### End Mineral Crops - End Farmland
- Right-clicking End Stone with any pickaxe can reclaim "End Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_end` are regarded as "End Farmland".
- It needs water within a horizontal radius of 4 blocks to maintain the soaked state.

### Biomass Crops - Biomass Farmland
- Right-clicking Soul Sand, Soul Soil or Crawling Earth with any shovel can reclaim "Biomass Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_biomass` are regarded as "Biomass Farmland".
- It needs lava within a horizontal radius of 4 blocks to maintain the soaked state.

### Tough Meterial Crops - Tough Farmland
- Right-clicking Obsidian, Crying Obsidian, Dead Rock and their variants with a Diamond or Netherite Pickaxe can reclaim "Tough Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_tough` are regarded as "Tough Farmland".
- It needs lava within a horizontal radius of 4 blocks to maintain the soaked state.

### Marine Resource Crops - Marine Resource Farmland
- Right-clicking Prismarine or Dark Prismarine can reclaim "Marine Resource Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_marine` are regarded as "Marine Resource Farmland".
- It needs to be adjacent to water to maintain the soaked state.

### Sweet Crops - Sweet Farmland
- Right-clicking Honeycomb Blocks with any pickaxe can reclaim "Sweet Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_sweet` are regarded as "Sweet Farmland".
- It needs oversweet water, honey fluid or royal jelly fluid within a horizontal radius of 4 blocks to maintain the soaked state.
- Royal jelly fluid has a higher priority than other fluids for soaking Sweet Farmland.
- Farmland soaked with royal jelly fluid will double the crop growth efficiency additionally.

### Aether Mineral Crops - Aether Farmland
- Right-clicking Holy Stone with any pickaxe can reclaim "Aether Farmland".
- Blocks tagged with `#cp_lib:farmland_dimension_aether` are regarded as "Aether Farmland".
- It needs water within a horizontal radius of 4 blocks to maintain the soaked state.

## Growth Mechanisms
All crops planted on the farmland share the same set of growth mechanisms in the mod, which calculate the growth speed based on the state of surrounding farmland. These crops all call the same method.

### Growth Speed

#### Preconditions

The calculation logic of growth speed is controlled by the global variable `CpLibModVariables.surroundFarmlandAffectRate`.

This variable can be modified by reading the configuration item `"This value determines whether the condition of surrounding farmland will affect the growth rate of crops (Default: true)"` in the configuration file `config/croparium/English.json`, or the item `"该数值决定周围耕地状态是否会影响作物的生长速率 (默认: true)"` in `config/croparium/中文配置.json` (the Chinese configuration file needs to be enabled).

This means that users can enable or disable the environment-based dynamic calculation process by modifying the configuration file on the server side.

If this switch is set to `false`, the growth speed will be directly set to the fixed value of 70, skipping all environmental detection logic.

#### Calculation Method

Each crop's growth speed is determined according to the surrounding environment, calculated in the following way:

- The initial growth speed value is 22.
- If the farmland under the crop is soaked, the growth speed increases by 24; if it is dry unsoaked farmland, the growth speed decreases by 3.
- Within the 3×3×3 cube centered on the crop plant, each soaked farmland block increases the growth speed by 3, while each dry unsoaked farmland block increases the speed by 1. A maximum of 18 farmland blocks can be counted in this way, with soaked farmland blocks being prioritized.
- The value range of the growth speed is [20, 100].

It can be concluded that soaked farmland can accelerate crop growth, and reclaiming new farmland around crops can also speed up their growth.

Crop growth is driven by the random ticks of the farmland below them. During each random tick, the crop has a probability of [1-(20/s)²] to advance one growth level, where s represents the growth speed.

The default crop growth cycle is divided into 9 growth levels, corresponding to 3 visual growth stages. The transition between stages depends on 2 key growth thresholds. By default, these thresholds act on the nodes where the growth level jumps from level 4 to level 5 and from level 8 to level 9 respectively, which are crucial for stage switching.

When crops are initialized by planting seeds, the growth level is set to level 0 by default, entering the initial growth cycle.

#### Customizing Growth Stage Level Span via Configuration File

It is supported to customize the growth level span corresponding to each visual growth stage through parameters in the configuration file.

This can be achieved by modifying the configuration key `"This value determines how fast the crop grows, bigger the value is, slower the crops grow (Default: 3.0)"` in `config/croparium/English.json`, or the key `"该数值决定作物成长快慢，数值越大，作物成长速度越慢 (默认: 3.0)"` in `config/croparium/中文配置.json` (the Chinese configuration file needs to be enabled).

This parameter indirectly regulates the length of the growth cycle by setting the base number of levels contained in a single stage. For example: when this parameter in the configuration file is set to the default value of 3, the growth level span corresponding to each visual growth stage is 4 levels (the level intervals are continuously distributed). 

The value of this configuration parameter is negatively correlated with crop ripening efficiency. The larger the parameter value, the more growth levels a single stage covers. Therefore, the more growth accumulation is required for crops to reach the mature level from the initial level, resulting in a longer ripening cycle.

### Ripening Behavior

Specific embryo shards have a ripening correlation with the corresponding mod crops. Only when the embryo shards matching the crop type are used can the ripening logic be triggered.

#### Ripening By Hand

After applying the matching type of embryo shards to the mod crops, the crop's growth level will increase randomly, following a specific probability distribution: there is a 20% probability of increasing by 1 level or 3 levels, and a 60% probability of increasing by 2 levels. When the growth level gain triggered by the ripening operation reaches the growth threshold, the stage locking logic will be executed, and the excess part of the increased levels will not be included in the growth progress calculation of the next stage. Example: when the current growth level of a crop is 4 (at the critical state of the first growth threshold), performing the ripening operation will only complete the stage transition regardless of the value of the level increase triggered by this ripening, and the final growth level of the crop will be fixed at 5, with the excess part not being recorded.

The manual ripening function can be enabled or disabled by modifying the configuration key `"This value determines whether the corresponding crop can be ripened using embryo shards (Default: true)"` in `config/croparium/English.json`, or the item `"该数值决定是否可以用矿芯碎片催熟对应作物 (默认: true)"` in `config/croparium/中文配置.json`. Users can independently adjust the availability of this function according to the mod operation requirements on the server side.

### Dispenser-driven Ripening

There is a certain difference between this mechanism and the single-block directional ripening mechanism of the original dispenser loaded with bone meal. 

In this mod, after a dispenser is loaded with matching type of embryo shards, it can perform ripening operations on all mod crops matching the embryo shard type within a 16-block range in front of the dispenser, instead of the single-block ripening in the original mechanism.