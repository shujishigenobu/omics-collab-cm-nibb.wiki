# AWS の環境構築からはじめる
## 設定手順
AWS マネジメントコンソールにログインしましょう。右上に表示される文字が **「東京」** ではない場合はクリックして東京へ変更してください。

<img width="976" alt="Notification_Center-42" src="https://user-images.githubusercontent.com/12785436/231081803-d031d101-2208-44a7-8f0f-c1dca607efaf.png">

### 補足
#### 東京リージョン
「東京」と選択した箇所はリージョンと呼ばれています。AWS のリージョンとは、AWS が世界中に展開している物理的なデータセンターがある地域のことです。本演習では東京のデータセンターを利用します。

[AWS グローバルインフラストラクチャ \| AWS](https://aws.amazon.com/jp/about-aws/global-infrastructure/)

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

キーペアを作成すると`hadson.pem`ファイルが自動的にダウンロードされます。

**注意:キーペアの再ダウンロードはできません。**

トレーニング受講中の間は必要になりますので大切に保管してお願いします。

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
  - `1a`の他には末尾違いの`ap-northeast-1c`と`ap-northeast-1d`があり見間違いやすいのでご注意ください
- パブリック IP の自動割り当ては有効化であること
- セキュリティグループを作成するが選択し、セキュリティグループ名は`handson-ec2-sg`と入力し、説明は`Security group for Handson EC2`と入力します。

<img width="703" alt="ec2-sg2" src="https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/48885782/8af1edcc-81d3-4418-af80-8d30ca9536b2">



<img width="519" alt="ec2-sg1" src="https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/48885782/4d80d1b2-2806-485f-9543-f084c9f20990">


ストレージは`30`と入力します。

<img width="808" alt="Notification_Center-54" src="https://user-images.githubusercontent.com/12785436/231095079-b6d36f84-3363-4dee-a854-311995eda6b7.png">

インスタンスを起動をクリックします。

<img width="805" alt="Notification_Center-55" src="https://user-images.githubusercontent.com/12785436/231095080-d01be8d6-79f8-4dfd-ad3b-a10f02b1329b.png">

成功と表示されることを確認してください。仮想マシンの作成作業は完了です。

<img width="1111" alt="Notification_Center-56" src="https://user-images.githubusercontent.com/12785436/231095084-bde8adca-737d-4b1a-8c5f-29f4c84c5b5a.png">

### 補足
#### EC2インスタンス
EC2 は Elastic Compute Cloud（EC2）の略称で、仮想マシン（仮想サーバー）を実行できる AWS のサービスです。仮想マシンのことを AWS ではインスタンスと呼ばれています。インスタンスのスペックは CPU、メモリ、ネットワーク帯域幅、ディスクサイズ、GPU 有無などの柔軟に変更できます。利用料金はインスタンスを起動している間だけ費用が発生する従量課金となっており、インスタンスを停止すると費用は発生しません。ただし、インスタンスを停止しても永続的なデータ保存領域のディスク（SSD）はディスクサイズに応じた費用が発生します。

本演習で使用するインスタンス（`t3a.xlarge`）は1時間起動すると$0.1958の利用費が発生します。

#### インスタンスタイプ
本演習では`t3a.xlarge`というインスタンスタイプを利用します。インスタンスタイプの詳細は画像引用元の資料をご確認ください。解析処理の実行に必要なメモリ4GB以上かつ、利用費が安価なインスタンスタイプとして選定しています。

<img width="1097" alt="20210603-Instance_Choice_and_Graviton2_pdf" src="https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/12785436/cba9b32c-31b8-4c5c-b074-6f47c963eec4">

画像引用: [20210603\-Instance\_Choice\_and\_Graviton2\.pdf](https://pages.awscloud.com/rs/112-TZM-766/images/20210603-Instance_Choice_and_Graviton2.pdf)

#### セキュリティグループの設定
セキュリティグループはファイアウォールのようなもので、ネットワークトラフィックを制御するための仕組みです。
アプリケーションの必要なポートを外部（インターネットからや、同じ AWS のネットワーク内）からアクセス許可・拒否を設定して利用します。
本演習では SSH 接続を許可するためのセキュリティグループの設定は厳しく制限していません。一般的には特定グローバル IP アドレスからのアクセスに限定して、さらに特定のポートへの通信にのみ限定して許可する設定を行い、SSH 接続できるアクセス元を制限してより安全な利用が推奨されています。

#### グローバル IP アドレス
グローバル IP アドレスは AWS ではパブリック IP アドレスとも呼ばれます。インターネットに接続されているコンピュータや通信機器を個々に特定するための一意で割り当てられた IP アドレスのことです。

# SSH リモート接続確認
ここまでの作業で AWS 上に仮想マシンが起動しました。お手元のパソコンから仮想マシンへリモート接続できるか確認しましょう。

[SSH Remote Connection](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection)

# 参考
- [スケーラブル Web サイト構築ハンズオン](https://catalog.us-east-1.prod.workshops.aws/workshops/47782ec0-8e8c-41e8-b873-9da91e822b36/ja-JP)