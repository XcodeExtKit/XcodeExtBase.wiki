# XCBufferP

``` swift
public protocol XCBufferP
```

## Requirements

### insert(\_:​after:​)

``` swift
@discardableResult func insert(_ str: Str, after index: Int) -> Bool
```

### insertAfterSelection(\_:​)

``` swift
@discardableResult func insertAfterSelection(_ str: Str) -> Bool
```

### addAtTheBottom(\_:​)

insert text at the very bottom

``` swift
func addAtTheBottom(_ str: Str)
```

### removeSelectedLines()

``` swift
@discardableResult func removeSelectedLines() -> Bool
```

### replaceSelectedLines(with:​)

``` swift
@discardableResult func replaceSelectedLines(with str: Str) -> Bool
```

### selectLines(startIndex:​endIndex:​)

``` swift
@discardableResult func selectLines(startIndex: Int, endIndex: Int) -> Bool
```

### selectedLineIndexes

returns selected line indexes, if any

``` swift
var selectedLineIndexes: Set<Int>?
```

### lastSelectedLineIdx

returns last selected line indexe, if any is selected

``` swift
var lastSelectedLineIdx: Int?
```

### selectedLines

returns selected lines (if any), trimmed from newLine, in line order

``` swift
var selectedLines: [Str]?
```

### selectedRange

``` swift
var selectedRange: NSRange?
```

### selectedXCRange

``` swift
var selectedXCRange: XCRangeP?
```

### select(\_:​)

``` swift
@discardableResult func select(_ rng: XCRangeP) -> Bool
```

### hasSelection

``` swift
var hasSelection: Bool
```

### \_lines

``` swift
var _lines: [Str]
```

### lines(in:​)

``` swift
func lines(in rng: NSRange) -> [Str]
```

### finalText

The complete buffer's string representation, as a convenience. Changes to `lines` are immediately reflected in this property, and vice versa

``` swift
var finalText: Str
```
