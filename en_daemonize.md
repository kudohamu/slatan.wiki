####Running as daemon mode.

You can run slatan as daemon mode.

```ruby
Slatan.run({daemonize: true})
```


####Stop daemon.

You can stop daemon if you set `ENV['SLATAN_SLACK_TOKEN']` or default on pid\_file\_path.

```shell
$ bundle exec slatan kill
```

