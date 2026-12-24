---
titulo: "Técnicas de análisis de resultados"
curso: "Simulación"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Técnicas de análisis de resultados

*Una simulación del centro de atención con un cajero arroja que la espera media es de 14,7 minutos, con un intervalo que parece de $\pm1{,}0$. La teoría dice 16, y el intervalo no lo contiene. Nada falló en el programa: se pararon las réplicas demasiado pronto con una desviación piloto afortunada. Este capítulo enseña a leer lo que sale de una simulación como lo que es, un dato con error: la media y la varianza muestrales y por qué son insesgadas, el intervalo $t$ y la regla de cuántas corridas hacer, el calentamiento que quita el sesgo del arranque, las réplicas y las medias por lotes (con la razón, demostrada, de que tratar las esperas consecutivas como independientes da un intervalo nueve veces demasiado angosto), el bootstrap para errores que no tienen fórmula y las pruebas de bondad de ajuste que validan las entradas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html) programó la cola evento por evento y la validó contra la fórmula de la cola M/M/1 (llegadas de Poisson, un cajero y servicio exponencial). Aquí se pregunta qué se hace con lo que sale de la máquina: una espera media simulada es un número aleatorio, y sin una medida de su error no dice nada. Se usan del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html) el error estándar $\sigma/\sqrt n$ y el teorema central del límite (que está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html)), y del [cap. 2](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html) que cada réplica necesita su propio flujo de números aleatorios.

**Observación 8.1** (El centro de atención). Un centro de atención ficticio recibe llamadas de Poisson con $\lambda=12$ por hora (una cada 5 minutos) y un solo cajero atiende en un tiempo exponencial de media 4 minutos ($\mu=15$ por hora). Es una cola M/M/1 con $\rho=0{,}8$; la teoría de colas ([Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html)) da $L_q=3{,}2$ y una espera media en la cola $W_q=16$ minutos, con $P(W_q>t)=0{,}8\,e^{-0{,}05t}$. De ahí salen la mediana $9{,}40$ minutos, el percentil 90 $41{,}59$ y la desviación $19{,}60$. Esos valores exactos son la verdad contra la que se mide cada técnica del capítulo. La cola se simula con la **recursión de Lindley** (*Lindley recursion*): si $W_k$ es la espera del cliente $k$, $S_k$ su tiempo de servicio y $A_{k+1}$ el tiempo hasta la siguiente llegada, entonces $W_1=0$ (el centro empieza vacío) y $W_{k+1}=\max(0,\,W_k+S_k-A_{k+1})$.

## Estimadores puntuales: la media y la varianza muestrales

> **Imagínalo así.** Una encuesta de opinión no pregunta a todo el país: pregunta a unos cientos y publica el promedio con un margen de error. Una réplica de una simulación es una persona encuestada; el promedio de las réplicas es el resultado, y el margen de error es lo que separa un resultado de una opinión.

Una **réplica** (*replication*) es una corrida completa del programa con su propia semilla, que entrega una cifra $Y$: la espera media de un día de operación, el costo de un mes, la pérdida de una cartera. Si las semillas son independientes, las cifras $Y_1,\dots,Y_R$ de $R$ réplicas son independientes e idénticamente distribuidas, con media $\theta=E(Y)$ (lo que se quiere estimar) y varianza $\sigma^2$ (que se desconoce). Los dos estimadores naturales son la **media muestral** y la **varianza muestral** (*sample mean, sample variance*):

$$
\bar Y=\frac1R\sum_{i=1}^RY_i,\qquad S^2=\frac1{R-1}\sum_{i=1}^R(Y_i-\bar Y)^2.\tag{8.1}
$$

**Teorema 8.2** (la media y la varianza muestrales son insesgadas). Si $Y_1,\dots,Y_R$ son independientes con media $\theta$ y varianza $\sigma^2<\infty$, entonces $E(\bar Y)=\theta$, $\operatorname{Var}(\bar Y)=\sigma^2/R$ y $E(S^2)=\sigma^2$.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-insesgados).** La linealidad da $E(\bar Y)=\frac1R\sum E(Y_i)=\theta$. Por independencia, $\operatorname{Var}(\bar Y)=\frac1{R^2}\sum\operatorname{Var}(Y_i)=\sigma^2/R$. Para $S^2$, desarrolla el cuadrado: $\sum(Y_i-\bar Y)^2=\sum Y_i^2-2\bar Y\sum Y_i+R\bar Y^2=\sum Y_i^2-R\bar Y^2$. Como $E(Y_i^2)=\sigma^2+\theta^2$ y $E(\bar Y^2)=\operatorname{Var}(\bar Y)+\theta^2=\sigma^2/R+\theta^2$,

$$
E\Big[\sum(Y_i-\bar Y)^2\Big]=R(\sigma^2+\theta^2)-R\Big(\frac{\sigma^2}R+\theta^2\Big)=(R-1)\sigma^2,
$$

y dividir por $R-1$ da $E(S^2)=\sigma^2$. $\blacksquare$

∎

Dividir por $R-1$ y no por $R$ quita el sesgo: la media muestral está más cerca de los datos que la verdadera, y eso encoge la suma de cuadrados. Ojo: $S$ no es insesgada para $\sigma$ ($E(S)\le\sigma$ por Jensen), pero la distribución $t$ del intervalo lo compensa.

En el centro de atención, la cifra de una réplica será la espera media de los clientes 301 a 2 500 (se descartan los 300 primeros). Esa cifra tiene media $16$ y desviación $\sigma=3{,}79$ minutos; con 30 réplicas la práctica obtiene $\bar Y=15{,}84$ y $S=3{,}75$ (la media de $30$ réplicas tiene desviación $\sigma/\sqrt{30}=0{,}69$). El resto del capítulo responde tres preguntas sobre ese 15,84: cuánto se equivoca, cuántas réplicas hacen falta para equivocarse menos y qué pasa si en lugar de réplicas hay una sola corrida larga.

*Diagrama: **Cómo se analiza una simulación.** De la cifra $Y$ de una réplica se llega a $k$ cifras independientes por uno de dos caminos (réplicas, o una corrida larga cortada en lotes), después de decidir si hay calentamiento que descartar; con ellas se arma el intervalo $t$ y, si su ancho no alcanza $\varepsilon$, se hacen más corridas. Cada rombo es una decisión de una sección de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-1))

## Intervalos de confianza y la regla para decidir cuántas corridas hacer

La media $\bar Y$ cae cerca de $\theta$ pero casi nunca encima. Un **intervalo de confianza** (*confidence interval*) del $100(1-\alpha)\,\%$ es un intervalo calculado con los datos que contiene a $\theta$ en esa proporción de experimentos repetidos. Si las cifras $Y_i$ son normales, $(\bar Y-\theta)/(S/\sqrt R)$ tiene distribución $t$ de Student con $R-1$ grados de libertad (la demostración está en [Inferencia estadística, cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)), y por tanto

$$
\bar Y\pm h,\qquad h=t_{R-1,\,1-\alpha/2}\,\frac{S}{\sqrt R}\tag{8.2}
$$

contiene a $\theta$ con probabilidad exactamente $1-\alpha$; a $h$ se le llama la **mitad del ancho** (*half-width*). Aunque las $Y_i$ no sean normales, cada una es un promedio de miles de esperas y el teorema central del límite las acerca a la normal: el intervalo cubre aproximadamente lo prometido. Con 30 réplicas del centro, el intervalo del 95 % es $15{,}84\pm1{,}40$, es decir $[14{,}44;\ 17{,}24]$, y contiene al 16. En 500 experimentos como ese, el 95,2 % de los intervalos contiene a 16.

