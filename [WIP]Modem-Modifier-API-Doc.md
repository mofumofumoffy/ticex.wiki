# TicEX Lua API Doc
> **Target Mods**: CC:Tweaked / Tinkers' Construct  
> **Preconditions**: Tinkers' Chestplate with modem modifier + Pocket computer

---
## Note: This feature is a work in progress and may undergo significant changes in the future!
---

## Overview
TiCEX provides an extension that allows Tinkers' Construct equipment to connect with a pocket computer via modifiers, notifying ComputerCraft in real time of the player's status and actions.
---

## Events
You can retrieve these events from your pocket computer through the `os.pullEvent()` function.


### `player_attack`
- **explanation**: It is triggered when a player attacks an entity.
- **returns**:
  - `attacker(table)`: A Player's info table
  - `target(table)`: A target entity's info table

---

### `player_death`
- **explanation**: It is triggered when a player died.
- **returns**:
  - `player(table)`: Dead player's info table

---

### `player_tick`
- **explanation**: It is triggered with every tick the player makes.
- **returns**:
  - `player(table)`: A Player's info table

---

### `player_hurt`
- **explanation**: It is triggered when the player takes damage.
- **returns**:
  - `source(table)`: Information about the entity that dealt the damage
  - `player(table)`: Information about players who have taken damage

---

### `player_jump`
- **explanation**: It is triggered when the player jumps.
- **returns**:
  - `player(table)`: A Player's info table

---




```
{
  name: string,
  uuid: string,
  pos: {x: number, y: number, z: number},
  health: number,
  maxHealth: number,
  persistentData: number,
  getPersistentData: function,
  getProperties = function,
  getProps = function
}
```

|function|args|returns|description|
|--|--|--|--|
|getPersistentData|-|string|Retrieves the entity's persistentData.|
|getProperties|-|table|Retrieves the function that calls the feature from the equipped Tinker tool.|
|getProps|-|table|An alias for `getProperties`.|