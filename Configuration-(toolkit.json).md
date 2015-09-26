| Option                | Type   | Default              | Description                                                               |
|-----------------------|--------|----------------------|---------------------------------------------------------------------------|
| targetName            | string |           -          | Project name, compiler output will be named like it                       |
| folder                | array  |           -          | All folders that needs to be configured                                   |
| &nbsp;&nbsp;&nbsp;&nbsp;sources           | string |        "src//"       | Where the compiler will look for cpp files                                |
| &nbsp;&nbsp;&nbsp;&nbsp;jsLibrary         | string |         "js/"        | Where the compiler will look for js files                                 |
| &nbsp;&nbsp;&nbsp;&nbsp;binary            | string |        "bin/"        | Where the compiler will store binaries, like *.o files                    |
| &nbsp;&nbsp;&nbsp;&nbsp;temp              | string |        "temp/"       | Where the compiler will store temporary generated files                   |
| &nbsp;&nbsp;&nbsp;&nbsp;autoHeader        | string | "auto/"              | Where the compiler will store the automatic generated toolkit files       |
| builds                | array  |           -          | All build configuration will be stored here                               |
| &nbsp;&nbsp;&nbsp;&nbsp;build             | array  |           -          | Option name is the build name!                                            |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;defines       | array  |           -          | Key-value pairs for #define blocks                                        |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;target        | array  |           -          | Target compiler configuration                                             |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type      | string |     "simulation"     | Compiler target type, either "simulation" or "emscripten"                 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;headless  | bool   |         false        | If simulation, this sets whether the browser window should be visible     |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inspector | bool   |         true         | If simulation this sets whether the javascript debugger should be visible |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;page      | string | "develop/index.html" | If simulation, this sets the html location for the browser                |