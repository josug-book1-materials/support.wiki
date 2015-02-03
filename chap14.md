[Home](Home)

# 第14章 Dockerを利用したアプリケーション展開

### 14.4　コンテナーイメージによるアプリケーションの配布

* p.416: リスト 14-4-2 コンテナー起動用のプレイブック ([do_docker_run.yml](https://github.com/josug-book1-materials/dockerfiles/blob/master/playbook/do_docker_run.yml))
  * 下記の部分に docker_api_version の指定が必要です。
  * サポートページ上のコード（[書籍に記載のURL](https://raw.githubusercontent.com/josug-book1-materials/dockerfiles/master/playbook/do_docker_run.yml)からダウンロードできるコード）は修正済みです。
```
	- name: docker run "{{ target }}"
  	  docker:
	    docker_api_version: "1.15"   # <-- この行が必要
	    state: present
```

  
