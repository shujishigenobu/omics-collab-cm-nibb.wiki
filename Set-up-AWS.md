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

# 解析環境作成方法
演習のための解析処理を実行する仮想マシンを AWS 上に準備します。仮想マシンへは SSH 接続でリモートアクセスし各種コマンドを入力し演習を行っていただきます。

解析環境の構築手順は3パターン用意してあります。

TODO: 実施内容概要と得られるものを説明したい

- AWS の環境構築からはじめる
  - AWS 初学者向けに AWS のマネージメントコンソール（Web UI）から手動の操作で解析環境を一から作成します
  - 演習用の仮想の Linux マシンにリモート接続して解析に必要なアプリケーションのセットアップを実施します
  - 所要時間: n分
- AWS の環境作成はスキップしてアプリケーションのセットアップからはじめる（未）
  - 解析アプリケーションのセットアップを中心に実施します
  - AWS で必要な設定は提供するファイルを元に半自動で作成します
  - 演習用の仮想の Linux マシンにリモート接続して解析に必要なアプリケーションのセットアップを実施します
  - 所要時間: n分
- 演習に必要な解析環境を手早く用意したい方向け（未）優先度低 AMIの用意まで必要
  - 演習に必要な環境が一式揃うファイルを元に半自動で作成します
  - 所要時間: n分

# AWS の環境構築からはじめる
## 設定手順
AWS マネジメントコンソールにログインしましょう。右上に表示される文字が「東京」になっていない場合はクリックして**東京**へ変更してください。

<img width="976" alt="Notification_Center-42" src="https://user-images.githubusercontent.com/12785436/231081803-d031d101-2208-44a7-8f0f-c1dca607efaf.png">

### 補足
#### 東京リージョン
「東京」と選択した箇所はリージョンと呼ばれています。AWS のリージョンとは、AWS が世界中に展開しているデータセンターの物理的な場所のことです。本演習では東京にあるデータセンターを利用します。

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

キーペアを作成すると`hadson.pem`ファイルが自動的にダウンロードされます。この後の作業で必要になりますので大切に保管しておいてください。注意:キーペアの再ダウンロードはできません。

## EC2 インスタンスの作成
EC2 インスタンスと呼ばれる仮想マシンを AWS 上で起動し、ご自身で自由に設定できる Linux マシンを準備します。Linux のディストリビューションは Bioinfomatics 環境セットアップ手順でよく利用されている Ubuntu を採用します。

上部の検索ボックスに ec2 と入力し、表示された EC2 をクリックして、EC2 の管理画面へ移動します。

<img width="1123" alt="Notification_Center-43" src="https://user-images.githubusercontent.com/12785436/231084376-d7b62cd1-891a-4ce8-ac1a-5a9406732704.png">

左側の項目からインスタンスをクリックします。

<img width="1346" alt="Notification_Center-47" src="https://user-images.githubusercontent.com/12785436/231095039-c0e23969-f649-4dc3-8ad9-2e15f052d9ed.png">

上部のメニューからインスタンスを起動をクリックします。

<img width="987" alt="Notification_Center-48" src="https://user-images.githubusercontent.com/12785436/231095050-8377a9bd-17d5-453b-a0fd-c76dbb71ff5c.png">

名前は`handson-ec2`と入力します。
OS は Ubuntu を選択します。Amazon マシンイメージは`Ubuntu Server 22.04 LTS`で、アーキテクチャは`64ビット(x86)`であることを確認します。

<img width="825" alt="Notification_Center-49" src="https://user-images.githubusercontent.com/12785436/231095053-9a195dfa-1660-4832-a987-6ae43acca5cf.png">

インスタンスタイプは`t3a.xlarge`を選択します。

<img width="811" alt="Notification_Center-50" src="https://user-images.githubusercontent.com/12785436/231095058-c581cc0b-eeb9-40c5-997b-3d83c453afd0.png">

キーペア名は`handson`を選択してください。SSH キーペア作成の項目で作成したキーペアのことです。

<img width="816" alt="Notification_Center-51" src="https://user-images.githubusercontent.com/12785436/231095061-555ac1de-e45f-48a0-8eea-17954f0eb908.png">

ネットワーク設定は編集します。

- VPC はデフォルトであること
- サブネットは`ap-northeast-1a`であること
  - 1a の他には`ap-northeast-1c`と`ap-northeast-1d`があり見間違いやすいです
- パブリック IP の自動割り当ては有効化であること
- セキュリティグループを作成するが選択されていること

<img width="808" alt="Notification_Center-52" src="https://user-images.githubusercontent.com/12785436/231095065-af7920ec-c053-4977-87b4-1fc5bc2bc73b.png">


<img width="811" alt="Notification_Center-53" src="https://user-images.githubusercontent.com/12785436/231095071-7ab7bbe8-89fc-4327-b2ee-4c632dafe859.png">

ストレージは`30`と入力します。

<img width="808" alt="Notification_Center-54" src="https://user-images.githubusercontent.com/12785436/231095079-b6d36f84-3363-4dee-a854-311995eda6b7.png">

インスタンスを起動をクリックします。

<img width="805" alt="Notification_Center-55" src="https://user-images.githubusercontent.com/12785436/231095080-d01be8d6-79f8-4dfd-ad3b-a10f02b1329b.png">

成功と表示されることを確認してください。仮想マシンの作成作業は完了です。

<img width="1111" alt="Notification_Center-56" src="https://user-images.githubusercontent.com/12785436/231095084-bde8adca-737d-4b1a-8c5f-29f4c84c5b5a.png">

### 補足
#### EC2インスタンス
EC2 は Elastic Compute Cloud（EC2）の略称です。仮想マシンを実行できるサービスです。インスタンスタイプを指定して CPU、メモリ、ネットワーク帯域幅、GPU 有無などスペックを決めることができます。料金体系は仮想マシンを起動している時間に応じた従量課金です。ハイスペックなインスタンスタイプほど価格も高くなります。

#### セキュリティグループの設定
セキュリティグループはファイアウォールのようなもので、ネットワークトラフィックを制御するための仕組みです。
アプリケーションの必要なポートを外部（インターネットからや、同じ AWS のネットワーク内）からアクセス許可・拒否を設定します。
本演習では SSH 接続を許可するためのセキュリティグループの設定は厳しく制限していません。一般的には特定グローバル IP アドレスからのみアクセスを許可する設定を行い、SSH 接続できるアクセス元を制限してより安全な利用が推奨されています。

## SSH リモート接続
### Mac

```
chmod 600 ./handson.pem
```

```
ssh -i /path/key-pair-name.pem instance-user-name@instance-public-dns-name
```

```
ssh -i ./handson.pem ubuntu@
```

### Windows
TODO: 重信先生のトレーニングコース時の接続方法を利用した方がいい

[【初心者向け】Amazon EC2にSSH接続する【Windows、Macintosh】 \| DevelopersIO](https://dev.classmethod.jp/articles/aws-beginner-ec2-ssh/)

## EC2インスタンスの停止
TODO:
トレーニングの日まで停止して課金を抑制する手順と、EC2の課金方式を補足で説明



# 参考
- [スケーラブル Web サイト構築ハンズオン](https://catalog.us-east-1.prod.workshops.aws/workshops/47782ec0-8e8c-41e8-b873-9da91e822b36/ja-JP)