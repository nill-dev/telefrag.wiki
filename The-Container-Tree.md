
As you learned in the [Container](Container) article,   each **Container** is a node in a tree which is used to scope and service component lookups.   While you can create Containers for your own personal use cases,  the archicture of Telefrag's container tree is as follows:

```
App.Components
	App.SenderComponents
		Bot.Components
		Bot.Components
		...
	App.ContextComponents
		Context.ContextComponents
		Context.ContextComponents
		...
```		
## App Components
The `App.Components` container is the root container in Telefrag's built in DI tree.   Register components here that provide global services which span across all bots or actions in Telefrag.   Typically services unrelated to a single Bot or action would be registered here, such as perhaps a spell checker dictionary or random number generator class.

If you want to use `Container` in your own capacity while still making use of registered application-wide services,  simple create a child of the root container:
``` csharp
Container MyComponents = App.Components.CreateChildContainer("my stuff");
```
Out of the box,  the following components are registered here and thus are available from any container (unless overridden locally):
* **`ILogger/Logger`** - The default Telefrag logger class

## Sender Components
The `App.SenderComponents` container acts as the root for all sender containers.  A **sender** is either a Bot (Telefrag.Bots) or Client (Telefrag.Clients).   

You *could* register Bot- or Client-related services that aren't associated with a specific Bot or Client.   The only difference between using this container and `App.Components` is that this container's components are only available in the context of a Bot or Client and cannot be accessed from a `Context` alone.

## Context Components
The `App.ContextComponents` container acts as the root for all context containers.   Each (thread-local) **Context** in Telefrag holds a container (at `Context.ContextComponents`) which is used to scope component instances that are only associated to that specific context stack (e.g. action/event handler/update).

You would register components that are Context-specific here.   Out of the box,  the following components are available from any `Context.ContextComponents` container:

* **Telefrag.Bots**
     *   **`IUpdate` and `Update`**: The `Update` the Bot is currently processing
     * **`User`**:  The `User` that is the source of the current Telegram update
     * **`Chat`**: The `Chat` (if any) that the current Telegram update references
     * **`Message`**:  The `Message` (if any) that is associated with the current Telegram update
     * **`string`** (name: `text`):  The text component of the Telegram update the Bot is currently processing (same as `Update.GetTextPart()`)
     * **`ArgumentCollection`**:  The `Arguments` associated with the current `Context` (e.g. `Command` parameters or `Callback` data)
     * **`CallbackQuery`**:  The `CallbackQuery` (if any) related to the current Telegram update
     * **`InlineQuery`**:  The `InlineQuery` (if any) related to the current Telegram update
     * **`ChatMember`**:  The `ChatMember` (if any) related to the current Telegram update
     * **`ChosenInlineResult`**:  The `ChosenInlineResult` (if any) related to the current Telegram update
     * **`Poll`**:  The `Poll` (if any) related to the current Telegram update
     * **`PollAnswer`**:  The `PollAnswer` (if any) related to the current Telegram update
     * **`PreCheckoutQuery`**:  The `PreCheckoutQuery` (if any) related to the current Telegram update
     * **`ShippingQuery`**:  The `ShippingQuery` (if any) related to the current Telegram update
