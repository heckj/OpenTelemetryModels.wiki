# Opentelemetry\_Proto\_Trace\_V1\_ProbabilitySampler

Sampler that tries to uniformly sample traces with a given probability.
The probability of sampling a trace is equal to that of the specified probability.

``` swift
public struct Opentelemetry_Proto_Trace_V1_ProbabilitySampler
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `samplingProbability`

The desired probability of sampling. Must be within \[0.0, 1.0\].

``` swift
var samplingProbability: Double = 0
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".ProbabilitySampler"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "samplingProbability"),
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_ProbabilitySampler, rhs: Opentelemetry_Proto_Trace_V1_ProbabilitySampler) -> Bool
```