*Diagrama: **Cincuenta intervalos del 95 %.** Cada barra es el experimento completo de 30 réplicas del centro de atención, con la semilla 2026 de NumPy corriendo de una a otra. 47 de los 50 intervalos contienen el valor verdadero (16, línea discontinua) y 3 no, en naranja. La barra es la que muestra la corrida; la tasa de 95 % describe a la familia de todas.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-2))

**Cuántas corridas.** El ancho depende de $R$ como $1/\sqrt R$. Si se quiere una mitad de ancho de a lo más $\varepsilon$ y se conoce $\sigma$, basta pedir $z\sigma/\sqrt R\le\varepsilon$, donde $z=z_{1-\alpha/2}$:

$$
R\ \ge\ \Big(\frac{z\,\sigma}{\varepsilon}\Big)^2.\tag{8.3}
$$

Con $\sigma=3{,}79$ y $\varepsilon=1$ minuto al 95 %, hacen falta $R\ge55{,}2$: 56 réplicas. Reducir $\varepsilon$ a la mitad cuesta cuatro veces más: la regla $1/\sqrt n$ del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html).

El problema es que $\sigma$ no se conoce. La **regla secuencial** (*sequential rule*) lo resuelve sin adivinar: se hacen $R_0$ réplicas de prueba y se calcula $h$ con [(8.2)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-t); mientras $h>\varepsilon$ se agrega una réplica y se recalcula, y se para la primera vez que $h\le\varepsilon$. La variante de una sola pasada, que se llama **prueba piloto** (*pilot run*), estima $\hat\sigma=S_0$ con las $R_0$ réplicas y aplica [(8.3)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-corridas) con $S_0$ en lugar de $\sigma$.

*Diagrama: **La regla secuencial.** A la izquierda, el algoritmo. A la derecha, el ejemplo del centro de atención con $\varepsilon=1$ minuto al 95 % y semilla 2026 de NumPy: se arranca con 10 réplicas de prueba y la regla para en la réplica 17 con $h=0{,}989$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-3))

**Observación 8.3** (la desventaja de un piloto chico). Con la semilla 2026 de NumPy, las 10 réplicas de prueba tienen $S_0=1{,}70$, menos de la mitad de la $\sigma=3{,}79$ verdadera, y la regla para con 17 réplicas en el intervalo $14{,}71\pm0{,}99$, que no contiene al 16. No es un error del programa: la desviación de 10 cifras es muy ruidosa y la regla se detiene antes de ver la variación real. Conviene un piloto de $R_0\ge20$ o 30 y reportar el $S$ final junto con $R$. Aun así, la regla secuencial cubre algo menos que el nominal (Chow y Robbins prueban que lo alcanza solo cuando $\varepsilon\to0$); el laboratorio la repite 100 veces para medirlo.

> **Laboratorio interactivo: ¿Cuántas corridas? Fija el ancho del intervalo que quieres y mira la regla secuencial agregar corridas hasta cumplirlo**
>
> El laboratorio corre la regla secuencial sobre el centro de atención con semilla: cada réplica es una corrida de 2 500 clientes con los primeros 300 descartados. Eliges la mitad del ancho $\varepsilon$, la confianza y el tamaño del piloto $R_0$. La primera gráfica muestra las medias de las réplicas, la media acumulada y su banda de confianza que se angosta, y el 16 en línea discontinua; la segunda, $h$ contra $R$ cruzando la línea de $\varepsilon$ y el $R$ que planifica [(8.3)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-corridas) con la $S_0$ del piloto. «Repetir 100 veces» hace el experimento completo cien veces y reporta la cobertura y el histograma de dónde se detiene la regla. El laboratorio usa otro generador (`mulberry32`) y da otras cifras que las del texto: con su semilla 2026 se detiene en $R=45$ con $16{,}12\pm1{,}00$ y cubre al 16; lo que se repite es el patrón, no los números. ¿Qué pasa con la cobertura cuando $R_0=5$?
>
> Cada réplica es una corrida de 2 500 clientes con los primeros 300 descartados; da una cifra, su espera media. La regla: haz R₀ réplicas, calcula la mitad del ancho h = t·S/√R y agrega una réplica más hasta que h ≤ ε. «Repetir 100 veces» hace el experimento completo cien veces con semillas distintas y cuenta cuántas veces el intervalo final contiene el 16. Con ε pequeño tarda unos segundos.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-lab-3

## Simulaciones de horizonte finito y de estado estacionario: el período de calentamiento

Antes de elegir réplicas o lotes hay que saber qué se está estimando. Un **horizonte finito** (*terminating simulation*) es el de un sistema que tiene un final natural y siempre arranca igual: el centro de atención que abre a las 8 h con la cola vacía y cierra a las 20 h. Lo que interesa es lo que pasa en ese día, con su arranque incluido. Con $\lambda=12$ por hora, un día de 12 horas trae 144 llamadas en promedio, y la espera media del día es $13{,}33$ minutos (error estándar $0{,}06$ con 20 000 días), no 16: el día se acaba antes de que la cola llegue a su régimen. Aquí las réplicas empiezan desde el estado inicial real y **no hay nada que descartar**.

El **estado estacionario** (*steady state*) es otra pregunta: el valor al que tiende el sistema después de mucho tiempo, $\theta=\lim_{n\to\infty}E(Y_n)$, donde $Y_n$ es la espera del cliente $n$. Para M/M/1 con $\rho<1$, $E(W_n)\to16$. Pero una corrida empieza en un estado artificial (cola vacía), y las primeras observaciones no pertenecen al régimen: el cliente 1 no espera, el 2 espera en promedio $1{,}78$, el 10, $7{,}44$, el 50, $13{,}64$ y el 100, $15{,}24$. Esos valores salen de una cuadrícula numérica exacta de la ley de $W_n$, y las simulaciones con semilla los reproducen.

**Proposición 8.4** (el sesgo del arranque cae como $1/n$). Sea $E(Y_i)=\theta+\delta_i$ con $\sum_i|\delta_i|<\infty$ (el transitorio se olvida con rapidez suficiente). Entonces la media de las primeras $n$ observaciones $\bar Y_n=\frac1n\sum_{i=1}^nY_i$ cumple

$$
n\,\big(E(\bar Y_n)-\theta\big)\ \longrightarrow\ \sum_{i=1}^\infty\delta_i=:-c .\tag{8.4}
$$

**Demostración · [Proposición 8.4](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-sesgo-arranque).** $n(E\bar Y_n-\theta)=\sum_{i=1}^n\delta_i$, que converge a $\sum_{i\ge1}\delta_i$ por ser una serie absolutamente convergente. $\blacksquare$

∎

Para el centro, $c\approx400$ minutos por cliente (el área entre la recta de 16 y la curva $E(W_n)$), de modo que el sesgo de la media de los primeros $n$ clientes es $\approx-400/n$ para $n$ grande; exacto: $-3{,}6$ minutos con $n=100$, $-0{,}8$ con 500, $-0{,}4$ con 1 000 y $-0{,}16$ con 2 500.

*Diagrama: **El sesgo de empezar vacío.** A la izquierda, $E(W_n)$ contra $n$: sube desde 0 y se acerca a 16; el área sombreada entre la recta y la curva vale unos 400 minutos por cliente. A la derecha, el valor absoluto del sesgo de la media de los primeros $n$ clientes en escala logarítmica: la recta de pendiente $-1$ es $400/n$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-4))

