# Opentelemetry\_Proto\_Trace\_V1\_TraceConfig.OneOf\_Sampler

The global default sampler used to make decisions on span sampling.

``` swift
public enum OneOf_Sampler
```

## Inheritance

`Equatable`

## Enumeration Cases

### `constantSampler`

``` swift
case constantSampler(: Opentelemetry_Proto_Trace_V1_ConstantSampler)
```

### `probabilitySampler`

``` swift
case probabilitySampler(: Opentelemetry_Proto_Trace_V1_ProbabilitySampler)
```

### `rateLimitingSampler`

``` swift
case rateLimitingSampler(: Opentelemetry_Proto_Trace_V1_RateLimitingSampler)
```

## Methods

### `==(lhs:rhs:)`

<dl>
<dt><code>!swift(>=4.1)</code></dt>
<dd>

``` swift
public static func ==(lhs: Opentelemetry_Proto_Trace_V1_TraceConfig.OneOf_Sampler, rhs: Opentelemetry_Proto_Trace_V1_TraceConfig.OneOf_Sampler) -> Bool
```

</dd>
</dl>
