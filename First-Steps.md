## First steps

MazeWalker is all about doing static analysis, but before that, a runtime information must be collected with the help of MazeTracer. Once that information acquired, it should be imported into IDA where the real analysis commence.

**MazeTracer** could be found in [releases](https://github.com/0xPhoeniX/MazeWalker/releases) section. Unpack the archive inside your research VM. Open command prompt and move to the extracted directory. Once there, you can follow the following steps.

### MazeTracer Parameters

- `-cfg` - path to the configuration file
- `-out` - path to the directory to store the trace output data
- `-follow_execv` - this is a PIN's own configuration option which is needed to enable Pin to follow child processes

The full command line for execution:

`pin.exe -follow_execv -t [full_path_to_MazeTracer_DLL] -cfg [path_to_file] -out [path_to_dir] -- [path_to_sample]`

### MazeTracer Configuration

[Configuration file](https://github.com/0xPhoeniX/MazeWalker/blob/master/MazeTracer/src/config.json) controls the following aspects of the tracing process:

- `whitelist` - the list of PE modules (DLLs) that should be skiped during monitoring process. In general, those are system DLLs (`ntdll.dll`) which have no practical interest for the analysis. The whitelisting is based on:
  - `imphash` - import table hash (MD5) for most of the DLLs. This feature is very useful when malicious program has its own loader and creates a local copy of a know DLL. `MazeTracer` will try to detect the presence of the DLL in a given memory area and check it agains this list.
  - `exphash` - export table hash (MD5). For DLLs that do not import any functions but do export some (`ntdll.dll`)
  - `path` - list of directories that contain modules that shoud be skiped. This speeds up the analysis considerably.
  - `mods` - list of module names
- `api_monitor` - contains information about api analysis scripts
  - `script_path` - the path to the directory where all Python api analysis scripts are located
  - `apis` - actual configuration data for each monitored API. More detailed explanation about the parameters could be found in API monitoring wiki page.

Possible configuration could look as following:

```
{
  "whitelist": {
    "imphash": [
      {
        "name": "kernel32.dll",
        "hash": "51d53c5eba00dd0eb29d977440ba62d9"
      }
    ],
    "exphash": [
      {
        "name": "ntdll.dll",
        "hash": "302ce8c1fc2c0c08531dd6637cd5e81f"
      }
    ],
    "path": [
      "C:\\Windows\\"
    ],
    "mods": [
      "mazetracer",
      "pinvm",
      "wow64cpu"
    ]
  },
  "pin32_dir": "PROVIDE_FULL_PATH",
  "pin64_dir": "PROVIDE_FULL_PATH",
  "api_monitor": {
    "script_path": "PROVIDE_FULL_PATH_TO_PySCRIPTS",
    "apis": [
      {
        "name": "SetupDiGetDeviceRegistryPropertyA",
        "lib": "setupapi",
        "num": 7,
        "pre_parser": "",
        "post_parser": "post_antivm1"
      },
      {
        "name": "wsprintfA",
        "lib": "user32",
        "num": 2,
        "pre_parser": "",
        "post_parser": "post_wsprintfa"
      },
      {
        "name": "CreateFileW",
        "lib": "kernel32",
        "num": 7,
        "pre_parser": "pre_createfilew",
        "post_parser": ""
      }    
    ]
  }
}
```

### Acquiring runtime info

The runtime data acquisition should be done inside a research VM. After starting the analysis with aforementioned command line, you should start getting similar to the following:

<p align="center"><img src="images/data_example.png"/></p>

The traced data is saved according to the following convention:

- `[process_order_id]_[data_start_address]_[data_size]_[PID].mem` - raw memory region with executed code from it
- `[process_order_id]_[data_start_address]_[data_size]_[PID].mz` - it was heuristically detected that this is a PE image area. The PE header will be fixed to accommodate for data being loaded into memory.
- `maze_walk_[PID].json` - trace results for each process

The convention is latter used to assist the data loading into IDA and should not be changed.

### Loading runtime info into IDA

Grab one of the versions (preferably the latest) of **MazeUI** from [releases](https://github.com/0xPhoeniX/MazeWalker/releases) section. Extract the archive follow further instructions down below. 

- Load analysis target into IDA. For example, let's load `3_400000_66000_3160.mz`. 

- Next step, is to load `MazeUI` plugin (```File->Script File->path to mazeui.py```).

<p align="center"><img src="images/load_script.png"/></p>

- Finally, by pressing on ![image-3](images/add-icon.png), load the right runtime info file - `maze_walk_3160.json`. It could be identified by the PID of the process from which originates the loaded memory file. The final result should be as following:

<p align="center"><img src="images/final.png"/></p>








