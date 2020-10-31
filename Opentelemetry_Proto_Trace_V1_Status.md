# Opentelemetry\_Proto\_Trace\_V1\_Status

The Status type defines a logical error model that is suitable for different
programming environments, including REST APIs and RPC APIs.

``` swift
public struct Opentelemetry_Proto_Trace_V1_Status
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init(code:message:)`

``` swift
init(code: Opentelemetry_Proto_Trace_V1_Status.StatusCode, message: String?)
```

### `init(_:withCode:)`

``` swift
init(_ message: String, withCode: Opentelemetry_Proto_Trace_V1_Status.StatusCode)
```

### `init()`

``` swift
public init()
```

## Properties

### `code`

The status code. This is optional field. It is safe to assume 0 (OK)
when not set.

``` swift
var code: Opentelemetry_Proto_Trace_V1_Status.StatusCode = .ok
```

### `message`

A developer-facing human readable error message.

``` swift
var message: String
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".Status"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "code"),
    2: .same(proto: "message"),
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_Status, rhs: Opentelemetry_Proto_Trace_V1_Status) -> Bool
```
