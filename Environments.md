The GWP has its own way for defining WordPress configurations. It's done on purpose to facilitate collaboration. By default, the GWP comes with a local , staging and a production environments pre-configured.

You'll start by registering your database credentials and application URLs into a .env.{environment} file located in the root directory of your project. Then you'll be able to define your environment configurations by modifying files located in the config directory.

##Load your environment

Let's start by installing your WordPress application on a local environment.

> Follow the same steps for a staging/production environment or any custom ones.

### 1 - Set your credentials and URLs

Open the default .env.local file located in the root of your project. Fill in the values with your local database credentials and specify your host URLs.

```properties
DB_NAME          =  gwp
DB_USER          =  root
DB_PASSWORD      =	
DB_HOST          =  localhost

WP_HOME          =  http://gwp.localhost.com
WP_HOME_PLAIN    =  gwp.localhost.com

WP_SITEURL       =  http://gwp.localhost.com/cms
WP_SITEURL_PLAIN =  gwp.localhost.com/cms
```
> All defined variables are required. You can retrieve those values any time by using the PHP function getenv('DB_NAME');.

###2 - Identify your environments

In order for the GWP to identify your local environment, you have to register your machine/computer hostname in the environment.php file located inside the config directory.

**Find hostname on *NIX**

Open your Terminal and simply run the following command: `hostname`

**Find hostname on Windows**

Open your Console and run the following command: `ipconfig/all`
Look at the first displayed line Host Name.

Once you get your hostname, open the environment.php file and edit environments names :

```php
<?php

/* 
 * This file is part of the hyyan/gwp package.
 * (c) Hyyan Abo Fakher <tiribthea4hyyan@gmail.com>
 * 
 * For the full copyright and license information, please view the LICENSE
 * file that was distributed with this source code.
 */

/*
 * Setup environmens
 * 
 * In order for the GWP to identify your local environment, you have to 
 * register your machine/computer hostname.
 */
return array(
    'local'         => 'Hyyan-Lab' ,
    'production'    => 'device name' ,
    'staging'       => 'device name' ,
);
```

> The key defined in the environment.php file is used to load the .env.{$environment} file and also the {$environment}.php file located in the config/environments directory.

### 3 - Shared environment configuration

Some WordPress configurations are the same whatever environment you're using, like the authentication salts,...

Common configuration can be found into the `shared.php` file stored in the config directory.

In order to define shared configuration, you can edit this `shared.php` file. Fill in default configuration or add custom ones.