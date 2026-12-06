---
title: "8リポジトリに同じ日にDependabotを入れた。更新に追われないための7つのTips"
emoji: "⚙️"
type: "tech"
topics: ["dependabot", "github", "個人開発", "セキュリティ"]
published: false
---

この記事は『柊のSoro Advent Calendar 2026』と、

<!-- textlint-disable smarthr/prh-rules -->

『開発をちょっと楽にしたTipsを投稿しよう！by DoctorNet Advent Calendar 2026』

<!-- textlint-enable smarthr/prh-rules -->

どちらも5日目の記事です。
ソロアドベントカレンダーはなんとか毎日投稿できればと思いますので、
明日以降も興味があればお付き合いください。

https://qiita.com/advent-calendar/2026/hiiragi_soro

https://qiita.com/advent-calendar/2026/doctornet

## バージョンアップ、どうしてる？

AIのおかげで開発が楽になり、私は今年700本くらいPRを立て、
複数のリポジトリで開発を進めてきました。
そうなってくると、依存ライブラリのバージョン管理がとても大変になってきます。
別のアプリにかかりっきりになって、
久しぶりに触ったリポジトリではバージョンが古くなっている。
脆弱性の情報を見て「急いで上げなきゃ！」となることもある。
面倒ですよね。
そこで10月22日、個人開発の8リポジトリに一気にDependabotを入れました。
もともと入れていたものなどを含めると、今は10リポジトリに設定が入っています。

## Dependabotとは？

Dependabotは、GitHubのリポジトリで使っている依存関係を見て、
更新用のPRを作ってくれる機能です。

たとえば、npmのパッケージなら `package.json`、Rubyのgemなら `Gemfile`、GitHub Actionsならワークフローの `uses:` に指定したアクションが対象になります。
何を見に行くかは、リポジトリごとに設定できます。

一口にDependabotといっても、私が区別しておきたかったのはこの3つです。

- **バージョン更新**：設定した間隔で新しいバージョンを探し、通常の更新PRを作る。脆弱性がないパッケージも対象です。
- **Dependabotアラート**：GitHubが把握している依存関係に既知の脆弱性が見つかったときに知らせる。
- **セキュリティ更新**：有効にしていれば、アラートが出た依存関係に対して、修正版に上げるPRを作ろうとする。修正版がなかったり、依存関係の都合で上げられなかったりすると、PRが作られないこともあります。

通常のバージョン更新は、デフォルトブランチの `.github/dependabot.yml` で設定します。

設定ファイルを置いたことと、GitHub側でアラートやセキュリティ更新が有効になっていることは別です。後者も使いたい場合は、リポジトリの設定を確認します。

標準の動作はPRを出すところまで。CIや変更内容を見て、マージするかは私が判断します。

たとえば、npmの通常更新はこんな設定にしています。

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "09:00"
      timezone: "Asia/Tokyo"
    open-pull-requests-limit: 5
    cooldown:
      default-days: 3
