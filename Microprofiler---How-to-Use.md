The Microprofiler can be used to time cpu/gpu operations and find performance bottlenecks in order to do optimizations. It can be used on PC, Android, Xbox, IOS and MacOS.

**Features**
* Scoped  C++ Timers to time code within a scope.
* A dedicated GpuProfiler.
* Various Modes to visualize profile data like bars, histograms, timers and graphs.
* Dump functionality to write/save profile logs to disk and view them as html documents.

**How to Enable**
* Go to IProfiler.h and set #define PROFILE_ENABLE 1 on line number 4.
* In the application, call initProfiler() during initialization.
* Use toggleProfiler() to turn the profiler on/off.
* Draw the profiler visualizations using cmdDrawProfiler().
* Call flipProfiler() to update the profiler at the end of all drawing done in a frame.
* Remember to use unloadProfiler() at application unload/exit.

**How to Use**
* The profiler comes with three modes. Timer, Plot and Detailed mode.
* Timer Mode Displays all timers that are added to the application. It also displays GPU times calculated by the dedicated GpuProfiler.
![MP_Timer_01](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/MicroProfiler/MP_Timer_01.PNG)
* Notice that times that are more than 50% and 30% of the reference times are colored red and yellow respectively.
* The coloring helps identify the time-taking culprits at a glance.
* The 50% and 30% thresholds can be changed from #define CRITICAL_COLOR_THRESHOLD and #define WARNING_COLOR_THRESHOLD in ProfilerWidgetsUI.cpp.
* Plot Mode allows to visualize the spikes and relative behaviors of each timer.
![MP_Plot_01](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/MicroProfiler/MP_Plot_01.PNG)
* The timers can be selected and deselected for clarity.
* The amount of frames displayed in this mode can be changed by #define FRAME_HISTORY_LEN in ProfilerWidgetsUI.cpp. 
* Changing the reference time option allows to zoom/un-zoom on the plots.
![Zoom](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/MicroProfiler/Zoom.PNG)
![UnZoom](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/MicroProfiler/UnZoom.PNG)
* Detailed Mode is used to visualize a timeline dump of frames.
![MP_Detailed_02](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/MicroProfiler/MP_Detailed_02.PNG)
* This can be very useful in locating blocks and any misc time that is lost due to poor synchronization.
* First, select Dump Frames to Detailed View to show desired number of frames.
* To enable a detail tool-tip of a timer like shown in the image above, just hover over any text in detail mode.
* Finally, frames can be dumped to disk in Timer and Plot Modes and visualized in an html editor like chrome or firefox. The files are dumped into the .exe location of the application.