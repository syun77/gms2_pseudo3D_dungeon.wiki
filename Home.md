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
Createイベントの最後の部分では、プレイヤーの初期座標と向きを設定しています。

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
Stepイベントではプレイヤーの移動に関する処理を行っています。

1. 向きの旋回
2. 前進 or 後退

### 1.向きの旋回
旋回するコードは以下の通りです。

```js
if(keyboard_check_pressed(vk_left)) {
  // 左キーで左を向く.
  dir = dir_turn(dir, true);
}
else if(keyboard_check_pressed(vk_right)) {
  // 右キーで右を向く.
  dir = dir_turn(dir, false);
}
```

`dir_turn()` では以下の記述で回転方向に対応する新しい向きを返しています。

```js
/// @description 回転させた向きを取得する.
/// @param dir 現在の方向 (eDir)
/// @param is_left 左を向くかどうか
/// @return 新しい方向 (eDir)
var dir = argument0; // 現在の方向
var is_left = argument1; // 左を向くかどうか

if(is_left) {
  // 左に旋回
  switch(dir) {
  case eDir.Left:  return eDir.Bottom;
  case eDir.Top:   return eDir.Left;
  case eDir.Right: return eDir.Top;
  default:         return eDir.Right;
  }
}
else {
  // 右に旋回
  switch(dir) {
  case eDir.Left:  return eDir.Top;
  case eDir.Top:   return eDir.Right;
  case eDir.Right: return eDir.Bottom;
  default:         return eDir.Left;
  }
}
```

### 2.前進・後退
Stepイベントの後半で、プレイヤーの前進・後退を行っています。

```js
var xnext = xpos; // 移動先の座標(X)
var ynext = ypos; // 移動先の座標(Y)
if(keyboard_check_pressed(vk_up)) {
  // 前進する.
  var vec = dir_to_vec(dir); // 移動量を取得する.
  xnext += vec[0];
  ynext += vec[1];
}
else if(keyboard_check_pressed(vk_down)) {
  // 後ろに進む.
  var vec = dir_to_vec(dir); // 移動量を取得する
  xnext -= vec[0]; // 移動方向が逆になる.
  ynext -= vec[1]; // 移動方向が逆になる.
}

// 移動するかどうかをチェックする.
if(xpos != xnext or ypos != ynext) {
  // 前フレームと座標が異なるので移動する
  if(0 <= xnext and xnext < dg_width and 0 <= ynext and ynext < dg_height) {
    // 移動先がダンジョンマップの領域内なので移動可能
    var v = map[# xnext, ynext];
    if(v != eChip.Wall) {
      // 壁でなければ移動可能
      xpos = xnext;
      ypos = ynext;
    }
    else {
      // 移動不可.
      show_debug_message("opps!");
    }
  }
}
```

まず、上キー or 下キーの入力があった場合には `dir_to_vec()` で移動量を取得し、`xnext / ynext` に移動量を加算します。
そして現在の座標と移動先の座標を比較し、値に更新があった場合には移動判定を行います。

1. xnext / ynext が ダンジョンマップの領域内に存在するか
2. xnext / ynext のチップが `eChip.Wall` (壁) でないかどうか

上記2つの条件を満たした場合のみ移動処理を行います。
もし、階段やアイテム、敵などのギミックを実装する場合は、この移動後に何らかの判定処理を行う必要があります（接触したら階段に登って次の回に進む、アイテムを獲得する、敵とのバトルが始まる……など）

## Drawイベント
最後に、疑似3Dダンジョンの描画です。

```js
// 壁の描画情報を定義
var back_left     = [0, 5, 5, 5, 6, 6, 6,10, 5,11, 0,11]
var back_center   = [5, 5,11, 5,11,11, 5,11]
var back_right    = [10,6,11, 5,16, 5,16,11,11,11,10,10]
var middle_left   = [0, 3, 3, 3, 5, 5, 5,11, 3,13, 0,13]
var middle_center = [3, 3,13, 3,13,13, 3,13]
var middle_right  = [11,5,13, 3,16, 3,16,13,13,13,11,11];
var front_left    = [0, 0, 3, 3, 3,13, 0,16];
var front_center  = [0, 0,16, 0,16,16, 0,16]; // YOU ARE IN ROCK!
var front_right   = [13,3,16, 0,16,16,13,13];

var bg_back  = [0, 0,16, 0,16,10, 0,10];
var bg_floor = [6,10,10,10,16,16, 0,16];

```

たくさんの数値が並んでいて大変なプログラムに見えるかもしれませんが、やっていることは http://2dgames.jp/2012/05/21/擬似3dダンジョンの作成方法/ のページに書いてあるダンジョンの壁の頂点情報を定義しているだけです。

この頂点データを使って壁を描画します。

