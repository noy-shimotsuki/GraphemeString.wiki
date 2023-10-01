# Class GraphemeString

Namespace: [TsukuyoOka.Text.Unicode](TsukuyoOka.Text.Unicode)  
Assembly: GraphemeString.dll

Provides grapheme-based string processing. This class is immutable.

```csharp
[JsonConverter(typeof(GraphemeStringJsonConverter))]
public sealed class GraphemeString : IEquatable<GraphemeString>, IComparable<GraphemeString>
```

###### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

###### Implements

[IEquatable<GraphemeString\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
[IComparable<GraphemeString\>](https://learn.microsoft.com/dotnet/api/system.icomparable\-1)

###### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="TsukuyoOka_Text_Unicode_GraphemeString__ctor_System_String_"></a>GraphemeString\(string\)

Initializes a new instance of the <xref href="TsukuyoOka.Text.Unicode.GraphemeString" data-throw-if-not-resolved="false"></xref> structure to the value indicated by a specified
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/reference-types">string</a>.

```csharp
public GraphemeString(string baseString)
```

#### Parameters

`baseString` [string](https://learn.microsoft.com/dotnet/api/system.string)

The string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString__ctor_System_String_System_Int32_System_Int32_"></a>GraphemeString\(string, int, int\)

Initializes a new instance of the <xref href="TsukuyoOka.Text.Unicode.GraphemeString" data-throw-if-not-resolved="false"></xref> structure to the value indicated by a specified
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/reference-types">string</a>,
a starting character position within that string, and a length.

```csharp
public GraphemeString(string baseString, int startCharIndex, int charLength)
```

#### Parameters

`baseString` [string](https://learn.microsoft.com/dotnet/api/system.string)

The string.

`startCharIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The starting character position within value.

`charLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The number of characters within value to use.

#### Exceptions

[ArgumentOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString__ctor_System_String_System_Range_"></a>GraphemeString\(string, Range\)

Initializes a new instance of the <xref href="TsukuyoOka.Text.Unicode.GraphemeString" data-throw-if-not-resolved="false"></xref> structure to the value indicated by a specified
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/reference-types">string</a>, and a range within that string.

```csharp
public GraphemeString(string baseString, Range charRange)
```

#### Parameters

`baseString` [string](https://learn.microsoft.com/dotnet/api/system.string)

The string.

`charRange` [Range](https://learn.microsoft.com/dotnet/api/system.range)

The range of characters within value to use.

#### Exceptions

[ArgumentOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception)

## Properties

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_CharLength"></a>CharLength

The number of characters in this instance.

```csharp
public int CharLength { get; }
```

#### Property Value

[int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Empty"></a>Empty

Represents the empty <xref href="TsukuyoOka.Text.Unicode.GraphemeString" data-throw-if-not-resolved="false"></xref>.

```csharp
public static GraphemeString Empty { get; }
```

#### Property Value

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_IsEmpty"></a>IsEmpty

Gets a value indicating whether this instance is empty.

```csharp
public bool IsEmpty { get; }
```

#### Property Value

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Length"></a>Length

The number of graphemes in this instance.

```csharp
public int Length { get; }
```

#### Property Value

[int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_ValueSpan"></a>ValueSpan

Gets the string span represented by this instance.

```csharp
public ReadOnlySpan<char> ValueSpan { get; }
```

#### Property Value

[ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Item_System_Range_"></a>this\[Range\]

Gets the grapheme span at a specified range in this instance.

```csharp
public GraphemeString this[Range range] { get; }
```

#### Property Value

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

#### Exceptions

[ArgumentOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Item_System_Index_"></a>this\[Index\]

Gets the grapheme span at a specified position in this instance.

```csharp
public ReadOnlySpan<char> this[Index index] { get; }
```

#### Property Value

[ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Exceptions

[ArgumentOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception)

## Methods

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_CharIndexOf_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>CharIndexOf\(GraphemeString, StringComparison\)

Reports the zero-based character index of the first occurrence of the specified <code class="paramref">value</code> in this
string.

```csharp
public int CharIndexOf(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The search string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_CharIndexOf_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>CharIndexOf\(ReadOnlySpan<char\>, StringComparison\)

Reports the zero-based character index of the first occurrence of the specified <code class="paramref">value</code> in this
string.

```csharp
public int CharIndexOf(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The search string span.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_CompareTo_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>CompareTo\(GraphemeString?, StringComparison\)

Compares this instance with the specified <code class="paramref">other</code> object using the specified
<code class="paramref">stringComparison</code> and returns an integer indicating their relative position.

```csharp
public int CompareTo(GraphemeString? other, StringComparison stringComparison)
```

#### Parameters

`other` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

The value to compare with this instance.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

An integer indicating the relative position. Returns less than zero if this instance is less than
<code class="paramref">other</code>, zero if equal, or greater than zero if greater.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_CompareTo_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>CompareTo\(ReadOnlySpan<char\>, StringComparison\)

Compares and returns whether this instance is equal to the specified <code class="paramref">other</code> object using the
specified <code class="paramref">stringComparison</code>.
Compares this instance with the specified <code class="paramref">other</code> object using the specified
<code class="paramref">stringComparison</code> and returns an integer indicating their relative position.

```csharp
public int CompareTo(ReadOnlySpan<char> other, StringComparison stringComparison)
```

#### Parameters

`other` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The value to compare with this instance.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

An integer indicating the relative position. Returns less than zero if this instance is less than
<code class="paramref">other</code>, zero if equal, or greater than zero if greater.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Contains_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>Contains\(GraphemeString, StringComparison\)

Determines if this string contains the specified <code class="paramref">value</code>.

```csharp
public bool Contains(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string to compare.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this string contains the specified <code class="paramref">value</code>; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Contains_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>Contains\(ReadOnlySpan<char\>, StringComparison\)

Determines if this string contains the specified <code class="paramref">value</code>.

```csharp
public bool Contains(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The string to compare.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this string contains the specified <code class="paramref">value</code>; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_EndsWith_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>EndsWith\(GraphemeString, StringComparison\)

Determines if this string ends with the specified <code class="paramref">value</code>.

```csharp
public bool EndsWith(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string to compare.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this string ends with the specified <code class="paramref">value</code>; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_EndsWith_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>EndsWith\(ReadOnlySpan<char\>, StringComparison\)

Determines if this string ends with the specified <code class="paramref">value</code>.

```csharp
public bool EndsWith(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The string to compare.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this string ends with the specified <code class="paramref">value</code>; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Equals_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>Equals\(GraphemeString?, StringComparison\)

Determines whether this instance and the specified <code class="paramref">other</code> object have the same value.

```csharp
public bool Equals(GraphemeString? other, StringComparison stringComparison)
```

#### Parameters

`other` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

The value to compare with this instance.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if <code class="paramref">other</code> and this object are same value; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Equals_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>Equals\(ReadOnlySpan<char\>, StringComparison\)

Determines whether this instance and the specified <code class="paramref">other</code> object have the same value.

```csharp
public bool Equals(ReadOnlySpan<char> other, StringComparison stringComparison)
```

#### Parameters

`other` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The value to compare with this instance.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if <code class="paramref">other</code> and this object are same value; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Equals_System_Object_"></a>Equals\(object?\)

Determines whether the specified object is equal to the current object.

```csharp
public override bool Equals(object? obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)?

The object to compare with the current object.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the specified object  is equal to the current object; otherwise, <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GetCharIndexByIndex_System_Int32_"></a>GetCharIndexByIndex\(int\)

Returns the index of the first char in the specified grapheme cluster.
If a grapheme cluster length is specified, return the char length.

```csharp
public int GetCharIndexByIndex(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The grapheme index.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of the first char in the specified grapheme cluster.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GetEnumerator"></a>GetEnumerator\(\)

Retrieves an object that can iterate through the individual graphemes in this instance.

```csharp
public GraphemeString.GraphemeEnumerator GetEnumerator()
```

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString).[GraphemeEnumerator](TsukuyoOka.Text.Unicode.GraphemeString.GraphemeEnumerator)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GetHashCode"></a>GetHashCode\(\)

Serves as the default hash function.

```csharp
public override int GetHashCode()
```

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

A hash code for the current object.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GetIndexByCharIndex_System_Int32_"></a>GetIndexByCharIndex\(int\)

Returns the index of the grapheme cluster containing the specified char.
If a char length is specified, return the grapheme cluster length.

```csharp
public int GetIndexByCharIndex(int charIndex)
```

#### Parameters

`charIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The char index.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of the grapheme cluster containing the specified char.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_IndexOf_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>IndexOf\(GraphemeString, StringComparison\)

Reports the zero-based grapheme index of the first occurrence of the specified <code class="paramref">value</code> in this string.

```csharp
public int IndexOf(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The search string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_IndexOf_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>IndexOf\(ReadOnlySpan<char\>, StringComparison\)

Reports the zero-based grapheme index of the first occurrence of the specified <code class="paramref">value</code> in this string.

```csharp
public int IndexOf(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The search string span.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_IsWhiteSpace"></a>IsWhiteSpace\(\)

Indicates whether this instance contains only whitespace characters.

```csharp
public bool IsWhiteSpace()
```

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this instance is empty or contains only whitespace characters; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_LastCharIndexOf_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>LastCharIndexOf\(GraphemeString, StringComparison\)

Reports the zero-based character index of the last occurrence of the specified <code class="paramref">value</code> in this string.

```csharp
public int LastCharIndexOf(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The search string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_LastCharIndexOf_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>LastCharIndexOf\(ReadOnlySpan<char\>, StringComparison\)

Reports the zero-based character index of the last occurrence of the specified <code class="paramref">value</code> in this string.

```csharp
public int LastCharIndexOf(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The search string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_LastIndexOf_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>LastIndexOf\(GraphemeString, StringComparison\)

Reports the zero-based grapheme index of the last occurrence of the specified <code class="paramref">value</code> in this string.

```csharp
public int LastIndexOf(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The search string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_LastIndexOf_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>LastIndexOf\(ReadOnlySpan<char\>, StringComparison\)

Reports the zero-based grapheme index of the last occurrence of the specified <code class="paramref">value</code> in this string.

```csharp
public int LastIndexOf(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The search string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values to specify the rules for this search.

#### Returns

[int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of <code class="paramref">value</code> if that string is found, or -1 if it is not. If
<code class="paramref">value</code> is empty, the return value is 0.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Replace_System_ReadOnlySpan_System_Char__System_ReadOnlySpan_System_Char__System_StringComparison_"></a>Replace\(ReadOnlySpan<char\>, ReadOnlySpan<char\>, StringComparison\)

Returns a new string with all occurrences of <code class="paramref">oldValue</code> in this string replaced by
<code class="paramref">newValue</code>.

```csharp
public GraphemeString Replace(ReadOnlySpan<char> oldValue, ReadOnlySpan<char> newValue, StringComparison stringComparison)
```

#### Parameters

`oldValue` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The value to be replaced

`newValue` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The value to replace all occurrences of <code class="paramref">oldValue</code>

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how <code class="paramref">oldValue</code> is
compared to this instance.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

A new string in which all occurrences of <code class="paramref">oldValue</code> in this string are replaced by
<code class="paramref">newValue</code>.
If <code class="paramref">oldValue</code> is not found in the current instance, the method returns the current instance as is.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Split_System_ReadOnlySpan_System_Char__System_StringComparison_System_StringSplitOptions_"></a>Split\(ReadOnlySpan<char\>, StringComparison, StringSplitOptions\)

Splits this string by the specified <code class="paramref">separator</code> and returns an array of the substrings.

```csharp
public GraphemeString[] Split(ReadOnlySpan<char> separator, StringComparison stringComparison, StringSplitOptions stringSplitOptions = StringSplitOptions.None)
```

#### Parameters

`separator` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

Separator string to split this string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how <code class="paramref">separator</code> is
compared to this instance.

`stringSplitOptions` [StringSplitOptions](https://learn.microsoft.com/dotnet/api/system.stringsplitoptions)

A bitwise combination of the enumeration values specifying whether to trim whitespace
in substrings and to exclude empty substrings.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)\[\]

An array of substrings from this instance, delimited by the <code class="paramref">separator</code>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Split_System_ReadOnlySpan_System_Char__System_StringComparison_System_Int32_System_StringSplitOptions_"></a>Split\(ReadOnlySpan<char\>, StringComparison, int, StringSplitOptions\)

Splits this string by the specified <code class="paramref">separator</code> and returns an array of the substrings.

```csharp
public GraphemeString[] Split(ReadOnlySpan<char> separator, StringComparison stringComparison, int count, StringSplitOptions stringSplitOptions = StringSplitOptions.None)
```

#### Parameters

`separator` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

Separator string to split this string.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how <code class="paramref">separator</code> is
compared to this instance.

`count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The maximum number of elements expected in the array. Any <code class="paramref">separator</code> exceeding
this number will not be delimited, even if it exists.

`stringSplitOptions` [StringSplitOptions](https://learn.microsoft.com/dotnet/api/system.stringsplitoptions)

A bitwise combination of the enumeration values specifying whether to trim whitespace
in substrings and to exclude empty substrings.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)\[\]

An array of substrings from this instance, delimited by the <code class="paramref">separator</code> into at most
<code class="paramref">count</code>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_StartsWith_TsukuyoOka_Text_Unicode_GraphemeString_System_StringComparison_"></a>StartsWith\(GraphemeString, StringComparison\)

Determines if this string starts with the specified <code class="paramref">value</code>.

```csharp
public bool StartsWith(GraphemeString value, StringComparison stringComparison)
```

#### Parameters

`value` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string to compare.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this string starts with the specified <code class="paramref">value</code>; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_StartsWith_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>StartsWith\(ReadOnlySpan<char\>, StringComparison\)

Determines if this string starts with the specified <code class="paramref">value</code>.

```csharp
public bool StartsWith(ReadOnlySpan<char> value, StringComparison stringComparison)
```

#### Parameters

`value` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

The string to compare.

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how two values are compared.

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if this string starts with the specified <code class="paramref">value</code>; otherwise,
<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_ToString"></a>ToString\(\)

Returns a string that represents the current object.

```csharp
public override string ToString()
```

#### Returns

[string](https://learn.microsoft.com/dotnet/api/system.string)

A string that represents the current object.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Trim"></a>Trim\(\)

Removes all leading and trailing whitespace graphemes from this string.

```csharp
public GraphemeString Trim()
```

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string that remains after all whitespace graphemes are removed from the start and end of this string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_Trim_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>Trim\(ReadOnlySpan<char\>, StringComparison\)

Removes all leading and trailing specified graphemes from this string.

```csharp
public GraphemeString Trim(ReadOnlySpan<char> trimGraphemes, StringComparison stringComparison)
```

#### Parameters

`trimGraphemes` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

Graphemes to remove

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how <code class="paramref">trimGraphemes</code> is
compared to this instance.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string that remains after all specified graphemes are removed from the start and end of this string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TrimEnd"></a>TrimEnd\(\)

Removes all trailing whitespace graphemes from this string.

```csharp
public GraphemeString TrimEnd()
```

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string that remains after all whitespace graphemes are removed from the end of this string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TrimEnd_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>TrimEnd\(ReadOnlySpan<char\>, StringComparison\)

Removes all trailing specified graphemes from this string.

```csharp
public GraphemeString TrimEnd(ReadOnlySpan<char> trimGraphemes, StringComparison stringComparison)
```

#### Parameters

`trimGraphemes` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

Graphemes to remove

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how <code class="paramref">trimGraphemes</code> is
compared to this instance.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string that remains after all specified graphemes are removed from the start and end of this string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TrimStart"></a>TrimStart\(\)

Removes all leading whitespace graphemes from this string.

```csharp
public GraphemeString TrimStart()
```

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string that remains after all whitespace graphemes are removed from the start of this string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TrimStart_System_ReadOnlySpan_System_Char__System_StringComparison_"></a>TrimStart\(ReadOnlySpan<char\>, StringComparison\)

Removes all leading specified graphemes from this string.

```csharp
public GraphemeString TrimStart(ReadOnlySpan<char> trimGraphemes, StringComparison stringComparison)
```

#### Parameters

`trimGraphemes` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

Graphemes to remove

`stringComparison` [StringComparison](https://learn.microsoft.com/dotnet/api/system.stringcomparison)

One of the enumeration values that determines how <code class="paramref">trimGraphemes</code> is
compared to this instance.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

The string that remains after all specified graphemes are removed from the start and end of this string.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TruncateByByteLength_System_Text_Encoding_System_Int32_"></a>TruncateByByteLength\(Encoding, int\)

Truncates this string to fit the specified byte length in the specified encoding without breaking grapheme cluster
boundaries.

```csharp
public GraphemeString TruncateByByteLength(Encoding encoding, int maxByteLength)
```

#### Parameters

`encoding` [Encoding](https://learn.microsoft.com/dotnet/api/system.text.encoding)

The encoding used to calculate the byte length.

`maxByteLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum byte length.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

A string truncated to fit a specified byte length in the specified encoding without breaking grapheme cluster
boundaries.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TruncateByCharLength_System_Int32_"></a>TruncateByCharLength\(int\)

Truncates this string to fit the specified char length without breaking grapheme cluster boundaries.

```csharp
public GraphemeString TruncateByCharLength(int maxCharLength)
```

#### Parameters

`maxCharLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum char length.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

A string truncated to fit a specified char length without breaking grapheme cluster boundaries.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TruncateByCodePointLength_System_Int32_"></a>TruncateByCodePointLength\(int\)

Truncates this string to fit the specified code point length without breaking grapheme cluster boundaries.

```csharp
public GraphemeString TruncateByCodePointLength(int maxCodePointLength)
```

#### Parameters

`maxCodePointLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum code point length.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

A string truncated to fit a specified code point length without breaking grapheme cluster boundaries.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_TruncateByGraphemeLength_System_Int32_"></a>TruncateByGraphemeLength\(int\)

Truncates this string to fit within the specified grapheme cluster length.

```csharp
public GraphemeString TruncateByGraphemeLength(int maxGraphemeLength)
```

#### Parameters

`maxGraphemeLength` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Maximum grapheme cluster length.

#### Returns

[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)

A string truncated to fit a specified grapheme cluster length.

## Operators

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_Equality_TsukuyoOka_Text_Unicode_GraphemeString_TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator ==\(GraphemeString?, GraphemeString?\)

Determines if two values are the same using ordinal (binary) sort rules.

```csharp
public static bool operator ==(GraphemeString? left, GraphemeString? right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_Equality_TsukuyoOka_Text_Unicode_GraphemeString_System_ReadOnlySpan_System_Char__"></a>operator ==\(GraphemeString?, ReadOnlySpan<char\>\)

Determines if two values are the same using ordinal (binary) sort rules.

```csharp
public static bool operator ==(GraphemeString? left, ReadOnlySpan<char> right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_Equality_System_ReadOnlySpan_System_Char__TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator ==\(ReadOnlySpan<char\>, GraphemeString?\)

Determines if two values are the same using ordinal (binary) sort rules.

```csharp
public static bool operator ==(ReadOnlySpan<char> left, GraphemeString? right)
```

#### Parameters

`left` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_GreaterThan_TsukuyoOka_Text_Unicode_GraphemeString_TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator \>\(GraphemeString?, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator >(GraphemeString? left, GraphemeString? right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_GreaterThan_TsukuyoOka_Text_Unicode_GraphemeString_System_ReadOnlySpan_System_Char__"></a>operator \>\(GraphemeString?, ReadOnlySpan<char\>\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator >(GraphemeString? left, ReadOnlySpan<char> right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_GreaterThan_System_ReadOnlySpan_System_Char__TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator \>\(ReadOnlySpan<char\>, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator >(ReadOnlySpan<char> left, GraphemeString? right)
```

#### Parameters

`left` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_GreaterThanOrEqual_TsukuyoOka_Text_Unicode_GraphemeString_TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator \>=\(GraphemeString?, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator >=(GraphemeString? left, GraphemeString? right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_GreaterThanOrEqual_TsukuyoOka_Text_Unicode_GraphemeString_System_ReadOnlySpan_System_Char__"></a>operator \>=\(GraphemeString?, ReadOnlySpan<char\>\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator >=(GraphemeString? left, ReadOnlySpan<char> right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_GreaterThanOrEqual_System_ReadOnlySpan_System_Char__TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator \>=\(ReadOnlySpan<char\>, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator >=(ReadOnlySpan<char> left, GraphemeString? right)
```

#### Parameters

`left` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_Inequality_TsukuyoOka_Text_Unicode_GraphemeString_TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator \!=\(GraphemeString?, GraphemeString?\)

Determines if two values are not the same using ordinal (binary) sort rules.

```csharp
public static bool operator !=(GraphemeString? left, GraphemeString? right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_Inequality_TsukuyoOka_Text_Unicode_GraphemeString_System_ReadOnlySpan_System_Char__"></a>operator \!=\(GraphemeString?, ReadOnlySpan<char\>\)

Determines if two values are not the same using ordinal (binary) sort rules.

```csharp
public static bool operator !=(GraphemeString? left, ReadOnlySpan<char> right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_Inequality_System_ReadOnlySpan_System_Char__TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator \!=\(ReadOnlySpan<char\>, GraphemeString?\)

Determines if two values are not the same using ordinal (binary) sort rules.

```csharp
public static bool operator !=(ReadOnlySpan<char> left, GraphemeString? right)
```

#### Parameters

`left` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_LessThan_TsukuyoOka_Text_Unicode_GraphemeString_TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator <\(GraphemeString?, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator <(GraphemeString? left, GraphemeString? right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_LessThan_TsukuyoOka_Text_Unicode_GraphemeString_System_ReadOnlySpan_System_Char__"></a>operator <\(GraphemeString?, ReadOnlySpan<char\>\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator <(GraphemeString? left, ReadOnlySpan<char> right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_LessThan_System_ReadOnlySpan_System_Char__TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator <\(ReadOnlySpan<char\>, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator <(ReadOnlySpan<char> left, GraphemeString? right)
```

#### Parameters

`left` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_LessThanOrEqual_TsukuyoOka_Text_Unicode_GraphemeString_TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator <=\(GraphemeString?, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator <=(GraphemeString? left, GraphemeString? right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_LessThanOrEqual_TsukuyoOka_Text_Unicode_GraphemeString_System_ReadOnlySpan_System_Char__"></a>operator <=\(GraphemeString?, ReadOnlySpan<char\>\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator <=(GraphemeString? left, ReadOnlySpan<char> right)
```

#### Parameters

`left` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

`right` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_op_LessThanOrEqual_System_ReadOnlySpan_System_Char__TsukuyoOka_Text_Unicode_GraphemeString_"></a>operator <=\(ReadOnlySpan<char\>, GraphemeString?\)

Compares two values using ordinal (binary) sort rules.

```csharp
public static bool operator <=(ReadOnlySpan<char> left, GraphemeString? right)
```

#### Parameters

`left` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

`right` [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString)?

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

