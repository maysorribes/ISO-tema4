# 4.3 Niveles de RAID

Cada **nivel** de RAID combina de forma distinta el *striping*, el espejo y la paridad. Los más usados hoy son el **0, 1, 5, 6 y 10**. Los niveles 2, 3 y 4 existen pero están en desuso.

En los esquemas, cada columna es un disco y cada casilla un bloque: `A1`, `A2`... son bloques de datos y `Ap`, `Bp`... bloques de paridad.

## RAID 0 · Bandas sin redundancia

Los datos se reparten entre todos los discos (*striping*). No hay copia ni paridad.

```text
 Disco 1   Disco 2   Disco 3
 ┌─────┐   ┌─────┐   ┌─────┐
 │ B1  │   │ B2  │   │ B3  │
 │ B4  │   │ B5  │   │ B6  │
 │ B7  │   │ B8  │   │ B9  │
 └─────┘   └─────┘   └─────┘
```

- **Ventajas**: el mejor rendimiento en lectura y escritura; se aprovecha toda la capacidad.
- **Inconvenientes**: **no tiene tolerancia a fallos**. Si se rompe un disco, se pierden **todos** los datos.
- **Mínimo**: 2 discos.
- **Capacidad útil**: la suma de los discos. Con 4 discos de 100 GB, 400 GB.
- **Uso**: datos temporales donde importa la velocidad (edición de vídeo, cachés).

!!! info "Discos de distinto tamaño"
    En casi todos los niveles, el disco **más pequeño** marca el tamaño que se usa de los demás. En RAID 0 con dos discos de 100 GB y uno de 80 GB, la capacidad es 3 × 80 = 240 GB.

## RAID 1 · Espejo

Lo que se escribe en un disco se escribe igual en el otro (*mirroring*).

```text
 Disco 1   Disco 2
 ┌─────┐   ┌─────┐
 │ B1  │   │ B1  │
 │ B2  │   │ B2  │
 │ B3  │   │ B3  │
 └─────┘   └─────┘
```

- **Ventajas**: si se rompe un disco, los datos siguen en el otro; las lecturas son más rápidas porque se puede leer de los dos.
- **Inconvenientes**: se pierde la mitad del espacio (es caro); la escritura no mejora, porque hay que escribir en todos los discos.
- **Mínimo**: 2 discos.
- **Capacidad útil**: la de un disco. Con 2 discos de 100 GB, 100 GB.
- **Aguanta**: el fallo de todos los discos menos uno.
- **Uso**: el disco del sistema operativo de un servidor.

## RAID 5 · Bandas con paridad distribuida

Los datos se reparten entre los discos y, en cada banda, uno de los discos guarda la **paridad**. El disco que guarda la paridad va **cambiando** de una banda a otra, para que ninguno se sobrecargue.

```text
 Disco 1   Disco 2   Disco 3   Disco 4
 ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐
 │ A1  │   │ A2  │   │ A3  │   │ Ap  │
 │ B1  │   │ B2  │   │ Bp  │   │ B3  │
 │ C1  │   │ Cp  │   │ C2  │   │ C3  │
 │ Dp  │   │ D1  │   │ D2  │   │ D3  │
 └─────┘   └─────┘   └─────┘   └─────┘
```

- **Ventajas**: tolera el fallo de **un disco** y solo "pierde" el espacio de un disco; buen rendimiento en lectura.
- **Inconvenientes**: la escritura es más lenta (hay que recalcular la paridad); mientras se reconstruye un disco, el RAID va lento y, si falla otro disco, se pierde todo.
- **Mínimo**: 3 discos.
- **Capacidad útil**: (n − 1) × disco. Con 4 discos de 100 GB, 300 GB.
- **Uso**: servidores de ficheros, donde se lee mucho más de lo que se escribe.

## RAID 6 · Doble paridad

Igual que RAID 5, pero cada banda tiene **dos** bloques de paridad distintos.

- **Ventajas**: tolera el fallo de **dos discos** a la vez.
- **Inconvenientes**: escritura más lenta que RAID 5; se pierde el espacio de dos discos.
- **Mínimo**: 4 discos.
- **Capacidad útil**: (n − 2) × disco. Con 6 discos de 100 GB, 400 GB.
- **Uso**: discos grandes, en los que una reconstrucción tarda horas y el riesgo de que falle un segundo disco es mayor.

## Niveles anidados: RAID 0+1 y RAID 10

Combinan RAID 0 y RAID 1. Se leen "de abajo arriba": el primer número es lo que se hace con los discos y el segundo, lo que se hace con esos grupos.

### RAID 0+1 · Espejo de bandas

Se crean **dos RAID 0** y después se hace un **espejo** (RAID 1) entre ellos.

```text
               RAID 1 (espejo)
        ┌───────────┴───────────┐
     RAID 0                  RAID 0
   ┌───┴───┐               ┌───┴───┐
 Disco 1  Disco 2        Disco 3  Disco 4
  B1 B3    B2 B4          B1 B3    B2 B4
```

### RAID 10 (o 1+0) · Bandas de espejos

Se crean **parejas en espejo** (RAID 1) y después se reparten los datos entre las parejas (RAID 0).

