```bash
#!/bin/bash
count=1
records=100000

cd /home/alex/php/update/
nr=$(mysql bat -umyusername -pmypassword -se "select CEIL(count(type)/"$records") from cars where colors!= ''")

while [ $count -le $nr ]
do
        #if [ $nr -eq 0 ]
        if [ $(($count*$records)) -eq $records ]
        then
        screen -A -m -d php-cgi check_cars.php stop=$records
        echo "query limit "$records
        else
        screen -A -m -d php-cgi check_cars.php start=$(($count*records-$records)) stop=$records
        echo "query limit "$(($count*$records-$records))","$records
        fi
        sleep 5
        count=`expr $count + 1`
done
```