# Opentelemetry\_Proto\_Trace\_V1\_Span

Span represents a single operation within a trace. Spans can be
nested to form a trace tree. Spans may also be linked to other spans
from the same or different trace and form graphs. Often, a trace
contains a root span that describes the end-to-end latency, and one
or more subspans for its sub-operations. A trace can also contain
multiple root spans, or none at all. Spans do not need to be
contiguous - there may be gaps or overlaps between spans in a trace.

``` swift
public struct Opentelemetry_Proto_Trace_V1_Span
```

The next available field id is 17.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `SwiftProtobuf.Message`, `SwiftProtobuf._MessageImplementationBase`, `SwiftProtobuf._ProtoNameProviding`

## Initializers

### `init(_:start:kind:)`

``` swift
init(_ name: String, start: Date = Date(), kind: Opentelemetry_Proto_Trace_V1_Span.SpanKind = .unspecified)
```

### `init(_:span:fromParent:kind:start:attr:)`

``` swift
init(_ name: String, span: SpanID = SpanID(), fromParent: OpenTelemetry.Span? = nil, kind: OpenTelemetry.SpanKind = .unspecified, start: Date = Date(), attr: [OpenTelemetry.Attribute] = [])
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

### `traceID`

A unique identifier for a trace. All spans from the same trace share
the same `trace_id`. The ID is a 16-byte array. An ID with all zeroes
is considered invalid.

``` swift
var traceID: Data = SwiftProtobuf.Internal.emptyData
```

This field is semantically required. Receiver should generate new
random trace\_id if empty or invalid trace\_id was received.

This field is required.

### `spanID`

A unique identifier for a span within a trace, assigned when the span
is created. The ID is an 8-byte array. An ID with all zeroes is considered
invalid.

``` swift
var spanID: Data = SwiftProtobuf.Internal.emptyData
```

This field is semantically required. Receiver should generate new
random span\_id if empty or invalid span\_id was received.

This field is required.

### `traceState`

trace\_state conveys information about request position in multiple distributed tracing graphs.
It is a trace\_state in w3c-trace-context format:​ https:​//www.w3.org/TR/trace-context/\#tracestate-header
See also https:​//github.com/w3c/distributed-tracing for more details about this field.

``` swift
var traceState: String
```

### `parentSpanID`

The `span_id` of this span's parent span. If this is a root span, then this
field must be empty. The ID is an 8-byte array.

``` swift
var parentSpanID: Data = SwiftProtobuf.Internal.emptyData
```

### `name`

A description of the span's operation.

``` swift
var name: String
```

For example, the name can be a qualified method name or a file name
and a line number where the operation is called. A best practice is to use
the same display name at the same call point in an application.
This makes it easier to correlate spans in different traces.

This field is semantically required to be set to non-empty string.
When null or empty string received - receiver may use string "name"
as a replacement. There might be smarted algorithms implemented by
receiver to fix the empty span name.

This field is required.

### `kind`

Distinguishes between spans generated in a particular context. For example,
two spans with the same name may be distinguished using `CLIENT` (caller)
and `SERVER` (callee) to identify queueing latency associated with the span.

``` swift
var kind: Opentelemetry_Proto_Trace_V1_Span.SpanKind = .unspecified
```

### `startTimeUnixNano`

start\_time\_unix\_nano is the start time of the span. On the client side, this is the time
kept by the local machine where the span execution starts. On the server side, this
is the time when the server's application handler starts running.
Value is UNIX Epoch time in nanoseconds since 00:​00:​00 UTC on 1 January 1970.

``` swift
var startTimeUnixNano: UInt64 = 0
```

This field is semantically required and it is expected that end\_time \>= start\_time.

### `endTimeUnixNano`

end\_time\_unix\_nano is the end time of the span. On the client side, this is the time
kept by the local machine where the span execution ends. On the server side, this
is the time when the server application handler stops running.
Value is UNIX Epoch time in nanoseconds since 00:​00:​00 UTC on 1 January 1970.

``` swift
var endTimeUnixNano: UInt64 = 0
```

This field is semantically required and it is expected that end\_time \>= start\_time.

### `attributes`

attributes is a collection of key/value pairs. The value can be a string,
an integer, a double or the Boolean values `true` or `false`. Note, global attributes
like server name can be set using the resource API. Examples of attributes:​

``` swift
var attributes: [Opentelemetry_Proto_Common_V1_AttributeKeyValue] = []
```

``` 
"/http/user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/71.0.3578.98 Safari/537.36"
"/http/server_latency": 300
"abc.com/myattribute": true
"abc.com/score": 10.239
```

### `droppedAttributesCount`

dropped\_attributes\_count is the number of attributes that were discarded. Attributes
can be discarded because their keys are too long or because there are too many
attributes. If this value is 0, then no attributes were dropped.

``` swift
var droppedAttributesCount: UInt32 = 0
```

### `events`

events is a collection of Event items.

``` swift
var events: [Opentelemetry_Proto_Trace_V1_Span.Event] = []
```

### `droppedEventsCount`

dropped\_events\_count is the number of dropped events. If the value is 0, then no
events were dropped.

``` swift
var droppedEventsCount: UInt32 = 0
```

### `links`

links is a collection of Links, which are references from this span to a span
in the same or different trace.

``` swift
var links: [Opentelemetry_Proto_Trace_V1_Span.Link] = []
```

### `droppedLinksCount`

dropped\_links\_count is the number of dropped links after the maximum size was
enforced. If this value is 0, then no links were dropped.

``` swift
var droppedLinksCount: UInt32 = 0
```

### `status`

An optional final status for this span. Semantically when Status
wasn't set it is means span ended without errors and assume
Status.Ok (code = 0).

``` swift
var status: Opentelemetry_Proto_Trace_V1_Status
```

### `hasStatus`

Returns true if `status` has been explicitly set.

``` swift
var hasStatus: Bool
```

### `unknownFields`

``` swift
var unknownFields
```

### `protoMessageName`

``` swift
let protoMessageName: String = _protobuf_package + ".Span"
```

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    1: .standard(proto: "trace_id"),
    2: .standard(proto: "span_id"),
    3: .standard(proto: "trace_state"),
    4: .standard(proto: "parent_span_id"),
    5: .same(proto: "name"),
    6: .same(proto: "kind"),
    7: .standard(proto: "start_time_unix_nano"),
    8: .standard(proto: "end_time_unix_nano"),
    9: .same(proto: "attributes"),
    10: .standard(proto: "dropped_attributes_count"),
    11: .same(proto: "events"),
    12: .standard(proto: "dropped_events_count"),
    13: .same(proto: "links"),
    14: .standard(proto: "dropped_links_count"),
    15: .same(proto: "status"),
  ]
```

