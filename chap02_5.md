

# 2.5章 OpenStack用仮想マシンイメージの作成

## 2.5.2 イメージの作成とGlanceへのアップロード

3章の手順で、RDOの最新版パッケージ（Liberty以降）や、PIPを使って最新版のクライアントを導入した場合に、glanceでのアップロードが失敗する場合があります。この原因は、glanceコマンドがデフォルトで利用するAPIのバージョンがv1からv2に変更され、オプションの指定方法が変わっているためです。

この場合は、以下のように、v1 APIを利用するように明示してコマンドを実行します。

    glance --os-image-api-version 2 image-create

もしくは、http://docs.openstack.org/cli-reference/glance.html を参考に、コマンドのオプションを読み替えてください。    