El remedio es el **calentamiento** (*warm-up*) o período transitorio: se descartan los primeros $d$ clientes de cada corrida y se promedia el resto, $\bar Y_{n,d}=\frac1{n-d}\sum_{i=d+1}^nY_i$. El sesgo baja a $\frac1{n-d}\sum_{i>d}\delta_i$ y el precio es que se promedian $n-d$ datos en lugar de $n$. La pregunta es cómo elegir $d$. El **método de Welch** (*Welch's procedure*) es gráfico: (1) se hacen $R$ réplicas largas (de 5 a 30; en el laboratorio, hasta 400); (2) se promedia, para cada $i$, la observación $i$ de todas las réplicas, lo que estima $E(Y_i)$ y baja la varianza por un factor $R$; (3) se suaviza ese promedio con una media móvil de ventana $w$; (4) se escoge $d$ donde la curva suavizada se aplana. Conviene errar por exceso: descartar de más cuesta poco y descartar de menos deja un sesgo que nunca se disipa.

*Diagrama: **El método de Welch en el centro de atención.** Cuatro réplicas sueltas (gris, muy irregulares), el promedio de 200 réplicas suavizado (azul) y la curva exacta (verde) sobre el valor 16. Una línea vertical marca $d=300$: allí la espera esperada es $15{,}98$, a $0{,}14\,\%$ de 16. El 99 % de 16 ya se alcanza en el cliente 182.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-5))

Con $d=300$ y réplicas de 2 500 clientes, el sesgo exacto de la media de los clientes 301 a 2 500 es $-0{,}0006$ minutos, mucho menor que cualquier error aleatorio. Otra salida es arrancar el sistema en su ley estacionaria cuando se la conoce (el [cap. 5](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html) lo hace para el AR(1), el proceso en que cada valor es una fracción del anterior más ruido). Con $\rho$ cerca de 1 el arranque se olvida más lento.

> **Laboratorio interactivo: El calentamiento: mira la espera media de la cola empezar vacía, subir y estabilizarse, y mueve el punto de corte**
>
> El laboratorio simula, con semilla, $R$ réplicas de 800 clientes del centro de atención y dibuja la espera promedio del cliente $n$ contra $n$ (con tres réplicas sueltas, la curva exacta y el 16). La línea naranja es el punto de corte $d$: se mueve con el deslizador o con un clic en la gráfica. Abajo, el sesgo de la media de los clientes $d+1$ a 800 contra $d$, calculado con la curva exacta, y el valor simulado en el $d$ elegido. La lectura da el cliente en que el promedio alcanza 15,84 y compara la media simulada con la exacta. ¿Con qué $d$ el sesgo exacto baja de una centésima de minuto?
>
> Arriba: la espera del cliente n, promediada sobre las réplicas; el centro empieza vacío, así que el primer cliente no espera y la espera media sube hasta 16 minutos. Haz clic en la gráfica o mueve el deslizador para fijar d. Abajo: el sesgo (media de los clientes d + 1 a 800, menos 16) según d: cuanto más se descarta, menos sesgo, pero quedan menos clientes.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-lab-1

## Réplicas independientes y medias por lotes

Hay dos maneras de obtener cifras independientes de un sistema en estado estacionario. Con **réplicas independientes** (*independent replications*) se hacen $R$ corridas, cada una con su semilla y su calentamiento $d$ descartado, y la media de cada una es una cifra. El método es el más simple y el único que cumple al pie de la letra las hipótesis de [Teorema 8.2](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-insesgados); su costo es descartar $R\,d$ observaciones.

La alternativa es una **corrida larga** (*single long run*), con $d$ descartado una vez. Pero las $n$ observaciones de una misma corrida no son independientes, y tratarlas como si lo fueran es el error más común del análisis de simulaciones. Las esperas consecutivas del centro de atención tienen autocorrelación $0{,}97$ en el desfase 1, y todavía $0{,}11$ en el desfase 100: un cliente que esperó mucho deja una cola larga y el siguiente también espera mucho.

*Diagrama: **Dos maneras de obtener cifras independientes.** Arriba, $R$ réplicas, cada una con su calentamiento rayado y su tramo útil, de las que sale una media por réplica. Abajo, una corrida larga con el calentamiento descartado una sola vez, partida en $b$ lotes contiguos de $m$ clientes, de los que sale una media por lote.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-6))

**Por qué el intervalo ingenuo falla.** Sea $Y_1,\dots,Y_n$ una sucesión estacionaria (la distribución no cambia con el tiempo) con media $\theta$ y autocovarianzas $\gamma(k)=\operatorname{Cov}(Y_i,Y_{i+k})$, y autocorrelaciones $r_k=\gamma(k)/\gamma(0)$.

**Teorema 8.5** (la varianza de la media de una sucesión correlacionada). Si $\sum_k|\gamma(k)|<\infty$, entonces

$$
\begin{aligned}
\operatorname{Var}(\bar Y_n)&=\frac1n\sum_{|k|<n}\Big(1-\frac{|k|}n\Big)\gamma(k),\\
n\operatorname{Var}(\bar Y_n)&\longrightarrow\sigma^2_\infty:=\sum_{k=-\infty}^{\infty}\gamma(k)=\gamma(0)\Big(1+2\sum_{k\ge1}r_k\Big).
\end{aligned}\tag{8.5}
$$

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-varianza-media).** $\operatorname{Var}(\bar Y_n)=\frac1{n^2}\sum_{i,j}\gamma(j-i)$. Hay $n-|k|$ pares $(i,j)$ con $j-i=k$, y de ahí la primera igualdad. Los sumandos $(1-|k|/n)\gamma(k)\mathbf 1\{|k|<n\}$ tienden a $\gamma(k)$ para cada $k$ y están acotados por $|\gamma(k)|$, que es sumable; por convergencia dominada, la suma tiende a $\sum_k\gamma(k)$. $\blacksquare$

∎

La cantidad $\sigma^2_\infty$ es la **varianza asintótica** (*asymptotic variance*) y $1+2\sum r_k$ el **factor de inflación de la varianza** (*variance inflation factor*): lo que hay que multiplicar a $\gamma(0)/n$ para obtener la varianza verdadera de la media. Con observaciones independientes vale 1; con autocorrelaciones positivas, mucho más. El intervalo ingenuo usa $S^2/n$ con $S^2$ la varianza de las $n$ observaciones, y lo que estima es otra cosa:

**Proposición 8.6** (S²/n subestima la varianza de la media). Para una sucesión estacionaria, $E(S^2)=\frac n{n-1}\big(\gamma(0)-\operatorname{Var}(\bar Y_n)\big)$, de modo que

$$
\frac{E(S^2/n)}{\operatorname{Var}(\bar Y_n)}\ \longrightarrow\ \frac{\gamma(0)}{\sigma^2_\infty}=\frac1{1+2\sum_{k\ge1}r_k}.\tag{8.6}
$$

Para un AR(1) estacionario $Y_t=\varphi Y_{t-1}+\varepsilon_t$ con $|\varphi|<1$, $r_k=\varphi^{|k|}$ y el cociente límite es $(1-\varphi)/(1+\varphi)$.

**Demostración · [Proposición 8.6](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-ingenuo).** Como en la demostración anterior, $\sum(Y_i-\bar Y)^2=\sum Y_i^2-n\bar Y^2$, y $E(Y_i^2)=\gamma(0)+\theta^2$, $E(\bar Y^2)=\operatorname{Var}(\bar Y)+\theta^2$; así $E\sum(Y_i-\bar Y)^2=n(\gamma(0)-\operatorname{Var}\bar Y)$, y dividir por $n-1$ da la primera fórmula. Entonces $E(S^2/n)=(\gamma(0)-\operatorname{Var}\bar Y)/(n-1)$. Como $\operatorname{Var}(\bar Y_n)\to0$ y $n\operatorname{Var}(\bar Y_n)\to\sigma^2_\infty$ por [Teorema 8.5](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-varianza-media), el cociente con $\operatorname{Var}(\bar Y_n)$ tiende a $\gamma(0)/\sigma^2_\infty$. En el AR(1), $\sum_{k\ge1}\varphi^k=\varphi/(1-\varphi)$, así que $1+2\sum r_k=(1+\varphi)/(1-\varphi)$. $\blacksquare$

