## 前提
本インストール手順はLinux (Ubuntu) で動作を確認しております。

---

## 構築手順
1. SysmonSearchリポジトリをクローンします。
```
$ git clone https://github.com/JPCERTCC/SysmonSearch.git
```
2. `docker`ディレクトに移動します。
```
$ cd SysmonSearch/docker/
```
3. proxy内の環境である場合、proxyを設定します。
```
$ vi docker-compose.yml
```
以下のように変更します:
```
26、38行目
        args:
          - http_proxy=[proxy_server_URL]
          - https_proxy=[proxy_server_URL]
```
4. ホストOSに仮想メモリを設定します。  
```
$ sysctl -w vm.max_map_count=262144
```
5. `setup.sh`を実行します。
```
$ chmod +x setup.sh
$ ./setup.sh
```
6. docker環境をbuildする  
```
$ docker-compose build
```
buildには約10分～20分かかります。

---

## コンテナの起動方法
```
$ docker-compose up -d
```
初回起動時のみKibanaプラグインをコンパイルしているため、完了するまでKibanaへアクセスできません。

---

## Cron設定
以下をホストOSにcrontabに設定します。
```
0,30 * * * * docker exec -it docker_stixioc-import-server  sh -c "sh /root/script/exec_collection_statistical_data.sh"
0,30 * * * * docker exec -it docker_stixioc-import-server  sh -c "python /root/script/collection_alert_data.py"
0 1 * * * docker exec -it docker_stixioc-import-server  sh -c "DATE=`date -d \"-1 day\" \"+%Y.%m.%d\"`;sh /root/script/exec_collection_statistical_data.sh $DATE"
```

---

## Index Template 設定
以下コマンドを実行し、index template を設定します。
```
$ curl -XPUT http://[ElasticserachサーバのIPアドレス]:9200/_template/template1 -d@SysmonSearch/script/template1.json -H "Content-Type: application/json"
$ curl -XPUT http://[ElasticserachサーバのIPアドレス]:9200/_template/template2 -d@SysmonSearch/script/template2.json -H "Content-Type: application/json"
$ curl -XPUT http://[ElasticserachサーバのIPアドレス]:9200/_template/template3 -d@SysmonSearch/script/template3.json -H "Content-Type: application/json"
```

---

## コンテナの停止方法
```
$ docker-compose stop
```

---

## Kibanaアクセス方法
Webブラウザから、`http://[Server IP address]:5601/`にアクセスします。
![SysmonSearch search](https://github.com/JPCERTCC/SysmonSearch/blob/master/images/SysmonSearch-search.png)

---

## クライアントセットアップ
### Sysmonインストール
[Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)をダウンロードし、インストールしてください。

### Winlogbeatインストール
[Winlogbeat](https://www.elastic.co/jp/downloads/beats/winlogbeat)をダウンロードし、[インストール](https://www.elastic.co/guide/en/beats/winlogbeat/current/winlogbeat-getting-started.html)してください。
#### Winlogbeat設定ファイルの編集
ElasticSearchサーバのIPアドレスを設定する。
```
output.elasticsearch:
  # Array of hosts to connect to.
  hosts: ["ElasticserachサーバのIPアドレス:9200"]
```
Sysmonのイベントログを送信する設定をする。
```
winlogbeat.event_logs:
  - name: "Microsoft-Windows-Sysmon/Operational"
    ignore_older: 72h
```
テンプレートの自動読み込み設定を無効化する。
```
setup.template.enabled: false
```
index名を変更する。
```
output.elasticsearch.index: "winlogbeat-%{+yyyy.MM.dd}"
```
