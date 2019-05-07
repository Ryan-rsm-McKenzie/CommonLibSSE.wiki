## Setting Up Your Environment

1. Download a copy of [SKSE64](https://skse.silverlock.org/) and [extract the folder](https://i.imgur.com/9gp8fwv.png) `skse64_X_XX_XX`. This folder will be our working directory, and all instructions will be made relative to this folder.  
2. Open up `src\skse64\skse64.sln`. This is the the solution we will use to manage and build our own projects. Don't worry if the solution complains about source control; feel free to [remove it](https://i.imgur.com/95b5KXK.png). The solution may also ask you to upgrade the SDK/toolset. Again, feel free to [upgrade them](https://i.imgur.com/jnyPSWk.png), as the SDK/toolset you use is not really important.  
3. Ensure your solution is [configured to build in _Debug_](https://i.imgur.com/AmSK7l2.png).  
4. [Disable SKSE's post-build events](https://i.imgur.com/GFcfIJT.png) by selecting all projects, right click -> _Properties_ -> _Configuration Properties_ -> _Build Events_ -> _Post-Build Event_ -> _Use In Build_ -> _**No**_. SKSE's build events are configured for their environment, however ours is different, so we won't be using them.  
    * Ensure these changes are applying to [all configurations](https://i.imgur.com/4DWpnzP.png).  
5. Select the SKSE project, click on the _Build_ tab and go ahead and [build the project](https://i.imgur.com/OyMz0X1.png). You may notice some [common warnings/errors](https://i.imgur.com/d6XxHSI.png) in your _Error List_:
    * **E0070**: This error is commonly thrown by SKSE's `STATIC_ASSERT` macro, and typically indicates that a size, or offset assert failed. Intellisense can fail to evaluate certain templated types properly, and will throw this error as a false positive while browsing, however the error should not be thrown during compilation. Feel free to [ignore this error](https://i.imgur.com/B51qts4.png).
    * **LNK4221**: This link warning indicates an unused object file, which implies certain code is completely unused by the project. In a reverse-engineered resource such as SKSE, where you won't be using everything, you can feel free to ignore this warning.  
6. Copy `src\skse64\x64\Debug\skse64_X_X_XX.dll` to your root game directory (i.e. `Skyrim Special Edition\skse64_X_X_XX.dll`). You now have a debug build of SKSE ready for developing SKSE plugins.  
7. Finally, grab a copy of [Steamless](https://github.com/atom0s/Steamless) and use it to strip Steam's anti-debug DRM from your copy of `SkyrimSE.exe`. Now you can attach a debugger to Skyrim and set breakpoints without the program crashing.

## Building Your First Plugin

1. Download the [example plugin](https://github.com/Ryan-rsm-McKenzie/ExamplePlugin-SKSE64) and [extract it](https://i.imgur.com/3enINl9.png) to `src\skse64\`.  
2. [Add the project](https://i.imgur.com/qFQwWuS.png) to the solution by selecting _File_ -> _Add_ -> _Existing Project..._  
3. Change SKSE64 to [build as a static lib](https://i.imgur.com/L0Kek6X.png) by right clicking on `skse64` in the _Solution Explorer_ and selecting _Properties_ -> _Configuration Properties_ -> _General_ -> _Project Defaults_ -> _Configuration Type_ -> _**Static library (.lib)**_  
4. Finally, select `MyFirstPlugin` from the _Solution Explorer_ and [build it](https://i.imgur.com/U4QKkXu.png).

## Debugging Your First Plugin

1. Move your plugin from `src\skse64\x64\Debug\MyFirstPlugin.dll` to `Skyrim Special Edition\Data\SKSE\Plugins\MyFirstPlugin.dll`.
2. Run `Skyrim Special Edition\skse64_loader.exe` and [attach to it](https://i.imgur.com/O7tHGL4.png) by selecting _Debug_ -> _Attach to Process..._ and choosing _SkyrimSE.exe_ from the list of [available processes](https://i.imgur.com/rG56OiW.png).
3. That's it! Your plugin is now loaded, and your debugger is attached to the process. Alternatively, you could try [setting a break point](https://i.imgur.com/DnnW9VD.png) before attaching the debugger and [step through your plugin's code](https://i.imgur.com/s1Ucs68.png).