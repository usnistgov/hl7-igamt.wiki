This post explains how to compile and install IGAMT from the source code on **macOS Catalina**

## Prerequisites

#### Install Xcode command-line tools

Apple’s XCode includes command-line tools that are required by `brew`, and is available for free on the App Store. Make sure you are running the latest version.

```
$ xcode-select --install
```

#### Install Homebrew

OSX does not include the Homebrew package by default.

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

## Getting MongoDB with importing data

Install **MongoDB** with package manager. It is the main database for IGAMT, old-IGAMT and TCAMT.

```
$ brew tap mongodb/brew
$ brew install mongodb-community@4.2
```

Start MongoDB-Server. **Note that it is persistent after rebooting**.

```
$ brew services start mongodb-community@4.2
```

Make sure the MongoDB-Server is started.
```
$ pf -ef | grep mongod
  501   399     1   0  5:15PM ??         0:43.48 /usr/local/opt/mongodb-community/bin/mongod --config /usr/local/etc/mongod.conf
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

## Downloading source code from Github

Git clone.

```
$ git clone https://github.com/usnistgov/hl7-auth.git
$ cd hl7-auth

$ git clone https://github.com/usnistgov/hl7-igamt.git
$ cd hl7-igamt
$ git checkout develop
```

## Frontend Development

The part of a website that user interacts with directly is termed as **front end**. It is also referred to as the `client side` of the application.

#### Install Node.js and NPM

**Node.js** is a JavaScript-based environment which you can use to create web-servers and networked applications. You can also use it to perform helpful tasks on your computer such as concatenating and minifying JavaScript files and compiling Sass files into CSS.

**NPM** is a `package manager` that makes installing Node `packages` fast and easy. A package, also called a module, is just a code library that extends Node by adding useful features. For example, the `request` module simplifies the process of making HTTP requests so you can easily get web resources from other sites.

NPM is installed when you install Node.js. Installing Node.js and NPM is pretty straightforward using Homebrew.

```
$ brew install node
```

Make sure you have Node and NPM installed by running simple command to see what version of each is installed:

```
$ node -v
v13.12.0
$ npm -v
6.14.4
```

#### Build Front-end Source Code

To build with NPM:

```
$ cd igamt-hl7-client-v2
$ npm install
$ npm start
```

## Backend Development

**Backend** is server side of the website. It stores and arranges data, and also makes sure everything on the client-side of the website works fine.

#### Install Java Development Kit(JDK) 

_Oracle’s recent changes to Java licensing have meant that many enterprises are re-evaluating their requirements for a stable Java distribution with reliable support at a reasonable cost._

Therefore, we install **AdoptOpenJDK** provided by an open community.

```
$ brew tap adoptopenjdk/openjdk
$ brew cask install adoptopenjdk8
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
$ brew install maven
```

Check the version using mvn.

```
$ mvn -v
Apache Maven 3.6.3 (cecedd343002696d0abb50b32b541b8a6ba2883f)
Maven home: /usr/local/Cellar/maven/3.6.3_1/libexec
Java version: 13.0.2, vendor: N/A, runtime: /usr/local/Cellar/openjdk/13.0.2+8_2/libexec/openjdk.jdk/Contents/Home
Default locale: en_US, platform encoding: UTF-8
OS name: "mac os x", version: "10.15.4", arch: "x86_64", family: "mac"
```

#### Install Apache Tomcat

The **Apache Tomcat** software is an open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies. The Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket specifications are developed under the Java Community Process.

Install `tomcat` using package manager:

```
$ brew install tomcat
```

#### Installing Eclipse-JEE 

**Eclipse** is an integrated development environment (IDE) used in computer programming, and is the most widely used Java IDE. It contains a base workspace and an extensible plug-in system for customising the environment. Eclipse is written mostly in Java and its primary use is for developing Java applications, but it may also be used to develop applications in other programming languages via plug-ins.

The following is the single command required to install Eclipse IDE on macOS using Homebrew.

```
$ brew cask install eclipse-jee
```

Application log directory should be created before starting server.

```
$ sudo mkdir -p /var/log/hl7-auth
$ sudo chown acetcom:acetcom /var/log/hl7-auth
$ sudo mkdir -p /var/log/hl7-igamt
$ sudo chown acetcom:acetcom /var/log/hl7-igamt
```

## Start building IGAMT from the source code

#### 0. Prerequisite

Application log directory should be created before starting server.

```
$ sudo mkdir -p /var/log/hl7-auth
$ sudo chown acetcom:acetcom /var/log/hl7-auth
$ sudo mkdir -p /var/log/hl7-igamt
$ sudo chown acetcom:acetcom /var/log/hl7-igamt
```

And then, click on the icon to run `eclpise-jee`

#### 1. Select the workspace directory and press the _Launch_ Button.
![IDE-launcher](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/110-IDE-launcher.png)

#### 2. Close the _Welcome_ screen as shown below:
![welcome](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/120-welcome.png)

#### 3. Go to the _Eclpise Marketplace_.
![marketplace](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/121-marketplace.png)

#### 4. Find `sts` and press _Go_ Button.
![marketplace-go](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/122-marketplace-go.png)

#### 5. Install _Spring Tools 4.6.0_
![marketplace-install](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/123-marketplace-install.png)
![marketplace-confirm](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/124-marketplace-confirm.png)

#### 6. Check _Status Bar_ and wait for it.
![marketplace-wait](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/125-marketplace-wait.png)

#### 7. Restart Eclipse-JEE
![restart](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/126-restart.png)

#### 8. Choose `File`->`Import`
![file-import](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/130-file-import.png)

#### 9. On Import Window, select _Existing Maven Project_.
![existing-maven-project](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/140-existing-maven-project.png)

#### 10. Use the _Browser_ button to select the github repository for TCAMT.
![maven-browser](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/150-maven-browser.png)

#### 11. Open __hl7-auth__ project
![auth-open](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/510-hl7-auth-open.png)
![auyth-finish](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/520-hl7-auyth-finish.png)

#### 12. Open __hl7-igamt project
![igamt-open](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/530-hl7-igamt-open.png)
![igamt-finish](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/540-hl7-igamt-finish.png)

#### 13. Check _Status Bar_ and wait for it.
![status-bar-wait](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/550-status-bar-wait.png)

#### 14. Choose _5 Maven Install_ in the `hl7-auth` workspace.
![auth-maven-install](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/560-hl7-auth-maven-install.png)

#### 15. Make sure every project is _SUCCESS_.
![auth-success](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/670-hl7-auth-success.png)

#### 16. Choose _Spring Boot App_ in the `auth-utils` projects
![auth-utils-spring-boot](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/680-hl7-auth-utils-spring-boot.png)

#### 17. Select _GenerateKeys_ and press _OK_ button.
![auth-util-generate-keys-run](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/690-hl7-auth-util-generate-keys-run.png)
![auth-utils-generate-key-terminated](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/700-hl7-auth-utils-generate-key-terminated.png)

#### 18. Check where keypairs are generated.
![auth-utils-keyPair-property](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/710-hl7-auth-utils-keyPair-property.png)
![auth-utils-keypar-location](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/720-hl7-auth-utils-keypar-location.png)

#### 19. Change keypairs directory defined in application.yml in both auth and bootstrp projects.
![auth-application-yml-change](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/730-hl7-auth-application-yml-change.png)
![igamt-application-yml-change](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/740-hl7-igamt-application-yml-change.png)

#### 20. Choose _Spring Boot App_ in `auth` project.
![auth-spring-boot](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/750-hl7-auth-spring-boot.png)

#### 21. Select _App_ and press _OK_ Button.
![auth-spring-boot-App](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/760-hl7-auth-spring-boot-App.png)

#### 22. Make sure _App_ server is successfully started
![auth-spring-boot-App-Started](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/770-hl7-auth-spring-boot-App-Started.png)

#### 23. Choose _5 Maven Install_ in `hl7-igamt` project.
![igamt-maven-install](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/780-hl7-igamt-maven-install.png)

#### 24. Make sure every project is _SUCCESS_.
![igamt-maven-install-check](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/790-hl7-igamt-maven-install-check.png)

#### 25. Choose _Spring Boot App_ in `bootstrap` project.
![igamt-spring-boot](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/800-hl7-igamt-spring-boot.png)

#### 26. Select _BootstrapApplication_ and press _OK_ Button.
![igamt-spring-bootstrap](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/810-hl7-igamt-spring-bootstrap.png)

#### 27. Make sure _BootstrapApplication_ server is successfully started
![igamt-server-start](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/820-hl7-igamt-server-start.png)

#### 28. Go to _http://localhost:4200 using your web browser.
![igamt-client](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/830-hl7-igamt-client.png)

#### 29. Login with Username _robnist_ and Password _Q1w2e3r4_.
![igamt-login](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/840-hl7-igamt-login.png)

#### 30. If your development environment is installed properly, _User's IG Documents_ are displayed as follows.
![igamt-user-test](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/850-hl7-igamt-user-test.png)
![igamt-check](https://raw.githubusercontent.com/wiki/usnistgov/hl7-igamt/images/eclipse/860-hl7-igamt-check.png)

## Uninstalling IGAMT on MacOSX

```
$ brew services stop mongodb-community@4.2
$ brew uninstall mongodb-community@4.2
$ brew uninstall tomcat
$ brew uninstall maven
$ brew cask uninstall adoptopenjdk8
$ brew cask uninstall eclipse-jee
$ rm -Rf ~/.eclipse
$ rm -Rf ~/.m2
$ rm -Rf eclipse-workspace
```
