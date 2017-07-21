## System API Monitor

System APIs play an important role during malware analysis:

- knowing runtime parameters introduces more clues into the analysis process, making it more efficient. 
- the ability to influence the parameters brings more control over the sample execution. In cases of analysis evasion, editing the parameters and post API call results will be a necessary step before the analysis could be finished.

### Issues with other tools

Going over existing solutions for API monitoring, I found several short-commings that I've tried to solve in `MazeWalker`.

#### Inline hooking

Some malware families will try to detect the presence of the hook and will refuse to continue the execution.

#### Extencibility

Many API monitoring solutions implement the monitoring with the help of native language where you must compile your monitor logic before it can be used and you also must decide before head what API to hook. Such approach makes it difficult to create ad-hock monitoring, alter existing implementation - in short - time consuming and not dynamic enough. 

### MazeWalker implementation

API monitor was designed to be agnostic to what API the researcher wants to monitor in any given moment. The framework also eliminates the need to recompile anything once new API monitoring is added. To achieve the above, the toolkit relies on 

- `Pin's Routine Objects` to make it harder for malware to detect the monitor presence, because the interception of the API call is implemented with the help of `Pin` VM.
- `Python` is used to implement the analysis logic for every intercepted API call. This approach eliminates the need to always compline analysis code once new API monitoring is needed and enables the researcher to add new logic practically during the analysis inself inside the research VM. 
- Configuration which acts as a glue between the above parts telling `Pin` what APIs to monitor, what monitor scripts to execute and when it should occure - before or after the API call.

#### Configuration

```json
"api_monitor": {
  "apis": [
    {
      "name": "CreateFileW",
      "lib": "kernel32",
      "num": 7,
      "pre_parser": "pre_createfilew",
      "post_parser": ""
    }
   ]
}
```

`api_monitor` is part of the [main configuration file](https://github.com/0xPhoeniX/MazeWalker/blob/master/MazeTracer/src/config.json) which describes all the APIs that currenly monitored during sample analysis. It basicly has a list of decriptors which help `MazeTracer` to understand how each API should be handled:

- `name` - the name of the monitored API
- `lib` - the library that exports the monitored API
- `num` - number of the parameters that API gets
- `pre_parser` - the name of the Python script that must be called to analyzed the parameters before the execution of the API code starts
- `post_parser` - the name of the Python script that must be called to analyze parameters just before returning from the API. At that point, the monitoring logic, in many cases can also be used to return fake/altered data (i.e. anti-anti-vm measures).

#### Python script interface

To make the API monitor more generic, each analysis script must implement `pre_analyzer` function, to be called before the API starts execution and `post_analyzer` for scripts that want to work on the returned data. Here is an example for `pre_analyzer` to log parameters for the `CreateFileW` API:

```python
def pre_analyzer(LPCTSTR_lpFileName,
                 DWORD_dwDesiredAccess,
                 DWORD_dwShareMode,
                 LPSECURITY_ATTRIBUTES_lpSecurityAttributes,
                 DWORD_dwCreationDisposition,
                 DWORD_dwFlagsAndAttributes,
                 HANDLE_hTemplateFile,
                 **kwargs):

    FileName = ctypes.c_wchar_p.from_address(LPCTSTR_lpFileName)
    res = []
    if (FileName and FileName.value):
        result = {'name': 'lpFileName', 'data': FileName.value}
        res.append(result)
    return json.dumps(res)
```

Please note, that although the names of the Python script functions must stay the same, the amount of the parameter will be exactly the amount that the actual API expects. 

For further examples, please visit the [PyScripts](https://github.com/0xPhoeniX/MazeWalker/tree/master/MazeTracer/PyScripts) directory.