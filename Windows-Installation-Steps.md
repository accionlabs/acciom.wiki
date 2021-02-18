## Prerequisites<br>

Softwares to be Installed for Acciom:<br>
    1. python 3.7+ <br> 
    1. Spark 2.4.7  <br>
    1. mysql 8 <br>
    1. java jdk8



##  **Installing Python**<br>

Download windows  Installer from : https://www.python.org/downloads/release/python-373/ <br>

On the first screen, enable the “Add Python 3.7 to PATH” option and then click “Install Now.”

![Windows_python](https://www.howtogeek.com/wp-content/uploads/2017/05/ximg_591a18a4aed8c.png.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.8f1lV7V3C4.png)

##  **Installing Spark**<br>

You need to do the following things to make Spark work on Windows:

* Install Java Development Kit (JDK)<br>
* Set system environment variable<br>
* Download & extract Apache Spark<br>
* Set system environment variable SPARK_HOME<br>
* Download winutils.exe, a Hadoop file<br>

Detailed Steps are given below:<br>

### Step 1: Install Java <br>

Google “Java JDK download”, go to Oracle’s website and download Java JDK. 

Install the downloaded JDK file <br>

go to system env variable click path and add :  C:\ProgramFiles(x86)\java\jdk1.8.0_181\bin <br>

To verify Java JDK has been successfully installed, restart (close & re-open) PowerShell, and run these commands:<br>

    java -version
    javac -version

### Step 2: Install Spark <br>

Go to [Apache Spark Download Page](https://spark.apache.org/downloads.html), and download Spark.<br>

![Apache Spark Download](https://cdn-images-1.medium.com/max/800/1*S4mJX_Si80earw5s8uZ9PQ.png) <br>

![next Apache Image](https://cdn-images-1.medium.com/max/800/1*cyN-Eg4P4-k1WGHT8uqrzQ.png) <br>

When the download is complete, extract the content, which should be a folder, assume it's placed in C:\Spark <br>

Set system environment variable SPARK_HOME<br>

Set spark_home = "C:\spark" <br>

### Step 3: Download Hadoop’s winutils.exe <br>

Go to [winutils](https://github.com/steveloughran/winutils/tree/master/hadoop-2.7.1/bin), and download winutils.exe <br>

Scroll down and click winutils.exe and Download the file.<br>

The next step is to modify the PATH environment variable so Windows can find Spark and winutils.exe<br>

 Assume Spark and Hadoop winutils.exe placed at the following paths:

C:\Spark<br>
C:\winutils\bin <br>

Now set Set hadoop_home = "C:\winutils" <br> in system Environment Variables

## Installing Mysql(Windows): <br>

Download the latest Mysql Community server from [mysql](https://dev.mysql.com/downloads/mysql/). <br>

 Select your operating system (Microsoft Windows) and click on Go to Download Page. It will redirect you the actual download page for windows Mysql server.<br>

![mysql downlaod](https://www.onlinetutorialspoint.com/wp-content/uploads/2018/09/Install-MySql-on-Windows-10-1-min.png)<br>

Then click the Download button on the mysql-installer-community.

![mysql](https://www.onlinetutorialspoint.com/wp-content/uploads/2018/09/Install-MySql-on-Windows-10-2-min.png)
<br>

Install the downloaded mysql-installer-community file. <br>

Select on Developer Default and click Next, you can do custom Selection also:

![mysql](https://www.onlinetutorialspoint.com/wp-content/uploads/2018/09/Install-MySql-on-Windows-10-8-min.png) <br>

In authentication method, Select Legacy Authentication Method and click on Next.<br>

Here you can set your MySQL root user password. <br>

## Installing

## Steps to Setup Acciom: <br>

    C:\> mkdir Acciom
    C:\> cd Acciom                                 

Extract  [acciom zip](https://github.com/accionlabs/acciom/tree/develop) in the Acciom Directory<br>
Create a Virtualenv first,<br>

Install pip first,to install pip securely download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) <br>

Execute get-pip.py<br>

`python get-pip.py`

install virtualenv using pip3<br>

`pip install virtualenv`<br>

Within your project:<br>

`virtualenv env`<br>

to activate virtualenv on Windows, activate script is in the Scripts folder :<br>

`\path\to\env\Scripts\activate` <br>

Install the requirements<br>

`C\Acciom> pip3 install -r requirements.txt`<br>

make sure that you have the FLASK_APP environment variable set:<br>

`C\Acciom> set FLASK_APP="manage.py"`

`C\Acciom>  flask db upgrade`<br>

Run the Application using: <br>

`C\Acciom> python app.py                   `