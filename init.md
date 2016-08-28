Una vez que se hayan instalado todos los software necesarios, ejectar el script [init.sh](https://github.com/elNapoli/bash-script/blob/master/Homestead/init.sh):
```bash
homestead@vagrant:~$ bash init.sh
Projects folder name(ENTER default): 
Homestead folder name(ENTER default):
IP virtualBox(ENTER default):
Name Virtual hosts(ENTER default): 
You have your ssh key(Y/N)?: Y
```

# Parámetros solicitados
1. **Projects folder name(ENTER default)**: Corresponde al nombre de la carpeta en donde alojaras tus proyectos web, por defecto se crea en tu carpeta personal y con el nombre **projects**
1. **Homestead folder name(ENTER default):** Corresponde al nombre de la carpeta en donde se alojará la configuración de nuestra máquina virtual Homestead, por defecto se crea en tu carpeta personal y con el nombre **Homestead**
1. **IP virtualBox(ENTER default):** Corresponde a la ip que tendrá nuestra máquina virtual Homestead, la IP que tiene por defecto es :**192..168.10.10**
**Name Virtual hosts(ENTER default):** Corresponde al nombre del virtual Host, el valor por defecto es **dev.template**. En caso de que se necesiten mas de 1 servidor, se recomienda configurar  los virtualHost una vez finalizada la instalación
1. **You have your ssh key(Y/N)?:** En caso de tener configurada sus claves ssh colocar "Y", pero si no sabe si lo tiene configurado es mejor que coloque "N" para evitar posibles errores si es que no pilla sus claves ssh.


Tomará unos minutos para descargar toda la configuración.  Al finalizar la descarga en la consola se mostrará el siguiente mensaje.

```bash
########################################################################################################
documentRoot    : /home/mavian/projects/                                                                #
ipVirtualHost   : 192.168.10.10                                                                         #
nameVirtualHost : dev.template                                                                          #
#########################################################################################################
No olvides escribir "192.168.10.10 dev.template" en tu /etc/hosts

```

y como dice el mensaje no debe olvidar agregar "192.168.10.10 dev.template" en /etc/hosts, de lo contrario el navegador no encontrará el virtual host.


Escribir dev.template en en navegador y disfrutar  !
