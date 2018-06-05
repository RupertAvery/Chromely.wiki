### dotnet cli Starter Template (64-bit)
1. Download template. Create an empty folder for the project and install.
````csharp
mkdir projectname
cd projectname
dotnet new chromelywin 

[If chromelywin is not available, please install with - 
   dotnet new -i "Chromely.CefGlue.Win.Template::*"
   if successful, run "dotnet new chromelywin" again.
]

````

2. Restore references.
````csharp
dotnet restore
````

3. Build project.
````csharp
dotnet build
````

4. Get Cef binaries.
````csharp
dotnet chromelycef.dll download v65 --cpu=x64 --dest="bin\Debug\netcoreapp2.1"

[For more options of  chromelycef.dll use- 
   dotnet chromelycef.dll download -h
]
````

5. **From Chromely.CefGlue.Winapi version 65 and upward, this should not be needed anymore. Unless step 4 fails.**

Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 or above (64-bit) with version matching Chromely.Unofficial.CefGlue.NetStd installed.
    * Copy all **files and folders** from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all **files and folders** from /Resources to appropriate bin folder - where the project exe file is located.
  
   For more info on cef binaries files/folders layout, please check - [CefGlue Application Layout](CefGlue-Application-Layout).
    
6. Start application.
````csharp
dotnet run
````

#### Notes
1. The template is configured to run as a Single Process Cef application.
2. To change to Multi Process the project can be published as self-contained application. For more info check [Getting Started CefGlue Winapi (.NET-Core)](https://github.com/mattkol/Chromely/wiki/Getting-Started-CefGlue-Winapi-(.NET-Core)).