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

###Meter
A meter measures the rate at which an event occurs. From the [Java library documentation](http://metrics.codahale.com/manual/core/#man-core-meters):

> Meters measure the rate of the events in a few different ways. The mean rate is the average rate of events. It’s generally useful for trivia, but as it represents the total rate for your application’s entire lifetime (e.g., the total number of requests handled, divided by the number of seconds the process has been running), it doesn’t offer a sense of recency. Luckily, meters also record three different exponentially-weighted moving average rates: the 1-, 5-, and 15-minute moving averages. Just like the Unix load averages visible in uptime or top.

```csharp
    public class RequestProcessor
    {
        private static readonly Meter meter = Metric.Meter("RequestsPerSecond", Unit.Requests, TimeUnit.Seconds);

        public void ProcessRequest()
        {
            meter.Mark();
        }

        public void ProcessMultipleRequests()
        {
            int requestsToProcess = 42;
            meter.Mark(requestsToProcess);
        }
    }
```

###Timer
A timer is basically a histogram of the duration of a type of event and a meter of the rate of its occurrence.

```csharp
    private static readonly Timer timer = 
        Metric.Timer("RequestTimer",Unit.Requests, SamplingType.FavourRecent);

    public void ProcessRequest()
    {
        using(timer.NewContext())
        {
            // process the request
        }
    }
```

###Counter
A counter is a simple 64-bit integer that can be incremented and decremented.

```csharp
    public class Cache
    {
        private static readonly Counter counter = Metric.Counter("ItemsInCache", Unit.Items);

        private void AddItems(object[] items)
        {
            counter.Increment(items.Length);
        }

        private void AddItem(object item)
        {
            counter.Increment();
        }

        private void RemoveItem(object item)
        {
            counter.Decrement();
        }
    }
```


###Histogram
A Histogram measures the distribution of values in a stream of data. From the [Java library documentation](http://metrics.codahale.com/manual/core/#man-core-histograms)

> Histogram metrics allow you to measure not just easy things like the min, mean, max, and standard deviation of values, but also [quantiles](http://en.wikipedia.org/wiki/Quantile) like the median or 95th percentile.

> Traditionally, the way the median (or any other quantile) is calculated is to take the entire data set, sort it, and take the value in the middle (or 1% from the end, for the 99th percentile). This works for small data sets, or batch processing systems, but not for high-throughput, low-latency services.

> The solution for this is to sample the data as it goes through. By maintaining a small, manageable reservoir which is statistically representative of the data stream as a whole, we can quickly and easily calculate quantiles which are valid approximations of the actual quantiles. This technique is called reservoir sampling.

```csharp
    private static readonly Histogram histogram = Metric.Histogram("SearchResultSize", Unit.Items);
    public void Search(string keyword)
    {
        var results = ActualSearch(keyword);
        histogram.Update(results.Length);
    }
```

Out of the box three sampling types are provided: 
* Exponentially Decaying Reservoir - produces quantiles which are representative of (roughly) the last five minutes of data
* Uniform Reservoir - produces quantiles which are valid for the entirely of the histogram’s lifetime
* Sliding Window Reservoir - produces quantiles which are representative of the past N measurements

More information about the reservoir types can be found in the [Java library documentation](http://metrics.codahale.com/manual/core/#man-core-histograms)


###Gauge
A gauge is the simplest metric type. It represents an instantaneous value.
```csharp
    private static readonly Gauge myGauge = 
        Metric.Gauge("MyValue", ComputeMagicValue, Unit.Custom("MagicValue"));
    public static double ComputeMagicValue(){ return 42; }
```
There is also the possibility of creating a Gauge based on a performance counter.
```csharp
    private static readonly Gauge perfCounter =
       Metric.PerformanceCounter("Cpu Usage", "Processor", "% Processor Time", "_Total", Unit.Custom("%"));
```
