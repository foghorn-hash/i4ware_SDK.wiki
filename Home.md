# Welcome to the i4ware - SDK wiki!

## Install Development Environment

This guide explains how to install the i4ware SDK development environment for:

- Windows
- macOS
- Ubuntu Linux
- Red Hat Enterprise Linux / Rocky Linux / AlmaLinux

---

# Install XAMPP with PHP 8.2+

Please install XAMPP with PHP 8.2 or newer from the address below:

https://www.apachefriends.org/download.html

> **Important!**
>
> Laravel 12 does not work with PHP 7.x or PHP 8.1.

Before running `composer install`, enable required PHP extensions in `php.ini`.

Windows location:

```text
C:\xampp\php\php.ini
```

Enable:

```ini
extension=zip
extension=sodium
extension=gd
```

Restart Apache from the XAMPP Control Panel.

---

# Install Composer

Download Composer:

https://getcomposer.org/download/

Verify installation:

```bash
composer --version
```

---

# Install Node.js LTS

Download Node.js LTS:

https://nodejs.org/en/download/

Verify installation:

```bash
node -v
npm -v
```

---

# Install Back-end

Run XAMPP as Administrator.

Start:

- Apache
- MySQL

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

Create a database.

Go to:

```text
C:\xampp\htdocs\i4ware_SDK\saas-app
```

Copy:

```text
.env.example
```

to:

```text
.env
```

Edit `.env`:

```env
APP_DOMAIN_ADMIN=www.i4ware.fi
APP_DOMAIN_ADMIN_FULLNAME="John Doe"
APP_DOMAIN_ADMIN_EMAIL=john.doe@i4ware.fi
APP_DOMAIN_ADMIN_PASSWORD=12345678
APP_DOMAIN_ADMIN_COMPANY="i4ware Software"
```

Used by:

```bash
php artisan db:seed
```

OpenAI and Pusher configuration:

```env
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

OPENAI_API_KEY=
OPENAI_MAX_TOKENS=1500
```

Services:

https://openai.com/api/

https://pusher.com/

Run commands inside:

```text
C:\xampp\htdocs\i4ware_SDK\saas-app
```

```bash
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan passport:install
php artisan storage:link
```

---

# Install Miniconda and Python for 3D File Generator on Ubuntu

Install dependencies:

```bash
sudo apt update
sudo apt install -y wget bzip2 build-essential
```

Install Miniconda:

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

bash Miniconda3-latest-Linux-x86_64.sh -b -p "/home/ubuntu/miniconda3"
```

Initialize Conda:

```bash
eval "$(/home/ubuntu/miniconda3/bin/conda shell.bash hook)"
conda init
```

Install CAD dependencies:

```bash
sudo apt install -y \
    freeglut3-dev \
    libglu1-mesa-dev \
    libfreetype6-dev \
    libx11-dev \
    libxext-dev \
    libxi-dev \
    libtbb-dev \
    libgl1-mesa-dev \
    libgl2ps-dev \
    cmake \
    build-essential
