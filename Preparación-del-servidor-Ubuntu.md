## 1. Actualización de Ubuntu

```
sudo apt-get update
sudo apt-get --assume-yes upgrade
```

## 2. Instalación de Java

`sudo apt-get install default-jdk default-jre`

Verificación:

`sudo update-java-alternatives -l`

En Ubuntu 18.04 se debería visualizar lo siguiente:

`java-1.8.0-openjdk-amd64       1081       /usr/lib/jvm/java-1.8.0-openjdk-amd64`

## 3. Instalación de Maven

`sudo apt-get --assume-yes install maven`

Verificación:

`mvn -version`

En Ubuntu 18.04 se debería visualizar lo siguiente:

```
Apache Maven 3.5.2
Maven home: /usr/share/maven
Java version: 1.8.0_191, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-8-openjdk-amd64/jre
Default locale: es_PE, platform encoding: UTF-8
OS name: "linux", version: "4.15.0-43-generic", arch: "amd64", family: "unix"
```

## 4. Instalación y configuración de Tomcat

`sudo apt-get --assume-yes install tomcat7`

**TODO: Falta añadir verificación y configuración según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S05/Ubuntu-14.04
* Allow Tomcat to listen on ports "80" and "443"
* Setup Tomcat admin users
* Java environment settings for Tomcat webapp server
* Setup Tomcat server permissions
* Setup user permissions
* Restart the Tomcat server
* Post Tomcat installation checks

## 5. Instalación de Postgres

`sudo apt-get --assume-yes install postgresql postgresql-contrib libpg-java`

**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S06/Ubuntu-14.04

## 6. Instalación de servidor Postfix

**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S07

## 7. Configuración de variables de entorno

**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S08

## 8. Verificación de la instalación

**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S09


***

Documentación basada en:
* [SUNScholar DSpace Wiki](http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu)
* [Guia de instalação DSpace-CRIS](https://www.researchgate.net/profile/Milton_Shintaku/publication/311572543_Guia_de_instalacao_DSpace-CRIS/links/584dfca408aecb6bd8c9b9b1/Guia-de-instalacao-DSpace-CRIS.pdf)
* [DSpace-CRIS Installation (Official)](https://wiki.duraspace.org/display/DSPACECRIS/Installation)
* [Installing DSpace - DSpace 5.x Documentation](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace)

