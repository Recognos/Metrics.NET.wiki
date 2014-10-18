The Metrics.NET library provides five types of metrics that can be recorded: [Meters](#meter), [Timers](#timer), [Counters](#counter), [Histograms](#histogram) and [Gauges](#gauge).

Metrics can be created and registered using the methods available on the Metric static class, which is available in the Metrics namespace.

```csharp
using Metrics;
...
    Timer timer = Metric.Timer("RequestTimer",Unit.Requests, SamplingType.FavourRecent);
    Counter counter = Metric.Counter("ConcurrentRequests", Unit.Requests);
    Meter meter = Metric.Meter<SampleMetrics>("Requests", Unit.Requests);
    Histogram histogramOfData = Metric.Histogram("ResultsExample", Unit.Items, SamplingType.LongTerm);
...
```