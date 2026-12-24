---
titulo: "Simulación por el método de eventos discretos"
curso: "Simulación"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Simulación por el método de eventos discretos

*Un centro de atención recibe una llamada cada 5 minutos y cada agente tarda 4 minutos en atenderla. ¿Cuánto espera en promedio una llamada si hay un agente? ¿Y si hay dos, uno detrás del otro, o los dos a la par? Para un solo agente la fórmula existe (16 minutos de espera), y por eso sirve de prueba: si una simulación del centro no la reproduce, el programa tiene un error. Este capítulo enseña a escribir esa simulación: un reloj que salta de evento en evento, una lista de lo que va a pasar y un estado que solo cambia cuando algo ocurre. Con ella se arman los dos cajeros en serie y en paralelo, se verifica el programa contra M/M/1 y M/M/2, se demuestra la ley de Little con un área, y la misma estructura sirve para un taller de reparaciones y para las reservas de una aseguradora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) convirtió uniformes en exponenciales por inversión, $X=-\ln(1-U)/\lambda$, y el [cap. 6](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html) simuló un proceso de Poisson. Aquí esas piezas se ensamblan en un sistema que **evoluciona en el tiempo**: llegan clientes, esperan, los atienden y se van. Se usan la exponencial y la cola como cadena de nacimiento y muerte (*birth-death chain*) de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/09-markov-en-tiempo-continuo.html). Las fórmulas de la M/M/1 se enuncian y sirven para **validar**: su teoría completa es de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html). Lo que sostiene la simulación sí se demuestra aquí: el bucle de eventos, la recursión de Lindley, la ley de Little y, en los ejercicios, la M/M/2. Los tiempos van en minutos; las tasas, por minuto en los programas y por hora en el texto.

**Observación 7.1** (El centro de atención). **El centro de atención** del curso (ficticio, como todo lo que sigue) recibe llamadas de Poisson con $\lambda=12$ por hora, una cada 5 minutos en promedio, y cada agente (en el texto, *cajero*) atiende en un tiempo exponencial de media 4 minutos, es decir $\mu=15$ por hora. Hay tres variantes: un cajero; dos cajeros **en serie** (cada llamada pasa por los dos) y dos **en paralelo** con una fila común.

## Variables de tiempo, contadores, estado y la lista de eventos

> **Imagínalo así.** Un médico con la agenda del día no mira el reloj cada minuto: ve que la próxima cita es a las 10:20, **salta** a esa hora, atiende y vuelve a mirar. Simular por eventos discretos es llevar esa agenda.

Un modelo **dinámico** (cap. 1) es de **eventos discretos** (*discrete-event*) cuando su estado cambia solo en instantes aislados, los eventos, y es constante entre ellos. La cola del centro lo es: $n(t)$, el número de llamadas en el sistema, es una escalera que sube con una llegada y baja con una salida. Hay dos maneras de avanzar el tiempo. Con **incrementos fijos** (*fixed-increment*) el reloj avanza $\Delta t$ y en cada paso se pregunta qué ocurrió: si $\Delta t$ es grande se pierde el orden de los eventos y si es chico casi todos los pasos son en vano. Con **avance al próximo evento** (*next-event*) el reloj salta a la hora del evento más cercano, que es la manera de este capítulo.

**Definición 7.2** (las piezas de una simulación de eventos). Una simulación de eventos discretos tiene cinco piezas:

- el **reloj de simulación** (*simulation clock*) $t$, la variable de tiempo, que solo salta de hora de evento en hora de evento;
- las **variables de estado** (*state variables*) que describen el sistema ahora: en la cola, $n$ (llamadas en el sistema) y qué cajeros están ocupados;
- la **lista de eventos** (*future event list*), los eventos ya agendados con su hora, ordenada por hora: una llegada y una salida por cada cajero ocupado;
- las **rutinas de evento** (*event routines*), una por tipo de evento: cambian el estado y agendan eventos nuevos;
- los **contadores estadísticos** (*statistical counters*) que acumulan lo que se quiere medir: el área bajo $n(t)$, la suma de tiempos en el sistema, el número de llamadas atendidas.

*Diagrama: **Las piezas del centro de atención.** El reloj marca 12,4 minutos; el estado es $n=3$ (una llamada en el cajero y dos en la cola); la lista tiene la próxima llegada a las 14,1 y la próxima salida a las 15,2, en ese orden de hora; los contadores acumulan lo que se medirá. Todo el trabajo es mantener estas cuatro cajas coherentes entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-1))

El **bucle de eventos** (*event loop*) es siempre el mismo, para cualquier sistema: sacar de la lista el evento de menor hora, acumular lo que haya que medir durante el tramo que acaba de pasar, saltar el reloj a esa hora y ejecutar la rutina del evento. Lo único que cambia de un sistema a otro son las rutinas.

*Diagrama: **El bucle de eventos discretos.** Inicio con el reloj en cero y la primera llegada agendada. Mientras no se cumpla la condición de parada: (1) sacar el evento de menor hora, (2) acumular el área $n\cdot(\text{hora}-\text{reloj})$, (3) mover el reloj, y según el tipo ejecutar la rutina de llegada o la de salida; después volver a mirar la lista. Al parar, el informe sale de los contadores.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-2))

En el paso 2, $n$ **no cambia** entre dos eventos, así que $\int n\,dt$ se acumula como una suma de rectángulos «alto por ancho»: se mide $L$ sin muestrear $n(t)$ en una rejilla.

> **Laboratorio interactivo: El centro de atención animado: mueve la tasa de llegadas y el número de cajeros y mira la cola, la lista de eventos y el reloj avanzar**
>
> Pulsa «Avanzar un evento» varias veces y sigue la tabla: la primera fila siempre es la que se ejecuta, y su hora es el nuevo reloj. Fíjate en que el reloj da saltos desiguales y en que la lista nunca tiene más de una llegada. Luego sube $\lambda$ hasta 14 con un cajero (la cola se alarga) y pasa a dos cajeros (se acorta); con $\lambda=15$ o más y un cajero, $\rho\ge1$ y la cola no se estabiliza. «Correr 20 000 llamadas» compara lo medido con la teoría de largo plazo.
>
> El tiempo no corre: salta de evento en evento. La tabla es la lista de eventos pendientes, ordenada por hora; cada paso saca la primera fila, mueve el reloj hasta ella, cambia el estado y agenda eventos nuevos. Cada cajero atiende con μ = 15 por hora (4 minutos en promedio); las horas son del modelo, no de tu reloj.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-1

## Una cola con un servidor: el programa completo, evento por evento

Un cajero, cola ordenada por llegada (**FIFO**, *first in, first out*), llegadas de Poisson de tasa $\lambda$ y servicios exponenciales de tasa $\mu$. Es la cola **M/M/1** en la notación de Kendall: llegadas de Markov (Poisson), servicio de Markov (exponencial), un servidor. El estado es $n$ y la fila de quienes esperan; hay dos eventos, **llegada** y **salida**, y sus rutinas están en la figura siguiente.

