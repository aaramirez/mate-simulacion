---
titulo: "Simulación: generalidades y el método de Monte Carlo"
curso: "Simulación"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Simulación: generalidades y el método de Monte Carlo

*Un centro de atención con un solo cajero recibe 12 llamadas por hora y cada una dura 4 minutos en promedio. ¿Cuánto espera una llamada en la cola? Con esos supuestos hay una fórmula que da 16 minutos. Pero si hay dos tipos de llamada, prioridades, clientes que cuelgan y turnos de descanso, la fórmula desaparece y queda un recurso general: hacer que la computadora juegue el experimento muchas veces y promediar. Este capítulo dice qué es un modelo de simulación, cuándo conviene y cuándo no, y por qué el promedio de copias independientes (el método de Monte Carlo) funciona: es insesgado, su varianza es σ²/n y su error baja como 1/√n sin importar la dimensión. Cuatro veces más simulaciones dan la mitad del error, y esa regla se verifica con dardos en un cuadrado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html.

El material de Matemática está en proceso de curado: puede tener errores.

Algunas cuentas no se pueden hacer con lápiz y papel: la espera media en una cola con dos cajeros y clientes impacientes, la probabilidad de ruina de una cartera, el costo de un inventario con demanda irregular. Aun así se pueden **estimar**: se programa el sistema, se le deja correr muchas veces con números aleatorios y se promedia lo que sale. Este capítulo da el marco y el método más simple; los siguientes enseñan de dónde salen los números aleatorios (cap. 2), cómo se generan las variables (caps. 3 a 6), cómo se simula un sistema en el tiempo (cap. 7) y cómo se mide y se reduce el error (caps. 8 y 9). Se apoya en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/) (esperanza y varianza: [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html); sumas y teoremas límite: [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)) y en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/) (las leyes de los grandes números y el teorema central del límite).

Tres ejemplos acompañan al curso: «El centro de atención», «El jugador» y «Las llamadas que abandonan». Los dos primeros se presentan abajo; el tercero (60 llamadas con su espera y si el cliente colgó) aparece en los caps. 10 y 11. Todos son **ficticios**, igual que las cifras con las que se cuentan, y todas las simulaciones usan la semilla 2026.

**Observación 1.1** (El centro de atención). Un centro de atención recibe llamadas de Poisson con $\lambda=12$ **por hora** (una cada 5 minutos) y cada cajero (agente) atiende en un tiempo exponencial de media **4 minutos**, o sea $\mu=15$ por hora. Es el mismo centro de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/03-proceso-de-poisson.html). Con **un cajero** la utilización es $\rho=\lambda/\mu=0{,}8$, la espera media en la cola es $W_q=16$ minutos y en el sistema, $W=20$. Con **dos cajeros** en paralelo y cola común, $\rho=0{,}4$ y $W_q=0{,}76$ minutos. En la notación de Kendall, «M/M/1» y «M/M/2» son llegadas de Poisson, servicios exponenciales y uno o dos cajeros; el [cap. 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html) los simula. La teoría de colas es de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html); aquí valida la simulación.

**Observación 1.2** (El jugador). Apuesta un peso al rojo de la ruleta americana (gana con probabilidad $p=18/38$), empieza con 10 pesos y se retira al llegar a 20 o al quedarse sin nada. Es el jugador de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/02-paseo-al-azar.html): se arruina con probabilidad $0{,}7415$, exacta, y sirve de banco de pruebas.

## Modelos de simulación: estáticos y dinámicos, discretos y continuos, deterministas y estocásticos

> **Imagínalo así.** Un piloto aprende en un **simulador de vuelo**: una cabina que reproduce lo esencial de un avión (los mandos, el viento, las fallas) sin arriesgar uno de verdad. El simulador es un modelo, y sirve porque se puede equivocar mil veces y repetir el ensayo con otras condiciones. Un modelo de simulación es lo mismo para un sistema de interés: un ensayo barato que se repite cuanto haga falta.

**Definición 1.3** (modelo y simulación). Un **modelo** (*model*) es una descripción simplificada de un sistema: sus componentes, sus reglas y sus entradas. **Simular** (*to simulate*) es hacer funcionar el modelo en la computadora para ver qué salidas produce. Si el modelo tiene azar, cada corrida da un resultado distinto y lo que se estudia es la **distribución** de la salida, sobre todo su esperanza.

Los modelos se clasifican con tres preguntas, y las respuestas dicen qué técnica hace falta.

- **¿Tiene reloj?** Un modelo **estático** (*static*) no representa el paso del tiempo: es una cuenta que se hace de una vez, como la probabilidad de que dos de 23 personas cumplan años el mismo día. Uno **dinámico** (*dynamic*) evoluciona en el tiempo: la cola del centro de atención, el saldo del jugador, un inventario.
- **¿Cómo cambia el estado?** En un modelo **discreto** (*discrete*) el estado cambia en instantes aislados, por eventos (llega una llamada, termina una atención) y entre eventos no pasa nada. En uno **continuo** (*continuous*) el estado varía en todo instante, como la carga de una batería o la posición de una partícula. Los modelos de eventos discretos son el tema del [cap. 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html); los continuos con azar aparecen en el [cap. 6](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html).
- **¿Hay azar?** Un modelo **determinista** (*deterministic*) da siempre la misma salida con las mismas entradas. Uno **estocástico** (*stochastic*) incluye variables aleatorias: hay que simularlo muchas veces.

*Diagrama: **Los modelos en una cuadrícula.** Filas: estático y dinámico. Columnas: discreto y continuo. Cada celda tiene un ejemplo determinista y uno estocástico. Están sombreadas las dos celdas con las que empieza el curso: π con dardos (estático, continuo, estocástico) y la cola del centro de atención (dinámico, discreto, estocástico).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-1))

**«Monte Carlo» y «simulación» no son lo mismo.** El *método de Monte Carlo* estima una esperanza (o una integral) con muestras aleatorias, aunque el problema no tenga tiempo ni azar: el área de un círculo es determinista y estática, y se puede estimar con dardos. La *simulación* reproduce un sistema que evoluciona, como la cola, y casi siempre usa Monte Carlo para promediar sus corridas. Y **un modelo se juzga por su propósito, no por su detalle**: uno más detallado cuesta más programarlo, correrlo y alimentarlo con datos.

## Cuándo simular y cuándo no: el modelo analítico primero

**Primero se intenta calcular.** Una fórmula es exacta, tarda microsegundos y muestra cómo depende la respuesta de cada parámetro; una simulación da un valor aproximado, con un error que hay que medir, y hay que correrla otra vez por cada valor.

**Ejemplo 1.4** (tres respuestas exactas en una línea). Con un cajero, $W_q=\rho/(\mu-\lambda)$ da con $\lambda=12$ y $\mu=15$ por hora $0{,}2667$ horas, **16 minutos**. Entre 23 personas, la probabilidad de que dos cumplan años el mismo día es $1-\frac{365\cdot364\cdots343}{365^{23}}=0{,}5073$. Y la ruina del jugador es $0{,}7415$. Las tres son instantáneas; simularlas sirve para validar un programa, no para dar la respuesta.

¿Para qué simular, entonces? Porque cada fórmula resuelve un **caso especial**, y los sistemas reales se salen de él con un detalle más:

