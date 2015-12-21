###1. Create account for bot on 'Bots' Integration.

this.

![bots_integration](img/bot.png)

Use this token after.

![token](img/token.png)

###2. Create project for Slack bot.

Use `bundler` to create project template on this example.

```shell
$ bundle gem -b testbot  #Replace `testbot` with your preference name.
$ cd testbot
```

__Add slatan__

Add `spec.add_dependency "slatan"` to `testbot.gemspec`.

```shell
$ bundle install --path vendor/bundle
```


###3. Generate template of Subscriber

```shell
$ bundle exec slatan generate ./lib/test.rb
```

###4. Write script running slatan.

in `exe/testbot`.

```ruby
require "testbot"
require "slatan"
require "./lib/test.rb"

Slatan::Spirit.slack_token = 'xxxx-xxxxx-xxxxxxxxxx'  #bot token created in #1.
Slatan::Ear.register Test.new
Slatan.run
```

###5. Running.

```shell
$ bundle exec exe/testbot
```

###6. Speak to testbot.

![test](img/slatan_invitation.png)

You can take easy communication.

