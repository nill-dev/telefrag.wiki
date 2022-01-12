
Serialization is a soul-sucking activity and using the industry-standard mechanisms brought us a host of (somewhat expected) problems in Telefrag 1 using JSON (though we'd have the same problems in XML or BSON).

These problems and the solution outlined are confined to representing data as bytes;  we won't get into the details of where those bytes are stored, and when/where/how the framework reads them (presumably from disk).

### The Problems

*  **Loss of type information in JSON**;   
    * Standard JSON works in most cases except that deserialization depends on default parameterless constructors,  which interfaces and abstract types do not have.   Additionally adding publicly accessible parameterless constructors to every type is in direct contradiction to the practice of using constructors for dependency-injection.

    * Encoding types into JSON  causes issues where the types, their names, or any of their parent namespaces change;  encoding the full name of each type destroys backward compatibility (requires the same version and culture, and possibly public key of the assembly);  encoding the base name of the type creates issues when types change in incompatible ways.

* **Construction concerns:** Users had to create classes with our choice of JSON serializer in mind;  requiring them to include Netwonsoft in their project (even if they didn't use it) just so they could `[JsonIgnore]` the bits they didn't want us saving.   Worse yet,  if they used interfaces or abstract types (or types without a trivial constructor),  they'd have to create a JsonConstructor;  totally ruining the magic.

* **Auto vs Explicit:** Design instability over whether to auto-(de)serialize things (and use attributes like `[JsonIgnore]` to ignore parts not needed on disk) or to explicitly have the object/type/plugin (de)serialize the object on a type by type basis  (because some things must be deserialized specially due to their construction semantics regardless).

* **Backward compatibility**: When properties/fields are added to existing types they can't be made to be required because older data won't have those properties,  and if you allow the property to be optional so that older data can be deserialized,  then you have no way of enforcing that coder consumers don't also create  instances of your objects directly in code and leave the needed-yet-optional values out;   the best you can do is provide a default value.    

* **Versatile multi-use:** If we want to JSON-serialize objects for various purposes (APIs or to sync between servers) the `[JsonIgnore]` `[JsonProperty()]` etc attributes apply unilaterally to all uses of Json.net;  you can't `[JsonIgnore]` something when you serialize for a user but then include it when you serialize for disk;  at least not without writing a very specific hard-coded custom binder/serializer setup.

### The Solution:  MTProto (adapted for our needs)
The key is to **serialize persistent data the same way the Telegram Client API (MTProto) serializes and constructs objects**.  

For example, let's take this class:
``` csharp
public class ModerationGroup
{
    public Guid Id { get; }
    public string Name { get; init; }
    public DateTime? Created { get; set; }
    public DateTime? Modified { get; set; }
    public IUser Owner { get; set; }
    public List<IUser> Admins { get; set; }

    public ModerationGroup(string name = null)
    {
        Id = Guid.NewGuid();
        Name = name;
    }
}
```
There are a number of challenges we face here with typical serialization:
1.  `Id` is read-only
1. `Name` is init-only
1. `Owner` is typed with an interface;  so while we know the concrete type when we store the object,  the challenge is loading it back to the correct concrete type
2. `Admins` is a generic list of an interface
5. The only constructor takes a parameter (which mutates fields) and always sets `Id` to a new guid

Here's all it takes to solve all of our problems;   just add this constructor:
``` csharp
    [Storage("Id Name Owner Admins Created Modified")]
    private ModerationGroup(Guid id, string name)
    {
        Id = id;
        Name = name;
    }
```
The single `[Storage]` attribute used accomplishes several things here:

* It registers this constructor as eligible for use during deserialization
* It outlines which fields/properties will be included in serialization and the order they will be represented on disk
* It -- along with the constructor's signature -- outlines which fields are handled specially (`Id` and `Name`) versus automatically hooked up (the rest)
* Because it is the only `[Storage]` attribute, and there is no explicit `ICustomStorage` implementation,  this constructor (and its associated set of fields/arguments) will be the default used for serialization.

Ok so what actually is happening here?

* We care about the type,  but we care more about the constructor that we're going to need to use to build the type again.   The attribute **registers** the constructor (and the field layout it declares) as a **combinator**.

* We only need to write explicit code to handle the deserialization of properties that can't be automatically written to once the object is constructed  (in other words,  anything you couldn't just put in an object initializer)
* The constructor used for storage can be `private` because other C# code will never call it directly.

**Serialization**

When a the library wishes to store the object:
1.  If it implements `ICustomStorage`,  control is given to the object (via `Store()`) to serialize itself manually (and the rest of this list is not followed)

2. A `[Storage]` constructor is selected for serialization -- if there are more than one,  the first one with `DefaultStorage` set to `true` is used.
 
4. The list of fields in the `FieldLayout` of the `[Storage]` attribute (e.g. `Id Name Owner Admins Created Modified`) is used to determine which fields will be included, and in what order on disk.
5. Telefrag automatically obtains the values of the attributes and recursively stores them using the same steps;  if an object can't be serialized (because its not a primitive type, and has no constructors with a `[Storage]` attribute), a `SerializationException` is thrown.
6. Each object serialized emits 4 bytes which correspond to the ID/CRC of the constructor selected (automatically determined when the constructor is registered), followed by the serialized values of the fields (in the order specified in the declaration).

Thus the `[Storage("Id Name Owner Admins Created Modified")]` declaration is equivalent to the TL declaration:
``` TL
moderationGroup#a1b2c3d4 id:Guid name:string owner:IUser admins:List<IUser> created:DateTime? modified:DateTime? = ModerationGroup
```
In other words, this is a constructor that can take a Guid, string, IUser, List\<IUser\>, and two nullable (but not *optional*) DateTime's in order to create a `ModerationGroup`, and this unique combination of parameter types and return/constructing type hypothetically hash to a CRC of `0xa1b2c3d4` (it doesn't actually).

