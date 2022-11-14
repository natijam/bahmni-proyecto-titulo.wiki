
Vamos a crear una máquina virtual CentOS v7.6 utilizando VirtualBox.

- [VirtualBox](www.virtualbox.org) para Windows Host
- [CentOS-7-x84_64-DVD-1810.iso](http://ftp.iij.ad.jp/pub/linux/centos-vault/7.6.1810/isos/x86_64/CentOS-7-x86_64-DVD-1810.iso)

## Configuraciones en VirtualBox 

En VirtualBox seleccionar “Nueva”

### General
- Básico 
  - Nombre : `CentOS 7.6`
  - Tipo : `Linux`
  - Version : `Red Hat (64-bit`

### Sistema 
- Tamaño de memoria: `2048 MB`

1. Disco duro: Seleccionar "crear un disco duro virtual ahora". Next.
2. Tipo de archivo de disco duro: VDI (VirtualBox Disk Image). Next.
3. Almacenamiento en unidad de disco duro física: Reservado dinámicamente. Next
4. Ubicación del archivo y tamaño: modificar el tamaño del disco a 20 GB. Crear. 
5. La máquina está creada en VirtualBox

### Almacenamiento 

Seleccionar “Vacío” debajo de “Controlador: IDE”, seleccionar el ícono de disco a la derecha de la ventana. Click en “Seleccionar archivo de disco óptico virtual”. 

- Controlador : IDE 
  - `CentOS-7-x84_64-DVD-1810.iso`


## Configuraciones de instalación de CentOS

Al Iniciar la máquina se abrirá el asistente de instalación de CentOS 

- Idioma: `Español. Chile`
- En la sección “Sistema”, seleccionar “Destino de la instalación''.
- Aparecerá seleccionado el disco duro que creamos. Click en `Listo`. 
- Empezar instalación. 

### Durante la instalación

- Crear clave de administrador “root”. 
- Crear usuario y clave. 
  - [ ] Hacer administrador al usuario

## Finalizar instalación
- `Reiniciar` 
- License information 
  - Aceptar el acuerdo de la licencia

## Configuraciones de sistema CentOS

### Configuración de Red

#### En el terminal 
* para comprobar si hay conexión a internet utilizar el comando `nmcli` en el terminal
*  `cat /etc/sysconfig/network-scripts/ifcfg-enp0s3`
* `sudo vi /etc/sysconfig/network-scripts/ifcfg-enp0s3`
* `i` para editar el archivo
* Cambiar `ONBOOT:no` a `ONBOOT:yes`
* Presionar la tecla “esc”, escribir “:wq”. Enter
* `sudo systemctl restart network.service`
* `nmcli`
* `ip a` para conocer el ip de la máquina virtual

####Configuraciones en VirtualBox 
* Herramientas 
  * Preferencias 
    * Detalles de la Red NAT
      - `Reenvío de puertos` 


####Configuraciones en VirtualBox 
* Herramientas 
  * Preferencias 
    * Detalles de la Red NAT
      - `Reenvío de puertos` 


####Configuraciones en VirtualBox 
* Herramientas 
  * Preferencias 
    * Detalles de la Red NAT
      - `Reenvío de puertos` 

## Configuración en Putty 
* Host Name (or IP Address) : `Ip de la maquina física`
* Puerto : `23`
* Connection type : `SSH`
* Save 
* Open

