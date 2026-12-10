# 4.5 Qué es LVM

## El problema del particionado tradicional

Al instalar un sistema hay que decidir cuánto espacio damos a cada partición: tanto para `/`, tanto para `/home`, tanto para la *swap*... ¿Y si dentro de un año nos quedamos sin espacio en `/home` y en `/` sobra?

Con particiones normales, las opciones son malas: redimensionar con herramientas como `gparted` (con el sistema parado y riesgo de perder datos), o añadir un disco nuevo y montarlo en otro directorio, con lo que los datos quedan repartidos.

La solución es **LVM**.

## Qué es LVM

**LVM** (*Logical Volume Manager*, gestor de volúmenes lógicos) es una capa que se pone **entre los discos y los sistemas de archivos**. En lugar de crear sistemas de archivos directamente sobre particiones, se crean sobre **volúmenes lógicos**, que son mucho más flexibles:

- Se pueden **ampliar y reducir** después de crearlos, en muchos casos sin desmontarlos y sin parar el sistema.
- Se pueden **añadir discos** a un grupo y repartir su espacio entre los volúmenes como si todo fuera un único disco.
- Un volumen puede ocupar espacio de **varios discos** a la vez.
- Se pueden hacer **instantáneas** (*snapshots*) de un volumen para copias de seguridad.

Ubuntu, Rocky y la mayoría de distribuciones de servidor ofrecen usar LVM al instalar, y en muchas es la opción por defecto.

## Los tres niveles de LVM

LVM trabaja en tres niveles:

| Nivel | Nombre | Qué es | Ejemplo |
|---|---|---|---|
| 1 | **Volumen físico** (PV, *Physical Volume*) | Un disco o una partición preparados para LVM. Es donde se guardan los datos realmente | `/dev/sdb`, `/dev/sdc1` |
| 2 | **Grupo de volúmenes** (VG, *Volume Group*) | La unión de uno o varios volúmenes físicos. Es una "bolsa" de espacio que se ve como un solo disco | `datos` |
| 3 | **Volumen lógico** (LV, *Logical Volume*) | Un trozo del espacio del grupo. Es lo que se formatea y se monta, como si fuera una partición | `lvhome` montado en `/home` |

```text
  Sistemas de archivos     /           /home         swap
                           │             │             │
  Volúmenes lógicos (LV)  lvraiz      lvhome      lvswap      (espacio libre)
                       ┌───┴─────────────┴─────────────┴──────────────┴───┐
  Grupo de volúmenes   │                      vg1                         │
  (VG)                 └──────────┬──────────────────────────┬────────────┘
  Volúmenes físicos (PV)      /dev/sda2                   /dev/sdb
```

El orden para usar LVM es siempre el mismo: primero se crean los **volúmenes físicos**, después el **grupo de volúmenes** y por último los **volúmenes lógicos**.

## Extents: cómo se reparte el espacio

LVM divide el espacio en trozos de tamaño fijo:

- Cada volumen físico se divide en **PE** (*Physical Extents*, extensiones físicas). Por defecto miden **4 MiB**.
- Cada volumen lógico se divide en **LE** (*Logical Extents*, extensiones lógicas), del mismo tamaño que los PE de su grupo.

Cada LE de un volumen lógico corresponde a un PE de algún volumen físico. Crear un volumen lógico de 1 GiB es, en realidad, reservar 256 extents de 4 MiB del grupo, que pueden estar en cualquiera de sus discos.

!!! example "Ejemplo"
    Un grupo `vg1` está formado por `PV1` (800 MiB = 200 extents) y `PV2` (400 MiB = 100 extents): en total, 300 extents. Creamos `LV1` de 250 extents (1000 MiB) y `LV2` de 50 extents (200 MiB). `LV1` ocupa más que cualquiera de los dos discos: LVM usa extents de los dos.

## LVM y RAID

LVM no sustituye a RAID: se ocupa de la **flexibilidad**, no de la **tolerancia a fallos**. Un volumen lógico repartido entre dos discos se pierde si se rompe cualquiera de ellos.

Lo habitual en un servidor es **combinar los dos**: se crea un RAID con `mdadm` (por ejemplo, `/dev/md0`) y se usa como volumen físico de LVM. Así se tiene a la vez seguridad (RAID) y flexibilidad (LVM).

```text
  /home, /var...    →  volúmenes lógicos (LVM)
  vg_datos          →  grupo de volúmenes (LVM)
  /dev/md0          →  volumen físico = RAID 1 o RAID 5 (mdadm)
  sdb, sdc, sdd     →  discos
```

!!! info "RAID dentro de LVM"
    LVM también puede crear por sí mismo volúmenes en espejo o con paridad (`lvcreate --type raid1`, `--type raid5`), usando por debajo el mismo código del kernel que `mdadm`. En este curso haremos el RAID con `mdadm` y usaremos LVM encima, que es la forma más extendida.

## Ejercicios

**1.** Ordena de abajo arriba y explica qué es cada uno: volumen lógico, disco, grupo de volúmenes, sistema de archivos, volumen físico.

??? success "Solución"
    Disco → volumen físico (el disco o partición preparado para LVM) → grupo de volúmenes (la unión de los volúmenes físicos) → volumen lógico (un trozo del grupo, que hace de partición) → sistema de archivos (el formato que se le da al volumen lógico para guardar ficheros).

**2.** Un grupo de volúmenes tiene dos discos de 10 GB. ¿Se puede crear un volumen lógico de 15 GB? ¿Y uno de 25 GB? Razónalo.

??? success "Solución"
    De 15 GB sí: el grupo tiene 20 GB y el volumen lógico puede usar extents de los dos discos. De 25 GB no: es más espacio del que tiene el grupo. Habría que añadir otro disco al grupo.

**3.** Con extents de 4 MiB, ¿cuántos extents ocupa un volumen lógico de 2 GiB? ¿Y uno de 500 MiB?

??? success "Solución"
    2 GiB = 2048 MiB → 2048 / 4 = **512** extents. 500 MiB → 500 / 4 = **125** extents.

**4.** Un compañero dice que, como su servidor usa LVM con tres discos, si se rompe uno no pierde nada. ¿Tiene razón? ¿Qué le recomendarías?

??? success "Solución"
    No. LVM no tiene tolerancia a fallos: si un volumen lógico tiene extents en el disco que se rompe, se pierde. Le recomendaría crear primero un RAID (por ejemplo, RAID 5 con los tres discos) y usar el RAID como volumen físico de LVM.

**5.** Mira si tu máquina virtual usa LVM. ¿Qué te indica la salida de `lsblk`?

??? success "Solución"
    ```bash
    $ lsblk
    $ sudo lvs
    ```
    Si en `lsblk` aparecen dispositivos de tipo `lvm` (por ejemplo, `ubuntu--vg-ubuntu--lv` montado en `/`), el sistema se instaló con LVM. Ubuntu Server lo hace por defecto.