```

## 楽なまま使うための7つのTips

### 1. 確認する日時をそろえる（`schedule`）

バラバラにPRが作られると追いづらいので、通常の更新チェックは毎週月曜9:00（日本時間）にそろえています。

リポジトリが違っても、見るタイミングは一緒です。

### 2. 公開直後の版はすぐに入れない（`cooldown`）

通常の更新では、公開から3日経っていない版は候補に入れないようにしています。

公開直後の不具合や、依存パッケージの乗っ取りが発覚するまでの猶予を取りたいからです。3日待てば安全というわけではないですが、出たばかりの版にすぐ飛びつかずに済みます。

この待機は**セキュリティ更新にはかかりません**。

### 3. PRを溜めすぎない（`open-pull-requests-limit`）

入れた直後は、GitHub Actionsのメジャー更新などが一気に届きました。

一度に見きれないので、通常の更新PRは、設定したエコシステムごとに同時に開く上限を5件にしています。セキュリティ更新PRは別枠です。

### 4. 更新をまとめないほうが追いやすいこともある（`groups`）

最初は、minorとpatchをまとめて、majorだけ個別のPRにするつもりでした。

ところが、minor・patchのグループに入る依存関係で、majorの更新PRが別に作られないことがある、という[不具合報告](https://github.com/dependabot/dependabot-core/issues/14202)がありました。

私の場合は更新を見落とさないほうを優先して、導入したその日のうちにグループ化を外し、個別のPRに切り替えました。

<!-- textlint-disable smarthr/prh-rules -->

### 5. 上げたくないバージョンはDependabot側にも伝える（`ignore`）

<!-- textlint-enable smarthr/prh-rules -->

個人開発の[抹茶と神社。](https://matcha-to-jinja.vercel.app/)のRails側で、`Gemfile` に `gem "json", "< 3"` と書いていたことがあります。

でも、DependabotのPRはその条件自体を `< 4` に書き換えて、`Gemfile.lock` もjson 3に更新していました。マージ前のCIは通りましたが、本番デプロイ時の `db:migrate` は、Railsの起動中に次のエラーで止まりました。

```text
ArgumentError: unknown keyword: create_additions
```

私がここで見落としていたのは、lockfileで何が選ばれたかだけでなく、**PRがGemfileの許可範囲そのものを変えていたこと**でした。

手元で別の作業をするときも、`bundle lock` のあとに、目的と関係のないgemまで変わっていないか `Gemfile.lock` の差分を確認するようにしたいです。

:::details json 3以上を更新候補から外す例

`ignore` は該当する `updates` の項目に書きます。json 3以上を止めたい場合、対象バージョンを `versions` で指定できます。

```yaml
version: 2
updates:
  - package-ecosystem: "bundler"
    directory: "/"
    schedule:
      interval: "weekly"
    ignore:
      - dependency-name: "json"
        versions: [">= 3"]
```

`update-types: ["version-update:semver-major"]` は、**通常の更新**でメジャー更新を除外する指定です。セキュリティ更新には効きません。一方、`versions` は指定したバージョン範囲を対象にするので、その範囲へのセキュリティ修正PRも抑えることがあります。

json 3以上だけを止める例なら、両方を書く必要はありません。除外するときはアラートを別に確認して、互換性の問題が解消したら設定を見直します。

:::

### 6. CIを先に入れておく

CIを入れていないリポジトリでは、DependabotのPRが来ても、マージしていいか判断する材料がありませんでした。

個人開発のリポジトリにも、使っている構成に合わせてlint・型チェック・テスト・ビルドをPRで回すCIを足しました。

pnpmを使うリポジトリなら、まず `pnpm install --frozen-lockfile` で依存関係を入れられるかを見るだけでも、マージ前に気づけることがあります。

それでも、CIで実行していない処理は確認できません。さっきのjsonの例なら、本番デプロイ時と同じようにRailsを起動する経路も見ておきたかったです。

### 7. アラートが消えないときは、`package.json` の宣言も見る

lockfileには修正版が入っているのに、`package.json` には脆弱な版も許す指定が残っていたことがありました。

`package.json` は**入れてよいバージョンの範囲**、lockfileは**実際に選ばれたバージョン**。片方だけ見ると、何が更新されたかを見落とします。

そのときは宣言とlockfileをそろえて再確認したところ、手元の `pnpm audit` の指摘が30件から0件になりました。これはそのときの監査結果で、GitHubのDependabotアラートの件数とは別です。

## 最後に

Dependabotを入れてよかったのは、更新が出ていないか毎回自分で探しに行かなくてもよくなったことです。

その代わり、PRが来たら、何が変わるのか、どの環境で確認する必要があるのかは自分で見ます。

全部に同じルールを入れるより、確認するタイミングはそろえて、見る対象とマージの判断はそれぞれに分ける。

今のところ、私の個人開発にはそれくらいがちょうどよさそうです。

それではここまで読んでいただきありがとうございました。

誰かの参考になれば幸いです。

## 参考文献

- [Dependabot オプション リファレンス（GitHub Docs）](https://docs.github.com/ja/code-security/reference/supply-chain-security/dependabot-options-reference)
- [Dependabot セキュリティ アップデート（GitHub Docs）](https://docs.github.com/ja/code-security/concepts/supply-chain-security/dependabot-security-updates)
- [Dependabot セキュリティ更新の構成（GitHub Docs）](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-security-updates)
- [pnpm install（pnpm公式）](https://pnpm.io/cli/install#--frozen-lockfile)