```text
                RAID 0 (bandas)
        ┌───────────┴───────────┐
     RAID 1                  RAID 1
   ┌───┴───┐               ┌───┴───┐
 Disco 1  Disco 2        Disco 3  Disco 4
  B1 B3    B1 B3          B2 B4    B2 B4
```

En los dos casos:

- **Mínimo**: 4 discos (siempre un número par).
- **Capacidad útil**: la mitad de la suma. Con 4 discos de 100 GB, 200 GB.
- **Rendimiento**: muy alto, casi como RAID 0.

Pero **RAID 10 es más seguro** que RAID 0+1:

- En **RAID 0+1**, si falla un disco, se cae todo su RAID 0; si después falla cualquier disco del otro lado, se pierde todo.
- En **RAID 10**, solo se pierden datos si fallan **los dos discos de la misma pareja**. Se pueden romper varios discos a la vez, siempre que sean de parejas distintas. Además, la reconstrucción solo copia un disco.

Por eso, de los dos, en la práctica se usa **RAID 10**. Es la opción habitual para bases de datos y servidores con muchas escrituras.

## Resumen

| Nivel | Técnica | Discos mínimos | Capacidad útil (n discos de tamaño D) | Discos que pueden fallar | Rendimiento |
|---|---|---|---|---|---|
| RAID 0 | Bandas | 2 | n × D | Ninguno | Muy alto |
| RAID 1 | Espejo | 2 | D | n − 1 | Lectura alta, escritura normal |
| RAID 5 | Bandas + paridad | 3 | (n − 1) × D | 1 | Lectura alta, escritura media |
| RAID 6 | Bandas + doble paridad | 4 | (n − 2) × D | 2 | Lectura alta, escritura baja |
| RAID 0+1 | Espejo de bandas | 4 | n × D / 2 | 1 seguro | Muy alto |
| RAID 10 | Bandas de espejos | 4 | n × D / 2 | 1 por pareja | Muy alto |

## Recomendaciones

En un servidor conviene separar el sistema operativo, los registros (*logs*) y los datos, cada uno en su propio almacenamiento. Si hay discos suficientes, una configuración habitual es:

| Uso | RAID recomendado | Por qué |
|---|---|---|
| Sistema operativo | RAID 1 | Sencillo y seguro; si se rompe un disco, el servidor sigue arrancando |
| Registros y bases de datos | RAID 1 o RAID 10 | Hay muchas escrituras y RAID 5 escribe lento |
| Datos (ficheros de usuarios) | RAID 5 o RAID 6 | Aprovecha mejor el espacio; se lee más de lo que se escribe |

## Ejercicios

**1.** Calcula la capacidad útil y cuántos discos pueden fallar en cada caso:

1. RAID 0 con 3 discos de 500 GB.
2. RAID 1 con 2 discos de 2 TB.
3. RAID 5 con 5 discos de 1 TB.
4. RAID 6 con 5 discos de 1 TB.
5. RAID 10 con 6 discos de 1 TB.

??? success "Solución"
    1. 1500 GB; no puede fallar ninguno.
    2. 2 TB; puede fallar 1.
    3. 4 TB; puede fallar 1.
    4. 3 TB; pueden fallar 2.
    5. 3 TB; puede fallar 1 de cada pareja (hasta 3 si son de parejas distintas).

**2.** Tenemos un RAID 5 con un disco de 80 GB y tres de 100 GB. ¿Qué capacidad útil tendrá? ¿Qué harías para no desperdiciar espacio?

??? success "Solución"
    El disco más pequeño marca el tamaño: (4 − 1) × 80 = 240 GB. Se desperdician 20 GB de cada disco de 100 GB. Lo mejor es usar discos del mismo tamaño (y, si se puede, del mismo modelo).

**3.** Una empresa quiere un servidor para una base de datos con muchas escrituras y tiene 4 discos. ¿Le recomiendas RAID 5 o RAID 10? Justifícalo.

??? success "Solución"
    RAID 10. Con 4 discos, RAID 5 da más espacio (3 discos frente a 2), pero cada escritura obliga a recalcular y escribir la paridad, y es más lento. RAID 10 escribe mucho más rápido y además se reconstruye antes si falla un disco.

**4.** En un RAID 10 de 4 discos (pareja A: discos 1 y 2; pareja B: discos 3 y 4) fallan los discos 1 y 3. ¿Se pierden datos? ¿Y si fallan el 1 y el 2? ¿Qué pasaría en un RAID 0+1 si fallan el 1 y el 3?

??? success "Solución"
    - RAID 10, fallan 1 y 3: no se pierden datos, porque cada pareja conserva un disco.
    - RAID 10, fallan 1 y 2: se pierden los datos, porque cae una pareja entera.
    - RAID 0+1 (RAID 0 con los discos 1 y 2, RAID 0 con los discos 3 y 4), fallan 1 y 3: se pierden los datos, porque caen los dos RAID 0.

**5.** ¿Por qué no se recomienda RAID 0 para el disco del sistema operativo de un servidor?

??? success "Solución"
    Porque no tiene tolerancia a fallos: si se rompe cualquiera de los discos, se pierde todo y el servidor deja de arrancar. Además, con más discos aumenta la probabilidad de que falle alguno.
