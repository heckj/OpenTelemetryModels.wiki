# Opentelemetry\_Proto\_Trace\_V1\_Status.StatusCode

StatusCode mirrors the codes defined at
https:​//github.com/open-telemetry/opentelemetry-specification/blob/master/specification/api-tracing.md\#statuscanonicalcode

``` swift
public enum StatusCode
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

### `ok`

``` swift
case ok
```

### `cancelled`

``` swift
case cancelled
```

### `unknownError`

``` swift
case unknownError
```

### `invalidArgument`

``` swift
case invalidArgument
```

### `deadlineExceeded`

``` swift
case deadlineExceeded
```

### `notFound`

``` swift
case notFound
```

### `alreadyExists`

``` swift
case alreadyExists
```

### `permissionDenied`

``` swift
case permissionDenied
```

### `resourceExhausted`

``` swift
case resourceExhausted
```

### `failedPrecondition`

``` swift
case failedPrecondition
```

### `aborted`

``` swift
case aborted
```

### `outOfRange`

``` swift
case outOfRange
```

### `unimplemented`

``` swift
case unimplemented
```

### `internalError`

``` swift
case internalError
```

### `unavailable`

``` swift
case unavailable
```

### `dataLoss`

``` swift
case dataLoss
```

### `unauthenticated`

``` swift
case unauthenticated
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
var allCases: [Opentelemetry_Proto_Trace_V1_Status.StatusCode] = [
    .ok,
    .cancelled,
    .unknownError,
    .invalidArgument,
    .deadlineExceeded,
    .notFound,
    .alreadyExists,
    .permissionDenied,
    .resourceExhausted,
    .failedPrecondition,
    .aborted,
    .outOfRange,
    .unimplemented,
    .internalError,
    .unavailable,
    .dataLoss,
    .unauthenticated,
  ]
```

</dd>
</dl>

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    0: .same(proto: "Ok"),
    1: .same(proto: "Cancelled"),
    2: .same(proto: "UnknownError"),
    3: .same(proto: "InvalidArgument"),
    4: .same(proto: "DeadlineExceeded"),
    5: .same(proto: "NotFound"),
    6: .same(proto: "AlreadyExists"),
    7: .same(proto: "PermissionDenied"),
    8: .same(proto: "ResourceExhausted"),
    9: .same(proto: "FailedPrecondition"),
    10: .same(proto: "Aborted"),
    11: .same(proto: "OutOfRange"),
    12: .same(proto: "Unimplemented"),
    13: .same(proto: "InternalError"),
    14: .same(proto: "Unavailable"),
    15: .same(proto: "DataLoss"),
    16: .same(proto: "Unauthenticated"),
  ]
```