So why are we talking about *constructors* if this is *serialization*?  Because the constructor's identity is encoded in the output so that when it is *deserialized*,  the data describes exactly which series of constructors need to be triggered to recursively build up the tree of arguments that compose the object. 

Let's say the object's values in C# look like this:
```
Contoso.ModerationGroup
	Id:    {DECB7AD9-BA65-45A2-BA9A-33D7B8215E6A}
	Name:  "Citrus Fruit"
	Created:  [1/6/2022 12:00 PM UTC]
	Modified: null
	Owner:	Telegram.BotAPI.User 
		id: 2849209
		username: "bobbyflay29"
		first_name: "Bobby"
		last_name: null
	Admins:	List<IUser>
		[0]	Telegram.BotAPI.User
				id:  73930999
				first_name: "Martha"
```
This would get serialized (at a high level) as
```
(ModerationGroup#a1b2c3d4 
	(Guid {DECB7AD9-BA65-45A2-BA9A-33D7B8215E6A}) 
	(string "Citrus Fruit") 
	(Telegram.BotAPI.User#12345678 
		(long 2849209) 
		(string "bobblyflay29") 
		(string "Bobby") 
		(string null)
	 ) 
	 (List [Elements=1]
		 (Telegram.BotAPI.User#12345678 
			 (long 73930999) 
			 (string null) 
			 (string "Martha") 
			 (string null)
	 ) 
	 (Datetime? (DateTime [1/6/2022 12:00 PM UTC]))
	 (DateTime? null)
)
```
On the wire this may be expressed as:
```
0xa1b2c3d4 0xd97acbde65baa245ba9a33d7b8215e6a 0x00000018 "Citrus Fruit" 0x12345678 0x00000000002B79B9 0x00000018 "bobbyflay29" 0x0000000A "Bobby" 0xFFFFFFFF 0x00000001 0x12345678 0x00000000046818F7 0xFFFFFFFF 0x0000000C "Martha" 0xFFFFFFFF 0x915c2acb
0x08D9D15B03771200 0xFFFFFFFF
```
See *primitive types* and *object serialization* below for more details on where these bytes came from.

**Deserialization**

Using the example above here is the logic that Telefrag follows to construct the `ModerationGroup` from those bytes:

1. The first 4 bytes are read in which determine which constructor we are going to use to construct the rest of the object;  in this case `0xa1b2c3d4` corresponds to the ID for the `ModerationGroup.ctor(Guid, string)` constructor which has the **storage declaration** of `Id Name Owner Admins Created Modified` which indicates the fields this object is comprised of.    Telefrag pre-indexes these fields and their corresponding order and types for performance.  

