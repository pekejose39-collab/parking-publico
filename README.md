# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: Jose Soto Mantegazza
## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ☑ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ☑ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ☑ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ☑ |

Los niveles 2, 3 y 4 salen con todas las comprobaciones en `OK` en varias ejecuciones seguidas (probados 8 veces cada uno).

### Qué he cambiado en cada nivel

- **Nivel 2:** `entrar()`, `salir()` y los tres getters pasan a ser `synchronized`. Así, comprobar y actuar ocurren dentro de la misma sección crítica, los pagos no se pisan y las lecturas ven siempre el último valor.
- **Nivel 3:** `plazas = new Semaphore(PLAZAS, true)` (contador y justo) y `cajero = new Semaphore(1)` (binario). Los coches normales usan `acquire()`. El impaciente usa `tryAcquire(400, TimeUnit.MILLISECONDS)` y, si no consigue plaza, se va sin devolver nada. Todo lo que pasa con la plaza cogida va dentro de un `try` con `plazas.release()` en el `finally`. El cajero tiene su propio `try/finally`, y los métodos de `Caja` son `synchronized`.
- **Nivel 4:** `entrar()` es `synchronized` y espera con `while (libres == 0) wait();`. `salir()` es `synchronized` y llama a `notifyAll()`. Los getters también son `synchronized`, porque el panel los lee desde otro hilo. No uso ningún semáforo.

## Capturas

### Nivel 1 (sin control): falla, como debe

```
===== CIERRE DEL NIVEL 1 =====
Coches que aparcaron: 8 · máximo a la vez: 8 (plazas: 3)
Recaudado: 10 € (debería ser 16 €)
  ERROR  Nunca hubo más coches que plazas
  ERROR  La caja cuadra
  ERROR  Al cerrar quedan 3 plazas libres (quedan 4)
```

### Nivel 2 · synchronized

![Nivel 2 en OK](capturas/nivel2.png)

```
===== CIERRE DEL NIVEL 2 =====
Coches que aparcaron: 3 · se fueron sin aparcar: 5
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra (6 €)
  OK     Al cerrar quedan 3 plazas libres
  PERO   5 coches se han ido sin aparcar: nadie espera su turno.
```

### Nivel 3 · Semáforos

![Nivel 3 en OK](capturas/nivel3.png)

```
===== CIERRE DEL NIVEL 3 =====
Pagos: 7 · recaudado: 14 €
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra
  OK     Al cerrar, el semáforo tiene sus 3 permisos
  Han aparcado 7 de 8 coches (el impaciente puede irse sin aparcar).
```

### Nivel 4 · Monitor

![Nivel 4 en OK](capturas/nivel4.png)

```
===== CIERRE DEL NIVEL 4 =====
  OK     Han aparcado los 8 coches (recaudado 16 €)
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     Al cerrar quedan 3 plazas libres
```

## Respuestas a «Para pensar»

Todos los experimentos los he hecho en una copia del proyecto. El código entregado es el correcto.

### Nivel 1

**1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**

No falla siempre. En mis diez ejecuciones, «Nunca hubo más coches que plazas» salió OK las diez veces, y «La caja cuadra» falló 3 de 10 (en `salir()` sigue estando el `dormir(10)` del cajero). Pero eso no significa que sea correcto. Quitar la pausa solo hace la ventana entre comprobar (`libres > 0`) y actuar (`libres--`) mucho más pequeña, así que la carrera ocurre con menos frecuencia. Sigue siendo posible: el planificador puede expulsar a un hilo justo entre las dos instrucciones. Además, sin `synchronized` tampoco hay garantía de visibilidad entre hilos. Que un error con hilos no aparezca en diez ejecuciones no demuestra nada: puede salir una vez entre mil, en otra máquina o con más carga.

**2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**