```js
// 壁の1単位あたりのサイズ(px).
var wall_unit = 32;

// 通路の描画
draw_set_color(make_color_hsv(0, 0, 24)); // 暗めの灰色.
dg_draw_wall_from_array(0, 0, bg_back, wall_unit);
dg_draw_wall_from_array(0, 0, bg_floor, wall_unit);
```

`wall_unit` は壁の1単位あたりのサイズです。通路・壁は `dg_draw_wall_from_array()` を使用して描画します。
`dg_draw_wall_from_array()` は、指定された頂点の配列を使用して多角形の描画を行います。

dg_draw_wall_from_array() は以下のように記述しています。

```js
/// @description 壁の描画.
var xbase     = argument0; // 描画開始の左上座標(X)
var ybase     = argument1; // 描画開始の左上座標(Y)
var array     = argument2; // 頂点配列
var wall_unit = argument3; // 描画単位

// 最初の頂点.
var x1 = array[0]; var y1 = array[1];
// 2つめの頂点.
var x2 = array[2]; var y2 = array[3];
for(var i = 4; i < array_length_1d(array); i+=2) {
  // 3つめの頂点.
  var x3 = array[i];
  var y3 = array[i+1];

  // 三角形を描画.
  draw_triangle(
    xbase + x1*wall_unit, ybase + y1*wall_unit, 
    xbase + x2*wall_unit, ybase + y2*wall_unit, 
    xbase + x3*wall_unit, ybase + y3*wall_unit, 
    false);
			
  // Triangle fan.
  x2 = x3;
  y2 = y3;
}
```

GameMakerは簡易的な三角形描画関数 `draw_triangle()` があるのでそれを使って、複数の三角形を描画しています。
この描画方法について解説すると、ここで使用している頂点データは以下のような時計回りの順番で定義しています。

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/005.png)

これを先頭から順番に三角形を描いていきます。

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/006.png)

次の三角形は前回の1番目・3番目の頂点を使って描画します。

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/007.png)

このように前回の3番目の頂点が今回の2番目の頂点となるため、以下の記述で頂点の入れ替えを行っています。

```js
  // Triangle fan.
  x2 = x3; // 3番目を次の2番目として使用する
  y2 = y3; // 3番目を次の2番目として使用する
```

最後に実際の壁の描画です。

```js
// 壁リストを作成.
var wall_list = [
  back_left, back_center, back_right,
  middle_left, middle_center, middle_right,
  front_left, front_center, front_right
];

// 視界テーブルを取得する
var view_tbl = dir_get_viewtbl(dir);

// 壁の描画
for(var i = 0; i < array_length_1d(view_tbl); i+=2) {
  // 視界テーブルと現在の座標を足し込んでチェックする地点を計算する
  var px = xpos + view_tbl[i];
  var py = ypos + view_tbl[i+1];
  
  // ダンジョンの領域外かどうかをチェック
  var is_out_range = (px < 0 || dg_width <= px || py < 0 || dg_height <= py);
  if(map[# px, py] == eChip.Wall or is_out_range) {
    // 指定の地点に壁がある。または領域外
    var idx = i/2; // "i"の値は(x,y)で2倍の値となっているので2で割る
    // 壁の明るさを計算 (奥にあるほど暗い)
    // (0,1,2 => 48) (3,4,5 => 64) (6,7,8 => 80)
    var brightness = 48 + (16 * floor(idx/3));
    var color = make_color_hsv(0, 0, brightness);
    draw_set_color(color);
    // 視界の位置に対応する壁配列を取得
    var wall = wall_list[idx];
    // 壁を描画
    dg_draw_wall_from_array(0, 0, wall, wall_unit);
  }
}
```

`dir_get_viewtbl()` は現在の向きに対する視界テーブルを取得するスクリプトです。

```js
/// @description 指定の向きに対応する視界テーブルを取得する
/// @param dir 向き
/// @return 視界テーブル

// 向き
var dir = argument0;

switch(dir) {
case eDir.Left:
  return [
    -2,  1,-2,  0,-2, -1,
    -1,  1,-1,  0,-1, -1,
     0,  1, 0,  0, 0, -1
  ];
	
case eDir.Top:
  return [
    -1, -2, 0, -2, 1, -2,
    -1, -1, 0, -1, 1, -1,
    -1,  0, 0,  0, 1,  0
  ];

case eDir.Right:
  return [
     2, -1, 2,  0, 2,  1,
     1, -1, 1,  0, 1,  1,
     0, -1, 0,  0, 0,  1
  ];
	
case eDir.Bottom:
default:
  return [
     1,  2, 0,  2,-1,  2,
     1,  1, 0,  1,-1,  1,
     1,  0, 0,  0,-1,  0
  ];
}
```

![](https://github.com/syun77/gms2_pseudo3D_dungeon/blob/master/docs/008.png)
