---
title: "Ruby 3.4.13に上げたら、CIがそのバージョンを知らなかった。"
emoji: "💎"
type: "tech"
topics: ["ruby", "githubactions", "ci"]
published: false
---

この記事は『柊のSoro Advent Calendar 2026』、4日目の記事です。

正気じゃない。

なんとか毎日投稿できればと思いますので、
明日以降も興味があればお付き合いください。

[柊のSoro Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hiiragi_soro)

## 昨日上げたばかりなのに。

セキュリティの話が続いて恐縮なんですが。

Rubyのバージョン、どこまで上げようか悩みますよね。

でもまあ上げておいた方がいいだろうと、11/19に個人開発の[抹茶と神社。](https://matcha-to-jinja.vercel.app/)で使っているRubyを `3.4.9` から `3.4.12` に上げました。

このとき `3.4.13` も出ていたのですが、**「出たばかりだから」とあえて避けました。**

ところが翌朝、あえて避けたその `3.4.13` にセキュリティ修正が入っていたと知りました。Ruby 3.4系では `3.4.0` から `3.4.12` が対象です。

昨日上げたばかりなのに、上げ直す羽目になりました。

## テストが落ちた、と思ったら始まっていなかった。

PRを作ると、RuboCopとRSpecが両方とも赤になりました。

最初は「パッチ版を上げただけなのに、テストが壊れた？」と思いました。

ところがログを見ると、落ちていたのは、その手前の **Set up Ruby** でした。

```text
Using 3.4.13 as input from file .ruby-version
##[error]Error: Unknown version 3.4.13 for ruby on ubuntu-26.04
```

テストが失敗したのではなく、テストを動かすためのRubyが用意できていなかったのです。

RuboCopのジョブだと、`Set up Ruby` の次にある `Run RuboCop` がスキップされているのがわかります。RSpecのジョブも、Rubyの準備で止まっていました。

そういえば、PR本文にも「このアクションが3.4.13をまだ認識できない場合はCIが失敗する」と書いてありました。予告どおりでした。

## 上げるものがもう1つあった。

ログの1行目を見ると、使いたい `3.4.13` は `.ruby-version` からちゃんと読めています。

問題は、そのRubyをCIに用意する道具、`ruby/setup-ruby` のほうでした。

`ruby/setup-ruby` は、対応するRubyの一覧を持っています。上流の変更ではすでに一覧に `3.4.13` が追加されていましたが、私のCIはそれより前の `v1.338.0` に固定したままでした。

`.ruby-version` に書くのは、**使いたいRubyの版**。`uses:` の `@` の後ろで指定するのは、**Rubyを用意するアクションの版**。今回、更新が必要だったのは両方でした。

:::details SHAって何を固定していたの？
ここでのSHAは、Gitのどのコミットを使うかを示すIDです。`ruby/setup-ruby@f9c4492…` と書くと、そのコミット時点の `ruby/setup-ruby` を使います。Ruby本体のバージョンを指定しているわけではありません。
:::

RuboCopとRSpecの両方で、`uses:` を `v1.342.0` のコミットに更新しました。

```yaml
- uses: ruby/setup-ruby@f9c4492e86def3e644ab32a0ef185eda5b0c20d0 # v1.342.0
  with:
    ruby-version: .ruby-version
    bundler-cache: true
```

これで、CIが通りました。

## 最後に

次にRubyを上げてCIが赤くなったときは、いきなりテストの中身を疑う前に、まずどのステップで止まったのかを見ようと思います。

Rubyの版を上げたら、そのRubyを用意する側も見る。今まであまり意識していなかったので、いい経験でした。

それではここまで読んでいただきありがとうございました。

誰かの参考になれば幸いです。

## 参考文献

- [Ruby公式：Regexpと文字列の大文字・小文字変換に関するセキュリティ情報](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/)
