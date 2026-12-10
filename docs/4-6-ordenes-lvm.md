# 4.6 Órdenes de LVM

## Instalación

```bash
$ sudo apt install lvm2          # Debian / Ubuntu (Ubuntu Server ya lo trae)
$ sudo dnf install lvm2          # Red Hat / Rocky
```

Las órdenes de LVM siguen un patrón fácil de recordar: empiezan por **`pv`**, **`vg`** o **`lv`** según el nivel, seguido de lo que hacen (`create`, `display`, `extend`, `remove`...).

| Acción | Volúmenes físicos | Grupos de volúmenes | Volúmenes lógicos |
|---|---|---|---|
| Crear | `pvcreate` | `vgcreate` | `lvcreate` |
| Ver resumen | `pvs` | `vgs` | `lvs` |
| Ver detalles | `pvdisplay` | `vgdisplay` | `lvdisplay` |
| Ampliar | `pvresize` | `vgextend` | `lvextend` |
| Reducir | `pvresize` | `vgreduce` | `lvreduce` |
| Cambiar tamaño | `pvresize` | | `lvresize` |
| Eliminar | `pvremove` | `vgremove` | `lvremove` |
| Buscar en los discos | `pvscan` | `vgscan` | `lvscan` |

Además, `lvmdiskscan` lista todos los discos y particiones que se pueden usar con LVM.

## 1. Crear volúmenes físicos (PV)

Un disco o una partición se prepara para LVM con `pvcreate`:

```bash
$ sudo pvcreate /dev/sdb /dev/sdc
  Physical volume "/dev/sdb" successfully created.
  Physical volume "/dev/sdc" successfully created.
$ sudo pvs
  PV         VG  Fmt  Attr PSize PFree
  /dev/sdb       lvm2 ---  1,00g 1,00g
  /dev/sdc       lvm2 ---  1,00g 1,00g
```

La columna `VG` está vacía porque todavía no pertenecen a ningún grupo.

!!! tip "Discos o particiones"
    Se puede usar el disco entero (`/dev/sdb`) o una partición (`/dev/sdb1`). Si usas una partición, en `fdisk` puedes poner su tipo como *Linux LVM* para que quede claro para qué sirve.

## 2. Crear el grupo de volúmenes (VG)

```bash
$ sudo vgcreate datos /dev/sdb /dev/sdc
  Volume group "datos" successfully created
$ sudo vgs
  VG    #PV #LV #SN Attr   VSize VFree
  datos   2   0   0 wz--n- 1,99g 1,99g
```

El grupo `datos` tiene 2 volúmenes físicos (`#PV`), ningún volumen lógico (`#LV`) y casi 2 GB libres (`VFree`).

Con `vgdisplay` se ven más detalles, entre ellos el tamaño del extent y cuántos hay libres:

```bash
$ sudo vgdisplay datos
  ...
  PE Size               4,00 MiB
  Total PE              510
  Alloc PE / Size       0 / 0
  Free  PE / Size       510 / 1,99 GiB
```

## 3. Crear volúmenes lógicos (LV)

```bash
$ sudo lvcreate -L 500M -n lvweb datos        # 500 MB
$ sudo lvcreate -l 100 -n lvlogs datos        # 100 extents (400 MiB)
$ sudo lvcreate -l 100%FREE -n lvhome datos   # todo el espacio libre que queda
```

| Opción | Significado |
|---|---|
| `-L tamaño` | Tamaño con unidades: `M` (megas, por defecto), `G` (gigas), `T` (teras) |
| `-l número` | Tamaño en **extents**. También admite porcentajes: `50%VG` (del grupo), `100%FREE` (del espacio libre) |
| `-n nombre` | Nombre del volumen lógico |

Al final se indica el grupo del que se toma el espacio.

```bash
$ sudo lvs
  LV     VG    Attr       LSize
  lvhome datos -wi-a----- 1,10g
  lvlogs datos -wi-a----- 400,00m
  lvweb  datos -wi-a----- 500,00m
```

## 4. Usar los volúmenes lógicos

Cada volumen lógico aparece como un dispositivo con **dos nombres** equivalentes:

- `/dev/GRUPO/VOLUMEN`, por ejemplo `/dev/datos/lvhome`.
- `/dev/mapper/GRUPO-VOLUMEN`, por ejemplo `/dev/mapper/datos-lvhome`.

Se usan como cualquier partición: se les da formato y se montan.

