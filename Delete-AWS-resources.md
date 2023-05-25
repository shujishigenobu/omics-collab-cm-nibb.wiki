# トレーニング終了後に実施する作業手順
トレーニング終了後、トレーニングのために作成したリソースをすべて削除します。リソースが残ったままだと不必要な課金が発生する可能性があります。

解析環境作成手順によって削除の仕方が異なります。ご自身が最初に[Set up AWS](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS)で選択した作成方法の削除手順に従ってください。

1. AWS の環境構築からはじめるを選択した方向けの削除方法
1. AWS の環境作成はスキップしてアプリケーションのセットアップからはじめるを選択した方向けの削除方法

# 1. AWS の環境構築からはじめるを選択した方向けの削除方法
## **インスタンスの削除**
EC2インスタンスを削除する前に、EBS Volume IDをメモしておきます。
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