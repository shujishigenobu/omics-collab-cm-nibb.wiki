# CloudFormationを使用したAWS 環境セットアップフロー

# 事前準備

下記ページより
- [AWS アカウント開設](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS#aws-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E9%96%8B%E8%A8%AD)
- [SSH キーペアの作成](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Set-up-AWS#ssh-%E3%82%AD%E3%83%BC%E3%83%9A%E3%82%A2%E3%81%AE%E4%BD%9C%E6%88%90)
- CloudFormationテンプレートの[ダウンロード](https://github.com/shujishigenobu/omics-collab-cm-nibb/blob/main/wiki_data/files/aws-setup-template.yml)  

の作業をお願いいたします。

# AWS の環境構築からはじめる

AWS マネジメントコンソールにログインしましょう。右上に表示される文字が「東京」になっていない場合はクリックして東京へ変更してください。

### 補足

#### 東京リージョン

「東京」と選択した箇所はリージョンと呼ばれています。AWS のリージョンとは、AWS が世界中に展開しているデータセンターの物理的な場所のことです。本演習では東京にあるデータセンターを利用します。

## CloudFormationスタックの作成

CloudFormationと呼ばれるAWSリソースの自動化されたデプロイメントを行うサービスを使用し、EC2 インスタンスと呼ばれる仮想マシンを AWS 上で起動します。
Linux のディストリビューションは Bioinfomatics 環境セットアップ手順でよく利用されている Ubuntu を採用します。

上部の検索ボックスに cloudformation と入力し、表示された CloudFormation をクリックして、CloudFormation の管理画面へ移動します。

![AWS Management Console - Google Chrome 2023-05-08 ](https://user-images.githubusercontent.com/129939301/236714306-5e78743c-d455-4eac-9638-2b6aa0525fd6.png)

「スタックの作成」を選択します。
![CloudFormation - Google Chrome 2023-05-08 09 58 481](https://user-images.githubusercontent.com/129939301/236714321-fe8fc3b4-6ab2-48fc-8e0d-50495fb2c9f1.png)






