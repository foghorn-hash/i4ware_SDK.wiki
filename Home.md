Welcome to the i4ware - SDK wiki!

## Install Development Environment

### Install a XAMPP with PHP 8.2.+

Please install a XAMPP with PHP 8.2.+ from address below:

[https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html) 

**Important! Laravel 9 do not work with PHP 7 and or 8.1.**

Before you run composer install command in Windows PowerShell/CMD/Terminal you need to enable various PHP extension in php.ini file in folder C:\xampp\php.

_List of PHP extensions to enable is zip, sodium and gd. Please restart XAMPP Apache 2 after change of php.ini file._

### Install a Composer

Please install a composer from address below:

[ https://getcomposer.org/download/]( https://getcomposer.org/download/)

### Install a Node.js LTS

Please install a Node.js LTS from address below:

[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

## Install Back-end

Run XAMPP as Administrator.

Go to phpMyAdmin and create database for this.

Go to folder C:\xampp\htdocs\i4ware_SDK\saas-app.

Copy .env.example with name .env

Edit .env and add right settings.

`APP_DOMAIN_ADMIN=www.i4ware.fi`

`APP_DOMAIN_ADMIN_FULLNAME="Jon Doe"`

`APP_DOMAIN_ADMIN_EMAIL=don.joe@i4ware.fi`

`APP_DOMAIN_ADMIN_PASSWORD=12345678`

`APP_DOMAIN_ADMIN_COMPANY="i4ware Software"`

Settings above is for admin domain case when you run php artisan db:seed command.

`PUSHER_APP_ID=`

`PUSHER_APP_KEY=`

`PUSHER_APP_SECRET=`

`PUSHER_APP_CLUSTER=mt1`

`OPENAI_API_KEY=`

`OPENAI_MAX_TOKENS=1500`

Settings above is for OpenAI ([https://openai.com/api/](https://openai.com/api/)) and Pusher ([https://pusher.com/](https://pusher.com/)) support.

Then run commands below in C:\xampp\htdocs\i4ware_SDK\saas-app folder on Windows PowerShell/CMD/Terminal.

`composer install`

`php artisan key:generate`

`php artisan migrate`

`php artisan db:seed`

`php artisan passport:install`

`php artisan storage:link`

### Install Miniconda and Pyhton for 3D file generator on Ubuntu

`sudo apt update
sudo apt install -y wget bzip2 build-essential`

`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -p "/home/ubuntu/miniconda3"`

`eval "$(/home/ubuntu/miniconda3/bin/conda shell.bash hook)"
conda init`

`sudo apt update
sudo apt install -y \
    freeglut3-dev libglu1-mesa-dev \
    libfreetype6-dev libx11-dev libxext-dev libxi-dev \
    libtbb-dev libgl1-mesa-dev libgl2ps-dev \
    cmake build-essential`

`conda create -n cad python=3.10 -y
conda activate cad
conda config --env --add channels conda-forge
conda config --env --set channel_priority strict`

`conda install -y pythonocc-core=7.7.0 pyopengl pillow -c conda-forge`

`conda install -y meshio trimesh -c conda-forge`

https://www.anaconda.com/

## Install Front-end

Go to folder C:\xampp\htdocs\i4ware_SDK\login-form.

Copy .env.sample with name .env.local

Edit .env.local and add right settings for REACT_APP_PUSHER_KEY= and REACT_APP_PUSHER_CLUSTER= which you get from Pusher www-site at [https://pusher.com/](https://pusher.com/).

Then run command below in C:\xampp\htdocs\i4ware_SDK\login-form on Windows PowerShell/CMD/Terminal.

`npm install --legacy-peer-deps`

To run and/or start front-end you can just run command below on Windows PowerShell/CMD/Terminal.

`npm start`

Tomcat in XAMPP usually fails because Java is missing, JAVA_HOME is wrong, or ports are already used.

1. Install Java JDK

Install Java JDK, not only JRE.

Recommended:

Eclipse Temurin JDK 17

After install, check:

java -version
javac -version

Both should work.

2. Set JAVA_HOME

On Windows:

Control Panel → System → Advanced system settings → Environment Variables

Add system variable:

JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-17.x.x

Then add to Path:

%JAVA_HOME%\bin

Restart XAMPP Control Panel.

3. Check Tomcat ports

Tomcat usually uses:

8080
8005
8009

Check if they are busy:

netstat -ano | findstr :8080
netstat -ano | findstr :8005
netstat -ano | findstr :8009

If something uses them, either stop that process or change Tomcat ports.

4. Change Tomcat ports in XAMPP

Open:

xampp\tomcat\conf\server.xml

Change these if needed:

<Server port="8005" shutdown="SHUTDOWN">
<Connector port="8080" protocol="HTTP/1.1">
<Connector protocol="AJP/1.3" port="8009">

Example safe changes:

<Server port="8006" shutdown="SHUTDOWN">
<Connector port="8081" protocol="HTTP/1.1">
<Connector protocol="AJP/1.3" port="8010">

Then restart XAMPP and start Tomcat.

5. Check logs

Open:

xampp\tomcat\logs\catalina.log

or:

xampp\tomcat\logs\localhost.log

The exact error is usually there.

6. Start XAMPP as Administrator

Right-click:

xampp-control.exe → Run as administrator
Most likely fix

Install JDK 17, set JAVA_HOME, restart XAMPP, and make sure port 8080 is free.

Yes. In XAMPP, put Java/Tomcat source here:

C:\xampp\tomcat\webapps\

Recommended structure for GitHub:

i4ware_SDK/
  java-app/
    src/
      main/
        java/
        webapp/
          WEB-INF/
            web.xml
    pom.xml
    README.md

For XAMPP Tomcat deployment, build a .war file:

mvn clean package

Then copy:

java-app/target/java-app.war

to:

C:\xampp\tomcat\webapps\

Tomcat will auto-deploy it as:

http://localhost:8080/java-app/
Simple GitHub setup
cd C:\xampp\htdocs\i4ware_SDK
mkdir java-app
cd java-app
git init

Better: clone your existing SDK repo first:

cd C:\xampp\htdocs
git clone https://github.com/foghorn-hash/i4ware_SDK.git
cd i4ware_SDK
mkdir java-app

Then create Java project:

cd java-app
mvn archetype:generate ^
  -DgroupId=fi.i4ware.sdk ^
  -DartifactId=java-app ^
  -DarchetypeArtifactId=maven-archetype-webapp ^
  -DinteractiveMode=false

Commit to GitHub:

git add java-app
git commit -m "Add Java web application for Tomcat"
git push origin main
Best location summary

Source code:

C:\xampp\htdocs\i4ware_SDK\java-app

Compiled WAR deployment:

C:\xampp\tomcat\webapps\java-app.war

Browser URL:

http://localhost:8080/java-app/

## Jenkins CI/CD Configuration for saas-app

This guide explains how to configure Jenkins CI/CD for the `saas-app` Laravel project.

Repository path:

```text
https://github.com/foghorn-hash/i4ware_SDK/tree/main/saas-app

The project is a Laravel application with Composer dependencies, PHPUnit tests, Laravel Mix frontend assets, and queue-based functionality.

Requirements

Install the following on the Jenkins server:

Jenkins
Git
PHP 8.1 or newer
Composer
Node.js and npm
MySQL or another supported database
Java, required by Jenkins
Web server such as Apache or Nginx

The project currently requires PHP ^8.1 and Laravel Framework ^12.0 in composer.json. The frontend build uses Laravel Mix through npm scripts in package.json.

Recommended Jenkins Plugins

Install these Jenkins plugins:

Git plugin
Pipeline plugin
GitHub Integration plugin
Credentials Binding plugin
Workspace Cleanup plugin
JUnit plugin
HTML Publisher plugin

Optional plugins:

Warnings Next Generation
JaCoCo or coverage plugin
SSH Agent plugin
Jenkins Job Setup

Create a new Jenkins job:

New Item → Pipeline → i4ware-sdk-saas-app

Then configure:

Pipeline definition: Pipeline script from SCM
SCM: Git
Repository URL: https://github.com/foghorn-hash/i4ware_SDK.git
Branch: main
Script Path: saas-app/Jenkinsfile
Environment File

Create a Jenkins credential for the Laravel .env file.

Example .env values:

APP_NAME=i4ware_SDK
APP_ENV=testing
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=i4ware_test
DB_USERNAME=jenkins
DB_PASSWORD=secret

QUEUE_CONNECTION=database
CACHE_STORE=file
SESSION_DRIVER=file

Laravel queues must be configured because video compression requires queue support.

Example Jenkinsfile

Create this file:

saas-app/Jenkinsfile

Content:

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        APP_ENV = 'testing'
        COMPOSER_ALLOW_SUPERUSER = '1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Prepare Workspace') {
            steps {
                dir('saas-app') {
                    sh 'cp .env.example .env || true'
                }
            }
        }

        stage('Install PHP Dependencies') {
            steps {
                dir('saas-app') {
                    sh 'composer install --no-interaction --prefer-dist --optimize-autoloader'
                }
            }
        }

        stage('Install Node Dependencies') {
            steps {
                dir('saas-app') {
                    sh 'npm install'
                }
            }
        }

        stage('Build Frontend Assets') {
            steps {
                dir('saas-app') {
                    sh 'npm run production'
                }
            }
        }

        stage('Laravel Setup') {
            steps {
                dir('saas-app') {
                    sh 'php artisan key:generate --force'
                    sh 'php artisan config:clear'
                    sh 'php artisan cache:clear'
                    sh 'php artisan route:clear'
                    sh 'php artisan view:clear'
                }
            }
        }

        stage('Database Migration') {
            steps {
                dir('saas-app') {
                    sh 'php artisan migrate --force'
                }
            }
        }

        stage('Run Tests') {
            steps {
                dir('saas-app') {
                    sh './vendor/bin/phpunit --log-junit build/phpunit.xml'
                }
            }
            post {
                always {
                    junit 'saas-app/build/phpunit.xml'
                }
            }
        }

        stage('Generate Documentation') {
            steps {
                dir('saas-app') {
                    sh 'mkdir -p build/docs'
                    sh 'php artisan route:list > build/docs/routes.txt'
                    sh 'php artisan about > build/docs/laravel-about.txt || true'
                }
            }
        }

        stage('Archive Build Artifacts') {
            steps {
                archiveArtifacts artifacts: 'saas-app/build/**/*', fingerprint: true
            }
        }
    }

    post {
        always {
            cleanWs()
        }

        success {
            echo 'Jenkins build completed successfully.'
        }

        failure {
            echo 'Jenkins build failed.'
        }
    }
}
GitHub Webhook

In GitHub, open:

Repository → Settings → Webhooks → Add webhook

Use:

Payload URL: https://your-jenkins-domain/github-webhook/
Content type: application/json
Events: Just the push event

Then in Jenkins job settings, enable:

GitHub hook trigger for GITScm polling
Deployment Step

For production deployment, add a deployment stage after successful tests.

Example:

stage('Deploy') {
    when {
        branch 'main'
    }
    steps {
        sh '''
            echo "Deploy application here"
            # rsync, SSH deploy, Docker deploy, or cloud deployment
        '''
    }
}
Queue Worker

Because the application uses queue-based processing, configure a queue worker on the server.

Example Supervisor configuration:

[program:i4ware-saas-queue]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/i4ware_SDK/saas-app/artisan queue:work --sleep=3 --tries=3 --timeout=120
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/i4ware_SDK/saas-app/storage/logs/queue.log

Then run:

sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start i4ware-saas-queue:*
Optional Documentation Automation

This Jenkins setup can also be extended to generate technical documentation automatically.

Possible outputs:

Laravel route documentation
PHPUnit reports
HTML build reports
API documentation
UML diagrams
Extra Javadoc-style documentation report

This makes the project an example of how to build and document a Jenkins CI/CD pipeline for a Laravel SaaS application.

::contentReference[oaicite:1]{index=1}