∎

Con $\varphi=0{,}8$ la varianza calculada es un noveno de la verdadera y el intervalo, un tercio. En el centro de atención el factor de inflación es enorme: un resultado clásico de teoría de colas da, para la espera en M/M/1, $\sigma^2_\infty=\rho\,(2+5\rho-4\rho^2+\rho^3)/(\mu^2(1-\rho)^4)=31\,616$ minutos² por cliente (con $\mu=1/4$ por minuto), y se verificó con 200 corridas largas independientes. Como $\gamma(0)=\operatorname{Var}(W)=384$, el factor es $31\,616/384=82{,}3$: el intervalo ingenuo es $\sqrt{82{,}3}=9{,}1$ veces más angosto que el verdadero. Es el equivalente de un AR(1) con $\varphi\approx0{,}976$.

*Diagrama: **Por qué las esperas consecutivas engañan.** A la izquierda, la autocorrelación de las esperas contra el desfase: $0{,}97$ en el desfase 1 y $0{,}11$ todavía en el 100. A la derecha, el cociente entre la varianza que calcula $S^2/n$ y la verdadera para un AR(1), $(1-\varphi)/(1+\varphi)$: $0{,}111$ con $\varphi=0{,}8$, y el centro de atención, con $1/82=0{,}012$, equivale a un AR(1) de $\varphi\approx0{,}976$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-7))

**Medias por lotes.** La salida para una corrida larga es agrupar. Se parte la corrida (sin el calentamiento) en $b$ **lotes** (*batches*) contiguos de $m$ observaciones, y se toma la media $\bar Y_j^{(m)}$ de cada uno. Si $m$ es grande, esas medias son casi independientes y casi normales, y se trata a las $b$ medias de lote como si fueran las cifras de $b$ réplicas: media, $S$ y el intervalo [(8.2)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-t) con $b-1$ grados de libertad.

**Proposición 8.7** (las medias de lotes se descorrelacionan). Con $\sum_k|\gamma(k)|<\infty$ y $\sum_kk|\gamma(k)|<\infty$, la varianza de una media de lote cumple $m\operatorname{Var}(\bar Y^{(m)}_j)\to\sigma^2_\infty$, y la covarianza entre dos lotes consecutivos satisface $|\operatorname{Cov}(\bar Y_1^{(m)},\bar Y_2^{(m)})|\le C/m^2$ con $C=\sum_kk|\gamma(k)|$. Por tanto, su correlación es del orden de $1/m$.

**Demostración · [Proposición 8.7](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-lotes).** La primera afirmación es [Teorema 8.5](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-varianza-media) aplicada a un lote. Para la segunda, $\operatorname{Cov}(\bar Y_1,\bar Y_2)=\frac1{m^2}\sum_{i=1}^m\sum_{j=m+1}^{2m}\gamma(j-i)$. La diferencia $k=j-i$ toma valores de 1 a $2m-1$, y cada valor $k$ aparece $\min(k,2m-k)\le k$ veces. Así $|\operatorname{Cov}|\le\frac1{m^2}\sum_{k\ge1}k|\gamma(k)|=C/m^2$. Dividida por la varianza $\approx\sigma^2_\infty/m$, la correlación queda acotada por $C/(m\,\sigma^2_\infty)$. $\blacksquare$

∎

Con $N=bm$ observaciones fijas hay un equilibrio. Lotes chicos son muchos, pero se parecen y el intervalo sale angosto; lotes grandes se descorrelacionan, pero quedan pocos y la $t$ es ancha y $S$ ruidosa. La práctica habitual es $b$ entre 20 y 30, y verificar que la autocorrelación de orden 1 entre medias de lotes sea cercana a cero (menos de $0{,}1$ o $0{,}2$); si no lo es, se duplica $m$. Con 20 corridas de 200 000 clientes del centro, la autocorrelación entre lotes vecinos es $0{,}82$ con lotes de 10 clientes, $0{,}29$ con 100 y $0{,}02$ con 1 000; la mitad del ancho promedio del intervalo es $0{,}26$ minutos con lotes de 10 y $0{,}73$ con 1 000, contra la referencia asintótica de $0{,}78$.

*Diagrama: **El tamaño del lote.** Promedio de 20 corridas de 200 000 clientes del centro de atención. A la izquierda, la autocorrelación entre lotes consecutivos según el tamaño $m$: casi 0,8 con lotes de 10 y cerca de cero desde 1 000. A la derecha, la mitad del ancho del intervalo del 95 %: demasiado angosto con lotes chicos, y se acerca a la referencia (línea verde, 0,78 min) con lotes largos.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-8))

> **Laboratorio interactivo: Medias por lotes: cambia el tamaño del lote y mira la autocorrelación entre lotes y el ancho del intervalo**
>
> El laboratorio simula una corrida de 40 000 clientes (con los primeros 300 descartados) y la parte en lotes de 10 a 5 000 clientes. La primera gráfica muestra las medias de los lotes en orden; la segunda, la autocorrelación de orden 1 entre lotes para todos los tamaños, y la tercera, la mitad del ancho del intervalo del 95 % con la referencia exacta y el ancho ingenuo que ignora la correlación. La lectura dice si los lotes todavía se parecen o si ya quedan pocos. Con una semilla nueva, ¿el ancho de la corrida cae siempre por debajo de la referencia con lotes cortos?
>
> Una sola corrida de 40 000 clientes (después de descartar 300). Con lotes cortos, las medias vecinas se parecen (autocorrelación alta) y el intervalo de la fórmula t sale demasiado angosto. Con lotes largos, la autocorrelación cae a cerca de cero y el ancho se acerca a la referencia, que sale de la varianza asintótica exacta del M/M/1. Cambia la semilla: una sola corrida es una sola muestra.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-lab-2

Los ciclos regenerativos (*regenerative method*; la [renovación de Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/05-renovacion-y-regeneracion.html)) y los lotes solapados (*overlapping batch means*) también estiman $\sigma^2_\infty$. La misma idea reaparece en el [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html), donde la autocorrelación de una cadena de Monte Carlo por cadenas de Markov (*Markov chain Monte Carlo*, MCMC) se resume en un tamaño efectivo de muestra.

## Estimación de errores con el bootstrap

No todo estimador tiene una fórmula de error: la desviación de una **mediana** o de un percentil de la espera es complicada. El **bootstrap** (*bootstrap*, Efron, 1979) la calcula con la computadora. Se tiene una muestra $x_1,\dots,x_n$ de una ley desconocida $F$ y un estadístico $\hat\theta=T(x_1,\dots,x_n)$. Se sustituye $F$ por la **distribución empírica** $F_n$ (que da probabilidad $1/n$ a cada dato) y se simula desde ella: una **muestra bootstrap** es $x^*_1,\dots,x^*_n$ tomadas con reemplazo de los datos, y $\hat\theta^*=T(x^*)$ es el estadístico recalculado. Se repite $B$ veces: 1. tomar $n$ datos con reemplazo de la muestra y calcular $\hat\theta^*_b$, para $b=1,\dots,B$; 2. el **error estándar bootstrap** es la desviación de $\hat\theta^*_1,\dots,\hat\theta^*_B$; 3. el **intervalo de percentiles** (*percentile interval*) del 95 % va del percentil 2,5 al 97,5 de esos $B$ valores.

La idea es que el remuestreo desde $F_n$ imita al muestreo desde $F$. Que no es una fantasía lo muestra el caso en que sí hay fórmula:

**Proposición 8.8** (el bootstrap de la media). Para $T=$ la media, la ley bootstrap de $\bar x^*$ tiene media $\bar x$ y varianza $\hat\sigma^2/n$, con $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2$. Es decir, el error estándar bootstrap es $\hat\sigma/\sqrt n=S\sqrt{(n-1)/n}/\sqrt n$, el de la fórmula clásica con un factor $\sqrt{(n-1)/n}$.

