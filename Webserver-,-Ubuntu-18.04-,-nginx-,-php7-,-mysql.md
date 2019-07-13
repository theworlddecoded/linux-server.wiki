```less
apt-get update
```

```less
apt install nmap zip unzip
```

```less
apt-get install nginx php7.2-cgi php7.2-fpm php7.2-zip php7.2-mbstring
```

```less
nano /etc/nginx/sites-available/default

server {
    # Add index.php to the list if you are using PHP
    index index.html index.php index.htm index.nginx-debian.html;
	
    location ~ \.php$ {
	 fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
	 fastcgi_index index.php;
	 fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
	 include fastcgi_params;
    }
}
```