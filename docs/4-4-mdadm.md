# 4.4 RAID por software con mdadm

En Linux, el RAID por software lo hace el controlador **md** (*multiple devices*) del kernel. Se gestiona con la orden **`mdadm`**. Cada RAID que creamos aparece como un dispositivo nuevo: `/dev/md0`, `/dev/md1`... y se usa como cualquier disco: se le da formato, se monta, etc.

## Instalación

```bash
$ sudo apt install mdadm          # Debian / Ubuntu
$ sudo dnf install mdadm          # Red Hat / Rocky
```

## Crear un RAID

La sintaxis es:

```bash
$ sudo mdadm --create /dev/mdX --level=NIVEL --raid-devices=N disco1 disco2 ...
```

Ejemplos con discos de una máquina virtual:

```bash
# RAID 1 con dos discos
$ sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# RAID 5 con tres discos
$ sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd

# RAID 5 con tres discos y uno de reserva (hot spare)
$ sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 --spare-devices=1 \
       /dev/sdb /dev/sdc /dev/sdd /dev/sde

# RAID 10 con cuatro discos
$ sudo mdadm --create /dev/md2 --level=10 --raid-devices=4 /dev/sdb /dev/sdc /dev/sdd /dev/sde
```

| Opción | Significado |
|---|---|
| `--create` (`-C`) | Crear un RAID nuevo |
| `--level=` (`-l`) | Nivel: `0`, `1`, `5`, `6`, `10` |
| `--raid-devices=` (`-n`) | Número de discos activos |
| `--spare-devices=` (`-x`) | Número de discos de reserva |

!!! note
    Al crear un RAID 1, `mdadm` avisa de que el disco quizá no sirva como disco de arranque y pregunta si continuar. Para un disco de datos, responde `y`.

## Ver el estado

```bash
$ cat /proc/mdstat
Personalities : [raid1]
md0 : active raid1 sdc[1] sdb[0]
      1046528 blocks super 1.2 [2/2] [UU]
      [=======>.............]  resync = 38.2% ...
```

- `active raid1`: el RAID está funcionando y es de nivel 1.
- `[2/2] [UU]`: hay 2 discos de 2 y los dos están bien (**U** = *up*). Un disco averiado aparece como `_`, por ejemplo `[2/1] [U_]`.
- `resync` o `recovery`: el RAID se está sincronizando o reconstruyendo. Se puede usar mientras tanto, pero va más lento.

Para ver todos los detalles:

```bash
$ sudo mdadm --detail /dev/md0
```

!!! tip
    `watch cat /proc/mdstat` actualiza la información cada 2 segundos. Sal con ++ctrl+c++.

## Dar formato y montar

Un RAID se usa como cualquier disco:

```bash
$ sudo mkfs.ext4 /dev/md0
$ sudo mkdir /mnt/raid1
$ sudo mount /dev/md0 /mnt/raid1
$ df -h /mnt/raid1
```

## Hacer el RAID permanente

Para que el RAID se monte con el mismo nombre al reiniciar hay que hacer dos cosas.

**1. Guardar la configuración del RAID** en `/etc/mdadm/mdadm.conf` y actualizar la imagen de arranque:

```bash
$ sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
$ sudo update-initramfs -u
```

En Red Hat / Rocky el fichero es `/etc/mdadm.conf` y la imagen de arranque se regenera con `sudo dracut -f`.

**2. Añadir el montaje a `/etc/fstab`**, usando el UUID del sistema de archivos:

```bash
$ sudo blkid /dev/md0
```

```text title="/etc/fstab"
UUID=el-uuid-de-md0   /mnt/raid1   ext4   defaults,nofail   0   2
```

La opción `nofail` hace que el sistema arranque aunque el RAID no esté disponible. Comprueba con `sudo mount -a`.

## Simular un fallo y reconstruir

Para practicar se puede marcar un disco como averiado:

```bash
$ sudo mdadm /dev/md0 --fail /dev/sdc         # marcar sdc como averiado
$ cat /proc/mdstat                             # [2/1] [U_]
$ sudo mdadm /dev/md0 --remove /dev/sdc        # sacarlo del RAID
```

Los datos siguen disponibles en `/mnt/raid1`. Ahora se añade un disco nuevo (en una máquina real sería el disco que ponemos en lugar del averiado):

```bash
$ sudo mdadm /dev/md0 --add /dev/sdd
$ watch cat /proc/mdstat                       # recovery = ...%
```

Cuando termina la reconstrucción, vuelve a estar `[2/2] [UU]`.

