### Note
Base CefGlue/Chromium Version
CefGlue: 59.0.3071.109
CEF:3.3071.1644.g408afd1
Chromium: 59.0.3071.109

Demos are located at: [Chromely.Demos](https://github.com/mattkol/Chromely/tree/master/Demos).
To run the Demo:
1. Downlaod all files at [CefGlue Demo](https://github.com/mattkol/Chromely/tree/master/Demos/CefGlueWin64) or  [CefSharp Demo](https://github.com/mattkol/Chromely/tree/master/Demos/CefSharpWin64).
2. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 is supported for CefGlue, for CefSharp it will be dependent on what package is installed. The demos are targeted for x64.  
    * Copy all files from /Release to the demo folder.
    * Copy all files from /Resources to demo folder.
3. Chromely uses a restful like service. To test an external dll implementing a restful service. Please see how to register an external restful service dll in :  [Register Service](https://github.com/mattkol/Chromely/blob/master/src/Demos/Chromely.CefGlue.Winapi.Demo/Program.cs). To run the demo implementation - create a folder "C:\ChromelyDlls" and copy [Chromely.Service.Demo.dll](https://github.com/mattkol/Chromely/tree/master/src/SharedDlls) to the folder.
4. Run cefglue_winapi_demo.exe or cefsharp_winapi_demo.exe

#### Chromely Demo Screenshots
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_home.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_demo.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_bound_object1.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_bound_object2.png)

![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_htmltest5.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_htmltest6.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_shaka.png)


![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_bound_object3.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_ajax1.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_ajax2.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefSharp/chromely_cefsharp_ajax3.png)

![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_home.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_demo.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_message_router1.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_message_router2.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_message_router3.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_ajax1.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_ajax2.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/CefGlue/chromely_cefglue_ajax3.png)
