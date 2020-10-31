# Opentelemetry\_Proto\_Metrics\_V1\_SummaryDataPoint

SummaryDataPoint is a single data point in a timeseries that describes the time-varying
values of a Summary metric.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_SummaryDataPoint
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

### `count`

The total number of recorded values since start\_time. Optional since
some systems don't expose this.

``` swift
var count: UInt64 = 0
```

### `sum`

The total sum of recorded values since start\_time. Optional since some
systems don't expose this. If count is zero then this field must be zero.

``` swift
var sum: Double = 0
```

### `percentileValues`

A list of values at different percentiles of the distribution calculated
from the current snapshot. The percentiles must be strictly increasing.

``` swift
var percentileValues: [Opentelemetry_Proto_Metrics_V1_SummaryDataPoint.ValueAtPercentile] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".SummaryDataPoint"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "labels"),
    2: .standard(proto: "start_time_unix_nano"),
    3: .standard(proto: "time_unix_nano"),
    4: .same(proto: "count"),
    5: .same(proto: "sum"),
    6: .standard(proto: "percentile_values"),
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_SummaryDataPoint, rhs: Opentelemetry_Proto_Metrics_V1_SummaryDataPoint) -> Bool
```