**Demostración · [Proposición 8.8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-boot-media).** Dados los datos, cada $x^*_i$ vale $x_j$ con probabilidad $1/n$, independientemente. Entonces $E^*(x_i^*)=\frac1n\sum x_j=\bar x$ y $\operatorname{Var}^*(x^*_i)=\frac1n\sum(x_j-\bar x)^2=\hat\sigma^2$. Por independencia, $E^*(\bar x^*)=\bar x$ y $\operatorname{Var}^*(\bar x^*)=\hat\sigma^2/n$. $\blacksquare$

∎

(Con $B\to\infty$ el error estándar de los remuestreos converge a ese valor; la consistencia del bootstrap está en [Inferencia estadística, cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html).) Donde la fórmula no llega, la misma receta da el error de una mediana, de un percentil o de una razón.

**Ejemplo 8.9** (cincuenta esperas). Se toma la espera del cliente 1 000 de 50 réplicas independientes (50 esperas realmente independientes, de la ley estacionaria: 11 de ellas valen 0, y el resto sigue una exponencial de media 20 minutos). Con la semilla 2026 de NumPy la muestra tiene media $16{,}21$, mediana $14{,}12$, percentil 90 de $39{,}27$ y desviación $17{,}45$. Con $B=5\,000$: error estándar bootstrap de la media $2{,}47$ (la fórmula $\hat\sigma/\sqrt n$ da $2{,}44$) y el intervalo de percentiles $[11{,}64;\ 21{,}32]$, casi igual al intervalo $t$, $[11{,}26;\ 21{,}17]$. Para la mediana, error $3{,}38$ e intervalo $[5{,}74;\ 17{,}51]$ (la verdad, 9,40, está dentro); para el percentil 90, error $9{,}93$ e intervalo $[26{,}07;\ 57{,}37]$ (la verdad, 41,59, también), muy ancho porque el percentil 90 de 50 datos se apoya en solo cinco observaciones.

*Diagrama: **El bootstrap.** A la izquierda, el algoritmo: de la muestra se toman $n$ datos con reemplazo, se calcula el estadístico, y se repite $B$ veces; el error estándar y el intervalo salen de los $B$ valores. A la derecha, 5 000 medias bootstrap de las 50 esperas del ejemplo: el histograma, el intervalo de percentiles (naranja) y el valor verdadero 16 (verde).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-9))

**Límites.** El bootstrap simple necesita datos independientes e idénticamente distribuidos, así que sirve para las cifras de las réplicas y no para las esperas consecutivas de una misma corrida: remuestrear esas con reemplazo destruye la correlación y repite el error del intervalo ingenuo (el bootstrap por bloques, que remuestrea tramos contiguos, es la corrección). Con muestras chicas y asimétricas el intervalo de percentiles queda corto, y para extremos (el máximo) falla: si los $n$ datos son distintos, $P(\max x^*=\max x)=1-(1-1/n)^n\to1-e^{-1}=0{,}632$, de modo que la ley bootstrap del máximo tiene una masa de 63 % en un solo valor.

> **Laboratorio interactivo: El bootstrap: remuestrea con semilla una muestra de esperas y mira el histograma de las medias bootstrap y el intervalo de percentiles**
>
> El laboratorio genera con semilla una muestra de $n$ esperas independientes de la ley estacionaria del centro (con probabilidad $0{,}2$ no esperan; si no, exponencial de media 20 minutos) y la dibuja junto a su ley exacta. Eliges el estadístico (media, mediana o percentil 90), el tamaño de la muestra y el número de remuestreos $B$. La segunda gráfica es el histograma del estadístico bootstrap, con el intervalo de percentiles, el valor observado y el verdadero; para la media se agrega el intervalo $t$. «Repetir con 200 muestras» mide la cobertura del intervalo de percentiles. Usa también `mulberry32`, así que sus cifras difieren de las del ejemplo. ¿Con qué $n$ el intervalo del percentil 90 deja de quedar corto?
>
> La muestra son n esperas de clientes de réplicas distintas (independientes entre sí): con probabilidad 0,2 no esperan, y si no, esperan una exponencial de media 20 min. Así la media verdadera es 16, la mediana 9,40 y el percentil 90 es 41,59 min. Cada remuestreo toma n valores con reemplazo de la muestra y calcula el estadístico; con B de ellos se ve su dispersión. El intervalo de percentiles es el que deja 2,5 % en cada cola.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-lab-4

### Práctica (en la terminal): Intervalos de confianza con réplicas, con lotes y con el intervalo ingenuo, y el error de la mediana con el bootstrap

Vas a medir la espera media del centro de atención de tres maneras con el mismo presupuesto de simulación (66 000 clientes), compararlas con el 16 exacto y estimar el error de la mediana con `scipy.stats.bootstrap`. La cola se simula con la recursión de Lindley, sin SimPy. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `espera_intervalos.py` en la carpeta.

```
"""Intervalos de confianza para la espera media del centro de atención (M/M/1, rho = 0,8): réplicas, medias por lotes,
el intervalo ingenuo y el bootstrap de la mediana.
Uso: python espera_intervalos.py   (en la carpeta simulacion, con el entorno activado)
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
LLEGADA, SERVICIO = 5.0, 4.0          # minutos entre llamadas y de atención (lambda = 12 por hora, mu = 15 por hora)
N, D, R = 2500, 300, 30               # clientes por réplica, calentamiento que se descarta, réplicas
VERDAD, MEDIANA = 16.0, np.log(1.6) / 0.05   # espera media y mediana exactas del M/M/1 estacionario

def esperas(n, reps=None):
    """Esperas de los n primeros clientes con la cola vacía (recursión de Lindley)."""
    forma = (n - 1,) if reps is None else (reps, n - 1)
    x = rng.exponential(SERVICIO, forma) - rng.exponential(LLEGADA, forma)   # servicio del anterior menos tiempo entre llegadas
    s = np.cumsum(x, axis=-1)
    w = s - np.minimum(np.minimum.accumulate(s, axis=-1), 0.0)               # W_{k+1} = max(0, W_k + x_k)
    return np.concatenate([np.zeros(w.shape[:-1] + (1,)), w], axis=-1)       # el cliente 1 no espera

def intervalo_t(x, nivel=0.95):
    x = np.asarray(x)
    h = stats.t.ppf(0.5 + nivel / 2, len(x) - 1) * x.std(ddof=1) / np.sqrt(len(x))
    return x.mean(), h

# 1. Réplicas independientes: una cifra por réplica (la espera media después del calentamiento)
reps = esperas(N, R)[:, D:]
medias = reps.mean(axis=1)
m1, h1 = intervalo_t(medias)
print(f"{R} réplicas:  {m1:.2f} ± {h1:.2f}  -> [{m1 - h1:.2f}, {m1 + h1:.2f}]")

# 2. Una sola corrida larga con el mismo presupuesto, en R lotes del mismo tamaño
larga = esperas(D + R * (N - D))[D:]
lotes = larga.reshape(R, N - D).mean(axis=1)
m2, h2 = intervalo_t(lotes)
print(f"{R} lotes:     {m2:.2f} ± {h2:.2f}  -> [{m2 - h2:.2f}, {m2 + h2:.2f}]   (autocorrelación entre lotes: {np.corrcoef(lotes[:-1], lotes[1:])[0, 1]:.2f})")

# 3. El intervalo ingenuo: tratar las 66 000 esperas de la corrida larga como independientes
m3, h3 = intervalo_t(larga)
print(f"ingenuo:      {m3:.2f} ± {h3:.3f}  -> [{m3 - h3:.2f}, {m3 + h3:.2f}]   (autocorrelación de las esperas: {np.corrcoef(larga[:-1], larga[1:])[0, 1]:.3f})")
print(f"el ingenuo es {h1 / h3:.1f} veces más angosto que el de réplicas; el verdadero es {VERDAD}")

# 4. El error de la mediana con scipy.stats.bootstrap
meds = np.median(reps, axis=1)                                   # una mediana por réplica
b_iid = stats.bootstrap((reps[0],), np.median, n_resamples=2000, method="percentile",
                        random_state=np.random.default_rng(2026))
b_rep = stats.bootstrap((meds,), np.mean, n_resamples=2000, random_state=np.random.default_rng(2026))
print(f"mediana exacta: {MEDIANA:.2f}")
print(f"mediana de la réplica 1: {np.median(reps[0]):.2f}; desviación de las {R} medianas: {meds.std(ddof=1):.2f}")
print(f"bootstrap con las 2 200 esperas de UNA réplica (como si fueran independientes): error {b_iid.standard_error:.2f}, "
      f"IC [{b_iid.confidence_interval.low:.2f}, {b_iid.confidence_interval.high:.2f}]")
print(f"bootstrap sobre las {R} medianas (una por réplica): error {b_rep.standard_error:.2f}, "
      f"IC de la media de las medianas [{b_rep.confidence_interval.low:.2f}, {b_rep.confidence_interval.high:.2f}]")

# 5. Figura
fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
for k, (nombre, m, h) in enumerate([("réplicas", m1, h1), ("lotes", m2, h2), ("ingenuo", m3, h3)]):
    ejes[0].errorbar(k, m, h, fmt="o", capsize=6, lw=2)
ejes[0].axhline(VERDAD, ls="--", color="k", lw=1)
ejes[0].set_xticks([0, 1, 2], ["30 réplicas", "30 lotes", "ingenuo"])
ejes[0].set_ylabel("espera media (min)")
ejes[0].set_title("Tres intervalos del 95 % (la línea es la verdad, 16)")
ejes[1].hist(meds, bins=10, alpha=0.7, label="medianas de las 30 réplicas")
ejes[1].axvline(MEDIANA, ls="--", color="k", lw=1, label="mediana exacta 9,40")
ejes[1].set_xlabel("mediana de la espera (min)")
ejes[1].legend()
plt.tight_layout()
plt.savefig("espera_intervalos.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python espera_intervalos.py
```