2. The first field required is `id:guid` which Telefrag knows is a 128-bit primitive type,  which is parsed from the next 16 bytes: `0xd97acbde65baa245ba9a33d7b8215e6a`

3. The next field is `name:string` which is a string;  strings are represented by their 32-bit length (`0x00000018`, 24 bytes, 12 chars) followed by the UTF-16 contents of the string "`Citrus Fruit`".  

4. Next up is an object reference,  `owner:IUser`.   It doesn't matter that the type of the parameter is an interface (or abstract base),  because all non-primitive types are represented first with their 32-bit ID;  so we look at the next 4 bytes and pull `0x12345678` -- which is the ID for `Telegram.BotAPI.User.ctor(long, string, string, string)` with a hypothetical storage declaration of `"id username first_name last_name"` 
5. The same algorithm we've been using (from step 1 through now) occurs resursively:
	* `id` is `long` which eats up 8 bytes,  `0x00000000002B79B9`
	* `username` is a `string` which eats up the length `0x00000018` and thus the following 24 unicode bytes of `"bobbyflay29"`
	* `first_name` is a `string` so the length `0x0000000A` indicates we eat 10 more bytes (unicode `"Bobby"`) 
	* `last_name` is a `string` and the next 4 bytes are `0xFFFFFF` which indicate `null`.
	* There are no more fields in the storage declaration so the object is done and control returns back to `ModerationGroup`;

6. The next field is `admins:List<IUser>` which is a primitive type (`List`; the `<IUser>` part is not encoded in the data nor relevant here).  Lists are stored with their element count first (32-bits) so we pull `0x00000001` -- in other words we only have one element to deserialize.
	* Deserialization continues -- `0x12345678` indicates another `Telegram.BotAPI.User` object -- which consumes all of the data up through and including the `0xFFFFFF` which is the `null` for `Martha`'s `last_name`.

	* Because there are no more elements in the list,  the list is finished and control returns back to `ModerationGroup`. 

7. The next field is `created:DateTime?` -- as a **nullable value type**,  which is **boxed** -- the value serialized is either null (`0xFFFFFFFF`) or the constructor for the value contained (e.g. the constructor for  the `System.DateTime` primitive),  which is `0x915c2acb` (the CRC32 of the string "`system.datetime`").
 
   * Because the `DateTime?` (actually `Nullable<DateTime>`) has a value,  the inner type (`DateTime`) is now expected -- which is a 64-bit number of ticks (`0x08D9D15B03771200`).
 
 8. Finally we get to the last field `modified:DateTime?`,  which works the same way, except the 32-bit constructor we consume is  `0xFFFFFFFF` which indicates the nullable is `null` and there is no value.

 9.  There are no fields remaining, so deserialization is done.   The **id** and **name** fields are present in the constructors signature,  so those fields are provided to the constructor as parameters.   The rest of the fields deserialized (**admin**, **owners**, **created**, and **modified**) are set on the appropriate fields or properties via initialization once the constructor finishes.  

### How this solves the problem statements above: 

#### Type Information Preservation
The format stores not only the type of each object,  but also the constructor needed to deserialize the object,
as an ID formed from a hash of its name and required parameters,  so that the framework can detect when an object's schema has
changed (completely independent of version numbers, ZLayer identifiers, or anything else).

#### Construction concerns
The constructor needed to rehydrate the object is encoded into the data itself;  the only (natural) construction failure
possible is that the underlying constructors have changed and there is no way to construct an object.

#### Auto vs explicit
This provides the best of both worlds;  if all of your data members are mutable,  you can simply tag an empty constructor;  if you want to manually handle all of the data -- put the parameters on the constructor and write the code you need.   In most cases,  it will be a combination of both -- as seen above.

