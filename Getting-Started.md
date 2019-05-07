# Setting Up Your Environment

1. Download a copy of [SKSE64](https://skse.silverlock.org/) and extract the folder `skse64_X_XX_XX`. This folder will be our working directory, and all instructions will be made relative to this folder.

2. Open up `src\skse64\skse64.sln`. This is the the solution we will use to manage and build our own projects. Don't worry if the solution complains about source control; feel free to remove it. The solution may also ask you to upgrade the SDK/toolset. Again, feel free to upgrade them, as the SDK/toolset you use is not really important.

3. Ensure your solution is configured to build in _Debug_.

4. Disable SKSE's post-build events by selecting all projects, right click -> _Properties_ -> _Configuration Properties_ -> _Build Events_ -> _Post-Build Event_ -> _Use In Build_ -> _**No**_. SKSE's build events are configured for their environment, however ours is different, so we won't be using them.

5. Select the SKSE project, click on the _Build_ tab and go ahead and build the project. You may notice some common warnings/errors in your _Error List_:
    * **E0070**: This error is commonly thrown by SKSE's `STATIC_ASSERT` macro, and typically indicates that a size, or offset assert failed. Intellisense can fail to evaluate certain templated types properly, and will throw this error as a false positive while browsing, however the error should not be thrown during compilation. Feel free to ignore this error.
    * **LNK4221**: This link warning indicates an unused object file, which implies certain code is completely unused by the project. In a reverse-engineered resource such as SKSE, where you won't be using everything, you can feel free to ignore this warning.

6. Copy `src\skse64\x64\Debug\skse64_X_X_XX.dll` to your root game directory (i.e. `Skyrim Special Edition\skse64_X_X_XX.dll`). You now have a debug build of SKSE ready for developing SKSE plugins.

7. Finally, grab a copy of [Steamless](https://github.com/atom0s/Steamless) and use it to strip Steam's anti-debug DRM from your copy of `SkyrimSE.exe`. Now you can attach a debugger to Skyrim and set breakpoints without the program crashing.