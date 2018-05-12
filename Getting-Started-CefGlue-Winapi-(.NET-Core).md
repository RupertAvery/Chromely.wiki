### Creating .NET Core CefGlue Applications (64-bit)
1. Create .NET Core Console Application
2. Ensure that the build platform target is x64.
3. From project property, change "Console Application"" to "Windows Application" [Project -> Properties -> Application -> Output type: "Windows Application"].
4. To ensure that all required dlls are built in the right bin folder, add the following to the project file:
````csharp
<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
````
5. Add Chromely.CefGlue.Winapi from [Nuget-prelease](https://www.nuget.org/packages/Chromely.CefGlue.Winapi). (A warning may show, if this happens unload the project and reload.) 
  - Chromely.CefGlue.Winapi has following dependencies and should be verified
    * Winapi from [Nuget](https://www.nuget.org/packages/WinApi). (Ensure minimum of 4.0 version is installed that was released for .NET Standard.) 
    * Chromely.Unofficial.CefGlue.NetStd from [Nuget](https://www.nuget.org/packages/Chromely.Unofficial.CefGlue.NetStd/).
    * Chromely.Core from [Nuget- prelease](https://www.nuget.org/packages/Chromely.Core)

6. After adding the dll references, a warning may show, if this happens unload the project and reload.
7. Add the following code snippet to the Main function in Program.cs. 
````csharp
    class Program
    {
        static int Main(string[] args)
        {
            string startUrl = "https://www.google.com/";

            ChromelyConfiguration config = ChromelyConfiguration
                                          .Create()
                                          .WithAppArgs(args)
                                          .WithHostSize(1000, 600)
                                          // The single process should only be used for debugging purpose.
                                          // For production, this should not be needed when the app is published 

                                          // Alternate approach for multi-process, is to add a subprocess application
                                          //.WithCustomSetting(CefSettingKeys.BrowserSubprocessPath, path_to_sunprocess)
                                          .WithCustomSetting(CefSettingKeys.SingleProcess, true)
                                          .WithStartUrl(startUrl);

            var factory = WinapiHostFactory.Init();
            using (var window = factory.CreateWindow(() => new CefGlueBrowserHost(config),
                  "chromely", constructionParams: new FrameWindowConstructionParams()))
            {
                window.SetSize(config.HostWidth, config.HostHeight);
                window.CenterToScreen();
                window.Show();
                return new HostEventLoop().Run(window);
            }
        }
    }
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://www.google.com/"
- Centers the window 
````

8. Build the project.
9. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 or above (64-bit) with version matching Chromely.Unofficial.CefGlue.NetStd installed.
    * Copy all **files and folders** from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all **files and folders** from /Resources to appropriate bin folder - where the project exe file is located.

    For more info on cef binaries files/folders layout, please check - [CefGlue Application Layout](CefGlue-Application-Layout).

10. Run the built dll file with F5 or "dotnet demo.dll"on cmd.
11. If successful the following will be shown:
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/getting_started.png)

## Puplishing - Creating self-contained app
The above description will create a SingleProcess chromium application. SingleProcess is not recommended for production for CEF3. To create production level app, the SingleProcess flag must be removed.

1. Below must be commented out or removed:
````csharp
   // The single process should only be used for debugging purpose.
   // For production, this should not be needed when the app is published 

   // Alternate approach for multi-process, is to add a subprocess application
   //.WithCustomSetting(CefSettingKeys.BrowserSubprocessPath, path_to_sunprocess)
   .WithCustomSetting(CefSettingKeys.SingleProcess, true)

````
2. Add platform RuntimeIdentifiers flags in the project file.
````csharp
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
    <RuntimeIdentifiers>win10-x64;ubuntu.16.10-x64</RuntimeIdentifiers>
    <Platforms>x64</Platforms>
  </PropertyGroup>

````
3. Look for online help to create .NET Core self-contained apps if needed. An example can be found [here](https://blogs.msdn.microsoft.com/luisdem/2017/03/19/net-core-1-1-how-to-publish-a-self-contained-application/).
4. See demo project [here](https://github.com/mattkol/Chromely/tree/master/src/Demos/Chromely.CefGlue.Winapi.netCoreDemo).
5. See demo binaries [here](https://github.com/mattkol/Chromely/tree/master/Demos/CefGlue_netCore_win10-x64). Would require Cef binaries to run. Please see step 12 above.

## How to Hide .NET Core Console
Launching the app using published self-contained exe will also launch the console window. One way to stop this is to use EDITBIN.EXE tool.

Using
````csharp
editbin.exe /subsystem:windows cefglue_winapi_netcoredemo.exe
````
You can see more info on this, in the following:
 - [How to..](https://stackoverflow.com/questions/45200378/how-to-hide-kestrel-console)
 - [EDITBIN Documentation](https://docs.microsoft.com/en-us/cpp/build/reference/editbin-reference)
