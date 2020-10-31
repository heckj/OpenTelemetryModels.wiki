# Opentelemetry\_Proto\_Resource\_V1\_Resource

Resource information.

``` swift
public struct Opentelemetry_Proto_Resource_V1_Resource
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `attributes`

Set of labels that describe the resource.

``` swift
var attributes: [Opentelemetry_Proto_Common_V1_AttributeKeyValue] = []
```

### `droppedAttributesCount`

dropped\_attributes\_count is the number of dropped attributes. If the value is 0, then
no attributes were dropped.

``` swift
var droppedAttributesCount: UInt32 = 0
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".Resource"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "attributes"),
    2: .standard(proto: "dropped_attributes_count"),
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
public static func ==(lhs: Opentelemetry_Proto_Resource_V1_Resource, rhs: Opentelemetry_Proto_Resource_V1_Resource) -> Bool
```
