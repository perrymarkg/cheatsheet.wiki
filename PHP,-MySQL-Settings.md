# PHP.ini

Increase PHP upload size
```
max_execution_time = 60
max_input_time = 120
memory_limit = 100M
post_max_size = 150M
upload_max_filesize = 150M
```

***

# my.ini or my.cnf

Mysql Full Text Search minimum length. Add below **[mysqld]**

```
ft_min_word_len = 1
innodb_ft_min_token_size = 1
```

Fix "Packets larger than max_allowed_packet are not allowed." Add/update below **[mysqld]**

```
max_allowed_packet=500M
```

Fix "Got packet bigger than 'max_allowed_packet' bytes when dumping.." Add/update below **[mysqldump]**

```
max_allowed_packet = 1024M
```

***

# XAMPP Vhosts Settings

Uncomment this line

```
NameVirtualHost *:80
```

then add code below. This will prevent "Error accessing ..." issue
```
<Directory "{top-level directory of project files i.e. D:\projects}">

Require all granted

</Directory>
```

Next add the virtual hosts

```
<VirtualHost *:80>
       DocumentRoot "D:\Projects\Zeald\magento2-2"
       ServerName m2.localhost
</VirtualHost>
```

Don't forget to update the hosts file. **C:\windows\system32\drivers\etc\hosts**

```
127.0.0.1 m2.localhost
```