```

Create environment:

```bash
conda create -n cad python=3.10 -y
conda activate cad
```

Configure Conda Forge:

```bash
conda config --env --add channels conda-forge
conda config --env --set channel_priority strict
```

Install CAD packages:

```bash
conda install -y pythonocc-core=7.7.0 pyopengl pillow -c conda-forge
```

Install mesh tools:

```bash
conda install -y meshio trimesh -c conda-forge
```

Website:

https://www.anaconda.com/

---

# Install Front-end

Go to:

```text
C:\xampp\htdocs\i4ware_SDK\login-form
```

Copy:

```text
.env.sample
```

to:

```text
.env.local
```

Edit:

```env
REACT_APP_PUSHER_KEY=
REACT_APP_PUSHER_CLUSTER=
```

Pusher:

https://pusher.com/

Install dependencies:

```bash
npm install --legacy-peer-deps
```

Start front-end:

```bash
npm start
```

Usually available at:

```text
http://localhost:3000
```

---

# XAMPP Tomcat Setup

Tomcat usually fails because:

- Java is missing
- `JAVA_HOME` is incorrect
- Ports are already used

---

## Install Java JDK 17

Recommended:

```text
Eclipse Temurin JDK 17
```

Download:

https://adoptium.net/temurin/releases/?version=17

Verify:

```bash
java -version
javac -version
```

---

## Set JAVA_HOME

Open:

```text
Control Panel → System → Advanced system settings → Environment Variables
```

Add:

```text
JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-17.x.x
```

Add to `Path`:

```text
%JAVA_HOME%\bin
```

Restart XAMPP.

---

## Check Tomcat Ports

Default ports:

```text
8080
8005
8009
```

Check usage:

```bash
netstat -ano | findstr :8080
netstat -ano | findstr :8005
netstat -ano | findstr :8009
```

---

## Change Tomcat Ports

Open:

```text
C:\xampp\tomcat\conf\server.xml
```

Example:

```xml
<Server port="8006" shutdown="SHUTDOWN">
<Connector port="8081" protocol="HTTP/1.1">
<Connector protocol="AJP/1.3" port="8010">
```

Restart XAMPP.

---

## Check Logs

Open:

```text
C:\xampp\tomcat\logs\catalina.log
```

or:

```text
C:\xampp\tomcat\logs\localhost.log
```

---

## Run XAMPP as Administrator

Right-click:

```text
xampp-control.exe
```

Select:

```text
Run as administrator
```

Most common fix:

- Install JDK 17
- Configure `JAVA_HOME`
- Free port `8080`
- Restart XAMPP

---

# Java / Tomcat Deployment

Deploy applications here:

```text
C:\xampp\tomcat\webapps\
```

Recommended structure:

```text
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
```

Build WAR:

```bash
mvn clean package
```

Copy:

```text
java-app/target/java-app.war
```

to:

```text
C:\xampp\tomcat\webapps\
```

Application URL:

```text
http://localhost:8080/java-app/
```

---

# Simple Java GitHub Setup

Clone repository:

```bash
cd C:\xampp\htdocs

git clone https://github.com/foghorn-hash/i4ware_SDK.git

cd i4ware_SDK

mkdir java-app
```

Create Maven project:

```bash
cd java-app

mvn archetype:generate ^
  -DgroupId=fi.i4ware.sdk ^
  -DartifactId=java-app ^
  -DarchetypeArtifactId=maven-archetype-webapp ^
  -DinteractiveMode=false
```

Commit:

```bash
git add java-app
git commit -m "Add Java web application for Tomcat"
git push origin main
```

---

# Jenkins CI/CD Configuration for saas-app

Repository:

https://github.com/foghorn-hash/i4ware_SDK/tree/main/saas-app

Project includes:

- Composer dependencies
- PHPUnit tests
- Laravel Mix assets
- Queue-based functionality

---

# Jenkins Requirements

Install:

- Jenkins
- Git
- PHP 8.2+
- Composer
- Node.js
- npm
- MySQL
- Java JDK 17
- Apache or Nginx

---

# Recommended Jenkins Plugins

Required:

- Git Plugin
- Pipeline Plugin
- GitHub Integration Plugin
- Credentials Binding Plugin
- Workspace Cleanup Plugin
- JUnit Plugin
- HTML Publisher Plugin

Optional:

- Warnings NG
- JaCoCo
- SSH Agent Plugin

---

# Jenkins Job Setup

Create job:

```text
New Item → Pipeline → i4ware-sdk-saas-app
```

Configure:

```text
Pipeline Definition: Pipeline script from SCM
SCM: Git
Repository URL: https://github.com/foghorn-hash/i4ware_SDK.git
Branch: main
Script Path: saas-app/Jenkinsfile
```

---

# Environment Configuration

Example:

```env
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
```

---

# Queue Worker Setup

Example Supervisor config:

```ini
[program:i4ware-saas-queue]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/i4ware_SDK/saas-app/artisan queue:work --sleep=3 --tries=3 --timeout=120
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/i4ware_SDK/saas-app/storage/logs/queue.log
```

Run:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start i4ware-saas-queue:*
```

---

# Summary

This setup provides:

- Laravel 12 environment
- React front-end
- OpenAI support
- Pusher support
- Java/Tomcat support
- Jenkins CI/CD
- Python CAD tooling
- Queue workers
- Cross-platform support