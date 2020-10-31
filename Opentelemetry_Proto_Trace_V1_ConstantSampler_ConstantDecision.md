# Opentelemetry\_Proto\_Trace\_V1\_ConstantSampler.ConstantDecision

How spans should be sampled:​

``` swift
public enum ConstantDecision
```

  - Always off

  - Always on

  - Always follow the parent Span's decision (off if no parent).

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

### `alwaysOff`

``` swift
case alwaysOff
```

### `alwaysOn`

``` swift
case alwaysOn
```

### `alwaysParent`

``` swift
case alwaysParent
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
var allCases: [Opentelemetry_Proto_Trace_V1_ConstantSampler.ConstantDecision] = [
    .alwaysOff,
    .alwaysOn,
    .alwaysParent,
  ]
```

</dd>
</dl>

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap = [
    0: .same(proto: "ALWAYS_OFF"),
    1: .same(proto: "ALWAYS_ON"),
    2: .same(proto: "ALWAYS_PARENT"),
  ]
```