**Qué observar:** el intervalo de 30 réplicas es $15{,}84\pm1{,}40$, que contiene al 16; el de 30 lotes de una sola corrida, con la misma cantidad de clientes (66 000), es $16{,}27\pm1{,}37$, igual de ancho. El intervalo ingenuo, que trata las 66 000 esperas como independientes, es $16{,}27\pm0{,}155$: nueve veces más angosto, no contiene al 16, y su cobertura real es de alrededor del 15 % (la de las réplicas, de 95 %). La causa: la autocorrelación de $0{,}966$ entre esperas consecutivas. Para la mediana exacta de $9{,}40$ minutos, la mediana de la primera réplica es $10{,}88$ y la desviación de las 30 medianas, $2{,}26$; el bootstrap sobre las 2 200 esperas de una réplica reporta un error de $0{,}42$, cinco veces menos que el real, y su intervalo $[10{,}04;\ 11{,}75]$ no contiene la verdadera. El bootstrap sobre las 30 medianas (independientes entre sí) da error $0{,}39$ para su media y el intervalo $[9{,}20;\ 10{,}72]$, que sí contiene al $9{,}40$. Si `plt.show()` abre una ventana, ciérrala: `espera_intervalos.png` ya quedó guardado.

## Validar las entradas: bondad de ajuste chi-cuadrado y Kolmogorov-Smirnov sobre datos reales

Todo lo anterior supone que el modelo es correcto. Pero el modelo del centro nace de supuestos de entrada: que las llamadas llegan con tiempos exponenciales de media 5 minutos. Si son lognormales con la misma media, la cola se comporta distinto, porque la cola es sensible a la variabilidad de las entradas y no solo a su media. Por eso se **valida la entrada** (*input analysis*) antes de simular, comparando el modelo con datos observados. Dos pruebas clásicas (su teoría está en [Inferencia estadística, cap. 9](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html) y [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)) y una gráfica.

**Observación 8.10** (Los tiempos entre llamadas). Se tienen 120 tiempos entre llamadas consecutivas del centro (ficticios, generados con la semilla 2026 como una exponencial de media 5 y redondeados a 0,01 minutos): media $5{,}97$ minutos, desviación $6{,}83$, de $0{,}02$ a $51{,}02$. La pregunta es si una exponencial de media 5 describe estos datos, y si una lognormal, que también es asimétrica y de cola larga, lo haría igual de bien.

**Kolmogorov-Smirnov** (*Kolmogorov-Smirnov test*, KS). El estadístico compara la distribución empírica $F_n$ con el modelo $F$ por la distancia máxima:

$$
D_n=\sup_x|F_n(x)-F(x)|=\max_{1\le i\le n}\max\Big\{\frac in-F(x_{(i)}),\ F(x_{(i)})-\frac{i-1}n\Big\},\tag{8.7}
$$

donde $x_{(1)}\le\dots\le x_{(n)}$ son los datos ordenados (la segunda forma vale porque $F_n$ es una escalera y $F$ es creciente: la distancia máxima ocurre justo antes o justo después de un salto). Lo notable es que, si $F$ es continua y está completamente especificada, la ley de $D_n$ **no depende de** $F$:

Se demostró en el [cap. 2](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html) y por eso se puede tabular una vez: $\sqrt nD_n$ converge a la distribución de Kolmogorov y rechaza al 5 % cuando $D_n>1{,}358/\sqrt n$ (resultado que se cita). Con los 120 datos, contra la exponencial de media 5: $D=0{,}084$ (en $x=1{,}97$ minutos) y el valor crítico es $0{,}124$; el $p$ vale $0{,}35$ y **no se rechaza**.

**Chi-cuadrado.** Se parte la recta en $k$ clases con la misma probabilidad bajo el modelo (límites $F^{-1}(j/k)$), de modo que se esperan $n/k$ datos en cada una, y se calcula $X^2=\sum_j(O_j-E_j)^2/E_j$. Si el modelo es cierto y no se estimó ningún parámetro, $X^2$ es aproximadamente $\chi^2$ con $k-1$ grados de libertad (con $E_j\ge5$); cada parámetro estimado con los datos quita un grado más. Con $k=8$ clases de límites $0{,}67;\ 1{,}44;\ 2{,}35;\ 3{,}47;\ 4{,}90;\ 6{,}93;\ 10{,}40$ minutos, las frecuencias son $7,\ 14,\ 16,\ 18,\ 19,\ 14,\ 12,\ 20$ (se esperan 15), $X^2=8{,}40$ con 7 grados de libertad y $p=0{,}30$: tampoco se rechaza.

**Qué pasa con la lognormal.** Si se ajustan por máxima verosimilitud los dos parámetros de una lognormal a los mismos datos ($\mu=1{,}249$, $\sigma=1{,}163$), el ajuste sale igual de bueno o mejor: $D=0{,}070$ y chi-cuadrado $4{,}93$ con 5 grados de libertad ($p=0{,}42$). Dos moralejas. Primera: **no rechazar no es aceptar**; con 120 datos estas pruebas tienen poca potencia y dos modelos distintos pasan. Con 880 datos más (1 000 en total) la lognormal ajustada sí se rechaza ($D=0{,}066$, $p=0{,}0003$), y la exponencial con media estimada sigue en $D=0{,}025$. Segunda: cuando los parámetros salen de los mismos datos, el $p$ de KS que da el programa es **demasiado grande** (la prueba de Lilliefors lo corrige): el modelo ajustado se acerca a los datos más que uno fijado de antemano.

