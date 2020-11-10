# temperature logger
The temperature is automatically measured with the ds18b20 sensor by the python program, then the values ​​are put in a database. You can then see these values ​​via a web page or via phpliteadmin.

## INSTALL SQLITE3 AND CREATE YOU FIRST DATABASE
Install the sqlite3 software with the following command.
```console
sudo apt-get install sqlite3
```
Now create and enter your first database with the following command
```console
cd
sqlite3 templog.db
```

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql1.png">

## CREATE YOUR FIRST TABLE
Create a table with the following commands
```console
dsreading(id integer primary key autoincrement, temperature numeric, currentdate date, currenttime time, device text);
```
Try inserting static values into the table with a python program
```console
import sqlite3
try:
        sqliteConnection = sqlite3.connect('templog.db')
        cursor = sqliteConnection.cursor()
        print("Successfully Connected to SQLite")

        sqlite_insert_query = """insert into dsreading(temperature, currentdate, currenttime, device) values(30, date('now'), time('now'),"python");"""
        data_tuple = (Temp, type)

        count = cursor.execute(sqlite_insert_query, data_tuple)
        sqliteConnection.commit()
        print("query succes")
        cursor.close()
except sqlite3.Error as error:
        print("Failed to insert data into sqlite table", error)
finally:
        if (sqliteConnection):
                sqliteConnection.close()
                print("The SQLite connection is closed")

```

##  INSTALLING THE WEBSERVER 
The first thing we need to do is install a webserver. For this we will use apache2 
```console
sudo apt-get install apache2
```

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql3.png">

Once this is installed we can test this by browsing from our pc to the ip address of our raspberry pi

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql4.png">

Now we need to install PHP so our webserver can handle PHP scripts a. Php is a scripting language that can make a connection between our sqlite database and our webserver. 
```console
sudo apt-get install php
```
Now we can start playing around with our webserver. 
```console
sudo mkdir /var/www/Log 
```
Change the ownership of this folder to all
```console
sudo chmod -R 755 /var/www/Log 
sudo chown -R $USER:$USER /var/www/Log 
```
Now create a html file in this folder named index.html
```console
nano /var/www/Log/index.html 
```
Add the following text to this. 

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql5.png">

```console
<html>
        <head>
                <title>Welcome !</title>
        <head>
        <body>
                <h1>Success ! The virtual host is working!</h1>
        </body>
</html>

```
Before this website can go live we need to enable our website in the apache 
```console
sudo nano /etc/apache2/sites-available/Log.conf
```
Add the following lines and change the red items to your settings. 
```console
<VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName Lander.be
        ServerAlias www.Lander.be
        DocumentRoot /var/www
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/acces.log combined
</VirtualHost>

```
Now that we have created the config file we need to enable the website. 
You can do this with the a2ensite (Apache2 enable site)
```console
sudo a2ensite mywebsite.conf 
```
Now we have enabled our website but we need to disable the default website.
```console
sudo a2dissite 000-default.conf
```
After disabling the default website we can do a configuration test
```console
sudo apache2ctl configtest 
```

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql6.png">

Now you can refresh your website and a personal message should pop up. 
```console
sudo systemctl restart apache2 
```
You now have set up your first website in apache, congratulations 

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql7.png">

## INSTALLING PHPLITEADMIN 
Create a new folder named database in your website folder 
```console
sudo mkdir /var/www/Log/database
```
Create a file named index.php in this folder 
```console
cd /var/www/Log/database
sudo nano index.php
```
Put the following lines in this text. 
```console
<?php phpinfo();?>
```
Restart the apache service 
```console
sudo systemctl restart apache2 
```
Go to the following address:
“your_Pi_IP-Adress/database/index.php     
This should look like this:

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql8.png">

If you are seeing this, that means PHP is working.
Now we are going to download and extract the files for PHPLiteAdmin.
Go to the database directory ( /var/www.mywebsite/database/) 

```console
sudo wget https://bitbucket.org/phpliteadmin/public/downloads/phpLiteAdmin_v1-9-7-1.zip
sudo unzip phpLiteAdmin_v1-9-7-1.zip
sudo rm phpLiteAdmin_v1-9-7-1.zip  
```
rename the phpliteadmin.config.sample.php to phpliteadmin.config.php 
```console
sudo cp phpliteadmin.config.sample.php phpliteadmin.config.php 
```
Edit the phpliteadmin.config.sample.php file with your own password and change the name to your database name. 

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql9.png">

