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

# Laravel Environment Variable Explanations

## APP_IS_HOUSE_USE=false

```env
APP_IS_HOUSE_USE=false
```

This variable is used as a custom application flag.

Purpose:

- Enables or disables internal/private "house use" features
- Can be used to restrict functionality to internal company usage
- Can hide customer-facing features during development or testing
- Useful for staging/demo/internal environments

Example usage in Laravel:

```php
if (env('APP_IS_HOUSE_USE')) {
    // Internal company-only functionality
}
```

Typical values:

| Value | Meaning |
|---|---|
| `true` | Internal/private/company-only mode enabled |
| `false` | Public/customer mode enabled |

Recommended production value:

```env
APP_IS_HOUSE_USE=false
```

---

# APP_ASSET_URL=http://localhost/i4ware_SDK/saas-app/public/storage

```env
APP_ASSET_URL=http://localhost/i4ware_SDK/saas-app/public/storage
```

This variable defines the base URL for public assets and storage files.

Used for:

- Uploaded images
- Videos
- PDF files
- Storage files
- CDN URLs
- Asset generation

Typical Laravel usage:

```php
asset('image.png')
Storage::url('file.pdf')
```

Development example:

```env
APP_ASSET_URL=http://localhost/i4ware_SDK/saas-app/public/storage
```

Production example:

```env
APP_ASSET_URL=https://cdn.app.tld/storage
```

or:

```env
APP_ASSET_URL=https://backend.app.tld/storage
```

Important:

Laravel storage symlink must exist:

```bash
php artisan storage:link
```

Which creates:

```text
public/storage -> storage/app/public
```

---

# APP_NGROK_URL=

```env
APP_NGROK_URL=
```

This variable stores the public ngrok tunnel URL.

Used for:

- Mobile app testing
- Webhook testing
- External API callbacks
- OpenAI webhook testing
- Pusher/WebSocket testing
- Temporary public development URLs

Example:

```env
APP_NGROK_URL=https://abc123.ngrok-free.app
```

Example use case:

Developer runs:

```bash
ngrok http 8000
```

Generated public URL:

```text
https://abc123.ngrok-free.app
```

Laravel application can then use:

```php
env('APP_NGROK_URL')
```

to generate public callback URLs.

Common usage examples:

- Stripe webhooks
- PayPal callbacks
- OpenAI integrations
- Mobile app API testing
- External OAuth testing

Production servers usually leave this empty:

```env
APP_NGROK_URL=
```

---

# APP_RECAPTCHA_SECRET_KEY=

```env
APP_RECAPTCHA_SECRET_KEY=
```

This variable stores the Google reCAPTCHA secret key.

Used for:

- Spam prevention
- Login protection
- Contact forms
- Registration forms
- Bot detection
- API abuse protection

Google reCAPTCHA website:

https://www.google.com/recaptcha/

Two required keys exist:

| Key | Purpose |
|---|---|
| Site Key | Public front-end key |
| Secret Key | Private server-side validation key |

Example:

```env
APP_RECAPTCHA_SECRET_KEY=YOUR_SECRET_KEY
```

Laravel validates reCAPTCHA token server-side.

Typical validation request:

```php
$response = Http::post(
    'https://www.google.com/recaptcha/api/siteverify',
    [
        'secret' => env('APP_RECAPTCHA_SECRET_KEY'),
        'response' => $token,
    ]
);
```

Important:

- Never expose secret key publicly
- Never commit secret keys to GitHub
- Keep `.env` private

Recommended production usage:

```env
APP_RECAPTCHA_SECRET_KEY=REAL_SECRET_KEY
```

Development environment:

```env
APP_RECAPTCHA_SECRET_KEY=
```

or use Google test keys.

# Laravel Environment Variable Explanations

# OPENAI_API_KEY

```env
OPENAI_API_KEY=your_openai_api_key_here
```

This variable stores the OpenAI API key.

Used for:

- ChatGPT integrations
- AI assistants
- AI content generation
- Image generation
- AI automation
- OpenAI API requests

Get API key from:

https://platform.openai.com/api-keys

Example Laravel usage:

```php
$apiKey = env('OPENAI_API_KEY');
```

Important:

- Never commit API keys to GitHub
- Never expose API keys publicly
- Keep `.env` private

Production example:

```env
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxx
```

Development example:

```env
OPENAI_API_KEY=
```

---

# OPENAI_MAX_TOKENS

```env
OPENAI_MAX_TOKENS=1500
```

Defines the maximum number of AI tokens allowed in OpenAI responses.

Used for:

- Limiting response size
- Cost control
- Preventing excessively large AI outputs
- Performance optimization

Example Laravel usage:

```php
'max_tokens' => env('OPENAI_MAX_TOKENS', 1500),
```

Typical values:

| Value | Purpose |
|---|---|
| `500` | Small responses |
| `1500` | Medium responses |
| `4000+` | Long AI outputs |

