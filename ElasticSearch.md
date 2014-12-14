_Sending Metrics to ElasticSearch is a new feature and should be considered Work in Progress and alpha quality. Any feedback will be appreciated._

The Metrics.NET library also implements a ElasticSearchReport which allows your application to constantly push metric values to an ElasticSearch cluster:

```csharp
Metric.Config.WithReporting(report => report
    .WithElasticSearch("192.168.1.8", 9200, "metrics", TimeSpan.FromSeconds(1))    
```