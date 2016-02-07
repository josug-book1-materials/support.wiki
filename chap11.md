[Home](Home)

# 11章 Ansibleを利用した構成管理の自動化

### 11.2.1章　Ansibleのインストール

* [pipを利用して特定バージョンのAnsibleをインストールする方法](chap11_install_fixed_version_by_pip)

### 11.4.2章 ユーザアカウントを作成する

* [pip版 Ansible v2.0.2環境で sample-11-3.yml に失敗する場合の対処方法](chap11_display_patch)
  * pip版の Ansible v2.0.2 はバグによりPlaybook内でencryptキーワードを利用することができません。
  * 尚、この不具合はAnsibleの最新のコードでは修正済みとなっています。

### 11.5.1章 事前準備

* [nova_computeモジュールの修正版の適用方法](chap11_nova_compute_patch)
  * ~~本章執筆時点（2014/10）のnova_computeモジュールは、管理対象となるOpenStackの環境に依存した問題を含んでいました。
    この問題を解消するパッチを適用したnova_computeモジュールと適用方法を説明しています。~~
  * ~~管理対象となるOpenStackのバージョンがkilo以降であれば、この問題はOpenStack側で解消されていますので、本モジュールを適用する必要はありません。~~
  * このバグは[既に修正済み](https://github.com/ansible/ansible-modules-core/pull/250)です。本書の修正モジュールを利用する必要はありません。

### 11.5.4章 データベースのバックアップ／リストアを自動化

* [データベースバックアップのプレイブック実行方法](chap11_prepare_dbbackup_playbook)
  * 11.5.4節のプライブックでは、データベースファイルがある /var/lib/mysql が LVM 上のパーティションにあることを
    前提にしています。これまでの章では、/var/lib/mysql をボリューム上のパーティションに直接作成していましたので、
    準備手順を紹介しています。

### 参考情報 - 警告メッセージへの対処

#### pip版の Ansible v2.0.2 を利用している環境で、sudoを使用した場合に警告メッセージが表示される

メッセージ:

    [DEPRECATION WARNING]: Instead of sudo/sudo_user, use become/become_user and make sure 
    become_method is 'sudo' (default). This feature will be removed in a future release. Deprecation 
    warnings can be disabled by setting deprecation_warnings=False in ansible.cfg.

対処: sudo ではなく become/become_user を使用する

    [修正前]
    sudo: yes
    
    [修正後]
    become: true
    become_user: root

#### pip版の Ansible v2.0.2 を利用している環境で、nova_computeを使用した場合に警告メッセージが表示される

メッセージ:

    [DEPRECATION WARNING]: nova_compute is kept for backwards compatibility but usage is discouraged.
     The module documentation details page may explain more about this rationale.. This feature will 
    be removed in a future release. Deprecation warnings can be disabled by setting 
    deprecation_warnings=False in ansible.cfg.

対処: Ansible v2では、OpenStack環境を操作するためのモジュールが全面刷新されていますが、現状では、本書で紹介しているAnsible v1系のOpenStackモジュールも、上記の警告メッセージが出力されるものの、これまでどおり利用可能です。ただし、将来的にはサポートされなくなることが予想されますので、Ansible v2を利用する場合は[新モジュール](http://docs.ansible.com/ansible/list_of_cloud_modules.html#openstack)に移行することをおすすめします。