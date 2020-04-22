# Opentelemetry\_Proto\_Metrics\_V1\_SummaryDataPoint.ValueAtPercentile

Represents the value at a given percentile of a distribution.

``` swift
public struct ValueAtPercentile
```

To record Min and Max values following conventions are used:

See the following issue for more context:
https://github.com/open-telemetry/opentelemetry-proto/issues/125

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `percentile`

The percentile of a distribution. Must be in the interval
\[0.0, 100.0\].

``` swift
var percentile: Double
```

### `value`

The value at the given percentile of a distribution.

``` swift
var value: Double
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_SummaryDataPoint.ValueAtPercentile, rhs: Opentelemetry_Proto_Metrics_V1_SummaryDataPoint.ValueAtPercentile) -> Bool
```
