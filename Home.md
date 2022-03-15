## The Future of this bot

TL;DR: I'm stopping the development of this bot.

***

Hello everyone Mr.Miss Here. I'm the sole developer of @MyClassScraper bot.

Some of you might see an error like this lately

`
CommandInvokeError(Command raised an exception: ContentTypeError: 0, message='Attempt to decode JSON with unexpected mimetype: text/html', url=URL('https://newbinusmaya.binus.ac.id/Auth/Login'))
`

What's going on behind this was from this early month (March 2022) Binus has completely remove their class schedule site ([myclass](https://myclass.apps.binus.ac.id/Home/Index))  + the API site. Redirecting (forcing) the bot to use the [new site](https://newbinusmaya.binus.ac.id/) to authenticate as you can see with this screenshot of request to the site

![](https://cdn.discordapp.com/attachments/776027239258521611/949243006626717766/unknown.png)

This change is a huge drawback for this bot and me myself as the developer don't really have the time to remodel the code (Can't give you a fix in the near future). *I've found one way to bypass this but I don't think this method is a decent way.

There are some other reason beside the site(API) removal. But those above are the main reason I'm dropping this bot.

So, as the MyClass site was removed I'm also dropping this bot. Maybe in the future I'll consider to resume this bot. The this repository will be archived. Anyone is free to fork and implement the fix that you want.

Thank you for using this bot 🙂

Farewell! 
