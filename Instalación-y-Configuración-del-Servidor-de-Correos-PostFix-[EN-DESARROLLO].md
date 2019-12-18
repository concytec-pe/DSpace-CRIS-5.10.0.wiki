##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Instalación y Configuración del Servidor de Correos PostFix
<br>

* Instalar servidor de correos Postfix:
```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install postfix
```

* Seleccionar la opción **Internet with Smarthost**:

* Configurar por defecto el nombre del servidor de correos:

```console
ubuntu_user@ubuntu:~$ sudo nano /etc/mailname
```