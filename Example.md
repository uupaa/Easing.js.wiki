Easing 関数は以下のように使います。

```js
var baseTime     = Date.now();      // 基準時刻
var durationTime = 1000 * 10;       // 10秒間かけてアニメーションさせる
var value1       = 0;               // 値A
var value2       = 100;             // 値B
var deltaValue   = value2 - value1; // 値の変化量

function _tick() {
    var time = Date.now() - baseTime; // 現在時刻(0.0からdurationTimeまでの値です)
    var x = Easing.linear(time > durationTime ? durationTime
                                                : time,
                            value1, deltaValue, durationTime)

    node.style.left = x + "px";

    if (time < durationTime) {
        window.requestAnimationFrame(_tick);
    }
}
window.requestAnimationFrame(_tick);

```
