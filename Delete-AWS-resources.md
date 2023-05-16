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
TODO: 
