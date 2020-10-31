# Opentelemetry\_Proto\_Metrics\_V1\_MetricDescriptor.TypeEnum

Type of the metric. It describes how the data is reported.

``` swift
public enum TypeEnum
```

A gauge is an instantaneous measurement of a value.

A counter/cumulative measurement is a value accumulated over a time
interval. In a time series, cumulative measurements should have the same
start time, increasing values, until an event resets the cumulative value
to zero and sets a new start time for the subsequent points.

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

### `unspecified`

Do not use this default value.

``` swift
case unspecified
```

### `gaugeInt64`

Integer gauge. The value can go both up and down over time.
Corresponding values are stored in Int64DataPoint.

``` swift
case gaugeInt64
```

### `gaugeDouble`

Floating point gauge. The value can go both up and down over time.
Corresponding values are stored in DoubleDataPoint.

``` swift
case gaugeDouble
```

### `gaugeHistogram`

Histogram gauge measurement.
Used in scenarios like a snapshot of time that current items in a queue
have spent there.
Corresponding values are stored in HistogramDataPoint. The count and sum of the
histogram can go both up and down over time. Recorded values are always \>= 0.

``` swift
case gaugeHistogram
```

### `counterInt64`

Integer counter measurement. The value cannot decrease; if value is reset then
start\_time\_unix\_nano should also be reset.
Corresponding values are stored in Int64DataPoint.

``` swift
case counterInt64
```

### `counterDouble`

Floating point counter measurement. The value cannot decrease, if
resets then the start\_time\_unix\_nano should also be reset.
Recorded values are always \>= 0.
Corresponding values are stored in DoubleDataPoint.

``` swift
case counterDouble
```

### `cumulativeHistogram`

Histogram cumulative measurement.
Corresponding values are stored in HistogramDataPoint. The count and sum of the
histogram cannot decrease; if values are reset then start\_time\_unix\_nano
should also be reset to the new start timestamp.

``` swift
case cumulativeHistogram
```

### `summary`

Summary value. Some frameworks implemented Histograms as a summary of observations
(usually things like request durations and response sizes). While it
also provides a total count of observations and a sum of all observed
values, it calculates configurable percentiles over a sliding time
window.
Corresponding values are stored in SummaryDataPoint.

``` swift
case summary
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
var allCases: [Opentelemetry_Proto_Metrics_V1_MetricDescriptor.TypeEnum] = [
    .unspecified,
    .gaugeInt64,
    .gaugeDouble,
    .gaugeHistogram,
    .counterInt64,
    .counterDouble,
    .cumulativeHistogram,
    .summary,
  ]
```

</dd>
</dl>

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    0: .same(proto: "UNSPECIFIED"),
    1: .same(proto: "GAUGE_INT64"),
    2: .same(proto: "GAUGE_DOUBLE"),
    3: .same(proto: "GAUGE_HISTOGRAM"),
    4: .same(proto: "COUNTER_INT64"),
    5: .same(proto: "COUNTER_DOUBLE"),
    6: .same(proto: "CUMULATIVE_HISTOGRAM"),
    7: .same(proto: "SUMMARY"),
  ]
```
