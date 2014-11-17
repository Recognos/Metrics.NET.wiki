###Http with Charting App
Start a HttpListener that will serve the visualization app and json & text

```csharp
    Metric.Config.WithHttpEndpoint("http://localhost:1234/");
```

Run app and open http://localhost:1234/ in a browser.
If you are using NancyFx see [Nancy Adapter](https://github.com/etishor/Metrics.NET/wiki/NancyFX-Metrics-Adapter)

The visualization app is now available at [Metrics.NET.FlotVisualization](https://github.com/etishor/Metrics.NET.FlotVisualization). 

###Console Report
Schedule a console report to be run and displayed every 10 seconds:

```csharp
Metric.Config.WithReporting(report => report
    .WithConsoleReport(TimeSpan.FromSeconds(30));
```

###CSV File Report
Schedule a line to be appended for each metric to a csv file:

```csharp
Metric.Config.WithReporting(report => report
    .WithCSVReports(@"c:\temp\reports\", TimeSpan.FromSeconds(10));
```

###Human Readable text file
Schedule a human readable text repot to be appended to a file every 30 seconds

```csharp
Metric.Config.WithReporting(report => report
    .WithTextFileReport(@"C:\temp\reports\metrics.txt", TimeSpan.FromSeconds(10));
```