## Methods

### `startDate()`

``` swift
func startDate() -> Date
```

### `endDate()`

``` swift
func endDate() -> Date?
```

### `start(name:fromParent:kind:attr:)`

``` swift
static func start(name: String, fromParent: OpenTelemetry.Span? = nil, kind: OpenTelemetry.SpanKind = .unspecified, attr: [OpenTelemetry.Attribute] = []) -> OpenTelemetry.Span
```

### `createChildSpan(name:)`

``` swift
func createChildSpan(name: String) -> OpenTelemetry.Span
```

### `finish(end:)`

``` swift
mutating func finish(end: Date = Date())
```

### `finish(end:withStatus:)`

``` swift
mutating func finish(end: Date = Date(), withStatus: OpenTelemetry.Status)
```

### `finish(end:withStatusCode:)`

``` swift
mutating func finish(end: Date = Date(), withStatusCode: OpenTelemetry.StatusCode)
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

### `addEvent(_:timestamp:)`

``` swift
mutating func addEvent(_ name: String, timestamp: Date = Date())
```

### `addEvent(_:)`

``` swift
mutating func addEvent(_ evt: Event)
```

### `clearStatus()`

Clears the value of `status`. Subsequent reads from it will return its default value.

``` swift
public mutating func clearStatus()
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
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_Span, rhs: Opentelemetry_Proto_Trace_V1_Span) -> Bool
```
