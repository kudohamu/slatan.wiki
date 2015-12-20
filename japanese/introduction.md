###1. Slackの'Bots'インテグレーションでBot用のアカウントを作る

これ

![bots_integration](../img/bot.png)

このトークンを後で使用する.

![token](../img/token.png)

###2. Slack bot用のプロジェクトを作る

今回の例ではbundlerを使用するが各自お好みで.

```shell
$ bundle gem -b testbot  #`testbot`は好きな名前に
$ cd testbot
```

__slatanのgemを追加__

`testbot.gemspec`に`spec.add_dependency "slatan"`を追加

```shell
$ bundle install --path vendor/bundle
```


###3. Subscriberのテンプレートを生成

```shell
$ bundle exec slatan generate ./lib/test.rb
```

###4. slatanを起動するスクリプトを書く
`exe/testbot`にて

```ruby
require "testbot"
require "slatan"
require "./lib/test.rb"

Slatan::Spirit.slack_token = 'xxxx-xxxxx-xxxxxxxxxx'  #1.で作ったbotアカウントのトークン
Slatan::Ear.register Test.new
Slatan.run
```

###5. 起動

```shell
$ bundle exec exe/testbot
```

###6. 話しかける

![test](../img/slatan_invitation.png)

簡単な疎通ができる.