Recommended:

```env
OPENAI_MAX_TOKENS=1500
```

Important:

Higher token limits:

- Increase OpenAI API cost
- Increase response time
- Increase memory usage

---

# MIX_PUSHER_APP_KEY

```env
MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
```

This variable exposes the Pusher application key to Laravel Mix / front-end JavaScript.

Used for:

- Real-time notifications
- WebSocket connections
- Live chat
- Broadcasting events
- React/Vue front-end integration

Example JavaScript usage:

```javascript
process.env.MIX_PUSHER_APP_KEY
```

References backend `.env` variable:

```env
PUSHER_APP_KEY=your_key
```

---

# MIX_PUSHER_APP_CLUSTER

```env
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

Defines the Pusher cluster used by front-end applications.

Example:

```env
PUSHER_APP_CLUSTER=mt1
```

Common clusters:

| Cluster | Region |
|---|---|
| `mt1` | US East |
| `eu` | Europe |
| `ap1` | Asia Pacific |

Used by:

- Laravel Echo
- React front-end
- Vue front-end
- Real-time broadcasting

Example JavaScript:

```javascript
cluster: process.env.MIX_PUSHER_APP_CLUSTER
```

---

# NETVISOR_BASE_URL

```env
NETVISOR_BASE_URL=https://isvapi.netvisor.fi
```

Defines the Netvisor API endpoint.

Netvisor is a Finnish ERP/accounting platform.

Used for:

- Accounting integrations
- Invoice management
- Financial data synchronization
- ERP integration
- Customer synchronization

Official API endpoint:

```text
https://isvapi.netvisor.fi
```

Documentation:

https://documentation.netvisor.fi/

---

# NETVISOR_SENDER

```env
NETVISOR_SENDER=i4ware_SDK
```

Defines the sender/application identifier sent to Netvisor API.

Used for:

- API identification
- Vendor/application identification
- Request tracking

Example:

```env
NETVISOR_SENDER=i4ware_SDK
```

---

# NETVISOR_CUSTOMER_ID

```env
NETVISOR_CUSTOMER_ID=your_netvisor_customer_id
```

Defines the Netvisor customer identifier.

Used for:

- Customer account identification
- API authentication
- Tenant/account separation

Provided by Netvisor partner onboarding.

Example:

```env
NETVISOR_CUSTOMER_ID=123456
```

---

# NETVISOR_LANGUAGE

```env
NETVISOR_LANGUAGE=EN
```

Defines language used in Netvisor API responses.

Possible values:

| Value | Language |
|---|---|
| `EN` | English |
| `FI` | Finnish |
| `SV` | Swedish |

Recommended:

```env
NETVISOR_LANGUAGE=EN
```

---

# NETVISOR_ORGANISATION_ID

```env
NETVISOR_ORGANISATION_ID=your_organisation_id
```

Defines organization/company identifier inside Netvisor.

Used for:

- Multi-company ERP support
- Organization-specific API requests
- Financial data separation

Example:

```env
NETVISOR_ORGANISATION_ID=987654
```

---

# NETVISOR_CUSTOMER_KEY

```env
NETVISOR_CUSTOMER_KEY=your_netvisor_customer_key
```

Private API authentication key for Netvisor customer account.

Used for:

- API authentication
- Secure request signing
- ERP integration security

Important:

- Keep private
- Never expose publicly
- Never commit to GitHub

---

# NETVISOR_PARTNER_KEY

```env
NETVISOR_PARTNER_KEY=your_netvisor_partner_key
```

Defines Netvisor partner integration key.

Used for:

- ISV integrations
- Partner authentication
- SaaS ERP integrations

Issued by Netvisor partner program.

Important:

- Secret credential
- Store securely

---

# NETVISOR_PARTNER_ID

```env
NETVISOR_PARTNER_ID=your_partner_id
```

Defines Netvisor partner identifier.

Used together with:

- `NETVISOR_PARTNER_KEY`
- `NETVISOR_CUSTOMER_KEY`

Example:

```env
NETVISOR_PARTNER_ID=12345
```

---

# ATLASSIAN_VENDOR_ID

```env
ATLASSIAN_VENDOR_ID=your_vendor_id
```

Defines Atlassian Marketplace Vendor ID.

Used for:

- Atlassian Marketplace integrations
- Vendor authentication
- Marketplace API access

Applies to:

- Jira apps
- Confluence apps
- Atlassian Connect apps

Vendor ID provided by:

https://marketplace.atlassian.com/

---

# ATLASSIAN_USERNAME

```env
ATLASSIAN_USERNAME=your_atlassian_username
```

Defines Atlassian account username/email.

Used for:

- Jira API authentication
- Marketplace API access
- Atlassian integrations

Usually email address:

```env
ATLASSIAN_USERNAME=admin@example.com
```

---

# ATLASSIAN_PASSWORD

```env
ATLASSIAN_PASSWORD=your_atlassian_password
```

Defines Atlassian password or API token.

Modern Atlassian Cloud usually requires:

- API token instead of password

Generate token:

https://id.atlassian.com/manage-profile/security/api-tokens

Recommended:

```env
ATLASSIAN_PASSWORD=your_api_token
```

Important:

- Never expose publicly
- Never commit to GitHub

---

# PYTHON_PATH

```env
PYTHON_PATH=/opt/homebrew/Caskroom/miniconda/base/envs/cad/bin/python
```

Defines the Python executable path used by Laravel.

Used for:

- STL generation
- CAD generation
- Python automation
- OpenCascade execution
- Mesh processing
- Queue workers

Laravel can execute Python scripts using this path.

Example Laravel usage:

```php
$python = env('PYTHON_PATH');

