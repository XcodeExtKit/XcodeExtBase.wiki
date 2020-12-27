# CaseList

enum case list, can have diff formats
case cat, dog, etc or each case on diff line, or several lines with groups of cases

``` swift
public struct CaseList: SwiftT
```

## Inheritance

`SwiftT`

## Initializers

### `init(_:numLines:)`

numLines - use Int.max to put each case on diff line

``` swift
init(_ cases: [CaseObj], numLines: Int)
```

## Properties

### `cases`

each case can have format "case .cat(Animal)"

``` swift
var cases: [CaseObj]
```

### `numLines`

use Int.max to put each case on diff line

``` swift
var numLines: Int
```

### `str`

``` swift
var str: Str
```

## Methods

### `oneLine(_:)`

``` swift
static func oneLine(_ cases: [CaseObj]) -> CaseList
```

### `maxLines(_:)`

``` swift
static func maxLines(_ cases: [CaseObj]) -> CaseList
```

### `oneLine(_:)`

``` swift
static func oneLine(_ cases: [Str]) -> CaseList
```

### `maxLines(_:)`

``` swift
static func maxLines(_ cases: [Str]) -> CaseList
```

### `makeLine(with:)`

case cat, dog, etc

``` swift
func makeLine(with cases: [CaseObj]) -> Str
```
