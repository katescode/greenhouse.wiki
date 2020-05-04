# Install
## JVM
### download "Windows x64 Installer" from hire:
https://www.oracle.com/java/technologies/javase-jdk11-downloads.html

## Tomcat
### Download 
"32-bit/64-bit Windows Service Installer" from https://tomcat.apache.org/download-90.cgi
### During install:
Choose at least those

![](https://mluh4on6k7db.i.optimole.com/h1xpWcI-rTlyrsjR/w:512/h:396/q:90/https://www.liquidweb.com/kb/wp-content/uploads/2019/09/tomcat.setup3_.png)

# Start and Stop tomcat server
## path
installing directory.../tomcat9/bin
## open cmd in that folder
![](https://helpdeskgeek.com/wp-content/pictures/2014/02/open-command-window.jpg.webp)
## for start command
startup

## for stop command
startup shutdown

# Server can be found  by uri "localhost:8080"

# Add application on local server
## Start tomcat
### open tomcat9 folder right click on bin
![](https://helpdeskgeek.com/wp-content/pictures/2014/02/open-command-window.jpg.webp)
### command in cmd
startup
## go to "localhost:8080"
use browser

## you should see this
![](https://oracle-patches.com/images/2019/12/28/apache-tomcat9-centos8-homepage.jpg)
## click on "manager app"
![](https://1.bp.blogspot.com/-hcFnomYrwM0/XHvMQ6Of-6I/AAAAAAAAFMo/HbEcDnm7oz8sz9o_BH4oMR5eNClUao19wCLcBGAs/s1600/apache-tomcat-9-application-manager-01.png)
## you need this option
![](https://www.baeldung.com/wp-content/uploads/2019/10/tomcat-mgr-app-deploy-uploaded-war-e1570403895563.png)
### take .war file from /target
clone repository and unzip
## start app
Click on war_file_name  in "path"
![](https://i.stack.imgur.com/yC0T4.png)
## start app: other way
localhost:8080/war_file_name