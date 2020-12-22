# Score Generation

The main idea is to get the C++ compiler to output a trace for what happened during the build. We can then aggregate all that data using the Data Extractor in this repository, and consume it with the VS plugin or the standalone app. 

The data extraction is an independent process in order to allow things like building the score file on a build server and consume it remotely. This can be useful in big codebases where we want the production floor to just use the reports from last night inside VS without having to profile locally.

There are mainly two phases: 
 - [Recording](https://github.com/Viladoman/CompileScore/wiki/Score-Generation#recording)
 - [Generation](https://github.com/Viladoman/CompileScore/wiki/Score-Generation#generation)

![pipeline flow](https://github.com/Viladoman/CompileScore/wiki/data/Dataextraction.png?raw=true)

## Recording

The recording phase will be watching what gets compiled. 

### Clang

Compile Score is using the compiler option ```-ftime-trace``` available on Clang 9 (or newer). This outputs a detailed report for each translation unit executed by the compiler.

### MSVC

For the Microsoft compiler we are using [C++ Build Insights SDK](https://docs.microsoft.com/cpp/build-insights/get-started-with-cpp-build-insights) and [vcperf](https://github.com/microsoft/vcperf). VCPerf has been added as a submodule in this repository. 

The steps to generate the ETL build trace:
- Open an elevated command-line prompt.
- Run the following command: ```vcperf /start SessionName``` (Add ```/level3``` to gather template instance data).
- Build your C++ project from anywhere, even from within Visual Studio (vcperf collects events system-wide).
- Run the following command: ```vcperf /stopnoanalyze SessionName buildTraceFile.etl```

> :warning: **If you are doing incremental builds**: *vcperf* only tracks what is being compiled in the current session. This means that incremental builds will only display the data from the last build, not the overall project data. 

## Generation

This process reads, aggregates and generates the **Score** file.

The Data Extractor can be build using the Visual Studio solution located at [DataExtractor/Cpp/ScoreDataExtractor.sln](https://github.com/Viladoman/CompileScore/tree/master/DataExtractor/Cpp). This solution contains the generators for both pipelines (Clang and MSVC). 

### Clang

The following command will parse all the directories recursively, and process all clang trace files. 
```
ScoreDataExtractor.exe -clang -i TempFolderWithObj/ -o compileData.scor
```

### MSVC

The following command will extract and pack the build data from the *.etl* trace file generated.
```
ScoreDataExtractor.exe -msvc -i buildTraceFile.etl -o compileData.scor
```

## Data Extractor Options

| Executable Flag           | Arguments and description                                                             | Mandatory |
|---------------------------|---------------------------------------------------------------------------------------|-----------|
| `-clang` or `-msvc`       | Sets the system to use the Clang (.json traces) or MSVC (.etl traces) importer        | Yes       |
| `-input` (`-i`)           | `Path to Input File`                                                                  | Yes       |
|                           | The path to the input folder to parse for -ftime-trace data or .etl file              |           |
| `-output` (`-o`)          | `Output file` (**compileData.scor by default**)                                       | No        |
|                           | The output file full path for the results                                             |           |
| `-detail` (`-d`)          | `Level` (**3 by default**)                                                            | No        |
|                           | The exported detail level for the overview and globals tables.                        |           |
|                           | Details table below. Useful to reduce the *.scor* file size on big projects           |           |
| `-timelinedetail` (`-td`) | `Level` (**3 by default**)                                                            | No        |
|                           | The exported detail level for the timeline nodes                                      |           |
|                           | Details table below. Useful to reduce the *.scor.txxxx* file sizes or improve packing |           |
| `-notimeline` (`-nt`)     | No timeline files will be generated                                                   | No        |
| `-timelinepack` (`-tp`)   | `Number`                                                                              | No        |
|                           | The number of timelines packed in the same file (**100** by default)                  |           |
| `-verbosity` (`-v`)       | `Level`                                                                               | No        |
|                           | Sets the verbosity level:                                                             |           |
|                           | 0 : Silent                                                                            |           |
|                           | 1 : Progress (**default**)                                                            |           |
|                           | 2 - Full"                                                                             |           |

Detail level table: 

| # | Desc     | General | Include | Parse | Instantiate | Code Generation |
|---|----------|---------|---------|-------|-------------|-----------------|
| 0 | None     | Yes     | No      | No    | No          | No              |
| 1 | Basic    | Yes     | Yes     | No    | No          | No              |
| 2 | FrontEnd | Yes     | Yes     | Yes   | Yes         | No              |
| 3 | Full     | Yes     | Yes     | Yes   | Yes         | Yes             |