```bash
$ sudo mkfs.ext4 /dev/datos/lvweb
$ sudo mkdir /srv/web
$ sudo mount /dev/datos/lvweb /srv/web
$ df -h /srv/web
```

Para montarlos al arrancar, en `/etc/fstab` se puede usar el nombre del volumen (no cambia aunque cambie el orden de los discos) o el UUID:

```text title="/etc/fstab"
/dev/datos/lvweb   /srv/web   ext4   defaults   0   2
```

## Ver la información

```bash
$ sudo pvs ; sudo vgs ; sudo lvs           # resumen de cada nivel
$ sudo pvdisplay /dev/sdb                  # detalles de un volumen físico
$ sudo vgdisplay datos                     # detalles de un grupo
$ sudo lvdisplay /dev/datos/lvweb          # detalles de un volumen lógico
$ lsblk                                    # árbol con discos y volúmenes
```

## Eliminar

Se elimina en orden inverso al de creación: primero los volúmenes lógicos, después el grupo y por último los volúmenes físicos.

```bash
$ sudo umount /srv/web
$ sudo lvremove /dev/datos/lvweb           # pide confirmación
$ sudo vgremove datos                      # elimina el grupo y los LV que queden
$ sudo pvremove /dev/sdb /dev/sdc
```

!!! danger
    `lvremove` y `vgremove` borran los datos de los volúmenes. Quita también sus líneas de `/etc/fstab`, o el sistema dará un error al arrancar.

## Ejercicios

Para estos ejercicios necesitas una máquina virtual con tres discos de 1 GB sin usar (`sdb`, `sdc` y `sdd`). Si los usaste en un RAID, elimínalo antes.

**1.** Instala `lvm2` y convierte `sdb` y `sdc` en volúmenes físicos. Comprueba el resultado.

??? success "Solución"
    ```bash
    $ sudo apt install lvm2
    $ sudo pvcreate /dev/sdb /dev/sdc
    $ sudo pvs
    ```

**2.** Crea el grupo de volúmenes `vgdatos` con los dos volúmenes físicos. ¿Cuál es su tamaño? ¿Cuántos extents tiene y de qué tamaño?

??? success "Solución"
    ```bash
    $ sudo vgcreate vgdatos /dev/sdb /dev/sdc
    $ sudo vgs
    $ sudo vgdisplay vgdatos
    ```
    Unos 2 GB, con extents de 4 MiB (unos 510 en total).

**3.** Crea en `vgdatos` estos volúmenes lógicos: `lvdocs` de 800 MB, `lvfotos` de 100 extents y `lvvideos` con todo el espacio que quede. ¿Qué tamaño tiene cada uno?

??? success "Solución"
    ```bash
    $ sudo lvcreate -L 800M -n lvdocs vgdatos
    $ sudo lvcreate -l 100 -n lvfotos vgdatos
    $ sudo lvcreate -l 100%FREE -n lvvideos vgdatos
    $ sudo lvs
    ```
    `lvdocs`: 800 MiB. `lvfotos`: 100 × 4 = 400 MiB. `lvvideos`: lo que queda (unos 840 MiB).

**4.** Da formato ext4 a `lvdocs` y móntalo en `/datos/docs` de forma permanente. Comprueba con `lsblk` cómo queda el árbol de dispositivos.

??? success "Solución"
    ```bash
    $ sudo mkfs.ext4 /dev/vgdatos/lvdocs
    $ sudo mkdir -p /datos/docs
    $ sudo nano /etc/fstab
    ```
    ```text
    /dev/vgdatos/lvdocs  /datos/docs  ext4  defaults  0  2
    ```
    ```bash
    $ sudo mount -a
    $ lsblk
    ```
    En `lsblk`, debajo de `sdb` (y de `sdc` si ocupa espacio en los dos) aparece `vgdatos-lvdocs` con tipo `lvm` y su punto de montaje.

**5.** ¿Qué dos rutas puedes usar para referirte a `lvfotos`? Compruébalo con `ls -l`.

??? success "Solución"
    ```bash
    $ ls -l /dev/vgdatos/lvfotos /dev/mapper/vgdatos-lvfotos
    ```
    Las dos son enlaces simbólicos al mismo dispositivo (`/dev/dm-1` o similar).

**6.** Elimina el volumen `lvvideos`. ¿Cuánto espacio libre queda en el grupo?

??? success "Solución"
    ```bash
    $ sudo lvremove /dev/vgdatos/lvvideos
    $ sudo vgs
    ```
    Vuelve a quedar libre el espacio que ocupaba (unos 840 MiB).
