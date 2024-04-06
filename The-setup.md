# Welcome to the d10-playground wiki!

## Intro  
As the name suggests, this is a playground for me to test out code and try new things on the latest stable Drupal release. I use this as a gateway to create patches for Drupal contrib, test contrib patches and to write blog posts relating to Drupal. Feel free to check it out at https://medium.com/@pasankg

## Setting Up
I use DDEV as my local developer environment and I will add the config file for your reference.

Please see https://ddev.readthedocs.io/en/latest/users/quickstart/#drupal for more details on setting up DDEV locally.
Below is my `config.yml` that is created using `ddev config` command.

```
name: d10-playground-v2
type: drupal10
docroot: web
php_version: "8.2"
webserver_type: nginx-fpm
xdebug_enabled: true
additional_hostnames: []
additional_fqdns: []
database:
    type: mysql
    version: "8.0"
use_dns_when_possible: true
composer_version: "2"
web_environment: []
```

These are the containers that are running for this project on my local. You can add as much or less additional services like phpmyadmin or Solr etc. 
![Screenshot 2024-04-04 at 9 14 41 pm](https://github.com/pasankg/d10-playground/assets/28031792/19f90502-de9e-4d30-afeb-dfb0d7229edc)

And for local development, I have my local settings and local services files.

<img width="355" alt="Screenshot 2024-04-04 at 9 18 06 pm" src="https://github.com/pasankg/d10-playground/assets/28031792/bbd225fe-fd4a-400a-a139-74eed4426238">


The `settings.ddev.php` is auto generated and I've added the last few lines manually to disable CSS and JS aggregation and to add a custom services file. Make sure to remove the top most DDEV auto generated annotation to avoid this file being recreated upon DDEV restart

```
<?php

$host = "db";
$port = 3306;
$driver = "mysql";

$databases['default']['default']['database'] = "db";
$databases['default']['default']['username'] = "db";
$databases['default']['default']['password'] = "db";
$databases['default']['default']['host'] = $host;
$databases['default']['default']['port'] = $port;
$databases['default']['default']['driver'] = $driver;

$settings['hash_salt'] = 'ef1a877430935f6994750c3bb1af5678a4103ab10fecba309c9bc0f40499837e';

// This will prevent Drupal from setting read-only permissions on sites/default.
$settings['skip_permissions_hardening'] = TRUE;

// This will ensure the site can only be accessed through the intended host
// names. Additional host patterns can be added for custom configurations.
$settings['trusted_host_patterns'] = ['.*'];

// Don't use Symfony's APCLoader. ddev includes APCu; Composer's APCu loader has
// better performance.
$settings['class_loader_auto_detect'] = FALSE;

// Set $settings['config_sync_directory'] if not set in settings.php.
if (empty($settings['config_sync_directory'])) {
  $settings['config_sync_directory'] = 'web/config/default';
}

// Override drupal/symfony_mailer default config to use Mailpit
$config['symfony_mailer.mailer_transport.sendmail']['plugin'] = 'smtp';
$config['symfony_mailer.mailer_transport.sendmail']['configuration']['user']='';
$config['symfony_mailer.mailer_transport.sendmail']['configuration']['pass']='';
$config['symfony_mailer.mailer_transport.sendmail']['configuration']['host']='localhost';
$config['symfony_mailer.mailer_transport.sendmail']['configuration']['port']='1025';

// Enable verbose logging for errors.
// https://www.drupal.org/forum/support/post-installation/2018-07-18/enable-drupal-8-backend-errorlogdebugging-mode
$config['system.logging']['error_level'] = 'verbose';

$config['system.performance']['css']['preprocess'] = FALSE;
$config['system.performance']['js']['preprocess'] = FALSE;

$settings['container_yamls'][] = $app_root . '/' . $site_path . '/local.services.yml';
```

In `local.services.yml` file, I have added below,

```
parameters:
  renderer.config:
    required_cache_contexts: ['languages:language_interface', 'theme', 'user.permissions']
    auto_placeholder_conditions:
      max-age: 0
      contexts: ['session', 'user']
      tags: []
    debug: true
  http.response.debug_cacheability_headers: true
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory
```

## Importing the database
I've added my local database as a starting point where you can import the configurations into.
To import the database, run below command.
`ddev import-db --file=04-04-2024.sql.gz`

[04-04-2024.sql.gz](https://github.com/pasankg/d10-playground/files/14893266/04-04-2024.sql.gz)