*Diagrama: **Validar la entrada.** A la izquierda, la distribución empírica de los 120 tiempos entre llamadas contra la exponencial de media 5, con la distancia máxima $D=0{,}084$ marcada. A la derecha, la gráfica de cuantiles (*Q-Q plot*): cuantiles de los datos contra los del modelo, para la exponencial de media 5 (azul) y para la lognormal ajustada (naranja); sobre la diagonal, el ajuste es perfecto.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-diagrama-10))

La **gráfica de cuantiles** complementa las pruebas porque dice dónde falla el modelo: una cola que se despega de la diagonal es una cola mal modelada, que es justo lo que más afecta a una cola de espera. Cuando ningún modelo estándar se ajusta, se simula de la distribución empírica (los datos mismos) o se mide cuánto cambian los resultados al cambiar el modelo de entrada: el **análisis de sensibilidad** (*sensitivity analysis*).

> **Laboratorio interactivo: Ajusta la entrada: propón una exponencial o una lognormal para datos de tiempos entre llegadas y mira el estadístico KS y la gráfica de cuantiles**
>
> El laboratorio toma los 120 datos del capítulo, o genera con semilla una muestra de tamaño $n$ de una exponencial de media 5 o de una lognormal de media 5, y propone un modelo: exponencial de media fija, exponencial con la media estimada o lognormal ajustada. La primera gráfica es la escalera empírica contra la función del modelo con la distancia $D$ marcada; la segunda, la gráfica de cuantiles. La lectura da $D$, el valor crítico, el $p$ de Kolmogorov-Smirnov y el chi-cuadrado con 8 clases equiprobables. Con datos lognormales y $n=2\,000$, ¿qué modelo se rechaza? ¿Y con $n=30$?
>
> Los tiempos entre llamadas del centro son datos observados: se proponen dos modelos y se comparan con los datos. Si los puntos de la gráfica de cuantiles siguen la diagonal, el modelo describe bien el cuerpo y las colas. Cuando los parámetros salen de los mismos datos (media estimada, lognormal ajustada), el valor p de Kolmogorov-Smirnov es demasiado optimista (prueba de Lilliefors): se rechaza menos de lo debido.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#08-lab-5

> **En la práctica.** **Dónde vive el análisis de resultados.** Los simuladores de eventos discretos comerciales (AnyLogic, Arena, Simul8) corren réplicas y reportan intervalos de confianza por defecto, con herramientas aparte para el calentamiento y para ajustar distribuciones a datos (el «analizador de entradas»). En Python, `scipy.stats.t.interval`, `scipy.stats.bootstrap`, `scipy.stats.kstest`, `scipy.stats.chisquare` y `scipy.stats.probplot` cubren casi todo lo de este capítulo; SimPy deja las réplicas al programador, con flujos de `SeedSequence.spawn`. Las medias por lotes y el factor de inflación $1+2\sum r_k$ aparecen en MCMC como el error de Monte Carlo y el tamaño efectivo de muestra (Stan, PyMC, ArviZ): el mismo problema, correlación en una sola corrida larga, con la misma solución.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Doce réplicas del centro de atención dan una espera media de $\bar Y=15{,}2$ minutos y $S=4{,}1$. Calcula el intervalo de confianza del 90 % ($t_{11;\,0{,}95}=1{,}796$). ¿Contiene al 16?

**Pista.** Usa [(8.2)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-t) con $R=12$.

**Solución.** $h=1{,}796\cdot4{,}1/\sqrt{12}=2{,}126$, de modo que el intervalo es $15{,}2\pm2{,}13=[13{,}07;\ 17{,}33]$ y sí contiene al 16.

**Ejercicio 8.2** ★☆☆. La desviación de la espera media de una réplica es $\sigma\approx3{,}8$ minutos. ¿Cuántas réplicas hacen falta para una mitad de ancho de $0{,}5$ minutos con confianza del 95 %? ¿Y del 99 % ($z=2{,}576$)?

**Pista.** Usa [(8.3)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-corridas).

**Solución.** Al 95 %: $(1{,}96\cdot3{,}8/0{,}5)^2=221{,}9$, es decir 222 réplicas. Al 99 %: $(2{,}576\cdot3{,}8/0{,}5)^2=383{,}3$, es decir 384. Pasar de 95 % a 99 % cuesta un 73 % más de réplicas.

**Ejercicio 8.3** ★★☆. Las $R$ réplicas se hicieron con semillas mal elegidas, de modo que $\operatorname{Corr}(Y_i,Y_j)=r>0$ para todo par. Demuestra que $\operatorname{Var}(\bar Y)=\sigma^2(1+(R-1)r)/R$ y que $E(S^2)=\sigma^2(1-r)$. ¿Qué le pasa al intervalo $t$?

**Pista.** $\operatorname{Var}(\sum Y_i)=R\sigma^2+R(R-1)r\sigma^2$. Para $E(S^2)$ usa $\sum(Y_i-\bar Y)^2=\sum Y_i^2-R\bar Y^2$.

**Solución.** La suma tiene varianza $R\sigma^2+R(R-1)r\sigma^2$; divide por $R^2$. Después $E\sum(Y_i-\bar Y)^2=R(\sigma^2+\theta^2)-R\big(\sigma^2(1+(R-1)r)/R+\theta^2\big)=(R-1)\sigma^2(1-r)$. El intervalo usa $S^2/R$, que vale en promedio $\sigma^2(1-r)/R$, menos que la verdadera $\sigma^2(1+(R-1)r)/R$: sale angosto. Por eso las semillas deben salir de flujos independientes ([cap. 2](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html)).

**Ejercicio 8.4** ★★☆. Una corrida de 10 000 observaciones de un AR(1) con $\varphi=0{,}9$ se analiza como si fueran independientes. ¿Por qué factor se subestima la varianza de la media y la mitad del ancho? ¿A cuántas observaciones independientes equivalen las 10 000?

