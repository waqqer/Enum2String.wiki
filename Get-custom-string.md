# Get value
---

We have an `enum`.

```cs
enum Color
{
    [StringValue("White color")]
    White,
    [StringValue()]
    Black,
    Blue
}
```

To get the value, use the `GetString()` method.

```cs
Color.White.GetString(); // Output: "White color"
Color.Black.GetString(); // Output: ""
Color.Blue.GetString(); // Output: "Blue"
```

If the enum has the `DefaultStringValue` attribute assigned.

```cs
[DefaultStringValue("Some group")]
enum Group
{
    [StringValue("Administrator")]
    Admin,
    User,
}

Group.Admin.GetString(); //Output: "Administrator"
Group.User.GetString(); //Output: "Some group"
```

# Value check
---

We have an `enum`.

```cs
enum Color
{
    [StringValue("White color")]
    White,
    [StringValue()]
    Black,
    Blue
}
```

To determine if an enum member has a custom string value, the `HasCustomString()` method is used.

```cs
Color.White.HasCustomString(); //Output: true
Color.Black.HasCustomString(); //Output: true
Color.Blue.HasCustomString(); //Output: false
```

If the enum has the `DefaultStringValue` attribute, but an individual enum member does not have the `StringValue` attribute, then `HasCustomString()` will return `false`.

# Try get value
---

enum:
```cs
enum Color
{
    [StringValue("White color")]
    White,
    [StringValue()]
    Black,
    Blue
}
```

The `TryGetString(out string value)` method returns `true` if the enum member has the `StringValue` attribute assigned, and `false` if it does not. In the value parameter, either the `StringValue` or the `DefaultStringValue` is assigned.

```cs
Color.White.TryGetString(out string WhiteValue); //Output: true  | WhiteValue = "White color"
Color.Black.TryGetString(out string BlackValue); //Output: true  | BlackValue = ""
Color.Blue.TryGetString(out string BlueValue);   //Output: false | BlueValue = "Blue"
```