## Setting Up Your Environment

* Download and install the latest copy of [Visual Studio](https://visualstudio.microsoft.com/downloads/).
* Download a copy of [SKSE64](https://skse.silverlock.org/) and [extract the folder](https://i.imgur.com/9gp8fwv.png) `skse64_X_XX_XX`. This folder will be our working directory, and all instructions will be made relative to this folder.  
* Open up `src\skse64\skse64.sln`. This is the the solution we will use to manage and build our own projects. Don't worry if the solution complains about source control; feel free to [remove it](https://i.imgur.com/95b5KXK.png). The solution may also ask you to upgrade the SDK/toolset. Again, feel free to [upgrade them](https://i.imgur.com/jnyPSWk.png), as the SDK/toolset you use is not really important.  
* Ensure your solution is [configured to build in _Debug_](https://i.imgur.com/AmSK7l2.png).  
* [Disable SKSE's post-build events](https://i.imgur.com/GFcfIJT.png) by selecting all projects, right click -> _Properties_ -> _Configuration Properties_ -> _Build Events_ -> _Post-Build Event_ -> _Use In Build_ -> _**No**_. SKSE's build events are configured for their environment, however ours is different, so we won't be using them.  
    * Ensure these changes are applying to [all configurations](https://i.imgur.com/4DWpnzP.png).  
* Select the SKSE project, click on the _Build_ tab and go ahead and [build the project](https://i.imgur.com/OyMz0X1.png). You may notice some [common warnings/errors](https://i.imgur.com/d6XxHSI.png) in your _Error List_:
    * **E0070**: This error is commonly thrown by SKSE's `STATIC_ASSERT` macro, and typically indicates that a size, or offset assert failed. Intellisense can fail to evaluate certain templated types properly, and will throw this error as a false positive while browsing, however the error should not be thrown during compilation. Feel free to [ignore this error](https://i.imgur.com/B51qts4.png).
    * **LNK4221**: This link warning indicates an unused object file, which implies certain code is completely unused by the project. In a reverse-engineered resource such as SKSE, where you won't be using everything, you can feel free to ignore this warning.  
* Copy `src\skse64\x64\Debug\skse64_X_X_XX.dll` to your root game directory (i.e. `Skyrim Special Edition\skse64_X_X_XX.dll`). You now have a debug build of SKSE ready for developing SKSE plugins.  
* Finally, grab a copy of [Steamless](https://github.com/atom0s/Steamless) and use it to strip Steam's anti-debug DRM from your copy of `SkyrimSE.exe`. Now you can attach a debugger to Skyrim and set breakpoints without the program crashing.
  * Make sure to save the original executable and rename the unpacked one from `SkyrimSE.exe.unpacked.exe` to `Skyrim.exe`

## Building Your First Plugin

### SKSE

* Download the [example plugin](https://github.com/Ryan-rsm-McKenzie/ExamplePlugin-SKSE64) and [extract it](https://i.imgur.com/3enINl9.png) to `src\skse64\`.  
* [Add the project](https://i.imgur.com/qFQwWuS.png) to the solution by selecting _File_ -> _Add_ -> _Existing Project..._  
* Change SKSE64 to [build as a static lib](https://i.imgur.com/L0Kek6X.png) by right clicking on `skse64` in the _Solution Explorer_ and selecting _Properties_ -> _Configuration Properties_ -> _General_ -> _Project Defaults_ -> _Configuration Type_ -> _**Static library (.lib)**_  
* Finally, select `MyFirstPlugin` from the _Solution Explorer_ and [build it](https://i.imgur.com/U4QKkXu.png).

### CommonLibSSE

* Vcpkg is what I use to automatically manage and build all of my dependencies. If you want to manage your dependencies manually, go ahead and skip these steps.
  * Download and install [Vcpkg](https://github.com/microsoft/vcpkg).
  * Integrate vcpkg with `vcpkg integrate install`
  * Go to `triplets\community` and duplicate the file `x64-windows-static-md.cmake`. Rename it to [`x64-windows-custom.cmake`](https://i.imgur.com/zmLV4p7.png).
  * Install [Xbyak](https://github.com/herumi/xbyak) with `vcpkg install xbyak:x64-windows-custom`.
  * Install [span-lite](https://github.com/martinmoene/span-lite) with `vcpkg install span-lite:x64-windows-custom`.
* Add Skyrim: Special Edition's path as an environment variable entitled [`Skyrim64Path`](https://i.imgur.com/rR553SR.png). This should point to the folder containing the main executable ([`SkyrimSE.exe`](https://i.imgur.com/jD2MtKU.png)).
* Clone a copy of CommonLibSSE to your computer and add its path as an environment variable entitled [`CommonLibSSEPath`](https://i.imgur.com/xP7CYY3.png). This should point to the folder containing the solution file ([`CommonLibSSE .sln`](https://i.imgur.com/4nMRE7d.png)).
* Clone a copy of the [example plugin](https://github.com/Ryan-rsm-McKenzie/ExamplePlugin-CommonLibSSE) to your computer.
* Open the example plugin's solution file ([`MyFirstPlugin.sln`](https://i.imgur.com/ohDsLzn.png)) and [build it](https://i.imgur.com/goq95BB.png).

## Debugging Your First Plugin

* Move your plugin from `src\skse64\x64\Debug\MyFirstPlugin.dll` to `Skyrim Special Edition\Data\SKSE\Plugins\MyFirstPlugin.dll` (the CommonLibSSE example project does this step automatically).
* Run `Skyrim Special Edition\skse64_loader.exe` and [attach to it](https://i.imgur.com/O7tHGL4.png) by selecting _Debug_ -> _Attach to Process..._ and choosing _SkyrimSE.exe_ from the list of [available processes](https://i.imgur.com/rG56OiW.png).
* That's it! Your plugin is now loaded, and your debugger is attached to the process. Alternatively, you could try [setting a break point](https://i.imgur.com/DnnW9VD.png) before attaching the debugger and [step through your plugin's code](https://i.imgur.com/s1Ucs68.png).