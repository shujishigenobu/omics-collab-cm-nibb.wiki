# SSH 接続先情報の確認

仮想マシンへ SSH 接続の手順を実施する前に、
SSH 接続に必要なパブリック IPv4 アドレスまたは、パブリック IPv4 DNS の確認を行います。

上部の検索窓に`EC2`と入力し、「EC2」を選択します。

![k-hiraki-screenshot_01_2023_05_19_101818](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/4a45a9db-3baa-4055-a591-c7375c452518)

「インスタンス（実行中）」を選択します。

![k-hiraki-screenshot_01_2023_05_19_102058](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/4d0cec06-8394-443d-bb61-bd1865e42df0)

続いて①の箇所にチェックを入れると、下部が表示されます。
②または③が今回使用するパブリック IPv4 アドレスまたは、パブリック IPv4 DNS となりますので、メモ帳等に控えてください。

![k-hiraki-screenshot_01_2023_05_19_102231](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/a860487b-d18b-4d39-9509-a98c82f31ad5)

> **warning**
> EC2 は停止・開始することができます。
> EC2 を停止した場合、上記のパブリック IPv4 アドレスまたは、パブリック IPv4 DNS は別の値に置き換わります。
> 再度起動（停止・開始）する場合には、もう一度パブリック IPv4 アドレスまたは、パブリック IPv4 DNS の確認をお願いいたします。


## 補足
### パブリック IPv4 アドレス

EC2インスタンスに割り当てられたグローバルなネットワークアドレスです。
これにより、インターネット上からEC2インスタンスにアクセスできます。
パブリック IPv4 アドレスは一意であり、EC2インスタンスが起動中である限り一貫して同じアドレスを保持します。
パブリック IPv4 アドレスは、EC2 インスタンスが再起動（停止・開始）するたびに変更されるため注意が必要です。
※ 同じパブリック IPv4 アドレスを継続して使用したい場合は、Elastic IP アドレスを使用する必要があります。

### パブリック IPv4 DNS

パブリック IPv4 DNS は、Amazon DNS サーバーがパブリック IPv4 DNS に表記されている名前の名前解決を試みると、
インスタンスのパブリック IPv4 アドレスおよび、インスタンスのプライベート IPv4 アドレスを返します。
パブリック IPv4 DNS は EC2 インスタンスが再起動（停止・開始）するたびに変更される可能性があるので注意が必要です。
※ 同じパブリック IPv4 DNS を継続して使用したい場合は、Elastic IP アドレスを使用する必要があります。

# SSH リモート接続

