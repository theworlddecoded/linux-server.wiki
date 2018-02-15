```less
wget -q http://www.maxmind.com/download/geoip/database/GeoLiteCountry/GeoIP.dat.gz
gzip -d GeoIP.dat.gz

wget -q http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
gzip -d GeoLiteCity.dat.gz

apt-get install tclgeoip libgeo-ip-perl libgeoip1 libgeoip-dev geoip-database php5-geoip
```
>nano php.ini
```less
geoip.custom_directory = /usr/share/GeoIP/
```