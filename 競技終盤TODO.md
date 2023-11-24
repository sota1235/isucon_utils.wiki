# 再起動試験

絶対にやるんやぞ！！！！！！！！！！！！！！

# 各種サービスのストップ

下記を全サーバで実行

```shell
make for_end
```

nginxサーバ以外のみ実行

```
sudo systemctl stop nginx
sudo systemctl disable nginx
```

DBサーバ以外のみ実行

```
sudo systemctl stop mysql
sudo systemctl disable mysql
```