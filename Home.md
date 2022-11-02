## The Future of this bot

```
TL;DR: I'm stopping the development of this bot.
```
***

Hello everyone Mr.Miss Here. I'm the sole developer of @MyClassScraper bot.

Some of you might see an error like this lately

```
CommandInvokeError(Command raised an exception: ContentTypeError: 0, message='Attempt to decode JSON with unexpected mimetype: text/html', url=URL('https://newbinusmaya.binus.ac.id/Auth/Login'))
```

![image](https://user-images.githubusercontent.com/57321015/199392812-6b8ca227-da24-4da2-b141-2723229a6a87.png)


What's going on behind this was from this early month (March 2022) Binus has completely remove their class schedule site ([myclass](https://myclass.apps.binus.ac.id/Home/Index))  + the API site. Redirecting (forcing) the bot to use the [new site](https://newbinusmaya.binus.ac.id/) to authenticate as you can see with this screenshot of request to the site

![](https://cdn.discordapp.com/attachments/776027239258521611/949243006626717766/unknown.png)

This change is a huge drawback for this bot and me myself as the sole developer don't really have the time to remodel the code (Can't give you a fix in the near future). and since Binus doesn't have the official APIs for its schedule, it is tough to find a decent and safe way to handle the change (*I found a way but I believe that the method need a complicated setup for the users).

There are some other reason beside the site(API) removal. But those above are the main reason I'm dropping this bot. And related to users privacy, all of users data stored by the bot has been deleted.

Thank you for using this bot 🙂




***

Farewell!

Mr.Miss
