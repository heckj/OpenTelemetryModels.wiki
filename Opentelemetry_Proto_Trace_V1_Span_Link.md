# Opentelemetry\_Proto\_Trace\_V1\_Span.Link

A pointer from the current span to another span in the same trace or in a
different trace. For example, this can be used in batching operations,
where a single batch handler processes multiple requests from different
traces or when the handler receives a request from a different project.

``` swift
public struct Link
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `traceID`

A unique identifier of a trace that this linked span is part of. The ID is a
16-byte array.

``` swift
var traceID: Data = SwiftProtobuf.Internal.emptyData
```

### `spanID`

A unique identifier for the linked span. The ID is an 8-byte array.

``` swift
var spanID: Data = SwiftProtobuf.Internal.emptyData
```

### `traceState`

The trace\_state associated with the link.

``` swift
var traceState: String
```

### `attributes`

attributes is a collection of attribute key/value pairs on the link.

``` swift
var attributes: [Opentelemetry_Proto_Common_V1_AttributeKeyValue] = []
```

### `droppedAttributesCount`

dropped\_attributes\_count is the number of dropped attributes. If the value is 0,
then no attributes were dropped.

``` swift
var droppedAttributesCount: UInt32 = 0
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = Opentelemetry_Proto_Trace_V1_Span.protoMessageName + ".Link"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "trace_id"),
    2: .standard(proto: "span_id"),
    3: .standard(proto: "trace_state"),
    4: .same(proto: "attributes"),
    5: .standard(proto: "dropped_attributes_count"),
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_Span.Link, rhs: Opentelemetry_Proto_Trace_V1_Span.Link) -> Bool
```
