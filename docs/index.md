# Tema 4 · Gestión del almacenamiento en Linux

Con el particionado tradicional, el espacio de cada partición se decide al instalar y después es difícil cambiarlo. Además, si un disco se estropea, se pierde todo lo que tenía. En este tema veremos dos tecnologías que resuelven estos problemas y que se usan en casi cualquier servidor:

- En la **Parte 1** veremos **RAID**, que agrupa varios discos para ganar **rendimiento** y, sobre todo, **tolerancia a fallos**: si se rompe un disco, los datos siguen disponibles.
- En la **Parte 2** veremos **LVM**, que permite repartir el espacio de varios discos de forma **flexible**: crear volúmenes, ampliarlos o reducirlos sin reinstalar, e incluso hacer instantáneas para copias de seguridad.

Todo se puede practicar en una máquina virtual (Ubuntu Server, por ejemplo) añadiéndole varios discos virtuales pequeños.

## Contenidos

### Parte 1 · RAID

| Apartado | Contenido |
|---|---|
| [4.1 Discos y particiones en Linux](4-1-discos.md) | Nombres de los discos, `lsblk`, `blkid`, `fdisk`, `mkfs`, `mount` y `/etc/fstab` |
| [4.2 Qué es RAID](4-2-raid.md) | Concepto, *striping*, *mirroring* y paridad, RAID por hardware y por software, RAID no es una copia de seguridad |
| [4.3 Niveles de RAID](4-3-niveles-raid.md) | RAID 0, 1, 5, 6, 0+1 y 10, capacidad útil, discos mínimos, discos de reserva y recomendaciones |
| [4.4 RAID por software con mdadm](4-4-mdadm.md) | Crear un RAID, `/proc/mdstat`, montar y hacer permanente, simular un fallo y reconstruir |

### Parte 2 · LVM

| Apartado | Contenido |
|---|---|
| [4.5 Qué es LVM](4-5-lvm.md) | Volúmenes físicos (PV), grupos de volúmenes (VG), volúmenes lógicos (LV) y *extents* |
| [4.6 Órdenes de LVM](4-6-ordenes-lvm.md) | `pvcreate`, `vgcreate`, `lvcreate`, órdenes para ver y eliminar, rutas de los volúmenes |
| [4.7 Redimensionar volúmenes](4-7-redimensionar.md) | Ampliar un grupo, ampliar y reducir volúmenes lógicos y sus sistemas de archivos, `pvmove` |
| [4.8 Instantáneas (snapshots)](4-8-snapshots.md) | Qué es una instantánea, crearla, usarla para una copia de seguridad, restaurar y eliminar |

## Cómo usar estos apuntes

- Los bloques de código que empiezan por `$` son comandos para escribir en la terminal; **no copies el `$`**. Casi todos necesitan `sudo`.
- Cada apartado termina con **ejercicios**. La solución está plegada: intenta resolverlo antes de abrirla.
- Para ver todas las opciones de un comando usa siempre el manual: `man comando` (sal con ++q++).

!!! danger "Trabaja siempre en una máquina virtual"
    Estos comandos borran el contenido de los discos que les indiques. Practica en una máquina virtual con discos añadidos para ello y comprueba siempre con `lsblk` qué disco vas a usar antes de ejecutar nada.

!!! info "Preparar la máquina virtual"
    En VirtualBox, con la máquina apagada, ve a **Configuración → Almacenamiento**, selecciona el controlador SATA y añade varios discos nuevos (por ejemplo, cuatro de 1 GB). Al arrancar aparecerán como `/dev/sdb`, `/dev/sdc`, `/dev/sdd`...
