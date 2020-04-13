Connection to the database is made using parameters in a configuration file **local/config/database.inc.php** 

For PosgreSQL the content of that file can be:

```php
<?php
$conf['dblayer'] = 'pgsql';
$conf['db_base'] = 'database_name';
$conf['db_host'] = 'localhost';
$conf['db_user'] = 'database_user';
$conf['db_password'] = 'database_password';
$conf['db_prefix'] = 'phyxo_';
```
If you'd prefer using connection through unix socket, you can change db_host and have something like that:
```php
<?php
$conf['dblayer'] = 'pgsql';
$conf['db_base'] = 'database_name';
$conf['db_host'] = '/var/run/postgresql'; // directory that contains the socket file.
$conf['db_user'] = 'database_user';
$conf['db_password'] = 'database_password';
$conf['db_prefix'] = 'phyxo_';
```
For MySQL the content of that file can be:

```php
<?php
$conf['dblayer'] = 'mysql';
$conf['db_base'] = 'path_to_database';
$conf['db_host'] = 'localhost';
$conf['db_user'] = 'database_user';
$conf['db_password'] = 'database_password';
$conf['db_prefix'] = 'phyxo_';
```
For SQLite the content of that file can be:

```php
<?php
$conf['dblayer'] = 'sqlite';
$conf['db_base'] = 'database_name';
$conf['db_prefix'] = 'phyxo_';
```
