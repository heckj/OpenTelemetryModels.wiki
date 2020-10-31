# Opentelemetry\_Proto\_Metrics\_V1\_HistogramDataPoint.Bucket.Exemplar

Exemplars are example points that may be used to annotate aggregated
Histogram values. They are metadata that gives information about a
particular value added to a Histogram bucket.

``` swift
public struct Exemplar
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `value`

Value of the exemplar point. It determines which bucket the exemplar belongs to.
If bucket\_options define bounds for this bucket then this value must be within
the defined bounds.

``` swift
var value: Double = 0
```

### `timeUnixNano`

time\_unix\_nano is the moment when this exemplar was recorded.
Value is UNIX Epoch time in nanoseconds since 00:​00:​00 UTC on 1 January 1970.

``` swift
var timeUnixNano: UInt64 = 0
```

### `attachments`

exemplar\_attachments are contextual information about the example value.
Keys in this list must be unique.

``` swift
var attachments: [Opentelemetry_Proto_Common_V1_StringKeyValue] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket.protoMessageName + ".Exemplar"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "value"),
    2: .standard(proto: "time_unix_nano"),
    3: .same(proto: "attachments"),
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket.Exemplar, rhs: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket.Exemplar) -> Bool
```
