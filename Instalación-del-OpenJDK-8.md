***
##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Instalación del OpenJDK 8
***
* Descargar e instalar Java 8:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install openjdk-8-jre openjdk-8-jdk
```

* Verificar instalación de Java 8:

```console
ubuntu_user@ubuntu:~$ sudo update-java-alternatives -l
```

Se muestra en consola lo siguiente:

```console
java-1.8.0-openjdk-amd64       1081       /usr/lib/jvm/java-1.8.0-openjdk-amd64
```

***