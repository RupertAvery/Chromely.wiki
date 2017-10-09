Chromely is a lightweight framework for building HTML5 Desktop applications using embedded chromium (Cef) via CefGlue or CefSharp using native GUI APIs.

To build a Chromely application, the following are required:
* Visual Studio - 2017 (and higher) is preferred for ease use of .NET Standard libraries.
* CefGlue or CefSharp Nuget libraries. For CefGlue Linux application CefGlue must be a .NET Standard or .NET Core library. Chromely.Unofficial.CefGlue.NetStd can be used for both Windows and Linux applications. Chromely.Unofficial.CefGlue.NetStd can be downloaded from here but also on Nuget.
* WinApi on Nuget if building Windows applications.
* Chromely.Core library.
* Chromely.CefGlue.Winapi, Chromely.CefSharp.Winapi or Chromely.CefGlue.Gtk ( depending on what application is being built).
* Appropriate Cef binaries - either Windows or Linux

*** Please see more info on packages below on Chromely libraries.

To learn about how to build specfic applications:

* [Getting Started - CefGlue Winapi](Getting-Started-CefGlue-Winapi)
* [Getting Started - CefSharp Winapi](Getting-Started-CefSharp-Winapi)
* [Getting Started - CefGlue Gtk](Getting-Started-CefGlue-Gtk)


#### Packages
| Project | Framework| Comment |
| :---         |     :---      | :--- |
| Chromely.Unofficial.CefGlue.NetStd   | .NET Standard    | *** Unofficial port of Xilium.CefGlue. Available on [Nuget](https://www.nuget.org/packages/Chromely.Unofficial.CefGlue.NetStd/).    |
| Chromely.Core    | .NET Standard       |   The core library required to build either a Chromely CefSharp or Chromely CefGlue apps.    |
| Chromely.CefGlue.Winapi    | .NET Standard        | Chromely CefGlue implementation library - this is in .NET Standard as it can be used in both .NET (Win) and .NET Core (Win, Linux)     |
| Chromely.CefSharp.Winapi     | .NET       | Chromely CefSharp implementation is only for .NET     |