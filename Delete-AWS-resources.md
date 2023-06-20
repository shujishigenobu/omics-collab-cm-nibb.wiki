# トレーニング終了後に実施する作業手順
トレーニング終了後、今回作成した AWS 上のリソースをすべて削除します。リソースが残ったままだと不必要な課金が発生する可能性があります。

解析環境作成手順によって削除の仕方が異なります。ご自身が最初に[Set up AWS](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS)で選択した作成方法の削除手順に従ってください。

1. AWS の環境構築からはじめるを選択した方向けの削除方法
1. AWS の環境作成はスキップしてアプリケーションのセットアップからはじめるを選択した方向けの削除方法
## 補足 解析結果を残しておきたい場合
EC2 インスタンスのディスク（EBS）を削除すると EC2 インスタンスに保存されていたデータも削除されます。
トレーニングで実施した解析結果を保存するときの方法を紹介します。

1. ローカル PC へ退避
1. AMI を作成し AWS 上にバックアップデータを保持
1. S3 へデータを退避

2、3の方法は AWS 特有の操作が必要になるため参考情報を紹介します。
### 1. ローカル PC へ退避
ローカル PC へ必要なデータを退避させたあとに AWS 上のリソースを削除を行ってください。

トレーニングの中で[ゲノムブラウザのマッピング結果の可視化](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/pl1-RNA-seq-basic#%E3%82%B2%E3%83%8E%E3%83%A0%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%81%A7%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E7%B5%90%E6%9E%9C%E3%82%92%E5%8F%AF%E8%A6%96%E5%8C%96)時にローカル PC へ必要なデータを転送を行いました。同じ要領で EC2 インスタンスに保存されているデータをローカル PC へコピーします。

転送コマンド例

```
scp -i ~/.ssh/handson.pem ubuntu@[instance-public-dns-name]:/home/ubuntu/project-1/
```
### 2. AMI を作成し AWS 上にバックアップデータを保持
EC2 インスタンスのバックアップを作成しておくと、EC2 インスタンス削除してもバックアップから EC2 インスタンスを復元できます。ただし、**バックアップデータ量に応じた利用費が発生します。**

ディスク（`EBS`）のバックアップのことを Amazon EBS スナップショットと呼びます。EBS スナップショットに加えて、アプリケーションやライブラリのインストール、起動時に実行する設定などの情報が含めた EC2 インスタンスのバックアップのことを AMI（`Amazon Machine Image`）と呼びます。本演習で使用した EC2 インスタンスの AMI を作成すると OS（Ubuntu）上でセットアップした Bioconda 環境も含めたバックアップデータとなります。

AMI の作成の方法は以下のリンクを参考にしてください。

[Amazon EC2 インスタンスからの AMI の作成 \- AWS Toolkit for Visual Studio](https://docs.aws.amazon.com/ja_jp/toolkit-for-visual-studio/latest/user-guide/tkv-create-ami-from-instance.html)

#### AMI の保存料について
AMI の保存料は EBS スナップショットの使用量に対しての従量課金です。
ただし、EBS の空のブロック（未使用のストレージ部分）は EBS スナップショットとしては保存されないため、EBS スナップショットは、EBS よりも小さくなることが一般的です。ですが、実際にどれほど小さくなるか事前に見積ることができません。

保存単価は $0.05/GB です。（2023/6/6 現在の東京リージョンの価格）※ 利用単価は変更になる可能性がありますので最新の情報をご確認ください。

[ハイパフォーマンスブロックストレージの料金 – Amazon EBS の料金 – Amazon Web Services](https://aws.amazon.com/jp/ebs/pricing/)
### 3. S3 へデータを退避
AWS S3（`Amazon Simple Storage Service`）は大量のデータストレージのバックアップ、アーカイブ、データ共有のために使用される低価格なオブジェクトストレージサービスです。

本演習で構築した EC2 インスタンスから[AWS CLI](https://aws.amazon.com/jp/cli/)を利用して S3 へデータをコピーできます。AWS アカウント上ので作業が多く不慣れですと難しいため必要作業の概要のみ紹介します。

1. Amazon S3 サービスでデータ退避用の S3 バケットの作成
1. EC2 インスタンスへ S3 へのアクセス許可（IAM ロール）
1. AWS CLI によるコマンド操作

#### S3 の保存料について
保存単価は $0.025/GB です。（2023/6/6 現在の東京リージョンの価格）※ 利用単価は変更になる可能性がありますので最新の情報をご確認ください。

上記単価は頻繁にデータアクセスが発生することを想定した標準クラスというストレージに保存した場合の単価です。年に 1-2 回のアクセスしか想定しないアーカイブ用のストレージクラス（`S3 Glacier Deep Archive `）もあり、$0.002/GB で利用できます。非常に安価な価格で保存できるため、大量のデータの保存先、オンプレミスのストレージのバックアップ先などとしても活用できます。

[料金 \- Amazon S3 ｜AWS](https://aws.amazon.com/jp/s3/pricing/)

# 1. AWS の環境構築からはじめるを選択した方向けの削除方法
## **インスタンスの削除**
EC2 インスタンスを削除する前に、EBS Volume IDをメモしておきます。
`handson-ec2` インスタンスを選択し、ストレージタブのブロックデバイスセクションで`ボリューム ID`をメモしておきます。
<img width="1214" alt="ec2-ebs-1" src="https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/48885782/5f3014bf-295d-4869-92e8-85a4715ef15f">

`handson-ec2` インスタンスを選択し、`インスタンスの状態`、`インスタンスを終了`を選択します。

<img width="1207" alt="terminate_ec2_1" src="https://user-images.githubusercontent.com/48885782/235638108-a3c335b1-bbf5-43c9-b4e9-96ee1f84d4b3.png">

確認を求められたら、`終了`を選択します。インスタンスにアタッチされたルート EBS ボリュームも削除されます。

<img width="600" alt="terminate_ec2_2" src="https://user-images.githubusercontent.com/48885782/235638143-49cf3909-e44e-4a66-a27b-0d31915c184c.png">

## **EBSの削除**
インスタンスにアタッチされているルート EBS ボリュームは、EC2 インスタンスが終了すると削除されます。念のため、EBS ボリュームが削除されているか確認します。
EC2 の管理画面へ移動して、左側の項目から`ボリューム`をクリックします。前のステップでメモしたボリュームIDを使用して、EBSボリュームがあるかどうかを確認します。EBSボリュームがある場合は、削除します。

<img width="1453" alt="ebs_1" src="https://user-images.githubusercontent.com/48885782/235638237-e64facb5-cd44-4cd7-abbf-ee3a15658bec.png">

## **セキュリティグループの削除**
EC2の管理画面へ移動して、左側の項目から`セキュリティグループ`をクリックします。`handson-ec2-sg`セキュリティグループを選択し、`アクション`,`セキュリティグループを削除`を選択します。

<img width="1412" alt="ec2-sg3" src="https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/48885782/055d2733-78b2-42f5-b1d3-3f04865de660">

確認を求められたら、`削除`を選択します。

<img width="923" alt="ec2-sg4" src="https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/48885782/fb9ef9fc-1e28-4235-ae24-959d724bd60b">

以上で演習で使用した AWS リソースの削除作業は完了です。

# 2. AWS の環境作成はスキップしてアプリケーションのセットアップからはじめるを選択した方向けの削除方法
## 構築した AWS 環境を削除
上部の検索ボックスに `cloudformation` と入力し、表示された **CloudFormation** をクリックして、CloudFormation の管理画面へ移動します。

![AWS Management Console - Google Chrome 2023-05-08 ](https://user-images.githubusercontent.com/129939301/236714306-5e78743c-d455-4eac-9638-2b6aa0525fd6.png)

「handson-aws」の左を選択し、「削除」を押下します。

![k-hiraki-screenshot_01_2023_05_19_152556](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/22afbf18-4ecf-4746-b4da-97f697ed6969)

確認画面が表示されるため、「削除」を押下して削除完了です。

![k-hiraki-screenshot_01_2023_05_19_152801](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/644ac583-f846-42c9-bb8d-7010d0cb8089)

## 注意

下記ケースの場合、CloudFormationの削除が失敗または完了しない可能性があります。
- CloudFormation で作成された VPC 内に手動で EC2 やその他サービスを起動している場合
- CloudFormation で作成された EC2 に手動で設定を追加または変更を加えた場合

手動で作成したものを削除してから、 CloudFormation の削除を試みてください。