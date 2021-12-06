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

Here you can type a command like `cmd: help` to print the various commands that are available. You can also execute a command by directly providing it when executing the script... like so: `java -jar luatela.jar help [args]`. This is equivalent to calling it in the luatela shell and will call the help command.

To initialize a simple app with a single path route you can use the `init` command. This will create the default files needed to execute a luatela project as a web app. Using the **luatela** folder specified above, we can run the following command for Windows:
```
java -jar luatela.jar init --dataroot "C:\Users\John\Documents\luatela"
```
or for Linux:
```
java -jar luatela.jar init --dataroot "/home/john/Documents/luatela"
```
This will create a couple of files that will describe the aspects of the system. Such as routing, static files, and model data. This is what the tree for the **luatela** folder might look like afterwards.
```
- luatela.jar
- models.lua
- pages
  - index.lua
- routes.lua
```
Since the luatela jar file is in the same directory as the dataroot, we could have also called this command regardless of OS:
```
java -jar luatela.jar init --dataroot .
```
You might not want to write out the `--dataroot` parameter every time so you can also use the `make-batch` or `make-bash` commands to create OS dependant scripts for easily executing the luatela jar. Along with the script, you can specify a default `dataroot` directory so that it will automatically use that without being specified in the command itself. Like so... (for Linux)
```
java -jar luatela.jar make-bash --dataroot . -no-extension
```
This will create a bash script called `luatela` which will contain the following Java command: `java -jar -Dluatela.base="." luatela.jar`
This will ensure that the dataroot directory always points to `.` which is the current directory. You can then execute the command `./luatela help` and it will use the current directory as the dataroot by default. A similar command is available for creating Windows Batch scripts.

From here you can edit files and execute luatela commands to alter and utilize the environment.

### Project Layout
_From here is assuming that you have the convenience script, but not necessary, as commands will be called like_ `luatela ...`

If you take a look at `routes.lua` you will notice the path `/` routing to one page, `index.lua`. This will direct any requests coming on that path, to that specific Lua file. The Lua file will then accept the request and perform some actions and return the HTTP response, all customizable.

In `index.lua`, you'll see that it does nothing but return `ok` and sent the content type to HTML. Here you can perform various calculations on the request to dictate the response that will be sent.

Requests consist of:
- `GET`/`POST` parameters
- path information
- session data
- uploaded files
- request headers and body

Responses consist of:
- content type and size
- HTTP status
- redirects
- static files
- response headers and body

All of these parameters are available/customizable and can be controlled within the Lua environment.

We can then edit `routes.lua` to add the following line:
```lua
path('/contact-me'):topage()
```
Since we didn't provide a page argument, What this line will do is map the `/contact-me` path to the `contact-me.lua` page.
But we can't test it yet, we have to add the Lua file to the pages directory. We'll create a new file in the pages directory, like `pages/contact-me.lua`. Here's what that file will look like...
```lua
local obj = {
    key='value',
    magicnumber=12321,
    names={ 'John', 'Jane', 'Don', 'Denny' }
}

local arr = {}

for i=0, 9 do
  table.insert(arr, 1 << i)
end

obj['squares-under-1k'] = arr


return json.writePretty(obj)
```

### Running an Instance
To run an instance of the server using dataroot the work is being done in will require the `run` command. This will instantiate the static files, routes and models. Various Lua files will also, such as pages added to routes, will also be compiled. To immediately run the server with the current routes, execute the following...
```
luatela run
```
This will being a Jetty and Lua Tela server. The output from Lua Tela would look something like so...
```
Mapping '/' to <path to file>
Mapping '/contact-me' to <path to file>
<any other routes mapped will also print>
Loaded # patches.
<loading models, print lines>
Using Data-Root: "<dataroot>"
Using Resource-Root: "<resourceroot>"
Using Resource-Path: "res"
Loaded 2 route roots
############## START UP ##############
```
You can then browse to `localhost:8080` to execute the `index.lua` file to return `OK`.
You can also browse to `localhost:8080/contact-me` to view our `obj` table being printed as `JSON` data.
```json
{
    "key": "value",
    "magicnumber": 12321,
    "names": [
        "John",
        "Jane",
        "Don",
        "Denny"
    ],
    "squares-under-1k": [
        1,
        2,
        4,
        8,
        16,
        32,
        64,
        128,
        256,
        512
    ]
}
```