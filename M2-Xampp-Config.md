# 404 on static files

Make sure mod_rewrite is enabled and change

```
<Directory />
    AllowOverride none
    Require all denied
</Directory>
```

with

```
<Directory />
    AllowOverride All
    Require all denied
</Directory>
```

updated AllowOverride from "none" to "all"