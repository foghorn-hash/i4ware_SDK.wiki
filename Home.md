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