*Diagrama: **Las dos rutinas de evento.** Llegada: sumar uno a $n$, agendar la próxima llegada (reloj más una exponencial de tasa $\lambda$) y, si el cajero está libre, empezar el servicio y agendar la salida (reloj más una exponencial de tasa $\mu$); si no, la llamada entra a la cola. Salida: restar uno a $n$, contar la llamada, y si hay cola, pasa la primera al cajero y se agenda su salida; si no, el cajero queda libre.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-3))

El programa completo, con la lista de eventos como un **montículo** (*heap*, `heapq`: estructura que entrega siempre el menor elemento), que entrega siempre el de menor hora, y los exponenciales por inversión de la forma `rng.exponential(1 / tasa)`. Se detiene tras 100 000 llamadas atendidas. Cada línea con comentario es una de las piezas de la definición.

```
import heapq
import numpy as np

lam, mu = 12 / 60, 15 / 60            # por minuto: una llamada cada 5 min, atención de 4 min en promedio
rng = np.random.default_rng(2026)

reloj = 0.0                           # variable de tiempo
n = 0                                 # estado: llamadas en el sistema (la que se atiende y las que esperan)
espera = []                           # horas de llegada de las que esperan, en orden
lista = [(rng.exponential(1 / lam), "llegada")]   # lista de eventos: (hora, tipo)
area_n = 0.0                          # contador: integral de n(t) dt
sumas_W, atendidas = 0.0, 0           # contadores para W
sumas_Wq, empezadas = 0.0, 0          # contadores para Wq: lo que se espera antes de pasar al cajero
llegada_de = {}                       # hora de llegada de cada llamada que sigue en el sistema
siguiente_id, en_servicio = 0, None

while atendidas < 100_000:
    hora, tipo = heapq.heappop(lista)         # 1. el evento más próximo
    area_n += n * (hora - reloj)              # 2. entre eventos el estado no cambia: se acumula el área
    reloj = hora                              # 3. el reloj salta al evento
    if tipo == "llegada":                     # 4. la rutina del evento cambia el estado y agenda otros
        siguiente_id += 1
        llegada_de[siguiente_id] = reloj
        heapq.heappush(lista, (reloj + rng.exponential(1 / lam), "llegada"))
        n += 1
        if n == 1:                            # el cajero estaba libre: empieza a atender
            en_servicio = siguiente_id
            empezadas += 1                    # esperó 0
            heapq.heappush(lista, (reloj + rng.exponential(1 / mu), "salida"))
        else:
            espera.append(siguiente_id)
    else:
        n -= 1
        atendidas += 1
        sumas_W += reloj - llegada_de.pop(en_servicio)
        if espera:                            # hay alguien esperando: pasa al cajero
            en_servicio = espera.pop(0)
            sumas_Wq += reloj - llegada_de[en_servicio]   # espera en la fila de la que pasa al cajero
            empezadas += 1
            heapq.heappush(lista, (reloj + rng.exponential(1 / mu), "salida"))

print(f"W  = {sumas_W / atendidas:.2f} min   (teoría 20)")
print(f"Wq = {sumas_Wq / empezadas:.2f} min   (teoría 16)")
print(f"L  = {area_n / reloj:.3f}        (teoría 4)")
print(f"lambda W = {atendidas / reloj * sumas_W / atendidas:.3f}")
```

Con la semilla 2026 el programa imprime:

```
W  = 20.00 min   (teoría 20)
Wq = 16.03 min   (teoría 16)
L  = 4.009        (teoría 4)
lambda W = 4.009
```

La simulación reproduce las cifras de M/M/1 para $\rho=0{,}8$: $W=20$ minutos en el sistema, $W_q=16$ de espera en la fila (medida directamente, desde que llega la llamada hasta que pasa al cajero, no restando $1/\mu$ a $W$) y $L=4$ llamadas en el sistema. Esa coincidencia no prueba que el programa sea correcto, pero una discrepancia sí prueba que no lo es: es la prueba de humo de toda simulación de colas.

*Diagrama: **Una corrida, evento por evento (semilla 2026).** Arriba, la escalera $n(t)$ con las horas de los primeros ocho eventos (círculos naranja, llegadas; verdes, salidas). Abajo, la tabla del programa: reloj, evento, estado después del evento y lista de pendientes. Cada fila nace de la anterior: se saca el menor de la lista y se agenda lo que corresponda.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-4))

> **Laboratorio interactivo: Traza a mano: predice el siguiente evento y el nuevo estado de la cola antes de pulsar Avanzar, y compruébalo**
>
> Elige el evento que ocurre primero según la lista, cuántas llamadas habrá en el sistema después y cuántos cajeros quedarán ocupados; luego «Comprobar» ejecuta el evento y explica.
>
> Mira la hora de cada evento pendiente, decide cuál ocurre primero y qué le hace al estado una llegada (sube n; si hay un cajero libre, lo ocupa) o una salida (baja n; si alguien espera, entra al cajero). Las horas son décimas de minuto para que puedas sumar a mano. Apuesta las tres respuestas **antes** de comprobar.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-3

Que el programa sea el modelo se demuestra con **invariantes** (*invariants*): afirmaciones que valen después de cada evento.

**Proposición 7.3** (el bucle de eventos es correcto). Sean $0=\tau_0<\tau_1<\tau_2<\cdots$ las horas, en orden, de los eventos del modelo M/M/1 (llegadas con tiempos entre ellas exponenciales de tasa $\lambda$ y servicios exponenciales de tasa $\mu$, todos independientes, un cajero, FIFO). Tras procesar el evento $k$, el programa cumple:

(I1) el reloj vale $\tau_k$ (y por tanto nunca retrocede); (I2) $n=n(\tau_k)$, y la fila contiene, en orden de llegada, las llamadas presentes que no están en el cajero; (I3) la lista contiene exactamente una llegada y, si $n\ge1$, una salida, las dos con hora mayor que el reloj; (I4) el área acumulada es $\int_0^{\tau_k}n(s)\,ds$.

Además, todos los números aleatorios usados son exponenciales independientes, una por cada tiempo entre llegadas y una por cada servicio: el programa genera trayectorias con la ley del modelo.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#sim07-bucle).** Por inducción sobre $k$. *Base* ($k=0$): reloj 0, $n=0$, fila vacía y la lista tiene solo la primera llegada, a una hora $\text{Exp}(\lambda)>0$; el área es 0.

*Paso.* Supón (I1) a (I4) tras el evento $k$. En el modelo, lo único que puede ocurrir después de $\tau_k$ es la próxima llegada o la salida de la llamada en servicio, y por (I3) esas dos horas son las que hay en la lista: $\tau_{k+1}$ es el menor de la lista, el que el programa saca, y (I1) vale. Entre $\tau_k$ y $\tau_{k+1}$ el estado es $n$ por (I2), así que $\int_{\tau_k}^{\tau_{k+1}}n=n\,(\tau_{k+1}-\tau_k)$, lo que el programa suma antes de mover el reloj: vale (I4).