exec("$python script.py");
```

macOS Miniconda example:

```env
PYTHON_PATH=/opt/homebrew/Caskroom/miniconda/base/envs/cad/bin/python
```

Ubuntu production example:

```env
PYTHON_PATH=/opt/miniconda3/envs/cad/bin/python
```

RHEL production example:

```env
PYTHON_PATH=/opt/miniconda3/envs/cad/bin/python
```

Windows development example:

```env
PYTHON_PATH=C:\Miniconda3\envs\cad\python.exe
```

Verify Python executable:

```bash
$PYTHON_PATH --version
```

Important:

- Must point to Conda CAD environment
- Required for OpenCascade libraries
- Used by queue workers and Laravel jobs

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

# Install Miniconda and Python 3D Generator Environment on Windows 11 Home

This guide explains how to install:

- Miniconda
- Python 3D CAD environment
- OpenCascade Python libraries
- Mesh processing libraries

Required for:

- Python 3D generator
- CAD generation
- Mesh processing
- OpenGL rendering

---

# Download Miniconda

Download Miniconda for Windows:

https://www.anaconda.com/download/success

Recommended installer:

```text
Miniconda3 Windows 64-bit
```

---

# Install Miniconda

Run installer as Administrator.

Recommended installation path:

```text
C:\Miniconda3
```

Recommended options:

- Install for:
  - All Users
- Add Miniconda to PATH:
  - Enabled
- Register Miniconda as system Python:
  - Enabled

Finish installation.

---

# Verify Installation

Open:

```text
Windows PowerShell
```

Check:

```bash
conda --version
```

Check Python:

```bash
python --version
```

---

# Create Python CAD Environment

Create Conda environment:

```bash
conda create -n cad python=3.10 -y
```

Activate environment:

```bash
conda activate cad
```

---

# Configure Conda Forge

Add Conda Forge channel:

```bash
conda config --env --add channels conda-forge
```

Set strict channel priority:

```bash
conda config --env --set channel_priority strict
```

---

# Install Python CAD Packages

Install OpenCascade and OpenGL support:

```bash
conda install -y pythonocc-core=7.7.0 pyopengl pillow -c conda-forge
```

Install mesh processing libraries:

```bash
conda install -y meshio trimesh -c conda-forge
```

---

# Verify CAD Environment

Activate environment:

```bash
conda activate cad
```

Test Python:

```bash
python --version
```

Test OpenCascade:

```bash
python -c "import OCC"
```

If no errors appear, installation is successful.

---

# Install Visual C++ Runtime

Some Python CAD packages require Visual C++ Redistributable.

Download:

https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist

Install:

```text
Microsoft Visual C++ Redistributable for Visual Studio 2015-2022
```

Restart Windows after installation.

---

# Recommended Folder Structure

Recommended development structure:

```text
C:\xampp\htdocs\i4ware_SDK\
```

Example:

```text
C:\xampp\htdocs\i4ware_SDK\saas-app
C:\xampp\htdocs\i4ware_SDK\login-form
```

---

# Running Python CAD Scripts

Activate CAD environment before running scripts:

```bash
conda activate cad
```

Run Python script:

```bash
python your_script.py
```

---

# Using Conda with Laravel Queue Workers

If Laravel executes Python scripts:

Example Laravel command:

```php
$command = 'conda activate cad && python script.py';
```

Recommended Windows batch wrapper:

Create:

```text
run-python.bat
```

Example:

```bat
@echo off

CALL C:\Miniconda3\Scripts\activate.bat cad

