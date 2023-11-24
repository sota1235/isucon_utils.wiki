# schema構造の確認

1個目が良い

```sql
.schema
```

もしくは

```sql
select * from sqlite_master;
```

参考: [テーブルスキーマ(構造)の確認](https://www.javadrive.jp/sqlite/table/index2.html)

# 特権を付与する

```sql
UPDATE mysql.user SET Super_priv='Y' WHERE user='isucon';
```

参考: [MySQL - 一般ユーザにSUPER権限を付与！](https://www.mk-mode.com/blog/2012/02/10/10002040/)