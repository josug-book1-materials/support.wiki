# pipを利用して、特定バージョンのAnsibleをインストールする

pipを利用して Ansible の特定バージョンをインストールしたいと思うかもしれません。※本書改訂時の事前動作確認をしたいとか:)

その場合は、バージョン指定してAnsibleをインストールすることが可能です。

    $ pip install ansible==<version>

例えば、v1.9.4をインストールしたい場合は、

    $ pip install ansible==1.9.4

とします。