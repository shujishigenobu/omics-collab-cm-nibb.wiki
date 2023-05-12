## SSH リモート接続
### Mac

「ターミナル」アプリを起動します。  

ターミナル起動後、下記コマンドでフォルダを作成します。
```
mkdir ~/.ssh
```
事前にAWSで作成しダウンロードされたキーペアを作成したフォルダへ移動します。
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
<>の中に実際のIPアドレスを入力してください。
```
ssh -i ~/.ssh/handson.pem ubuntu@<EC2インスタンスのパブリックIPアドレス>

例） ssh -i ~/.ssh/handson.pem ubuntu@52.119.161.5
```


### Windows
TODO: 重信先生のトレーニングコース時の接続方法を利用した方がいい

[【初心者向け】Amazon EC2にSSH接続する【Windows、Macintosh】 \| DevelopersIO](https://dev.classmethod.jp/articles/aws-beginner-ec2-ssh/)