- La fórmula de $W_q$ supone llegadas de Poisson y servicio exponencial con un solo tipo de llamada. Con dos tipos, uno con prioridad, clientes que cuelgan a los 10 minutos y agentes que descansan por turnos, no hay fórmula; la simulación cambia una línea por cada regla nueva.
- Un seguro, un portafolio o una fábrica combinan muchas fuentes de azar con reglas no lineales.
- A veces se quiere toda la **distribución** de la salida (la probabilidad de esperar más de 30 minutos), y la fórmula da solo la media.
- Una fórmula aproximada (como las de Erlang para centros de atención) se **valida** simulando el caso detallado.

Simular tiene costos propios: el resultado trae error, el cómputo crece con la precisión, **no explica** por qué y una simulación mal construida da con mucha seguridad una respuesta equivocada. La regla práctica: *calcula todo lo que puedas, simula lo que no, y simula también lo que calculaste, una vez, para saber que el programa está bien.*

*Diagrama: **¿Calcular o simular?** Primera pregunta: ¿hay fórmula exacta? Si la hay se calcula, y se simula una vez para validar. Si no, ¿se puede simplificar el modelo hasta que la tenga? Entonces se calcula el simple y se simula el completo para medir lo que se pierde. Si tampoco, ¿se saben sortear las entradas? Entonces se simula. Si no, falta primero el modelo de entrada (cap. 8).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-4))

> **Laboratorio interactivo: ¿Simular o calcular? Elige un problema (cumpleaños, cola M/M/1 o ruina), apuesta qué conviene y compara la respuesta exacta con la simulada y el tiempo de cada una**
>
> **Apuesta antes de mirar.** Elige el problema y pulsa «Apuesto: calcular» o «Apuesto: simular»; después, «Revelar». El laboratorio muestra el valor exacto (línea verde), la estimación simulada con su intervalo del 95 % y los tiempos de los dos, medidos en tu navegador. El cuarto problema le pone a la ruina un tope de 60 apuestas: ya no hay fórmula de una línea, el cálculo exacto necesita **programación dinámica** (*dynamic programming*, resolver el problema paso a paso hacia atrás) y la simulación sigue siendo corta. Sube n: el intervalo se cierra y el tiempo de simulación crece; el del cálculo no.
>

>
> Antes de revelar, apuesta con un botón qué conviene aquí. Los tiempos son los de tu navegador, no los de un lenguaje compilado: miden proporciones, no segundos universales.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-lab-3

## Monte Carlo: una esperanza estimada con un promedio de copias independientes

La idea del método cabe en una frase: **lo que se quiere es una esperanza, y una esperanza se estima con un promedio.** Casi cualquier cantidad de interés lo es: una probabilidad es la esperanza de un indicador, $P(A)=E\,\mathbf 1_A$; la espera media de una llamada, la esperanza de su espera; una integral sobre el cubo unidad, la esperanza de la función en un punto uniforme.

**Definición 1.5** (estimador de Monte Carlo). Sea $X$ una variable aleatoria (o vector) que se sabe sortear y $h$ una función con $E|h(X)|<\infty$. Se quiere $\theta=E\,h(X)$. Sean $X_1,\dots,X_n$ copias **independientes** de $X$ y $Y_i=h(X_i)$. El **estimador de Monte Carlo** (*Monte Carlo estimator*) es

$$
\hat\theta_n=\frac1n\sum_{i=1}^nY_i .\tag{1.1}
$$

Se escribe $\sigma^2=\operatorname{Var}h(X)$ cuando es finita; $n$ es el número de **réplicas** (*replications*).

El ejemplo clásico es π. Se lanzan dardos al azar en el cuadrado $[0,1]^2$: $X=(U_1,U_2)$ con $U_1,U_2$ uniformes independientes. El dardo cae dentro del cuarto de círculo $x^2+y^2\le1$ con probabilidad igual a su área, $\pi/4$. Por eso $Y=4\cdot\mathbf 1\{U_1^2+U_2^2\le1\}$ tiene $E\,Y=\pi$, y el promedio de $n$ valores de $Y$ estima π. Cada $Y$ vale 0 o 4, de modo que $\sigma^2=16\cdot\frac\pi4\bigl(1-\frac\pi4\bigr)$ y $\sigma=1{,}6422$: cada dardo informa poco, y por eso se necesitan muchos.

*Diagrama: **π con 400 dardos.** Los dardos que caen dentro del cuarto de círculo (azul) y los que caen fuera (cálido) en una tirada con semilla 2026; la fracción de dentro, multiplicada por 4, estima π. A la derecha, el razonamiento: $P(\text{dentro})=\pi/4$, $Y=4\cdot\mathbf 1\{\text{dentro}\}$, $E\,Y=\pi$ y $\sigma=1{,}6422$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-3))

El método completo, con su medida de error, es un algoritmo de seis pasos; los tres últimos se justifican en las dos secciones que siguen.

*Diagrama: **Monte Carlo con su intervalo.** Se escribe $\theta=E\,h(X)$, se fijan $n$ y la semilla, se repite $n$ veces «sortear $X_i$ y calcular $Y_i=h(X_i)$», se promedia, se calcula $S/\sqrt n$ y el intervalo $\hat\theta_n\pm1{,}96\,S/\sqrt n$. Si el semiancho no alcanza, se sube $n$ y se repite: cuatro veces más simulaciones dan la mitad del error.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-2))

En NumPy es una línea por paso. Con `default_rng(2026)` y 10 000 dardos, el estimador da 3,1324 (con los primeros 1 000, 3,12):

```
import numpy as np

rng = np.random.default_rng(2026)
u = rng.random((10_000, 2))                 # 10 000 dardos en el cuadrado
dentro = (u**2).sum(axis=1) <= 1            # ¿cae en el cuarto de círculo?
print(4 * dentro.mean())                     # 3.1324
```

**Observación 1.6** (de dónde viene el nombre). Estimar una cantidad determinista con experimentos al azar es anterior a las computadoras (la aguja de Buffon, de 1777, estima π lanzando agujas sobre un piso rayado). El método tomó su forma actual en la década de 1940 en Los Álamos, cuando Ulam, von Neumann y Metropolis lo usaron para simular neutrones en el proyecto Manhattan. Metropolis propuso el nombre «Monte Carlo», por el casino de Mónaco.

> **Laboratorio interactivo: Lanza dardos a un cuadrado y mira la estimación de π y su intervalo de confianza cerrarse con más dardos**
>
> Mueve el número de dardos de 10 a 100 000. Arriba se dibujan los dardos (los de dentro, en azul; los de fuera, en cálido); abajo, la estimación acumulada contra n en escala logarítmica, con la banda del intervalo del 95 % y π como línea discontinua. La lectura compara el error real con el error estándar exacto $\sigma/\sqrt n$. Cambia la semilla varias veces: el intervalo debe cubrir a π unas 19 de cada 20 veces.
>
> Mueve n de 10 a 100 000: la estimación 4·(dentro)/n baja y sube al principio y se aquieta; la banda se cierra como 1/√n. Con «Otra semilla» cambia la tirada, no el ancho de la banda. Se dibujan solo los primeros 4 000 dardos.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-lab-1

## Por qué funciona y cuánto se equivoca: la ley de los grandes números y el teorema central del límite

Hay tres hechos. El primero se demuestra completo; los otros dos son teoremas conocidos, la **ley fuerte de los grandes números** (*strong law of large numbers*) y el **teorema central del límite** (*central limit theorem*, TCL), que aquí solo se enuncian.

