# SpanID

``` swift
public struct SpanID: Identifiable, Hashable, Comparable, CustomStringConvertible, CustomDebugStringConvertible
```

## Inheritance

`Comparable`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `Hashable`, `Identifiable`

## Initializers

### `init()`

``` swift
public init()
```

### `init?(from:)`

``` swift
public init?(from data: Data)
```

## Properties

### `DataSize`

``` swift
let DataSize
```

### `rng`

``` swift
var rng
```

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `id`

``` swift
let id: Data
```

## Methods

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: SpanID, rhs: SpanID) -> Bool
```

### `isValid()`

``` swift
public func isValid() -> Bool
```
