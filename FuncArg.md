# FuncArg

\_ str1:​ Str?

``` swift
public struct FuncArg: SwiftT
```

## Inheritance

`SwiftT`

## Initializers

### `init(_:hasDash:)`

``` swift
init(_ arg: Arg, hasDash: Bool = false)
```

### `init(name:_:hasDash:)`

``` swift
init(name: Str, _ type: TypeName, hasDash: Bool = false)
```

### `init(name:type:hasDash:optional:)`

``` swift
init(name: Str, type: Str, hasDash: Bool = false, optional: Bool = false)
```

## Properties

### `arg`

"cat:​ Cat"

``` swift
var arg: Arg
```

### `hasDash`

"\_ cat:​ Cat"

``` swift
var hasDash: Bool
```

### `name`

"cat:​ Cat?" - cat

``` swift
var name: Str
```

### `type`

"cat:​ Cat?" - Cat?

``` swift
var type: TypeName
```

### `typeStr`

"cat:​ Cat?" - Cat?

``` swift
var typeStr: Str
```

### `optional`

``` swift
var optional: Bool
```

### `argStr`

"\_ cat:​ Cat"

``` swift
var argStr: Str
```

### `selfInitStr`

"cat = Cat"

``` swift
var selfInitStr: Str
```
