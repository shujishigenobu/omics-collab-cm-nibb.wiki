# CloudFormationを使用したAWS 環境セットアップフロー

# 事前準備

下記ページより
- [AWS アカウント開設](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS#aws-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E9%96%8B%E8%A8%AD)
- [SSH キーペアの作成](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS#ssh-%E3%82%AD%E3%83%BC%E3%83%9A%E3%82%A2%E3%81%AE%E4%BD%9C%E6%88%90)
- CloudFormation テンプレートの[ダウンロード](https://github.com/shujishigenobu/omics-collab-cm-nibb/blob/main/wiki_data/files/aws-setup-template.yml)  

の作業をお願いいたします。

# AWS の環境構築からはじめる

AWS マネジメントコンソールにログインしましょう。右上に表示される文字が「東京」になっていない場合はクリックして東京へ変更してください。

## CloudFormationスタックの作成

CloudFormation と呼ばれるAWSリソースの自動化されたデプロイメントを行うサービスを使用し、EC2 インスタンスと呼ばれる仮想マシンを AWS 上で起動します。  
Linux のディストリビューションは Bioinfomatics 環境セットアップ手順でよく利用されている Ubuntu を採用します。

上部の検索ボックスに `cloudformation` と入力し、表示された **CloudFormation** をクリックして、CloudFormation の管理画面へ移動します。

![AWS Management Console - Google Chrome 2023-05-08 ](https://user-images.githubusercontent.com/129939301/236714306-5e78743c-d455-4eac-9638-2b6aa0525fd6.png)

「スタックの作成」を選択します。  

![CloudFormation - Google Chrome 2023-05-08 09 58 481](https://user-images.githubusercontent.com/129939301/236714321-fe8fc3b4-6ab2-48fc-8e0d-50495fb2c9f1.png)

以下の通り選択します。
- 前提条件 - テンプレートの準備： テンプレートの準備完了
- テンプレートの指定
  - テンプレートソース： テンプレートファイルのアップロード
  - テンプレートファイルのアップロード： 「ファイルの選択」 ※先にダウンロードした _**aws-setup-template.yml**_ を選択

上記選択完了後、「次へ」を押下します。

![screenshot_01](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/904744f4-3ca7-4d87-b2a2-1c75c7a5220a)

以下の通り入力・選択します。
- スタックの名前： `handson-aws`
- KeyName： `handson` ※プルダウンで表示されるため先に作成したキーペアを選択します。

上記選択完了後、「次へ」を押下します。

![screenshot_03](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/0281e347-a797-4ca7-bd7c-343b4dadef25)

下へスクロールし、何も変更せず「次へ」を押下します。

![screenshot_04](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/a60078a6-516f-4204-b28a-76721ebcc3fc)

下へスクロールし、何も変更せず「送信」を押下します。

![screenshot_05](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/7811540b-6c7d-432a-bb4e-16ea69884916)

画面遷移し数分ほど経過し更新すると「CREATE_COMPLETE」と表示されていれば作成完了です。

![screenshot_06](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/03d4f6f2-c715-44f8-864b-b55f22d5e49c)

### 補足

#### CloudFormation  
AWS CloudFormationは、IaC（「Infrastructure as Code（コードとしてのインフラストラクチャ）」の略称）の一種で、  
テンプレートファイルを使用してAWSサービスの構築を自動化し、構成のセットアップを簡素化します。  
IaCとは、リソースをコードとして管理する手法です。
手動作業を自動化し、効率性と正確性を向上させます。クラウド環境で特に有用で、Terraform や AWS CloudFormation などのツールが利用されます。

# 作成した EC2 インスタンスへSSH接続

[SSH リモート接続](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E6%8E%A5%E7%B6%9A)のページを参照し、接続してください。

# 構築した AWS 環境を削除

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