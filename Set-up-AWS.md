# AWS 環境セットアップフロー
TODO:

RAN-seq 演習の実行端末（仮想マシン）をクラウドに準備します。
受講者の実行環境を統一するため
AWSアカウントあるなら不要
全体の流れを説明


# AWS アカウント開設
AWS アカウント開設にはクレジットカード登録が必要です。
また、演習で行う解析処理により$1〜5の請求が発生する可能性があります。

## 開設手順
AWS アカウントを開設していただき、初期ユーザーの作成を行います。
以下の入門ガイドを参考にご自身の AWS アカウントを作成からはじめてください。

[AWS の開発環境を設定する方法 \| はじめに](https://aws.amazon.com/jp/getting-started/guides/setup-environment/)

実行対象のステップは以下の2つです。

<img width="1128" alt="AWS_の開発環境を設定する方法___はじめに" src="https://user-images.githubusercontent.com/12785436/237005550-ada64716-f135-47eb-a938-c056d359bd5d.png">

こちらの2ステップを実施してください。

1. アカウントの作成
  - [AWS の開発環境を設定する方法 \| モジュール 1](https://aws.amazon.com/jp/getting-started/guides/setup-environment/module-one/)
2. アカウントの保護
  - [AWS の開発環境を設定する方法 \| モジュール 2](https://aws.amazon.com/jp/getting-started/guides/setup-environment/module-two/)

ご自身の AWS アカウントに**新規作成したユーザーで**ログインできれば完了です。

# 解析環境作成手順
演習のための解析処理を実行する仮想マシンを AWS 上に準備します。仮想マシンへは SSH 接続でリモートアクセスし各種コマンドを入力し演習を行っていただきます。

解析環境の構築手順は2パターン用意してあります。お好みの方法で環境をご準備をお願いします。

1. **AWS の環境構築からはじめる**
  - AWS 初学者向けに AWS のマネージメントコンソール（Web UI）から手動操作で解析環境を一から作成する手順です
  - 演習用の仮想の Linux マシンに SSH リモート接続して解析に必要なアプリケーションのセットアップを実施します
  - 所要時間: n分
  - 手順リンク: [Set up AWS via Console](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS-via-Console)
2. **AWS の環境作成はスキップしてアプリケーションのセットアップからはじめる**
  - 解析アプリケーションのセットアップを中心に実施する手順です
  - AWS のインフラに必要な設定は提供するファイルを元に半自動で作成します
  - 演習用の仮想の Linux マシンに SSH リモート接続して解析に必要なアプリケーションのセットアップを実施します
  - 所要時間: n分
  - 手順リンク: [Set up AWS for CloudFormation](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS-for-CloudFormation)