## Maze Tracer

The development environment consists of:

1. Visual Studio 2010
2. [Pin SDK](https://software.intel.com/en-us/articles/pin-a-binary-instrumentation-tool-downloads) (v2.14 kit 71293)
    - the Pin SDK must be installed into `[source dir]/Pin` and include at minimum `ia32`, `intel64` and `source` directories
3. Python 2.7

Currently, the `Release` profile is the only one that was setup and should be able to build the final `Tracer`. The most tested build profile is for the 32 bit arch, while x64 profile exists too, but it was not extensively tested.

## MazeUI

The UI is an IDAPython plugin.

Dependencies:

* Sark

## Source structure

```
+ MazeWalker
  |
   - - - MazeTracer
     |
      - - - Pin - PIN's files must be extracted here.
     |
      - - - PyScripts - API analysis scripts that are loaded during sample analysis
     |
      - - - src - actual monitoring code
  |
   - - - MazeUI - IDA Python plugin to load the MazeTracer results into IDA
```