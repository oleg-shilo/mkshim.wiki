### Use cases

_Not all use cases are implemented yet as of 28 Apr 2025._

_Based on #3 discussion_

|   |Target type|Executed in terminal<br>(waits for target)| Executed from explorer<br>(visibility)|Shim type|MkShim args|Shim args    |Shim waits for target |Status|
|---|---        |---   |---                                    |---      |---        |---          |---                   |---|
|1  |win        | no   | target UI                             |win      |           |             |yes                   |done
|2  |console    | yes  | target console                        |console  |           |             |yes                   |done
|3  |win        | no   | target UI                             |console  |--console  |--mkshim-exit|no                    |planned
|4  |win        | yes  | target UI, shim console               |console  |--console  |             |yes                   |planned
|4.1|win        | yes  | target UI                             |console  |--console-hidden  |             |yes                   |planned
|5  |console    | no   | target console                        |win      |--win      |--mkshim-exit|no                    |planned
|6  |console    | no   | target console                        |win      |--win      |             |yes                   |planned

_Note \#4.1 is a special case, which simply allows shims for Windows (GUI) applications to be executed without showing the console window. In all other aspects, this case is fully identical to \#4._ 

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
  - `--win` CLI param: force to be non-console; Will effectively kill the `--no-console` switch
  - `--console` CLI param: force to be non-console
  - &lt;default&gt;: adhere to the target app type
