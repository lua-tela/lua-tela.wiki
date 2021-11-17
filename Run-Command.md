This command can run Lua Tela on top of an Eclipse Jetty server.

#### Usage
```
$ luatela run [--dataroot value] [--resourceroot value] [--resourcepath value] [--httpPort value] [--httpsPort value] [--keystore value] [--keystorePass value] [--datauser value] [--datapass value] [--dataurl value]
```

#### Parameters

##### `--dataroot [data root directory]`
This parameter should point to the data root 
directory, which contains the route and model info.

By default, if not provided, it will point to the _base_
folder in the current working directory. 
This folder is important and required for Lua 
Tela to properly initialize.

##### `--resourceroot [resource root directory]`
This parameter should point to the resource root
directory. This is the default directory in which 
Lua Tela will search to serve static resource files, 
such as css, js, or media files.

By default, if not provided, this folder will be 
initialized using the `--dataroot` and `--resourcepath`
parameter. It will be initialized as: 
`dataroot`/`resourcepath`

##### `--resourcepath [web app resource path]`
This parameter will be the URL path prefix that should 
indicate when static files should be served.

By default, if not provided, this will default to 
`res`, meaning if someone was to browse 
`http://yoursite/res`, Lua Tela will look for the 
`--resourceroot` directory and find the file relative to 
the path and serve it with the respective content type.

##### `--httpPort [0-65535 port number]`
This parameter is the port that the HTTP protocol should 
listen on. By default, this is set to listen to 
requests coming in on port 8080.

##### `--httpsPort [0-65535 port number]`
This parameter is the port that the HTTPS protocol should 
listen on. This will only be used if the `--keystore`
parameter is enabled with a valid keystore resource.

##### `--keystore [file path or URL to keystore]`
This parameter should point to a valid JKS file which. 
will enable the HTTPS port and also redirect HTTP 
requests to the HTTPS port. Alongside this parameter 
are also the `--keystorePass` and `--keyManagerPass`
parameters which should also be specified.

##### `--keystorePass [password for JKS]`
This parameter will be used to authenticate the 
Java KeyStore. This parameter is required alongside 
`--keystore` and will only be used if that is present.

##### `--keyManagerPass [password for JKS key manager]`
This parameter should be the key manager password for 
the specified Java KeyStore using the `--keystore`
parameter.

##### `--datauser [user for MySQL database]`
This parameter indicates the database user to login 
with when creating a connection pool for web requests. 
The default user for MySQL server is `root` but that 
is not preferred as it has access to various databases. 
You should create a separate `luatela` user to access 
databases and tables with Lua Tela.

##### `--datapass [password for respective MySQL user]`
This parameter is the password for the respective 
`--datauser` when establishing a connection pool for 
requests.

##### `--dataurl [JDBC URL format for MySQL database]`
This parameter is the JDBC URL format for establishing 
a connection for a MySQL database. This parameter 
usually looks something like so...
```
jdbc:mysql://mysql.db.server:3306/my_database?useSSL=false&serverTimezone=UTC
jdbc:mysql://[host-name]:[port]/[database]?[extra-parameters]
```

##### Examples
Run LuaTela server on port 80
```
$ luatela run --httpPort 80
```

Run LuaTela with SSL certificate and HTTPS on port 8443 (this will redirect HTTP requests to HTTPS)
```
$ luatela run --keystore mykeystore.jks --keystorePass mypassword --httpsPort 8443
```

Run LuaTela from the Linux `tmp` directory (this will also point `resourceroot` to `/tmp/res`)
```
$ luatela run --dataroot /tmp
```

Run LuaTela from the Linux `tmp` directory with resource path (this will point `resourceroot` to `/tmp/static`)
```
$ luatela run --dataroot /tmp --resourcepath static
```