There are currently four scenarios for connecting an automated bot to Telegram:
| Authentication | Protocol | Host | Telefrag Support
|--|--|--|--|
| Bot token | REST API | Telegram | **Telefrag.Bots**
| Bot token | REST API | Third party Bot API Server | **Telefrag.Bots**
| Bot token | MTProto | Telegram | *Not yet supported*
| User account phone number (and optional MFA) | MTProto | Telegram | *Not yet supported*

The first two scenarios involve using the Telegram Bot API which is supported by the `Telefrag.Bots` package.   You may also wish to include `Telefrag.Bots.Toolkit` unless you already are familiar with parsing Telegram Bot APU updates and you already have code designed to do this.   The **Toolkit** provides higher-level abstractions such as /commands, menus, and callbacks to make rapid bot development very simple.

## Registering with BotFather
Bot accounts are created via the [BotFather](https://t.me/BotFather) bot.   If you're not familiar with the restrictions and capabilities of bots,  [we strongly suggest you fully read this article](https://core.telegram.org/bots).

The following tasks must be done via BotFather:
* Creating a bot account
* Updating the bot account's token/key
* Updating a bot account's name, photo, and description
* Updating a bot account's privacy setting 
* Updating a bot account's ability to join groups
* Updating a bot's Telegram Payments, Telegram Login, and some Telegram Games options.
* Deleting a bot account

The following tasks can be done via the API itself and thus are configured via Telefrag:
* Setting up webhooks
* Setting the bot's list of /commands

## Setting up Telefrag
* Add references to the Telefrag [packages](Packages) you need (at a bare minimum this will include Telefrag.Bots and Telefrag.Common).

* [Create an instance](CreateBot) of a `Bot` (or a subclass of `Bot`),  set its `Options` and start using it.   If you're using [ASP.NET](ASP.NET), there are [extension methods](ASP.NET) to make this easy in your `Startup.cs`.

* Optionally add or write [Layers](Layers) that extend the functionality of the bot and give it new features and personalities.