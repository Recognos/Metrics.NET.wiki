##Gauge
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

##Counter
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

##Meter
A meter measures the rate at which an event occurs. From the original library [documentation](http://metrics.codahale.com/manual/core/#man-core-meters):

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
##Histogram

##Timer