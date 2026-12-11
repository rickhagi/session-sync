# session-sync

[English](README.md)

実行中の他の Claude Code セッションに状況を聞いて、1つにまとめるプラグインです。複数のセッションを並行して使うときに便利です。

## インストール

```
/plugin marketplace add rickhagi/code-learning
/plugin install session-sync@rickhagi
```

## 使い方

```
/session-sync:sync <話題>   # 名前が話題に関連するセッションに聞く
/session-sync:sync          # セッションの一覧を見て、聞く相手を選ぶ
```

各セッションに聞くのは「目的・決まったこと・残りの作業」の3点です。

## 動き

- コマンドを入力したときだけ実行されます。
- 相手には「作業を変更しないこと」「秘密情報を含めないこと」を依頼します。メッセージでのお願いであり、強制する仕組みではありません。
- 作業中のセッションには、指定がない限り送りません。
- 依頼を受けた各セッションは、返信のためにトークンを消費します。

## 注意

セッション間メッセージに対応した Claude Code が必要です。

## ライセンス

[MIT](LICENSE)
