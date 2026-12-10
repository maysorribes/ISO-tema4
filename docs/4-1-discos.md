# 4.1 Discos y particiones en Linux

Antes de montar un RAID o usar LVM hay que saber identificar los discos del sistema, darles formato y montarlos. Este apartado recoge lo imprescindible.

## Nombres de los discos

En Linux todo dispositivo es un fichero dentro de `/dev`. Los discos se nombran así:

| Nombre | Qué es |
|---|---|
| `/dev/sda`, `/dev/sdb`, `/dev/sdc`... | Discos SATA, SCSI o USB, por orden de detección |
| `/dev/sda1`, `/dev/sda2`... | Particiones del disco `sda` |
| `/dev/nvme0n1`, `/dev/nvme0n1p1`... | Discos NVMe y sus particiones |
| `/dev/vda`, `/dev/vdb`... | Discos virtuales en algunas plataformas (KVM, nubes) |
| `/dev/md0`, `/dev/md1`... | Dispositivos RAID creados con `mdadm` |
| `/dev/mapper/...` | Volúmenes lógicos de LVM (y otros dispositivos virtuales) |

## Ver los discos

```bash
$ lsblk                  # árbol de discos, particiones y puntos de montaje
$ lsblk -f               # además, el sistema de archivos y el UUID
$ sudo fdisk -l          # tabla de particiones de cada disco
$ sudo blkid             # UUID y tipo de cada dispositivo
$ df -h                  # espacio usado y libre de lo que está montado
```

Ejemplo de `lsblk` en una máquina virtual con tres discos añadidos:

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   25G  0 disk
├─sda1   8:1    0    1M  0 part
└─sda2   8:2    0   25G  0 part /
sdb      8:16   0    1G  0 disk
sdc      8:32   0    1G  0 disk
sdd      8:48   0    1G  0 disk
```

Los discos `sdb`, `sdc` y `sdd` no tienen particiones ni están montados: son los que usaremos para practicar.

## Crear particiones

Para RAID y LVM se pueden usar **discos enteros** o **particiones**. Si quieres crear particiones, usa `fdisk`:

```bash
$ sudo fdisk /dev/sdb
```

Dentro de `fdisk` se trabaja con letras:

| Tecla | Acción |
|---|---|
| ++m++ | Ayuda |
| ++p++ | Mostrar la tabla de particiones |
| ++g++ / ++o++ | Crear una tabla de particiones nueva GPT / MBR |
| ++n++ | Nueva partición |
| ++t++ | Cambiar el tipo de partición (por ejemplo, *Linux RAID* o *Linux LVM*) |
| ++d++ | Borrar una partición |
| ++w++ | Guardar los cambios y salir |
| ++q++ | Salir sin guardar |

!!! tip
    Los cambios de `fdisk` no se aplican hasta que pulsas ++w++. Si te equivocas, sal con ++q++.

## Dar formato (crear un sistema de archivos)

```bash
$ sudo mkfs.ext4 /dev/sdb1          # ext4, el habitual en Debian/Ubuntu
$ sudo mkfs.xfs /dev/sdb1           # XFS, el habitual en Red Hat/Rocky
```

## Montar

Un sistema de archivos se usa **montándolo** en un directorio vacío (el **punto de montaje**):

```bash
$ sudo mkdir /mnt/datos
$ sudo mount /dev/sdb1 /mnt/datos
$ df -h /mnt/datos
$ sudo umount /mnt/datos            # desmontar (no estés dentro del directorio)
```

## Montar al arrancar: /etc/fstab

Lo que se monta con `mount` se pierde al reiniciar. Para que se monte siempre, se añade una línea al fichero `/etc/fstab`. Es mejor identificar el dispositivo por su **UUID**, que no cambia aunque cambie el orden de los discos:

```bash
$ sudo blkid /dev/sdb1
/dev/sdb1: UUID="3f1c...e9" TYPE="ext4"
```

```text title="/etc/fstab"
# dispositivo                              punto de montaje  tipo  opciones  dump  fsck
UUID=3f1c...e9                             /mnt/datos        ext4  defaults  0     2
```

Para comprobar que la línea es correcta **sin reiniciar**:

```bash
$ sudo mount -a          # monta todo lo de fstab; si hay un error, lo dice
$ sudo findmnt --verify  # revisa la sintaxis de fstab
```

!!! warning
    Un error en `/etc/fstab` puede impedir que el sistema arranque. Comprueba siempre con `sudo mount -a` después de editarlo.

## Ejercicios

**1.** Añade tres discos de 1 GB a tu máquina virtual. Arráncala e identifica sus nombres con `lsblk`.

??? success "Solución"
    ```bash
    $ lsblk
    ```
    Normalmente serán `sdb`, `sdc` y `sdd`. Son los que no tienen particiones ni punto de montaje.

**2.** Crea en `/dev/sdb` una tabla de particiones GPT con una sola partición que ocupe todo el disco.

??? success "Solución"
    ```bash
    $ sudo fdisk /dev/sdb
    ```
    ++g++ (tabla GPT), ++n++ (nueva partición) y ++enter++ en todas las preguntas para aceptar los valores por defecto, y ++w++ para guardar. Comprueba con `lsblk /dev/sdb`.

**3.** Da formato ext4 a esa partición, móntala en `/mnt/prueba` y crea un fichero dentro.

??? success "Solución"
    ```bash
    $ sudo mkfs.ext4 /dev/sdb1
    $ sudo mkdir /mnt/prueba
    $ sudo mount /dev/sdb1 /mnt/prueba
    $ sudo touch /mnt/prueba/hola.txt
    $ ls /mnt/prueba
    ```

**4.** Haz que `/dev/sdb1` se monte automáticamente en `/mnt/prueba` al arrancar, usando su UUID. Compruébalo sin reiniciar.

??? success "Solución"
    ```bash
    $ sudo blkid /dev/sdb1                 # copia el UUID
    $ sudo nano /etc/fstab
    ```
    Añade la línea:
    ```text
    UUID=el-uuid-copiado  /mnt/prueba  ext4  defaults  0  2
    ```
    ```bash
    $ sudo umount /mnt/prueba
    $ sudo mount -a
    $ df -h /mnt/prueba
    ```

**5.** Deja el disco como estaba: desmóntalo, quita la línea de `/etc/fstab` y borra la firma del sistema de archivos y la tabla de particiones.

??? success "Solución"
    ```bash
    $ sudo umount /mnt/prueba
    $ sudo nano /etc/fstab              # borra la línea
    $ sudo wipefs -a /dev/sdb1
    $ sudo wipefs -a /dev/sdb
    $ lsblk /dev/sdb
    ```
