# FuncDecl

func print(\_ str1:​ Str?, \_ str2:​ Str?) -\> Str? { ... }

``` swift
public struct FuncDecl: SwiftP, CanBeStaticP
```

## Inheritance

[`CanBeStaticP`](/CanBeStaticP), [`SwiftP`](/SwiftP)

## Initializers

### `init(_:_:)`

``` swift
init(_ interface: FuncInterface, _ statements: [Str] = [])
```

### `init(name:statements:args:returnType:_static:_:)`

``` swift
init(name: Str, statements: [Str], args: [FuncArg] = [], returnType: TypeName? = nil, _static: Bool = false, _ access: AccessMod? = nil)
```

## Properties

### `interface`

``` swift
var interface: FuncInterface
```

### `statements`

body

``` swift
var statements: [Str]
```

### `_static`

``` swift
var _static: Bool
```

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

## Methods

### `str(usesTabs:tabIndent:)`

func print(\_ str1:​ Str?, \_ str2:​ Str?) -\> Str? { ... }

``` swift
func str(usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```
