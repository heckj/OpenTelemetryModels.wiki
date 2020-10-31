# Opentelemetry\_Proto\_Common\_V1\_InstrumentationLibrary

InstrumentationLibrary is a message representing the instrumentation library information
such as the fully qualified name and version.

``` swift
public struct Opentelemetry_Proto_Common_V1_InstrumentationLibrary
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

``` swift
var name: String
```

### `version`

``` swift
var version: String
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".InstrumentationLibrary"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "name"),
    2: .same(proto: "version"),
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
public static func ==(lhs: Opentelemetry_Proto_Common_V1_InstrumentationLibrary, rhs: Opentelemetry_Proto_Common_V1_InstrumentationLibrary) -> Bool
```
