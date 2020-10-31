# Opentelemetry\_Proto\_Metrics\_V1\_Metric

Defines a Metric which has one or more timeseries.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_Metric
```

The data model and relation between entities is shown in the diagram below.

  - Metric is composed of a MetricDescriptor and a list of data points.

  - MetricDescriptor contains a list of label keys (shown horizontally).

  - Data is a list of DataPoints (shown vertically).

  - DataPoint contains a list of label values and a value.
    
    Metric
    \+----------+         +------------------------+
    |descriptor|--------\>| MetricDescriptor       |
    |          |         |+-----+-----+   +-----+ |
    |          |         ||label|label|...|label| |
    |      data|--+      ||key1 |key2 |   |keyN | |
    \+----------+  |      |+-----+-----+   +-----+ |
    |      +------------------------+
    |
    |      +---------------------------+
    |      |DataPoint 1                |
    v      |+------+------+   +------+ |
    \+-----+   ||label |label |...|label | |
    |  1  |--\>||value1|value2|...|valueN| |
    \+-----+   |+------+------+   +------+ |
    |  .  |   |+-----+                    |
    |  .  |   ||value|                    |
    |  .  |   |+-----+                    |
    |  .  |   +---------------------------+
    |  .  |                   .
    |  .  |                   .
    |  .  |                   .
    |  .  |   +---------------------------+
    |  .  |   |DataPoint M                |
    \+-----+   |+------+------+   +------+ |
    |  M  |--\>||label |label |...|label | |
    \+-----+   ||value1|value2|...|valueN| |
    |+------+------+   +------+ |
    |+-----+                    |
    ||value|                    |
    |+-----+                    |
    \+---------------------------+

DataPoint is a value of specific type corresponding to a given moment in
time. Each DataPoint is timestamped.

DataPoint is strongly typed: each DataPoint type has a specific Protobuf message
depending on the value type of the metric and thus there are currently 4 DataPoint
messages, which correspond to the types of metric values.

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `metricDescriptor`

metric\_descriptor describes the Metric.

``` swift
var metricDescriptor: Opentelemetry_Proto_Metrics_V1_MetricDescriptor
```

### `hasMetricDescriptor`

Returns true if `metricDescriptor` has been explicitly set.

``` swift
var hasMetricDescriptor: Bool
```

### `int64DataPoints`

Data is a list of one or more DataPoints for a single metric. Only one of the
following fields is used for the data, depending on the type of the metric defined
by MetricDescriptor.type field.

``` swift
var int64DataPoints: [Opentelemetry_Proto_Metrics_V1_Int64DataPoint] = []
```

### `doubleDataPoints`

``` swift
var doubleDataPoints: [Opentelemetry_Proto_Metrics_V1_DoubleDataPoint] = []
```

### `histogramDataPoints`

``` swift
var histogramDataPoints: [Opentelemetry_Proto_Metrics_V1_HistogramDataPoint] = []
```

### `summaryDataPoints`

``` swift
var summaryDataPoints: [Opentelemetry_Proto_Metrics_V1_SummaryDataPoint] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".Metric"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "metric_descriptor"),
    2: .standard(proto: "int64_data_points"),
    3: .standard(proto: "double_data_points"),
    4: .standard(proto: "histogram_data_points"),
    5: .standard(proto: "summary_data_points"),
  ]
```

## Methods

### `clearMetricDescriptor()`

Clears the value of `metricDescriptor`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearMetricDescriptor()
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_Metric, rhs: Opentelemetry_Proto_Metrics_V1_Metric) -> Bool
```
