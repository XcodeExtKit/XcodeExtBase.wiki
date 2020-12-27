# InitDecl

init?(\_ str1:​ Str?, \_ str2:​ Str?) {}

``` swift
public struct InitDecl: SwiftT
```

## Inheritance

`SwiftT`

## Initializers

### `init(_:statements:)`

``` swift
init(_ interface: InitInterface, statements: [Str] = [])
```

### `init(name:statements:args:optional:_:)`

``` swift
init(name: Str, statements: [Str], args: [FuncArg] = [], optional: Bool = false, _ access: AccessMod? = nil)
```

## Properties

### `interface`

``` swift
var interface: InitInterface
```

### `statements`

body

``` swift
var statements: [Str]
```

### `args`

``` swift
var args: [FuncArg]
```

### `optional`

``` swift
var optional: Bool
```

### `access`

``` swift
var access: AccessMod?
```

## Methods

### `str(tabIndent:usesTabs:)`

init?(\_ str1:​ Str?, \_ str2:​ Str?) { self.a = a }

``` swift
func str(tabIndent: Int, usesTabs: Bool) -> Str
```

### `makeInitBody(_:tabIndent:usesTabs:)`

"{ self.a = a \\n self.b = b \\n }"

``` swift
func makeInitBody(_ args: [Arg], tabIndent: Int, usesTabs: Bool) -> Str
```

### `makeInitBody(_:tabIndent:usesTabs:)`

``` swift
func makeInitBody(_ args: [FuncArg], tabIndent: Int, usesTabs: Bool) -> Str
```
