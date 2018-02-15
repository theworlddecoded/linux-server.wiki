#### !remove packages
```less
dpkg --list | grep apache2
dpkg --list | grep sendmail

/etc/init.d/sendmail stop
/etc/init.d/apache2 stop

//--purge = remove including setttings and configuration
apt-get purge apache2 apache2-doc apache2-mpm-prefork apache2-utils apache2.2-bin apache2.2-common
apt-get purge sendmail sendmail-base sendmail-bin sendmail-cf sendmail-doc
```

#### install packages
```less
apt-get update
apt-get install nmap git screen mytop pfqueue postfix lighttpd mysql-server php php-mysql php7.0-cgi php7.0-fpm php7.0-gd
```
>nano /etc/php/7.0/cgi/php.ini
```less
lighttpd-enable-mod 
fastcgi-php
```


