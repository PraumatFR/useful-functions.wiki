Welcome to the useful-functions wiki!



## How to cache guild members ?

For this you need to activate an option on the [discord website.](https://discord.com/developers/applications/)
From there you go to your application then in bot and activate this : "SERVER MEMBERS INTENT"

Now you need to put this code : 
```js 
bot.guilds.cache.get('834757598355390484').members.fetch({force:true})```


_(I was quite lost the first time I saw that programme couldn't recognize any event from some user)_
``