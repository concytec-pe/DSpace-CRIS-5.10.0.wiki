##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Instalación del OpenJDK 8
<br>

#### OpenJDK 8
* Descargar e instalar Java 8:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install openjdk-8-jre openjdk-8-jdk
```

* Ingresar el siguiente comando para validar instalación del OpenJDK 8

```console
ubuntu_user@ubuntu:~$ java -version
```
* Se mostrará en pantalla el siguiente resultado:

```console
openjdk version "1.8.0_232"
OpenJDK Runtime Environment (build 1.8.0_232-8u232-b09-0ubuntu1~19.04.1-b09)
OpenJDK 64-Bit Server VM (build 25.232-b09, mixed mode)
```

***

#### En caso existan más de una versión de OpenJDK instalada

* Ejecutar el siguiente comando:
```console
ubuntu_user@ubuntu:~$ sudo update-alternatives --config java
```
* Se mostrará en pantalla el siguiente resultado:
<br>_En este caso se asume que se tienen **6** versiones de OpenJDK instaladas y que se tiene en uso la versión con el **número de selección** **2**_

```console
There are 5 choices for the alternative java (providing /usr/bin/java).
Selection    Path                                            Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1081      auto mode
  1            /usr/lib/jvm/java-6-oracle/jre/bin/java          1         manual mode
* 2            /usr/lib/jvm/java-7-oracle/jre/bin/java          2         manual mode
  3            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1081      manual mode
  4            /usr/lib/jvm/java-8-oracle/jre/bin/java          3         manual mode
  5            /usr/lib/jvm/java-9-oracle/bin/java              4         manual mode

Press <enter> to keep the current choice[*], or type selection number:

```

* Ingrese el **número de selección** de la versión del OpenJDK que desee usar y presione <ENTER>:
<br>_En este caso se desea cambiar a la versión 8 del OpenJDK por lo que se ingresa el **número de selección** **0**_

```console
Press <enter> to keep the current choice[*], or type selection number: 0
```
* Ingresar el siguiente comando para validar si se cambió a la versión seleccionada

```console
ubuntu_user@ubuntu:~$ java -version
```
* Se mostrará en pantalla el siguiente resultado:

```console
openjdk version "1.8.0_232"
OpenJDK Runtime Environment (build 1.8.0_232-8u232-b09-0ubuntu1~19.04.1-b09)
OpenJDK 64-Bit Server VM (build 25.232-b09, mixed mode)
```

***