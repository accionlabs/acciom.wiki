## Prerequisites <br>
Softwares to be Installed for Acciom:<br>
1. python 3.7.3 <br>
2. Spark 2.4.7 <br>
3. mysql 8.0.16 <br>

##  **Installing Python**<br>
Open Terminal and type <br>
`$ sudo apt-get install -y build-essential python3-dev python3-pip`

##  **Installing Spark**<br>
###  **Step 1: Install Java**
`$ sudo apt-get update` <br>

`$ sudo apt-get install default-jdk`
###  **Step 2: Install Spark**<br>

Go to https://spark.apache.org/downloads.html and download a pre-built for Hadoop 2.7 version of Spark.<br>
Then in your terminal change the directory to where you saved that .tgz file (or just move the file to your home folder), then use<br>

`$ tar xvf  spark-2.4.3-bin-hadoop2.7.tgz` <br>

Then once it is done extracting the Spark folder, use:<br>

`$ cd  spark-2.4.3-bin-hadoop2.7` <br>

then use <br>

`$ cd bin` <br>

and then type <br>

`$ ./spark-shell` <br>

and you should see the spark-shell pop up. This confirm spark is running in the system.

## Installing Mysql <br>
`$ sudo apt update`<br>

`$ sudo apt install mysql-server ` <br>

`$ sudo mysql_secure_installation`<br>

the next prompt will be to set a password for the MySQL root user. Enter and then confirm a secure password of your choice.<br>

## Installing
## Steps to Setup Acciom: <br>
First,Create a directory for Acciom,

`$ mkdir /acciom ` <br>

`$ cd acciom` <br>

clone the git repository in the directory from the link: 

https://github.com/accionlabs/acciom.git<br>

`$ git clone https://github.com/accionlabs/acciom.git ` <br>

Create a Virtualenv first,<br>

Install pip first <br>

`sudo apt-get install python3-pip`<br>

install virtualenv using pip3<br>

`sudo pip3 install virtualenv ` <br>

Now create a virtual environment<br>

`virtualenv venv ` <br>

Active your virtual environment:<br>

`source venv/bin/activate`<br>


Install the requirements

`$ pip3 install -r requirements.txt` <br>

 make sure that you have the FLASK_APP environment variable set:<br>

`$ export FLASK_APP="manage.py"` <br>


After configuring Flask-Migrate, you should create a migration repository:<br>

`$ flask db upgrade ` <br>

Run the Application using: <br>

`$ Python app.py ` <br>

