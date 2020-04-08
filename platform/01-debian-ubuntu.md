This post explains how to compile and install IGAMT on **Debian/Ubuntu** based on Linux Distribution.

## Getting MongoDB with importing data

Install **MongoDB** with package manager. It is the main database for IGAMT, old-IGAMT and TCAMT.

**Note** : the MongoDB is automatically started. And also, it is persistent after rebooting.

```
$ sudo apt install gnupg
$ wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
$ sudo apt update
$ sudo apt-get install -y mongodb-org
```

Make sure the MongoDB-Server is started.
```
$ pf -ef | grep mongod
mongodb   1075     1  0 09:37 ?        00:01:21 /usr/bin/mongod --unixSocketPrefix=/run/mongodb --config /etc/mongodb.conf
```

Go the original DB server, and export MongoDB using `mongodump` command.

```
$ mongodump --out=/tmp/dump/
```

In your local machine, import a default data using MongoDB-Client program `mongorestore`.
```
$ mongorestore --db igamt-user /tmp/dump/igamt-user
$ mongorestore --db igamt /tmp/dump/igamt
$ mongorestore --db igamt-hl7 /tmp/dump/igamt-hl7
$ mongorestore --db tcl /tmp/dump/tcl
```

Verify that the data has been moved correctly.
```
$ mongo
> use igamt-user
> db.account.count();
1
```

## Frontend Development

#### Install Node.js and NPM

**Node.js** is a JavaScript-based environment which you can use to create web-servers and networked applications. You can also use it to perform helpful tasks on your computer such as concatenating and minifying JavaScript files and compiling Sass files into CSS.

**NPM** is a `package manager` that makes installing Node `packages` fast and easy. A package, also called a module, is just a code library that extends Node by adding useful features. For example, the `request` module simplifies the process of making HTTP requests so you can easily get web resources from other sites.

NPM is installed when you install Node.js. Installing Node.js and NPM is pretty straightforward using `apt`.

```
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
$ sudo apt install nodejs
```

Make sure you have Node and NPM installed by running simple command to see what version of each is installed:

```
$ node -v
v12.16.1
$ npm -v
6.14.4
```

## Backend Development

#### Install Java Development Kit(JDK) 

_Oracle’s recent changes to Java licensing have meant that many enterprises are re-evaluating their requirements for a stable Java distribution with reliable support at a reasonable cost._

Therefore, we install **AdoptOpenJDK** provided by an open community.

```
$ wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -
$ sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/
$ sudo apt install adoptopenjdk-8-hotspot
```

Make sure java is installed.
```
$ java -version
openjdk version "1.8.0_242"
OpenJDK Runtime Environment (AdoptOpenJDK)(build 1.8.0_242-b08)
OpenJDK 64-Bit Server VM (AdoptOpenJDK)(build 25.242-b08, mixed mode)
```

#### Install Apache Maven

**Apache Maven** is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.

Run the follwing command on Terminal

```
$ sudo apt install maven
```

Check the version using mvn.

```
$ mvn -v
Apache Maven 3.6.0
Maven home: /usr/share/maven
Java version: 1.8.0_242, vendor: AdoptOpenJDK, runtime: /usr/lib/jvm/adoptopenjdk-8-hotspot-amd64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "5.3.0-46-generic", arch: "amd64", family: "unix"
```

#### Install Apache Tomcat

The **Apache Tomcat** software is an open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies. The Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket specifications are developed under the Java Community Process.

Download _Tomcat 9.0.33 Core_ from http://tomcat.apache.org/

```
$ cd ~/Download
$ tar zxvf apache-tomcat-9.0.33.tar.gz
$ mv apache-tomcat-9.0.33 /opt
$ sudo chown acetcom:acetcom /opt/apache-tomcat-9.0.33
```

Configure the resource for the `Tomcat` to access `MySQL`. Add the JDBC resource configuration to the file located in `/opt/apache-tomcat-9.0.33/conf/context.xml`.

```
$ diff -u context_old.xml context_new.xml
--- context_old.xml	2020-04-07 11:38:56.668013873 -0400
+++ context_new.xml	2020-04-06 19:59:14.992543186 -0400
@@ -28,4 +28,9 @@
     <!--
     <Manager pathname="" />
     -->
+    <Resource name="jdbc/igl_jndi" auth="Container"
+        type="javax.sql.DataSource" maxActive="100"
+        maxIdle="30" maxWait="10000" username="root" password=""
+        driverClassName="com.mysql.jdbc.Driver"
+        url="jdbc:mysql://localhost:3306/igl"/>
 </Context>
```

#### Installing Eclipse-JEE 

**Eclipse** is an integrated development environment (IDE) used in computer programming, and is the most widely used Java IDE. It contains a base workspace and an extensible plug-in system for customising the environment. Eclipse is written mostly in Java and its primary use is for developing Java applications, but it may also be used to develop applications in other programming languages via plug-ins.

Download _Eclipse IDE for Jave EE Developers_ from https://www.eclipse.org/

```
$ cd ~/Download
$ tar zxvf eclipse-inst-linux64.tar.gz
$ cd eclipse-installer
$ ./eclipse-inst
```

Create Application Launcher in the Desktop 
```
$ cat << EOF > eclipse.desktop
[Desktop Entry]
Name=Eclipse
Type=Application
Exec=/opt/eclipse/jee-2020-03/eclipse/eclipse
Terminal=false
Icon=/opt/eclipse/jee-2020-03/eclipse/icon.xpm
Comment=Integrated Development Environment
EOF
$ sudo desktop-file-install eclipse.desktop
```

## Uninstalling IGAMT on Debian/Ubuntu

```
$ sudo apt purge tomcat9
$ sudo apt purge maven
$ sudo apt purge openjdk-11-jre
$ sudo apt purge adoptopenjdk\*
$ sudo apt purge mysql-\*
$ sudo apt purge mongodb-\*
$ sudo apt-get purge nodejs
$ sudo apt autoremove
$ sudo rm -Rf /opt/apache-tomcat-9.0.33
$ sudo rm -Rf /opt/eclipse
```
