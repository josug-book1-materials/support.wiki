[Home](Home)

# 第13章 Serf/Consulを用いた自律クラスター構築

## 演習回答：解決したい課題

DBサーバーのフェイルオーバー発生時、APPサーバー上のアプリを再起動しないと、WEBサーバーの応答が正常にならないという課題がありました。これをSerfとConsulを使って解決する方法をみていきます。

### Consul を使う場合

第13章の構成のように、既にConsulが導入されている環境であれば、一番手軽に対応出来ます。APPサーバーにConsulエージェントを起動し、watch機能を使ってMySQLサービスの状況を監視します。もしMySQLに異常が発生したら、そのタイミングで都度アプリの再起動を実施します。

#### 手順

APPサーバーにログインし、Consulエージェントをセットアップします。

```
git clone -q https://github.com/josug-book1-materials/chapter13.git
cd chapter13/install_chap13 && sh install_consul.sh
```

アプリ再起動用のスクリプトを作成します。
```
mkdir /opt/consul
cat << EOF > /opt/consul/watch.sh
#!/bin/sh

sh /root/sample-app/server-setup/rest.init.sh restart
EOF
chmod 700 /opt/consul/watch.sh
```
コマンド`consul watch`を実行し、待機状態にします。
```
# nohup consul watch -http-addr=<ConsulサーバーのIPアドレス>:8500 -type=service -service=mysql /opt/consul/watch.sh &
```
あとはConsulサーバ側MySQLに障害が発生すると、再起動スクリプトが自動実行されるようになります。

###Serfだけを使う場合

Consulサーバのセットアップがされていなくても、Serfだけで完結する方法もあります。これは13章のNginx自動再起動設定を、APPサーバーに応用したものです。ただし、Serfクラスタへの参加・離脱をアプリ再起動のタイミングとするため、ConsulのようなMySQLの障害による問題検出を行うことはできません。その代わりにConsulクラスタを構成する必要がないため、比較的導入は簡単です。

ここではAPPサーバーとDBサーバーでSerfクラスタを構成します。DBサーバーのSerfクラスタへのイベント発生のタイミングで、APPサーバーのアプリの再起動を行います。イベントとは次の3つです。

* member-join … クラスタへのメンバー参加イベント
* member-failed … メンバー障害発生イベント
* member-leave … メンバー離脱イベント

#### 手順

APPサーバーにログインし、Serfをセットアップします。
```
git clone -q https://github.com/josug-book1-materials/chapter13.git
cd chapter13/install_chap13 && sh install_serf.sh
```

アプリ再起動用のスクリプトを作成します。

```
mkdir /opt/serf
cat << EOF > /opt/serf/watch.sh
#!/bin/sh

while read line
do
    case ${SERF_EVENT} in
    "member-join" | "member-failed")
      sh /root/sample-app/server-setup/rest.init.sh restart
;;
    \?)
      echo "other";;
    esac
break
done

exit 0
EOF
chmod 700 /opt/serf/watch.sh
```

 APPサーバーのSerfを起動します。
```
# nohup serf agent -event-handler=/opt/serf/watch.sh &
```

次は、DBサーバーにログインし、DBサーバーでSerfをセットアップします。
```
git clone -q https://github.com/josug-book1-materials/chapter13.git
cd chapter13/install_chap13 && sh install_serf.sh
```

DBサーバーのSerfエージェントを起動し、APPサーバーとクラスタを形成します。
```
# serf agent -join=<APPサーバーのIPアドレス>
```

DBサーバー起動用スクリプト（リスト 13-3-4 userdata_consul-dbs.txt）の末尾にSerf起動コマンドを記述します。
```
serf agent -join=<APPサーバーのIPアドレス>
```
あとは、DBサーバーが停止するなど障害が発生したり、新しく起動したDBサーバーが稼働したタイミングで、APPサーバーのアプリが再起動します。