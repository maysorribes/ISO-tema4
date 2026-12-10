# 4.8 Instantáneas (snapshots)

Para hacer una copia de seguridad coherente de un volumen, lo ideal sería que nadie lo modificara mientras se copia. Pero en un servidor no siempre se puede parar el servicio. LVM lo resuelve con las **instantáneas**.

## Qué es una instantánea

Una **instantánea** (*snapshot*) es un volumen lógico especial que muestra el contenido de otro volumen **tal como estaba en el momento en que se creó**, aunque el original siga cambiando. Se crea en un instante y **no hace falta desmontar** el original.

No es una copia completa: al principio la instantánea no ocupa casi nada. Cada vez que se modifica un bloque del volumen original, LVM guarda **antes** en la instantánea el bloque antiguo. Así, la instantánea solo necesita espacio para **los cambios** que se hagan mientras exista. Esta técnica se llama *copy-on-write* (copiar al escribir).

!!! warning "Si la instantánea se llena, se pierde"
    El tamaño que se le da a la instantánea es el espacio para guardar cambios. Si el original cambia más de lo que cabe, la instantánea queda **inválida** y ya no sirve. Hay que darle tamaño suficiente para los cambios que se esperen mientras se usa, y no dejarla creada más tiempo del necesario.

## Crear una instantánea

```bash
$ sudo lvcreate -s -L 200M -n snap_home /dev/datos/lvhome
  Logical volume "snap_home" created.
```

| Opción | Significado |
|---|---|
| `-s` (`--snapshot`) | Crear una instantánea |
| `-L 200M` (`--size`) | Espacio para guardar los cambios |
| `-n snap_home` | Nombre de la instantánea |
| `/dev/datos/lvhome` | Volumen del que se hace la instantánea |

El grupo de volúmenes debe tener **espacio libre** para la instantánea: el espacio se toma del **grupo** (`datos`), no del volumen original.

```bash
$ sudo lvs
  LV        VG    Attr       LSize   Origin  Data%
  lvhome    datos owi-aos--- 1,00g
  snap_home datos swi-a-s--- 200,00m lvhome  0,01
```

- `Origin`: de qué volumen es la instantánea.
- `Data%`: cuánto espacio de cambios lleva usado. Si llega al 100 %, la instantánea se invalida.

## Usar la instantánea para una copia de seguridad

El procedimiento habitual es:

1. Crear la instantánea del volumen.
2. Montarla, **en solo lectura**, en un directorio.
3. Copiar su contenido a otro sitio (un disco externo, otro servidor...).
4. Desmontarla.
5. Eliminarla.

```bash
$ sudo lvcreate -s -L 200M -n snap_home /dev/datos/lvhome
$ sudo mkdir -p /mnt/snap
$ sudo mount -o ro /dev/datos/snap_home /mnt/snap
$ sudo tar -czf /backup/home-$(date +%F).tar.gz -C /mnt/snap .
$ sudo umount /mnt/snap
$ sudo lvremove /dev/datos/snap_home
```

Mientras tanto, los usuarios pueden seguir trabajando en `/home`: la copia tendrá los ficheros tal como estaban al crear la instantánea.

!!! info "XFS"
    Si el volumen tiene XFS, la instantánea tiene el mismo identificador (UUID) que el original y no se puede montar a la vez sin añadir la opción `nouuid`: `mount -o ro,nouuid ...`.

## Volver al estado de la instantánea

Una instantánea también sirve como "punto de restauración": antes de un cambio arriesgado (una actualización, una prueba), se crea una instantánea; si algo sale mal, se **fusiona** con el original para volver atrás:

```bash
$ sudo umount /home                                # el original debe estar desmontado
$ sudo lvconvert --merge /dev/datos/snap_home
$ sudo mount /home
```

Al terminar la fusión, el volumen original vuelve a estar como cuando se hizo la instantánea, y la instantánea desaparece.

## Ejercicios

Parte de un volumen lógico con ext4 montado en un directorio, por ejemplo `lvdocs` en `/datos/docs` del grupo `vgdatos`. El grupo debe tener al menos 200 MB libres (`sudo vgs`).

**1.** Crea en `/datos/docs` los ficheros `uno.txt` y `dos.txt` con algún texto. Después crea una instantánea de `lvdocs` de 100 MB llamada `snap_docs` y comprueba con `lvs` que existe.

??? success "Solución"
    ```bash
    $ echo "Primera versión" | sudo tee /datos/docs/uno.txt
    $ echo "Otro fichero" | sudo tee /datos/docs/dos.txt
    $ sudo lvcreate -s -L 100M -n snap_docs /dev/vgdatos/lvdocs
    $ sudo lvs
    ```

**2.** Modifica `uno.txt`, borra `dos.txt` y crea `tres.txt` en el volumen original. Monta la instantánea en solo lectura en `/mnt/snap` y compara su contenido con el original.

??? success "Solución"
    ```bash
    $ echo "Segunda versión" | sudo tee /datos/docs/uno.txt
    $ sudo rm /datos/docs/dos.txt
    $ sudo touch /datos/docs/tres.txt
    $ sudo mkdir -p /mnt/snap
    $ sudo mount -o ro /dev/vgdatos/snap_docs /mnt/snap
    $ ls /datos/docs /mnt/snap
    $ cat /datos/docs/uno.txt /mnt/snap/uno.txt
    ```
    La instantánea tiene `uno.txt` con el texto antiguo y `dos.txt`, y no tiene `tres.txt`: muestra el volumen como estaba al crearla.

**3.** Haz una copia de seguridad comprimida de la instantánea en `/root/docs.tar.gz`. Después desmonta y elimina la instantánea.

??? success "Solución"
    ```bash
    $ sudo tar -czf /root/docs.tar.gz -C /mnt/snap .
    $ sudo tar -tzf /root/docs.tar.gz
    $ sudo umount /mnt/snap
    $ sudo lvremove /dev/vgdatos/snap_docs
    ```

**4.** Crea otra instantánea de 20 MB. Escribe en el original un fichero de 50 MB y mira con `lvs` qué le pasa a la instantánea. ¿Por qué?

??? success "Solución"
    ```bash
    $ sudo lvcreate -s -L 20M -n snap_peque /dev/vgdatos/lvdocs
    $ sudo dd if=/dev/urandom of=/datos/docs/grande.bin bs=1M count=50
    $ sudo lvs
    ```
    `Data%` llega al 100 % y la instantánea queda inválida (LVM avisa de que no se puede usar). Para guardar los bloques antiguos hacían falta 50 MB y solo tenía 20 MB. Elimínala con `sudo lvremove /dev/vgdatos/snap_peque`.

**5.** Crea una instantánea `antes_cambios`. Borra todo el contenido de `/datos/docs` y recupéralo fusionando la instantánea con el original.

??? success "Solución"
    ```bash
    $ sudo lvcreate -s -L 100M -n antes_cambios /dev/vgdatos/lvdocs
    $ sudo rm -rf /datos/docs/*
    $ sudo umount /datos/docs
    $ sudo lvconvert --merge /dev/vgdatos/antes_cambios
    $ sudo mount /datos/docs
    $ ls /datos/docs
    ```
