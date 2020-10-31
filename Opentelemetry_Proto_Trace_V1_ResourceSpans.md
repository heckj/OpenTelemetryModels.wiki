# Opentelemetry\_Proto\_Trace\_V1\_ResourceSpans

A collection of InstrumentationLibrarySpans from a Resource.

``` swift
public struct Opentelemetry_Proto_Trace_V1_ResourceSpans
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `resource`

The resource for the spans in this message.
If this field is not set then no resource info is known.

``` swift
var resource: Opentelemetry_Proto_Resource_V1_Resource
```

### `hasResource`

Returns true if `resource` has been explicitly set.

``` swift
var hasResource: Bool
```

### `instrumentationLibrarySpans`

A list of InstrumentationLibrarySpans that originate from a resource.

``` swift
var instrumentationLibrarySpans: [Opentelemetry_Proto_Trace_V1_InstrumentationLibrarySpans] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".ResourceSpans"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .same(proto: "resource"),
    2: .standard(proto: "instrumentation_library_spans"),
  ]
```

## Methods

### `clearResource()`

Clears the value of `resource`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearResource()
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_ResourceSpans, rhs: Opentelemetry_Proto_Trace_V1_ResourceSpans) -> Bool
```
