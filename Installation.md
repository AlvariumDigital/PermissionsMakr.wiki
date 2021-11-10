## Prerequisites

This package is developed and tested under version 8.65 of the Laravel Framework. And it will be maintained to be compatible with all versions above this one.

## Installation

To install this package, run the following command:

```
composer require alvarium-digital/permissions-makr
```

## Configurations

This package provide you with a configuration file to let you customize some of it's options, so to make the configuration file accessible you need to run the following command to publish it into your `config/` folder:

```
php artisan vendor:publish --provider=AlvariumDigital\PermissionsMakr\PermissionsMakrServiceProvider
```

This will publish a file name `permissions_makr.php` into your `config/` folder, you can check it and read the comments avaiable on it for more information.

## Migrations

This package comes with different models and migrations required for it to work correctly, so you need to run migration:

```
php artisan migrate
```

This command will execute all the migrations provided by the package, this migrations will create the following tables: 
* `profiles` This table will contains the profiles rows
* `roles` This table will contains the roles rows
* `profile_roles` This is the join table between `profiles` and `roles`, this will contains the roles linked to the different profiles
* `user_profiles` This is the join table between `users` and `profiles`, this will contains the profiles linked to the different users



That's it, enjoy!