python %*
```

Example Laravel usage:

```php
exec('run-python.bat generator.py');
```

---

# Updating CAD Packages

Activate environment:

```bash
conda activate cad
```

Update packages:

```bash
conda update --all -y
```

---

# Remove CAD Environment

List environments:

```bash
conda env list
```

Remove environment:

```bash
conda remove -n cad --all -y
```

---

# Summary

This setup provides:

- Windows 11 Home Miniconda installation
- Python 3D generator support
- OpenCascade CAD environment
- Mesh processing libraries
- OpenGL support
- Laravel integration support
- Conda-based isolated Python environment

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

# React Front-end Environment Variable Explanations

These variables are used by the React front-end application located in:

```text
i4ware_SDK/login-form
```

Environment variables are typically stored in:

```text
.env.local
```

Example:

```env
REACT_APP_SERVER_URL=http://localhost/i4ware_SDK/saas-app/public
REACT_APP_SERVER_STORAGE_URL=http://localhost/i4ware_SDK/saas-app/storage
REACT_APP_DEFAULT_LANGUAGE=en
REACT_APP_PUSHER_KEY=your_pusher_key_here
REACT_APP_PUSHER_CLUSTER=your_cluster_here
REACT_APP_RECAPTCHA_SITE_KEY=your_recaptcha_site_key_here
```

---

# Important React Environment Variable Rule

React only exposes environment variables that begin with:

```text
REACT_APP_
```

Example:

```env
REACT_APP_SERVER_URL=http://localhost
```

Accessible in React:

```javascript
process.env.REACT_APP_SERVER_URL
```

Variables without `REACT_APP_` prefix are NOT accessible in the browser.

---

# REACT_APP_SERVER_URL

```env
REACT_APP_SERVER_URL=http://localhost/i4ware_SDK/saas-app/public
```

Defines the Laravel back-end API base URL.

Used for:

- API requests
- Authentication
- Login
- Registration
- File uploads
- Fetching data from Laravel

Example React usage:

```javascript
const apiUrl = process.env.REACT_APP_SERVER_URL;
```

Example API request:

```javascript
fetch(`${apiUrl}/api/login`)
```

Development example:

```env
REACT_APP_SERVER_URL=http://localhost/i4ware_SDK/saas-app/public
```

Production example:

```env
REACT_APP_SERVER_URL=https://backend.app.tld
```

Important:

- Must point to Laravel public directory
- Usually points to Apache/Nginx VirtualHost
- Should use HTTPS in production

---

# REACT_APP_SERVER_STORAGE_URL

```env
REACT_APP_SERVER_STORAGE_URL=http://localhost/i4ware_SDK/saas-app/storage
```

Defines the public URL for Laravel storage files.

Used for:

- Images
- Videos
- Documents
- User uploads
- Asset previews

Example React usage:

```javascript
const storageUrl = process.env.REACT_APP_SERVER_STORAGE_URL;
```

Example image rendering:

```javascript
<img src={`${storageUrl}/avatars/user.png`} />
```

Development example:

```env
REACT_APP_SERVER_STORAGE_URL=http://localhost/i4ware_SDK/saas-app/storage
```

Production example:

```env
REACT_APP_SERVER_STORAGE_URL=https://backend.app.tld/storage
```

Important:

Laravel storage symlink must exist:

```bash
php artisan storage:link
```

Creates:

```text
public/storage -> storage/app/public
```

---

# REACT_APP_DEFAULT_LANGUAGE

```env
REACT_APP_DEFAULT_LANGUAGE=en
```

Defines the default language for the React application.

Used for:

- Internationalization (i18n)
- Localization
- Default UI language
- Translation systems

Common values:

| Value | Language |
|---|---|
| `en` | English |
| `fi` | Finnish |
| `sv` | Swedish |
| `de` | German |

Example React usage:

```javascript
const language = process.env.REACT_APP_DEFAULT_LANGUAGE;
```

Typical usage with i18next:

```javascript
i18n.changeLanguage(language);
```

Recommended default:

```env
REACT_APP_DEFAULT_LANGUAGE=en
```

---

# REACT_APP_PUSHER_KEY

```env
REACT_APP_PUSHER_KEY=your_pusher_key_here
```

Defines the public Pusher application key used by React.

Used for:

- Real-time notifications
- Live chat
- WebSocket communication
- Broadcasting
- Real-time updates

Pusher website:

https://pusher.com/

Example React usage:

```javascript
key: process.env.REACT_APP_PUSHER_KEY
```

Important:

- Public key
- Safe to expose in browser
- Different from secret key

Development example:

```env
REACT_APP_PUSHER_KEY=abcd1234
```

---

# REACT_APP_PUSHER_CLUSTER

```env
REACT_APP_PUSHER_CLUSTER=your_cluster_here
```

Defines the Pusher server cluster.

Used for:

- Selecting nearest Pusher region
- WebSocket routing
- Optimizing latency

Common values:

| Cluster | Region |
|---|---|
| `mt1` | US East |
| `eu` | Europe |
| `ap1` | Asia Pacific |

Example React usage:

```javascript
cluster: process.env.REACT_APP_PUSHER_CLUSTER
```

Development example:

```env
REACT_APP_PUSHER_CLUSTER=mt1
```

Production example:

```env
REACT_APP_PUSHER_CLUSTER=eu
```

---

# REACT_APP_RECAPTCHA_SITE_KEY

```env
REACT_APP_RECAPTCHA_SITE_KEY=your_recaptcha_site_key_here
```

Defines the Google reCAPTCHA public site key.

Used for:

- Bot protection
- Spam prevention
- Login security
- Registration protection
- Contact form protection

Google reCAPTCHA:

https://www.google.com/recaptcha/

Important:

Two keys exist:

| Key | Purpose |
|---|---|
| Site Key | Public front-end key |
| Secret Key | Private Laravel validation key |

This variable stores:

```text
Public Site Key
```

Safe to expose in browser.

Example React usage:

```javascript
const siteKey = process.env.REACT_APP_RECAPTCHA_SITE_KEY;
```

Example React component:

```jsx
<ReCAPTCHA sitekey={siteKey} />
```

Development example:

```env
REACT_APP_RECAPTCHA_SITE_KEY=6LeXXXXXXXXXXXX
```

Production example:

```env
REACT_APP_RECAPTCHA_SITE_KEY=REAL_PRODUCTION_SITE_KEY
```

Important:

This must match Laravel back-end secret key:

```env
APP_RECAPTCHA_SECRET_KEY=
```

Front-end sends token → Laravel validates token using secret key.

---

# Development Environment Example

```env
REACT_APP_SERVER_URL=http://localhost/i4ware_SDK/saas-app/public

