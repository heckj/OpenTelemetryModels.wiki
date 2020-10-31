# Opentelemetry\_Proto\_Metrics\_V1\_InstrumentationLibraryMetrics

A collection of Metrics produced by an InstrumentationLibrary.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_InstrumentationLibraryMetrics
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `instrumentationLibrary`

The instrumentation library information for the metrics in this message.
If this field is not set then no library info is known.

``` swift
var instrumentationLibrary: Opentelemetry_Proto_Common_V1_InstrumentationLibrary
```

### `hasInstrumentationLibrary`

Returns true if `instrumentationLibrary` has been explicitly set.

``` swift
var hasInstrumentationLibrary: Bool
```

### `metrics`

A list of metrics that originate from an instrumentation library.

``` swift
var metrics: [Opentelemetry_Proto_Metrics_V1_Metric] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".InstrumentationLibraryMetrics"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "instrumentation_library"),
    2: .same(proto: "metrics"),
  ]
```

## Methods

### `clearInstrumentationLibrary()`

Clears the value of `instrumentationLibrary`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearInstrumentationLibrary()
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_InstrumentationLibraryMetrics, rhs: Opentelemetry_Proto_Metrics_V1_InstrumentationLibraryMetrics) -> Bool
```