**Teorema 1.7** (media y varianza del estimador). Con $Y_1,\dots,Y_n$ independientes e idénticamente distribuidas, de media $\theta$ y varianza $\sigma^2<\infty$: **(a)** $E\,\hat\theta_n=\theta$ (el estimador es **insesgado**, *unbiased*); **(b)** $\operatorname{Var}\hat\theta_n=\sigma^2/n$; **(c)** la varianza muestral $S_n^2=\frac1{n-1}\sum_{i=1}^n(Y_i-\hat\theta_n)^2$ es un estimador insesgado de $\sigma^2$.

**Demostración · [Teorema 1.7](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#sim01-insesgado).** (a) Por linealidad de la esperanza, $E\,\hat\theta_n=\frac1n\sum_iE\,Y_i=\frac1n\,n\theta=\theta$.

(b) Como los $Y_i$ son independientes, la varianza de la suma es la suma de las varianzas: $\operatorname{Var}\hat\theta_n=\frac1{n^2}\sum_i\operatorname{Var}Y_i=\frac1{n^2}\,n\sigma^2=\sigma^2/n$.

(c) Se escribe $\sum_i(Y_i-\hat\theta_n)^2=\sum_i(Y_i-\theta)^2-n(\hat\theta_n-\theta)^2$ (se desarrolla $Y_i-\hat\theta_n=(Y_i-\theta)-(\hat\theta_n-\theta)$ y se usa que $\sum_i(Y_i-\theta)=n(\hat\theta_n-\theta)$). Al tomar esperanza, $E\sum_i(Y_i-\theta)^2=n\sigma^2$ y $E\,n(\hat\theta_n-\theta)^2=n\operatorname{Var}\hat\theta_n=\sigma^2$ por (b). Entonces $E\sum_i(Y_i-\hat\theta_n)^2=(n-1)\sigma^2$ y $E\,S_n^2=\sigma^2$. $\blacksquare$

∎

(a) dice que el estimador **no se equivoca en promedio**; (b), **cuánto se equivoca**: la desviación típica de $\hat\theta_n$ es $\sigma/\sqrt n$; y (c), que $\sigma$, que no se conoce, **se estima con los mismos datos**.

**Teorema 1.8** (ley fuerte de los grandes números (se enuncia)). Con las hipótesis anteriores (basta $E|Y|<\infty$), $\hat\theta_n\to\theta$ con probabilidad 1 cuando $n\to\infty$. Es la **consistencia** (*consistency*) del estimador: con suficientes simulaciones el error se hace tan pequeño como se quiera. Se demuestra en [Probabilidades avanzadas, cap. 7](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html).

**Teorema 1.9** (teorema central del límite (se enuncia)). Con $0<\sigma^2<\infty$, $\sqrt n\,(\hat\theta_n-\theta)/\sigma$ converge en distribución a $N(0,1)$. Se demuestra en [Probabilidades avanzadas, cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html) y se usa en [Probabilidad, cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html).

La consistencia dice que el método converge; el TCL dice **cómo**: el error se reparte como una normal de desviación $\sigma/\sqrt n$. Falta un detalle para el intervalo: $\sigma$ es desconocida.

**Corolario 1.10** (intervalo de confianza asintótico). Sea $z=z_{1-\alpha/2}$ el cuantil de la normal estándar (1,96 para $\alpha=0{,}05$). Con $0<\sigma^2<\infty$,

$$
\lim_{n\to\infty}P\Bigl(\theta\in\Bigl[\hat\theta_n-z\frac{S_n}{\sqrt n},\ \hat\theta_n+z\frac{S_n}{\sqrt n}\Bigr]\Bigr)=1-\alpha .\tag{1.2}
$$

**Demostración · [Corolario 1.10](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#sim01-intervalo).** Se escribe $\dfrac{\hat\theta_n-\theta}{S_n/\sqrt n}=\dfrac{\sigma}{S_n}\cdot\dfrac{\sqrt n(\hat\theta_n-\theta)}{\sigma}$. El segundo factor converge en distribución a $N(0,1)$ por el [Teorema 1.9](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#sim01-tcl). Para el primero, $S_n^2=\frac n{n-1}\bigl(\frac1n\sum Y_i^2-\hat\theta_n^2\bigr)$, y por la ley fuerte aplicada a $Y_i^2$ y a $Y_i$, $S_n^2\to E\,Y^2-\theta^2=\sigma^2$ con probabilidad 1; entonces $\sigma/S_n\to1$. Por el lema de Slutsky (si $A_n\to1$ en probabilidad y $B_n\to B$ en distribución, $A_nB_n\to B$), el cociente converge a $N(0,1)$, es decir, $P\bigl(|\hat\theta_n-\theta|\le zS_n/\sqrt n\bigr)\to P(|N(0,1)|\le z)=1-\alpha$. $\blacksquare$

∎

Se reporta **la estimación, su error estándar y el intervalo**. Con 1 000 dardos salieron 780 dentro: $\hat\theta=3{,}12$, error estándar estimado $0{,}0524$ e intervalo $(3{,}017;\ 3{,}223)$, que cubre a π. El 95 % no es la probabilidad de que π esté en *este* intervalo (π es fijo), sino la fracción de intervalos construidos así que cubren a π; una de cada veinte falla. Y es **asintótico**: con $n$ pequeño o con una distribución muy asimétrica, la cobertura real es menor que la nominal. El laboratorio 1 deja contar la cobertura con distintas semillas.

*Diagrama: **La estimación se aquieta.** Estimación de π con los primeros $n$ dardos de la tirada con semilla 2026, de 10 a 10 000, en escala logarítmica horizontal. La banda azul es el intervalo del 95 % y se cierra como $1/\sqrt n$. Con $n=100$ la estimación es 3,28, con 1 000 es 3,12 y con 10 000 es 3,1324.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-5))

## El error estándar y la regla 1/√n: cuatro veces más simulaciones para la mitad del error

La cantidad que gobierna todo es el **error estándar** (*standard error*) del estimador, $\operatorname{EE}(\hat\theta_n)=\sigma/\sqrt n$, que se estima con $S_n/\sqrt n$. Como depende de $n$ solo por $1/\sqrt n$:

$$
\frac{\operatorname{EE}(\hat\theta_{4n})}{\operatorname{EE}(\hat\theta_n)}=\frac{1}{2},\qquad
\frac{\operatorname{EE}(\hat\theta_{100n})}{\operatorname{EE}(\hat\theta_n)}=\frac1{10}.\tag{1.3}
$$

**Cuatro veces más simulaciones dan la mitad del error, y cada decimal más de precisión cuesta cien veces más.** Con π:

| Dardos $n$ | Error estándar $\sigma/\sqrt n$ |
|---|---|
| 100 | 0,1642 |
| 1 000 | 0,0519 |
| 10 000 | 0,0164 |
| 100 000 | 0,0052 |

Para fijar la precisión se invierte la fórmula: un semiancho $\varepsilon$ con confianza $1-\alpha$ pide

$$
n\ \ge\ \Bigl(\frac{z\,\sigma}{\varepsilon}\Bigr)^2 .\tag{1.4}
$$

Para π con $\varepsilon=0{,}01$: $n\ge(1{,}96\cdot1{,}6422/0{,}01)^2\approx103\,600$ dardos. Para $\varepsilon=0{,}001$ son unos 10,4 millones. Como $\sigma$ no se conoce de antemano, una corrida **piloto** la estima y luego se calcula $n$; el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) lo formaliza.

