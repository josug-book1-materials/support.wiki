[Home](Home)

# 第14章 Dockerを利用したアプリケーション展開

### 14.4 コンテナーイメージによるアプリケーションの配布

* p.416: リスト 14-4-2 コンテナー起動用のプレイブック ([do_docker_run.yml](https://github.com/josug-book1-materials/dockerfiles/blob/master/playbook/do_docker_run.yml))
  * 下記の部分に修正が必要です。（下記には、修正済みコードを示してあります。）
  * サポートページ上のコード（[書籍に記載のURL](https://raw.githubusercontent.com/josug-book1-materials/dockerfiles/master/playbook/do_docker_run.yml)からダウンロードできるコード）は修正済みです。
```
  - name: install python client for docker
    pip:
      state: present
      name: docker-py
      version: 1.3.1
    when: target in ["web","app","dbs"]

  - name: docker run "{{ target }}"
    docker:
      docker_api_version: "1.19"
      state: started
      image: "{{ spec[target].image }}"
      name: "{{ target }}"
      ports: "{{ spec[target].ports }}"
      env: "REST_PORT_5555_TCP_ADDR={{ app|default('127.0.0.1') }},DB_PORT_3306_TCP_ADDR={{ dbs|default('127.0.0.1') }}"
      stdin_open: yes
      tty: yes
      publish_all_ports: yes
      expose: "{{ spec[target].expose }}"
    when: target in ["web","app","dbs"]
```

  
