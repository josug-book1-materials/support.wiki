[Home](Home) | [11章](chap11)
## nova_compute モジュールの修正版の適用方法

関連章: 11.2.1　Ansibleのインストール

本章執筆時点（2014/10）のnova_computeモジュールは、管理対象となるOpenStack の環境に依存した問題を含んでいます。この問題を解消するパッチを適用したnova_computeモジュールと適用方法は以下の通りです。

### 1. パッチ適用済みnova_computeモジュールのダウンロード
想定しているAnsibleのバージョンはv1.8.2です
```
# source $HOME/venv/bin/activate
(venv)$ cd $HOME
(venv)$ VERSION=v1.8.2
(venv)$ wget https://raw.githubusercontent.com/josug-book1-materials/chapter11/master/modules/$VERSION/nova_compute.py
```
### 2. nova_computeモジュールの配置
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
