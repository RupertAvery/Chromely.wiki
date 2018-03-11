Start url can be set in 3 different ways: Using real website url, loading files with custom resource handling and using file protocol (**file:///**). 

 ````csharp
/*
* Start url (load html) options:
*/

// Options 1 - real standard urls 
string startUrl = "https://google.com";

// Options 2 - using local resource file handling with default local scheme handler 
// Requires - (sample) UseDefaultResourceSchemeHandler("local", string.Empty)
string startUrl = "local://app/chromely.html";

// Options 3 - using file protocol - using default scheme handler for Ajax/Http requests
// Requires - (sample) UseDefaultHttpSchemeHandler("http", "chromely.com")
string appDirectory = AppDomain.CurrentDomain.BaseDirectory;
string startUrl = string.Format("file:///{0}app/chromely_with_ajax.html", appDirectory);
 ````
### Real Website Url
This will launch actual website url. This may not necessarily be commonly used as Chromely is focused on loading local HTML5 files for Single Page Applications. This url should also be of scheme and domain combination that is not registered as external url scheme. For external url scheme registration, please [see](https://github.com/mattkol/Chromely/wiki/External-Url-Registration).

### Local Resource Loading with a Custom Scheme Handler
This is the preferred way of loading local HTML5 files. 
<br/><br/>
This will require:
- creating custom local resource scheme handling. Please see samples - [CefSharp](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefSharp.Winapi/Browser/Handlers/CefSharpResourceSchemeHandler.cs), [CefGlue](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefGlue.Winapi/Browser/Handlers/CefGlueResourceSchemeHandler.cs).
- registering default scheme handler or registering a new one.


### File Protocol
Local HTML5 files can also be loaded using file protocol (**file:///**). Using file protocol (**file:///**) is discouraged for security reasons. One issue might be Cross-Origin domain. Although not the preferred way, it is useful if HTML/Ajax XHR requests are required. 
<br/><br/>
This will require:
- creating custom http scheme handling. Please see samples - [CefSharp](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefSharp.Winapi/Browser/Handlers/CefSharpHttpSchemeHandler.cs), [CefGlue](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefGlue.Winapi/Browser/Handlers/CefGlueHttpSchemeHandler.cs).
- registering default scheme handler or registering a new one.