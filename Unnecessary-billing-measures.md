## **EC2インスタンスの料金**

EC2インスタンスは、リージョン、インスタンスタイプ、オペレーティングシステム、EBSボリューム、Amazon EC2との間で転送されるデータ、およびインスタンスの実行時間に基づいて課金されます。EC2インスタンスは時間単位で課金されます。東京リージョンでUbuntuオペレーティングシステムを搭載したt3a.xlargeインスタンスの場合、1時間あたり約0.2028ドルです。

トレーニングが終了するまで、使用しないときはEC2インスタンスを停止し、必要なときにインスタンスを起動することでコストを削減することができます。


## **インスタンスの停止**
`handson-ec2` インスタンスを選択し、`インスタンスの状態`、`インスタンスの停止`を選択します。

<img width="1179" alt="stop_ec2_1" src="https://user-images.githubusercontent.com/48885782/235637904-806589a1-9b97-4600-9e95-d63884ed095d.png">

確認を求められたら、[停止]を選択します。

<img width="642" alt="stop_ec2_2" src="https://user-images.githubusercontent.com/48885782/235637941-aaab1d1b-3723-406d-b3fa-0e3e75324470.png">

インスタンスを停止するのに数分かかることもあります。インスタンスステータスが`終了済み`に変わります。

<img width="1211" alt="stop_ec2_3" src="https://user-images.githubusercontent.com/48885782/235637985-8f34c2a6-33e8-405a-ba69-cd25af49688d.png">

## **インスタンスの起動**
`handson-ec2` インスタンスを選択し、`インスタンスの状態`、`インスタンスの開始`を選択します。

<img width="1192" alt="start_ec2_1" src="https://user-images.githubusercontent.com/48885782/235638025-e67862cb-fd2c-42df-9f2d-8290c8a7ccd3.png">

インスタンスのステータスが`実行中`になり、ステータスチェックが`2/2 のチェックに合格しました`になったら、インスタンスに接続できます。
<img width="1187" alt="start_ec2_2" src="https://user-images.githubusercontent.com/48885782/235638065-5cb29c3b-be6b-4452-a11c-95ad52d3e161.png">

## リソースの削除
トレーニング終了後、トレーニングのために作成したリソースをすべて削除します。

### **インスタンスの削除**
`handson-ec2` インスタンスを選択し、`インスタンスの状態`、`インスタンスの終了`を選択します。

<img width="1207" alt="terminate_ec2_1" src="https://user-images.githubusercontent.com/48885782/235638108-a3c335b1-bbf5-43c9-b4e9-96ee1f84d4b3.png">

確認を求められたら、`終了`を選択します。インスタンスにアタッチされたルート EBS ボリュームも削除されます。

<img width="600" alt="terminate_ec2_2" src="https://user-images.githubusercontent.com/48885782/235638143-49cf3909-e44e-4a66-a27b-0d31915c184c.png">

### **EBSの削除**
インスタンスにアタッチされているルート EBS ボリュームは、EC2 インスタンスが終了すると削除されます。念のため、EBS ボリュームが削除されているか確認します。
EC2 の管理画面へ移動して、左側の項目から`ボリューム`をクリックします。は、EBS Volumeがあるかどうかを確認します。EBSボリュームがある場合は、削除します。

<img width="1453" alt="ebs_1" src="https://user-images.githubusercontent.com/48885782/235638237-e64facb5-cd44-4cd7-abbf-ee3a15658bec.png">

### **セキュリティグループの削除**
EC2の管理画面へ移動して、左側の項目から`セキュリティグループ`をクリックします。`launch-wizard-1`セキュリティグループを選択し、`アクション`,`セキュリティグループを削除`を選択します。

<img width="1399" alt="sg_2" src="https://user-images.githubusercontent.com/48885782/235638267-7d5b6024-92eb-4bf3-96bf-2f1892fbba2a.png">

確認を求められたら、`削除`を選択します。

<img width="1001" alt="sg_3" src="https://user-images.githubusercontent.com/48885782/235638348-c3d006b1-eda6-462f-91a4-e16b4214c15b.png">
