# Struct GraphemeString.GraphemeEnumerator

Namespace: [TsukuyoOka.Text.Unicode](TsukuyoOka.Text.Unicode)  
Assembly: GraphemeString.dll

Supports iterating over a [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString) object and reading its individual graphemes.

```csharp
public struct GraphemeString.GraphemeEnumerator
```

###### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Properties

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GraphemeEnumerator_Current"></a>Current

Gets the currently referenced grapheme in the [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString) enumerated by this
[GraphemeEnumerator](TsukuyoOka.Text.Unicode.GraphemeString.GraphemeEnumerator) object.

```csharp
public readonly ReadOnlySpan<char> Current { get; }
```

#### Property Value

[ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[char](https://learn.microsoft.com/dotnet/api/system.char)\>

## Methods

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GraphemeEnumerator_MoveNext"></a>MoveNext\(\)

Increments the internal index of the current [GraphemeEnumerator](TsukuyoOka.Text.Unicode.GraphemeString.GraphemeEnumerator) object to the next grapheme of the
enumerated [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString).

```csharp
public bool MoveNext()
```

#### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the index is successfully incremented and within the enumerated
[GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString); otherwise, <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

### <a id="TsukuyoOka_Text_Unicode_GraphemeString_GraphemeEnumerator_Reset"></a>Reset\(\)

Initializes the index to a position logically before the first grapheme of the enumerated [GraphemeString](TsukuyoOka.Text.Unicode.GraphemeString).

```csharp
public void Reset()
```