REACT_APP_SERVER_STORAGE_URL=http://localhost/i4ware_SDK/saas-app/storage

REACT_APP_DEFAULT_LANGUAGE=en

REACT_APP_PUSHER_KEY=your_pusher_key_here

REACT_APP_PUSHER_CLUSTER=mt1

REACT_APP_RECAPTCHA_SITE_KEY=your_recaptcha_site_key_here
```

---

# Production Environment Example

```env
REACT_APP_SERVER_URL=https://backend.app.tld

REACT_APP_SERVER_STORAGE_URL=https://backend.app.tld/storage

REACT_APP_DEFAULT_LANGUAGE=en

REACT_APP_PUSHER_KEY=your_production_pusher_key

REACT_APP_PUSHER_CLUSTER=eu

REACT_APP_RECAPTCHA_SITE_KEY=your_production_site_key
```

---

# Important Security Notes

Safe for browser exposure:

- `REACT_APP_PUSHER_KEY`
- `REACT_APP_PUSHER_CLUSTER`
- `REACT_APP_RECAPTCHA_SITE_KEY`

Never expose in React:

- OpenAI API keys
- Pusher secret keys
- Database passwords
- Laravel secret keys
- Netvisor keys
- Atlassian API tokens

These must stay only in Laravel `.env`.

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

# Ubuntu Server LTS Production Installation Guide

This guide explains how to install and configure a production environment for:

- Laravel 12 back-end
- React front-end
- Apache VirtualHosts
- SSL with Let's Encrypt Wildcard Certificate
- Git deployment workflow
- Ubuntu Server LTS

Recommended OS:

```text
Ubuntu Server 24.04 LTS
```

---

# Server Requirements

| Component | Recommendation |
|---|---|
| CPU | 4 vCPU |
| RAM | 8 GB |
| Storage | 100 GB SSD |
| OS | Ubuntu Server 24.04 LTS |
| PHP | 8.2+ |
| Database | MySQL 8 / MariaDB |
| Node.js | LTS |
| SSL | Let's Encrypt Wildcard |

---

# Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Install Required Packages

```bash
sudo apt install -y \
apache2 \
mysql-server \
git \
curl \
unzip \
software-properties-common \
ca-certificates \
gnupg \
lsb-release
```

---

# Install PHP 8.2+

```bash
sudo add-apt-repository ppa:ondrej/php -y

sudo apt update
```

Install PHP packages:

```bash
sudo apt install -y \
php8.2 \
php8.2-cli \
php8.2-common \
php8.2-mysql \
php8.2-xml \
php8.2-curl \
php8.2-mbstring \
php8.2-zip \
php8.2-gd \
php8.2-bcmath \
php8.2-intl \
php8.2-soap \
php8.2-sqlite3 \
php8.2-opcache \
libapache2-mod-php8.2
```

Verify:

```bash
php -v
```

---

# Install Composer

```bash
cd /tmp

curl -sS https://getcomposer.org/installer -o composer-setup.php

sudo php composer-setup.php \
--install-dir=/usr/local/bin \
--filename=composer
```

Verify:

```bash
composer --version
```

---

# Install Node.js LTS

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -

sudo apt install -y nodejs
```

Verify:

```bash
node -v
npm -v
```

---

# Install MySQL

```bash
sudo mysql_secure_installation
```

Create database:

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE i4ware_sdk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'i4ware'@'localhost' IDENTIFIED BY 'CHANGE_THIS_PASSWORD';

