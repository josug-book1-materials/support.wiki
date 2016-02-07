# sample-11-3.yml実行時のエラー対応

pip版の Ansible v2.0.2 を利用している環境で、sample-11-3.ymlを実行すると、以下のようなエラーとなります。

    $ ansible-playbook -i ansible_hosts -e target=testvm -e username=admin sample-11-3.yml
    [DEPRECATION WARNING]: Instead of sudo/sudo_user, use become/become_user and make sure
    become_method is 'sudo' (default). This feature will be removed in a future release. Deprecation
    warnings can be disabled by setting deprecation_warnings=False in ansible.cfg.
    Enter a new user's password:
    confirm Enter a new user's password:
    Unexpected Exception: global name 'do_encrypt' is not defined
    to see the full traceback, use -vvv

これは、utils/display.py内でdo_encrypt()を定義しているモジュールが、適切にimportされていないのが原因です。対策として、以下の手順を実施してください。

### 1.patchを取得する

    (venv)$ cd $HOME
    (venv)$ wget https://raw.githubusercontent.com/josug-book1-materials/chapter11/master/patch/v2.0.2/display.py.patch

### 2.passlibをインストールする

passlibモジュールがインストールされていない場合は、以下の手順でインストールを実施します。

    (venv)$ pip install passlib

### 3.パッチを適用する

    (venv)$ cd $HOME/venv/lib/python2.7/site-packages/ansible/utils
    (venv)$ patch -p0 < $HOME/display.py.patch

### 4. ansible-playbookコマンドでsample-11-3.ymlを再実行する

    $ ansible-playbook -i ansible_hosts -e target=testvm -e username=admin sample-11-3.yml
