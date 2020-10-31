# Opentelemetry\_Proto\_Metrics\_V1\_DoubleDataPoint

DoubleDataPoint is a single data point in a timeseries that describes the time-varying
value of a double metric.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_DoubleDataPoint
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `labels`

The set of labels that uniquely identify this timeseries.

``` swift
var labels: [Opentelemetry_Proto_Common_V1_StringKeyValue] = []
```

### `startTimeUnixNano`

start\_time\_unix\_nano is the time when the cumulative value was reset to zero.
This is used for Counter type only. For Gauge the value is not specified and
defaults to 0.

``` swift
var startTimeUnixNano: UInt64 = 0
```

The cumulative value is over the time interval (start\_time\_unix\_nano, time\_unix\_nano\].
Value is UNIX Epoch time in nanoseconds since 00:00:00 UTC on 1 January 1970.

Value of 0 indicates that the timestamp is unspecified. In that case the timestamp
may be decided by the backend.

### `timeUnixNano`

time\_unix\_nano is the moment when this value was recorded.
Value is UNIX Epoch time in nanoseconds since 00:​00:​00 UTC on 1 January 1970.

``` swift
var timeUnixNano: UInt64 = 0
```

### `value`

value itself.

``` swift
var value: Double = 0
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".DoubleDataPoint"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "labels"),
    2: .standard(proto: "start_time_unix_nano"),
    3: .standard(proto: "time_unix_nano"),
    4: .same(proto: "value"),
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_DoubleDataPoint, rhs: Opentelemetry_Proto_Metrics_V1_DoubleDataPoint) -> Bool
```