*Diagrama: **La regla $1/\sqrt n$ en escala logarítmica.** El error estándar de π contra el número de dardos es una recta de pendiente $-\tfrac12$. Los puntos verdes son el valor exacto $\sigma/\sqrt n$; los azules, la desviación observada en 400 repeticiones. Un escalón marca que multiplicar $n$ por 4 divide el error entre 2.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-6))

La regla es buena y mala noticia a la vez. Es **lenta**: pasar de dos a seis cifras multiplica el trabajo por diez mil. Pero es **universal**: no pide que $h$ sea derivable ni continua, ni una dimensión particular, solo que $\sigma^2$ sea finita. Para atacar la lentitud se reduce $\sigma$ ([cap. 9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html)).

> **Laboratorio interactivo: La regla 1/√n: mira el error estándar contra n en escala log-log, predice cuántas simulaciones hacen falta para la mitad del error y compruébalo**
>
> **Predice antes de comprobar.** Mueve «n₀» y tu factor, y pulsa «Comprobar»: el laboratorio repite el experimento de los dardos R veces con n₀, con tu factor y con 4n₀, y mide la desviación de las estimaciones. La recta verde es $\sigma/\sqrt n$; los puntos azules, lo simulado. Con R pequeño los puntos tiemblan: cada desviación estimada con R repeticiones tiene un error relativo de orden $1/\sqrt{2R}$.
>
> Antes de comprobar, apuesta: ¿por cuánto hay que multiplicar el número de dardos para que el error estándar se reduzca a la mitad? Pulsa «Comprobar»: el laboratorio repite el experimento R veces con n₀, con tu factor y con 4n₀, y mide la desviación de las estimaciones de cada uno.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-lab-4

## Integrar por Monte Carlo y la maldición de la dimensión

Una integral sobre el cubo unidad es una esperanza. Si $U$ es uniforme en $[0,1]^d$ y $g$ es integrable,

$$
\int_{[0,1]^d}g(x)\,dx=E\,g(U),\tag{1.5}
$$

y el estimador de Monte Carlo es el promedio de $g$ en $n$ puntos al azar. Una región cualquiera se trata igual: se muestrea en una caja que la contiene y se multiplica por el volumen de la caja. La alternativa clásica son las **cuadraturas** (*quadrature rules*), que evalúan $g$ en puntos fijos; su teoría es de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) (curso en preparación). Aquí basta una para comparar: la **regla del punto medio** (*midpoint rule*) en una **rejilla** (*grid*) de $k$ puntos por eje.

En una dimensión la rejilla gana por mucho: la regla del punto medio tiene error de orden $k^{-2}$ para funciones suaves, contra $n^{-1/2}$ de Monte Carlo. Pero en dimensión $d$ la rejilla de $k$ puntos por eje usa $N=k^d$ puntos, y su error, de orden $k^{-2}$, es en función de $N$ de orden $N^{-2/d}$. Monte Carlo sigue en $N^{-1/2}$. Las dos tasas se cruzan en $d=4$: **desde unas cinco dimensiones, el azar le gana a la rejilla.** Y no es solo cuestión de tasa: una rejilla de 10 puntos por eje necesita $10^d$ puntos, un millón en $d=6$ y $10^{20}$ en $d=20$. Esa explosión se llama la **maldición de la dimensión** (*curse of dimensionality*).

*Diagrama: **La rejilla contra el azar, en dos dimensiones.** Con 64 puntos, la rejilla de $8\times8$ solo toma 8 valores distintos de cada coordenada (marcas bajo el cuadrado); los 64 puntos al azar toman 64 valores distintos. En dimensión 20 con solo dos puntos por eje, la rejilla ya pide $2^{20}=1\,048\,576$ puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-7))

*Diagrama: **Puntos que pide cada método.** Número de puntos de una rejilla de 10 por eje ($10^d$) y de 2 por eje ($2^d$) contra la dimensión, en escala logarítmica, y la línea horizontal de Monte Carlo con $10^5$ puntos, que no cambia con $d$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-8))

La razón de fondo es el resultado central de esta sección, y se demuestra con lo que ya se tiene.

**Proposición 1.11** (el error de Monte Carlo no depende de la dimensión). Sea $g:[0,1]^d\to\mathbb R$ con $\theta=\int g$ y $\sigma_g^2=\int g^2-\theta^2<\infty$. El estimador $\hat\theta_n=\frac1n\sum g(U_i)$, con $U_i$ uniformes independientes en el cubo, cumple $E\,\hat\theta_n=\theta$ y $\operatorname{EE}(\hat\theta_n)=\sigma_g/\sqrt n$: la **tasa** $n^{-1/2}$ es la misma para todo $d$. Si además $|g|\le M$ en el cubo, entonces $\operatorname{EE}(\hat\theta_n)\le M/\sqrt n$ **para toda dimensión**.

**Demostración · [Proposición 1.11](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#sim01-dimension).** Los $Y_i=g(U_i)$ son independientes e idénticamente distribuidos con media $\theta=\int g$ y varianza $\sigma_g^2=\int g^2-\theta^2$, que son esperanzas respecto de la uniforme del cubo. El [Teorema 1.7](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#sim01-insesgado) da $E\,\hat\theta_n=\theta$ y $\operatorname{Var}\hat\theta_n=\sigma_g^2/n$ sin usar $d$ en ninguna parte: la dimensión solo entra a través de la función $g$ y su varianza $\sigma_g^2$, no de la tasa. Si $|g|\le M$, $\sigma_g^2\le E\,g(U)^2\le M^2$ y el error estándar es a lo sumo $M/\sqrt n$. $\blacksquare$

∎

**La tasa no depende de $d$; la constante $\sigma_g$ sí puede depender.** Con $g(x)=e^{-\|x\|^2}$, que vale entre 0 y 1 en cualquier dimensión, el error estándar absoluto con $n=10^5$ nunca pasa de $1/\sqrt{10^5}=0{,}0032$. Su integral y la desviación de una copia son, con $I_1=\int_0^1e^{-x^2}dx=0{,}746824$ e $I_2=\int_0^1e^{-2x^2}dx=0{,}598144$,

$$
\theta_d=I_1^{\,d},\qquad \sigma_d^2=I_2^{\,d}-I_1^{\,2d}.\tag{1.6}
$$

| $d$ | $\theta_d$ | $\sigma_d$ | Error estándar con $n=10^5$ | Error relativo |
|---|---|---|---|---|
| 1 | 0,746824 | 0,2010 | 0,00064 | 0,085 % |
| 5 | 0,232323 | 0,1503 | 0,00048 | 0,20 % |
| 20 | 0,00291318 | 0,005087 | 0,000016 | 0,55 % |

El error **absoluto** baja con $d$ porque la integral misma se achica; el **relativo** sube, porque $\sigma_d/\theta_d=\sqrt{(I_2/I_1^2)^d-1}$, con $I_2/I_1^2=1{,}0724$, crece exponencialmente (con una base muy cercana a 1). En $d=20$ el error relativo con $10^5$ simulaciones es del 0,55 %; una rejilla con los mismos puntos tendría **un** punto por eje y un error del 131 %.

*Diagrama: **Absoluto y relativo.** Para $d=1$, $5$ y $20$: la integral $\theta_d$, la desviación de una copia $\sigma_d$ y el error estándar con $10^5$ puntos, en escala logarítmica. El error absoluto baja de $6{,}4\times10^{-4}$ a $1{,}6\times10^{-5}$ y el relativo sube de 0,085 % a 0,55 %.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-9))

