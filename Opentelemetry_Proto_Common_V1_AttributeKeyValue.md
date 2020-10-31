# Opentelemetry\_Proto\_Common\_V1\_AttributeKeyValue

AttributeKeyValue is a key-value pair that is used to store Span attributes, Link
attributes, etc.

``` swift
public struct Opentelemetry_Proto_Common_V1_AttributeKeyValue
```

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init(_:_:)`

``` swift
init(_ key: String, _ value: String)
```

### `init(_:_:)`

``` swift
init(_ key: String, _ value: Bool)
```

### `init(_:_:)`

``` swift
init(_ key: String, _ value: Double)
```

### `init(_:_:)`

``` swift
init(_ key: String, _ value: Int)
```

### `init()`

``` swift
public init()
```

## Properties

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `key`

key part of the key-value pair.

``` swift
var key: String
```

### `type`

type of the value.

``` swift
var type: Opentelemetry_Proto_Common_V1_AttributeKeyValue.ValueType = .string
```

### `stringValue`

``` swift
var stringValue: String
```

### `intValue`

``` swift
var intValue: Int64 = 0
```

### `doubleValue`

``` swift
var doubleValue: Double = 0
```

### `boolValue`

``` swift
var boolValue: Bool = false
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".AttributeKeyValue"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "key"),
    2: .same(proto: "type"),
    3: .standard(proto: "string_value"),
    4: .standard(proto: "int_value"),
    5: .standard(proto: "double_value"),
    6: .standard(proto: "bool_value"),
  ]
```

## Methods

### `decodeMessage(decoder:)`

``` swift
public mutating func decodeMessage<D: SwiftProtobuf.Decoder>(decoder: inout D) throws
```

### `traverse(visitor:)`

``` swift
public func traverse<V: SwiftProtobuf.Visitor>(visitor: inout V) throws
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Opentelemetry_Proto_Common_V1_AttributeKeyValue, rhs: Opentelemetry_Proto_Common_V1_AttributeKeyValue) -> Bool
```
