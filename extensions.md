# temperature logger
## INSTALL SQLITE3 AND CREATE YOU FIRST DATABASE
Install the sqlite3 software with the following command.
```console
sudo apt-get install sqlite3
```
Now create and enter your first database with the following command
```console
sqlite3 templog.db
```

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql1.png">

## CREATE YOU FIRST TABLE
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

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/sql2.png">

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
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
```console
sudo apt-get install sqlite3
```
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
```

## phpliteadmin
http://192.168.0.1/Log/database/phpliteadmin.php