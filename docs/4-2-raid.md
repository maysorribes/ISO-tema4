# 4.2 Qué es RAID

**RAID** (*Redundant Array of Independent Disks*, matriz redundante de discos independientes) es un grupo de discos que trabajan juntos como si fueran **una sola unidad de almacenamiento**. Según cómo se organicen, el conjunto consigue:

- **Más rendimiento**, porque lee y escribe en varios discos a la vez.
- **Tolerancia a fallos**, porque si se rompe un disco los datos siguen disponibles y el sistema sigue funcionando.
- **Más capacidad**, porque varios discos se ven como uno solo.

El término lo acuñó en 1987 un grupo de investigación de la Universidad de **Berkeley**, que definió los primeros niveles de RAID (del 0 al 5). Cada nivel reparte los datos entre los discos de una forma distinta.

RAID se usa en servidores, en las cabinas de discos de las **SAN** (*Storage Area Network*) y en los **NAS** (*Network Attached Storage*).

## Las tres técnicas básicas

Todos los niveles de RAID se construyen combinando tres técnicas:

| Técnica | Qué hace | Qué aporta |
|---|---|---|
| **Striping** (bandas o *stripes*) | Divide los datos en bloques y los reparte entre los discos: el bloque 1 en el disco 1, el 2 en el disco 2... | Rendimiento: se lee y escribe en paralelo |
| **Mirroring** (espejo) | Escribe **la misma información** en dos o más discos | Tolerancia a fallos: si un disco falla, la copia está en el otro |
| **Paridad** | Guarda un dato de control calculado a partir de los bloques de datos; con él se puede **reconstruir** el bloque de un disco que falte | Tolerancia a fallos gastando menos espacio que el espejo |

!!! info "¿Cómo funciona la paridad?"
    La paridad se calcula con la operación XOR. Si tenemos los bloques `A = 1010` y `B = 0110`, la paridad es `P = A XOR B = 1100`. Si se pierde `B`, se recupera haciendo `A XOR P = 1010 XOR 1100 = 0110`. Por eso, con un disco de paridad se puede perder **un** disco cualquiera.

## Disco de reserva (hot spare) y cambio en caliente (hot swap)

- Un **disco de reserva** (*hot spare*) está conectado al RAID pero **sin usarse**. Cuando falla un disco, el RAID lo sustituye automáticamente por el de reserva y empieza a **reconstruir** los datos en él.
- El **cambio en caliente** (*hot swapping*) permite quitar el disco averiado y poner uno nuevo **sin apagar** el equipo. Depende del hardware (servidores con bahías *hot-swap*).

## RAID por hardware y RAID por software

| | RAID por hardware | RAID por software |
|---|---|---|
| Quién lo gestiona | Una **controladora RAID** (tarjeta o chip de la placa base) | El **sistema operativo** (en Linux, el controlador `md` del kernel con la herramienta `mdadm`) |
| Qué ve el sistema operativo | Un único disco, ya montado por la controladora | Los discos individuales y un dispositivo RAID (`/dev/md0`) |
| Rendimiento | No consume CPU del equipo; suele tener caché propia | Usa la CPU del equipo (con los procesadores actuales apenas se nota) |
| Coste | Hay que comprar la controladora | Gratuito |
| Si se avería | Hace falta una controladora compatible para recuperar el RAID | Los discos se pueden llevar a cualquier otro Linux |
| Configuración | Desde la BIOS de la controladora, antes de arrancar | Desde el sistema operativo |

!!! warning "Fake RAID"
    Muchas placas base de escritorio ofrecen un "RAID" en la BIOS que en realidad lo hace un controlador del sistema operativo. Se llama *fake RAID* o RAID de firmware, y tiene los inconvenientes de los dos tipos. En Linux se suele preferir el RAID por software con `mdadm`.

## Lo que RAID **no** es

!!! danger "RAID no es una copia de seguridad"
    RAID protege contra la **avería de un disco**, pero no contra:

    - Borrar un fichero por error: se borra en todos los discos a la vez.
    - Un virus o un *ransomware*: cifra los datos en todos los discos.
    - Un incendio, una inundación o un robo del servidor.
    - Una avería de la controladora o del software que corrompa todo el RAID.

    Un RAID **siempre** se complementa con copias de seguridad, en otro disco, en cinta, en la nube o incluso en otro RAID en otro lugar.

## Ejercicios

**1.** Explica con tus palabras la diferencia entre *striping* y *mirroring*. ¿Cuál de las dos mejora el rendimiento y cuál la seguridad de los datos?

??? success "Solución"
    El *striping* reparte los bloques de datos entre varios discos, de forma que se lee y escribe en paralelo: mejora el **rendimiento**. El *mirroring* escribe lo mismo en dos o más discos, de forma que si uno falla queda la copia: mejora la **tolerancia a fallos**.

**2.** Tenemos tres discos con los bloques `A = 1100`, `B = 1010` y la paridad `P = A XOR B`. Calcula `P`. Si se rompe el disco de `A`, ¿cómo se recupera?

??? success "Solución"
    `P = 1100 XOR 1010 = 0110`. Si se pierde `A`, se calcula `B XOR P = 1010 XOR 0110 = 1100`, que es `A`.

**3.** Un compañero dice: "Como tengo el servidor con RAID 1, ya no hace falta hacer copias de seguridad". ¿Tiene razón? Pon dos ejemplos.

??? success "Solución"
    No. RAID 1 solo protege contra la avería de un disco. Si alguien borra un fichero por error, o un *ransomware* cifra los datos, el cambio se hace en los dos discos a la vez y se pierde igual. Tampoco protege contra un incendio o un robo del servidor.

**4.** ¿Qué diferencia hay entre un disco de reserva (*hot spare*) y el cambio en caliente (*hot swap*)?

??? success "Solución"
    El disco de reserva está ya instalado y sin usar; el RAID lo usa automáticamente cuando falla otro disco. El cambio en caliente es la posibilidad de quitar y poner discos sin apagar el equipo; lo hace el administrador y depende del hardware.

**5.** Un servidor tiene RAID por hardware y se avería la controladora. ¿Qué problema puede haber para recuperar los datos? ¿Pasaría lo mismo con RAID por software?

??? success "Solución"
    Con RAID por hardware, la forma de organizar los datos la decide la controladora; para leer los discos hace falta otra controladora igual o compatible. Con RAID por software (`mdadm`), la información del RAID está en los propios discos y cualquier Linux puede montarlo.
