[Home](Home)

# 2.4章 DevStackによる環境構築

## 本ページの記載内容

* 訂正
  * [2.4.5章] (p.85) コントローラノード (stack01) へのインストールで ``stack.sh`` がエラー終了する
* 起こりやすいトラブル
  * [2.4.7章] (p.91) build_image.sh の実行が失敗する

## サポートスクリプト

* https://github.com/josug-book1-materials/ubuntu-virtinst
* https://github.com/josug-book1-materials/quick-devstack

## 訂正

### 2.4.5章 DevStack のインストールと設定

#### (p.85) コントローラノード (stack01) へのインストールで ``stack.sh`` がエラー終了する

下記のエラー内容のように ``wget`` コマンドでエラーが発生し、``stack.sh`` が失敗する場合があります。
これは、テスト用の VM イメージの URL が変更になったため、発生します。

``quick-devstack/stack01/local.conf`` の次の行を
```
IMAGE_URLS=http://cdn.download.cirros-cloud.net/0.3.3/cirros-0.3.3-x86_64-disk.img
```
以下に変更してください。
```
  IMAGE_URLS=http://download.cirros-cloud.net/0.3.3/cirros-0.3.3-x86_64-disk.img
```

``quick-devstack`` のスクリプトは更新済みです。
``quick-devstack`` git repository を再度取得するか、
以下のように ``git pull`` することでも修正できます。
```
$ cd ~/quick-devstack
$ git pull
```


(エラー内容)
```
2015-09-23 08:22:40.996 | + wget -c http://cdn.download.cirros-cloud.net/0.3.3/cirros-0.3.3-x86_64-disk.img -O /home/ubuntu/devstack/files/cirros-0.3.3-x86_64-disk.img
2015-09-23 08:22:40.998 | --2015-09-23 17:22:40--  http://cdn.download.cirros-cloud.net/0.3.3/cirros-0.3.3-x86_64-disk.img
2015-09-23 08:22:41.662 | Resolving cdn.download.cirros-cloud.net (cdn.download.cirros-cloud.net)... 42.99.254.145, 42.99.254.160, 2600:1417:38::2a63:fea0, ...
2015-09-23 08:22:41.676 | Connecting to cdn.download.cirros-cloud.net (cdn.download.cirros-cloud.net)|42.99.254.145|:80... connected.
2015-09-23 08:22:44.764 | HTTP request sent, awaiting response... 404 Not Found
2015-09-23 08:22:44.885 | 2015-09-23 17:22:44 ERROR 404: Not Found.
2015-09-23 08:22:44.885 | 
2015-09-23 08:22:44.886 | + exit_trap
2015-09-23 08:22:44.887 | + local r=8
2015-09-23 08:22:44.887 | ++ jobs -p
2015-09-23 08:22:44.887 | + jobs=
2015-09-23 08:22:44.887 | + [[ -n '' ]]
2015-09-23 08:22:44.888 | + kill_spinner
2015-09-23 08:22:44.888 | + '[' '!' -z '' ']'
2015-09-23 08:22:44.888 | + [[ 8 -ne 0 ]]
2015-09-23 08:22:44.888 | + echo 'Error on exit'
2015-09-23 08:22:44.888 | Error on exit
2015-09-23 08:22:44.888 | + [[ -z /opt/stack/logs ]]
2015-09-23 08:22:44.888 | + /home/ubuntu/devstack/tools/worlddump.py -d /opt/stack/logs
2015-09-23 08:22:44.931 | + exit 8
```

## 起こりやすいトラブル

### 2.4.7章 作業用端末と CentOS 6 イメージの準備

#### (p.91) build_image.sh の実行が失敗する

``build_image.sh`` の実行中に、以下のエラーでスクリプトが途中で終了してしまうことがあります。

**(エラーメッセージ)**
```
Examining the guest ...
Fatal error: exception Guestfs.Error("/usr/bin/supermin-helper exited with error status 1.
To see full error messages you may need to enable debugging.
See http://libguestfs.org/guestfs-faq.1.html#debugging-libguestfs")
```

**(説明)**
このエラーは ``libguestfs-tools`` インストール時 (p.90 一番下) に表示される質問で、
supermin appliance を生成していない場合に発生します。
supermin appliance はゲストイメージを操作する際に必要なツールが入っており、必ず必要なものです。

正しくは、p.90 の一番上に記載しているとおり、
``libguestfs-tools`` インストール時に質問で **Yes** を選ぶ必要があります。
デフォルトでは No になっており、間違いやすい点かと思います。

**対処方法**
以下のコマンドを実行します。
```
$ sudo dpkg-reconfigure libguestfs-tools
```
p.91 の一番上に記載のとおり、「supermin appliance をここで生成または更新しますか」
(英語の場合は "Create or update supermin appliance now?") が表示されるので、
ここで はい (Yes) を選択し、リターンを押すと、supermin appliance が作成されます。

この後、再度 ``build_image.sh`` を実行すると、イメージ作成作業が正常に終了するはずです。