No, no se arregla nada. Las dos formas hacen lo mismo: leer `libres`, restar 1 y escribir el resultado. `libres--` no es atómico (son tres pasos), igual que `libres = libres - 1`. Dos hilos pueden leer el mismo valor y escribir el mismo resultado, y una de las restas se pierde. Además, el problema principal está entre el `if (libres > 0)` y la resta, y eso no cambia escribiendo la resta de otra forma. Para arreglarlo, comprobar y actuar tienen que ir juntos en una sección crítica (`synchronized`) o usar una herramienta atómica (`AtomicInteger`, semáforo…).

### Nivel 2

**3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**

Entre que el coche sale de `entrar()` (y suelta el cerrojo) y llama a `getLibres()`, otros hilos pueden entrar o salir y cambiar `libres`. El coche mostraría un valor que no corresponde a su entrada. Por ejemplo, Coche-1 entra y deja 2 plazas, pero antes de leerlo entra Coche-2, y Coche-1 escribe «Libres: 1». También podría pasar que dos coches distintos muestren el mismo número, o que uno muestre más plazas de las que dejó porque alguien salió entre medias. Cada llamada `synchronized` por separado es correcta, pero la secuencia de las dos llamadas no es atómica. Por eso el valor se calcula y se devuelve dentro de la misma sección crítica.

**4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**

Sobre todo **«La caja cuadra»**. `salir()` lee `recaudado`, espera 10 ms y escribe `caja + euros`. Si dos coches pagan a la vez, los dos leen la misma caja y uno de los pagos se pierde. En mi prueba falló 4 de 10 veces (4 € en lugar de 6 €). También pueden fallar «Al cerrar quedan 3 plazas libres» y, en teoría, «Nunca hubo más coches que plazas», porque `libres++` y `dentro--` tampoco son atómicos y ahora pueden mezclarse con un `entrar()` que sí tiene el cerrojo: `synchronized` solo protege si **todos** los que tocan el estado lo usan. Basta un método sin proteger para que vuelva la carrera.

### Nivel 3

**5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**

En mis ejecuciones casi siempre siguieron entrando en orden (con 8 coches que llegan separados 20 ms es difícil que se note), aunque en 2 de 10 Coche-2 entró antes que Coche-1. La diferencia es que ya **no está garantizado**. Un semáforo no justo permite que un hilo que acaba de llegar coja el permiso que se acaba de liberar antes que otro que lleva tiempo esperando en la cola (se «cuela»). Con muchos coches compitiendo, esto puede producir **inanición** (*starvation*): un coche puede quedarse esperando muchísimo tiempo, o indefinidamente, porque siempre le gana otro. El semáforo no justo suele rendir algo más, pero no asegura que nadie se quede sin turno.

**6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**

Dejaría de funcionar cuando salte una **excepción** entre el `acquire()` y el `release()`: por ejemplo, si el hilo se **interrumpe** mientras espera en `cajero.acquire()` (lanza `InterruptedException`), si `caja.cobrar()` fallara, o con cualquier `RuntimeException` mientras el coche está dentro. En ese caso el `release()` no se ejecuta y el permiso **se pierde para siempre**: el parking «encoge» a 2 plazas, luego a 1… Al final los coches que esperan con `acquire()` se quedarían bloqueados para siempre y fallaría la comprobación «el semáforo tiene sus 3 permisos». Con el código actual no pasa porque nada lanza excepciones, pero el `finally` es lo que garantiza que la plaza se devuelve siempre.

**7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**

- Con **`new Semaphore(2)`**, habría dos «cajeros»: dos conductores podrían pagar a la vez. El programa sigue saliendo OK (lo he probado) porque la caja está protegida con `synchronized` y no se pierde ningún pago. Pero ya no representa un único cajero automático: el semáforo dejaría de funcionar como cerrojo (exclusión mutua) y, si la caja no fuera un monitor, volvería la condición de carrera al cobrar.
- Con **`new Semaphore(0)`**, no hay ningún permiso desde el principio. El primer coche que intenta pagar se queda bloqueado para siempre en `cajero.acquire()`, porque nadie hace un `release()` previo. Como esos coches no devuelven su plaza, los demás tampoco pueden entrar: el programa **se cuelga** (interbloqueo) y nunca llega al cierre.

