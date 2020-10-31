# Opentelemetry\_Proto\_Metrics\_V1\_HistogramDataPoint

HistogramDataPoint is a single data point in a timeseries that describes the time-varying
values of a Histogram. A Histogram contains summary statistics for a population of values,
it may optionally contain the distribution of those values across a set of buckets.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_HistogramDataPoint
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
Note: this field is always unspecified and ignored if MetricDescriptor.type==GAUGE\_HISTOGRAM.

### `timeUnixNano`

time\_unix\_nano is the moment when this value was recorded.
Value is UNIX Epoch time in nanoseconds since 00:​00:​00 UTC on 1 January 1970.

``` swift
var timeUnixNano: UInt64 = 0
```

### `count`

count is the number of values in the population. Must be non-negative. This value
must be equal to the sum of the "count" fields in buckets if a histogram is provided.

``` swift
var count: UInt64 = 0
```

### `sum`

sum of the values in the population. If count is zero then this field
must be zero. This value must be equal to the sum of the "sum" fields in buckets if
a histogram is provided.

``` swift
var sum: Double = 0
```

### `buckets`

buckets is an optional field contains the values of histogram for each bucket.

``` swift
var buckets: [Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket] = []
```

The sum of the values in the buckets "count" field must equal the value in the count field.

The number of elements in buckets array must be by one greater than the
number of elements in bucket\_bounds array.

Note: if HistogramDataPoint.bucket\_options defines bucket bounds then this field
must also be present and number of elements in this field must be equal to the
number of buckets defined by bucket\_options.

### `explicitBounds`

explicit\_bounds specifies buckets with explicitly defined bounds for values.
The bucket boundaries are described by "bounds" field.

``` swift
var explicitBounds: [Double] = []
```

This defines size(bounds) + 1 (= N) buckets. The boundaries for bucket
at index i are:

\[0, bounds\[i\]) for i == 0
\[bounds\[i-1\], bounds\[i\]) for 0 \< i \< N-1
\[bounds\[i\], +infinity) for i == N-1
The values in bounds array must be strictly increasing and \> 0.

Note: only \[a, b) intervals are currently supported for each bucket. If we decides
to also support (a, b\] intervals we should add support for these by defining a boolean
value which decides what type of intervals to use.

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".HistogramDataPoint"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "labels"),
    2: .standard(proto: "start_time_unix_nano"),
    3: .standard(proto: "time_unix_nano"),
    4: .same(proto: "count"),
    5: .same(proto: "sum"),
    6: .same(proto: "buckets"),
    7: .standard(proto: "explicit_bounds"),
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint, rhs: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint) -> Bool
```
