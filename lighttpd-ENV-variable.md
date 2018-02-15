>nano /etc/lighttpd/lighttpd.conf
```less
server.modules = (
	"mod_setenv",
)

(...)

setenv.add-environment = ( "ENV" => "dev" )
```
