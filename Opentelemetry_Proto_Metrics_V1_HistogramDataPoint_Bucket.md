# Opentelemetry\_Proto\_Metrics\_V1\_HistogramDataPoint.Bucket

Bucket contains values for a bucket.

``` swift
public struct Bucket
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `count`

The number of values in each bucket of the histogram, as described by
bucket\_options.

``` swift
var count: UInt64 = 0
```

### `exemplar`

exemplar is an optional representative value of the bucket.

``` swift
var exemplar: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket.Exemplar
```

### `hasExemplar`

Returns true if `exemplar` has been explicitly set.

``` swift
var hasExemplar: Bool
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.protoMessageName + ".Bucket"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "count"),
    2: .same(proto: "exemplar"),
  ]
```

## Methods

### `clearExemplar()`

Clears the value of `exemplar`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearExemplar()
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket, rhs: Opentelemetry_Proto_Metrics_V1_HistogramDataPoint.Bucket) -> Bool
```
