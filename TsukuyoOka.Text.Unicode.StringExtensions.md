# Class StringExtensions

Namespace: [TsukuyoOka.Text.Unicode](TsukuyoOka.Text.Unicode)  
Assembly: GraphemeString.dll

Provides extension methods for the string class.

```csharp
public static class StringExtensions
```

###### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StringExtensions](TsukuyoOka.Text.Unicode.StringExtensions)

###### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="TsukuyoOka_Text_Unicode_StringExtensions_CountGraphemes_System_String_"></a>CountGraphemes\(string\)

Returns the grapheme cluster length of this string.

```csharp
public static int CountGraphemes(this string value)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

This string.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The grapheme cluster length of this string.

### <a id="TsukuyoOka_Text_Unicode_StringExtensions_ToGraphemeString_System_String_"></a>ToGraphemeString\(string\)

Generates and returns a [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString) from the current string.

```csharp
public static GraphemeString ToGraphemeString(this string value)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

The string.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

A [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString) instance generated from the current string. If the string is empty, returns
[GraphemeString.Empty](TsukuyoOka.Text.Unicode.GraphemeString#empty).

### <a id="TsukuyoOka_Text_Unicode_StringExtensions_TruncateByByteLength_System_String_System_Text_Encoding_System_Int32_"></a>TruncateByByteLength\(string, Encoding, int\)

Truncates this string to fit the specified byte length in the specified encoding without breaking grapheme cluster
boundaries.

```csharp
public static string TruncateByByteLength(this string value, Encoding encoding, int maxByteLength)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

This string.

`encoding` [Encoding](https://learn.microsoft.com/dotnet/api/system.text.encoding)

The encoding used to calculate the byte length.

`maxByteLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum byte length.

#### Returns

[string](https://learn.microsoft.com/dotnet/api/system.string)

A string truncated to fit a specified byte length in the specified encoding without breaking grapheme cluster
boundaries.

### <a id="TsukuyoOka_Text_Unicode_StringExtensions_TruncateByCharLength_System_String_System_Int32_"></a>TruncateByCharLength\(string, int\)

Truncates this string to fit the specified char length without breaking grapheme cluster boundaries.

```csharp
public static string TruncateByCharLength(this string value, int maxCharLength)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

This string.

`maxCharLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum char length.

#### Returns

[string](https://learn.microsoft.com/dotnet/api/system.string)

A string truncated to fit a specified char length without breaking grapheme cluster boundaries.

### <a id="TsukuyoOka_Text_Unicode_StringExtensions_TruncateByCodePointLength_System_String_System_Int32_"></a>TruncateByCodePointLength\(string, int\)

Truncates this string to fit the specified code point length without breaking grapheme cluster boundaries.

```csharp
public static string TruncateByCodePointLength(this string value, int maxCodePointLength)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

This string.

`maxCodePointLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum code point length.

#### Returns

[string](https://learn.microsoft.com/dotnet/api/system.string)

A string truncated to fit a specified code point length without breaking grapheme cluster boundaries.

### <a id="TsukuyoOka_Text_Unicode_StringExtensions_TruncateByGraphemeLength_System_String_System_Int32_"></a>TruncateByGraphemeLength\(string, int\)

Truncates this string to fit within the specified grapheme cluster length.

```csharp
public static string TruncateByGraphemeLength(this string value, int maxGraphemeLength)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

This string.

`maxGraphemeLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum grapheme cluster length.

#### Returns

[string](https://learn.microsoft.com/dotnet/api/system.string)

A string truncated to fit a specified grapheme cluster length.

