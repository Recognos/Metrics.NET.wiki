##What it does?
Metrics.NET is a library of tools for measuring various run-time aspects of an application.

It can measure things like how long requests take, how often errors occur, how many items are in a cache and how often the cache is hit and many other measurable things.

One of the main goals of the library is to have a minimal impact on the measured application, while at the same time making it easy to capture the desired metrics. A lot of effort has been invested in making the public API as simple and intuitive as possible.

##Who is it for?
[Developers](https://www.youtube.com/watch?v=8To-6VIJZRE) that want to see what is happening inside their systems at run-time. 

Any application, from a long running service to a console app can benefit from measuring what is happening while they are running. 

##Getting Started
To start using the library, install the [Metrics.NET](https://www.nuget.org/packages/Metrics.NET/) NuGet package, using the package management UI or from the package management console run:

    Install-Package Metrics.NET

Add the following Metrics.NET configuration code somewhere in the initialization section of your application:

```csharp
using Metrics;

Metric.Config
    .WithHttpEndpoint("http://localhost:1234/")
    .WithAllCounters();
```

Run the application and point a web browser to http://localhost:1234/ 

The Metrics Visualization App should already have a number of Gauges that are captured from various performance counters.

##Documentation

* [Available Metrics](https://github.com/etishor/Metrics.NET/wiki/Available-Metrics)
* [Health Checks](https://github.com/etishor/Metrics.NET/wiki/Health-Checks)
* [Metric Visualization](https://github.com/etishor/Metrics.NET/wiki/Metrics-Visualization)
* [NancyFx Adapter](https://github.com/etishor/Metrics.NET/wiki/NancyFX-Metrics-Adapter)
* [Owin Adapter](https://github.com/etishor/Metrics.NET/wiki/OWIN-Metrics-Adapter)

The [Samples](https://github.com/etishor/Metrics.NET/tree/master/Samples) folder in the repository contains some usage samples.