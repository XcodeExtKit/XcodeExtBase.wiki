# Comment

``` swift
public struct Comment: SwiftT, HasDescrP
```

## Inheritance

`HasDescrP`, `SwiftT`

## Initializers

### `init(_:_:)`

``` swift
init(_ lines: [Str], _ style: Style)
```

### `init(_:_:)`

``` swift
init(_ line: Str, _ style: Style)
```

## Properties

### `lines`

without newlines

``` swift
var lines: [Str]
```

### `style`

``` swift
var style: Style
```

### `descr`

``` swift
var descr: Str
```

## Methods

### `str(usesTabs:tabIndent:)`

can make 3 types of comments - //, /// and /\*\* \*/
returns indented lines

``` swift
func str(usesTabs: Bool = false, tabIndent: Int = 4) -> Str?
```
