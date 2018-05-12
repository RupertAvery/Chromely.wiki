### CefGlue Application Layout

Note: This description is for 64-bit. The guide will also work for 32-bit - the right binaries need to be downloaded.

After the project is built, to run successfully the Cef binaries need to be downloaded. Please follow these steps.

1.  Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 or 
    above (64-bit) with version matching Chromely.Unofficial.CefGlue.NetStd installed.
    For instance Chromely.Unofficial.CefGlue.NetStd is 64.0.3282.119 will require 
    cef_binary_3.3282.1741.gcd94615_windows64_minimal.

    | Chromely.Unofficial.CefGlue.NetStd Version | Required Cef Binary Version |
    | :---         | :--- |
    | 64.0.3282.119    | 3.3282.1741.gcd94615 |

2.  * Copy all **files and folders** from /Release to the appropriate bin folder - where the project exe file is 
      located.
    * Copy all **files and folders** from /Resources to appropriate bin folder - where the project exe file is located.

3.  After merge of the Release and Resources contents, the folder layout should look like this: 

     ![](https://github.com/mattkol/Chromely/blob/master/Screenshots/cef_merged_binaries.png)

4.  The final application layout will look like this: 

     ![](https://github.com/mattkol/Chromely/blob/master/Screenshots/cefglue_binaries.png)