Si el evento es una **llegada**, el modelo sube $n$ en uno; el programa también. La llegada siguiente se agenda a reloj más un $\text{Exp}(\lambda)$ independiente del pasado, como en el modelo, y queda una sola en la lista. Si $n$ era 0, la llamada empieza su servicio con salida a reloj más $\text{Exp}(\mu)$; si no, entra al final de la fila (FIFO). Si el evento es una **salida**, $n$ baja en uno; si la fila no está vacía, el primero pasa al cajero y se agenda su salida a reloj más $\text{Exp}(\mu)$, y si está vacía, el cajero queda libre y no hay salida pendiente. En cada caso valen (I2) y (I3), y las horas agendadas son estrictamente mayores que el reloj porque una exponencial es positiva casi seguramente (los empates tienen probabilidad cero; con otras distribuciones se desempata por orden de agenda). $\blacksquare$

∎

Una verificación independiente es posible porque, para un solo cajero FIFO, la espera en la fila de la llamada $k+1$ satisface una recursión que no necesita ni reloj ni lista.

**Proposición 7.4** (la recursión de Lindley). Sean $A_k$ el tiempo entre las llegadas $k-1$ y $k$, $S_k$ el servicio de la llamada $k$ y $W_q^{(k)}$ su espera en la fila, con $W_q^{(1)}=0$. Entonces

$$
W_q^{(k+1)}=\max\bigl(0,\;W_q^{(k)}+S_k-A_{k+1}\bigr).\tag{7.1}
$$

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#sim07-lindley).** La llamada $k$ llega en $a_k$, empieza su servicio en $a_k+W_q^{(k)}$ y sale en $a_k+W_q^{(k)}+S_k$. La llamada $k+1$ llega en $a_{k+1}=a_k+A_{k+1}$. Si llega antes de la salida de la $k$, es decir si $W_q^{(k)}+S_k>A_{k+1}$, espera hasta esa salida: $W_q^{(k+1)}=W_q^{(k)}+S_k-A_{k+1}$. Si llega después, el cajero está libre y no espera: $W_q^{(k+1)}=0$. Las dos cosas juntas son el máximo. $\blacksquare$

∎

Con la semilla 2026 y 200 000 llamadas, la simulación por eventos da $W_q=16{,}14$ minutos y la recursión, $16{,}29$, contra $16$ exactos; la diferencia es el azar de cada corrida, que se mide con rigor en el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html). Dos programas tan distintos que coinciden dan confianza en ambos. La recursión no sirve para dos cajeros ni para otras **disciplinas de la cola** (*queue discipline*: el orden en que se atiende, como LIFO, *last in, first out*, el último en llegar atiende primero, o SJF, *shortest job first*, el servicio más corto primero); el método de eventos sí.

## Dos servidores en serie

En **serie** (*tandem*), cada llamada pasa por el cajero 1 y, al salir de él, entra a la fila del cajero 2; luego se va. Cada cajero tiene su fila FIFO. El estado es $(n_1,n_2)$, los dos eventos de salida son distintos (**salida de la etapa 1** y **salida de la etapa 2**), y una salida de la etapa 1 **es** una llegada a la etapa 2: en el programa se puede tratar en la misma rutina, sin agendar nada, porque ocurre en el mismo instante. La lista pasa a tener, a lo más, una llegada y una salida por etapa.

```
# la rutina de salida de la etapa k se parece a la de antes, con un paso más
if etapa == 1:
    entra_a_etapa(2, reloj, llamada)      # la salida de 1 es una llegada a 2
else:
    registrar_salida(llamada, reloj)      # la llamada deja el sistema
# en ambas, si había cola en la etapa k, pasa la primera al cajero y se agenda su salida
```

Para $\lambda=12$ y $\mu=15$ en cada etapa, la teoría da una respuesta simple. Las salidas de una M/M/1 estable son un proceso de Poisson de la misma tasa $\lambda$ que las llegadas (**teorema de Burke**, *Burke's theorem*, que se enuncia sin demostrar), de modo que la segunda etapa ve llegadas de Poisson de tasa 12 y es otra M/M/1; en estado estacionario, además, los dos números de llamadas son independientes. El tiempo en el sistema de cada etapa es $1/(\mu-\lambda)=20$ minutos, y el total es la suma:

$$
W_{\text{serie}}=\frac1{\mu-\lambda}+\frac1{\mu-\lambda}=20+20=40\ \text{min}.\tag{7.2}
$$

La simulación con 100 000 llamadas da $40{,}13$ minutos. Con un solo cajero la llamada espera 20 minutos; con un segundo detrás, que no ayuda a nadie, 40: una etapa más suma su propia fila. Cuando $\lambda$ se acerca a 15, la serie se desborda antes, porque **cada** etapa tiene que ser estable.

## Dos servidores en paralelo

Con dos cajeros en **paralelo** hay dos maneras de organizar la espera, y la diferencia es el tema de esta sección.

*Diagrama: **Tres arreglos con los mismos dos cajeros ($\lambda=12$, $\mu=15$ en cada uno).** En serie, $W=40$ minutos. En paralelo con una **cola común**, $W=4{,}76$. En paralelo con **una fila por cajero**, repartiendo con una moneda, $W=6{,}67$. Debajo de cada valor exacto, el simulado con semilla 2026.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-5))

**Cola común.** Una sola fila; quien llega toma el primer cajero libre. El estado sigue siendo $n$, y ahora hay hasta dos salidas en la lista, una por cajero ocupado; la rutina de llegada busca un cajero libre y la de salida, al liberarse uno, toma al primero de la fila. Es la cola **M/M/2**, un proceso de nacimiento y muerte con tasa de llegada $\lambda$ y de salida $\min(n,2)\mu$. Con $a=\lambda/\mu=0{,}8$ y $\rho=a/2=0{,}4$, su estacionaria es $\pi_n=\pi_0\,a^n/n!$ para $n\le2$ y $\pi_n=\pi_0\,(a^2/2)\,\rho^{\,n-2}$ para $n\ge2$, con

$$
\begin{aligned}
\pi_0&=\Bigl[1+a+\frac{a^2}{2(1-\rho)}\Bigr]^{-1}=0{,}4286,\\
L_q&=\sum_{n\ge3}(n-2)\pi_n=\pi_0\,\frac{a^2}{2}\,\frac{\rho}{(1-\rho)^2}=0{,}1524.
\end{aligned}\tag{7.3}
$$

La probabilidad de tener que esperar es $P(n\ge2)=1-\pi_0-\pi_1=0{,}2286$; la espera, $W_q=L_q/\lambda=0{,}7619$ minutos (la **ley de Little**, *Little's law*, de la sección siguiente); el tiempo en el sistema, $W=W_q+1/\mu=4{,}7619$ minutos, y $L=L_q+a=0{,}9524$. La simulación de 200 000 llamadas, descartadas las primeras 5 000 (la cola empieza vacía) y promediadas las 195 000 restantes, da $W_q=0{,}77$, $W=4{,}77$ y probabilidad de esperar $0{,}232$.

**Dos filas.** Cada llamada elige un cajero con una moneda y se queda en esa fila. Por la descomposición de un proceso de Poisson (cap. 3 de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/03-proceso-de-poisson.html)) cada cajero recibe llegadas de Poisson de tasa $\lambda/2=6$ por hora y es una M/M/1 con $\rho=0{,}4$: $W=1/(15-6)$ horas $=6{,}67$ minutos y $W_q=2{,}67$. La simulación da $W_q=2{,}67$ y $W=6{,}67$.