使用している PC の OSによって接続手順が異なります。Mac の場合は[こちら](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection#mac)から、
 Windows の場合は[こちら](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection#windows)から実施してください。
## Mac

「ターミナル」アプリを起動します。

ターミナル起動後、事前に Set Up AWS via Console / for CloudFormation の項目で作成しダウンロードされたキーペアを作成したフォルダへ移動します。
<>の中に実際のパスを入力してください。
```
mv <キーペアが保存されたファイルのパス> ~/.ssh

例） mv /Users/Handson-user/Downloads/handson.pem ~/.ssh
```
続いてキーペアのアクセス権限を変更します。
```
chmod 600 ~/.ssh/handson.pem
```
接続の準備ができたため下記コマンドで SSH リモート接続をします。
<>の中に事前に確認したパブリック IPv4 アドレスまたは、パブリック IPv4 DNS を入力してください。
```
ssh -i ~/.ssh/handson.pem ubuntu@< EC2 インスタンスのパブリックIPアドレス>

例） ssh -i ~/.ssh/handson.pem ubuntu@52.119.161.5
```

[SSH リモート接続完了](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection#ssh-%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E6%8E%A5%E7%B6%9A%E5%AE%8C%E4%BA%86)へ進んでください。

## Windows

初回SSH接続時は[こちら](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection#wsl-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E5%88%9D%E5%9B%9E%E3%81%AE%E3%81%BF)から、2回目以降の場合は[こちら](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection#ssh%E6%8E%A5%E7%B6%9A2%E5%9B%9E%E7%9B%AE%E4%BB%A5%E9%99%8D)から実施してください。

### wsl のインストール（初回のみ）

アプリの検索から`PowerShell`と入力し、右クリックし「管理者として実行」を選択します。

![k-hiraki-screenshot_01_2023_05_19_115534](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/2b01dc3b-e507-4930-8564-7651140f2948)

PowerShell 上で下記コマンドを実行します。

```
wsl --install
```

下記が出力されたらインストールが完了です。
```
Ubuntu はインストールされました。
要求された操作は正常に終了しました。変更を有効にするには、システムを再起動する必要があります。
PS C:\windows\system32>
```

アプリの検索から`windowsの機能`と入力し、「windowsの機能の有効化または無効化」を開きます。

![k-hiraki-screenshot_01_2023_05_19_134344](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/5722fdc6-f140-4da3-9bf0-f7d2d7787858)

「windowsの機能」が開いたら、`Linux 用 Windowsサブシステム` と `仮想マシンプラットフォーム`の左側にチェックを入れ、「OK」を選択します。

![k-hiraki-screenshot_01_2023_05_19_134603](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/03dd09bd-7d11-4e70-a4ea-87257bf10a5e)

**PC の再起動を促されるため、PC 再起動をお願いいたします。**

再起動完了後、ubuntu アプリが起動します。

![k-hiraki-screenshot_01_2023_05_19_121500](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/368035ed-5ae3-481b-9e22-bac409951a05)

下記の質問に対して任意のユーザ名とパスワードを設定します
`Enter new UNIX username:` 任意のユーザ名
`New password:` 任意のパスワード
`Retype new password:` パスワードをもう一度入力
※パスワードを入力する際は、パスワード自体は画面に表示されませんので注意してください。
また、のちほど使用するため覚えやすいものを設定してください。

![k-hiraki-screenshot_01_2023_05_19_121831](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/79a6c2a6-a6f7-4e1e-a124-f89b72c1a143)

アプリの検索から`PowerShell`と入力し、右クリックし「管理者として実行」を選択します。

![k-hiraki-screenshot_01_2023_05_19_115534](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/2b01dc3b-e507-4930-8564-7651140f2948)


下記コマンドで WSL のデフォルトバージョンをWSL2にします。

```
wsl --set-default-version 2
```

下記コマンドで ubuntu に切り替えます。
ここでプロンプト（コマンドの前にあらかじめ書かれているもの）が、
`PS C:\Users\(windowsユーザ名)>`から`<ユーザ名>@<PC端末名>:/mnt/c/Users/(windowsユーザ名)$`に切り替わります。

```
wsl
```

下記を実行します。
※パスワードが要求されるため事前に設定したパスワードを入力してください。

```
sudo apt-get update
```

下記コマンドを実行します。

```
sudo apt install gcc -y
```

下記コマンドを実行して、キーペアを wsl 上にコピーします。
パスの指定の仕方が、
- 「\（バックスラッシュ）」から「/（スラッシュ）」
- 「C:」から「/mnt/c/」

に変わるため注意してください。

```
cp <キーペアが配置されているパス> /tmp/

例）Windows上のパスが"C:\Users\xxxxxxx\Downloads\handson.pem"の場合
cp /mnt/c/Users/xxxxxxx/Downloads/handson.pem /tmp/
```

続いてコピーしたキーペアの権限を変更します。

```
sudo chmod 600 /tmp/handson.pem
```

下記コマンドで SSH 接続します。
ここで事前に控えた EC2 インスタンスの パブリックIPv4アドレスまたは パブリック IPv4 DNS を使用します。

```
ssh -i /tmp/handson.pem ubuntu@<EC2 インスタンスの パブリックIPv4アドレスまたは パブリック IPv4 DNS>

例）
ssh -i /tmp/handson.pem ubuntu@192.0.2.0
または
ssh -i /tmp/handson.pem ubuntu@ec2-192-0-2-0.ap-northeast-1.compute.amazonaws.com
```

### SSH接続2回目以降

アプリの検索から`PowerShell`と入力し、「PowerShell」を開きます。

![k-hiraki-screenshot_01_2023_05_19_150234](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/129939301/4abc0695-5f35-40a4-b3b2-f1262a711fb5)

下記コマンドで ubuntu に切り替えます。
ここでプロンプト（コマンドの前にあらかじめ書かれているもの）が、
`PS C:\Users\(windowsユーザ名)>`から`<ユーザ名>@<PC端末名>:/mnt/c/Users/(windowsユーザ名)$`に切り替わります。

```
wsl
```

下記コマンドで SSH 接続します。
ここで事前に控えた EC2 インスタンスの パブリックIPv4アドレスまたは パブリック IPv4 DNS を使用します。

```
ssh -i /tmp/handson.pem ubuntu@<EC2 インスタンスの パブリックIPv4アドレスまたは パブリック IPv4 DNS>

例）
ssh -i /tmp/handson.pem ubuntu@192.0.2.0
または
ssh -i /tmp/handson.pem ubuntu@ec2-192-0-2-0.ap-northeast-1.compute.amazonaws.com
```

[SSH リモート接続完了](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/SSH-Remote-Connection#ssh-%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E6%8E%A5%E7%B6%9A%E5%AE%8C%E4%BA%86)へ進んでください。

## SSH リモート接続完了
仮想マシンへリモート接続に成功するとコンソールに以下の様なメッセージが表示され、`ubuntu@[ip-address]`のプロンプトが表示されます。`ubuntu@[ip-address]`のプロンプトが表示されない場合は SSH 接続手順を見直してみてください。

![ssh](https://github.com/shujishigenobu/omics-collab-cm-nibb/assets/12785436/9afe6d7c-5acb-4f99-9af7-def69e142b74)

仮想マシン上で必要なソフトウェアのインストールを行うため以下の手順に進んでください。

[Install software](https://github.com/shujishigenobu/omics-collab-cm-nibb/wiki/Install-software)