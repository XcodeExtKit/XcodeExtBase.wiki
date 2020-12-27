# AccessMod

``` swift
public enum AccessMod
```

## Inheritance

`Str`, `StrEnumT`

## Enumeration Cases

### `_private`

``` swift
case _private
```

### `_fileprivate`

``` swift
case _fileprivate
```

### `_public`

``` swift
case _public
```

### `_internal`

``` swift
case _internal
```

### `_open`

``` swift
case _open
```

## Methods

### `extractMod(_:)`

returns a String without prepended AccessMod (if it's present)
and the mod which was found

``` swift
static func extractMod(_ line: Str) -> (Str, AccessMod)?
```
