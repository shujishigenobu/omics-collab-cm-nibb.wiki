TODO: 前置き
RAN-seq 演習の実行端末（仮想マシン）をクラウドに準備します。
受講者の実行環境を統一するため
AWSアカウントあるなら不要
# AWS アカウント開設
AWS アカウント開設にはクレジットカード登録が必要です。
また、演習で行う解析処理により$1〜5の費用が発生する場合があります。

## 開設手順
AWS アカウントを開設していただき、初期ユーザーの作成を行います。
以下の入門ガイドを参考にご自身の AWS アカウントを作成からはじめてください。

[AWS の開発環境を設定する方法 \| はじめに](https://aws.amazon.com/jp/getting-started/guides/setup-environment/)

実行対象のステップは以下の2つです。こちらの2ステップを実施してください。

1. アカウントの作成
  - [AWS の開発環境を設定する方法 \| モジュール 1](https://aws.amazon.com/jp/getting-started/guides/setup-environment/module-one/)
2. アカウントの保護
  - [AWS の開発環境を設定する方法 \| モジュール 2](https://aws.amazon.com/jp/getting-started/guides/setup-environment/module-two/)

ご自身の AWS アカウントに**新規作成したユーザーで**ログインできれば完了です。

# 解析環境作成（AWS 初学者向け）
解析処理を実行する仮想マシンを AWS 上に準備します。仮想マシンへは SSH 接続でリモートアクセスし各種コマンドを入力し演習を行っていただきます。



