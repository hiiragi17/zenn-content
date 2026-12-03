---
title: "依存関係の更新はDependabotに任せよう。複数リポジトリで使って見つけた設定のコツ。"
emoji: "⚙️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [dependabot]
published: false
---

# 始めに

昨今世間を賑わせている脆弱性によるセキュリティ対応。

```
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```