This command creates an OS dependant executable that can be used instead of the 'java -jar' command. This command has two types, one for Microsoft Batch files and one for UNIX Bash files.

#### Usage
##### Windows
```
$ luatela make-batch [--filename value] [--directory value] [--dataroot value] [-no-extension] [-overwrite]
```
##### Unix
```
$ luatela make-bash [--target value] [--filename value] [--directory value] [--dataroot value] [-no-extension] [-overwrite]
```

#### Parameters

##### `--target [env]` **(UNIX ONLY)**
This parameter will set the bash header location. 
This specifies the text after the `#!` on the 
first line. By default it is `/usr/bin/env bash`.

##### `--filename [name]`
This parameter will specify the name of the script 
when writing to the file. By default, the file name 
is `luatela` with the extension being OS dependant.

##### `--directory [dir to place file]`
This parameter will specify the directory where the 
script will be generated. It should be the current 
directory since this is where the `luatela.jar` file would 
be.

##### `--dataroot [data root directory]`
This parameter will specify the dataroot directory 
which is used in various places in Lua Tela. It 
can be set as a system property within the script 
for easier use.

#### Flags

##### `-no-extension`
This flag will signal to not include the extension 
for the file during writing. The extension is `sh` for 
Unix command and `bat` for Windows command.

##### `-overwrite`
This flag will signal to overwrite the file at this 
location if it already exists.

#### Examples
Make Bash script without extension _(then you can simply execute it using `./luatela ...`)_
```
$ luatela make-bash -no-extension
```