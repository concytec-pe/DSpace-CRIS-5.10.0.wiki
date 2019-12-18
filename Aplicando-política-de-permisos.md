### Política de Permisos

* Crear archivo **05dspace.policy**:

```console
ubuntu_user@ubuntu:~$ cd /etc/tomcat8/policy.d/
ubuntu_user@ubuntu:~$ sudo nano /etc/tomcat8/policy.d/05dspace.policy
```

* Agregar el siguiente fragmento de código:
<br>La dirección que se menciona en **file:/dspace** vendría a ser la ruta del directorio de instalación de DSpace CRIS, por lo que si usará otra ruta se deberá modificar el fragmento de código

```sh
grant codeBase "file:/dspace/-" {
  permission java.security.AllPermission;
};
grant codeBase "file:/tmp/-" {
  permission java.security.AllPermission;
};
```

* Asignar permisos a **05dspace.policy** :

```console
ubuntu_user@ubuntu:~$ sudo chown root:tomcat8 /etc/tomcat8/policy.d/05dspace.policy
ubuntu_user@ubuntu:~$ sudo chmod 640 /etc/tomcat8/policy.d/05dspace.policy
```