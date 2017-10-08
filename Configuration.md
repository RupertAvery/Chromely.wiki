Most required Cef configuration is done via [ChromelyConfiguration](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/ChromelyConfiguration.cs) class. [ChromelyConfiguration](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/ChromelyConfiguration.cs) provides default values that can be used as-is or set new properties. 

The followings are configured:
```
CefAppArgs  - Cef app arguments
CefStartUrl - Cef start url
CefHostWidth - Cef start width
CefHostHeight -  Cef start height
CefLogSeverity - Cef log severity
CefLogFile - Cef log file

Use default logger or set a new one
[Registration of custom url schemes](https://github.com/mattkol/Chromely/wiki/Custom-Scheme-Handling)
[Registration of external url schemes](External-Url-Registration)
[Registration of custom scheme handlers](https://github.com/mattkol/Chromely/wiki/Custom-Scheme-Handling)
[Registration of custom Javascript objects](Custom-Javascript-Object)
```
[ChromelyConfiguration](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/ChromelyConfiguration.cs) is fluently set.
Sample [Configuration](https://github.com/mattkol/Chromely/blob/master/src/Demos/Chromely.CefGlue.Winapi.Demo/Program.cs):
 
````csharp
ChromelyConfiguration config = ChromelyConfiguration
                              .Create()
                              .WithCefAppArgs(args)
                              .WithCefHostSize(1200, 900)
                              .WithCefLogFile("logs\\chromely.cef_new.log")
                              .WithCefStartUrl(startUrl)
                              .WithCefLogSeverity(LogSeverity.Info)
                              .UseDefaultLogger("logs\\chromely_new.log", true)
                              .RegisterSchemeHandler("http", "chromely.com", new CefGlueSchemeHandlerFactory());
````