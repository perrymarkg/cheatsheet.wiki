## Install globally

```
composer global require "laravel/installer"
```

## Create a new project

```
composer global require "laravel/installer"
```

## Create new project using composer

```
composer create-project --prefer-dist laravel/laravel .
```

## Moving `App\User` model.

don't forget to update `config\auth.php` and update every instance of `App\User` model instance to the new directory; 