Copy your existing database (templog.db) into the database folder
```console
cp /home/pi/templog.db /var/www/Log/database
```
Change the permissions for the folder 
```console
sudo chmod 777 database/
sudo chmod 777 database/*
sudo chown root:root database/
sudo chown root:root database/*
```
Restart apache
```console
sudo systemctl restart apache2
```
Test if you can enter the database by surfing to the following adres: Ipadres_Raspberry_Pi/database/phpliteadmin.php 

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql10.png">

You will notice that this does not work as it should, there should be an error 
That is because the PHP link to sqlite is not installed, you can install this with the following command
```console
sudo apt-get install php-sqlite3 
```
When installed PHPliteAdmin should work and look like this: (default password = admin)

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql11.png">

## CREATE YOUR OWN WEBSITE WITH SQL DATABASE 
Copy the templog.db database to your main website folder. 
```console
cd
cp templog.db /var/www/Log
```
Change the index.html file to index.php 
```console
sudo mv index.html index.php
```
Now edit the index.php file
```console
<?php
        $db = new SQLite3("/var/www/Log/database/templog.db");
        $res = $db->query('select * FROM dsreading');
        echo '<table width="40%" border="1">';

        echo '<td>nummer </td>';
        echo '<td>temperatuur (°C) </td>';
        echo '<td>datum </td>';
        echo '<td>tijd </td>';
        echo '<td>type sensor </td>';

        while ($row = $res->fetchArray()) {
                echo '<tr>';
                echo "<td> {$row['id']} </td>";
                echo "<td> {$row['temperature']} </td>";
                echo "<td> {$row['currentdate']} </td>";
                echo "<td> {$row['currenttime']} </td>";
                echo "<td> {$row['device']} </td>";
                echo '</tr>';
}
echo '</table>';
?>

```
Restart the apache service 
```console
sudo systemctl restart apache2
```
Now surf to the ipadres of your raspberry and you see your values.

## automate the sensor reading
To automatically read the values ​​and put them in a database I have written a python script.

Edit the sql.py.
```console
cd
nano sql.py
```
and edit to this:
```console
import sqlite3
import os
import glob
import time

os.system('modprobe w1-gpio')
os.system('modprobe w1-therm')

base_dir = '/sys/bus/w1/devices/'
device_folder = glob.glob(base_dir + '28*')[0]
device_file = device_folder + '/w1_slave'

def read_temp_raw():
        f = open(device_file, 'r')
        lines = f.readlines()
        f.close()
        return lines

def read_temp():
        lines = read_temp_raw()
        while lines[0].strip()[-3:] != 'YES':
                time.sleep(0.2)
                lines = read_temp_raw()
        equals_pos = lines[1].find('t=')
        if equals_pos != -1:
                temp_string = lines[1][equals_pos+2:]
                temp_c = float(temp_string) / 1000.0
                return temp_c

while True:
        tempvalue = read_temp()
        print(tempvalue)

        def insertVariable(Temp, type):
                try:
                        sqliteConnection = sqlite3.connect('/var/www/Log/database/templog.db')
                        cursor = sqliteConnection.cursor()
                        print("Successfully Connected to SQLite")

                        sqlite_insert_query = """insert into dsreading(temperature, currentdate, currenttime, device) values(?, date('now'), time('now'),?);"""
                        data_tuple = (Temp, type)

                        count = cursor.execute(sqlite_insert_query, data_tuple)
                        sqliteConnection.commit()
                        print("query succes")
                        cursor.close()

                except sqlite3.Error as error:
                        print("Failed to insert data into sqlite table", error)
                finally:
                        if (sqliteConnection):
                                sqliteConnection.close()
                                print("The SQLite connection is closed")
        insertVariable(tempvalue,'ds18b20' )
        time.sleep(3)

```
Now we go scheduling tasks with Cron, so the sensorreading will be automated.
```console
crontab -e
```
Select 1 (edit with nano)

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql12.png">

Edit at the bottom of the file 

```console
# run script for every 5 minutes
*/ * * * *  /home/pi/sql.py

#run script after reboot
@reboot python /home/pi/sql.pi &
```
save and exit the file
Reboot the Raspberry pi
```console
sudo reboot
```

## extensions is done
Continuation of the installation
[click here](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Instructions:-step-by-step#step-8-install-the-wifi-hotspot-pi-ap)
* link to phpliteadmin
http://PI-IPadress/Log/database/phpliteadmin.php