GRANT ALL PRIVILEGES ON i4ware_sdk.* TO 'i4ware'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

---

# Clone Git Repository

Go to web root:

```bash
cd /var/www
```

Clone repository:

```bash
sudo git clone https://github.com/foghorn-hash/i4ware_SDK.git
```

Set permissions:

```bash
sudo chown -R www-data:www-data /var/www/i4ware_SDK

sudo chmod -R 775 /var/www/i4ware_SDK
```

---

# Install Laravel Back-end

Go to Laravel application:

```bash
cd /var/www/i4ware_SDK/saas-app
```

Install dependencies:

```bash
composer install --no-dev --optimize-autoloader
```

Copy environment:

```bash
cp .env.example .env
```

Edit `.env`:

```bash
nano .env
```

Example:

```env
APP_NAME=i4ware_SDK
APP_ENV=production
APP_DEBUG=false
APP_URL=https://backend.app.tld

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=i4ware_sdk
DB_USERNAME=i4ware
DB_PASSWORD=CHANGE_THIS_PASSWORD
```

Generate key:

```bash
php artisan key:generate
```

Run migrations:

```bash
php artisan migrate --force
```

Install Passport:

```bash
php artisan passport:install
```

Create storage symlink:

```bash
php artisan storage:link
```

Optimize Laravel:

```bash
php artisan optimize
```

Permissions:

```bash
sudo chown -R www-data:www-data /var/www/i4ware_SDK/saas-app

sudo chmod -R 775 storage bootstrap/cache
```

---

# Install React Front-end

Go to React application:

```bash
cd /var/www/i4ware_SDK/login-form
```

Install dependencies:

```bash
npm install --legacy-peer-deps
```

Create production build:

```bash
npm run build
```

Production build output:

```text
/var/www/i4ware_SDK/login-form/build
```

---

# Configure Apache Modules

```bash
sudo a2enmod rewrite
sudo a2enmod ssl
sudo a2enmod headers
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod expires
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# Apache VirtualHost for Front-end

Create:

```bash
sudo nano /etc/apache2/sites-available/login.app.tld.conf
```

Configuration:

```apache
<VirtualHost *:80>
    ServerName login.app.tld

    DocumentRoot /var/www/i4ware_SDK/login-form/build

    <Directory /var/www/i4ware_SDK/login-form/build>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted

        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^ index.html [QSA,L]
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/login-error.log
    CustomLog ${APACHE_LOG_DIR}/login-access.log combined
</VirtualHost>
```

---

# Apache VirtualHost for Laravel Back-end

Create:

```bash
sudo nano /etc/apache2/sites-available/backend.app.tld.conf
```

Configuration:

```apache
<VirtualHost *:80>
    ServerName backend.app.tld

    DocumentRoot /var/www/i4ware_SDK/saas-app/public

    <Directory /var/www/i4ware_SDK/saas-app/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/backend-error.log
    CustomLog ${APACHE_LOG_DIR}/backend-access.log combined
</VirtualHost>
```

Enable sites:

```bash
sudo a2ensite login.app.tld.conf

sudo a2ensite backend.app.tld.conf
```

Disable default site:

```bash
sudo a2dissite 000-default.conf
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# Install Let's Encrypt Wildcard SSL

Install Certbot:

```bash
sudo apt install -y certbot python3-certbot-apache
```

Install Cloudflare DNS plugin example:

```bash
sudo apt install -y python3-certbot-dns-cloudflare
```

Create API credentials:

```bash
sudo mkdir -p /root/.secrets
```

```bash
sudo nano /root/.secrets/cloudflare.ini
```

Example:

```ini
dns_cloudflare_api_token=YOUR_API_TOKEN
```

Secure credentials:

```bash
sudo chmod 600 /root/.secrets/cloudflare.ini
```

Generate wildcard certificate:

```bash
sudo certbot certonly \
--dns-cloudflare \
--dns-cloudflare-credentials /root/.secrets/cloudflare.ini \
-d "*.app.tld" \
-d "app.tld"
```

Certificate location:

```text
/etc/letsencrypt/live/app.tld/
```

---

# Configure SSL VirtualHost

Example:

```apache
<VirtualHost *:443>
    ServerName login.app.tld

    DocumentRoot /var/www/i4ware_SDK/login-form/build

    SSLEngine on

    SSLCertificateFile /etc/letsencrypt/live/app.tld/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/app.tld/privkey.pem

    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
    SSLHonorCipherOrder on

    Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"

    <Directory /var/www/i4ware_SDK/login-form/build>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# SSL Labs A/A+ Configuration

Edit SSL configuration:

```bash
sudo nano /etc/apache2/mods-available/ssl.conf
```

Recommended:

```apache
SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1

SSLHonorCipherOrder on

SSLCompression off

