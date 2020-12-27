# ExtDecl

Any type decl, except protocol
(public) struct Cat { var name:​ Str}

``` swift
public struct ExtDecl: ExtDeclP
```

## Inheritance

[`ExtDeclP`](/ExtDeclP)

## Initializers

### `init(name:props:funcs:inits:_:)`

``` swift
init(name: Str, props: [Property] = [], funcs: [FuncDecl] = [], inits: [InitDecl] = [], _ access: AccessMod? = nil)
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

## Methods

### `str(usesTabs:tabIndent:)`

(public) struct Cat { var name:​ Str}

``` swift
func str(usesTabs: Bool = false, tabIndent: Int = 4) -> Str
```
