# Mapping
---

We have an enum Group with several members.
```cs
enum Group
{
     Admin,
     Moder,
     User
}
```
To assign custom string values to them, the `StringValue` attribute is used.
```cs
enum Group
{
     [StringValue("Administration"))] Admin, // now its `Administration`
     [StringValue())] Moder, // The value parameter is empty, so it will be set to ""
     User // Since the attribute is not present, the standard value will be assigned to it (`User`)
}
```

# Default values
---

We have an enum:
```cs
enum Color
{
     White,
     Red,
     Black,
     Blue
}
```

We can assign a custom name to each member using `StringValue`.

```cs
enum Color
{
     [StringValue("White color"))]
     White,
     [StringValue("Red color"))]
     Red,
     [StringValue("Black color"))]
     Black,

     Blue
}
```

Now almost every member of the `Color` enumeration has its own string value assigned.
But `Blue` does not have a value assigned, so in the output we will simply get `"blue"`.
This can be resolved by adding the `DefaultStringValue` attribute to the `enum`.

```cs
[DefaultStringValue("Some color")]
enum Color
{
     [StringValue("White color"))]
     White,
     [StringValue("Red color"))]
     Red,
     [StringValue("Black color"))]
     Black,

     Blue
}
```

Now, since `DefaultStringValue` is assigned, `Blue` will be set to `"Some color"`.



