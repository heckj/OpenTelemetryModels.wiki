# Opentelemetry\_Proto\_Metrics\_V1\_ResourceMetrics

A collection of InstrumentationLibraryMetrics from a Resource.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_ResourceMetrics
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `resource`

The resource for the metrics in this message.
If this field is not set then no resource info is known.

``` swift
var resource: Opentelemetry_Proto_Resource_V1_Resource
```

### `hasResource`

Returns true if `resource` has been explicitly set.

``` swift
var hasResource: Bool
```

### `instrumentationLibraryMetrics`

A list of metrics that originate from a resource.

``` swift
var instrumentationLibraryMetrics: [Opentelemetry_Proto_Metrics_V1_InstrumentationLibraryMetrics] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".ResourceMetrics"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "resource"),
    2: .standard(proto: "instrumentation_library_metrics"),
  ]
```

## Methods

### `clearResource()`

Clears the value of `resource`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearResource()
```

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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_ResourceMetrics, rhs: Opentelemetry_Proto_Metrics_V1_ResourceMetrics) -> Bool
```
