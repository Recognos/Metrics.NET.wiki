_Sending Metrics to InfluxDb is a new feature and should be considered alpha quality. Any feedback will be appreciated._

The Metrics.NET library also implements a InfluxdbReport which allows your application to constantly push metric values into a [InfluxDb](http://influxdb.com/) database:

```csharp
Metric.Config.WithReporting(report => report
    .WithInfluxDb("192.168.1.8", 8086, "admin", "admin", "metrics", TimeSpan.FromSeconds(1))
```
