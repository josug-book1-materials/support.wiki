[Home](Home)

# 2.2章 RDOによる環境構築

### 2.3.7  作業用端末とCentOS 6イメージの準備

ここで作成したCentOS6の仮想マシンイメージを用いて、第5章の手順で踏み台サーバーを構築した場合、踏み台サーバー内でglanceコマンドを実行すると次の警告が表示されることがあります。これは、将来Python2.6がサポート対象外となる予定であることを注意喚起するものです。コマンドの実行には影響ありませんので、無視して構いません。
```
/usr/lib64/python2.6/site-packages/cryptography/__init__.py:26: DeprecationWarni
ng: Python 2.6 is no longer supported by the Python core team, please upgrade yo
ur Python. A future version of cryptography will drop support for Python 2.6
  DeprecationWarning
```