Si el RAID tiene un **disco de reserva**, al marcar un disco como averiado la reconstrucción empieza sola, usando el de reserva.

## Eliminar un RAID

```bash
$ sudo umount /mnt/raid1
$ sudo mdadm --stop /dev/md0
$ sudo mdadm --zero-superblock /dev/sdb /dev/sdc    # borra la información de RAID de los discos
```

Y quita las líneas de `/etc/mdadm/mdadm.conf` y `/etc/fstab`.

## Resumen de órdenes

| Orden | Para qué sirve |
|---|---|
| `mdadm --create /dev/md0 --level=1 --raid-devices=2 sdb sdc` | Crear un RAID |
| `cat /proc/mdstat` | Ver el estado de todos los RAID |
| `mdadm --detail /dev/md0` | Ver los detalles de un RAID |
| `mdadm --detail --scan` | Mostrar la configuración para `mdadm.conf` |
| `mdadm /dev/md0 --fail /dev/sdc` | Marcar un disco como averiado |
| `mdadm /dev/md0 --remove /dev/sdc` | Quitar un disco del RAID |
| `mdadm /dev/md0 --add /dev/sdd` | Añadir un disco (si falta uno, se reconstruye; si no, queda de reserva) |
| `mdadm --stop /dev/md0` | Detener un RAID |
| `mdadm --zero-superblock /dev/sdb` | Borrar la información de RAID de un disco |

## Ejercicios

Para estos ejercicios necesitas una máquina virtual con al menos cuatro discos de 1 GB sin usar (`sdb`, `sdc`, `sdd` y `sde`).

**1.** Instala `mdadm` y crea un RAID 1 `/dev/md0` con `sdb` y `sdc`. Comprueba su estado.

??? success "Solución"
    ```bash
    $ sudo apt install mdadm
    $ sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
    $ cat /proc/mdstat
    $ sudo mdadm --detail /dev/md0
    ```

**2.** Dale formato ext4, móntalo en `/mnt/raid1` y copia dentro el directorio `/etc`. Haz que se monte al arrancar y reinicia para comprobarlo.

??? success "Solución"
    ```bash
    $ sudo mkfs.ext4 /dev/md0
    $ sudo mkdir /mnt/raid1
    $ sudo mount /dev/md0 /mnt/raid1
    $ sudo cp -r /etc /mnt/raid1/
    $ sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
    $ sudo update-initramfs -u
    $ sudo blkid /dev/md0
    $ sudo nano /etc/fstab
    ```
    ```text
    UUID=el-uuid-de-md0  /mnt/raid1  ext4  defaults,nofail  0  2
    ```
    ```bash
    $ sudo mount -a
    $ sudo reboot
    $ df -h /mnt/raid1
    ```

**3.** Simula que se rompe `sdc`. Comprueba que el RAID funciona en modo degradado y que los datos siguen ahí. Después sustitúyelo por `sdd` y espera a que se reconstruya.

??? success "Solución"
    ```bash
    $ sudo mdadm /dev/md0 --fail /dev/sdc
    $ cat /proc/mdstat                     # [2/1] [U_]
    $ ls /mnt/raid1/etc                    # los datos siguen
    $ sudo mdadm /dev/md0 --remove /dev/sdc
    $ sudo mdadm /dev/md0 --add /dev/sdd
    $ watch cat /proc/mdstat               # hasta [2/2] [UU]
    ```

**4.** Añade `sde` al RAID 1 que ya tiene dos discos funcionando. ¿Qué papel tiene ese disco? Compruébalo con `mdadm --detail`.

??? success "Solución"
    ```bash
    $ sudo mdadm /dev/md0 --add /dev/sde
    $ sudo mdadm --detail /dev/md0
    ```
    Como el RAID ya tiene sus 2 discos activos, `sde` queda como **disco de reserva** (*spare*). Si falla un disco, se usará automáticamente.

**5.** Elimina el RAID por completo y deja los discos limpios. Después crea un RAID 5 `/dev/md1` con `sdb`, `sdc` y `sdd`. ¿Qué tamaño tiene?

??? success "Solución"
    ```bash
    $ sudo umount /mnt/raid1
    $ sudo mdadm --stop /dev/md0
    $ sudo mdadm --zero-superblock /dev/sdb /dev/sdc /dev/sdd /dev/sde
    $ sudo nano /etc/mdadm/mdadm.conf     # borra la línea ARRAY de md0
    $ sudo nano /etc/fstab                # borra la línea de /mnt/raid1
    $ sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
    $ lsblk /dev/md1
    ```
    Tiene unos 2 GB: (3 − 1) × 1 GB.
