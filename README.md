# round_rectangle

## 概要

JavaScriptで角の丸い長方形を書きます。

<img src="img/screenshot.png" alt="[スクリーンショット]" />

## コード

```js
// 角の丸い長方形を描画する。
const roundRectangle = (ctx, x0, y0, x1, y1, r) => {
    // 小さい順に並べ替える
    let tmp;
    if (x0 > x1) { tmp = x0; x0 = x1; x1 = tmp; }
    if (y0 > y1) { tmp = y0; y0 = y1; y1 = tmp; }

    // 半径rが短辺の半分を超えないように調整（形が崩れるのを防ぐ）
    const width = x1 - x0, height = y1 - y0;
    if (r > width / 2) r = width / 2;
    if (r > height / 2) r = height / 2;

    ctx.beginPath();
    // 開始点：左上の角の少し右
    ctx.moveTo(x0 + r, y0);

    // 右上の角
    ctx.arcTo(x1, y0, x1, y1, r);
    // 右下の角
    ctx.arcTo(x1, y1, x0, y1, r);
    // 左下の角
    ctx.arcTo(x0, y1, x0, y0, r);
    // 左上の角
    ctx.arcTo(x0, y0, x1, y0, r);

    ctx.closePath();
};

// 使い方
roundRectangle(ctx, width / 15, height / 8, width / 2, height / 2, width / 10);
ctx.fillStyle = "#f00"; // 赤
ctx.fill();

roundRectangle(ctx, width / 4, height / 20, width * 0.8, height / 3, width / 5);
ctx.fillStyle = "#0f0"; // 緑
ctx.fill();
ctx.strokeStyle = "#00f"; // 青
ctx.lineWidth = 10; // 線の幅
ctx.stroke();
```