SSLSessionTickets off

Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

Test SSL:

https://www.ssllabs.com/ssltest/

Target:

```text
A/A+
```

---

# Git Deployment Workflow

Go to repository:

```bash
cd /var/www/i4ware_SDK
```

Pull latest changes:

```bash
git pull origin main
```

---

# Rebuild React Front-end After Merge

Go to React application:

```bash
cd /var/www/i4ware_SDK/login-form
```

Install dependencies if needed:

```bash
npm install --legacy-peer-deps
```

Build production version:

```bash
npm run build
```

---

# Update Laravel After Pull

Go to Laravel application:

```bash
cd /var/www/i4ware_SDK/saas-app
```

Update Composer dependencies:

```bash
composer install --no-dev --optimize-autoloader
```

Run migrations:

```bash
php artisan migrate --force
```

Optimize Laravel:

```bash
php artisan optimize
```

---

# Configure Queue Worker

Install Supervisor:

```bash
sudo apt install -y supervisor
```

Create config:

```bash
sudo nano /etc/supervisor/conf.d/i4ware-worker.conf
```

Example:

```ini
[program:i4ware-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/i4ware_SDK/saas-app/artisan queue:work --sleep=3 --tries=3 --timeout=120
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/i4ware_SDK/saas-app/storage/logs/queue.log
```

Reload Supervisor:

```bash
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start i4ware-worker:*
```

---

# Configure Laravel Scheduler

Edit crontab:

```bash
sudo crontab -e
```

Add:

```cron
* * * * * cd /var/www/i4ware_SDK/saas-app && php artisan schedule:run >> /dev/null 2>&1
```

---

# RHEL / Rocky Linux / AlmaLinux Production Guide

Recommended operating systems:

```text
RHEL 9
Rocky Linux 9
AlmaLinux 9
```

---

# Update System

```bash
sudo dnf update -y
```

---

# Install Required Packages

```bash
sudo dnf install -y \
httpd \
git \
curl \
wget \
unzip \
policycoreutils-python-utils
```

---

# Install Remi Repository

```bash
sudo dnf install -y \
https://rpms.remirepo.net/enterprise/remi-release-9.rpm
```

Enable PHP 8.2:

```bash
sudo dnf module reset php -y

sudo dnf module enable php:remi-8.2 -y
```

---

# Install PHP 8.2

```bash
sudo dnf install -y \
php \
php-cli \
php-common \
php-mysqlnd \
php-xml \
php-curl \
php-mbstring \
php-zip \
php-gd \
php-bcmath \
php-intl \
php-opcache
```

---

# Install Apache

```bash
sudo systemctl enable httpd

sudo systemctl start httpd
```

---

# Open Firewall

```bash
sudo firewall-cmd --permanent --add-service=http

sudo firewall-cmd --permanent --add-service=https

sudo firewall-cmd --reload
```

---

# Install Node.js LTS

```bash
curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash -

sudo dnf install -y nodejs
```

---

# Install Composer

```bash
cd /tmp

curl -sS https://getcomposer.org/installer -o composer-setup.php

sudo php composer-setup.php \
--install-dir=/usr/local/bin \
--filename=composer
```

---

# Clone Repository

```bash
cd /var/www

sudo git clone https://github.com/foghorn-hash/i4ware_SDK.git
```

---

# Configure SELinux

```bash
sudo chcon -R -t httpd_sys_rw_content_t /var/www/i4ware_SDK

sudo setsebool -P httpd_can_network_connect 1
```

---

# Apache VirtualHost Example (RHEL)

```apache
<VirtualHost *:80>
    ServerName backend.app.tld

    DocumentRoot /var/www/i4ware_SDK/saas-app/public

    <Directory /var/www/i4ware_SDK/saas-app/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Restart Apache:

```bash
sudo systemctl restart httpd
```

---

# SSL on RHEL

Install Certbot:

```bash
sudo dnf install -y certbot python3-certbot-apache
```

Generate wildcard certificate similarly as Ubuntu.

---

# Production Deployment Workflow (RHEL)

```bash
cd /var/www/i4ware_SDK

git pull origin main

cd login-form

npm install --legacy-peer-deps

npm run build

cd ../saas-app

composer install --no-dev --optimize-autoloader

php artisan migrate --force

php artisan optimize
```

---

# Summary

This setup provides:

- Ubuntu Server production deployment
- RHEL production deployment
- Laravel 12 production environment
- React production build
- Apache VirtualHosts
- Wildcard SSL certificates
- SSL Labs A/A+ configuration
- Git deployment workflow
- Queue workers
- Cron jobs
- Secure production configuration

# Install Miniconda for Python 3D Generator (Production)

The Python 3D generator requires Miniconda and CAD-related Python packages.

Install Miniconda on both:

- Ubuntu Server LTS
- RHEL / Rocky Linux / AlmaLinux

---

# Ubuntu Server LTS — Miniconda Installation

Install required packages:

```bash
sudo apt update

