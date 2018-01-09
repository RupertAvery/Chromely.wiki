### Creating .NET CefGlue Applications (64-bit)
1. Create .NET Console Application
2. Ensure that the build platform target is x64.
3. From project property, change "Console Application"" to "Windows Application" [Project -> Properties -> Application -> Output type: "Windows Application"].
4. Add Chromely.Unofficial.CefGlue.NetStd from [Nuget](https://www.nuget.org/packages/Chromely.Unofficial.CefGlue.NetStd/). (A warning may show, if this happens unload the project and reload.) 
5. Add Winapi from [Nuget](https://www.nuget.org/packages/WinApi/). (Ensure minimum of 4.0 version is installed that was released for .NET Standard.) 
6. Add Chromely.Core from [Nuget- beta](https://www.nuget.org/packages/Chromely.Core/0.9.0-beta01). 
7. Add Chromely.CefGlue.Winapi from [Nuget-beta](https://www.nuget.org/packages/Chromely.CefGlue.Winapi/0.9.0-beta01). 
8. Add the following code snippet to the Main function in Program.cs. 
````csharp
class Program
{
   static int Main(string[] args)
   {
      string startUrl = "www.google.com";

      ChromelyConfiguration config = ChromelyConfiguration
                                    .Create()
                                    .WithCefAppArgs(args)
                                    .WithCefHostSize(1000, 600)
                                    .WithCefStartUrl(startUrl);

     var factory = WinapiHostFactory.Init();
     using (var window = factory.CreateWindow(() => new CefGlueBrowserHost(config),
           "chromely", constructionParams: new FrameWindowConstructionParams()))
      {
         window.SetSize(config.CefHostWidth, config.CefHostHeight);
         window.CenterToScreen();
         window.Show();
         return new EventLoop().Run(window);
     }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "www.google.com"
- Centers the window 
````

9. Build the project.
10. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 (64-bit).
    * Copy all files from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all files from /Resources to appropriate bin folder - where the project exe file is located.
11. Run the built exe file.
12. If successful the following will be shown:
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/getting_started.png)

