# CaseObj

enum case which can be repr-d in 3 ways:​ rawValue, nested value or just case
Supported formats:​ case cat, case cat = "", case .cat(Animal),

``` swift
public struct CaseObj: SwiftT
```

## Inheritance

`SwiftT`

## Initializers

### `init(name:rawValue:)`

if rawValue is nil - make case without rawvalue

``` swift
init(name: Str, rawValue: Str? = nil)
```

### `init(name:_:)`

``` swift
init(name: Str, _ nestedType: TypeName)
```

### `init(name:nestedType:optional:)`

``` swift
init(name: Str, nestedType: Str, optional: Bool = false)
```

## Properties

### `name`

case name

``` swift
var name: Str
```

### `rawValue`

``` swift
var rawValue: Str?
```

### `nestedType`

``` swift
var nestedType: TypeName?
```

### `hasRawValue`

``` swift
var hasRawValue: Bool
```

### `hasNestedType`

``` swift
var hasNestedType: Bool
```

### `switchStr`

case .cat(let a), .case .cat

``` swift
var switchStr: Str
```

### `typeDeclStr`

case cat(Cat), case cat

``` swift
var typeDeclStr: Str
```

### `str`

case cat(Cat), case cat

``` swift
var str: Str
```