Con los mismos cajeros y las mismas llegadas, la cola común espera $0{,}76$ minutos y las dos filas $2{,}67$: **unas 3,5 veces más**. La razón es que con dos filas un cajero puede quedar libre mientras en la otra hay alguien esperando; con la fila común no ocurre nunca. Es la *agrupación de colas* (*pooling*). Y **un cajero el doble de rápido** ($\mu=30$) da $W=1/(30-12)$ horas $=3{,}33$ minutos, mejor que los $4{,}76$ de dos lentos con cola común.

> **Laboratorio interactivo: Serie contra paralelo: arma los dos sistemas con los mismos servidores y compara la espera media**
>
> El laboratorio simula 16 réplicas de cada arreglo y muestra la media con su intervalo de confianza del 95 %, el valor exacto y, abajo, $n(t)$ de los tres con las mismas llegadas. Parte de $\lambda=12$ y sube a 14: la serie se dispara. Sube a 16: la serie ya es inestable y los dos paralelos todavía no.
>
> Los tres arreglos usan dos cajeros con μ = 15 por hora cada uno y las mismas llegadas de Poisson. En serie, cada llamada pasa por los dos cajeros; en paralelo con cola común, quien llega toma el primer cajero libre; en paralelo con dos colas, quien llega elige un cajero con una moneda y se queda en su fila. Cada barra promedia 16 réplicas de 4 000 llamadas que empiezan vacías (por eso queda un poco por debajo de lo exacto cuando ρ es grande). Sube λ por encima de 15: la serie se desborda y los paralelos todavía aguantan.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-2

## Validar contra la teoría: la cola M/M/1 y la ley de Little

**Validar** (*validate*) un modelo tiene dos sentidos: comprobar que el programa implementa el modelo que se quería (a veces llamado *verificar*) y comprobar que el modelo se parece a la realidad (depende de datos; se ve en el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html)). Aquí se hace lo primero, con el caso donde hay respuesta exacta. Para M/M/1 estable ($\rho=\lambda/\mu<1$):

$$
L=\frac{\rho}{1-\rho},\quad L_q=\frac{\rho^2}{1-\rho},\quad W=\frac{1}{\mu-\lambda},\quad W_q=\frac{\rho}{\mu-\lambda}.\tag{7.4}
$$

Para el centro, $\rho=0{,}8$: $L=4$, $L_q=3{,}2$, $W=20$ y $W_q=16$ minutos. Una corrida de 200 000 llamadas, con las 5 000 primeras descartadas, da $W=20{,}14$, $W_q=16{,}14$, $L=4{,}033$ y $L_q=3{,}235$. Las cuatro quedan cerca del 1 % de la teoría. Esas fórmulas están conectadas por una ley que no depende de la distribución de las llegadas ni de los servicios.

**Teorema 7.5** (ley de Little, versión de trayectorias). Sea un sistema donde la llamada $i$ llega en $a_i$ y sale en $d_i\ge a_i$, con $a_1\le a_2\le\cdots$, y sea $W_i=d_i-a_i$ su permanencia. Sean $n(t)=\#\{i:a_i\le t<d_i\}$ y $A(T)=\#\{i:a_i\le T\}$. Si el sistema está **vacío** en el instante $T$ (esto es, $n(T)=0$), entonces

$$
\int_0^T n(t)\,dt=\sum_{i=1}^{A(T)}W_i,\tag{7.5}
$$

y por tanto, con $L_T=\frac1T\int_0^Tn$, $\lambda_T=A(T)/T$ y $W_T=\frac1{A(T)}\sum_{i\le A(T)}W_i$,

$$
L_T=\lambda_T\,W_T.\tag{7.6}
$$

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#sim07-little).** Escribe $n(t)=\sum_i\mathbf 1\{a_i\le t<d_i\}$. Para $t\le T$ solo cuentan las llamadas con $a_i\le T$, es decir, $i\le A(T)$. Y todas ellas ya salieron, $d_i\le T$: si alguna tuviera $a_i\le T<d_i$, entonces $n(T)\ge1$, contra $n(T)=0$. Cada una aporta $\int_0^T\mathbf 1\{a_i\le t<d_i\}\,dt=d_i-a_i=W_i$. La suma es finita, así que se puede intercambiar con la integral, y queda [(7.5)](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#eq:sim07-area). Dividir entre $T$ y multiplicar y dividir por $A(T)$ da $L_T=\frac{A(T)}T\cdot\frac1{A(T)}\sum W_i=\lambda_TW_T$. $\blacksquare$

∎

*Diagrama: **La ley de Little como un área.** Arriba, cada llamada de la corrida con semilla 2026 es una barra desde su llegada hasta su salida, de longitud $W_i$. Abajo, la escalera $n(t)$ hasta que el sistema se vacía en $T=52{,}3$ minutos. El área bajo la escalera, contada por columnas ($n$ por el tiempo) o por filas (cada llamada por su permanencia), es la misma: $84{,}6$ minutos-llamada. Dividida entre $T$ da $L=1{,}617$; dividida entre las 11 llamadas, $W=7{,}69$ minutos, y $\lambda=11/52{,}3=0{,}210$ por minuto: $\lambda W=1{,}617$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-6))

Para pasar de una trayectoria a la ley, se hace $T\to\infty$. En una M/M/1 con $\rho<1$ el sistema se vacía infinitas veces (la cadena es recurrente positiva, [cap. 9 de Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/09-markov-en-tiempo-continuo.html)): hay instantes $T_k\to\infty$ con $n(T_k)=0$ y, como $L_T$, $\lambda_T$ y $W_T$ convergen casi seguramente a constantes $L$, $\lambda$ y $W$ (el **teorema ergódico para procesos regenerativos**, *ergodic theorem for regenerative processes*: los promedios a lo largo del tiempo convergen cuando el proceso «vuelve a empezar» cada vez que el sistema se vacía; se enuncia sin demostrar), también en esa sucesión, y queda $L=\lambda W$. La ley vale también si el sistema no se vacía, con tal de que $W_n/n\to0$, y para **cualquier** disciplina de la cola.

**Observación 7.6** (la ley de Little se aplica a cualquier subsistema). Aplicada solo a la fila: $L_q=\lambda W_q$ ($12\cdot\frac{16}{60}=3{,}2$). Aplicada solo a los cajeros, cada llamada pasa $1/\mu$ en uno, así que el número medio de cajeros ocupados es $\lambda/\mu$ y, con $c$ cajeros iguales, cada uno está ocupado la fracción $\rho=\lambda/(c\mu)$ del tiempo. Es una identidad de contabilidad, no un modelo: valida cualquier simulación.

