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