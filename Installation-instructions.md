# Introduction

These installation instructions are based on a fresh and fully updated install of Ubuntu Server 18.04 LTS and should work on any other Ubuntu 18.04 flavor and most likely identical on more recent versions of Ubuntu. Installation on other Linux distributions is evidently possible as well - my development platform is Arch Linux and has a running instance of Entropy. Although untested, it should be possible to run Entropy on every operating system, including Windows, as long as Apache2, php7 and php-mcrypt are installed and configured. Webservers other than Apache2 should work too, as long as they support https and php.

Ubuntu Server has been chosen for this guide, because of its ease of configuration. Nevertheless, some experience with Linux and the command prompt is required in order to use this guide. Apache, PHP and sendmail are packages with numerous possibilities; only those that are required for a basic usage for Entropy are covered in this guide. For more in-depth information, please consult [this tutorial](https://www.howtoforge.com/tutorial/install-apache-with-php-and-mysql-on-ubuntu-16-04-lamp) and the support pages of the respective projects.

This is a quick set-up guide for Entropy, based on a virgin test environment. Do not use this guide if you plan to install Entropy on a production server that runs other services within your organisation. More profound configuration might be necessary in order to run the services concurrently and more secure.

# 1. Apache2

To install and enable the Apache web server, run the following command from the command prompt:

    # sudo apt install apache2

This installs and enables the Apache 2.4 webserver. To check if Apache is running correctly, you can direct a browser to the IP number of the Ubuntu server (use # ifconfig to find out the current IP number). The default page "Apache2 Ubuntu Default Page" should appear.

For safety reasons Entropy requires HTTPS for logging in and all administrative acts. The following commands activate the SSL module in Apache and HTTPS for the default website.

    # sudo a2enmod ssl
    # sudo a2ensite default-ssl

Restart Apache:

    # sudo systemctl restart apache2

To check the HTTPS connection, direct a browser to https://{ipnumber}. You will receive an SSL warning as the SSL certificate of the server is a "self-signed" SSL certificate, this means that the browser does not trust this certificate by default and you have to accept the security warning first. After accepting the warning, you will see the apache default page again.

Remove the default landing page

    # sudo rm /var/www/html/index.html

If your server is accessible from the internet, it is strongly advised to implement a trusted SSL certificate. [Let's Encrypt](https://letsencrypt.org/) offers free certificates. This [tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04) is a good reference.

# 2. PHP 7.2

Install PHP and the PHP-apache module

    # sudo apt install php libapache2-mod-php
    # sudo systemctl restart apache2

# 3. E-mail (optional)

Entropy sends out e-mails for several reasons: alerts to the system administrator, 2-factor login codes to users (if enabled)... This step is optional - Entropy will work without - but highly recommended in order to be notified of errors or possible security threats. The installation of a full-option SMTP server is outside the scope of this installation instructions, and is most likely not wanted on a web server.

    # sudo apt install postfix

# 4. Entropy

Download the latest development version of Entropy from GitHub into a temporary directory.

    # mkdir ~/temp
    # cd ~/temp
    # git clone https://github.com/KIKIRPA/Entropy

(to be continued)