> **Laboratorio interactivo: Little en vivo: mira L, λ y W medidos en la simulación y la igualdad L = λW cumplirse con cualquier disciplina de la cola**
>
> Cambia la disciplina: con «último en llegar, primero en salir» el tiempo medio en el sistema es el mismo que con FIFO, pero la dispersión se multiplica por más de dos (una desviación estándar de unos 53 minutos contra 20); con «el servicio más corto primero», $W$ baja a unos 11 minutos. En todos, $L=\lambda W$. Mueve «Mirar hasta la llamada» para ver las dos curvas pegarse.
>
> Un solo servidor con μ = 15 por hora. L es el promedio en el tiempo de las llamadas en el sistema; λ es llamadas que llegaron entre tiempo transcurrido; W es el tiempo medio en el sistema de las llamadas que ya salieron. Cambia la disciplina: la forma del histograma y su dispersión cambian, pero L = λW sigue valiendo. La diferencia que queda al principio es de borde: hay llamadas aún dentro. La línea teórica vale para las tres primeras disciplinas, que no miran la duración del servicio; el servicio más corto primero la baja.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-4

## Otras aplicaciones: inventarios, reparaciones y un modelo de reclamos con reservas

La estructura (reloj, lista, estado, rutinas) no cambia con el sistema. Tres ejemplos ficticios.

**Un inventario.** Es el almacén de repuestos del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html): demanda de Poisson de 4 por día (de a una unidad), plazo de 2 días, guardar una unidad un día cuesta 1, cada pedido 40 y cada unidad perdida 15. Allí la política era $(s,Q)$ (pedir siempre $Q$); aquí es su variante $(s,S)$: al quedar la **posición** (en mano más lo pedido) en $s$ o menos, se pide $S$ menos la posición, y esa cantidad se **suma** al inventario cuando llega el pedido. Los eventos son **demanda** y **llegada del pedido** (con su cantidad); el costo de guardar se acumula como el área, $1\cdot\text{inventario}\cdot(\text{hora}-\text{reloj})$ por tramo. Con 20 réplicas de 2 000 días (semilla 2026), la política $(s,S)=(9,29)$, la mejor de una búsqueda entre $s$ de 3 a 12 y $S-s$ de 8 a 30, cuesta $21{,}63\pm0{,}09$ por día (intervalo del 95 %), con $0{,}141$ unidades perdidas y $0{,}194$ pedidos por día. La regla del cap. 1, $s=7$ con $Q=20$, equivale aquí a $(7,27)$ y cuesta $22{,}42\pm0{,}13$: subir el punto de pedido a 9 ahorra unos 0,8 por día. (No son las cifras del cap. 1, 19,4 por día para $(7,20)$: allí se cobra el inventario del final del día y aquí el de todo el día, unas dos unidades más.) Mover $s$ y la cantidad pedida y comparar costos es el camino del laboratorio de inventario del cap. 1; la teoría está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html).

**Un taller de reparaciones.** Ocho máquinas ficticias; cada una funciona un tiempo exponencial de media 10 horas y falla; cada reparación, hecha por un técnico, dura en promedio 4 horas ($\mu_r=0{,}25$ por hora) y las máquinas sin técnico esperan. A diferencia de las llamadas, aquí la **población finita** (*finite population*, un número fijo de clientes posibles) importa: cuantas más máquinas paradas, menos pueden fallar. Los eventos son **falla** y **fin de reparación**; el estado es el número $k$ de máquinas paradas. Es un proceso de nacimiento y muerte con tasas $(8-k)\cdot0{,}1$ de $k$ a $k+1$ y $\min(k,c)\cdot0{,}25$ de $k$ a $k-1$, y su estacionaria sale con las ecuaciones de corte $\pi_k\,(8-k)\,0{,}1=\pi_{k+1}\min(k+1,c)\,0{,}25$.

| Técnicos $c$ | Paradas en promedio (exacto) | Simulado (20 000 h) | Disponibilidad |
|---|---|---|---|
| 1 | 5,508 | 5,560 | 0,312 |
| 2 | 3,472 | 3,400 | 0,566 |
| 3 | 2,591 | 2,621 | 0,676 |

La **disponibilidad** (*availability*) es la fracción de las ocho máquinas que funciona, $1-\text{paradas}/8$. Pasar de uno a dos técnicos casi duplica la disponibilidad; el tercero aporta mucho menos. Si las reparaciones no fueran exponenciales, la simulación seguiría igual.

*Diagrama: **Las ocho máquinas.** A la izquierda, las máquinas paradas durante 100 horas con un técnico (naranja) y con dos (azul), una corrida cada una; la línea discontinua es la media exacta de largo plazo (5,51 y 3,47). A la derecha, la distribución exacta del número de paradas: con un técnico casi nunca hay cero máquinas paradas; con dos, la probabilidad se corre hacia 2 y 3.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-7))

> **Laboratorio interactivo: Reparaciones: mueve el número de técnicos y la tasa de fallas y mira las máquinas paradas a lo largo del tiempo**
>
> La escalera muestra las primeras 150 horas; las barras, el tiempo que el taller pasó con $k$ máquinas paradas, simulado contra exacto. Con 10 horas entre fallas y 8 máquinas, mueve $c$ de 1 a 4 y mira la media bajar; luego fija $c=2$ y acorta el tiempo entre fallas a 5 horas: la media sube a unas 5,5 de 8 máquinas. ¿Qué pasa con $N=4$ y 4 técnicos?
>
> Una máquina que funciona falla al cabo de un tiempo exponencial; cada reparación dura en promedio 4 horas y la hace un técnico (los que sobran, esperan en una fila). A diferencia de las llamadas, aquí la población es finita: cuantas más máquinas paradas, menos pueden fallar. Con pocos técnicos, las paradas se acumulan; con muchos, el último técnico casi no aporta.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-5

**Reclamos con reservas.** Una aseguradora ficticia tiene una **reserva** (*reserve*) inicial $u=5$ (en miles de pesos), recibe **primas** (*premiums*, lo que cobra a sus clientes) de 2,5 por día de forma continua y paga **reclamos** (*claims*, lo que los clientes cobran por siniestros) que llegan como un Poisson de tasa 2 por día, con montos exponenciales de media 1. Con una prima de $(1+\theta)\lambda m=2{,}5$ y $\theta=0{,}25$ (el recargo sobre el reclamo medio), ¿cuál es la probabilidad de **ruina** (*ruin*), de que la reserva baje de cero alguna vez? El estado es la reserva $R(t)$, que sube linealmente entre reclamos y baja de golpe con cada uno. Es **continuo**, pero el modelo sigue siendo de eventos discretos: entre dos reclamos la trayectoria es una recta conocida, así que la ruina solo puede ocurrir **en un reclamo**, el único evento que hay que agendar.

```
# la rutina del reclamo (reserva R, instante t, prima c por día)
dt = rng.exponential(1 / lam)           # tiempo hasta el reclamo
t += dt
R += prima * dt - rng.exponential(m)    # primas del tramo menos el monto del reclamo
if R < 0:                               # ruina: el evento termina la trayectoria
    ruina = True
```

*Diagrama: **Seis reservas en 30 días.** Cada trayectoria parte de 5, sube 2,5 por día y cae con cada reclamo; las que cruzan el cero se marcan con un punto y terminan. En esta muestra, dos de las seis se arruinan antes del día 30.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-8))

