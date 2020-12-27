# XCInvocationP

``` swift
public protocol XCInvocationP
```

## Requirements

### lastSelectedLineIdx

``` swift
var lastSelectedLineIdx: Int?
```

### tabWidth

``` swift
var tabWidth: Int
```

### contentUTI

``` swift
var contentUTI: Str
```

### selectLines(startIndex:​endIndex:​)

selects lines in XCode

``` swift
@discardableResult func selectLines(startIndex: Int, endIndex: Int) -> Bool
```

### insert(\_:​after:​)

inserts string at given index in buffer
if it has linebreaks (newlines) - will immediately regenerate current buffer and create more lines

``` swift
@discardableResult func insert(_ str: Str, after index: Int) -> Bool
```
