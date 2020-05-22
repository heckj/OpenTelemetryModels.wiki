# Opentelemetry\_Proto\_Trace\_V1\_ConstantSampler.ConstantDecision

How spans should be sampled:

``` swift
public enum ConstantDecision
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
var allCases: [Opentelemetry_Proto_Trace_V1_ConstantSampler.ConstantDecision]
```

</dd>
</dl>

### `_protobuf_nameMap`

``` swift
let _protobuf_nameMap: SwiftProtobuf._NameMap
```
