# Opentelemetry\_Proto\_Trace\_V1\_InstrumentationLibrarySpans

A collection of Spans produced by an InstrumentationLibrary.

``` swift
public struct Opentelemetry_Proto_Trace_V1_InstrumentationLibrarySpans
```

## Inheritance

`SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `instrumentationLibrary`

The instrumentation library information for the spans in this message.
If this field is not set then no library info is known.

``` swift
var instrumentationLibrary: Opentelemetry_Proto_Common_V1_InstrumentationLibrary
```

### `hasInstrumentationLibrary`

Returns true if `instrumentationLibrary` has been explicitly set.

``` swift
var hasInstrumentationLibrary: Bool
```

### `spans`

A list of Spans that originate from an instrumentation library.

``` swift
var spans: [Opentelemetry_Proto_Trace_V1_Span] = []
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".InstrumentationLibrarySpans"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "instrumentation_library"),
    2: .same(proto: "spans"),
  ]
```

## Methods

### `clearInstrumentationLibrary()`

Clears the value of `instrumentationLibrary`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearInstrumentationLibrary()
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_InstrumentationLibrarySpans, rhs: Opentelemetry_Proto_Trace_V1_InstrumentationLibrarySpans) -> Bool
```
