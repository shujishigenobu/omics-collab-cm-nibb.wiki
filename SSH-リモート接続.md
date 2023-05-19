## SSH接続先情報の確認

実際にSSH接続の手順を実施する前に、  
SSH接続に必要なIPアドレスまたはFQDNの確認を行います。

上部の検索窓に`EC2`と入力し、「EC2」を選択します。

![k-hiraki-screenshot_01_2023_05_19_101818](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/4a45a9db-3baa-4055-a591-c7375c452518)

「インスタンス（実行中）」を選択します。

![k-hiraki-screenshot_01_2023_05_19_102058](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/4d0cec06-8394-443d-bb61-bd1865e42df0)

続いて①の箇所にチェックを入れると、下部が表示されます。  
②または③が今回使用するIPアドレスまたはFQDNとなりますので、メモ帳等に控えてください。  

![k-hiraki-screenshot_01_2023_05_19_102231](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/a860487b-d18b-4d39-9509-a98c82f31ad5)

> **warning**  
> EC2は、停止することが可能です。  
> EC2を停止した場合、上記のIPアドレスまたはFQDNは別のものに置き換わってしまうため、  
> 再度起動する場合には、もう一度IPアドレスまたはFQDNの確認をお願いいたします。

#### IPアドレス

インターネット上のデバイスを識別するための一意の番号です。  
コンピューターやスマートフォンなど、インターネットに接続された機器はそれぞれIPアドレスを持ち、データの送受信に使用されます。  
IPアドレスは数字の組み合わせで表され、例えば「192.0.2.0」のような形式です。

#### FQDN  

ウェブサイトやオンラインのリソースにアクセスするための完全なドメイン名です。例えば、「www.example.com」のような形式です。  
FQDNは、人間が覚えやすい名前で、インターネット上の特定の場所を指定するために使用されます。  
ウェブブラウザでFQDNを入力すると、対応するウェブサイトやサーバーにアクセスできます。

## SSH リモート接続
### Mac

「ターミナル」アプリを起動します。  

ターミナル起動後、事前にAWSで作成しダウンロードされたキーペアを作成したフォルダへ移動します。  
<>の中に実際のパスを入力してください。
```
mv <キーペアが保存されたファイルのパス> ~/.ssh

例） mv /Users/Handson-user/Downloads/handson.pem ~/.ssh 
```
続いてキーペアの権限を変更します。
```
chmod 600 ~/.ssh/handson.pem
```
接続の準備ができたため下記コマンドでSSH リモート接続をします。
<>の中に事前に確認したIPアドレスまたはFQDNを入力してください。
```
ssh -i ~/.ssh/handson.pem ubuntu@<EC2インスタンスのパブリックIPアドレス>

例） ssh -i ~/.ssh/handson.pem ubuntu@52.119.161.5
```

### Windows

#### WSLのインストール

アプリの検索から`PowerShell`と入力し、右クリックし「管理者として実行」を選択します。

![k-hiraki-screenshot_01_2023_05_19_115534](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/2b01dc3b-e507-4930-8564-7651140f2948)

PowerShell上で下記コマンドを実行します。

```
PS C:\windows\system32> wsl --install
```

下記が出力されたらインストールが完了です。  
```
Ubuntu はインストールされました。
要求された操作は正常に終了しました。変更を有効にするには、システムを再起動する必要があります。
PS C:\windows\system32>
```

**ご利用のPCを再起動する必要があるため、PC再起動をお願いいたします。**

再起動完了後、ubuntuアプリが起動します。  

![k-hiraki-screenshot_01_2023_05_19_121500](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/368035ed-5ae3-481b-9e22-bac409951a05)

下記の質問に対して任意のユーザ名とパスワードを設定します  
`Enter new UNIX username:` 任意のユーザ名  
`New password:` 任意のパスワード  
`Retype new password:` パスワードをもう一度入力  
※パスワードを入力するは、パスワード自体は画面に表示されませんので注意してください。

![k-hiraki-screenshot_01_2023_05_19_121831](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/79a6c2a6-a6f7-4e1e-a124-f89b72c1a143)



TODO: 重信先生のトレーニングコース時の接続方法を利用した方がいい

[【初心者向け】Amazon EC2にSSH接続する【Windows、Macintosh】 \| DevelopersIO](https://dev.classmethod.jp/articles/aws-beginner-ec2-ssh/)
