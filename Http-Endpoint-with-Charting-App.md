###Http Endpoint with Charting App
Start a HttpListener that will serve the visualization app and json & text

```csharp
Metric.Config.WithHttpEndpoint("http://localhost:1234/");
```

Run app and open http://localhost:1234/ in a browser. 
JSON metrics are available at /v2/json (latest version with context support) or /v1/json (initial version, without any context support). Human readable text metrics are available at /text.

If you are using NancyFx see [Nancy Adapter](https://github.com/etishor/Metrics.NET/wiki/NancyFX-Metrics-Adapter)

The visualization app is now available at [Metrics.NET.FlotVisualization](https://github.com/etishor/Metrics.NET.FlotVisualization). 
