The prefer way to install **Ashv** is via `composer`. If you do not have `composer` installed, you can get it installed quickly following guide at it's [official website](https://getcomposer.org/).
After installing **composer**, open **Command Prompt** or **Terminal**, `cd` in your directory and run below command:

```bash
composer require vaibhavpandeyvpz/ashv
```

Create a file named `index.php` in current folder and paste below contents:

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

$app = new Ashv\Application();

$app->get('/hello', function ($request, $container) {
    $response = $container->get('response');
    $response->getBody()->write('Hello world!');
    return $response;
});

$app->handle();
```

After saving the file with above contents, you can try accessing it via a **web-browser**. For this, you first need to serve this file over a **web-server**. Fortunately, [PHP](http://php.net/) since version **5.4** includes a [development server](http://php.net/manual/en/features.commandline.webserver.php) which you can start using **Command Prompt** or **Terminal** as follows.

```bash
php -S localhost:8080 index.php
```

Now try visiting [http://localhost:8080](http://localhost:8080) in your browser, you should see text ```Hello world!```.

**Note:** For [Apache](https://httpd.apache.org/) users ([XAMPP](https://www.apachefriends.org/index.html), [WAMP](https://bitnami.com/stack/wamp) or [MAMP](https://bitnami.com/stack/mamp)), they can create **.htaccess** in their project directory with following contents to enable **rewrites**:

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [QSA,L]
```