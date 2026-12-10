# Práctica 3 · Gestión de volúmenes lógicos con LVM

[Descargar el enunciado en PDF](pdf/UT4_P3_LVM.pdf){ .md-button .md-button--primary }

| | |
|---|---|
| **Material de lectura** | Apartados [4.5 Qué es LVM](../4-5-lvm.md) y [4.6 Órdenes de LVM](../4-6-ordenes-lvm.md) |
| **Entorno** | Máquina virtual Ubuntu con dos discos añadidos de 500 MB |
| **Entrega** | `UT4_P3_Apellido_Nombre.pdf` |

## Objetivo

LVM nos permite gestionar volúmenes lógicos, de forma que podemos asignar más espacio a nuestro sistema de una forma muy flexible. En esta práctica crearás un grupo de volúmenes con dos discos y un volumen lógico que se montará automáticamente al arrancar.

## Qué hay que entregar

Sigue los pasos y elabora un manual explicando todo el proceso, con los **comandos** (como texto) y las **capturas** de tu máquina en cada paso, en las que se vea el *prompt* con tu usuario.

## Pasos

**Paso 1.** Actualmente la máquina tiene un único disco duro con el sistema operativo. Con la máquina apagada, añade en VirtualBox dos discos más:

- `disco_dos`, de 500 MB.
- `disco_tres`, de 500 MB.

**Paso 2.** Inicia la máquina virtual e identifica los discos nuevos con `lsblk`. Con `fdisk`, crea en cada uno de ellos una única partición primaria que ocupe todo el espacio.

**Paso 3.** Instala el paquete `lvm2` para gestionar los volúmenes lógicos (en Ubuntu Server suele venir ya instalado):

```bash
$ sudo apt install lvm2
```

**Paso 4.** Convierte las particiones de los discos nuevos en **volúmenes físicos (PV)**:

```bash
$ sudo pvcreate /dev/sdb1
$ sudo pvcreate /dev/sdc1
$ sudo pvs
```

**Paso 5.** Crea un **grupo de volúmenes (VG)** llamado `vg1` con los volúmenes físicos `/dev/sdb1` y `/dev/sdc1`:

```bash
$ sudo vgcreate vg1 /dev/sdb1 /dev/sdc1
```

Muestra después la información del grupo de volúmenes creado:

```bash
$ sudo vgs
$ sudo vgdisplay
```

**Paso 6.** El grupo `vg1` tiene un espacio de unos 1000 MB. Crea en él un **volumen lógico** `lv1` de 600 MB:

```bash
$ sudo lvcreate -L 600M -n lv1 vg1
$ sudo lvs
$ sudo lvdisplay
```

**Paso 7.** Da formato ext4 al volumen lógico `lv1`:

```bash
$ sudo mkfs.ext4 /dev/vg1/lv1
```

**Paso 8.** Crea el punto de montaje `/mnt/volumen1` y monta en él el volumen lógico `lv1`. Después ejecuta `mount` para ver los puntos de montaje y, por último, crea en `/mnt/volumen1` un archivo llamado `prueba1.txt`:

```bash
$ sudo mkdir /mnt/volumen1
$ sudo mount /dev/vg1/lv1 /mnt/volumen1
$ mount
$ sudo touch /mnt/volumen1/prueba1.txt
```

**Paso 9.** La orden `mount` monta el volumen de forma temporal. Haz que el volumen lógico `lv1` se monte de forma **permanente**, de forma que cada vez que arranque la máquina esté disponible. Para ello, añade una línea al fichero `/etc/fstab`:

```text title="/etc/fstab"
# Montaje de volúmenes lógicos
/dev/vg1/lv1   /mnt/volumen1   ext4   defaults   0   0
```

Explica en la memoria qué significa cada uno de los seis campos de la línea:

- *file system*: el volumen que queremos montar.
- *mount point*: el punto de montaje.
- *type*: el tipo de sistema de archivos (ext4, xfs...).
- *options*: las opciones de montaje (solo lectura, no montar automáticamente...).
- *dump*: lo usa la orden `dump` para saber qué sistemas de archivos hay que volcar en una copia de seguridad. Lo normal es `0`.
- *pass*: el orden en que `fsck` comprueba los sistemas de archivos al arrancar. Lo normal es `1` para la raíz, `2` para el resto y `0` para no comprobarlo.

Comprueba con `sudo mount -a` que la línea es correcta y reinicia la máquina para verificar que el volumen se monta solo.

**Paso 10.** Comprueba la configuración con estas órdenes y explica qué muestra cada una:

```bash
$ sudo lvmdiskscan
$ sudo pvs
$ sudo vgs
$ sudo lvs
$ sudo fdisk -l
```
