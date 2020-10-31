# Opentelemetry\_Proto\_Trace\_V1\_TraceConfig

Global configuration of the trace service. All fields must be specified, or
the default (zero) values will be used for each type.

``` swift
public struct Opentelemetry_Proto_Trace_V1_TraceConfig
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `sampler`

The global default sampler used to make decisions on span sampling.

``` swift
var sampler: Opentelemetry_Proto_Trace_V1_TraceConfig.OneOf_Sampler? = nil
```

### `constantSampler`

``` swift
var constantSampler: Opentelemetry_Proto_Trace_V1_ConstantSampler
```

### `probabilitySampler`

``` swift
var probabilitySampler: Opentelemetry_Proto_Trace_V1_ProbabilitySampler
```

### `rateLimitingSampler`

``` swift
var rateLimitingSampler: Opentelemetry_Proto_Trace_V1_RateLimitingSampler
```

### `maxNumberOfAttributes`

The global default max number of attributes per span.

``` swift
var maxNumberOfAttributes: Int64 = 0
```

### `maxNumberOfTimedEvents`

The global default max number of annotation events per span.

``` swift
var maxNumberOfTimedEvents: Int64 = 0
```

### `maxNumberOfAttributesPerTimedEvent`

The global default max number of attributes per timed event.

``` swift
var maxNumberOfAttributesPerTimedEvent: Int64 = 0
```

### `maxNumberOfLinks`

The global default max number of link entries per span.

``` swift
var maxNumberOfLinks: Int64 = 0
```

### `maxNumberOfAttributesPerLink`

The global default max number of attributes per span.

``` swift
var maxNumberOfAttributesPerLink: Int64 = 0
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".TraceConfig"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "constant_sampler"),
    2: .standard(proto: "probability_sampler"),
    3: .standard(proto: "rate_limiting_sampler"),
    4: .standard(proto: "max_number_of_attributes"),
    5: .standard(proto: "max_number_of_timed_events"),
    6: .standard(proto: "max_number_of_attributes_per_timed_event"),
    7: .standard(proto: "max_number_of_links"),
    8: .standard(proto: "max_number_of_attributes_per_link"),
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_TraceConfig, rhs: Opentelemetry_Proto_Trace_V1_TraceConfig) -> Bool
```
