# Git

En general git se puede instalar a través de la herramienta básica de gestión de paquetes que trae tu distribución. si estas en debian/ubuntu abrimos un terminal y escribimos:
```bash
homestead@vagrant:~$ sudo apt-get install git
```

Una vez instalado puedes comprobar la version de la siguiente manera:
```bash
homestead@vagrant:~$ git --version
git version 2.1.4
```

# Virtualbox

Existen varias interfaces de usuario para Virtualbox, yo utilizo Qt, pero pueden utilizar la que mas les acomode.

Abrimos un terminal y escribimos:

```bash
homestead@vagrant:~$ sudo apt-get install virtualbox-qt
```

Una vez instalado, podrán encontrarlo bajo Accesorios > Virtualbox.

# Vagrant
Primero debemos ir a la [página oficial de descargas](https://www.vagrantup.com/downloads.html), obtener el instalador según nuestro sistema operativo.

Una vez descargado el .deb, abrimos un terminal y nos situamos en la carpeta en donde realizamos la descarga, luego instalamos el package con el siguiente comando:

```bash
homestead@vagrant:~$ sudo dpkg -i vagrant_1.*.deb
```

comprobamos que este correctamente instalado verificando la version:

```bash
homestead@vagrant:~$ vagrant --version
Vagrant 1.8.5
```
Una vez instalado Virtualbox y vagrant, se debe añadir el box de laravel/homestead a la instalación de Vagrant con el siguiente comando:

```bash
homestead@vagrant:~$ vagrant box add laravel/homestead
```
