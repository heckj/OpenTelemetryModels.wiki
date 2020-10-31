# Opentelemetry\_Proto\_Common\_V1\_AttributeKeyValue.ValueType

ValueType is the enumeration of possible types that value can have.

``` swift
public enum ValueType
```

## Inheritance

`CaseIterable`, `SwiftProtobuf.Enum`, `SwiftProtobuf._ProtoNameProviding`

## Nested Type Aliases

### `RawValue`

``` swift
public typealias RawValue = Int
```

## Initializers

### `init()`

``` swift
public init()
```

### `init?(rawValue:)`

``` swift
public init?(rawValue: Int)
```

## Enumeration Cases

### `string`

``` swift
case string
```

### `int`

``` swift
case int
```

### `double`

``` swift
case double
```

### `bool`

``` swift
case bool
```

### `UNRECOGNIZED`

``` swift
case UNRECOGNIZED(: Int)
```

## Properties

### `rawValue`

``` swift
var rawValue: Int
```

### `allCases`

<dl>
<dt><code>swift(>=4.2)</code></dt>
<dd>

``` swift
var allCases: [Opentelemetry_Proto_Common_V1_AttributeKeyValue.ValueType] = [
    .string,
    .int,
    .double,
    .bool,
  ]
```

</dd>
</dl>

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    0: .same(proto: "STRING"),
    1: .same(proto: "INT"),
    2: .same(proto: "DOUBLE"),
    3: .same(proto: "BOOL"),
  ]
```
