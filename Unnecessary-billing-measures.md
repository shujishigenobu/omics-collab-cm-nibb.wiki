# EC2 インスタンスの起動停止操作手順
## **EC2インスタンスの料金**

トレーニングが終了するまでの間、EC2インスタンスを使用しないときはインスタンスを停止し、必要なときにインスタンスを起動することでAWSの利用費を削減できます。

EC2インスタンスは、リージョン、インスタンスタイプ、オペレーティングシステム、EBSボリューム、およびインスタンスの実行時間などに基づいて課金されます。EC2インスタンスは時間単位で課金されます。本トレーニングで利用するEC2インスタンスを起動した場合（東京リージョンでUbuntuオペレーティングシステムを搭載したt3a.xlargeインスタンス）1時間あたり約0.2028ドルの利用費が発生します。

## **インスタンスの停止**
`handson-ec2` インスタンスを選択し、`インスタンスの状態`、`インスタンスを停止`を選択します。

<img width="1179" alt="stop_ec2_1" src="https://user-images.githubusercontent.com/48885782/235637904-806589a1-9b97-4600-9e95-d63884ed095d.png">

確認を求められたら、[停止]を選択します。

<img width="642" alt="stop_ec2_2" src="https://user-images.githubusercontent.com/48885782/235637941-aaab1d1b-3723-406d-b3fa-0e3e75324470.png">

インスタンスを停止するのに数分かかることもあります。インスタンスステータスが`停止済み`に変わります。

<img width="1211" alt="stop_ec2_3" src="https://user-images.githubusercontent.com/48885782/235637985-8f34c2a6-33e8-405a-ba69-cd25af49688d.png">

## **インスタンスの起動**
`handson-ec2` インスタンスを選択し、`インスタンスの状態`、`インスタンスを開始`を選択します。

<img width="1192" alt="start_ec2_1" src="https://user-images.githubusercontent.com/48885782/235638025-e67862cb-fd2c-42df-9f2d-8290c8a7ccd3.png">

インスタンスのステータスが`実行中`になり、ステータスチェックが`2/2 のチェックに合格しました`になったら、インスタンスへSSH接続ができます。

<img width="1187" alt="start_ec2_2" src="https://user-images.githubusercontent.com/48885782/235638065-5cb29c3b-be6b-4452-a11c-95ad52d3e161.png">

# トレーニング終了後に実施する作業手順
## すべてのリソースの削除
トレーニング終了後、トレーニングのために作成したリソースをすべて削除します。リソースが残ったままだと不必要な課金が発生する可能性があります。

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