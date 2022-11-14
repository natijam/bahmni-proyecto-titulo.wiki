Welcome to the bahmni-proyecto-titulo wiki!

# Máquina Virtual CentOS Linux en VirtualBox

Vamos a crear una máquina virtual CentOS v7.6 utilizando VirtualBox.

- [VirtualBox](www.virtualbox.org) para Windows Host
- [CentOS-7-x84_64-DVD-1810.iso](http://ftp.iij.ad.jp/pub/linux/centos-vault/7.6.1810/isos/x86_64/)

## Obtener la imagen
1. Conseguir el archivo DVD ISO de CentOS v7.6 desde la página oficial www.centos.org
2. En VirtualBox seleccionar “Nueva”
3. Asignamos un nombre a la máquina virtual nueva, seleccionar tipo “Linux”, La versión se completa por defecto. Next.
4. Tamaño de memoria: 2048 MB. Next.
5. Disco duro: Seleccionar "crear un disco duro virtual ahora". Next.
6. Tipo de archivo de disco duro: VDI (VirtualBox Disk Image). Next.
7. Almacenamiento en unidad de disco duro física: Reservado dinámicamente. Next
8. Ubicación del archivo y tamaño: modificar el tamaño del disco a 20 GB. Crear. 
9. La máquina está creada en VirtualBox
10. Dar click derecho en la máquina virtual creada. Entrar en configuración. Entrar en almacenamiento.
11. Seleccionar “Vacío” debajo de “Controlador: IDE”, seleccionar el ícono de disco a la derecha de la ventana. Click en “Seleccionar archivo de disco óptico virtual”. 
12. Seleccionar el archivo iso descargado previamente. Abrir
13. Aceptar
14. Iniciar máquina 
15. Se abrirá el asistente de instalación de CentOS 
16. Seleccionar el idioma Español Chile. Continuar.
17. En la sección “Sistema”, seleccionar “Destino de la instalación''.
18. Aparecerá seleccionado el disco duro que creamos. Click en “Listo”. 
19. Click en “Empezar instalación”. 
20. Crear clave de administrador “root”. 
21. Crear usuario y clave. 
22. Finalizada la instalación, dar click en “Reiniciar”.
23. Click en “License information” 
24. Aceptar el acuerdo de la licencia. Listo
25. Finalizar Configuración




