# EC2 インスタンスの起動停止操作手順
トレーニングが終了するまでの間、EC2インスタンスを使用しないときはインスタンスを停止し、必要なときにインスタンスを起動することでAWSの利用費を抑えられます。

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