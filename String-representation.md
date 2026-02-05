## StringValue

```cs
class StringValueAttribute : Attribute
```

`StringValueAttribute` set enum value string representation <br>
Later this representation can be taken by `GetString()` or `TryGetString()`

Code:

```cs
enum SomeEnum
{
     [StringValue("Blue color")]
     Blue, // Now GetString() or TryGetString() return "Blue color"
     Brown // StringValue not setted, return "Brown"
}
```

---

## DefaultStringValue

```cs
class DefaultStringValueAttribute : Attribute
```

`DefaultStringValueAttribute` set enum default value string representation <br>
Later this representation can be taken by `GetString()` or `TryGetString()` if `StringValue` not setted

Code:

```cs
[DefaultStringValue("Some color")]
enum SomeEnum
{
     [StringValue("Blue color")]
     Blue, // Now GetString() or TryGetString() return "Blue color"
     Brown // StringValue not setted, return "Some color"
}
```

---

## IValueRepresent

```cs
interface IValueRepresent
```

`DefaultStringValueAttribute` and `StringValueAttribute` implement `IValueRepresent` interface