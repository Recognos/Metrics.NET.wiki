###Http Endpoint Reports

Metrics.NET comes with the ability to serve metrics through HTTP endpoints.

To start a HttpListener:

```csharp
Metric.Config.WithHttpEndpoint("http://localhost:1234/");
```
Run app and open http://localhost:1234/ in a browser. 

If you are using NancyFx see [Nancy Adapter](https://github.com/Recognos/Metrics.NET/wiki/Nancy-Metrics-Adapter) .

If you are hosting your app inside IIS or any OWIN compatible server, [OWIN Adapter](https://github.com/Recognos/Metrics.NET/wiki/OWIN-Metrics-Adapter) is a much better option.

### Default Endpoints

By default, Metrics.NET will serve the visualization app and json & text reports along with a health status report.

JSON metrics are available at /v2/json (latest version with context support) or /v1/json (initial version, without any context support). /json will provide /v1/json or /v2/json depending on the accepted mime types defined in the accept header of the request. Human readable text metrics are available at /text. The health status is accessible at /health or /v1/health.

The visualization app is now available at [Metrics.NET.FlotVisualization](https://github.com/etishor/Metrics.NET.FlotVisualization). 

### Custom Endpoints (prerelease)

Endpoints that serve metrics in custom formats can also be configured by chaining calls to `MetricsEndpointReports.WithEndpointReport`

```csharp
Metric.Config.WithHttpEndpoint("http://localhost:1234/", config => config
    .WithEndpointReport("/sample", (d, h, c) => new MetricsEndpointResponse("sample", "text/plain")));
```

A simple way to build a new reporter is to provide an extension method for `MetricsEndpointReports`, which internally calls `MetricsEndpointReports.WithEndpointReport`. Then you can simply configure as follows, without needing to build the response factory inside the configuration block:

```csharp
Metric.Config.WithHttpEndpoint("http://localhost:1234/", config => config
    .WithMyCustomEndpointReport("/sample"/* any other parameters */));
```