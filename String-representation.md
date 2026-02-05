## StringValue

```cs
class StringValueAttribute : Attribute
```

`StringValueAttribute` set enum value string representation <br>
Later this representation can be taken by [`GetString()`](https://github.com/waqqer/Enum2String/wiki/Enum-methods#getstring) or [`TryGetString()`](https://github.com/waqqer/Enum2String/wiki/Enum-methods#trygetstring)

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
Later this representation can be taken by [`GetString()`](https://github.com/waqqer/Enum2String/wiki/Enum-methods#getstring) or [`TryGetString()`](https://github.com/waqqer/Enum2String/wiki/Enum-methods#trygetstring) if `StringValue` not setted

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