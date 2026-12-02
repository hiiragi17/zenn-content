---
title: "Next.jsにCSPを入れたら、Google Mapsを壊しかけた。"
emoji: "🗺️"
type: "tech"
topics: ["nextjs", "csp", "security", "googlemaps"]
published: false
---

この記事は[『柊のSoro Advent Calendar 2026』](https://qiita.com/advent-calendar/2026/hiiragi_soro)
3日目の記事です。

正気じゃない。

なんとか毎日投稿できればと思いますので、
明日以降も興味があればお付き合いください。

## はじめに

情報漏洩やセキュリティのニュースを見かけるたび、
Webエンジニアとして対岸の火事ではないな、と思います。

個人開発のアプリだって、いつ問題が起きるかわかりません。
そんな不安からCSPを入れてみたら、今度はGoogle Mapsを壊しかけました。
今回はその話です。

## そもそも、口コミからスクリプトが動いたりしない？

私の個人開発アプリ「抹茶と神社。」には、口コミを投稿できる機能があります。

https://matcha-to-jinja.vercel.app/

![「抹茶と神社。」の口コミ画面](https://static.zenn.studio/user-upload/3e49d4025b65-20261202.png)

こういう、ユーザーが自由に入力できる画面って狙われやすいのでは……。
と疑心暗鬼に陥った私は、Claude Codeに超ざっくりした質問を投げます。

> コメント機能とかから悪意あるスクリプトって操作できないようになっているよね？

調べてもらうと、この口コミAPIでRailsが返しているのは、
本文の `body` を含むJSONでした。
Rails側で口コミをHTMLに組み立てる処理はありません。
ただ、保存時にHTMLタグを取り除いているわけではないので、
ブラウザでスクリプトとして解釈されるかどうかは、フロントでの表示方法次第です。
Rails側の話を聞いて、ちょっと安心したものの。
フロント次第と言われて、慌ててそっちも調べてもらいます。
口コミの本文や投稿者名は、`{comment.body}` のようにJSXで普通に表示していました。
Reactはこの書き方なら文字列をHTMLとして解釈しないので、
たとえば `<script>` と書かれても文字として表示されます。
調べた口コミの表示経路では、`dangerouslySetInnerHTML` のように、
入力をそのままHTMLとして扱う処理も見つかりませんでした。
React、ちゃんとしている。
一方で、フロントのページにはCSPが設定されていませんでした。
いま見た範囲でXSSの入口が見つからなくても、
将来コードが変わったり、依存ライブラリに問題が見つかったりするかもしれない。

もう一段、ブラウザ側でも制限をかけておきたいなと思いました。

## CSPってなんだっけ

セキュリティヘッダー、なんかの本で読んだ気がする。
でも普段あまり意識してコードを書いていませんでした。
今回入れたCSP（Content Security Policy）は、
ブラウザに「このページで、どこからスクリプトや画像を読み込んでよいか」
「どこのページを埋め込んでよいか」といったルールを伝えるものです。
今回はNext.jsの `next.config.ts` にある `headers()` で、
全ルートに `Content-Security-Policy` レスポンスヘッダーを付けました。
ルールの組み立ては `buildCsp()` に切り出しています。

```ts
async headers() {
  return [
    {
      source: "/:path*",
      headers: [
        {
          key: "Content-Security-Policy",
          value: buildCsp({
            apiUrl: process.env.NEXT_PUBLIC_API_URL,
            isDev: process.env.NODE_ENV !== "production",
          }),
        },
      ],
    },
  ];
},
```

なお、今回の設定では `script-src` に `'unsafe-inline'` を残しています。
外部スクリプトの読み込み元は絞れますが、
差し込まれたインラインスクリプトの実行までは、このCSPでは止められません。
口コミをテキストとして表示することは引き続き大事です。

## iframeを全部禁止したら、Google Mapsまで止まりそうだった

最初は、`frame-src 'none'` でiframeを全部禁止していました。
そこで、PRのCodexレビューで「Mapsに必要なフレームを許可して」と指摘されます。
`frame-src` は、自分のページがどこからiframeを読み込めるかを決めるルールです。
Maps JavaScript APIは機能によってGoogle側のフレームを読み込むことがあり、
Googleの公式ガイドの設定例にも `frame-src *.google.com` が入っています。
つまり、全部禁止したままだと、地図でそのフレームを使う機能まで止めてしまいます。

そこで、iframeの読み込み先として `https://*.google.com` を許可しました。

```diff
-    "frame-src": ["'none'"],
+    "frame-src": ["https://*.google.com"],
     "frame-ancestors": ["'none'"],
```

似た名前の `frame-ancestors` は逆向きで、
**どのページが自分のサイトを埋め込めるか**を決めます。
Googleのフレームをこちらが読み込むのに、
自分のサイトまで他のページに埋め込めるようにする必要はないので、
こちらは `'none'` のままです。

## マージ後は、自分で本番の地図を確認した

レビューで気づいたので、マージする前に `frame-src` を修正しました。
壊れた地図を本番で直したわけではなく、壊しかけたところで止まった、という話です。
PRでは、`frame-src` の設定値を確認する単体テストを追加しました。
それとは別に、マージしてデプロイされたあと、
私自身も本番で地図が表示されることを確認しました。

セキュリティのことばかり考えて、普段使っている機能を壊すところでした。
次にブラウザ側の制限を変えるときは、何を止めたいかと一緒に、
地図みたいに「引き続き動いてほしいもの」も最初に書き出しておこうと思います。

とはいえ、今回はまだ序の口。
ほかのセキュリティ対策については、また次回書ければと思います。
それではここまで読んでいただき、ありがとうございました！

## 参考資料

この記事は下記の資料を参考にして書かせていただきました。

- [MDN：コンテンツセキュリティポリシー（CSP）](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CSP)
- [Google Maps JavaScript API：Content Security Policy Guide](https://developers.google.com/maps/documentation/javascript/content-security-policy)
