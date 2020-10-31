# Types

  - [OpenTelemetry](./OpenTelemetry)
  - [SpanID](./SpanID)
  - [TraceID](./TraceID)
  - [Opentelemetry\_Proto\_Common\_V1\_AttributeKeyValue](./Opentelemetry_Proto_Common_V1_AttributeKeyValue):
    AttributeKeyValue is a key-value pair that is used to store Span attributes, Link
    attributes, etc.
  - [Opentelemetry\_Proto\_Common\_V1\_AttributeKeyValue.ValueType](./Opentelemetry_Proto_Common_V1_AttributeKeyValue_ValueType):
    ValueType is the enumeration of possible types that value can have.
  - [Opentelemetry\_Proto\_Common\_V1\_StringKeyValue](./Opentelemetry_Proto_Common_V1_StringKeyValue):
    StringKeyValue is a pair of key/value strings. This is the simpler (and faster) version
    of AttributeKeyValue that only supports string values.
  - [Opentelemetry\_Proto\_Common\_V1\_InstrumentationLibrary](./Opentelemetry_Proto_Common_V1_InstrumentationLibrary):
    InstrumentationLibrary is a message representing the instrumentation library information
    such as the fully qualified name and version.
  - [Opentelemetry\_Proto\_Metrics\_V1\_ResourceMetrics](./Opentelemetry_Proto_Metrics_V1_ResourceMetrics):
    A collection of InstrumentationLibraryMetrics from a Resource.
  - [Opentelemetry\_Proto\_Metrics\_V1\_InstrumentationLibraryMetrics](./Opentelemetry_Proto_Metrics_V1_InstrumentationLibraryMetrics):
    A collection of Metrics produced by an InstrumentationLibrary.
  - [Opentelemetry\_Proto\_Metrics\_V1\_Metric](./Opentelemetry_Proto_Metrics_V1_Metric):
    Defines a Metric which has one or more timeseries.
  - [Opentelemetry\_Proto\_Metrics\_V1\_MetricDescriptor](./Opentelemetry_Proto_Metrics_V1_MetricDescriptor):
    Defines a metric type and its schema.
  - [Opentelemetry\_Proto\_Metrics\_V1\_MetricDescriptor.TypeEnum](./Opentelemetry_Proto_Metrics_V1_MetricDescriptor_TypeEnum):
    Type of the metric. It describes how the data is reported.
  - [Opentelemetry\_Proto\_Metrics\_V1\_Int64DataPoint](./Opentelemetry_Proto_Metrics_V1_Int64DataPoint):
    Int64DataPoint is a single data point in a timeseries that describes the time-varying
    values of a int64 metric.
  - [Opentelemetry\_Proto\_Metrics\_V1\_DoubleDataPoint](./Opentelemetry_Proto_Metrics_V1_DoubleDataPoint):
    DoubleDataPoint is a single data point in a timeseries that describes the time-varying
    value of a double metric.
  - [Opentelemetry\_Proto\_Metrics\_V1\_HistogramDataPoint](./Opentelemetry_Proto_Metrics_V1_HistogramDataPoint):
    HistogramDataPoint is a single data point in a timeseries that describes the time-varying
    values of a Histogram. A Histogram contains summary statistics for a population of values,
    it may optionally contain the distribution of those values across a set of buckets.
  - [Opentelemetry\_Proto\_Metrics\_V1\_HistogramDataPoint.Bucket](./Opentelemetry_Proto_Metrics_V1_HistogramDataPoint_Bucket):
    Bucket contains values for a bucket.
  - [Opentelemetry\_Proto\_Metrics\_V1\_HistogramDataPoint.Bucket.Exemplar](./Opentelemetry_Proto_Metrics_V1_HistogramDataPoint_Bucket_Exemplar):
    Exemplars are example points that may be used to annotate aggregated
    Histogram values. They are metadata that gives information about a
    particular value added to a Histogram bucket.
  - [Opentelemetry\_Proto\_Metrics\_V1\_SummaryDataPoint](./Opentelemetry_Proto_Metrics_V1_SummaryDataPoint):
    SummaryDataPoint is a single data point in a timeseries that describes the time-varying
    values of a Summary metric.
  - [Opentelemetry\_Proto\_Metrics\_V1\_SummaryDataPoint.ValueAtPercentile](./Opentelemetry_Proto_Metrics_V1_SummaryDataPoint_ValueAtPercentile):
    Represents the value at a given percentile of a distribution.
  - [Opentelemetry\_Proto\_Resource\_V1\_Resource](./Opentelemetry_Proto_Resource_V1_Resource):
    Resource information.
  - [Opentelemetry\_Proto\_Trace\_V1\_ResourceSpans](./Opentelemetry_Proto_Trace_V1_ResourceSpans):
    A collection of InstrumentationLibrarySpans from a Resource.
  - [Opentelemetry\_Proto\_Trace\_V1\_InstrumentationLibrarySpans](./Opentelemetry_Proto_Trace_V1_InstrumentationLibrarySpans):
    A collection of Spans produced by an InstrumentationLibrary.
  - [Opentelemetry\_Proto\_Trace\_V1\_Span](./Opentelemetry_Proto_Trace_V1_Span):
    Span represents a single operation within a trace. Spans can be
    nested to form a trace tree. Spans may also be linked to other spans
    from the same or different trace and form graphs. Often, a trace
    contains a root span that describes the end-to-end latency, and one
    or more subspans for its sub-operations. A trace can also contain
    multiple root spans, or none at all. Spans do not need to be
    contiguous - there may be gaps or overlaps between spans in a trace.
  - [Opentelemetry\_Proto\_Trace\_V1\_Span.SpanKind](./Opentelemetry_Proto_Trace_V1_Span_SpanKind):
    SpanKind is the type of span. Can be used to specify additional relationships between spans
    in addition to a parent/child relationship.
  - [Opentelemetry\_Proto\_Trace\_V1\_Span.Event](./Opentelemetry_Proto_Trace_V1_Span_Event):
    Event is a time-stamped annotation of the span, consisting of user-supplied
    text description and key-value pairs.
  - [Opentelemetry\_Proto\_Trace\_V1\_Span.Link](./Opentelemetry_Proto_Trace_V1_Span_Link):
    A pointer from the current span to another span in the same trace or in a
    different trace. For example, this can be used in batching operations,
    where a single batch handler processes multiple requests from different
    traces or when the handler receives a request from a different project.
  - [Opentelemetry\_Proto\_Trace\_V1\_Status](./Opentelemetry_Proto_Trace_V1_Status):
    The Status type defines a logical error model that is suitable for different
    programming environments, including REST APIs and RPC APIs.
  - [Opentelemetry\_Proto\_Trace\_V1\_Status.StatusCode](./Opentelemetry_Proto_Trace_V1_Status_StatusCode):
    StatusCode mirrors the codes defined at
    https://github.com/open-telemetry/opentelemetry-specification/blob/master/specification/api-tracing.md\#statuscanonicalcode
  - [Opentelemetry\_Proto\_Trace\_V1\_TraceConfig](./Opentelemetry_Proto_Trace_V1_TraceConfig):
    Global configuration of the trace service. All fields must be specified, or
    the default (zero) values will be used for each type.
  - [Opentelemetry\_Proto\_Trace\_V1\_TraceConfig.OneOf\_Sampler](./Opentelemetry_Proto_Trace_V1_TraceConfig_OneOf_Sampler):
    The global default sampler used to make decisions on span sampling.
  - [Opentelemetry\_Proto\_Trace\_V1\_ConstantSampler](./Opentelemetry_Proto_Trace_V1_ConstantSampler):
    Sampler that always makes a constant decision on span sampling.
  - [Opentelemetry\_Proto\_Trace\_V1\_ConstantSampler.ConstantDecision](./Opentelemetry_Proto_Trace_V1_ConstantSampler_ConstantDecision):
    How spans should be sampled:
  - [Opentelemetry\_Proto\_Trace\_V1\_ProbabilitySampler](./Opentelemetry_Proto_Trace_V1_ProbabilitySampler):
    Sampler that tries to uniformly sample traces with a given probability.
    The probability of sampling a trace is equal to that of the specified probability.
  - [Opentelemetry\_Proto\_Trace\_V1\_RateLimitingSampler](./Opentelemetry_Proto_Trace_V1_RateLimitingSampler):
    Sampler that tries to sample with a rate per time window.
