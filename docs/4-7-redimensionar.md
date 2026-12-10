# 4.7 Redimensionar volúmenes

La gran ventaja de LVM es que el espacio se puede **cambiar después**. En este apartado veremos cómo ampliar un grupo con un disco nuevo, cómo ampliar y reducir volúmenes lógicos y cómo retirar un disco de un grupo.

## Volumen lógico y sistema de archivos: dos tamaños

Un volumen lógico formateado tiene **dos tamaños**: el del **volumen** (el "contenedor") y el del **sistema de archivos** que hay dentro. Al redimensionar hay que cambiar **los dos**, y en el orden correcto:

- Para **ampliar**: primero el volumen, después el sistema de archivos.
- Para **reducir**: primero el sistema de archivos, después el volumen.

Si se reduce el volumen sin reducir antes el sistema de archivos, se pierden datos.

!!! tip "La opción `-r`"
    `lvextend`, `lvreduce` y `lvresize` tienen la opción **`-r`** (`--resizefs`), que redimensiona a la vez el volumen y su sistema de archivos, en el orden correcto. Es la forma más segura de hacerlo.

## Ampliar un grupo de volúmenes

Si un grupo se queda sin espacio, se le añade un disco nuevo:

```bash
$ sudo pvcreate /dev/sdd
$ sudo vgextend datos /dev/sdd
$ sudo vgs                       # VFree ha aumentado
```

## Ampliar un volumen lógico

Primero se comprueba que el grupo tiene espacio libre:

```bash
$ sudo vgs datos
  VG    #PV #LV #SN Attr   VSize VFree
  datos   3   2   0 wz--n- 2,99g 1,20g
```

Después se amplía el volumen y su sistema de archivos. Se puede hacer **con el volumen montado y en uso**:

```bash
# Ampliar en 500 MB, volumen y sistema de archivos a la vez
$ sudo lvextend -r -L +500M /dev/datos/lvhome

# Dejarlo exactamente en 2 GB
$ sudo lvextend -r -L 2G /dev/datos/lvhome

# Darle todo el espacio libre del grupo
$ sudo lvextend -r -l +100%FREE /dev/datos/lvhome
```

Fíjate en la diferencia: `-L +500M` **suma** 500 MB al tamaño actual; `-L 2G` deja el volumen **en** 2 GB.

Si no se usa `-r`, hay que ampliar el sistema de archivos después, con la orden que corresponda a su tipo:

| Sistema de archivos | Orden para ampliarlo | ¿En caliente (montado)? |
|---|---|---|
| ext2, ext3, ext4 | `resize2fs /dev/datos/lvhome` | Sí |
| XFS | `xfs_growfs /punto/de/montaje` | Sí (**debe** estar montado) |

```bash
$ sudo lvextend -L +500M /dev/datos/lvhome
$ sudo resize2fs /dev/datos/lvhome
$ df -h /home
```

## Reducir un volumen lógico

Reducir es más delicado:

- **Solo se puede con ext2/3/4**. **XFS no se puede reducir**: habría que hacer una copia, crear un volumen más pequeño y restaurar.
- El sistema de archivos ext4 **debe estar desmontado** para reducirlo.
- El nuevo tamaño tiene que ser **mayor que lo que ocupan los datos**.

!!! danger "Haz una copia antes de reducir"
    Un error al reducir un volumen hace perder datos. Antes de hacerlo, copia la información importante.

### Con la opción -r (recomendado)

```bash
$ sudo umount /srv/web
$ sudo lvreduce -r -L 300M /dev/datos/lvweb
$ sudo mount /srv/web
```

`lvreduce -r` comprueba el sistema de archivos, lo reduce y después reduce el volumen.

### Paso a paso

```bash
$ sudo umount /srv/web
$ sudo e2fsck -f /dev/datos/lvweb            # comprobar el sistema de archivos (obligatorio)
$ sudo resize2fs /dev/datos/lvweb 300M       # 1º reducir el sistema de archivos
$ sudo lvreduce -L 300M /dev/datos/lvweb     # 2º reducir el volumen al MISMO tamaño
$ sudo mount /srv/web
$ df -h /srv/web
```

!!! info "¿Y si es la raíz o /home?"
    Un volumen que no se puede desmontar porque el sistema lo está usando (como `/`) solo se puede reducir arrancando desde un *live* USB o en modo rescate. Con los sistemas antiguos (SysVinit) se usaba `telinit 1` para pasar a modo monousuario; con systemd el equivalente es `systemctl rescue`.

## Retirar un disco de un grupo

