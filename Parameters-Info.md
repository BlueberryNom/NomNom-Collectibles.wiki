# Gacha Cube Configuration Parameters

_**General Parameters**_

```"EnableDrawAttention"```
- Description: Enables or disables a global feature to draw attention when specific items are spawned.
- Accepted Values: 
  - 1: Enabled (draw attention to spawned items)
  - 0: Disabled

---------------------------------------------------------------------------------------------------------------------------------------------------------

_**Gacha Cube Parameters**_

```"ClassName"```: Specifies the in-game class name of the gacha cube.

```"OpenedItem"```: Specifies the item spawned when the container is opened. If "OpenedItem" is set to an item with attachment slots, spawned items will attach to it. If left empty (""), the Contents spawn directly into the player's inventory. <ins>**Only items that exist within the mod can be used as openitem containers via Gacha Booster Packs.**<ins>

```DropAmount"```: The number of loot pools chosen to drop when the gacha cube is opened.

---------------------------------------------------------------------------------------------------------------------------------------------------------

_**Loot Table Parameters**_

```"GroupName"```: Defines loot tables for items within the gacha cube.

```"Drop_Chance"```: Specifies the relative chance for this group to spawn. The chance is compared to other groups in the same gacha cube. Higher values increase the likelihood of selection.

---------------------------------------------------------------------------------------------------------------------------------------------------------

_**Loot Parameters**_

```"DrawAttention"```: Determines if spawning this item should trigger player notifications globally in chat.
- Accepted Values: 
  - 1: Enabled.
  - 0: Disabled.

```"ShowLocation"```: Decides whether the item's spawn location is revealed to players globally in chat.
- Accepted Values:
  - 1: Reveal location.
  - 0: Hide location.

```"Amount"```:
- -1: max quantity
- Any number specified other than -1 will give the exact amount.
- Items like bandages/ food/ water if specified a value than the amount of uses that were specified are applied.

"```:Classname"```: The in-game class name of the item to spawn.