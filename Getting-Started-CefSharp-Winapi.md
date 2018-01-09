### Creating .NET CefSharp Applications (64-bit)
1. Create .NET Console Application
2. Ensure that the build platform target is x64.
3. From project property, change "Console Application"" to "Windows Application" [Project -> Properties -> Application -> Output type: "Windows Application"].
4. Install CefSharp Nuget package - "Install-Package CefSharp.Common -Version 57.0.0" (Newer version too can be used.)
   * This should add all the required CefSharp libraries and required Cef files.
   * If above is not done, try step 5 otherwise move to step 6.
5. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 57 (64-bit).
    * Copy all files from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all files from /Resources to appropriate bin folder - where the project exe file is located. 
6. You may have to Unload/Load project before CefSharp libraries can be visible as references in the project.
7. Ensure Configuration is set at x64 as active platform. You may get an error: **"CefSharp.Common will work out of the box if you specify platform (x86 / x64)"** if this is not done.
8. Add Winapi from [Nuget](https://www.nuget.org/packages/WinApi/). (Ensure minimum of 4.0 version is installed that was released for .NET Standard.) 
9. Add Chromely.Core from [Nuget- beta](https://www.nuget.org/packages/Chromely.Core/0.9.0-beta01). 
10. Add Chromely.CefSharp.Winapi from [Nuget-beta](https://www.nuget.org/packages/Chromely.CefSharp.Winapi/0.9.0-beta01). 
11. Add the following code snippet to the Main function in Program.cs. 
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
     using (var window = factory.CreateWindow(() => new CefSharpBrowserHost(config),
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

12. Build the project.
13. Run the built exe file.
14. If successful the following will be shown:
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/getting_started.png)

