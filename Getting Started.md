### Installer
The first step is to download the installer. This is the controller for the entire environment. The commands available through the LuaTela installer will help you set up the necessary files and make the changes to efficiently use the framework.

#### Download
You can download the installer over at [GitHub](https://github.com/lua-tela/lua-tela/blob/main/luatela-installer/luatela.jar). If you're on Linux, you can use the `wget` command to download it to the local folder. The `jar` file requires minimum Java 1.8

_The rest of this guide will assume you have access to the jar and executing it_

### Starting a Project
Creating a project isn't too difficult but there is a convenience command to create the skeleton. Pick an empty directory that you can work in to place the jar file. For this example lets use `C:\Users\John\Documents\luatela` for Windows and `/home/john/Documents/luatela` for Linux, which will be refered to as the **luatela** folder. You can enter the shell for luatela by running the jar without any arguments: `java -jar luatela.jar`. This would look something like...
```
--[===========================[ LUA-TELA ]===========================]
Lua-Tela Web Framework (the power within)
/*
 * tool for Lua-Tela web framework.
 */

Date: <date>
Type help or a command...

cmd: 
```

Here you can type a command like `cmd: help` to print the various commands that are available.

### Project Layout
`-- editing files to perform actions`

### Running an Instance
`-- run server to use browser`