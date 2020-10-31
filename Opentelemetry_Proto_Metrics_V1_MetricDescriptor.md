# Opentelemetry\_Proto\_Metrics\_V1\_MetricDescriptor

Defines a metric type and its schema.

``` swift
public struct Opentelemetry_Proto_Metrics_V1_MetricDescriptor
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `name`

name of the metric, including its DNS name prefix. It must be unique.

``` swift
var name: String
```

### `description_p`

description of the metric, which can be used in documentation.

``` swift
var description_p: String
```

### `unit`

unit in which the metric value is reported. Follows the format
described by http:​//unitsofmeasure.org/ucum.html.

``` swift
var unit: String
```

### `type`

``` swift
var type: Opentelemetry_Proto_Metrics_V1_MetricDescriptor.TypeEnum = .unspecified
```

### `labels`

The set of labels associated with the metric descriptor. Labels in this list apply to
all data points.

``` swift
var labels: [Opentelemetry_Proto_Common_V1_StringKeyValue] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".MetricDescriptor"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "name"),
    2: .same(proto: "description"),
    3: .same(proto: "unit"),
    4: .same(proto: "type"),
    5: .same(proto: "labels"),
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
public static func ==(lhs: Opentelemetry_Proto_Metrics_V1_MetricDescriptor, rhs: Opentelemetry_Proto_Metrics_V1_MetricDescriptor) -> Bool
```
