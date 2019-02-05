### Requirements
To run the ChromelyAngularCefGlue demo application, the following are required:
* Visual Studio 2017 is preferred. Recent older versions like 2015 should work too but not supported.
* Node.js (npm) installed on your system.

### Setup Instructions
1. Download the [Chromely Angular, React, Vue SPA apps templates and samples
](https://github.com/chromelyapps/angular-react-vue)
2. Within the src folder you can find the different demo applications.
3. Browse to `ChromelyAngularCefGlue\angularapp\` with your favourite command line terminal.
4. Run `npm install`
5. After npm is ready and has installed all dependencies you can open up Visual Studio.
6. Ensure that the build platform target is x64.
7. Set the ChromelyAngularCefGlue project as the main startup project. You can achieve this by right clicking on the project and choose `Set as StartUp Project`
8. Build the solution, this will create the necessary directory structure for the next step.
9. Because this demo is running on CefGlue version 64.0.0.0, you will need to download and add the CEF binaries yourself. See [CefGlue Application Layout](https://github.com/chromelyapps/Chromely/wiki/CefGlue-Application-Layout)
10. After the previous step you are now ready to build/debug the demo application.

### Demo Screenshots
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/angular/info.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/angular/demo_panel.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/angular/message_router.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/angular/http_get.png)
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/angular/http_post.png)
