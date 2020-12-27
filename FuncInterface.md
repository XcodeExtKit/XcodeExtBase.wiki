# FuncInterface

func print(\_ str1:​ Str?, \_ str2:​ Str?) -\> Str?

``` swift
public struct FuncInterface: SwiftP, CanBeStaticP
```

## Inheritance

[`CanBeStaticP`](/CanBeStaticP), [`SwiftP`](/SwiftP)

## Initializers

### `init(name:args:returnType:_static:_:)`

``` swift
init(name: Str, args: [FuncArg] = [], returnType: TypeName? = nil, _static: Bool = false, _ access: AccessMod? = nil)
```

## Properties

### `name`

``` swift
var name: Str
```

### `args`

``` swift
var args: [FuncArg]
```

### `returnType`

``` swift
var returnType: TypeName?
```

### `access`

``` swift
var access: AccessMod?
```

### `_static`

``` swift
var _static: Bool
```

### `str`

func print(\_ str1:​ Str?, \_ str2:​ Str?) -\> Str?

``` swift
var str: Str
```
