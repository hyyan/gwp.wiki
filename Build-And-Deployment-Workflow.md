GWP uses [Phing](https://github.com/phingofficial/phing) as its build system , and you are completely free to use it or not. but it is Recommended. cause it will help you automate the whole process from building your theme to deploying you app in staging or production servers.

## Available Phing Targets 

running `bin/phing` command will display available phing targets : 

```bash
$ bin/phing
Buildfile: C:\Users\Hyyan\Desktop\gwp\build.xml

Gwp Project > help:

Buildfile: C:\Users\Hyyan\Desktop\gwp\build.xml
Default target:
-------------------------------------------------------------------------------
 help                 Display help message about available targets

Main targets:
-------------------------------------------------------------------------------
 build                Basic build target
 ftp-deploy           Basic ftp deploy target
 gwp:apache-htaccess  Create htaccess file to handle domain to web redirect
 gwp:archive          Build new archive file for the project
 gwp:clean            Clean the build dir
 gwp:composer         Install dependencies using composer
 gwp:copy             Copy required files to clean dir
 gwp:env              Copy the .env.X file to given copy dir
 gwp:fetch            Fetch project source code
 gwp:ftp-generate     Generate the deployment file
 gwp:ftp-sync         Synchronize files throw FTP
 help                 Display help message about available targets
 package              Basic package target


BUILD FINISHED

Total time: 6.2761 seconds
```
## Understand Build Workflow 

> The default workflow expect you are using Git to version your app and (ftp/sftp/ftps) for deployment .

### Properties File

`build/build.properties` is the main build configuration file , and all its properties can be overridden by other environments by using the file in `build/environments/{ENV_NAME}/{ENV_NAME}.properties`.

Almost all properties were set to make sense for all environments , if you have to change something then it will be the following properties :

```properties
# The repository to clone
fetch.repo = git@github.com:hyyan/gwp.git
# the command to use to clone the repo 
fetch.cmd = git

# path for composer file 
composer.path = C:/ProgramData/Composer/bin/composer.phar
```

### Build steps

After setting up the correct build properties , you can run the following command to build your project : 

`bin/phing gwp:build -D env=staging -D version=master`

The previous command will run the following steps in order :

1. `gwp:clean` : will clean the `.build` dir , which contains fetched repo content
2. `gwp:fetch` : Will fetch your app with given version from Git repo into `.build` dir 
3. `gwp:composer` : Will install app dependencies using composer
4. `gwp:copy` : copy app required files from `.build` into `dist/deploy` dir using patterns file placed in the `build/excludes/copy.txt'
5. `gwp:env` : copy the write `.env.ENV_NAME` file into `dist/deploy` folder
5. `gwp:apache-htaccess` : generate the correct .htaccess file for current environment

Now , you have clean build in the `dist/deploy` dir

###Packaging App

If you want to package you app in zip file , you can replace the build command with following one : 

`bin/phing gwp:package -D env=staging -D version=master` 

> You can control which files to exclude from package using patterns in the `build/excludes/archive.txt` file

### Deploying App

GWP , comes with only one way for deploying using the [dg/ftp-deployment](https://github.com/dg/ftp-deployment).

> **FTP Deployment** : tool for automated deployment of web applications to an FTP server(ftp,sftp,ftps) , which will upload only changed files.

In order to deploy your build from `dist/deploy` folder to your server , you need to follow these two steps :

1. Create the deployment config file in your app root : `{ENV_NAME}-deploy.ini`
the content of this file , will contains your ftp credential. 

2. run the following command to build and deploy : 

`bin/phing gwp:ftp-deploy -D env=staging -D version=master` 

**How is `{ENV_NAME}-deploy.ini` looks like ?**
```ini

[Staging Deploy] 
; remote FTP server
remote = ftp://user:secretpassword@ftp.example.com/directory
; you can use ftps:// or sftp:// protocols (sftp requires SSH2 extension)

; FTP passive mode
passivemode = yes

; local path (optional)
local = ./dist/deploy

; files to preprocess (defaults to *.js *.css)
preprocess = no

```