This command prints various environment and system properties info for debugging.

#### Usage
```
$ luatela print-out [-env] [-props]
```

#### Flags

##### `-env`
This flag will enable it so that the environment 
properties are printed. If 'props' flag isn't present 
then system properties will not be printed.

##### `-props`
This flag will enable it so that the JVM system 
properties are printed. If 'env' flag isn't present 
then environment properties will not be printed.

#### Examples
Print out all current system environment variables
```
$ luatela print-out [-env]
```