Most of MkShim functionality is straightforward. However, the combination of the application type (console vs window/GUI) of the shim and the target application requires special consideration as it has a significant impact on the UX.

### Background

On Windows, every executable can be of one a two possible application types `console` and `windows_GUI`. This information is stored in the executable file PE  (Portable Executable) header 'subsystem'. 
It is important because the behaviour of these two types of applications is quite different.

- `console` 

  The application usually has no GUI. And it always has the console window created by the OS and attached to the application process just before the process starts the execution of the exe's application code. 
  If the application is started from the terminal (e.g. cmd.exe), the OS detects it and uses the terminal console window instead of creating a new one.
  When the application is executed from the terminal, it waits until the application finishes before returning control to the terminal. 
  If the application is started by another `window` process (e.g. explorer.exe on double-click), then the OS always creates a new console window. Even if the application has its own or a child process GUI. IE if you start a batch file that simply runs `notepad.exe`. You will see both the console window and Notepad GUI.

- `windows_gui`

   The application usually has GUI. It has no console window attached unless the exe application code specifically creates a console. 
   When the application is executed from the terminal, the OS starts the application process and immediately returns control to the terminal.
 
The way the OS executes applications and manages control cannot be changed (even though there are some workarounds). Thus, this OS behaviour represents some challenges with the scenarios requiring execution of `window` applications from a terminal, with waiting before proceeding further. IE executing 7z GUI application from the batch file or terminal.

MkShim allows some flexibility in configuring application types for the shim to be built by controlling the shim application type independently from the target application type. This topic is fully covered in the next section.

### Use cases

MkShim allows precise control over the shim application type:
  - `--win` CLI param: force to be non-console; Will effectively kill the `--no-console` switch
  - `--console` CLI param: force to be non-console
  - &lt;default&gt;: adhere to the target app type

The table below captures all possible combinations of the shim and target application types as well as the scenarios when these combinations can be useful.

_The use-cases are based on #3 discussion_

|   |Target type|Executed in terminal<br>(waits for target)| Executed from explorer<br>(target visibility)|Shim type|MkShim args|Shim args    |Shim waits for target |
|---|---        |---   |---           |---      |---              |---          |---                   
|1  |win        | no   | UI           |win      |                 |             |yes                   
|2  |console    | yes  | console      |console  |                 |             |yes                   
|3  |win        | no   | UI           |console  |--console        |--mkshim-exit|no                    
|4  |win        | yes  | UI, console  |console  |--console        |             |yes                   
|4.1|win        | yes  | UI           |console  |--console-hidden |             |yes                   
|5  |console    | no   | console      |win      |--win            |--mkshim-exit|no                    
|6  |console    | no   | console      |win      |--win            |             |yes                   

_Note \#4.1 is a special case, which simply allows shims for Windows (GUI) applications to be executed without showing the console window. In all other aspects, this case is fully identical to \#4._ 

The column 'Shim waits for target' is important for understanding what to expect when executing the shim with `Process.Start(...)`.

- 1-2<br>
    Repeats the default target application behaviour 
- 4<br>
    Useful for executing UI applications from the terminal or batch files 
- 5-6<br>
    Not particularly useful, but may still be useful for some exotic scenarios. It allows executing the target apps from the batch file without waiting for the target app to exit.
- 3<br>
    Not useful at all. The same outcome can be achieved with the case \#1

