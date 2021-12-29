## Required Configuration

The only two setting required for a `Telefrag.Bot` to function are its unique `Id` (required in the constructor),  and the API key (token) from BotFather,  which can be set at `Options.ApiKey`.

* Telegram [method calls](AboutAPI) can be invoked as soon as the api key is present.

* [Inbound updates](AboutAPI) will be received once either polling is started or a webhook has been set.     You can simply call `Bot.Connection.Start()` and it will handle this automatically;  if a webhook has been configured it will be attempted,  otherwise polling will be used.
* If you are using a **third party Bot API server**,  you will want to configure `Options.ApiBaseUrl`.
* If you need to configure **custom HTTP parameters** such as a proxy server, you can use a custom `HttpClientHandler` by setting `Options.HttpOptions`.

See [BotConnection](BotConnection) for more information on how the bot communicates with Telegram.

See [BotOptions](BotOptions) for information on other configurable options.
 
## Pulling Options from IConfiguration
One of the constructors for `Bot` allows you to provide an `IConfiguration` object;  if provided, this will be used to populate the `Options` object.

This is suggested when using Telefrag with [ASP.NET](ASP.NET),  as it allows you to store options such as the Bot API key in a secure configuration.

Settings are pulled from the `Telefrag.Bots::bot_id` section (where `bot_id` is the bot's unique `Id` provided in the constructor).

**Example appsettings.json**
``` json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  },
  "Telefrag.Bots": {
    "myBotId": {
      "ApiKey": "123456:Hh49p8djp9gs938hp398hs094kd"
    }
  },
```
