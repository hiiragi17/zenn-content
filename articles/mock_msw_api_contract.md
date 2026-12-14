---
title: "フロントをモックとAPI契約テストで先に作ってから、実APIにつないだ。"
emoji: "🧪"
type: "tech"
topics: ["nextjs", "msw", "vitest", "rails", "個人開発"]
published: true
---
この記事は『柊のSoro Advent Calendar 2026』、14日目の記事です。  
正気じゃない。  
なんとか毎日投稿できればと思いますので、明日以降も興味があればお付き合いください。
https://qiita.com/advent-calendar/2026/hiiragi_soro

個人開発の「抹茶と神社。」をRailsの画面からNext.jsに移すとき、
RailsのAPIができるのを待たずに、先に画面を作りました。  
トップ、一覧、詳細だけでなく、いいねや口コミの画面まで作れました。  
そのあと実際にRailsにつないでみると、
口コミを投稿した直後に、本文も日付もないカードが出ました。  
[9日目の記事](https://zenn.dev/hiiragi/articles/comment_api_empty_card)で書いた空カードです。  
今回は、モックとテストがあったのに、なぜつなぐまで気づけなかったのかを書きます。

## 先に決めたのは、APIが返すJSONの形

<!-- textlint-disable smarthr/prh-rules -->

最初に[移行計画](https://github.com/hiiragi17/matcha-to-jinja/blob/36dcecf/docs/migration-plan.md)に、
一覧や詳細でAPIが返すJSONの例を書きました。  
たとえば、抹茶のお店の一覧は `greenteas`、1件の詳細は `greentea` に入れる。  
こういう「何を送って、どんな形で返すか」の約束が、この記事でいうAPIの契約です。  
Next.js側には、この形でサンプルデータを返す処理を用意しました。  
`NEXT_PUBLIC_USE_MOCK=true` にすると、APIクライアントは `fetch` を呼ばず、
アプリ内のモックからデータを返します。  
Railsを立ち上げなくてもページを開けるので、先に画面を作って触れます。  
Vercelでも、RailsにつながずにPreviewを出せるよう手順を残しました。

<!-- textlint-enable smarthr/prh-rules -->

## 画面を作るモックと、通信の流れを確かめるMSW

アプリ内モックで画面が出ても、検索条件をURLにどうつけるか、
認証ヘッダーが付くか、エラーをどう扱うかまでは確認できません。  
そもそも `fetch` を呼んでいないからです。  
そこでVitestでは、サンプルのJSONをファイル（fixture）に置き、MSWから返すようにしました。  
このプロジェクトではブラウザではなく、テストのNode側で `setupServer` を使っています。  
APIクライアントは普段と同じように `fetch` を呼びますが、応答するのはRailsではなくMSWです。  
これで、検索条件や `Authorization` ヘッダーの送り方、JSONの読み取り方、
404や400を受け取ったときの処理を確認できます。

ここでCodexのレビューで指摘されたのが、開発用の `.env.local` です。  
`NEXT_PUBLIC_USE_MOCK=true` のままだと、テストでもアプリ内モックに入ってしまい、MSWまで届きません。  
そこで[Vitestでは `false` に固定](https://github.com/hiiragi17/matcha-to-jinja/commit/4960d25)しました。  
「モックを切る」のは、テストで何も偽装しないためではなく、
止める場所を `fetch` の手前から通信の部分に変えるためです。  
いいねや口コミでも、[書き込み用のMSWハンドラ](https://github.com/hiiragi17/matcha-to-jinja/commit/16dde2b)を用意しました。  
たとえば、口コミ投稿で422が返ったら、入力エラーの内容を表示する。  
実Railsとのつなぎ込みを待たずに、画面側のこうした動きを先に確かめられました。

### ミニクイズ：MSWで口コミ投稿が通ったら？

テストでは、MSWが `{ comment: { ... } }` を返し、投稿した口コミが画面に追加されました。  
これで「実際のRailsも `comment` を返す」と言えるでしょうか？
<!-- textlint-disable -->

:::details 結果を見る
言えません。わかったのは「Next.jsは `comment` が返ってきたときに正しく表示できる」ことです。  
実際のRailsが何を返すかは、Railsの応答を別に確かめないとわかりません。
:::

<!-- textlint-enable -->

## 実Railsとの照合は8件パス。でも口コミのPOSTはその外だった

<!-- textlint-disable smarthr/prh-rules -->

実際につなぐ前に、[契約の突き合わせチェック表](https://github.com/hiiragi17/matcha-to-jinja/blob/d253494/docs/api-contract-checklist.md)を作りました。  
照合の基準は、フロントのテストが使っているfixtureです。  
Rails側にも、実際のレスポンスのキーを期待値と比べる
[検証スクリプト](https://github.com/hiiragi17/greentea_temple/blob/55fc753/scripts/verify-api-contract.sh)を置きました。  
6月25日の記録は `PASS=8`。  
ただし、この8件は一覧や詳細などの読み取り7件と、
ログイン中のユーザーを取得する `GET /current_user` です。  
データを作ったり消したりする処理は自動照合から外していたので、
口コミを投稿する `POST` は入っていません。  
しかも当時は、エンドポイントごとにモックと実APIを切り替えられず、
読み取りだけ整っても、いいねや口コミがそろうまではアプリ全体をモックのままにしていました。  
その後、口コミを投稿すると、Next.jsは `comment` を読みにいくのに、
Railsは `data` に入れて返していることがわかりました。  
画面用モックも、当時のMSWの成功ケースも、フロントが期待する形を返すので、
このズレは表に出ませんでした。  
詳細画面で既存の口コミを読めることと、投稿直後のレスポンスを読めることも別でした。  
また、同じ調査では、口コミを**送る**JSONの形もRailsと食い違っていました。  
最初は[フロントをRailsに合わせるPR](https://github.com/hiiragi17/matcha-to-jinja/pull/117)を作りましたが、
チェック表にはフロントが送っていた形が正と書いてあったので、
取り下げてRails側を直す方針にしました。  
食い違ったときに、どちらを直すか決められたのは、先に契約を書いていたおかげです。

<!-- textlint-enable smarthr/prh-rules -->

## おわりに

モックで画面を先に作れたのはよかったです。  
MSWのおかげで、通信の組み立て方やエラー時の画面も、Railsを待たずに確かめられました。  
足りなかったのは、**実Railsで1件投稿して、返ってきたJSONをそのまま画面が読めるか**の確認でした。  
次に同じように作るなら、一覧が表示できるところで止めず、
テスト用のデータで「1件作る → 返ったデータで画面が更新される」まで早めにつなぎます。  
それではここまで読んでいただきありがとうございました。  
誰かの参考になれば幸いです。

## 参考資料

- [MSW公式ドキュメント：Node.jsでのセットアップ（英語）](https://mswjs.io/guides/integrations/node)
- [実装時のAPI契約チェック表（日本語）](https://github.com/hiiragi17/matcha-to-jinja/blob/d253494/docs/api-contract-checklist.md)
- [9日目：口コミを投稿すると空のカードが出た話](https://zenn.dev/hiiragi/articles/comment_api_empty_card)
