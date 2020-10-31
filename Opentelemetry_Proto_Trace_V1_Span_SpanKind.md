# Opentelemetry\_Proto\_Trace\_V1\_Span.SpanKind

SpanKind is the type of span. Can be used to specify additional relationships between spans
in addition to a parent/child relationship.

``` swift
public enum SpanKind
```

## Inheritance

`CaseIterable`, `SwiftProtobuf.Enum`, `SwiftProtobuf._ProtoNameProviding`

## Nested Type Aliases

### `RawValue`

``` swift
public typealias RawValue = Int
```

## Initializers

### `init()`

``` swift
public init()
```

### `init?(rawValue:)`

``` swift
public init?(rawValue: Int)
```

## Enumeration Cases

### `unspecified`

Unspecified. Do NOT use as default.
Implementations MAY assume SpanKind to be INTERNAL when receiving UNSPECIFIED.

``` swift
case unspecified
```

### `` `internal` ``

Indicates that the span represents an internal operation within an application,
as opposed to an operations happening at the boundaries. Default value.

``` swift
case `internal`
```

### `server`

Indicates that the span covers server-side handling of an RPC or other
remote network request.

``` swift
case server
```

### `client`

Indicates that the span describes a request to some remote service.

``` swift
case client
```

### `producer`

Indicates that the span describes a producer sending a message to a broker.
Unlike CLIENT and SERVER, there is often no direct critical path latency relationship
between producer and consumer spans. A PRODUCER span ends when the message was accepted
by the broker while the logical processing of the message might span a much longer time.

``` swift
case producer
```

### `consumer`

Indicates that the span describes consumer receiving a message from a broker.
Like the PRODUCER kind, there is often no direct critical path latency relationship
between producer and consumer spans.

``` swift
case consumer
```

### `UNRECOGNIZED`

``` swift
case UNRECOGNIZED(: Int)
```

## Properties

### `rawValue`

``` swift
var rawValue: Int
```

### `allCases`

<dl>
<dt><code>swift(>=4.2)</code></dt>
<dd>

``` swift
var allCases: [Opentelemetry_Proto_Trace_V1_Span.SpanKind] = [
    .unspecified,
    .internal,
    .server,
    .client,
    .producer,
    .consumer,
  ]
```

</dd>
</dl>

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    0: .same(proto: "SPAN_KIND_UNSPECIFIED"),
    1: .same(proto: "INTERNAL"),
    2: .same(proto: "SERVER"),
    3: .same(proto: "CLIENT"),
    4: .same(proto: "PRODUCER"),
    5: .same(proto: "CONSUMER"),
  ]
```