Con $N=10^5$ puntos, la rejilla en $d=5$ usa $k=10$ por eje y se equivoca un 0,21 %, igual que Monte Carlo (0,20 %): ese es el cruce. En $d=8$ ($k=4$) son 2,1 % contra 0,27 %; en $d=10$ ($k=3$), 4,7 % contra 0,32 %.

> **Laboratorio interactivo: Monte Carlo contra la cuadrícula: sube la dimensión de una integral y compara el error de los dos métodos con el mismo número de puntos**
>
> La integral es $\int_{[0,1]^d}e^{-\|x\|^2}dx=0{,}746824^d$. Sube $d$ (o haz clic en la gráfica) con $N=100\,000$: la línea cálida es el error de la rejilla de punto medio con $k^d\le N$ puntos y la verde, el error estándar teórico de Monte Carlo; el punto azul es el error de la corrida simulada. Abajo, el error de cada método en el eje del cero (el valor exacto), con el intervalo de Monte Carlo. Baja $N$ a 100 y mira cómo el cruce se mueve hacia dimensiones más bajas.
>
> Sube d con N fijo. La rejilla reparte N puntos en k por eje con kᵈ ≤ N: en d = 10 con 100 000 puntos son k = 3 por eje, y en d = 20, k = 1, un solo punto en el centro. Monte Carlo usa los N puntos al azar, y su error relativo apenas sube. Haz clic en la gráfica de arriba para elegir d.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-lab-2

### Práctica (en la terminal): Crea la carpeta de prácticas del curso y estima por Monte Carlo la integral de exp(−‖x‖²) en el cubo [0, 1]ᵈ para d = 1, 5 y 20

Vas a crear la carpeta de prácticas del curso, `simulacion`, con su entorno virtual, y a estimar $\int_{[0,1]^d}e^{-\|x\|^2}dx=0{,}746824^d$ con $n=100\,000$ puntos para $d=1$, $5$ y $20$, con su error estándar y su intervalo del 95 %. Necesitas Python 3.10 o más reciente. Estos comandos crean la carpeta, que usan todas las prácticas del curso, e instalan NumPy, SciPy y Matplotlib.

```
# Windows
mkdir $HOME\simulacion
cd $HOME\simulacion
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib

# macOS y Linux
mkdir -p ~/simulacion
cd ~/simulacion
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib
```

1. Guarda este programa como `integral_dimension.py` dentro de `simulacion`.

```
"""Integral de exp(-|x|^2) en el cubo [0, 1]^d por Monte Carlo, para d = 1, 5 y 20.

Uso: python integral_dimension.py   (en la carpeta simulacion, con el entorno activado;
escribe integral_dimension.png)
"""
import math

import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
n = 100_000
I1 = math.sqrt(math.pi) / 2 * math.erf(1)        # integral de exp(-x^2) en [0, 1] = 0,746824

fig, ejes = plt.subplots(1, 2, figsize=(11, 4.2))
print(f"{'d':>3} {'exacta':>11} {'estimación':>11} {'error est.':>11} {'error rel.':>10}  intervalo del 95 %")
for k, d in enumerate((1, 5, 20)):
    x = rng.random((n, d))                        # n puntos uniformes en el cubo
    y = np.exp(-(x**2).sum(axis=1))               # h(X) = exp(-|X|^2)
    est = y.mean()
    ee = y.std(ddof=1) / math.sqrt(n)             # error estándar estimado
    exacta = I1**d
    print(f"{d:>3} {exacta:>11.6g} {est:>11.6g} {ee:>11.3g} {100 * ee / est:>9.3f} %"
          f"  ({est - 1.96 * ee:.6g}; {est + 1.96 * ee:.6g})")
    # error estándar relativo con cada n (acumulado): baja como 1/raiz(n) en las tres dimensiones
    m = np.arange(1, n + 1)
    var = np.cumsum(y**2) / m - (np.cumsum(y) / m) ** 2
    paso = np.unique(np.logspace(1, 5, 60).astype(int)) - 1
    ejes[0].loglog(m[paso], np.sqrt(var[paso] / m[paso]) / (np.cumsum(y)[paso] / m[paso]), label=f"d = {d}")
    ejes[1].errorbar([k], [est / exacta], yerr=[1.96 * ee / exacta], fmt="o", capsize=5, label=f"d = {d}")
    # la rejilla de punto medio con el mismo número de puntos: k por eje, k^d <= n
    kk = int(math.floor(n ** (1 / d) + 1e-9))
    rej = (sum(math.exp(-((i + 0.5) / kk) ** 2) for i in range(kk)) / kk) ** d
    print(f"    rejilla de {kk} por eje ({kk**d} puntos): error relativo {100 * abs(rej - exacta) / exacta:.4g} %")

ejes[0].loglog([10, 1e5], [0.27 / math.sqrt(10), 0.27 / math.sqrt(1e5)], "k--", lw=0.8, label="pendiente -1/2")
ejes[0].set_xlabel("n (simulaciones)")
ejes[0].set_ylabel("error estándar relativo")
ejes[0].set_title("Misma pendiente -1/2 en las tres dimensiones")
ejes[0].legend()
ejes[1].axhline(1, color="k", ls="--", lw=0.8)
ejes[1].set_xticks([0, 1, 2], ["d = 1", "d = 5", "d = 20"])
ejes[1].set_ylabel("estimación / exacta (con intervalo del 95 %)")
ejes[1].set_title(f"El intervalo cubre el valor exacto (n = {n:,})")
fig.tight_layout()
fig.savefig("integral_dimension.png", dpi=130)
plt.show()
```

2. Ejecútalo:

```
python integral_dimension.py
```

Debe imprimir (con la semilla 2026): para $d=1$, estimación 0,747981 con error estándar 0,000636 (0,085 %) e intervalo (0,746735; 0,749227), que cubre el valor exacto 0,746824; para $d=5$, 0,233124 con 0,000477 (0,204 %) e intervalo (0,23219; 0,234058), contra 0,232323; y para $d=20$, 0,00290123 con 1,6e-05 (0,550 %) e intervalo (0,00286994; 0,00293252), contra 0,00291318. Debajo de cada una imprime la rejilla de punto medio con los mismos puntos: 100 000 por eje en $d=1$ (error 4e-10 %), 10 por eje en $d=5$ (0,2055 %) y **un** punto por eje en $d=20$ (131,3 %). Abre `integral_dimension.png`.

Qué observar: el error de Monte Carlo casi no cambia con la dimensión (0,085 %, 0,20 % y 0,55 %) y las tres curvas del primer panel tienen la misma pendiente $-\tfrac12$; los tres intervalos cubren el valor exacto, y la rejilla empata en $d=5$ y fracasa en $d=20$. Cambia la semilla (por ejemplo a 7) y repite: las estimaciones cambian dentro de su intervalo.

