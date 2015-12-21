####Ear.register

When calling with designating __block__, calling hear method only in the case of block return value `true`.

```ruby
Slatan::Ear.register AllHear.new

Slatan::Ear.register(Anime.new) do |event|
  event[:type] == 'message' && event[:text] =~ /anime/
end

Slatan::Ear.register(Attendance.new) do |event|
  event[:type] == 'presence_change'
end
```


####Mouth module

Mouth moudle is Wrapper modules of [Slack Web API](https://api.slack.com/bot-users).  
Sequence of `Required` args is same to reference. `Optional` args designate as optional parameters.  
You are not need designate `token` because `token` parameter is inserted automatically. But if you change token under the specific conditions, you should set as optional parameters.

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


####Mouth::Ext module

Extension modules of Slack Web API.  
Now, this modules is under developing.  
↓ Lst of implemented method.

```ruby
Mouth::Ext::Chat.reply('kudohamu', @channel, 'Hello!')  #Send reply to first arg user (You can designate user id).

Mouth::Ext::Chat.mreply(['kudohamu', 'slatan'], @channel, 'Everyone Hello!')  #Send reply first arg multiple users (You can designate user id).
```


####Affiliation module

Module to retain information with respect to team([see](https://api.slack.com/types)).  

`Affiliation::Self.get[:id]` etc...

Extra method List.

```ruby
Affiliation::Channel.get_id(@channel_name)  #return id from channel name.
Affiliation::Channel.get_name(@channel_id)  #return name from channel id.

Affiliation::Users.get_id(@user_name)
Affiliation::Users.get_name(@user_name)
Affiliation::Users.is_bot?(@user_id_or_name)
Affiliation::Users.is_id?(@idk_id_or_name)  #return whether id or name (return value is boolean).
```

