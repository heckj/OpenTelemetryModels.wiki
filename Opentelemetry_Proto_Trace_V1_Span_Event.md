# Opentelemetry\_Proto\_Trace\_V1\_Span.Event

Event is a time-stamped annotation of the span, consisting of user-supplied
text description and key-value pairs.

``` swift
public struct Event
```

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init(_:at:)`

``` swift
init(_ name: String, at: Date = Date())
```

### `init(_:at:attr:)`

``` swift
init(_ name: String, at: Date = Date(), attr: [OpenTelemetry.Attribute])
```

### `init()`

``` swift
public init()
```

## Properties

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `timeUnixNano`

time\_unix\_nano is the time the event occurred.

``` swift
var timeUnixNano: UInt64 = 0
```

### `name`

name of the event.
This field is semantically required to be set to non-empty string.

``` swift
var name: String
```

### `attributes`

attributes is a collection of attribute key/value pairs on the event.

``` swift
var attributes: [Opentelemetry_Proto_Common_V1_AttributeKeyValue] = []
```

### `droppedAttributesCount`

dropped\_attributes\_count is the number of dropped attributes. If the value is 0,
then no attributes were dropped.

``` swift
var droppedAttributesCount: UInt32 = 0
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = Opentelemetry_Proto_Trace_V1_Span.protoMessageName + ".Event"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "time_unix_nano"),
    2: .same(proto: "name"),
    3: .same(proto: "attributes"),
    4: .standard(proto: "dropped_attributes_count"),
  ]
```

## Methods

### `timestamp()`

``` swift
func timestamp() -> Date
```

### `setTag(_:_:)`

``` swift
mutating func setTag(_ tag: String, _ value: Double)
```

### `setTag(_:_:)`

``` swift
mutating func setTag(_ tag: String, _ value: Bool)
```

### `setTag(_:_:)`

``` swift
mutating func setTag(_ tag: String, _ value: Int)
```

### `setTag(_:_:)`

``` swift
mutating func setTag(_ tag: String, _ value: String)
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_Span.Event, rhs: Opentelemetry_Proto_Trace_V1_Span.Event) -> Bool
```