**Pista.** Usa [(8.6)](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#eq:sim08-subestima) con $\varphi=0{,}9$.

**Solución.** El factor de inflación es $(1+\varphi)/(1-\varphi)=19$: la varianza se subestima 19 veces y la mitad del ancho $\sqrt{19}=4{,}36$ veces. Las 10 000 observaciones valen lo mismo que $10\,000/19\approx526$ independientes.

**Ejercicio 8.5** ★★☆. Supón que el transitorio de una simulación es $E(Y_i)-\theta=-16\,e^{-i/60}$. Calcula $\sum_{i\ge1}\delta_i$ y el sesgo aproximado de la media de las primeras 1 000 observaciones. ¿Qué $d$ asegura que la observación $d+1$ está a menos del 1 % de $\theta=16$?

**Pista.** Serie geométrica de razón $e^{-1/60}$. El 1 % de 16 es $0{,}16$; la observación $d+1$ cumple $16\,e^{-(d+1)/60}<0{,}16$, o sea $e^{-(d+1)/60}<0{,}01$.

**Solución.** $\sum_{i\ge1}16e^{-i/60}=16/(e^{1/60}-1)=952{,}0$, así que $\sum\delta_i=-952{,}0$ y el sesgo con $n=1\,000$ es cercano a $-0{,}95$ ([Proposición 8.4](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html#sim08-sesgo-arranque)). Se pide $e^{-(d+1)/60}<0{,}01$: $d+1>60\ln100=276{,}3$, es decir $d\ge276$ observaciones descartadas.

**Ejercicio 8.6** ★★☆. Se tiene una muestra de 50 datos distintos. Demuestra que la probabilidad de que una muestra bootstrap incluya el máximo de los datos es $1-(1-1/50)^{50}$, evalúala y explica qué dice sobre el bootstrap del máximo.

**Pista.** Cuenta la probabilidad de que el máximo no sea elegido en ninguna de las 50 extracciones.

**Solución.** En cada extracción el máximo no sale con probabilidad $1-1/50$; las 50 extracciones son independientes, así que no sale nunca con probabilidad $(1-1/50)^{50}=0{,}3642$ y sale al menos una vez con probabilidad $0{,}6358$ (límite $1-e^{-1}=0{,}632$). En esas muestras, el máximo bootstrap vale exactamente el máximo de los datos: la ley bootstrap del máximo tiene un átomo de masa 0,63 en un solo punto, y no puede aproximar la ley continua del verdadero máximo.

**Ejercicio 8.7** ★★★. Demuestra que si los $X_i$ son exponenciales de media desconocida $\mu$ y se ajusta $\hat\mu=\bar X$, la ley del estadístico de Kolmogorov-Smirnov contra $F(x)=1-e^{-x/\bar X}$ no depende de $\mu$. Concluye que se puede tabular (la prueba de Lilliefors para la exponencial).

**Pista.** Escribe $X_i=\mu Y_i$ con $Y_i\sim\text{Exp}(1)$ y mira cómo cambian $F_n$ y $F$.

**Solución.** Con $X_i=\mu Y_i$, $\bar X=\mu\bar Y$ y $F_n^X(x)=F_n^Y(x/\mu)$. Con $y=x/\mu$, $\sup_x|F_n^X(x)-(1-e^{-x/\bar X})|=\sup_y|F_n^Y(y)-(1-e^{-y/\bar Y})|$, que solo depende de una muestra $\text{Exp}(1)$: su ley se simula una vez y se tabula. Como se ajustó la media, la distancia es menor y los valores críticos de Lilliefors quedan por debajo de $1{,}358/\sqrt n$.

**Ejercicio 8.8** ★★★. Con el simulador de la práctica, repite 200 veces el experimento de las 30 réplicas y estima la cobertura del intervalo del 95 %; repite 200 veces la corrida larga de 66 000 esperas con el intervalo ingenuo y estima su cobertura. Compara con la teoría: ¿qué cobertura predice la normal para el ingenuo, con $\sigma_\infty=\sqrt{31\,616}$ y desviación de las esperas 19,6?

**Pista.** El ingenuo cubre al 16 cuando $|\bar Y-16|\le1{,}96\cdot19{,}6/\sqrt{66\,000}$, y $\bar Y-16$ tiene desviación $\sigma_\infty/\sqrt{66\,000}$.

**Solución.** La mitad del ancho ingenua es $0{,}150$ y la desviación real de la media, $\sqrt{31\,616/66\,000}=0{,}692$: cubre cuando $|Z|\le0{,}217$, con probabilidad $2\Phi(0{,}217)-1=0{,}17$. La simulación da $0{,}952$ para las 30 réplicas (500 experimentos) y $0{,}147$ para el ingenuo (300 corridas): el intervalo «del 95 %» falla en cinco de cada seis corridas.

## Con la IA

### Prompt para la IA: Revisa mi análisis de una simulación

```
Te voy a pasar el código de una simulación de una cola, cómo calculo el intervalo de confianza y cuántas corridas hago. Revisa, en orden: si descarto un calentamiento y cómo lo elegí, si trato las observaciones de una misma corrida como independientes, si el número de réplicas viene de una regla o de una corazonada, y si reporto el valor con su error. Señala el primer paso que haría que mi intervalo sea demasiado angosto y dime cómo comprobarlo con una simulación.
```

## La idea clave

La media y la varianza muestrales de réplicas independientes son insesgadas, el intervalo $t$ mide el error y la regla $R\ge(z\,\sigma/\varepsilon)^2$ (o su versión secuencial con un piloto de 20 o 30 réplicas) dice cuándo parar. En estado estacionario se descarta un calentamiento porque empezar vacío sesga como $c/n$, y las observaciones de una corrida larga no son independientes: la correlación infla la varianza por $1+2\sum r_k$ (82 en el centro), y las medias por lotes la absorben. El bootstrap da el error de lo que no tiene fórmula, y las pruebas de ajuste validan las entradas (no rechazar no es aceptar). **Los resultados de una simulación son datos con error: sin intervalo de confianza, un número simulado no dice nada.**

## Pruébate

### Pruébate

- **¿Por qué se divide por $R-1$ y no por $R$ en la varianza muestral?**
  Respuesta: Porque con $R$ la suma de cuadrados alrededor de $\bar Y$ queda corta (la media muestral está más cerca de los datos que la verdadera) y $E(S^2)=\sigma^2$ solo con $R-1$.
- **¿Cuánto cuesta reducir a la mitad el ancho de un intervalo?**
  Respuesta: Cuatro veces más réplicas, porque el ancho baja como $1/\sqrt R$.
- **¿Cuándo no hace falta calentamiento?**
  Respuesta: En una simulación de horizonte finito: el sistema arranca siempre en su estado inicial real y lo que interesa incluye el arranque.
- **¿Por qué el intervalo ingenuo de una corrida larga sale angosto?**
  Respuesta: Porque las observaciones consecutivas están correlacionadas y $S^2/n$ subestima la varianza de la media por el factor de inflación $1+2\sum r_k$.
- **¿Qué se gana y qué se pierde al agrandar el lote?**
  Respuesta: Se gana independencia entre las medias de lote (la correlación es del orden $1/m$); se pierden lotes, y con pocos la $t$ es ancha y $S$ ruidosa.
- **¿Por qué el bootstrap simple no sirve para las esperas de una misma corrida?**
  Respuesta: Porque remuestrear con reemplazo destruye la autocorrelación y repite el error del intervalo ingenuo; hay que remuestrear réplicas o bloques.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se estima $\sigma^2_\infty$ con el método de ciclos regenerativos, sin necesidad de agrupar en lotes?
   Pista: busca «regenerative method simulation confidence interval ratio estimator».
2. ¿Qué son las medias por lotes solapadas (Meketon y Schmeiser) y cuánto bajan la varianza del estimador de $\sigma^2_\infty$?
   Pista: busca «overlapping batch means Meketon Schmeiser».
3. ¿Cómo funciona el bootstrap por bloques móviles y cómo se elige el tamaño del bloque?
   Pista: busca «moving block bootstrap Künsch block length».
4. ¿Qué alternativas al método de Welch hay para elegir el calentamiento (por ejemplo la regla del error estándar marginal, *marginal standard error rule*, MSER-5)?
   Pista: busca «MSER-5 warm-up truncation initialization bias».
5. ¿Qué diferencia hay entre un intervalo de confianza para la espera media y un intervalo de predicción para la espera de un cliente?
   Pista: busca «confidence interval vs prediction interval simulation output».

## Para saber más

### Para saber más

- [scipy.stats.bootstrap](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html) · el bootstrap con intervalos de percentiles y BCa en SciPy, en inglés
- [scipy.stats.kstest](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kstest.html) · la prueba de Kolmogorov-Smirnov de una muestra, en inglés
- [Bootstrapping (statistics)](https://en.wikipedia.org/wiki/Bootstrapping_%28statistics%29) · definición, variantes e historia del bootstrap, en inglés
- [Kolmogorov–Smirnov test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) · el estadístico, su distribución y sus límites, en inglés
- [Lilliefors test](https://en.wikipedia.org/wiki/Lilliefors_test) · la prueba cuando los parámetros se estiman de los datos, en inglés
- [Q-Q plot, e-Handbook of Statistical Methods del NIST (instituto de estándares de EE. UU.)](https://www.itl.nist.gov/div898/handbook/eda/section3/qqplot.htm) · cómo leer una gráfica de cuantiles, en inglés
