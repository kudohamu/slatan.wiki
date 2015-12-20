####デーモンモードで起動

```ruby
Slatan.run({daemonize: true})
```

でデーモンモードで動く


####デーモンを止める

pid_file_pathがデフォルトの場所か、環境変数で設定しているなら

```shell
$ bundle exec slatan kill
```

で止まる