sudo apt install -y \
wget \
bzip2 \
build-essential
```

Download Miniconda:

```bash
cd /tmp

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Install Miniconda:

```bash
bash Miniconda3-latest-Linux-x86_64.sh -b -p "/opt/miniconda3"
```

Set permissions:

```bash
sudo chown -R www-data:www-data /opt/miniconda3
```

Initialize Conda:

```bash
eval "$(/opt/miniconda3/bin/conda shell.bash hook)"

conda init
```

Reload shell:

```bash
source ~/.bashrc
```

---

# Install CAD / OpenGL Dependencies

Ubuntu packages:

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

---

# Create Python CAD Environment

Create Conda environment:

```bash
conda create -n cad python=3.10 -y
```

Activate environment:

```bash
conda activate cad
```

Configure Conda Forge:

```bash
conda config --env --add channels conda-forge

conda config --env --set channel_priority strict
```

---

# Install Python CAD Packages

Install OpenCascade and OpenGL support:

```bash
conda install -y \
pythonocc-core=7.7.0 \
pyopengl \
pillow \
-c conda-forge
```

Install mesh tools:

```bash
conda install -y \
meshio \
trimesh \
-c conda-forge
```

---

# Verify Installation

Activate environment:

```bash
conda activate cad
```

Test Python:

```bash
python --version
```

Test CAD package:

```bash
python -c "import OCC"
```

---

# RHEL / Rocky Linux / AlmaLinux — Miniconda Installation

Install dependencies:

```bash
sudo dnf install -y \
wget \
bzip2 \
gcc \
gcc-c++ \
make
```

Download Miniconda:

```bash
cd /tmp

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Install:

```bash
bash Miniconda3-latest-Linux-x86_64.sh -b -p "/opt/miniconda3"
```

Set permissions:

```bash
sudo chown -R apache:apache /opt/miniconda3
```

Initialize Conda:

```bash
eval "$(/opt/miniconda3/bin/conda shell.bash hook)"

conda init
```

Reload shell:

```bash
source ~/.bashrc
```

---

# Install OpenGL / CAD Dependencies on RHEL

```bash
sudo dnf install -y \
mesa-libGLU-devel \
freeglut-devel \
freetype-devel \
libX11-devel \
libXext-devel \
libXi-devel \
tbb-devel \
mesa-libGL-devel \
cmake \
gcc \
gcc-c++
```

---

# Create CAD Environment on RHEL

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
conda install -y \
pythonocc-core=7.7.0 \
pyopengl \
pillow \
-c conda-forge
```

Install mesh tools:

```bash
conda install -y \
meshio \
trimesh \
-c conda-forge
```

---

# Configure Laravel / Apache Production Environment

If Laravel queue workers or Apache need Conda access:

Add Conda binaries to system PATH.

Ubuntu:

```bash
echo 'export PATH="/opt/miniconda3/bin:$PATH"' | sudo tee /etc/profile.d/miniconda.sh
```

RHEL:

```bash
echo 'export PATH="/opt/miniconda3/bin:$PATH"' | sudo tee /etc/profile.d/miniconda.sh
```

Reload profile:

```bash
source /etc/profile.d/miniconda.sh
```

Verify:

```bash
conda --version
```

---

# Queue Worker Example with Conda Environment

Example Supervisor configuration:

```ini
[program:i4ware-worker]

process_name=%(program_name)s_%(process_num)02d

directory=/var/www/i4ware_SDK/saas-app

command=/bin/bash -c 'source /opt/miniconda3/etc/profile.d/conda.sh && conda activate cad && php artisan queue:work --sleep=3 --tries=3 --timeout=120'

autostart=true

autorestart=true

user=www-data

numprocs=1

redirect_stderr=true

stdout_logfile=/var/www/i4ware_SDK/saas-app/storage/logs/queue.log
```

Reload Supervisor:

```bash
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl restart i4ware-worker:*
```

---

# Production Deployment Workflow with Miniconda

After Git merge to `main`:

```bash
cd /var/www/i4ware_SDK

git pull origin main
```

Rebuild React front-end:

```bash
cd /var/www/i4ware_SDK/login-form

npm install --legacy-peer-deps

npm run build
```

Update Laravel:

```bash
cd /var/www/i4ware_SDK/saas-app

composer install --no-dev --optimize-autoloader

php artisan migrate --force

php artisan optimize
```

Restart queue workers:

```bash
sudo supervisorctl restart all
```

---

# Summary

This setup provides:

- Miniconda production installation
- Python 3D generator support
- OpenCascade CAD environment
- Mesh processing tools
- Conda integration with Laravel queue workers
- Ubuntu Server production support
- RHEL / Rocky / AlmaLinux support
- Production-ready Python CAD environment