### Use cases

_Not all use cases are implemented yet as of 28 Apr 2025._

_Based on #3 discussion_

|   |Target type|Executed in terminal| Executed from explorer<br>(visibility)|Shim type|MkShim args|Shim args    |Shim waits for target |Status|
|---|---        |---                 |---                                    |---      |---        |---          |---                   |---|
|1  |win        | returns immediately| target UI                             |win      |           |             |yes                   |implemented
|2  |console    | waits for target   | target console                        |console  |           |             |yes                   |implemented
|3  |win        | returns immediately| target UI                             |console  |--app:console  |--mkshim-exit|no                    |planned
|4  |win        | waits for target   | target UI, shim console               |console  |--app:console  |             |yes                   |planned
|5  |console    | returns immediately| target console                        |win      |--app:win      |--mkshim-exit|no                    |planned
|6  |console    | returns immediately| target console                        |win      |--app:win      |             |yes                   |planned

The column 'Shim waits for target' is important for understanding what to expect when executing the shim with `Process.Start(...)`.

- 1-2<br>
    Repeats the default target application behaviour 
- 4<br>
    Useful for executing UI applications from the terminal or batch files 
- 5-6<br>
    Not very useful, but allows executing the target apps from the batch file without waiting for the target app to exit.
- 3<br>
    Not useful at all. The same outcome can be achieved with the case \#1

---

Planned features for achieving the usecases above:
- Allow forcing the shim type:
  - `--app:win` CLI param: force to be non-console; Will effectively kill the `--no-console` switch
  - `--app:console` CLI param: force to be non-console
  - `--app:auto`: adhere to the target app type
     This is the default value if `--app` is not specified. 