**En R.** Con R instalado, guarda este programa como `integral_dimension.R` en la misma carpeta y corre `Rscript integral_dimension.R`; si no, pégalo en [webR](https://webr.r-wasm.org/latest/) (R en el navegador) y, para que el gráfico salga en la página, borra las líneas `png(...)` y `dev.off()`. R usa otro generador y sus números difieren un poco:

```
# Integral de exp(-|x|^2) en el cubo [0, 1]^d por Monte Carlo, para d = 1, 5 y 20.
# Uso: Rscript integral_dimension.R   (o pégalo en webR; escribe integral_dimension.png)
set.seed(2026)
n <- 100000
I1 <- integrate(function(x) exp(-x^2), 0, 1)$value     # integral de exp(-x^2) en [0, 1] = 0,746824
dims <- c(1, 5, 20)
cols <- c("#1f77b4", "#d62728", "#2ca02c")
m <- unique(round(10^seq(1, 5, length.out = 60)))
cociente <- numeric(3); mitad <- numeric(3)

png("integral_dimension.png", width = 1100, height = 420, res = 110)
par(mfrow = c(1, 2))
plot(NA, log = "xy", xlim = c(10, n), ylim = c(1e-3, 1), xlab = "n (simulaciones)",
     ylab = "error estándar relativo", main = "Misma pendiente -1/2")
cat(sprintf("%3s %11s %11s %11s %10s  %s\n", "d", "exacta", "estimación", "error est.", "error rel.", "intervalo del 95 %"))
for (j in 1:3) {
  d <- dims[j]
  x <- matrix(runif(n * d), nrow = n)                  # n puntos uniformes en el cubo
  y <- exp(-rowSums(x^2))                              # h(X) = exp(-|X|^2)
  est <- mean(y)
  ee <- sd(y) / sqrt(n)                                # error estándar estimado
  exacta <- I1^d
  cat(sprintf("%3d %11.6g %11.6g %11.3g %9.3f %%  (%.6g; %.6g)\n", d, exacta, est, ee, 100 * ee / est,
              est - 1.96 * ee, est + 1.96 * ee))
  lines(m, sapply(m, function(k) sd(y[1:k]) / sqrt(k) / mean(y[1:k])), col = cols[j], lwd = 2)
  cociente[j] <- est / exacta; mitad[j] <- 1.96 * ee / exacta
  # rejilla de punto medio con el mismo número de puntos: k por eje con k^d <= n
  k <- floor(n^(1 / d) + 1e-9)
  rej <- (mean(exp(-((0:(k - 1) + 0.5) / k)^2)))^d
  cat(sprintf("    rejilla de %d por eje (%.0f puntos): error relativo %.4g %%\n", k, k^d, 100 * abs(rej - exacta) / exacta))
}
lines(c(10, n), 0.27 / sqrt(c(10, n)), lty = 2)
legend("topright", legend = c("d = 1", "d = 5", "d = 20", "pendiente -1/2"), col = c(cols, "black"),
       lty = c(1, 1, 1, 2), lwd = c(2, 2, 2, 1))
plot(1:3, cociente, ylim = range(cociente - mitad, cociente + mitad, 1), xaxt = "n", pch = 19, col = cols,
     xlab = "", ylab = "estimación / exacta (intervalo del 95 %)", main = "El intervalo cubre el valor exacto")
axis(1, at = 1:3, labels = paste("d =", dims))
arrows(1:3, cociente - mitad, 1:3, cociente + mitad, angle = 90, code = 3, length = 0.05, col = cols)
abline(h = 1, lty = 2)
dev.off()
```

```
Rscript integral_dimension.R
```

Con la semilla 2026 de R debe dar: $d=1$, 0,745909 con error estándar 0,000637 (0,085 %); $d=5$, 0,231909 con 0,000475 (0,205 %); $d=20$, 0,00293814 con 1,66e-05 (0,563 %). Mismas conclusiones, otras muestras.

## Aplicaciones: inventarios, colas, problemas económicos y seguros

Todo lo anterior vive en usos concretos.

**Inventarios.** Un almacén guarda repuestos (diademas de los cajeros, por ejemplo). Cada día llega una demanda aleatoria; si el inventario en mano más lo pedido queda en un **punto de pedido** (*reorder point*) $s$ o menos, se pide una cantidad $Q$ que llega después de un plazo. Hay un costo por guardar, otro fijo por pedido y otro por cada unidad que se pierde por no tener. Con demanda y plazo aleatorios ninguna fórmula simple da el costo medio por día en función de $s$ y $Q$, pero se estima fácil: se simulan cientos de corridas de 100 días y se promedia. Es un modelo **dinámico, discreto y estocástico**.

**Ejemplo 1.12** (repuestos del centro de atención). La demanda es Poisson de media 4 por día, el pedido tarda 2 días, guardar una unidad un día cuesta 1, cada pedido cuesta 40 y cada unidad perdida, 15. Con $s=7$ y $Q=20$, 200 corridas de 100 días (semilla 2026) dan en NumPy un costo medio de $19{,}4\pm0{,}1$ por día (el laboratorio usa otro generador y da una cifra parecida). Subir $s$ a 12 sube el costo a unos 22,6 (se guarda de más); bajarlo a 2, a unos 23,5 (se pierde demanda). Una sola corrida da entre unos 18 y 21,5 en el 95 % de los casos: el promedio de 200 es mucho más fino.

*Diagrama: **Una corrida del inventario.** Inventario en mano al final de cada día durante 60 días con $s=7$ y $Q=20$: el diente de sierra sube con cada llegada y baja con la demanda; la línea discontinua es el punto de pedido, los puntos cálidos son los pedidos, las rayas verdes las llegadas y las franjas cálidas los días con faltante.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-diagrama-10))

> **Laboratorio interactivo: El inventario simulado: mueve el punto de pedido y la cantidad y mira el costo medio estimado con su intervalo**
>
> Arriba, el costo medio por día para cada $s$ de 0 a 30, con su intervalo del 95 % (la curva usa los mismos números aleatorios para todos los $s$) y el $s$ elegido resaltado; el círculo verde marca el mejor. Abajo, una corrida de 100 días con la política elegida. Mueve $Q$ y $s$ hasta encontrar el mínimo, y después baja el número de corridas a 20: el intervalo se ensancha y el mínimo ya no se distingue de sus vecinos.
>
> El modelo: cada día llega una demanda de Poisson, lo que falta se pierde, el pedido llega 2 días después y se paga 1 por unidad guardada al final del día, 40 por cada pedido y 15 por cada unidad perdida. Mueve s y Q: con s bajo se pierde demanda y con s alto se guarda de más. La curva usa los mismos números aleatorios para cada s, así que es suave.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#01-lab-5

**Colas.** El centro de atención es el caso típico: la espera depende de las llegadas, de los servicios y de las reglas de atención. Se simula en el [cap. 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html) con un reloj y una lista de eventos, y se valida con las fórmulas del M/M/1 y del M/M/2 cuando existen.

**Problemas económicos y financieros.** El valor de una opción es la esperanza del pago descontado bajo un modelo de precios; el **valor en riesgo** (*value at risk*, VaR) de una cartera es un cuantil de la pérdida, que se estima simulando escenarios. Son temas de [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html) (curso en preparación) y de dimensión alta.

**Seguros.** La probabilidad de ruina de una aseguradora (que las reservas lleguen a ser negativas), o la distribución de la pérdida anual, se estima simulando años de reclamos: es el terreno de [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html) (curso en preparación), y el jugador del curso es su versión de juguete.

> **En la práctica.** **Dónde vive Monte Carlo hoy.** `numpy.random.Generator` (con el PCG64, *permuted congruential generator*, cap. 2) y `scipy.stats` (que sortea de casi cualquier distribución con `rvs`) son la herramienta estándar en Python, y R trae lo mismo. El **trazado de rayos** de la animación y los videojuegos es Monte Carlo: cada píxel promedia rayos de luz al azar. En logística se usa software de eventos discretos (AnyLogic, Arena, Simul8) o SimPy (cap. 7), y en los centros de atención la plantilla se decide así cuando las reglas son demasiado ricas para una fórmula de Erlang.

