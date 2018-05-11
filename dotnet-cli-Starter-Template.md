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

4. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 or above (64-bit) with version matching Chromely.Unofficial.CefGlue.NetStd installed.
    * Copy all files from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all files from /Resources to appropriate bin folder - where the project exe file is located.

3. Start application.
````csharp
dotnet run
````
