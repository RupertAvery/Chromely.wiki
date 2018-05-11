Chromely is a lightweight framework for building HTML5 Desktop applications using embedded chromium (Cef) via CefGlue or CefSharp using native GUI APIs.

To build a Chromely application, the following are required:
* Visual Studio - 2017 is preferred for ease use of .NET Standard libraries. Recent older versions like 2015 too should work.
* For CefSharp applications - CefSharp Nuget packages. Chromely targets native GUI APIs, so CefSharp.Common should be sufficient. Unless, this is changed, required Cef shared libraries and files will also be added to the project from Nuget.
* For CefGlue applications - CefGlue Nuget packages. For CefGlue Linux applications, CefGlue packages must be a .NET Standard or .NET Core library. Chromely.Unofficial.CefGlue.NetStd can be used for both Windows and Linux applications. Chromely.Unofficial.CefGlue.NetStd can be downloaded from [here](https://github.com/mattkol/Chromely/tree/master/binaries) but also on [Nuget](https://www.nuget.org/packages/Chromely.Unofficial.CefGlue.NetStd/).
* [WinApi](https://www.nuget.org/packages/WinApi) on Nuget.
* Chromely.Core library.
* Chromely.CefGlue.Winapi, Chromely.CefSharp.Winapi or Chromely.CefGlue.Gtk ( depending on what application is being built).
* Appropriate Cef binaries - either Windows or Linux, x32 or x64 from Cef [download page](http://opensource.spotify.com/cefbuilds/index.html).

*** Please see more info on packages below on Chromely libraries.  All Chromely packages can be downloaded [here](https://github.com/mattkol/Chromely/tree/master/binaries).

To learn more about how to build specific applications:

* [Getting Started - dotnet cli Starter Template](dotnet-cli-Starter-Template)
* [Getting Started - CefGlue Winapi](Getting-Started-CefGlue-Winapi)
* [Getting Started - CefGlue Winapi (.Net Core)](https://github.com/mattkol/Chromely/wiki/Getting-Started-CefGlue-Winapi-(.NET-Core))
* [Getting Started - CefSharp Winapi](Getting-Started-CefSharp-Winapi)
* [Getting Started - CefGlue Gtk (Win)](Getting-Started-CefGlue-Gtk-(Win))
* [Getting Started - CefGlue Gtk (Linux)](Getting-Started-CefGlue-Gtk-(Linux))


#### Chromely Packages
| Project | Framework| Comment |
| :---         |     :---      | :--- |
| Chromely.Unofficial.CefGlue.NetStd   | .NET Standard    | *** Unofficial port of Xilium.CefGlue. Available on [Nuget](https://www.nuget.org/packages/Chromely.Unofficial.CefGlue.NetStd/).    |
| Chromely.Core    | .NET Standard       |   The core library required to build either a Chromely CefSharp or Chromely CefGlue apps.    |
| Chromely.CefGlue.Winapi    | .NET Standard        | Chromely CefGlue implementation library - this is in .NET Standard as it can be used in both .NET (Win) and .NET Core (Win, Linux)     |
| Chromely.CefSharp.Winapi     | .NET       | Chromely CefSharp implementation is only for .NET     |
| Chromely.CefGlue.Gtk    | .NET Standard        | Chromely CefGlue implementation library - this is in .NET Standard as it can be used in both .NET (Win) and .NET Core (Win, Linux)     |