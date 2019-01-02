# Installation

Clone this repository:
```sh
$ git clone git@github.com:nikrou/phyxo.git
```

Install composer following instruction on [composer documentation](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos).
I supposed you have installed composer globally or in your path.

Go in the directory created (phyxo) and retrieve dependencies:

```sh
$ composer install
```

Create mandatory directories:
```sh
$ create var upload plugins _data
```

And give appropriate permissions to var, upload, plugins, themes, language, for the user (apache, www-data, ...) who will serve pages:
```sh
$ sudo setfacl -R -m u:www-data:rwx -m u:`whoami`:rwx var upload plugins themes language _data local
$ sudo setfacl -dR -m u:www-data:rwx -m u:`whoami`:rwx var upload plugins themes language _data local
```

You must compile admin assets (css and javascript files):
```sh
$ cd admin/theme
$ npm ci
$ npm run build
```

## Finish installation in your favorite browser:

### With php build-in web server:

Copy the content of [router.php](router.php) locally and run:
```sh
$ php -S localhost:8000 -t . router.php
```
Open your browser following http://localhost:8000

### With symfony web-server-bundle:

Install web-server bundle:
```sh
$ composer require symfony/web-server-bundle
```
And now you can simply run:
```sh
$ ./bin/console server:run --docroot=.
```
Open your browser following http://localhost:8000

### Using nginx

### Using apache
