Frame handling allows developers to have access to the application browser and frames (**iframe**) objects, and with that JavaScript methods defined in the renderer can be executed from the browser.

To do that easily, a static helper class is provided - [CefSharp FrameHanlder](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefSharp.Winapi/FrameHandler.cs) or [CefGlue FrameHandler](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefGlue.Winapi/FrameHandler.cs).

There 3 main methods provided:
* **GetMainFrame**
* **GetFrame** - requires the name of the frame as parameter.
* **GetBrowser**

To get the frame name, the developer will have to declare that in the **iframe** object.

````javascript
  <iframe id="demoframe" name="alldemoframe" .. />
  </div>
````
#### Executing JavaScript with CefSharp Apps
````csharp
  IFrame frame = FrameHandler.GetFrame(frameName);
  frame.ExecuteJavaScriptAsync(script);
````
#### Evaluating JavaScript with CefSharp Apps
````csharp
  IFrame frame = FrameHandler.GetFrame(frameName);
  Task<JavascriptResponse> javascriptResponse = frame.EvaluateScriptAsync(script);
  javascriptResponse.Wait();
````

#### Executing JavaScript with CefGlue Apps
````csharp
IFrame frame = FrameHandler.GetFrame(frameName);
frame.ExecuteJavaScript(script, null, 0);
````
For demo please see [CefSharp Apps](https://github.com/mattkol/Chromely/blob/master/src/Demos/Chromely.CefSharp.Winapi.Demo/Controllers/ExecuteJavaScriptDemoController.cs) and [CefGlue Apps](https://github.com/mattkol/Chromely/blob/master/src/Demos/Chromely.CefGlue.Winapi.Demo/Controllers/ExecuteJavaScriptDemoController.cs).