[Home](Home)

# 11章 Ansibleを利用した構成管理の自動化

* 11.2.1　Ansibleのインストール
  * [nova_computeモジュールの修正版の適用方法](chap11_nova_compute_patch)

## 11.2.1　Ansibleのインストール
本章執筆時点（2014/10）のnova_computeモジュールは、管理対象となるOpenStack の環境に依存した問題を含んでいます。この問題を解消するパッチを適用したnova_computeモジュールと適用方法は以下の通りです。

##### 1. パッチ適用済みnova_computeモジュールのダウンロード
想定しているAnsibleのバージョンはv1.8.2です
```
# source $HOME/venv/bin/activate
(venv)$ cd $HOME
(venv)$ VERSION=v1.8.2
(venv)$ wget https://raw.githubusercontent.com/josug-book1-materials/chapter11/master/modules/$VERSION/nova_compute.py
```
##### 2. nova_computeモジュールの配置
```
a) pipを利用してインストールした場合

(venv)$ cd $HOME/venv/lib/python2.6/site-packages/ansible/modules/core/cloud/openstack
(venv)$ mv -i nova_compute.py nova_compute.py.org
(venv)$ cp -i $HOME/nova_compute.py .

---

b) githubから入手したソースコードからインストールした場合

(venv)$ cd $HOME/ansible/library/ansible-modules-core/cloud/openstack
(venv)$ mv -i nova_compute.py nova_compute.py.org
(venv)$ cp -i $HOME/nova_compute.py .
```

## 11.5.4 データベースのバックアップ／リストアを自動化

この節のプライブックでは、データベースファイルがある /var/lib/mysql が LVM 上のパーティションにあることを前提にしています。これまでの章では、/var/lib/mysql をボリューム上のパーティションに直接作成していましたので、準備手順をここで説明します。

まず、データベースファイルを置くためのボリューム ``ansible-dbs-vol`` とバックアップ用のボリューム ``ansible-dbs-bak-vol`` を作成します。作成後、2つのボリュームを仮想マシンインスタンスに接続します。仮想マシンインスタンスの名前は Ansible で作成したものなので ``dbs-`` で始まる名前になります。

```
# function get_uuid () { cat - | grep " id " | awk '{print $4}'; }
# cinder create --display-name ansible-dbs-vol 5
# cinder create --display-name ansible-dbs-bak-vol 5
# ANSIBLE_DBS_VOL=`cinder show ansible-dbs-vol | get_uuid`
# ANSIBLE_DBS_BAK_VOL=`cinder show ansible-dbs-bak-vol | get_uuid`
# ANSIBLE_DBS_VM=`nova list --field name | grep dbs- | awk '{print $2}'`
# nova volume-attach $ANSIBLE_DBS_VM $ANSIBLE_DBS_VOL
# nova volume-attach $ANSIBLE_DBS_VM $ANSIBLE_DBS_BAK_VOL
```
dbs サーバーにログインして、ボリューム上にパーティションを作成します。
``/dev/vdc``がデータベースファイルが配置されるディスクで、``/dev/vdd``がバックアップ用のディスクです。

``/dev/vdc``では、9章と同じ手順で fdisk コマンドでパーティションを作成したあと、**w** コマンドの前に **t** コマンドを用いてパーティションタイプを ``8e`` に指定します。その後 **w** を実行し、パーティション設定をディスクに書き込みます。

``/dev/vdd``は9章と同じ手順でパーティションを作成します。こちらではパーティションタイプの変更は不要です。

```
# ssh root@<dbs>
dbs# fdisk /dev/vdc
       vdc1 -> Linux LVM (8e)
dbs# fdisk /dev/vdd
       vdd1 -> Linux (83)
dbs# lsblk
# vdc    252:32   0    5G  0 disk
# └─vdc1 252:33   0    5G  0 part
# vdd    252:48   0    5G  0 disk
# └─vdd1 252:49   0    5G  0 part
```

続けて /dev/vdc1 上に LVM パーティションを作成します。
LV ``mysql_vol01`` のサイズは ``/dev/vdc1`` のサイズ（ここでは 5GB）よりも少し小さめの 3GB に指定しています。
少し小さめにするのは LV のスナップショット取得用の場所が必要となるためです。

```
dbs# pvcreate /dev/vdc1
dbs# vgcreate mysql_vg /dev/vdc1
dbs# lvcreate --name mysql_vol01 -L 3g mysql_vg
dbs# pvs
dbs# vgs
dbs# lvs
dbs# mkfs.ext4 -L mysql_data /dev/mysql_vg/mysql_vol01
dbs# tune2fs -c 0 -i 0 -r 0 /dev/mysql_vg/mysql_vol01
dbs# lsblk
```

続けて9章と同じ手順でデータベースファイルをボリューム上のパーティションに移動します。

```
dbs# echo "Migrating mysql data to LVM partition"
dbs# mkdir -p /tmp/data
dbs# mount LABEL=mysql_data /tmp/data
dbs# chown -R mysql:mysql /tmp/data
dbs# service mysqld stop
dbs# mv /var/lib/mysql/* /tmp/data/
dbs# umount /tmp/data
dbs# if ! `grep -q /var/lib/mysql /etc/fstab`; then \
  echo "LABEL=mysql_data /var/lib/mysql ext4 defaults,noatime 0 2" >> /etc/fstab \
  echo "Added /var/lib/mysql to /etc/fstab" \
fi
dbs# mount /var/lib/mysql
dbs# service mysqld start
```

バックアップ用のボリュームにパーティションを作成します。

```
mkfs.ext4 /dev/vdd1
tune2fs -c 0 -i 0 -r 0 /dev/vdd1
lsblk
```

これで準備は完了です。

Ansible を実行するサーバー (step-server) で本編のプレイブックを実行します。

```
(venv)# ansible-playbook -i sample_app_inventory.py -t snapshot,backup -u root db_backup.yml
```

バックアップされているかを確認するには、dbs サーバーにログインして、
バックアップ用のボリュームディスクをマウントし、ファイルが作成されているかを確認します。
プレイブックの中で ``/etc/fstab`` に ``/dev/vdd`` が ``/backup`` にマウントされるようにエントリーが追加されています。

```
dbs# mount /backup
dbs# ls /backup
dbs# umount /backup
```
