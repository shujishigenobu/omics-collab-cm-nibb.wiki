TODO: 前置き
RAN-seq 演習の実行端末（仮想マシン）をクラウドに準備します。
受講者の実行環境を統一するため
AWSアカウントあるなら不要
# AWS アカウント開設
AWS アカウント開設にはクレジットカード登録が必要です。
また、演習で行う解析処理により$1〜5の請求が発生する可能性があります。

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

# 解析環境作成方法
演習のための解析処理を実行する仮想マシンを AWS 上に準備します。仮想マシンへは SSH 接続でリモートアクセスし各種コマンドを入力し演習を行っていただきます。

解析環境の構築手順は3パターン用意してあります。

TODO: 実施内容概要と得られるものを説明したい

- AWS 初学者向け
  - AWS のマネージメントコンソール（Web UI）から手動の操作で解析環境を一から作成します
  - AWS 上のリソース作成、OS 上のミドルウェアのセットアップを実施します
  - 所要時間: n分
- AWS の環境作成をスキップしたい方向け（未）
  - OS上の解析環境のセットアップを中心に実施します。
  - AWS に必要な環境は提供するコードを元に半自動で作成します。
  - 所要時間: n分
- 演習に必要な解析環境を手早く用意したい方向け（未）
  - 解析環境構築に必要なものが一式揃うコードを元に半自動で作成します
  - 所要時間: n分

# AWS 初学者向け
AWS マネジメントコンソールにログインしましょう。右上に表示されるリージョンが東京になっていない場合は**東京**へ変更してください。

<img width="976" alt="Notification_Center-42" src="https://user-images.githubusercontent.com/12785436/231081803-d031d101-2208-44a7-8f0f-c1dca607efaf.png">

### 補足: リージョン

## SSH キーペアの作成
仮想マシンへ SSH 接続するために必要なキーペアを最初に準備します。

上部の検索ボックスに ec2 と入力し、表示された EC2 をクリックして、EC2 の管理画面へ移動します。

<img width="1123" alt="Notification_Center-43" src="https://user-images.githubusercontent.com/12785436/231084376-d7b62cd1-891a-4ce8-ac1a-5a9406732704.png">

キーペアをクリックし、キーペアを作成します。

<img width="1903" alt="Notification_Center-44" src="https://user-images.githubusercontent.com/12785436/231097207-27e80e7f-6c01-4e15-936a-45094c40e98b.png">

名前に`hadson`と入力しキーペアを作成します。

<img width="820" alt="Notification_Center-45" src="https://user-images.githubusercontent.com/12785436/231086233-87958305-bdae-4a5c-89a2-049ebf874ee7.png">

キーペアが正常に作成されました。

<img width="1254" alt="Notification_Center-46" src="https://user-images.githubusercontent.com/12785436/231086243-ba17072d-83b9-4e71-bce3-5eda740fcaca.png">

TODO: キーダウンロード

## EC2 インスタンスの作成
EC2 インスタンスと呼ばれる仮想マシンを AWS で起動し、自由に設定できる Linux マシンを準備します。Linux のディストリビューションは Bioinfomatics 環境セットアップ手順でよく利用されている Ubuntu を採用します。

TODO:　手順


<img width="1346" alt="Notification_Center-47" src="https://user-images.githubusercontent.com/12785436/231095039-c0e23969-f649-4dc3-8ad9-2e15f052d9ed.png">

<img width="987" alt="Notification_Center-48" src="https://user-images.githubusercontent.com/12785436/231095050-8377a9bd-17d5-453b-a0fd-c76dbb71ff5c.png">

<img width="825" alt="Notification_Center-49" src="https://user-images.githubusercontent.com/12785436/231095053-9a195dfa-1660-4832-a987-6ae43acca5cf.png">

<img width="811" alt="Notification_Center-50" src="https://user-images.githubusercontent.com/12785436/231095058-c581cc0b-eeb9-40c5-997b-3d83c453afd0.png">

<img width="816" alt="Notification_Center-51" src="https://user-images.githubusercontent.com/12785436/231095061-555ac1de-e45f-48a0-8eea-17954f0eb908.png">

<img width="808" alt="Notification_Center-52" src="https://user-images.githubusercontent.com/12785436/231095065-af7920ec-c053-4977-87b4-1fc5bc2bc73b.png">

<img width="811" alt="Notification_Center-53" src="https://user-images.githubusercontent.com/12785436/231095071-7ab7bbe8-89fc-4327-b2ee-4c632dafe859.png">

<img width="808" alt="Notification_Center-54" src="https://user-images.githubusercontent.com/12785436/231095079-b6d36f84-3363-4dee-a854-311995eda6b7.png">

<img width="805" alt="Notification_Center-55" src="https://user-images.githubusercontent.com/12785436/231095080-d01be8d6-79f8-4dfd-ad3b-a10f02b1329b.png">

<img width="1111" alt="Notification_Center-56" src="https://user-images.githubusercontent.com/12785436/231095084-bde8adca-737d-4b1a-8c5f-29f4c84c5b5a.png">


### 補足 セキュリティグループの設定
## SSH 接続確認



## 参考
- [スケーラブル Web サイト構築ハンズオン](https://catalog.us-east-1.prod.workshops.aws/workshops/47782ec0-8e8c-41e8-b873-9da91e822b36/ja-JP)