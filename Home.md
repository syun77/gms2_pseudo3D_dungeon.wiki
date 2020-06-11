# 概要
このページでは TestDungeon のコードと仕組みについて解説します。

# プロジェクト構成

```
 TestDungeon
  +-- objects
  |    +-- obj_Dungeon: ダンジョン制御オブジェクト
  |
  +-- rooms
  |    +-- rm_Main: ダンジョンのルーム（obj_Dungeonのみ配置)
  |
  +-- scripts
       +-- dg_draw_wall_from_array: 配列情報から壁を描画する
       +-- dir_get_viewtbl: 向きから視界範囲を取得する
       +-- dir_to_rot: 向きに対応する角度を取得する
       +-- dir_to_vec: 向きの対応するベクトルを取得する
       +-- dir_turn: 現在の向きを旋回した方向に対する新しい向きを取得する
```

# コード解説
## obj_Dungeonの概要

* Createイベント：ダンジョンに必要な定数の定義。ダンジョンデータの生成
* Stepイベント：プレイヤーの旋回・前進・後退
* Drawイベント：疑似3Dの壁の描画
* Draw GUIイベント：ミニマップの描画

### Createイベント
Createイベントでは以下のことを行っています

1. ダンジョンで使用する定数とサイズの決定
2. ダンジョンの生成
3. プレイヤーの初期位置と向きを設定

#### 1. ダンジョンで使用する定数とサイズの決定

```js
// dungeon size.
dg_width  = 7;
dg_height = 9;

minimap_unit = 32;

// direction.
enum eDir {
	None,
	Left,
	Top,
	Right,
	Bottom,
};

enum eChip {
	None,
	Wall,
};
```
