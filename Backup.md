There is a Backup module available in the admin backend. You can create and deleted backups directly from the admin panel. 

## Creating a Backup (CLI)

Along with the admin panel you may create backup using the following command. 

```php 
php artisan backup:run
```
## Deleting a Backup (CLI)

Options to delete a backup is available in the admin panel. You may also run the following command to and follow the cleanup rules. 

```php 
php artisan backup:clean
```

If you only need to backup the db, run:


```php 
php artisan backup:run --only-db
```

If you only need to backup the files, and want to skip dumping the databases, run:

```php 
php artisan backup:run --only-db
```


We used the `spatie/laravel-backup` package and to know more about this package please visit https://spatie.be/docs/laravel-backup/