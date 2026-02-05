## GetString()

```cs
string GetString()
```
Return enum `string` value or `Default value` if they exists, <br>
if `Default value` not setted return enum value name

Enum string value setting by [`StringValueAttribute`](https://github.com/waqqer/Enum2String/wiki/String-representation#stringvalue) <br>
Default enum string value setting by [`DefaultStringValueAttribute`](https://github.com/waqqer/Enum2String/wiki/String-representation#defaultstringvalue)

Code:

```cs
[DefaultStringValue("Default")]
enum EnumWithDefault
{
    [StringValue("Hello World!")]
    EnumValue,
    EnumRawValue
}

enum EnumWithoutDefault
{
    [StringValue("Hello World!")]
    EnumValue,
    EnumRawValue
{
```

- String getting `with defaul value`:
```cs
var val_with_string = EnumWithDefault.EnumValue;
var val_witout_string = EnumWithDefault.EnumRawValue;

string val_str = val_with_string.GetString(); // val_str now is "Hello World!"
string val2_str = val_witout_string.GetString(); // val_str now is "Default", because enum has default value
```

- String getting `without Default value`:
```cs
var val_with_string = EnumWithoutDefault.EnumValue;
var val_witout_string = EnumWithoutDefault.EnumRawValue;

string val_str = val_with_string.GetString(); // val_str now is "Hello World!"
string val2_str = val_witout_string.GetString(); /* val_str now is "EnumRawValue", 
                                                    because enum doesn't have default value 
                                                    and val_str will be setted to value name
                                                 */
```

---

## HasCustomString() / HasString()

```cs
bool HasCustomString()
// or
bool HasString()
```
If enum value has string representation settled by [`StringValueAttribute`](https://github.com/waqqer/Enum2String/wiki/String-representation#stringvalue) <br>
then they return `true`, else `false`

Code:

- String getting `with defaul value`:
```cs
var val_with_string = EnumWithDefault.EnumValue;
var val_witout_string = EnumWithDefault.EnumRawValue;

bool val_str = val_with_string.HasCustomString(); // val_str now is "true"
bool val2_str = val_witout_string.HasString(); // val2_str now is "false"
```

- String getting `without Default value`:
```cs
var val_with_string = EnumWithoutDefault.EnumValue;
var val_witout_string = EnumWithoutDefault.EnumRawValue;

bool val_str = val_with_string.HasCustomString(); // val_str now is "true"
bool val2_str = val_witout_string.HasString(); //val2_str now is "false"
```


`HasString()` and `HasCustomString()` are exactly the same, <br>
it doesn't matter which one you use.

---

## TryGetString()

```cs
bool TryGetString(out string out_value)
```
Combines the functionality of [`HasString()`](https://github.com/waqqer/Enum2String/wiki/Enum-methods#hascustomstring--hasstring) and [`GetString()`](https://github.com/waqqer/Enum2String/wiki/Enum-methods#getstring)

1. If enum value has string representation settled by [`StringValueAttribute`](https://github.com/waqqer/Enum2String/wiki/String-representation#stringvalue) <br>
then they return `true`, else `false`

2. If enum value has string representation then `out_value` will be set to <br>
this, else `out_value` will be set to enum name or Default value

Code:

- String getting `with defaul value`:
```cs
var val_with_string = EnumWithDefault.EnumValue;
var val_witout_string = EnumWithDefault.EnumRawValue;

bool val_str = val_with_string.TryGetString(out string val_name); // val_str now is "true" | val_name now is "Hello World!"
bool val2_str = val_witout_string.TryGetString(out string val2_name); // val2_str now is "false"  | val2_name now is "Default"
```

- String getting `without Default value`:
```cs
var val_with_string = EnumWithoutDefault.EnumValue;
var val_witout_string = EnumWithoutDefault.EnumRawValue;

bool val_str = val_with_string.TryGetString(out string val_name); // val_str now is "true" | val_name now is "Hello World!"
bool val2_str = val_witout_string.TryGetString(out string val2_name); // val_str2 now is "false" | val2_name now is "EnumRawValue"
```