# slow queryの設定方法

mysqld.cnfを探して以下を設定する

```
slow_query_log		= 1
slow_query_log_file	= /tmp/slow.log
long_query_time = 0 # 全てのqueryを出す
```

見つけられなかったら`sudo grep -r slow_query_log /etc/mysql`とかすると見つかるはず

# INDEXの貼り方

# 実行計画の読み方

[MySQLのEXPLAINを徹底解説!!](https://nippondanji.blogspot.com/2009/03/mysqlexplain.html)

# mysqldumpを使う

## dumpファイルを作る

TODO

## dumpファイルを読み込む

こんな感じでCLIでいける

```shell
mysql -u"$ISUCON_DB_USER" \
  -p"$ISUCON_DB_PASSWORD" \
  --host "$ISUCON_DB_HOST" \
  --port "$ISUCON_DB_PORT" \
  "$ISUCON_DB_NAME" < data.dump
```

# 競技終了時の推奨設定

TODO