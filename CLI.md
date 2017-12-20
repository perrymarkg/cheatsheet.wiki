# CLI command snippets

### Import mysql zip file to database
```
unzip -p {filename.zip} | mysql -u {username} -p{password} {dbname}
```

### Import mysql file to database
```
mysql -u {username} -p{password} {dbname} < {dbfilename.sql}
```

### Dump mysql to file
```
mysqldump -u {username} -p{password} {dbname} > {dbfilename.sql}
```

### Create tar archive of all files on current directory
```
tar -cvf sitefiles.tar.gz *
```

### Unpack tar archive
```
tar -xvf {archivename.tar.gz}
```

### Split tar archive
```
split -v 5M test.tar.gz vid
```

### Join split tar archive
```
cat vid* > test.tar.gz
```

### Upgrade NPM to latest version
```
npm install npm@latest -g
```

### Connect via SSH
```
ssh {user}@{host}
```

### Transfer Files local to remote
```
scp {filename} {user}@{host}:{path}

scp filename.php user@domain.com:/var/www/vhost/filename/.
```

### Transfer remote to local
```
scp {user}@{host}:{path_to_filename} . 

scp user@domain.com:/var/www/vhost/filename/file.php .
```
period at the end means that we copy it to the current directory.