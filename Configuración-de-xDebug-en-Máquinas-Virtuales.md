Esta sería la configuración correcta:

```
zend_extension=xdebug.so
xdebug.remote_enable=1
xdebug.remote_handler=dbgp
xdebug.remote_mode=req
xdebug.remote_host=<host ip que se comunique con MV>
xdebug.remote_port=9000
xdebug.idekey=xdebug.atom
xdebug.remote_autostart=true
xdebug.remote_connect_back=1
xdebug.max_nesting_level=150
```