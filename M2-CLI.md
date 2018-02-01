CLI Snippets for M2

### Download magento 2 via composer
```
composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition .
```

### Download magento 2 via composer specific version
```
composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition=2.1.8 .
```

### Create the database
```
echo "CREATE DATABASE {dbname}" | mysql -u {username} -p{password}
```

### Install
```
php bin/magento setup:install --base-url=http://domain.com --db-host=localhost --db-name=DBNAME --db-user=USER --db-password=PASS --admin-firstname=perry --admin-lastname=mark --admin-email=pmgd2nd@gmail.com --admin-user=USER --admin-password=PASSWORD1 --use-rewrites=1
```

### Setup mode
```
php bin/magento deploy:mode:set developer
```

### Install sampledata
```
php bin/magento sampledata:deploy
```
### Upgarde
```
php bin/magento setup:upgrade
```

### Deploy static content
No need to run command for v2.2, only run this with -f flag if static contents are still broken.
```
php bin/magento setup:static-content:deploy
```