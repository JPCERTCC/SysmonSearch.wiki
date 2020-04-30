# 前提
本インストール手順はLinux (Ubuntu) で動作を確認しております。

環境には、あらかじめ[docker-compose](https://docs.docker.com/compose/install/)をインストールしてください。

# 構築手順
SysmonSearchリポジトリをクローンし、dockerディレクトリに移動します。
```bash
$ git clone https://github.com/JPCERTCC/SysmonSearch.git
$ cd SysmonSearch/docker/
```

プロキシサーバを使用している環境である場合、設定ファイルにプロキシサーバの URL を記述してください。
```bash
$ vim docker-compose.yml

# 以下の箇所にプロキシサーバの URL を設定します。
      args:
        - http_proxy=[proxy_server_URL]
        - https_proxy=[proxy_server_URL]
```

setup.shを実行します。
```
$ sh ./setup.sh
```

---

# コンテナの起動

以下のコマンドでコンテナが起動します。
```
$ docker-compose up
```


## コンテナの動作確認

### elasticsearch

localhostのポート9200で稼働している場合:
```bash
$ curl localhost:9200
```
### kibana

Webブラウザから、`[Server IP address]:5601`にアクセスします。 

なお、kibana のコンテナの初回起動時はプラグインのコンパイルが行われ、完了まで数分ほどかかります。

### stixioc-import-server

localhostのポート56020で稼働している場合:
```bash
# docker ディレクトリ内で実行する場合
$ curl localhost:56020/convert/ioc -F 'file=@../stixioc-import-server/data/sample.ioc.xml'
```

---

# Cron設定
以下をホストOSのcrontabに設定します。
```
DATE=`date -d \"-1 day\" \"+%Y.%m.%d\"`
0,30 * * * * docker exec docker-stixioc-import-server python ../script/collection_statistical_data.py
0,30 * * * * docker exec docker-stixioc-import-server python ../script/collection_alert_data.py
0 1 * * * docker exec docker-stixioc-import-server python ../script/collection_statistical_data.py $DATE
```

スクリプトが正しく動作するように設定を編集してください。
```shell
$ vim script/collection_statistical_data_setting.py

# INDEX_NAME_ORG にはインデックス名から年月日を削ったものを設定してください
# インデックス名が winlogbeat-yyyy.mm.dd の場合
INDEX_NAME_ORG = "winlogbeat"
# インデックス名が winlogbeat-7.5.1-yyyy.mm.dd の場合
INDEX_NAME_ORG = "winlogbeat-7.5.1"
```
---

# クライアントのセットアップ

[クライアントのセットアップ](クライアントのセットアップ)を参照してください。