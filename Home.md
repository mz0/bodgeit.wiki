https://github.com/zaproxy/zaproxy/wiki/RegTestsDemo

* Ubuntu 15.10 Wily
* Java JRE 8u65 a.t.m. openjdk-8-jre or http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html
* Tomcat download, unzip 
    cd; TOMCATV=8.0.28; curl -o tomcat.zip  http://apache.osuosl.org/tomcat/tomcat-8/v$TOMCATV/bin/apache-tomcat-$TOMCATV.zip
    unzip tomcat.zip && mv apache-tomcat-$TOMCATV tomcat && rm tomcat.zip
* [ZAProxy download](https://github.com/zaproxy/zaproxy/wiki/Downloads) ( [weekly](https://github.com/zaproxy/zaproxy/releases/download/w2015-11-16/ZAP_WEEKLY_D-2015-11-16.zip) ), unzip
* Eclipse download, unzip
* create project, git clone, run om server
* apt-get install ant