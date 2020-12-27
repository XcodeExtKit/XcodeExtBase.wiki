# Property

(public) var cat:​ Cat

``` swift
public struct Property: SwiftT, CanBeStaticP, HasAccessModP
```

## Inheritance

[`HasAccessModP`](/HasAccessModP), [`CanBeStaticP`](/CanBeStaticP), `SwiftT`

## Initializers

### `init(_:_:_static:_:)`

``` swift
init(_ arg: Arg, _ varType: VarType, _static: Bool = false, _ access: AccessMod? = nil)
```

### `init(name:type:_:optional:_static:_:)`

public static var str:​ Str?

``` swift
init(name: Str, type: Str, _ varType: VarType, optional: Bool = false, _static: Bool = false, _ access: AccessMod? = nil)
```

## Properties

### `arg`

``` swift
var arg: Arg
```

### `access`

``` swift
var access: AccessMod?
```

### `varType`

if false it's computed

``` swift
var varType: VarType
```

### `_static`

``` swift
var _static: Bool
```

### `str`

(public) var cat:​ Cat

``` swift
var str: Str
```

## Methods

### `computedStr(getterStatements:setterStatements:)`

produces computed property with format
{ get {...} \\n set {...} }

``` swift
func computedStr(getterStatements: [Str], setterStatements: [Str]) -> Str?
```
