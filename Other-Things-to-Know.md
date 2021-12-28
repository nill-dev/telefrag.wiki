This document is a quick rundown of the quirks and features that you'd probably find slightly different from other libraries.

* **Events** in Telefrag are fancy.  [See the Events section](Events) to understand the differences between Telefrag events and standard C# events.
   *  Most commonly used events (such as /command and callback handlers) can be implemented simply by writing a method (with any signature you need) and decorating it with an attribute (e.g. `[Command]` and `[Callback]` respectively)

* Telefrag uses our own custom **[Dependency Injection](Container)** based partially on **entity-component systems** used in the game development world.   We call our services **components** and our containers **containers**.   
   * Our containers can be nested to create scoping structures similar to [UnityContainer](https://unitycontainer.org/)
   
   * Component registrations can be added or removed **at any time**
   * Use `Resolve()` to get a component and one of the various `Register*()` methods to register a component instance,  a registration, or a factory.
