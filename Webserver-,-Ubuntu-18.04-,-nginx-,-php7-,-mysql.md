```less
apt-get update
```

```less
apt install nmap zip unzip
```

```less
apt-get install nginx php7.2-cgi php7.2-fpm php7.2-zip php7.2-mbstring php7.2-mysql
```

```less
nano /etc/nginx/sites-available/default

server {
    listen 80;
    listen [::]:80;

    root /var/www/html;
    index index.php index.html;

    server_name csservers.ro;

    location ~ \.php$ {
      try_files $uri /index.php =404;
      fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
      fastcgi_index index.php;
      fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
      include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }

    rewrite ^/images/maps/(.*).jpg$ /images/maps/$1.jpg last;	
    rewrite ^/prism.js$ /prism.js last;
    rewrite ^/prism.css$ /prism.css last;
    rewrite ^/cod-sursa$ /cod_sursa.php last;
    rewrite ^/cod-sursa/css.sma$ /sursa.php last;
    rewrite ^/$ /index.php last;
    rewrite ^/evidenta/([a-z-0-9\.]+)$ /server.php?dns=$1 last;
    
    return 404;
}
```