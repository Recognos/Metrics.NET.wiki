# Gauges

A gauge is the simplest metric type. It represents an instantaneous value.

The basic gauge is created from a function that returns a double value:

```csharp
    // gauge from Func<double>
    Metric.Gauge("MyValue", () => ComputeMagicValue(), Unit.Items);
```

There is also the possibility to create a Gauge based on a performance counter.

```csharp
    Metric.PerformanceCounter("CPU Usage", "Processor", "% Processor Time", "_Total", Unit.Custom("%"));
```

For advanced scenarios, the library also provides a DerivedGauge, which represents a Gauge that derives its value from another Gauge:

```csharp
    // transforming a value in bytes in kilobytes
    Metric.Advanced.Gauge("Kbytes gauge", () => new DerivedGauge(gaugeReturningValueInBytes, v => v / 1024.0 ), Unit.KiloBytes);
```