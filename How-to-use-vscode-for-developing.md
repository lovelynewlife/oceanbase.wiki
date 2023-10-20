# 如何使用vscode进行开发和调试
## vscode插件
参考插件：

![image](https://github.com/lovelynewlife/oceanbase/assets/46183740/a1dcdbbd-e215-42a2-88f0-9b672cb6fc95)

以下设置基于这些插件。
## c/c++, cmake设置
参考.vscode/setting.json
```json
{
    "cmake.cmakePath": "${workspaceFolder}/deps/3rd/usr/local/oceanbase/devtools/bin/cmake",
    "cmake.parallelJobs": 6,
    "cmake.generator": "Unix Makefiles",
    "cmake.buildDirectory": "${workspaceFolder}/build_debug",
    "cmake.configureArgs": [
        "-DCMAKE_BUILD_TYPE=Debug",
        "-DOB_USE_LLD=ON",
        "-DOB_BUILD_UNITTEST=ON"
    ],
    "C_Cpp.default.compilerPath": "${workspaceFolder}/deps/3rd/usr/local/oceanbase/devtools/bin/clang++",
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
    "cmake.debugConfig": {
        "MIMode": "gdb",
        "miDebuggerPath": "/usr/bin/gdb",
      }
}
```
## Debug设置
参考.vscode/launch.json
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        // debug using vscode cmake tools.
        // choose debug target underneath.
        // debug target will be set automatically.
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            // Resolved by CMake Tools:
            "program": "${command:cmake.launchTargetPath}",
            "args": [],
            "stopAtEntry": false,
            // working dirctory resolved by CMake Tools.
            "cwd": "${command:cmake.getLaunchTargetDirectory}",
            // configure source file map manually to walk around debug files
            // not found bug in vscode.
            // Here shows an example for debugging source files in sql/parser
            "sourceFileMap":{
                "./build_debug/unittest/sql/parser/./unittest/sql/parser": {
                    "editorPath": "${workspaceFolder}/unittest/sql/parser"
                },
                "./build_debug/src/sql/parser/./src/sql/parser": {
                    "editorPath": "${workspaceFolder}/src/sql/parser"
                },
            },
            "environment": [
                {
                    // add the directory where our target was built to the PATHs
                    // it gets resolved by CMake Tools:
                    "name": "PATH",
                    "value": "${env:PATH}:${command:cmake.getLaunchTargetDirectory}"
                },
            ],
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        },
        // traditional debug configuration: set target manually.
        {
            "name": "(gdb) manual Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build_debug/unittest/sql/parser/test_parser",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }

    ]
}
```

## 跟踪observer进程
使用attach request
```json
{
    "version": "0.2.0",
    "configurations": [
    
        {
            "name": "(gdb) Attach",
            "type": "cppdbg",
            "request": "attach",
            "program": "/root/.obd/repository/oceanbase-ce/4.1.0.1/oceanbase-ce/bin/observer",
            "processId": "${input:FindPID}",
            "MIMode": "gdb",
            "miDebuggerPath": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "sourceFileMap": {
                "./build_debug/src/observer/./src/observer/omt": {
                    "editorPath": "${workspaceFolder}/src/observer/omt"
                },
                "./build_debug/src/sql/parser/./src/sql/parser": {
                    "editorPath": "${workspaceFolder}/src/sql/parser",
                    "useForBreakpoints": true
                },
                "./build_debug/src/sql/./src/sql": {
                    "editorPath": "${workspaceFolder}/src/sql",
                    "useForBreakpoints": true
                },
                "./build_debug/src/sql/engine/expr/./src/sql/engine/expr": {
                    "editorPath": "${workspaceFolder}/src/sql/engine/expr",
                    "useForBreakpoints": true
                },
                "./build_debug/src/storage/./src/storage": {
                    "editorPath": "${workspaceFolder}/src/storage",
                    "useForBreakpoints": true
                },
                "./build_debug/src/observer/./src/observer/mysql": {
                    "editorPath": "${workspaceFolder}/src/observer/mysql",
                    "useForBreakpoints": true
                },
                "./build_debug/deps/oblib/src/rpc/./deps/oblib/src/rpc/": {
                    "editorPath": "${workspaceFolder}/deps/oblib/src/rpc/",
                    "useForBreakpoints": true
                },
                "./build_debug/src/observer/./deps/oblib/src/lib/allocator/": {
                    "editorPath": "${workspaceFolder}/deps/oblib/src/lib/allocator",
                    "useForBreakpoints": true
                },
                "./build_debug/deps/oblib/src/lib/./deps/oblib/src/lib/": {
                    "editorPath": "${workspaceFolder}/deps/oblib/src/lib",
                    "useForBreakpoints": true
                },
                "./build_debug/src/storage/./src/sql/engine/basic": {
                    "editorPath": "${workspaceFolder}/src/sql/engine/basic",
                    "useForBreakpoints": true
                }
            }
        }
    ],
    "inputs": [
        {
            "id": "FindPID",
            "type": "command",
            "command": "shellCommand.execute",
            "args": {
                "command": "ps -aux | grep /bin/observer | grep -v grep | awk '{print $2}'",
                "description": "Select your observer PID",
                "useFirstResult": true,
            }
        }
    ]
}
```
## Ad-hoc Debug例程
如果想通过写Debug例程验证一些东西可以使用此方法：
1. 在某个源码文件夹添加新的源码文件

![image](https://github.com/lovelynewlife/oceanbase/assets/46183740/c857c80e-4746-466a-ac8f-cb91e5f17e06)

2. 在对应文件夹下Cmake文件中添加编译目标

![image](https://github.com/lovelynewlife/oceanbase/assets/46183740/9ad81fa8-ca2b-42cd-9de6-eafa6ce62d2f)

## Cmake Tools的UI使用
![image](https://github.com/lovelynewlife/oceanbase/assets/46183740/4383d060-d4f5-44d8-bf0c-a3d15b555b8d)
* 上方为功能区;
* 下方为调试入口，右边选择target.

## 如何通过打条件断点的方式对用户执行sql语句进行捕获
由于ob会在后台多线程执行一些随机的sql语句，所以如果直接使用普通的断点很难捕获到用户自己想要执行的sql语句，这里可以使用条件断点的方式对捕获的条件加以限制。具体步骤如下。

首先在连接ob数据库之后通过gdb attach的方式启动调试。

<img width="673" alt="截屏2023-10-19 21 05 56" src="https://github.com/lovelynewlife/oceanbase/assets/64165279/7f131338-b423-4b5a-90ae-3eac336557a6">

启动成功后可以在执行环境上下文变量中找到可以标识自己执行的sql的特殊变量，以此为基础添加条件变量，下面将以执行 show tables； 为例。

在src/sql/ob_sql.cpp的generate_stmt方法中添加条件断点，设置条件为 context.cur_sql_.data_length_==11 

<img width="726" alt="截屏2023-10-20 10 23 47" src="https://github.com/lovelynewlife/oceanbase/assets/64165279/66802b76-cb40-4169-9491-5e5aa00ffdae">

然后在obclient中执行sql show tables；即可捕获该sql，查看context.spm_ctx_.bl_key_.db_id_的值即为执行该sql的数据库id。

<img width="676" alt="截屏2023-10-20 10 28 46" src="https://github.com/lovelynewlife/oceanbase/assets/64165279/4d64b89b-1350-4c9a-bf78-b8e13c3129fd">

后续在调试时设置关于数据库id的断点即可捕获自己执行的sql语句。

<img width="765" alt="截屏2023-10-20 10 32 14" src="https://github.com/lovelynewlife/oceanbase/assets/64165279/21f70912-c874-4bbc-9720-a16c43e7f34a">







## 参考文档
[Cmake Tools](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/README.md)