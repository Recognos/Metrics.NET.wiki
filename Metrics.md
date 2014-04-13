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

##Meter

##Histogram

##Timer