#### Backward-compatibility
Updating types while maintaining backward-compatibility is as simple as adding additional constructors (and optionally making the old ones `private` so they can't be called by coder consumers).   If you are using automatic field mapping you can even just add an additional `[Storage()]` attribute to the same constructor with a different list of fields.   You can also override the name of the type that is used to calculate the CRC/ID of a constructor so that you can change type names in C# without impacting the protocol.

#### Versatile multi-use
This mechanism allows data to be serialized or deserialized using any number of varying constructors and varying amounts of data.   Deserialization occurs using the constructor the data was serialized to use;  and the user initiating serialization can select which constructor meets their needs each time they serialize something. 

## Differences with MTProto
1.  Unlike MTProto, there does not need to be a **schema** communicated via **TL** because Telefrag already knows about all of its currently-supported combinators (because the "client" and "server" are the same codebase).

2. Telegram does not have the concept of `null` (for good reason,  but alas we must support it).   
    * Primitive types that are nullable (`string` and `byte[]`) serialize `null` as a length of `0xFFFFFFFF`
   * `null` used in arguments accepting objects are encoded as constructor `0xFFFFFFFF`
   * Nullable value types (e.g. `Nullable<T>`) are always **boxed**:
	   * If the nullable has no value `0xFFFFFFFF` is encoded
	   * If the nullable has a value the constructor ID of the primitive (or composite) value is encoded

3.  TL has a syntax for *optional arguments* but in effect it's never actually used in the protocol (and on the wire all arguments are required or inferred).   .NET, however, does have optional parameters in constructors,  but in Telefrag they are always encoded.  

4. Telefrag always stores lengths (of strings or byte arrays) as unsigned 32-bit numbers,  rather than the variable-size length field MTProto uses for efficiency with small strings.   This is because the field needs to double as the `null` sentinel (`0xFFFFFFFF`) which -- for polymorphic reasons between boxed nullable primitives and normal objects -- should be the same size as the combinator ID/CRC.

6.  The type argument for the `List<T>` primitive is not encoded and is inferred from the property/field type;  if the element type cannot be inferred (because, for example, the property/field is for an interface such as `IEnumerable<T>`),  then the  concrete type of the first element deserialized from the list is used to construct the list;  if the list is empty,  deserialization returns `null` (e.g. no list rather than an empty list).   If you are storing lists in a property that uses a base type or interface,  be sure to expect the list to be deserialized to `null` if it contained no elements.

## Implementation
### StorageAttribute
There a few  ways to use the `[Storage]` attribute:
* `[Storage]` by itself denotes that only the parameters in the constructors signature are fields (in the order they appear in the signature)

* `[Storage("field", "field2", "field3" ...)]` explicitly defines the layout of the storage object;  any fields not included in the constructor are populated by Telefrag via property setter or by setting the field value directly.  Telefrag doesn't care what the access modifiers for the fields/properties (or the constructors themselves) are.   
**Note** that you can combine the fields into a single string for legibility/brevity: e.g. `[Storage("field field2 field3")]`  is equivalent to the syntax above.

* `[Storage(true, "field list")]` is used to mark a specific constructor as the default to use for serialization.   This is not required if the type only has one constructor marked for storage.

* `[Storage("rev0", true, "field list")]` is used to provide an **`ExtraSalt`** value,  in this case `rev0`,  which is included in the CRC calculation used to compute the constructor's ID.   You would want to do this if you replaced one parameter with another parameter of the same type in the same position -- if you did not modify the `ExtraSalt` the method's name and signature would produce the same CRC as before and your new parameter could potentially receive the value from the old one (since its name is not encoded in the data;  the field name is only used to map its order and position,  and to map it to a constructor parameter or instance property/field)

### Other Attributes
**StorageTypeNameAttribute**
Overrides the name that the **StorageManager** takes into account when calculating the CRC for its constructors.   You can use this prevent changes to the type's name from impacting serialization (either proactively or reactively).

Reactively:
``` csharp
[StorageTypeName("ModerationGroup")]	// Old name
[Storage( ... )]
public class ModGroup { ... }
```
Proactively:
``` csharp
[StorageTypeName("telefrag.modgroup")]	// Abstract name not coupled to the C# class
[Storage( ... )]
public class ModGroup { ... }
```

### CRC Computation
The CRC calculation is as follows:
```
CRCString = "<TypeName> <Type List>[ <Extra Salt>]"
CombinatorID = CRC(CRCString)
```
For example,  using the example used throughout this document:
```
CRCString = "Contoso.ModerationGroup System.Guid System.String Telegram.BotAPI.User System.Collections.Generic.List<Telegram.BotAPI.User> Nullable<DateTime> Nullable<DateTime>"
CombinatorID = CRC(CRCString); // 0xB6444B4C
```
The `StorageTypeNameAttribute` can be used to override the Type's name as used in this calculation (for its own combinators as well as any others it's used in).

