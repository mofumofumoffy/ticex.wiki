# TicEX Lua API ドキュメント
> **対象Mod**: CC:Tweaked / Tinkers' Construct  
> **前提条件**: モデム修飾子付きTinkers'装備 + ポケットコンピューター所持

---

## 📘 概要
TicEXは、Tinkers' Construct製の装備に修飾子を通じてポケットコンピューターと連携し、プレイヤーの状態や行動をリアルタイムでComputerCraftに通知する拡張機能を提供します。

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