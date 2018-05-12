### Creating .NET CefGlue Applications (64-bit)
1. Create .NET Console Application
2. Ensure that the build platform target is x64.
3. From project property, change "Console Application"" to "Windows Application" [Project -> Properties -> Application -> Output type: "Windows Application"].
4. Add Chromely.CefGlue.Winapi from [Nuget-prelease](https://www.nuget.org/packages/Chromely.CefGlue.Winapi). (A warning may show, if this happens unload the project and reload.) 
  - Chromely.CefGlue.Winapi has following dependencies and should be verified
    * Winapi from [Nuget](https://www.nuget.org/packages/WinApi). (Ensure minimum of 4.0 version is installed that was released for .NET Standard.) 
    * Chromely.Unofficial.CefGlue.NetStd from [Nuget](https://www.nuget.org/packages/Chromely.Unofficial.CefGlue.NetStd/).
    * Chromely.Core from [Nuget- prelease](https://www.nuget.org/packages/Chromely.Core)
5. Add the following code snippet to the Main function in Program.cs. 
````csharp
class Program
{
   static int Main(string[] args)
   {
      string startUrl = "https://google.com";

      ChromelyConfiguration config = ChromelyConfiguration
                                    .Create()
                                    .WitAppArgs(args)
                                    .WithHostSize(1000, 600)
                                    .WithStartUrl(startUrl);

     var factory = WinapiHostFactory.Init();
     using (var window = factory.CreateWindow(() => new CefGlueBrowserHost(config),
           "chromely", constructionParams: new FrameWindowConstructionParams()))
      {
         window.SetSize(config.HostWidth, config.HostHeight);
         window.CenterToScreen();
         window.Show();
         return new EventLoop().Run(window);
     }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://google.com"
- Centers the window 
````

6. Build the project.
7. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 or above (64-bit) with version matching Chromely.Unofficial.CefGlue.NetStd installed.
    * Copy all **files and folders** from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all **files and folders** from /Resources to appropriate bin folder - where the project exe file is located.

    For more info on cef binaries files/folders layout, please check - [CefGlue Application Layout](CefGlue-Application-Layout).

8. Run the built exe file.
9. If successful the following will be shown:
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/getting_started.png)

