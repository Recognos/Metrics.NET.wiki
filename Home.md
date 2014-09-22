The Metrics.NET library provides a way of instrumenting applications with custom metrics (timers, histograms, counters etc) that can be reported in various ways and can provide insights on what is happening inside a running application.

###Installation

The library and the adapters are available on NuGet:

```
    Install-Package Metrics.NET
    Install-Package NancyFx.Metrics
    Install-Package Owin.Metrics
```

###Configuration
```csharp
using Metrics;

Metric.Config
    .WithHttpEndpoint("http://localhost:1234/")
    .WithAllCounters()
    .WithReporting(config => config
        .WithConsoleReport(TimeSpan.FromSeconds(30))
        .WithCSVReports(@"c:\temp\reports\", TimeSpan.FromSeconds(10))
        .WithTextFileReport(@"C:\temp\reports\metrics.txt", TimeSpan.FromSeconds(10))
    );
```

###App.Config settings
```xml
<!-- Completely disable all metrics -->
<add key="Metrics.CompetelyDisableMetrics" value="true"/>

<!-- Equivalent of calling Metric.Config.WithHttpEndpoint("http://localhost:1234/") -->
<add key="Metrics.HttpListener.HttpUriPrefix" value="http://localhost:1234/"/>

<!-- Equivalent of calling 
Metric.Config.WithReporting(config => 
config.WithCSVReports(@"..\MetricsCSV\", TimeSpan.FromSeconds(10))
-->
<add key="Metrics.CSV.Path" value="..\MetricsCSV\"/>
<add key="Metrics.CSV.Interval.Seconds" value="10"/>
```

###Documentation

* [Available Metrics](https://github.com/etishor/Metrics.NET/wiki/Available-Metrics)
* [Health Checks](https://github.com/etishor/Metrics.NET/wiki/Health-Checks)
* [Metric Visualization](https://github.com/etishor/Metrics.NET/wiki/Metrics-Visualization)
* [NancyFx Adapter](https://github.com/etishor/Metrics.NET/wiki/NancyFX-Metrics-Adapter)
* [Owin Adapter](https://github.com/etishor/Metrics.NET/wiki/OWIN-Metrics-Adapter)

The sample folder in the repository contains some usage samples.

