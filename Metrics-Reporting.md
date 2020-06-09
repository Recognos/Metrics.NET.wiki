The Metrics.NET library provides the following out of the box implementations for reporting or visualizing metrics:

* [Http Endpoint Reports: JSON, text, charting app and custom reports](https://github.com/Recognos/Metrics.NET/wiki/Http-Endpoint-Reports)
* [Console Metrics](https://github.com/Recognos/Metrics.NET/wiki/Metrics-Reporting#console-report)
* [CSV File per Metric](https://github.com/Recognos/Metrics.NET/wiki/Metrics-Reporting#csv-file-report)
* [Human Readable text file](https://github.com/Recognos/Metrics.NET/wiki/Metrics-Reporting#human-readable-text-file)
* [Graphite](https://github.com/Recognos/Metrics.NET/wiki/Graphite-Report)
* [InfluxDb](https://github.com/Recognos/Metrics.NET/wiki/InfluxDb)
* [ElasticSearch](https://github.com/Recognos/Metrics.NET/wiki/ElasticSearch)
* [External Reporters](https://github.com/Recognos/Metrics.NET/wiki/External-Reporters)

###Console Report
Schedule a console report to be run and displayed every 10 seconds:

```csharp
Metric.Config.WithReporting(report => report
    .WithConsoleReport(TimeSpan.FromSeconds(10)));
```

###CSV File Report
Schedule a line to be appended for each metric to a csv file:

```csharp
Metric.Config.WithReporting(report => report
    .WithCSVReports(@"c:\temp\reports\", TimeSpan.FromSeconds(10)));
```

###Human Readable text file
Schedule a human readable text version of the current metrics to be written to a file every 1 minute:

```csharp
Metric.Config.WithReporting(report => report
    .WithTextFileReport(@"C:\temp\reports\metrics.txt", TimeSpan.FromMinutes(1)));
```