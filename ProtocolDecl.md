# ProtocolDecl

(public) protocol CatP { var name:​ Str {get set} funcs inits } + extensions

``` swift
public struct ProtocolDecl: AnyTypeDeclP
```

## Inheritance

[`AnyTypeDeclP`](/AnyTypeDeclP)

## Initializers

### `init(name:properties:funcInterfaces:initInterfaces:exts:_:)`

``` swift
init(name: Str, properties: [Arg] = [], funcInterfaces: [FuncInterface] = [], initInterfaces: [InitInterface] = [], exts: [ExtDecl] = [], _ access: AccessMod? = nil)
```

## Properties

### `name`

type name

``` swift
var name: Str
```

### `properties`

by default only getter is required "{get}"

``` swift
var properties: [Arg]
```

### `funcInterfaces`

``` swift
var funcInterfaces: [FuncInterface]
```

### `initInterfaces`

``` swift
var initInterfaces: [InitInterface]
```

### `access`

``` swift
var access: AccessMod?
```

### `exts`

``` swift
var exts: [ExtDecl]
```

## Methods

### `str(usesTabs:tabIndent:)`

Makes full protocol declaration
(public) protocol CatP
properties, format:​ { var name:​ Str {get set} }
funcs, inits, extensions

``` swift
func str(usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```

### `initInterfaceStr(_:usesTabs:tabIndent:)`

makes a list of protocol initializer declarations with , separated by 2 newlines and prefixed with indent
only to use in protocols

``` swift
func initInterfaceStr(_ interfaces: [InitInterface], usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```

### `funcInterfaceStr(_:usesTabs:tabIndent:)`

makes a list of protocol function declarations with , separated by 2 newlines and prefixed with indent
only to use in protocols

``` swift
func funcInterfaceStr(_ interfaces: [FuncInterface], usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```

### `propertyStr(_:withSetters:usesTabs:tabIndent:)`

makes a list of protocol property declarations with { get (set) }
separated by 2 newlines and prefixed with indent
used by protocol - to add "var property name:​ Type {get set}"

``` swift
func propertyStr(_ properties: [Arg], withSetters: Bool = false, usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```
