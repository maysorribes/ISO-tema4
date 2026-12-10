# Práctica 2 · RAID por software en Ubuntu

[Descargar el enunciado en PDF](pdf/UT4_P2_RAID.pdf){ .md-button .md-button--primary }

| | |
|---|---|
| **Material de lectura** | Apartado [4.4 RAID por software con mdadm](../4-4-mdadm.md) |
| **Entorno** | Máquina virtual Ubuntu con cuatro discos añadidos |
| **Entrega** | `UT4_P2_Apellido_Nombre.pdf` |

## Objetivo

Crear volúmenes RAID por software con `mdadm`, comprobar que un RAID 1 sigue funcionando cuando falla un disco, reconstruirlo y usar un RAID para guardar los directorios personales de los usuarios.

## Qué hay que entregar

Una memoria en PDF con todo el proceso de instalación y configuración de cada ejercicio: los **comandos** (como texto), las **capturas** en las que se vea el *prompt* con tu usuario y una **explicación** de cada paso.

!!! tip "Preparación"
    Con la máquina apagada, añade en VirtualBox (**Configuración → Almacenamiento → Controlador SATA**) los discos que necesites. Si haces el RAID 0 y el RAID 1 en la misma máquina, crea el RAID 0 como `/dev/md0` y el RAID 1 como `/dev/md1`, con discos distintos.

## Ejercicio 1 · Creación de un volumen RAID 0

Crea un volumen RAID 0 con dos discos en Ubuntu.

- Guía de ejemplo: [Crear un volumen RAID 0 con dos discos en Ubuntu 22.04 LTS](http://somebooks.es/crear-un-volumen-raid-0-con-dos-discos-en-ubuntu-22-04-lts/)

Una vez finalizada la instalación, verifica el funcionamiento del RAID con:

```bash
$ sudo mdadm -D /dev/md0
```

## Ejercicio 2 · Creación de un volumen RAID 1

Crea un volumen RAID 1 con dos discos en Ubuntu.

- Guía de ejemplo: [Crear un volumen RAID 1 con dos discos en Ubuntu 22.04 LTS](http://somebooks.es/crear-un-volumen-raid-1-con-dos-discos-en-ubuntu-22-04-lts/)

Una vez finalizada la instalación, verifica el funcionamiento del RAID con `sudo mdadm -D` y el nombre de tu dispositivo RAID.

## Ejercicio 3 · Recuperarse del fallo de un disco en un RAID 1

1. Crea datos en el volumen RAID 1 del ejercicio anterior; por ejemplo, una carpeta con varios archivos.
2. Apaga la máquina y **desconecta uno de los discos** del RAID en VirtualBox.
3. Arranca la máquina y comprueba que el sistema **detecta la ausencia del disco** (`cat /proc/mdstat`, `mdadm -D`).
4. Comprueba que puedes **acceder a los datos en modo degradado**.
5. **Añade un disco nuevo** al RAID 1 y comprueba que se reconstruye.

- Guía de ejemplo: [Recuperarse del fallo en un disco de un volumen RAID 1 sobre Ubuntu 22.04 LTS](http://somebooks.es/recuperarse-del-fallo-en-un-disco-de-un-volumen-raid-1-sobre-ubuntu-22-04-lts/)

## Ejercicio 4 · Mover la carpeta /home al volumen RAID

Una vez que tenemos el volumen RAID 1 funcionando, mueve la carpeta `/home` a ese volumen, de forma que los directorios personales de los usuarios queden protegidos ante el fallo de un disco.

- Guía de ejemplo: [Mover la carpeta /home a un disco nuevo en Ubuntu 22.04 LTS](http://somebooks.es/mover-la-carpeta-home-a-un-disco-nuevo-en-ubuntu-22-04-lts/)

!!! warning
    Haz una instantánea de la máquina virtual antes de este ejercicio. Si `/home` queda mal montado, no podrás iniciar sesión con tu usuario.