## Ejercicios

**Ejercicio 1.1** ★☆☆. El error estándar de la estimación de π con 1 000 dardos es 0,0519. ¿Con cuántos dardos se espera un error estándar de 0,0052? ¿Y de 0,026?

**Pista.** El error es $\sigma/\sqrt n$. Para dividirlo entre $k$ hay que multiplicar $n$ por $k^2$.

**Solución.** De 0,0519 a 0,0052 es dividir entre 10: hacen falta $10^2=100$ veces más dardos, 100 000. De 0,0519 a 0,026 es dividir entre 2: cuatro veces más, 4 000 dardos.

**Ejercicio 1.2** ★☆☆. Calcula la probabilidad de que entre 30 personas dos cumplan años el mismo día, y el menor número de personas con el que esa probabilidad pasa de 0,9. ¿Qué tipo de modelo es (estático o dinámico, determinista o estocástico)?

**Pista.** $1-\prod_{k=0}^{m-1}(365-k)/365$; prueba valores de $m$ con una hoja de cálculo o un ciclo.

**Solución.** Con 30 personas, $0{,}7063$. Con 40 es 0,8912 y con 41, $0{,}9032$: el mínimo es **41**. Es un modelo estático (no hay reloj), discreto y, si se simula, estocástico; la fórmula es la versión determinista del mismo cálculo.

**Ejercicio 1.3** ★★☆. Demuestra que si $\hat\theta_n$ es el estimador de Monte Carlo de $\theta=P(A)$ con $Y_i=\mathbf 1_{A_i}$, su error estándar es $\sqrt{p(1-p)/n}$ con $p=P(A)$, y que el **error relativo** $\operatorname{EE}/p$ es $\sqrt{(1-p)/(np)}$. ¿Cuántas simulaciones hacen falta para estimar $p=0{,}001$ con error relativo del 10 % al 95 % (semiancho 10 % de $p$)?

**Pista.** Un indicador es Bernoulli: su varianza es $p(1-p)$. El semiancho es $1{,}96\,\operatorname{EE}$.

**Solución.** $\operatorname{Var}\mathbf 1_A=p(1-p)$, así que $\operatorname{Var}\hat\theta_n=p(1-p)/n$ por el [Teorema 1.7](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html#sim01-insesgado) y el error relativo es $\sqrt{p(1-p)/n}/p=\sqrt{(1-p)/(np)}$. Se pide $1{,}96\sqrt{(1-p)/(np)}\le0{,}1$, o sea $n\ge1{,}96^2(1-p)/(p\cdot0{,}01)$. Con $p=0{,}001$: $n\ge3{,}8416\cdot0{,}999/(0{,}001\cdot0{,}01)=383\,776$. **Los eventos raros son caros**: el costo crece como $1/p$ (cap. 9 lo ataca).

**Ejercicio 1.4** ★★☆. La desigualdad de Chebyshev también da un $n$ garantizado: $P(|\hat\theta_n-\theta|\ge\varepsilon)\le\sigma^2/(n\varepsilon^2)$. ¿Cuántos dardos garantizan, por Chebyshev, que $|\hat\pi_n-\pi|<0{,}01$ con probabilidad al menos 0,95? Compara con los 103 600 del TCL.

**Pista.** Iguala $\sigma^2/(n\varepsilon^2)=0{,}05$ y despeja $n$ con $\sigma^2=2{,}6968$.

**Solución.** $n\ge\sigma^2/(\varepsilon^2\cdot0{,}05)=2{,}6968/(10^{-4}\cdot0{,}05)=539\,354$ dardos, unas 5,2 veces más que los 103 600 del TCL. Chebyshev es una **garantía válida para todo $n$** pero no usa la forma normal del error; el TCL es una aproximación asintótica más afinada.

**Ejercicio 1.5** ★★★. Se estima el volumen de la bola unitaria de dimensión $d$ lanzando puntos uniformes en el cubo $[-1,1]^d$ y contando los que caen dentro de la bola. Demuestra que la probabilidad de acierto es $p_d=\pi^{d/2}/\bigl(2^d\,\Gamma(d/2+1)\bigr)$ y calcula $p_2$, $p_{10}$ y $p_{20}$. ¿Cuántos puntos se necesitan en cada caso para un error relativo del 1 % al 95 %?

**Pista.** El volumen de la bola unitaria en $\mathbb R^d$ es $\pi^{d/2}/\Gamma(d/2+1)$ y el del cubo, $2^d$. Usa el ejercicio 1.3.

**Solución.** $P(\text{acierto})=\text{vol(bola)}/\text{vol(cubo)}=\pi^{d/2}/(2^d\Gamma(d/2+1))$. Salen $p_2=0{,}7854$, $p_{10}=0{,}00249$ y $p_{20}=2{,}46\times10^{-8}$. Con el ejercicio 1.3, $n\ge1{,}96^2(1-p)/(p\cdot10^{-4})$: unos 10 500 puntos en $d=2$, 15,4 millones en $d=10$ y $1{,}56\times10^{12}$ en $d=20$. El método «acierta o falla» pierde en dimensión alta porque la bola ocupa una fracción minúscula del cubo: **la tasa $1/\sqrt n$ sigue igual, pero la constante $\sigma/\theta$ explota.**

**Ejercicio 1.6** ★★★. Simula con el hilo del curso: genera 100 000 llamadas con tiempos entre llegadas exponenciales de media 5 minutos y servicios exponenciales de media 4, con la recursión $W_{k+1}=\max(0,W_k+S_k-A_{k+1})$ (empieza con $W_0=0$) y estima la espera media en la cola. Compárala con los 16 minutos exactos y con el error estándar «ingenuo» $S/\sqrt n$. ¿Qué falla?

**Pista.** Con `rng = default_rng(2026)`, saca primero `S = rng.exponential(4, n)` y después `A = rng.exponential(5, n)`; en el ciclo, `w = max(0, w + S[k] - A[k + 1])`. Las esperas de llamadas seguidas **no** son independientes: una llamada que espera mucho deja a la siguiente con espera larga.

**Solución.** Con esa semilla y ese orden, y la recursión tal como está escrita (el servicio $S_k$ de la llamada $k$ se resta de la llegada $A_{k+1}$ de la siguiente), el promedio da 15,43 minutos, con error estándar ingenuo de 0,057: el valor exacto 16 queda a unos 10 de esos errores y el intervalo ingenuo **no cubre**. Fallan dos cosas: el arranque en cola vacía sesga hacia abajo (calentamiento) y, sobre todo, las esperas consecutivas están muy correlacionadas, así que $S/\sqrt n$ subestima el error. Con medias por lotes (50 lotes de 2 000 llamadas) sale 0,44, unas 8 veces mayor (con entre 50 y 200 lotes da entre 0,44 y 0,46). Una cola **no** es un Monte Carlo con copias independientes; el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) lo arregla.

**Ejercicio 1.7** ★★☆. Prueba que si $h$ está acotada, $a\le h(X)\le b$, entonces $\sigma^2\le(b-a)^2/4$ y por tanto $\operatorname{EE}(\hat\theta_n)\le(b-a)/(2\sqrt n)$. Aplícalo a π ($Y\in\{0,4\}$) y compáralo con el valor exacto 1,6422.

