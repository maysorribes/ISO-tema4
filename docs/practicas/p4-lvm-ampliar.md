# Práctica 4 · Ampliar un volumen lógico (opcional avanzada)

[Descargar el enunciado en PDF](pdf/UT4_P4_Ampliar_LVM.pdf){ .md-button .md-button--primary }

| | |
|---|---|
| **Material de lectura** | Apartado [4.7 Redimensionar volúmenes](../4-7-redimensionar.md) |
| **Entorno** | La máquina virtual de la Práctica 3, con el volumen `lv1` montado en `/mnt/volumen1` |
| **Entrega** | `UT4_P4_Apellido_Nombre.pdf` |

## Objetivo

Aumentar la capacidad del volumen lógico `lv1` de la Práctica 3 añadiendo un disco nuevo al grupo de volúmenes, sin perder los datos que contiene.

## Qué hay que entregar

Una memoria en PDF con los **comandos** (como texto), las **capturas** de cada paso, en las que se vea el *prompt* con tu usuario, y una **explicación** de lo que hace cada orden.

## Pasos

1. Antes de empezar, muestra el tamaño actual de `lv1` y el espacio de su sistema de archivos (`lvs`, `df -h /mnt/volumen1`) y comprueba que el archivo `prueba1.txt` sigue en `/mnt/volumen1`.
2. Con la máquina apagada, inserta en VirtualBox un **disco nuevo de 5 GB**.
3. Prepara el disco nuevo para LVM y **añádelo al grupo de volúmenes `vg1`**. Muestra cómo ha cambiado el espacio libre del grupo.
4. **Extiende el volumen lógico `lv1`** para que haga uso del espacio del disco nuevo, y amplía también su sistema de archivos.
5. Comprueba el resultado: el nuevo tamaño de `lv1` (`lvs`, `lvdisplay`), el espacio disponible en `/mnt/volumen1` (`df -h`) y que `prueba1.txt` sigue ahí.

**Preguntas:**

- ¿Has tenido que desmontar el volumen para ampliarlo? ¿Por qué?
- ¿Qué habría pasado si hubieras ampliado el volumen lógico pero no su sistema de archivos? ¿Qué mostraría `df -h`?
- Ahora `lv1` tiene datos repartidos entre varios discos. ¿Qué pasaría si se rompiera uno de ellos? ¿Cómo podrías evitarlo?