Para montos exponenciales hay una fórmula de la teoría del riesgo (el modelo de Cramér-Lundberg, que desarrollará el curso [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html), en preparación): con horizonte infinito, $\psi(u)=\frac1{1+\theta}\,e^{-\theta u/((1+\theta)m)}$, que para $u=5$ vale $0{,}8\,e^{-1}=0{,}2943$. La simulación estima un horizonte finito, y la ruina que ocurre después del horizonte se pierde: con 20 000 trayectorias, la fracción arruinada es $0{,}2875$ a 50 días, $0{,}2923$ a 200 y $0{,}2930$ a 1 000, con un intervalo de $\pm0{,}0063$. Lección general: la simulación debe correr hasta que lo que queda fuera del horizonte sea despreciable, y eso se ve cuando la estimación deja de cambiar.

## Herramientas: SimPy en Python y simmer en R

Escribir la lista de eventos a mano enseña cómo funciona, pero en proyectos grandes se usa una biblioteca. **SimPy** (Python) modela un sistema como **procesos**: funciones generadoras que describen la vida de una entidad con `yield`. `env.timeout(d)` dice «espérame $d$ unidades»; `Resource` es un cajero con su fila; `yield cajero.request()` es ponerse en la fila. Detrás, SimPy mantiene lo de este capítulo: un reloj `env.now` y una lista de eventos ordenada. En R, **simmer** hace lo mismo con **trayectorias**: `seize`, `timeout`, `release` y un generador de llegadas.

| Esta unidad | SimPy | simmer |
|---|---|---|
| reloj | `env.now` | `now(env)` |
| lista de eventos | interna de `env` | interna de `env` |
| llegadas | un proceso con `env.timeout(...)` y `env.process(...)` | `add_generator("llamada", tray, función)` |
| cajero con fila | `simpy.Resource(env, capacity=1)` | `add_resource("cajero", 1)` |
| rutina de llegada y de salida | las líneas antes y después de `yield` | `seize` y `release` |
| duración del servicio | `env.timeout(rng.exponential(...))` | `timeout(function() rexp(...))` |

### Práctica (en la terminal): Una cola de un servidor con SimPy, y el mismo guion en R con simmer

Vas a programar la cola del centro con SimPy, estimar la espera media para $\rho=0{,}5$, $0{,}8$ y $0{,}95$ y compararla con la fórmula $W_q=\rho/(\mu-\lambda)$. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Instala SimPy en el entorno:

```
pip install simpy
```

2. Guarda este programa como `cola_simpy.py`.

```
"""Cola de un servidor con SimPy: espera media en cola para rho = 0,5, 0,8 y 0,95 contra la fórmula de M/M/1.
Uso: python cola_simpy.py   (en la carpeta simulacion, con el entorno activado)
"""
import matplotlib.pyplot as plt
import numpy as np
import simpy

MU = 15 / 60  # cada cajero atiende 15 llamadas por hora = 0,25 por minuto (media de 4 minutos)

def simular(lam, n_clientes, rng):
    """Una corrida: devuelve la espera en cola (minutos) de cada uno de los n_clientes."""
    env = simpy.Environment()
    cajero = simpy.Resource(env, capacity=1)
    esperas = []

    def cliente(env):
        llegada = env.now
        with cajero.request() as turno:
            yield turno                                   # espera su turno
            esperas.append(env.now - llegada)
            yield env.timeout(rng.exponential(1 / MU))    # se atiende

    def fuente(env):
        for _ in range(n_clientes):
            yield env.timeout(rng.exponential(1 / lam))   # tiempo hasta la próxima llamada
            env.process(cliente(env))

    env.process(fuente(env))
    env.run()
    return np.array(esperas)

rng = np.random.default_rng(2026)
marcas = [1_000, 10_000, 100_000]
fig, ejes = plt.subplots(1, 3, figsize=(12, 3.6), sharex=True)
for eje, rho in zip(ejes, (0.5, 0.8, 0.95)):
    lam = rho * MU
    teoria = rho / (MU - lam)                             # Wq de M/M/1, en minutos
    w = simular(lam, 100_000, rng)
    acum = np.cumsum(w) / np.arange(1, w.size + 1)
    print(f"rho={rho}: lambda={lam * 60:.2f} por hora, Wq teórica={teoria:.2f} min")
    print("   una corrida, media acumulada:", {n: round(float(acum[n - 1]), 2) for n in marcas})
    medias = np.array([simular(lam, 10_000, rng).mean() for _ in range(10)])
    print(f"   10 corridas de 10 000: media {medias.mean():.2f}, desviación entre corridas {medias.std(ddof=1):.2f}")
    eje.plot(np.arange(1, w.size + 1), acum, label="media acumulada")
    eje.axhline(teoria, ls="--", color="k", label="teoría")
    eje.set_xscale("log")
    eje.set_title(f"rho = {rho}")
    eje.set_xlabel("clientes simulados")
ejes[0].set_ylabel("espera media en cola (min)")
ejes[0].legend()
plt.tight_layout()
plt.savefig("cola_simpy.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python cola_simpy.py
```

**Qué observar:** con semilla 2026 y $\mu=0{,}25$ por minuto, la espera teórica es $4$, $16$ y $76$ minutos. La media acumulada de una corrida de 100 000 llamadas queda en $4{,}28$, $3{,}70$ y $3{,}90$ a las 1 000, 10 000 y 100 000 llamadas para $\rho=0{,}5$; en $11{,}65$, $16{,}96$ y $16{,}59$ para $\rho=0{,}8$; y en $35{,}50$, $89{,}85$ y $73{,}65$ para $\rho=0{,}95$. El promedio de 10 corridas de 10 000 llamadas es $4{,}05$ (desviación entre corridas $0{,}22$), $15{,}79$ ($1{,}38$) y $63{,}55$ ($25{,}85$). Con $\rho$ cerca de 1 la estimación tarda mucho más en estabilizarse: la desviación entre corridas es el 5 % de la media con $\rho=0{,}5$ y el 41 % con $\rho=0{,}95$, y empezar vacío subestima (el **calentamiento**, *warm-up*: descartar el tramo inicial antes de promediar; es del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html)). Si `plt.show()` abre una ventana, ciérrala.