**Pista.** $\operatorname{Var}Y\le E(Y-c)^2$ para cualquier constante $c$; toma $c=(a+b)/2$.

**Solución.** $\operatorname{Var}Y=\min_cE(Y-c)^2\le E(Y-\tfrac{a+b}2)^2\le(\tfrac{b-a}2)^2$ porque $|Y-\tfrac{a+b}2|\le\tfrac{b-a}2$. Así $\sigma\le(b-a)/2$ y $\operatorname{EE}\le(b-a)/(2\sqrt n)$. Para π, $a=0$ y $b=4$: $\sigma\le2$, contra el valor exacto 1,6422 (que es $4\sqrt{p(1-p)}$ con $p=\pi/4$, cerca del máximo $4\cdot\frac12=2$ de una Bernoulli).

**Ejercicio 1.8** ★★★. Programa el inventario de este capítulo con la demanda Poisson de media 4, plazo 2, costos 1, 40 y 15, y la política $(s,Q)$; el día 0 empieza con $Q$ unidades en mano y nada pedido. Estima con 200 corridas de 100 días el costo medio por día para $Q=20$ y $s=0,1,\dots,15$ con la semilla 2026 (la misma para cada $s$) y encuentra el mejor $s$. ¿La diferencia entre el mejor $s$ y el siguiente es mayor que el error estándar?

**Pista.** Cada día: llega el pedido si toca, se sortea la demanda, se vende lo que haya, se paga guardar lo que queda y lo que falta, y si lo que hay en mano más lo pedido queda en $s$ o menos se pide $Q$ (esa es la regla «$\le s$» en todo el capítulo). Reinicia el generador con la misma semilla para cada $s$.

**Solución.** El programa de referencia da el mejor $s=7$, con 19,39 por día y error estándar de 0,06. Los vecinos dan 19,50 ($s=6$) y 19,62 ($s=8$). Como todos los $s$ usan los mismos números aleatorios, las diferencias se calculan corrida a corrida: 0,12 con error estándar 0,056 ($s=6$, unos dos errores estándar) y 0,23 con 0,047 ($s=8$, unos cinco). Con 200 corridas, $s=6$ apenas se distingue del mejor. Usar los mismos números aleatorios para todos los $s$ (el [cap. 9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html) los llama *números aleatorios comunes*) hace la comparación entre políticas mucho más precisa.

## Con la IA

### Prompt para la IA: Revisa mi cálculo de cuántas simulaciones necesito

```
Simulo [tu sistema y la cantidad a estimar]. Con una corrida piloto de [n] simulaciones obtuve [valor] y una desviación muestral de [valor]; quiero un intervalo del 95 % con semiancho [ε]. Calcula cuántas simulaciones necesito con $n\ge(z\sigma/\varepsilon)^2$, explica qué supuestos usa y dime si mi caso podría violar alguno.
```

### Prompt para la IA: ¿Simular o calcular?

```
Te describo un problema de mi trabajo: [reglas, fuentes de azar y lo que quiero saber]. Dime si hay una fórmula estándar que lo resuelva (de colas o de inventarios), qué supuestos exige y cuáles de mis reglas los violan. Si conviene simular, dime qué entradas modelar y cómo validar el programa contra un caso con respuesta exacta.
```

## La idea clave

Un modelo de simulación se clasifica por si tiene reloj, por cómo cambia su estado y por si tiene azar, y se usa cuando no hay fórmula (o para validar la que hay). El método de Monte Carlo estima una esperanza $\theta=E\,h(X)$ con el promedio de $n$ copias independientes: es insesgado, su varianza es $\sigma^2/n$, es consistente por la ley fuerte y su intervalo $\hat\theta_n\pm1{,}96\,S_n/\sqrt n$ sale del TCL. El error estándar baja como $1/\sqrt n$: cuatro veces más simulaciones dan la mitad del error, y un decimal más cuesta cien veces más. Como la tasa no depende de la dimensión (solo la constante $\sigma$), Monte Carlo supera a la rejilla desde unas cinco dimensiones: con $10^5$ puntos estima $\int e^{-\|x\|^2}$ en $d=20$ con 0,55 % de error relativo, donde una rejilla tiene un punto por eje y 131 % de error. **Monte Carlo convierte una esperanza en un promedio, y su error baja como σ/√n sin importar la dimensión.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un modelo estático y uno dinámico, y dónde cae la cola del centro de atención?**
  Respuesta: El estático no tiene reloj; el dinámico evoluciona. La cola es dinámica, discreta y estocástica.
- **¿Por qué se calcula antes de simular cuando hay fórmula?**
  Respuesta: Porque la fórmula es exacta, instantánea y muestra cómo depende la respuesta de cada parámetro; la simulación da un valor aproximado con error.
- **¿Qué dice el teorema de media y varianza del estimador de Monte Carlo?**
  Respuesta: Que es insesgado, $E\,\hat\theta_n=\theta$, y que su varianza es $\sigma^2/n$.
- **¿Qué aportan la ley fuerte y el teorema central del límite?**
  Respuesta: La ley fuerte da la consistencia ($\hat\theta_n\to\theta$ con probabilidad 1) y el TCL da la forma normal del error, con la que se construye el intervalo.
- **¿Qué significa «intervalo del 95 %»?**
  Respuesta: Que el 95 % de los intervalos construidos así cubren el valor verdadero; no es la probabilidad de que el valor esté en uno ya calculado.
- **¿Por cuánto hay que multiplicar el número de simulaciones para reducir el error a la mitad? ¿Y para ganar un decimal?**
  Respuesta: Por 4 para la mitad (1/√n) y por 100 para un decimal (un factor 10 menos de error).
- **¿Por qué se dice que el error de Monte Carlo no depende de la dimensión, y qué matiz tiene?**
  Respuesta: La tasa $1/\sqrt n$ es la misma en toda dimensión; la constante $\sigma$ sí puede depender de $d$ (y el error relativo puede crecer).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un trazado de rayos con pocos rayos por píxel produce una imagen con «ruido» y qué técnicas lo reducen?
   Pista: busca «path tracing noise Monte Carlo denoising».
2. ¿Por qué el intervalo de Wilson es mejor que el de Wald para probabilidades cercanas a 0 o a 1?
   Pista: busca «Wilson score interval versus Wald».
3. ¿Qué es el cuasi-Monte Carlo y por qué su error puede bajar casi como $1/n$?
   Pista: busca «quasi-Monte Carlo Koksma-Hlawka Sobol sequence».
4. ¿Qué ventaja tiene la desigualdad de Hoeffding sobre la de Chebyshev para fijar un $n$ garantizado?
   Pista: busca «Hoeffding inequality Monte Carlo sample size».
5. ¿Qué problema tiene estimar el volumen de una región que ocupa una fracción mínima de su caja?
   Pista: busca «hit-or-miss Monte Carlo integration volume».

## Para saber más

### Para saber más

- [Monte Carlo method](https://en.wikipedia.org/wiki/Monte_Carlo_method) · la idea, la historia y las aplicaciones, en inglés
- [Central limit theorem](https://en.wikipedia.org/wiki/Central_limit_theorem) · el teorema detrás del intervalo, en inglés
- [numpy.random.Generator](https://numpy.org/doc/stable/reference/random/generator.html) · el generador de números aleatorios de NumPy, en inglés
