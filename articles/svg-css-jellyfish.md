---
title: "写真なしで48種のクラゲをSVGとCSSだけで泳がせる。"
emoji: "🫧"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["svg", "css", "react", "個人開発"]
published: true
---

この記事は『柊のSoro Advent Calendar 2026』、17日目の記事です。  
正気じゃない。  
なんとか毎日投稿できればと思いますので、明日以降も興味があればお付き合いください。
https://qiita.com/advent-calendar/2026/hiiragi_soro

## 始めに

クラゲ総選挙という、  
古のアプリを復活させた記事を下記で書きました。

https://qiita.com/hiiragi_en17/items/2e511b893d7bcd76d2f5

> あとクラゲに特化した面白い機能を実装できればいいですねって  
> 当時のフィードバックに書かれていたんですが

と書いたのですが、  
改めてどういう機能だろう……？  
と考えていて、  
今回新しく実装しました！

クラゲを水槽に入れてただ眺める機能です。  
下記からそのページに飛べます。

https://jellyfish-election.vercel.app/tank

![クラゲが水槽の中を泳いでいる様子](https://static.zenn.studio/user-upload/15f2d5abb66c-20261219.gif)

えっ誰得……？  
って感じの機能ですが。  
私得です、完全に。  
この機能を思いついて、  
AIに書いて貰ったときがむちゃくちゃ楽しかったです。

というわけで今回は48種類のクラゲを、  
どう描いて貰ったかを紹介します。

## クラゲの絵を作って貰った

48種類のクラゲがいるんですが、  
流石にどこからか画像を取ってきて泳がせるのは現実的ではないですし、  
あと写真を泳がせたら無茶苦茶キモい。  
というわけでSVGでクラゲを描いて貰って、  
色や揺れはCSSでつけるようにして貰いました。

改めてSVGについてちゃんと調べてみると、  
スケーラブルベクターグラフィック (SVG) は、  
XMLベースのマークアップ言語で、  
2次元ベースのベクターグラフィックを記述します。  
そのため、テキストベースで、  
どんなサイズでもきれいにレンダリングできる画像を  
記述するためのオープンなウェブ標準であり、  
特にCSS、DOM、JavaScript、SMILを含む他の  
ウェブ標準とうまく動作するように設計されている  
とのことでしたので、今回の用途にもぴったりでした。

https://developer.mozilla.org/ja/docs/Web/SVG

```ts
// src/lib/tank/species.ts より抜粋
akakurage:     { shape: "nettle", deco: ["stripes"], size: 2, color: "#c9623f" },
amakusakurage: { shape: "nettle", deco: ["spots"],   size: 1, color: "#b79cf0" },
```

React部品はshapeでSVGを選び、  
種ごとの色をCSS変数`--c`に渡します。  
傘の塗りや触手の線に同じ変数を使えるので、  
色を変えるためにパスを描き直す必要はありません。  
縞や点は、同じSVGに描いておいて、  
飾りの指定に応じて表示を切り替えます。

## 触手は上から揺らして、傘は下を支点にする

クラゲ全体の移動と、体のパーツの動きは別々です。  
外側の要素は水槽の中を移動し、  
内側のSVGは、傘と触手をそれぞれ動かしています。

```css
/* src/app/globals.css より抜粋 */
.kg .sw {
  transform-box: fill-box;
  transform-origin: 50% 0;
  animation: sway 3.6s ease-in-out infinite alternate;
}

.kg .pl {
  transform-box: fill-box;
  transform-origin: 50% 100%;
  animation: pulse 3.2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1, 1); }
  50% { transform: scale(1.07, 0.92); }
}
```

ここで使っている`transform-box: fill-box`は、  
SVG全体ではなく、変形するパーツ自身の枠を基準にします。  
触手は`50% 0`で上端の中央を支点にして、  
`skewX()`で左右に揺らす。  
傘は`50% 100%`で下端の中央を支点にして、  
横に広がるときに縦を縮める。  
パスの形そのものを書き換えなくても、  
付け根から揺れたり、傘が脈打ったりするように見えます。

## 終わりに

CSSとSVGって奥が深いな〜となりました。  
今だと工夫すればこういう画像も作って動かせる……  
AIがなかったら私にはとてもできなかった。  
本当に凄い。  
動きとかなるべく写真に近づけるようなデザインに  
して貰っているので、  
ぜひ実際の動きを見てほしいです！

https://jellyfish-election.vercel.app/tank?t=2.11263.36-4h-6a-81-cy-eq-f6.44Kv44K344Kv44Op44Ky57O75aSa44KB5rC05qe9

それではここまで読んでいただきありがとうございました。  
誰かの参考になれば幸いです。

## 参考文献

https://developer.mozilla.org/ja/docs/Web/SVG