Para quitar un disco de un grupo (por ejemplo, porque se va a sustituir), primero hay que **mover sus datos** a los otros discos del grupo con `pvmove`. Los demás discos deben tener espacio libre suficiente.

```bash
$ sudo pvs                          # ver cuánto ocupa el disco
$ sudo pvmove /dev/sdb              # mover sus extents a otros discos del grupo
$ sudo vgreduce datos /dev/sdb      # sacar el disco del grupo
$ sudo pvremove /dev/sdb            # quitarle la marca de LVM
```

`pvmove` funciona con los volúmenes montados y en uso, y puede tardar.

## Resumen

| Quiero... | Orden |
|---|---|
| Añadir un disco a un grupo | `pvcreate /dev/sdd` y `vgextend datos /dev/sdd` |
| Ampliar un LV y su sistema de archivos | `lvextend -r -L +1G /dev/datos/lv` |
| Darle a un LV todo el espacio libre | `lvextend -r -l +100%FREE /dev/datos/lv` |
| Ampliar solo un ext4 | `resize2fs /dev/datos/lv` |
| Ampliar solo un XFS | `xfs_growfs /punto/de/montaje` |
| Reducir un LV con ext4 | desmontar y `lvreduce -r -L 1G /dev/datos/lv` |
| Quitar un disco de un grupo | `pvmove /dev/sdb`, `vgreduce datos /dev/sdb` y `pvremove /dev/sdb` |

## Ejercicios

Parte del grupo `vgdatos` (con `sdb` y `sdc`) y el volumen `lvdocs` montado en `/datos/docs` del apartado anterior. Si no los tienes, créalos de nuevo.

**1.** Crea un fichero de 200 MB en `/datos/docs` con `sudo fallocate -l 200M /datos/docs/grande.bin`. Amplía `lvdocs` en 300 MB y su sistema de archivos a la vez, sin desmontarlo. Compruébalo con `df -h`.

??? success "Solución"
    ```bash
    $ sudo fallocate -l 200M /datos/docs/grande.bin
    $ df -h /datos/docs
    $ sudo lvextend -r -L +300M /dev/vgdatos/lvdocs
    $ df -h /datos/docs
    ```
    El tamaño aumenta unos 300 MB y el fichero sigue ahí.

**2.** Repite la ampliación, ahora en dos pasos (primero el volumen y después el sistema de archivos). ¿Qué ves en `df -h` entre un paso y otro?

??? success "Solución"
    ```bash
    $ sudo lvextend -L +100M /dev/vgdatos/lvdocs
    $ df -h /datos/docs                  # todavía no ha cambiado
    $ sudo resize2fs /dev/vgdatos/lvdocs
    $ df -h /datos/docs                  # ahora sí
    ```
    `df` muestra el tamaño del **sistema de archivos**. Hasta que no se ejecuta `resize2fs`, el volumen es más grande pero el sistema de archivos no lo aprovecha.

**3.** El grupo se ha quedado sin espacio. Añádele el disco `sdd` y dale a `lvdocs` todo el espacio libre.

??? success "Solución"
    ```bash
    $ sudo pvcreate /dev/sdd
    $ sudo vgextend vgdatos /dev/sdd
    $ sudo lvextend -r -l +100%FREE /dev/vgdatos/lvdocs
    $ sudo vgs ; df -h /datos/docs
    ```

**4.** Reduce `lvdocs` a 600 MB sin perder el fichero `grande.bin`.

??? success "Solución"
    ```bash
    $ sudo umount /datos/docs
    $ sudo lvreduce -r -L 600M /dev/vgdatos/lvdocs
    $ sudo mount /datos/docs
    $ df -h /datos/docs ; ls -l /datos/docs
    ```

**5.** ¿Qué pasaría si intentaras reducir `lvdocs` a 100 MB? ¿Y si lvdocs tuviera un sistema de archivos XFS?

??? success "Solución"
    A 100 MB no se puede: ocupa más (el fichero tiene 200 MB). `resize2fs` (o `lvreduce -r`) da un error y no hace nada. Si se redujera el volumen sin reducir antes el sistema de archivos, se perderían los datos. Con XFS no se puede reducir de ninguna manera: solo ampliar.

**6.** Saca el disco `sdb` del grupo `vgdatos` sin perder datos.

??? success "Solución"
    ```bash
    $ sudo pvs                         # comprueba que sdc y sdd tienen sitio para lo que hay en sdb
    $ sudo pvmove /dev/sdb
    $ sudo vgreduce vgdatos /dev/sdb
    $ sudo pvremove /dev/sdb
    $ sudo pvs
    ```
