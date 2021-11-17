This command generates various beginner files to correctly be able to run a version of Lua Tela. The files that this command generates are:
- `routes.lua` (with one simple route to `index.lua`)
- `models.lua` (with no models or patches)
- `pages/index.lua` (just `return 'OK'`)

#### Usage
```
$ luatela init [--dataroot value] [-rf] [-overwrite] [-parents]
```

#### Parameters

##### `--dataroot [data root directory]`
This parameter will specify the directory where the 
files will be generated. Also called the 
_init directory_. If not specified, then it will 
default to the _base_ folder in the current directory.

#### Flags

##### `-rf`
This flag will signal to remove the contents of the 
init directory. (Which can be specified using the 
`--dataroot` parameter.)

##### `-overwrite`
This flag will signal to overwrite the files that are 
to be written. If they already exist, they will be 
overwritten if this flag is included.

##### `-parents`
This flag will signal to create any parent directories 
to lead to the init directory.

#### Examples
Initialize into Windows `Program Files` folder and create parent directories
```
$ luatela init --dataroot C:\Program Files\www\LuaTela -parents
```

Initialize into Linux `var` folder after deleting everything in the `luatela` directory
```
$ luatela init --dataroot /var/luatela -rf
```