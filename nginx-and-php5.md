>apt-get install nginx php5 php5-fpm

>nano /etc/nginx/sites-available/default

```less
server {
	listen   80 default;
	server_name  www.domain.com;

	root /var/www;
        index index.php index.html index.htm;

        rewrite ^/([0-9]+)-[a-z0-9-]+$  /index.php?id=$1 last;

	access_log  /var/log/nginx/localhost.access.log;

	location /doc {
		root   /usr/share;
		autoindex on;
		allow 127.0.0.1;
		deny all;
	}

	location /images {
		root   /usr/share;
		autoindex on;
	}
	
	location ~ \.php$ {
		fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME /var/www$fastcgi_script_name;
                include fastcgi_params;
	}
}
```
#### How to use NGIX as proxy for many webservers:
https://www.cyberciti.biz/tips/using-nginx-as-reverse-proxy.html