### Nivel 4

**8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**

Un coche que espera plaza aparece como **`WAIT` (WAITING)**: ha llamado a `wait()` sin tiempo y está dormido hasta que otro hilo haga `notifyAll()`. Un coche aparcado aparece como **`TWAIT` (TIMED_WAITING)**, porque está dentro de `Util.dormir()` (`Thread.sleep()` con un tiempo). Ejemplo real del panel:

```
LIBRES 0 | C1=TWAIT C2=TWAIT C3=TWAIT C4=WAIT C5=WAIT C6=WAIT C7=WAIT C8=WAIT
```

No son el mismo estado porque esperan cosas distintas. El que está en `WAITING` espera un **aviso** de otro hilo, no tiene límite de tiempo y ha soltado el cerrojo del monitor. El que está en `TIMED_WAITING` espera a que **pase un tiempo**: se despierta solo cuando acaba el `sleep`, sin necesidad de que nadie le avise. (Si un coche intentara entrar en un método `synchronized` mientras otro tiene el cerrojo, se vería un tercer estado: `BLK`, BLOCKED.)

**9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**

Aquí funciona (lo he probado 10 veces, todo OK) porque todos los hilos que esperan esperan **la misma condición** (que haya una plaza), y cada salida libera exactamente una plaza: despertar a uno cualquiera basta. Dejaría de funcionar cuando en el mismo monitor esperan hilos con **condiciones distintas**, como en el **productor-consumidor** con un buffer: los productores esperan «buffer no lleno» y los consumidores «buffer no vacío». `notify()` despierta a un único hilo **arbitrario**. Si un consumidor saca un elemento y su `notify()` despierta a otro consumidor (que vuelve a ver el buffer vacío y se duerme) en lugar de a un productor, el aviso se pierde. Puede llegar un momento en que todos estén en `wait()` y nadie despierte a nadie: el programa se queda colgado. `notifyAll()` evita esto porque despierta a todos y cada uno vuelve a comprobar su condición con el `while`.

**10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**

Falla **«Nunca hubo más coches que plazas»**. En mis 30 ejecuciones falló las 30, con «máximo 7/3», y en algún momento `libres` se vuelve negativo. (Las otras dos comprobaciones salen OK porque al final todos salen y se suman todas las plazas.)

Secuencia concreta:

1. Coche-1, Coche-2 y Coche-3 entran: `libres = 0`.
2. Coche-4, 5, 6, 7 y 8 llaman a `entrar()`, ven `libres == 0`, escriben «espera: parking lleno» y hacen `wait()`. Los cinco están en WAITING.
3. Coche-2 sale: `libres = 1` y `notifyAll()` despierta a **los cinco**.
4. Coche-4 consigue el cerrojo primero. Con `if` no vuelve a comprobar nada, hace `libres--` y `libres = 0`. Hasta aquí todo bien.
5. Coche-5 consigue el cerrojo. Con `if` **no vuelve a mirar** la condición (ya pasó el `if` antes de dormirse), así que hace `libres--` y `libres = -1`. Hay 4 coches dentro.
6. Lo mismo con Coche-6, 7 y 8: `libres = -4` y 7 coches dentro a la vez (por eso «máximo 7/3»).

Con `while`, en el paso 5 Coche-5 volvería a comprobar `libres == 0`, vería que no hay plaza y se dormiría otra vez. Además, el `while` también protege contra los **despertares espurios**: `wait()` puede volver sin que nadie haya llamado a `notify`. La condición hay que volver a comprobarla siempre al despertar.

## Cómo ejecutarlo

En IntelliJ: abre la carpeta del proyecto y usa las configuraciones «Nivel 1 · Sin control», «Nivel 2 · synchronized», «Nivel 3 · Semáforos» y «Nivel 4 · Monitor». Desde la terminal:

```bash
javac --release 17 -encoding UTF-8 -d out src/parking/*.java
java -cp out parking.Nivel2Synchronized
java -cp out parking.Nivel3Semaforos
java -cp out parking.Nivel4Monitor
```
