# TicEX Lua API Doc
> **Target Mods**: CC:Tweaked / Tinkers' Construct  
> **Preconditions**: Tinkers' Chestplate with modem modifier + Pocket computer

---

## 📘 Overview
TiCEX provides an extension that allows Tinkers' Construct equipment to connect with a pocket computer via modifiers, notifying ComputerCraft in real time of the player's status and actions.
---



## 📡 イベント一覧

### `player_attack`
- **説明**: プレイヤーがエンティティを攻撃した際に発火します。
- **引数**:
  - `attacker`: プレイヤーの情報テーブル
  - `target`: 攻撃対象のエンティティ情報テーブル

---

### `player_death`
- **説明**: プレイヤーが死亡した際に発火します。
- **引数**:
  - `player`: 死亡したプレイヤーの情報テーブル

---

### `player_tick`
- **説明**: プレイヤーの毎ティックごとに発火します。
- **引数**:
  - `player`: プレイヤーの情報テーブル

---

### `player_hurt`
- **説明**: プレイヤーがダメージを受けた際に発火します。
- **引数**:
  - `source`: ダメージを与えたエンティティの情報
  - `player`: ダメージを受けたプレイヤーの情報

---

### `player_jump`
- **説明**: プレイヤーがジャンプした際に発火します。
- **引数**:
  - `player`: ジャンプしたプレイヤーの情報

---

## 🧍 エンティティテーブル構造

イベントの引数に渡されるエンティティは、以下の構造を持つLuaテーブルです：

```lua
{
  name = "PlayerName",
  uuid = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  pos = {x, y, z},
  getData = function
  getProperties = function
}