### Constructor Parameter Binding
As you saw,  the layout of the storage object is taken from the storage declaration's field list (and any fields not in the constructor are set directly on the instance after construction),  but you can also use these parameter types in your constructor which have **special meaning**:

* If a constructor accepts a `StorageReader` parameter,  it will be passed the `StorageReader` that is being used to deserialize the object graph.

### ICustomStorage
The interface `ICustomStorage` allows you to customize the serialization of objects by implementing a  `void Store(StorageWriter writer)` and `int GetSize()` methods, which, if objects implement, will be used to emit the binary data in lui of the built in functionality.

### StorageManager
The `StorageManager` is a static class that maintains the registered constructors,  alternate type names,  and other necessary buffers to make serialization work. 

* You can access the current list of combinators using:
	* `StorageManager.Combinators` for all combinators
	* `StorageManager.ByType[Type]` to access them indexed by type 
	* `StorageManager.FindCombinator(id)` to look one up by ID

You can serialize an object with:
`byteArray = StorageManager.Serialize(object)`
`StorageManager.Serialize(object, buffer, index)`
`StorageManager.Serialize(object, stream)`

You can get the size required for storage with:
`int size = StorageManager.GetSize(object)`

You can deserialize with:
* `StorageManager.Deserialize(buffer, index)`
* `StorageManager.Deserialize(byte[], index)`

### Primitive Types

| .NET Type | CRC | Declaration | Encoded As
|--|--|--|--
| `bool` | 0x24bdc5b3 | `system.boolean#24bdc5b3  = Boolean` | `0x00` (true)<br />`0xFF` (false)
| `byte[]` | 0x75d9b098 | `system.byte[]#75d9b098  = Byte[]` | Length (UInt32) then the contents of the array written directly
| `char` | 0x1de1fa39 | `system.char#1de1fa39  = Char` | UTF-16 representation of character
| `DateTime` | 0x881af136 | `system.dateTime#881af136  = DateTime` | `DateTime.ToBinary()` (UInt64)
| `DateTimeOffset` | 0xfb003084 | `system.dateTimeOffset#fb003084  = DateTimeOffset` | UInt64 (`DateTime`), UInt16 (`Offset.Minutes`)
| `double` | 0x558a3ac3 | `system.double#558a3ac3  = Double` | written directly 
| `Guid` | 0x589937d4 | `system.guid#589937d4  = Guid` | `Guid.ToByteArray()`
| `int` | 0xf6c440f8 | `system.int32#f6c440f8  = Int32` | written directly 
| `List<T>` ** | 0xf57bb200 | `system.collections.iList#f57bb200  = IList` | Element count (UInt32), then the boxed serialization of each element
 | `long` | 0xa6552595 | `system.int64#a6552595  = Int64` | written directly 
 | `short` | 0x912c5192 | `system.int16#912c5192  = Int16` | written directly
 | `string` | 0xca718726 | `system.string#ca718726  = String` | Length in bytes (UInt32), then the UTF-8 encoding of the string
 | `uint` | 0xb222426a | `system.uInt32#b222426a  = UInt32` | written directly

\*\* **Note**:  `List<T>` is serialized as `IList`,  and upon deserialization, a `List<T>` is constructed.  See **note 6** under the **Differences with MTProto** section.

### Failures and Exceptions
**Registration**
* Multiple combinators are defined for the same type with the same field list, and same `ExtraSalt` value
* Multiple constructors are defined which have colliding CRC values
* A field in the combinator's field list was found neither in the constructor parameter list nor as a property or field on the Type itself
* A field references a Type that is not serializable (because it's neither a primitive  type, nor has any storage constructors)

**Serialization**
* An object in the graph is of an unserializable type
* An object wrote more bytes than expected
* An object wrote less bytes than expected
* Object is too large (max size 3GB)
* Object has no size (must serialize something if referenced)
* \<Store() method threw exception>

**Deserialization**
* Constructor ID not found
* Field/Property not found
* \<constructor threw exception>
* \<property setter threw exception>
