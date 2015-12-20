####Ear.register

ブロックを指定して呼び出した場合はブロックの返り値がtrueの場合のみhearメソッドを呼び出す

```ruby
Slatan::Ear.register AllHear.new

Slatan::Ear.register(Anime.new) do |event|
  event[:type] == 'message' && event[:text] =~ /アニメ/
end

Slatan::Ear.register(Attendance.new) do |event|
  event[:type] == 'presence_change'
end
```


####Mouthモジュール

Mouthモジュールは[Slack Web API](https://api.slack.com/bot-users)のラッパーモジュール群  

`Required`な引数の並びはリファレンスと同じで、`Optional`な引数はオプション引数として指定する  
tokenは自動で挿入されるので指定する必要はないが、特定条件でtokenを切り替えたい場合はオプション引数として指定する

``` ruby
Mouth::Chat.post_message(@channel, 'foo', {
  as_user: false,
  token: 'xxxx-xxxxxxx-xxxxxxx'
})

Mouth::File.upload({
  file: @file
  filename: 'bar',
  titile: 'baz'
})
```


####Mouth::Extモジュール

Slack Web APIの拡張モジュール  
不十分だが、今揃っているものを挙げておく  

```ruby
Mouth::Ext::Chat.reply('kudohamu', @channel, 'Hello!')  #第1引数の相手にリプライを送る（ユーザIDでも可）

Mouth::Ext::Chat.mreply(['kudohamu', 'slatan'], @channel, 'Everyone Hello!')  #第1引数の複数人にリプライを送る（ユーザIDでも可）
```


####Affiliationモジュール

Teamに関連する情報を保持しておくモジュール
[この辺](https://api.slack.com/types)を参照すると良いかも

`Affiliation::Self.get[:id]`等  

他に生えてるメソッドは

```ruby
Affiliation::Channel.get_id(@channel_name)  #チャンネル名からidを返す
Affiliation::Channel.get_name(@channel_id)  #チャンネルIDから名前を返す

Affiliation::Users.get_id(@user_name)
Affiliation::Users.get_name(@user_name)
Affiliation::Users.is_bot?(@user_id_or_name)
Affiliation::Users.is_id?(@idk_id_or_name)  #idかどうかを返す
```
