##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Configuraciones en el Servidor Ubuntu 16.04.6
<br>

* Actualización de Ubuntu:

```console

ubuntu_user@ubuntu:~$ sudo apt-get update
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes upgrade
```
* Crear cuenta Unix **dspace**:
<br>

```console
ubuntu_user@ubuntu:~$ sudo useradd -m dspace
ubuntu_user@ubuntu:~$ sudo passwd dspace 
```
***
_Contraseña: dspace_
<br>
_Nota: Las credenciales del usuario dspace deben definidas a criterio del implementador._
***