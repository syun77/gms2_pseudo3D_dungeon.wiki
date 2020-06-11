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

# obj_Dungeonの概要

|**イベント名**|**概要**|
| :--- | :--- |
| **Createイベント**|ダンジョンに必要な定数の定義。ダンジョンデータの生成|
| **Stepイベント**|プレイヤーの旋回・前進・後退|
| **Drawイベント**|疑似3Dの壁の描画|
| **Draw GUIイベント**|ミニマップの描画|

## Createイベント
Createイベントでは以下のことを行っています

1. ダンジョンで使用する定数とサイズの決定
2. ダンジョンの生成
3. プレイヤーの初期位置と向きを設定

### 1. ダンジョンで使用する定数とサイズの決定

```cpp
// ダンジョンのサイズ (7x9)
dg_width  = 7;
dg_height = 9;

// ミニマップを描画するときのチップあたりのサイズ(px)
minimap_unit = 32;

// 向きの定数
enum eDir {
  None,   // なし
  Left,   // 左
  Top,    // 上
  Right,  // 右
  Bottom, // 下
};

// ダンジョンのチップ情報
enum eChip {
  None, // 何もなし
  Wall, // 壁
};
```

### 2. ダンジョンの生成
`dg_width` `dg_height` をもとに以下の処理でダンジョンを生成しています。

```cpp
// ds_grid で2次元のデータを生成
map = ds_grid_create(dg_width, dg_height);
// 何もない状態に初期化
ds_grid_clear(map, eChip.None);

// 壁を置く
map[# 1, 2] = eChip.Wall;
map[# 2, 2] = eChip.Wall;
map[# 4, 4] = eChip.Wall;
map[# 5, 3] = eChip.Wall;
map[# 4, 2] = eChip.Wall;
```

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/001.png)

### 3. プレイヤーの初期情報の設定
最後にプレイヤーの初期座標と向きを設定しています。

```cpp
// プレイヤーの初期座標を設定
xpos = 0;
ypos = 0;
// 向きを設定
dir = eDir.Left;
```

## Draw GUIイベント
Draw GUIイベントではミニマップの描画を行っています。
![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/002.png)

まずは格子状の線（グリッド）の描画です。

```js
// グリッド線
draw_set_color(c_silver);

// ミニマップのチップあたりのサイズ (px)
var unit   = minimap_unit;

// マップの範囲を決める
var left   = 640; // 左
var top    = 32;  // 上
var right  = left + (dg_width  * unit); // 右
var bottom = top  + (dg_height * unit); // 下

// グリッドを描画
for(var i = 0; i < dg_width+1; i++) {
  var x1 = left + (unit * i);
  var y1 = top;
  draw_line(x1, y1, x1, bottom);
}
for(var j = 0; j < dg_height+1; j++) {
  var x1 = left;
  var y1 = top + (unit * j);
  draw_line(x1, y1, right, y1);
}
```

この記述で、以下のように線が引かれます。

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/003.png)

次に、チップの中身の描画です。

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/004.png)

`map` に格納したダンジョンデータを調べて、`eChip.Wall` であれば壁チップを描画しています。今後、もし階段や敵、アイテムを実装するのであれば色を増やす、もしくはアイコン画像を描画するようにします。

## Stepイベント
