The beauty of DI is the "injection" portion.   Without construction/injection,  the DI [Container](Container) is nothing more than fancy dictionary/collection similar to an entity-component system.   

Injection and construction are what allows you to write consumable classes with any arbitrary constructor,  or event handlers for Telefrag events with any arbitrary method signature.

Whether Telefrag needs to construct an object (to serve an instance of it to a consumer in a `Resolve()` call),  or it is filling in the method parameters on an event handler you wrote,  it uses the same basic rules for each parameter it encounters in the method/constructor signature based on the type (and sometimes name) of the parameter.

1.   Unless a constructor is decorated with `[CompConstructor]`,  the public constructor with the fewest parameters is selected.   For best results use `[CompConstructor]`,  or limit DI components to a single public constructor.

1.  If a parameter has a `[CompName]` attribute --  or if the parameter name begins with an underscore (`_`) --  strip off the underscore and attempt to resolve the type using the trimmed parameter name as the component name.  (e.g. `Resolve<T>(trimmedParamName)`)

2.  Attempt to resolve the type of the parameter without any name.   (e.g. `Resolve<T>()`)

3. If the parameter type is a `struct` (or `record struct`),  then use the default value for that type.

4. If `ConstructionContext.AvoidNull` is `false`,  then `null` is used for any unresolved parameters,  otherwise an attempt is made to **construct** the required type (recursively applying these rules to each constructor, as required).

### Manually Constructing Objects
You can ask DI to manually construct an object for you:
``` csharp
var foo = MyContainer.Construct<TypeNeeded>();
var bar = MyContainer.Construct(typeof(TypeNeeded));
```
This method takes two additional parameters:
* **ignoreOptionals** - If `true`, optional parameters will receive their default value;  if `false`, optional parameters are treated like required parameters.
* **maxDepth** - How many recursive layers to limit  construction to.   Once the maximum depth is reached,  `null` will begin to be used as arguments when parameters require a type that must be further constructed.

You can also construct objects using **multiple containers** as the source for resolution using the static `ConstructMany` method:

``` csharp
var list = new List<Container>() { MyContainer, OtherContainer };
var foo = Container.ConstructMany(list, typeof(NeededType)) as NeededType;
```

You can also craft a Container-independent request for DI to construct an object if you hook up a **resolver** delegate using the static `Construct` method:
``` csharp
var baz = Container.Construct(new ConstructionContext()
{
    NeededType = typeof(NeededType),
    Resolver = MyContainer.Resolve,
    MaxDepth = 10,
    IgnoreOptionalParameters = false,
}) as NeededType;
``` 

### Manually Invoking Methods with Injection
Similarly,  if you want to invoke a method and let DI fill in the parameters,  this is also relatively easy.   

``` csharp
var ret = Container.InvokeMethod(someInstance, x => x.SomeMethod(), false, MyContainer, OtherContainer);
```
or
``` csharp
var method = typeof(SomeType).GetMethod("SomeMethod");
var ret = Container.InvokeMethod(method, someInstance, false, MyContainer, OtherContainer);
```
**Note**:  If you use the syntax that takes `methodSelectLambda`,  the arguments passed in the lambda are never used;  the lambda is only used to select which method will be called (name and signature).