**El mismo guion en R.** En R instalado, o en [webR](https://webr.r-wasm.org/latest/) (R en el navegador, sin instalar nada; `simmer` se instala allí con `install.packages("simmer")`), guarda esto como `cola_simmer.R`:

```
# Cola de un servidor con simmer: espera media en cola para rho = 0,5, 0,8 y 0,95 contra la fórmula de M/M/1.
# Uso: Rscript cola_simmer.R   (en la carpeta simulacion; antes, install.packages("simmer") una vez)
library(simmer)
set.seed(2026)

mu <- 15 / 60                      # 15 llamadas por hora = 0,25 por minuto

corrida <- function(rho, n_clientes) {
  lam <- rho * mu
  cliente <- trajectory("cliente") |>
    seize("cajero", 1) |>
    timeout(function() rexp(1, mu)) |>
    release("cajero", 1)
  env <- simmer("centro") |>
    add_resource("cajero", capacity = 1) |>
    add_generator("llamada", cliente, function() rexp(1, lam))
  run(env, until = n_clientes / lam)
  llamadas <- get_mon_arrivals(env)
  llamadas <- llamadas[llamadas$finished, ]
  mean(llamadas$end_time - llamadas$start_time - llamadas$activity_time)   # espera en cola
}

for (rho in c(0.5, 0.8, 0.95)) {
  teoria <- rho / (mu - rho * mu)
  una <- corrida(rho, 100000)
  varias <- replicate(10, corrida(rho, 10000))
  cat(sprintf("rho = %.2f  teoria = %6.2f min  una corrida de 100000 = %6.2f  10 corridas de 10000: media %6.2f, desviacion %5.2f\n",
              rho, teoria, una, mean(varias), sd(varias)))
}
```

Ejecútalo con `Rscript cola_simmer.R`. R y NumPy no comparten generador: con semilla 2026 da, en una corrida de 100 000 llamadas, $3{,}99$, $17{,}07$ y $81{,}02$ minutos y, en 10 corridas de 10 000, medias de $4{,}06$, $16{,}22$ y $70{,}98$: las mismas conclusiones con otros números.

*Diagrama: **La media acumulada de la espera, desde una cola vacía.** Una corrida de 100 000 llamadas para cada $\rho$, en escala logarítmica, con el valor exacto en línea discontinua (4, 16 y 76 minutos). Es la misma corrida de SimPy de la práctica (semilla 2026), con las mismas cifras. Con $\rho=0{,}5$ la curva se acerca al valor en pocos miles de llamadas (3,9 al final); con $\rho=0{,}95$ vale 35,5 minutos a las 1 000 llamadas, sube a 89,9 a las 10 000, llega a 93 hacia las 23 000 y termina en 73,7: tarda decenas de miles de llamadas en asentarse.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-9))

*Diagrama: **Por qué $\rho$ cerca de 1 es difícil.** La curva exacta $W_q=4\rho/(1-\rho)$ minutos, que crece sin tope hacia $\rho=1$, y tres estimaciones simuladas con SimPy (promedio de 10 corridas de 10 000 llamadas, las de la práctica) con su intervalo del 95 %. Sobre la curva, el intervalo en $\rho=0{,}95$ es de $\pm16$ minutos, 20 % de la espera misma.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-10))

> **En la práctica.** **Dónde viven los eventos discretos.** Los centros de atención se dimensionan con simulaciones que parten de la fórmula de Erlang C y la corrigen con lo que no admite (abandonos, horarios, habilidades); las fábricas, los hospitales y los puertos se modelan igual. SimPy y `simmer` son de código abierto; AnyLogic, Arena y Simul8, comerciales, y todos descansan en el bucle de este capítulo.

## Ejercicios

**Ejercicio 7.1** ★☆☆. En la cola de un cajero con $\lambda=12$ y $\mu=15$ por hora, el reloj marca 10,0 minutos, hay 2 llamadas en el sistema (una en el cajero y una esperando), la próxima llegada está agendada a las 12,3 y la salida de la llamada en servicio a las 11,1. Describe el estado, el reloj y la lista después de procesar un evento, y después del siguiente. Supón que el siguiente servicio dura 3,0 minutos y el siguiente tiempo entre llegadas 5,0 minutos.

**Pista.** El menor de la lista es 11,1. Una salida con cola hace que la primera llamada de la fila pase al cajero.

**Solución.** Primero, la **salida** a las 11,1: el reloj pasa a 11,1; $n$ baja de 2 a 1; la llamada que esperaba pasa al cajero y se agenda su salida a $11{,}1+3{,}0=14{,}1$. La lista es: llegada 12,3 y salida 14,1. Segundo, la **llegada** a las 12,3: $n$ sube a 2, el cajero está ocupado y la llamada entra a la fila; se agenda la próxima llegada a $12{,}3+5{,}0=17{,}3$. La lista es: salida 14,1 y llegada 17,3.

**Ejercicio 7.2** ★☆☆. Una tienda recibe 30 clientes por hora y cada uno permanece en ella 12 minutos en promedio. ¿Cuántos clientes hay en la tienda en promedio? Si en la caja esperan 3 minutos en promedio, ¿cuántos hay en la fila de la caja?

**Pista.** Ley de Little con el tiempo en las mismas unidades que la tasa: 12 minutos son $0{,}2$ horas.

**Solución.** $L=\lambda W=30\cdot0{,}2=6$ clientes. En la fila, $L_q=\lambda W_q=30\cdot0{,}05=1{,}5$ clientes (3 minutos son $0{,}05$ horas). La ley no necesita saber cómo llegan ni cuánto dura cada uno.

**Ejercicio 7.3** ★★☆. Dos cajeros en serie con $\mu_1=15$ y $\mu_2=20$ por hora y llegadas $\lambda=12$ por hora. Calcula $W$ con el teorema de Burke y comprueba tu resultado simulando con el programa de este capítulo ampliado a dos etapas, con 100 000 llamadas.

**Pista.** La segunda etapa ve llegadas de Poisson de tasa 12 y es M/M/1 con $\mu_2=20$.

**Solución.** $W=\frac1{15-12}+\frac1{20-12}$ horas $=\frac13+\frac18=0{,}4583$ h $=27{,}5$ minutos (20 en la primera etapa y 7,5 en la segunda); la simulación da un valor muy cercano. El cuello de botella es la primera etapa.

