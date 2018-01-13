# 404 on static files

Make sure mod_rewrite is enabled and replace

```
<Directory />
    AllowOverride none
    Require all denied
</Directory>
```

to

```
<Directory />
    AllowOverride All
    Require all denied
</Directory>
```