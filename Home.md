Easing.js は Easing 関数の実装を提供します。

Easing.js が提供する Easing 関数を使うと、変数X を 値A から 値B まで時間と共にアニメーションさせる事ができます。
各Easing関数はそれぞれ特徴的なカーブを持っており、表現にアクセントを付けるために使用します。

[使用例](./Examples) を参照してください。

## 対応表

[オリジナルの Easing 関数の一覧](http://easings.net/ja) と Easing.js に実装されている関数の対応表です。  
実装されていない関数は Alternate にあげた関数で代用してください。

| Original         | Easing.js         | Alternate          |
|------------------|-------------------|--------------------|
| linear           | Easing.linear     |                    |
| --- Sine ---     |                   |                    |
| easeInSine       |                   | Easing.inquad      |
| easeOutSine      |                   | Easing.outquad     |
| easeInOutSine    |                   | Easing.inoutquad   |
| --- Quad ---     |                   |                    |
| easeInQuad       | Easing.inquad     |                    |
| easeOutQuad      | Easing.outquad    |                    |
| easeInOutQuad    | Easing.inoutquad  |                    |
| --- Cubic ---    |                   |                    |
| easeInCubic      | Easing.incubic    |                    |
| easeOutCubic     | Easing.outcubic   |                    |
| easeInOutCubic   | Easing.inoutcubic |                    |
|                  | Easing.outincubic |                    |
| --- Quart ---    |                   |                    |
| easeInQuart      | Easing.inquart    |                    |
| easeOutQuart     | Easing.outquart   |                    |
| easeInOutQuart   | Easing.inoutquart |                    |
|                  | Easing.outinquart |                    |
| --- Quint ---    |                   |                    |
| easeInQuint      |                   | Easing.inquart     |
| easeOutQuint     |                   | Easing.outquart    |
| easeInOutQuint   |                   | Easing.inoutquart  |
| --- Expo ---     |                   |                    |
| easeInExpo       |                   | Easing.inquart     |
| easeOutExpo      |                   | Easing.outquart    |
| easeInOutExpo    |                   | Easing.inoutquart  |
| --- Circ ---     |                   |                    |
| easeInCirc       |                   |                    |
| easeOutCirc      |                   |                    |
| easeInOutCirc    |                   |                    |
| --- Back ---     |                   |                    |
| easeInBack       | Easing.inback     |                    |
| easeOutBack      | Easing.outback    |                    |
| easeInOutBack    | Easing.inoutback  |                    |
| --- Elastic ---  |                   |                    |
| easeInElastic    |                   |                    |
| easeOutElastic   |                   |                    |
| easeInOutElastic |                   |                    |
| --- Bounce ---   |                   |                    |
| easeInBounce     | Easing.inbounce   |                    |
| easeOutBounce    | Easing.outbounce  |                    |
| easeInOutBounce  |                   |                    |