**Ejercicio 7.4** ★★☆. Demuestra que la distribución estacionaria de M/M/2 es la de [(7.3)](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#eq:sim07-mm2) y que, con $\lambda=12$ y $\mu=15$, $P(\text{esperar})=0{,}2286$. Después calcula $W_q=L_q/\lambda$ y compáralo con la simulación del capítulo.

**Pista.** Ecuaciones de corte: $\lambda\pi_n=\min(n+1,2)\mu\,\pi_{n+1}$. Para $n\ge1$, $\pi_{n+1}=\rho\pi_n$ con $\rho=\lambda/(2\mu)$.

**Solución.** De $\lambda\pi_0=\mu\pi_1$, $\pi_1=a\pi_0$ con $a=0{,}8$; de $\lambda\pi_1=2\mu\pi_2$, $\pi_2=\frac{a^2}2\pi_0$; para $n\ge2$, $\pi_{n+1}=\rho\pi_n$ con $\rho=0{,}4$, y $\pi_n=\pi_0\frac{a^2}2\rho^{n-2}$. La suma es $\pi_0\bigl[1+a+\frac{a^2}{2}\frac1{1-\rho}\bigr]=1$, que da $\pi_0=1/2{,}3333=0{,}4286$. $P(n\ge2)=1-\pi_0-\pi_1=1-0{,}4286-0{,}3429=0{,}2286$. $L_q=\sum_{n\ge3}(n-2)\pi_n=\pi_0\frac{a^2}2\sum_{j\ge1}j\rho^j=\pi_0\frac{a^2}2\frac\rho{(1-\rho)^2}=0{,}1524$ y $W_q=0{,}1524/12$ horas $=0{,}7619$ minutos, contra $0{,}77$ de la simulación.

**Ejercicio 7.5** ★★★. Aplica la ley de Little a los cajeros para demostrar que, en M/M/1, la fracción de tiempo en que el cajero está ocupado es $\rho=\lambda/\mu$, y que en M/M/2 cada cajero está ocupado la fracción $\rho=\lambda/(2\mu)$ del tiempo. Comprueba el primer resultado con $P(n\ge1)$ en la distribución geométrica de M/M/1.

**Pista.** El «sistema» es la caja del cajero: una llamada permanece en ella $1/\mu$ en promedio y el número de llamadas en ella es 0 o 1.

**Solución.** En el subsistema «cajero» cada llamada pasa en promedio $1/\mu$ y llegan $\lambda$ por unidad de tiempo, así que $L_{\text{cajero}}=\lambda/\mu$. Con un solo cajero, $L_{\text{cajero}}=P(\text{ocupado})$, luego $P(\text{ocupado})=\rho$. Con $\pi_n=(1-\rho)\rho^n$, $P(n\ge1)=1-\pi_0=\rho$. Con dos cajeros, $L_{\text{cajeros}}=\lambda/\mu=2\rho$ cajeros ocupados en promedio, es decir $\rho$ por cajero si trabajan igual.

**Ejercicio 7.6** ★★★. En el modelo de reclamos con reservas, ¿cuántas trayectorias hacen falta para estimar $\psi(5)\approx0{,}2943$ con una semiamplitud del intervalo de $\pm0{,}005$ al 95 %? Demuestra que la ruina solo puede ocurrir en un instante de reclamo y estima $\psi(5)$ con un horizonte de 1 000 días y ese número de trayectorias.

**Pista.** Entre reclamos $R(t)=R(t_k)+c\,(t-t_k)$ es creciente. El error de una proporción es $\sqrt{p(1-p)/n}$.

**Solución.** Entre dos reclamos la reserva crece linealmente (con $c>0$), así que su mínimo en el tramo es el valor justo después del reclamo anterior; solo ahí puede ser negativa. Con $z=1{,}96$, $n\ge z^2\,p(1-p)/0{,}005^2=3{,}8416\cdot0{,}2077/0{,}000025\approx31\,900$ trayectorias. Con ese $n$ y 1 000 días se espera una estimación entre $0{,}289$ y $0{,}299$.

**Ejercicio 7.7** ★★★. Los clientes del centro **abandonan** si esperan más de un tiempo exponencial de media 10 minutos (cada uno trae el suyo). Diseña el programa de eventos: ¿qué cambia en la lista y en las rutinas? Dos diseños: un evento «abandono» por cada cliente que espera, o decidir el abandono cuando le toca el turno. ¿Cuál necesita cancelar eventos de la lista?

**Pista.** Si el abandono se agenda al entrar a la fila, pero el cliente pasa al cajero antes, ese evento ya no corresponde a nadie.

**Solución.** Con un evento «abandono» agendado al entrar a la fila, hay que **cancelarlo** si el cliente llega al cajero antes de su hora: se marca como inválido y la rutina lo ignora al sacarlo de la lista (cancelación perezosa). El otro diseño guarda con cada cliente su hora límite $a_i+P_i$ y, al quedar libre un cajero, descarta los de la cabeza de la fila cuya hora límite ya pasó. Para contar abandonos los dos dan la misma ley en FIFO; para el número de personas en la fila en cada instante, hace falta el primero. Datos de este tipo se usan en el [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html).

## Con la IA

### Prompt para la IA: Revisa mi bucle de eventos

```
Te voy a pasar mi programa de una cola de un servidor con heapq. Revisa, en orden: si saco el evento de menor hora, si acumulo el área de n antes de mover el reloj, si la llegada siempre agenda la siguiente y si la salida pasa al primero de la fila al cajero. Señala el primer error que veas sin arreglarlo por mí.
```

## La idea clave

Una simulación de eventos discretos es un reloj, una lista de eventos y un estado: se saca el evento de menor hora, el reloj salta hasta él, la rutina cambia el estado y agenda lo que sigue; lo medido se acumula como áreas. Con ese esqueleto se arman uno y dos cajeros, en serie y en paralelo, y se valida contra M/M/1, M/M/2 y la ley de Little, $L=\lambda W$, que se demuestra con un área. **En una simulación de eventos discretos el tiempo salta de evento en evento: el sistema solo cambia cuando algo ocurre.**

## Pruébate

### Pruébate

- **¿Qué contiene la lista de eventos de la cola de un cajero y por qué nunca tiene más de una llegada?**
  Respuesta: Los eventos agendados con su hora: la próxima llegada y, si el cajero está ocupado, su salida. Cada llegada agenda la siguiente.
- **¿Por qué el área bajo $n(t)$ se acumula antes de mover el reloj?**
  Respuesta: Porque $n$ vale lo mismo en todo el tramo anterior; se suma $n\cdot(\text{hora}-\text{reloj})$ con el reloj todavía en su valor viejo.
- **¿Por qué dos cajeros con una fila común esperan menos que con una fila por cajero?**
  Respuesta: Porque con la fila común nadie queda esperando mientras un cajero está libre; con dos filas puede pasar.
- **¿Qué dice la ley de Little y qué no necesita saber?**
  Respuesta: $L=\lambda W$: no necesita saber la distribución de las llegadas, la de los servicios ni la disciplina.
- **¿Por qué se simula M/M/1 aunque tenga fórmula?**
  Respuesta: Para validar el programa: si no reproduce el caso exacto, no se puede confiar en él cuando se le agrega lo que ya no tiene fórmula.
- **¿Por qué con $\rho=0{,}95$ la estimación tarda más en estabilizarse que con $\rho=0{,}5$?**
  Respuesta: Porque las esperas de llamadas seguidas están muy correlacionadas y la varianza de la media crece mucho cuando $\rho\to1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué las salidas de una M/M/1 estable forman un proceso de Poisson (el teorema de Burke) y qué papel juega la reversibilidad?
   Pista: busca «Burke's theorem reversibility M/M/1 departures».
2. ¿Qué es un proceso regenerativo y cómo permite probar que los promedios en el tiempo convergen?
   Pista: busca «regenerative process renewal reward theorem queue».
3. ¿Qué cambia en la simulación si los servicios no son exponenciales (por ejemplo, constantes o lognormales) y por qué ya no basta con el número de llamadas como estado?
   Pista: busca «M/G/1 queue Pollaczek Khinchine».
4. ¿Qué es el modelo de Engset para una población finita de fuentes y en qué se diferencia de una cola con llegadas de Poisson?
   Pista: busca «Engset model finite source queue».

## Para saber más

### Para saber más

- [SimPy](https://simpy.readthedocs.io/en/latest/) · la documentación de la biblioteca de simulación de eventos discretos en Python, en inglés
- [simmer](https://r-simmer.org/) · simulación de eventos discretos en R con trayectorias, en inglés
- [Little's law](https://en.wikipedia.org/wiki/Little%27s_law) · el enunciado, las hipótesis y los ejemplos, en inglés
- [Lindley equation](https://en.wikipedia.org/wiki/Lindley_equation) · la recursión de la espera de una cola de un servidor, en inglés
