# Arg

"cat:​ Cat"

``` swift
public struct Arg: SwiftT
```

## Inheritance

`SwiftT`

## Initializers

### `init(name:_:)`

str:​ Str?

``` swift
init(name: Str, _ type: TypeName)
```

### `init(name:type:optional:_static:)`

str:​ Str?

``` swift
init(name: Str, type: Str, optional: Bool = false, _static: Bool = false)
```

## Properties

### `name`

"cat:​ Cat" - cat

``` swift
var name: Str
```

### `type`

"cat:​ Cat" - Cat

``` swift
var type: TypeName
```

### `optional`

``` swift
var optional: Bool
```

### `typeStr`

``` swift
var typeStr: Str
```

### `argStr`

"cat:​ Cat"

``` swift
var argStr: Str
```

### `selfInitStr`

"cat = Cat"

``` swift
var selfInitStr: Str
```

## Methods

### `protocolStr(withSetter:usesTabs:tabIndent:)`

used by protocol - to add "var property name:​ Type {get set}"

``` swift
func protocolStr(withSetter: Bool = false, usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```
