CMake → build system generator (handles compilation configuration)
gdb → actual debugger
cppdbg → VS Code interface that talks to GDB

Note you can also use gdb for debugging in the CLI

### launch.json vs tasks.json
launch.json is used for debugging called usinge ctrl + shift + D
while tasks.json is used for building called using ctrl + shift + B

### Launch vs attach confings
difference between launch and attach is to think of a launch configuration as a recipe for how to start your app in debug mode before VS Code attaches to it, while an attach configuration is a recipe for how to connect VS Code's debugger to an app or process that's already running.

#### The following attributes are mandatory for every launch configuration:
- type - the type of debugger to use for this launch configuration. Every installed debug  extension introduces a type: node for the built-in Node debugger, for example, or php and go - for the PHP and Go extensions.
- request - the request type of this launch configuration. Currently, launch and attach are supported.
- name - the reader-friendly name to appear in the Debug launch configuration dropdown.

#### Many debuggers support some of the following attributes:
- program - executable or file to run when launching the debugger
- args - arguments passed to the program to debug
- env - environment variables (the value null can be used to "undefine" a variable)
- envFile - path to dotenv file with environment variables
- cwd - current working directory for finding dependencies and other files
- port - port when attaching to a running process
- stopOnEntry - break immediately when the program launches
- console - what kind of console to use, for example, internalConsole, integratedTerminal, or externalTerminal



### task's properties
- label: The task's label used in the user interface.
- type: The task's type. For a custom task, this can either be shell or process. If shell is specified, the command is interpreted as a shell command (for example: bash, cmd, or PowerShell). If process is specified, the command is interpreted as a process to execute.
- command: The actual command to execute.
- windows: Any Windows specific properties. Will be used instead of the default properties when the command is executed on the Windows operating system.
- group: Defines to which group the task belongs. In the example, it belongs to the test group. Tasks that belong to the test group can be executed by running Run Test Task from the Command Palette.
- presentation: Defines how the task output is handled in the user interface. In this example, the Integrated Terminal showing the output is always revealed and a new terminal is created on every task run.
- options: Override the defaults for cwd (current working directory), env (environment variables), or shell (default shell). Options can be set per task but also globally or per platform. Environment variables configured here can only be referenced from within your task script or process and will not be resolved if they are part of your args, command, or other task attributes.
- runOptions: Defines when and how a task is run.
- hide: Hides the task from the Run Task Quick Pick, which can be useful for elements of a compound task that are not independently runnable.

### Variable references
Variable substitution can be done using the ${variable} syntax
A list of variable references can be found [here](https://code.visualstudio.com/docs/reference/variables-reference)

| Variable                     | Description                                                                 |
| ---------------------------- | --------------------------------------------------------------------------- |
|  ${userHome}                 | Path of the user's home folder                                              |
|  ${workspaceFolder}          | Path of the folder opened in VS Code                                        |
|  ${workspaceFolderBasename}  | Name of the folder opened in VS Code without any slashes ( / )              |
|  ${file}                     | Currently opened file                                                       |
|  ${fileWorkspaceFolder}      | Currently opened file's workspace folder                                    |
|  ${relativeFile}             | Currently opened file relative to  workspaceFolder                          |
|  ${relativeFileDirname}      | Currently opened file's dirname relative to  workspaceFolder                |
|  ${fileBasename}             | Currently opened file's basename                                            |
|  ${fileBasenameNoExtension}  | Currently opened file's basename with no file extension                     |
|  ${fileExtname}              | Currently opened file's extension                                           |
|  ${fileDirname}              | Currently opened file's folder path                                         |
|  ${fileDirnameBasename}      | Currently opened file's folder name                                         |
|  ${cwd}                      | Task runner's current working directory upon the startup of VS Code         |
|  ${lineNumber}               | Currently selected line number in the active file                           |
|  ${columnNumber}             | Currently selected column number in the active file                         |
|  ${selectedText}             | Currently selected text in the active file                                  |
|  ${execPath}                 | Path to the running VS Code executable                                      |
|  ${defaultBuildTask}         | Name of the default build task                                              |
|  ${pathSeparator}            | Character used by the operating system to separate components in file paths |
|  ${/}                        | Shorthand for  ${pathSeparator}                                             |
|  ${MIMode}                   | tells vscode which debugger to use                                          |
---

<br>
<br>

env vairables can be accessed using **${env:NAME}**

Command Variables can be made using **${commmand:commandID}** where commandID is provided by the debugger extensions and performs the defined function

**${input:variableID}**. The variableID refers to entries in the inputs section of launch.json and tasks.json, where additional configuration attributes are specified. Nesting of input variables is not supported.

