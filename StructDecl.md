# StructDecl

Any type decl, except protocol
(public) struct Cat { var name:​ Str}

``` swift
public struct StructDecl: TypeDeclP
```

## Inheritance

[`TypeDeclP`](/TypeDeclP)

## Initializers

### `init(name:props:funcs:inits:exts:_:)`

``` swift
init(name: Str, props: [Property] = [], funcs: [FuncDecl] = [], inits: [InitDecl] = [], exts: [ExtDecl] = [], _ access: AccessMod? = nil)
```

## Properties

### `name`

type name

``` swift
var name: Str
```

### `props`

``` swift
var props: [Property]
```

### `funcs`

``` swift
var funcs: [FuncDecl]
```

### `inits`

``` swift
var inits: [InitDecl]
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

(public) struct Cat { var name:​ Str}

``` swift
func str(usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```
