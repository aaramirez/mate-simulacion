---
titulo: "Simulación de procesos estocásticos"
curso: "Simulación"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Simulación de procesos estocásticos

*Hasta aquí se generaron variables sueltas; ahora, trayectorias enteras. Las llamadas del centro de atención se simulan de dos maneras equivalentes, y el día con su hora pico, por adelgazamiento con una tasa máxima de 16,1. El browniano se simula en una rejilla sin error en los puntos y el puente sale de restarle una recta. Cuando se conoce la covarianza, como en el browniano fraccionario, se usa Cholesky o la incrustación circulante con la FFT, de n³ a n log n. Las ecuaciones diferenciales estocásticas se discretizan con Euler-Maruyama, cuyo paso es una fuente de error, y los procesos de Lévy suman un browniano y saltos de Poisson compuesto (*compound Poisson*).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos 3 y 4 generaron **variables** aleatorias: un número por vez, con una ley dada. Un proceso es más: una trayectoria entera, con la dependencia entre sus instantes. Simular un proceso es elegir **qué estructura** se aprovecha. Si el proceso tiene incrementos independientes (Poisson, browniano, Lévy), se simulan los incrementos y se suman. Si se conoce su covarianza (un proceso gaussiano), se factoriza la matriz. Y si está definido por una ecuación diferencial, se discretiza el tiempo, y entonces el paso se vuelve una fuente de error. El curso de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/) estudió estos procesos; aquí se programan.

*Diagrama: **Seis procesos, dos maneras de simularlos.** Por sus incrementos independientes: el Poisson (homogéneo y no homogéneo), el browniano y su puente, la ecuación diferencial (con el paso $h$ como error) y los procesos de Lévy. Por su covarianza: el proceso gaussiano y el browniano fraccionario, con Cholesky o con la incrustación circulante.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-1))

## Procesos de Poisson homogéneos: por tiempos exponenciales y por uniformes ordenadas

**Observación 6.1** (El centro de atención). Es el centro de atención ficticio del curso: recibe llamadas de Poisson con $\lambda=12$ por hora, una cada 5 minutos en promedio, y de 8 a 20 horas su intensidad real es $\lambda(t)=6+10e^{-(t-10)^2/2}+8e^{-(t-17)^2/2}$ ([Procesos estocásticos, cap. 4](https://aaramirez.github.io/mate-procesos-estocasticos/04-poisson-compuesto-y-no-homogeneo.html)). En este capítulo se generan sus llegadas; en el [capítulo 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html) se alimentará con ellas una cola simulada.

> **Imagínalo así.** Hay dos recetas para repartir las llamadas de una hora. La del reloj: se espera la primera, luego la siguiente, y se anota cada hora hasta acabar la hora. La de la urna: se decide primero **cuántas** habrá y se tiran esos puntos al azar sobre la hora. Dan exactamente el mismo proceso.

Un proceso de Poisson de tasa $\lambda$ tiene llegadas $S_1<S_2<\cdots$ con tiempos entre llegadas $T_k=S_k-S_{k-1}$ independientes y $\text{Exp}(\lambda)$ (con **tasa**). Primer algoritmo: acumular exponenciales por inversión, $T_k=-\ln U/\lambda$ ([capítulo 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html)), hasta pasarse de $T$. Segundo: por Procesos estocásticos (cap. 3), dado $N(T)=n$ las llegadas, sin ordenar, son $n$ uniformes independientes en $(0,T)$.

*Diagrama: **Dos algoritmos, un mismo proceso.** Izquierda, por tiempos exponenciales: se suma $-\ln U/\lambda$ hasta pasar de $T$. Derecha, por uniformes ordenadas: se sortea $N\sim\text{Poi}(\lambda T)$, luego $N$ uniformes en $(0,T)$ y se ordenan.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-2))

**Proposición 6.2** (los dos algoritmos tienen la misma ley). Sea $N$ el número de llegadas en $(0,T]$ y $S_1<\dots<S_N$ sus instantes. Los dos algoritmos producen el mismo vector aleatorio de longitud variable $(N;S_1,\dots,S_N)$: $N\sim\text{Poi}(\lambda T)$ y, dado $N=n$, las llegadas tienen densidad $n!/T^n$ en la región $0<s_1<\dots<s_n<T$. Dicho de otro modo, en los dos la densidad de «hay exactamente $n$ llegadas, en $s_1<\dots<s_n$» es $\lambda^ne^{-\lambda T}$.

**Demostración · [Proposición 6.2](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-dos-metodos).** Se compara la densidad de «hay exactamente $n$ llegadas, en $s_1<\dots<s_n$» en los dos algoritmos.

*Por exponenciales.* Hay exactamente $n$ llegadas en esos instantes si $T_1=s_1$, $T_2=s_2-s_1,\dots,T_n=s_n-s_{n-1}$ y $T_{n+1}>T-s_n$. Por independencia, la densidad es

$$
\prod_{k=1}^n\lambda e^{-\lambda(s_k-s_{k-1})}\cdot e^{-\lambda(T-s_n)}=\lambda^n e^{-\lambda s_n}e^{-\lambda(T-s_n)}=\lambda^ne^{-\lambda T},
$$

con $s_0=0$ (los exponentes se telescopan).

*Por uniformes ordenadas.* Se sortea $N=n$ con probabilidad $e^{-\lambda T}(\lambda T)^n/n!$, y luego $n$ uniformes independientes en $(0,T)$, cuyo vector ordenado tiene densidad $n!/T^n$ en la región $0<s_1<\dots<s_n<T$ (hay $n!$ ordenamientos del mismo conjunto de puntos). El producto es

$$
e^{-\lambda T}\frac{(\lambda T)^n}{n!}\cdot\frac{n!}{T^n}=\lambda^ne^{-\lambda T}.
$$

Las dos densidades coinciden para todo $n\ge0$ (con $n=0$ las dos dan $e^{-\lambda T}$). $\blacksquare$

∎

Se elige por comodidad. El de las exponenciales no necesita conocer $T$ de antemano y sigue llamada por llamada, como el [reloj de eventos del capítulo 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html); cuesta $N+1$ logaritmos. El de las uniformes necesita $T$ fijo y una **ordenación**, de orden $N\log N$, pero se escribe en una línea vectorizada: `np.sort(rng.uniform(0, T, rng.poisson(lam * T)))`.

**Ejemplo 6.3** (una hora del centro de atención). Con $\lambda=12$ y $T=1$ hora, el número de llamadas es $\text{Poi}(12)$: media 12, desviación 3,46 y $P(N=12)=0{,}1144$. Cada día de 8 a 20 horas daría 144 llamadas en promedio con la tasa constante de 12, pero en la realidad entran $m(8,20)=116{,}52$: la tasa constante no describe el día, y eso es lo que se arregla en la sección siguiente.

## Procesos de Poisson no homogéneos: el adelgazamiento de Lewis y Shedler

> **Imagínalo así.** Una cámara dispara siempre con la frecuencia de la hora pico y después se descartan fotos al azar: muchas de madrugada, casi ninguna a las 8. Lo que queda es el tráfico real. Eso es **adelgazar** (*thinning*): simular de más y tirar lo que sobra, con la probabilidad justa.

La intensidad cambia con el tiempo, así que ya no sirve acumular exponenciales de una sola tasa. Procesos estocásticos mostró dos salidas: invertir la medida media $m(t)$ (el cambio de reloj, que necesita $m^{-1}$ explícita o una tabla) y el adelgazamiento, que solo pide **acotar** $\lambda$.

**Teorema 6.4** (adelgazamiento de Lewis y Shedler). Sea $\lambda(t)$ una intensidad con $\lambda(t)\le\lambda^*$ para todo $t\in[0,T]$. Se simula un proceso de Poisson homogéneo de tasa $\lambda^*$ en $[0,T]$ y cada llegada, en el instante $s$, se **conserva** con probabilidad $\lambda(s)/\lambda^*$, independientemente de las demás. Las llegadas conservadas forman un proceso de Poisson no homogéneo de intensidad $\lambda(t)$ en $[0,T]$.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-adelgazamiento).** Sea $\mu=\lambda^*T$ y sea $N^*$ el número de candidatas, de Poisson de media $\mu$. Se toma una partición $0=t_0<\dots<t_r=T$ y se llama «celda» a cada par (ventana $l$, estado $e$), con $e\in\{\text{conservada},\text{descartada}\}$.

Dado $N^*=n$, las $n$ candidatas, sin ordenar, son uniformes independientes en $(0,T)$ (Procesos estocásticos, cap. 3), y cada una decide su estado con una probabilidad que depende solo de su instante $s$. Entonces los $n$ pares (instante, estado) son independientes e idénticamente distribuidos, y cada uno cae en la celda $(l,\text{conservada})$ con probabilidad

$$
q_l=\frac1T\int_{t_{l-1}}^{t_l}\frac{\lambda(s)}{\lambda^*}\,ds=\frac1\mu\int_{t_{l-1}}^{t_l}\lambda(s)\,ds,
$$

y en la celda $(l,\text{descartada})$ con probabilidad $q'_l=\frac{t_l-t_{l-1}}{T}-q_l\ge0$ (aquí se usa $\lambda\le\lambda^*$: sin eso, $q'_l$ sería negativa). Las probabilidades de todas las celdas suman 1. Los conteos por celda $(n_c)$ son multinomiales de parámetros $n$ y $(q_c)$. Como $N^*$ es de Poisson, para cualquier configuración con $n=\sum n_c$,

$$
P(N_c=n_c\ \forall c)=e^{-\mu}\frac{\mu^n}{n!}\cdot\frac{n!}{\prod n_c!}\prod q_c^{n_c}=\prod_c e^{-\mu q_c}\frac{(\mu q_c)^{n_c}}{n_c!},
$$

donde se usó $\sum_c q_c=1$ para escribir $e^{-\mu}=\prod_ce^{-\mu q_c}$. Es un producto: los conteos de las celdas son independientes y de Poisson de media $\mu q_c$. En particular, las conservadas en la ventana $l$ son de Poisson de media $\mu q_l=\int_{t_{l-1}}^{t_l}\lambda(s)\,ds$ e independientes entre ventanas: es la definición del proceso no homogéneo de intensidad $\lambda$ (Procesos estocásticos, cap. 4). $\blacksquare$

∎

*Diagrama: **El adelgazamiento como programa.** Se avanza el reloj con una exponencial de tasa $\lambda^*$; si pasó de $T$, se termina. Si no, una uniforme $U_2$ decide: se acepta la llegada si $U_2\le\lambda(t)/\lambda^*$ y se descarta si no. Cada candidata gasta dos uniformes.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-3))

El algoritmo es el de la figura: en cada vuelta, $t\leftarrow t-\ln U_1/\lambda^*$, y si $t\le T$ se acepta con probabilidad $\lambda(t)/\lambda^*$.

**Proposición 6.5** (eficiencia del adelgazamiento). El número esperado de candidatas es $\lambda^*T$ y cada candidata se conserva con probabilidad global $m(0,T)/(\lambda^*T)$, donde $m(0,T)=\int_0^T\lambda$. Esa probabilidad es máxima, entre las cotas válidas, para $\lambda^*=\sup_{[0,T]}\lambda$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-eficiencia).** El número de candidatas tiene media $\lambda^*T$ y el de conservadas, $m(0,T)$, por el teorema. La fracción conservada es el cociente. Una cota válida cumple $\lambda^*\ge\sup\lambda$, y el cociente decrece en $\lambda^*$, así que se maximiza con la menor cota válida. $\blacksquare$

∎

**Ejemplo 6.6** (el día del centro de atención con λ* = 16,1). El máximo de $\lambda(t)$ en $[8,20]$ es 16,0 en $t=10$. Se toma la cota algo mayor $\lambda^*=16{,}1$. Entonces se esperan $16{,}1\cdot12=193{,}2$ candidatas por día y se conservan $m(8,20)=116{,}52$, es decir, el $60{,}31\,\%$: casi 4 de cada 10 candidatas se tiran. Con `default_rng(2026)` y los tiempos de cada día ordenados con `np.sort`, el primer día sale con 179 candidatas y 102 conservadas. Con 10 000 días el promedio es de $193{,}24$ candidatas y $116{,}59$ conservadas (tasa de $60{,}34\,\%$), y la fracción de días con más de 50 llamadas entre las 8 y las 12 es $0{,}3476$, contra el valor exacto $0{,}3473$ de Procesos estocásticos.

*Diagrama: **Un día simulado.** Las candidatas son los puntos: su abscisa es la hora y su altura, una uniforme entre 0 y $\lambda^*=16{,}1$. Las que caen bajo la curva $\lambda(t)$ se conservan (en color); las que caen sobre ella se descartan (huecas). Abajo, las marcas de las conservadas.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-4))

> **Laboratorio interactivo: Adelgazamiento: dibuja la intensidad λ(t), lanza llegadas con la tasa máxima y mira cuáles se conservan**
>
> Arrastra los puntos de la curva (ratón o dedo) para dibujar tu propia intensidad entre las 8 y las 20 horas, o deja la del centro de atención. Cada punto es una candidata: su altura es un número uniforme entre 0 y $\lambda^*$; queda en color si cae bajo la curva y hueca si cae encima. Mueve $\lambda^*$: el barrido está en 16,1 y la lectura compara las candidatas, las conservadas y la tasa de aceptación con sus valores exactos. Bájala por debajo de 16 y mira qué le pasa al pico de las 10: el método deja de ser válido.
>
> Cada punto es una llamada candidata de un Poisson de tasa λ*: su posición horizontal es la hora y su altura, un número uniforme entre 0 y λ*. Se conserva si queda bajo la curva. Baja λ* hasta el máximo de λ(t) (16,0 a las 10 h) y verás que se desperdician menos puntos; por debajo del máximo el método deja de ser válido y el pico se recorta.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-lab-1

## El movimiento browniano en una rejilla y el puente browniano

Un movimiento browniano $B$ tiene incrementos independientes con $B(t)-B(s)\sim N(0,t-s)$ ([Procesos estocásticos, cap. 11](https://aaramirez.github.io/mate-procesos-estocasticos/11-movimiento-browniano.html)). En una rejilla $t_k=kh$ se simula sumando normales:

$$
B(t_k)=\sqrt h\,(Z_1+\dots+Z_k),\qquad Z_j\sim N(0,1)\ \text{independientes},
$$

con $Z$ por Box-Muller ([capítulo 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html)). Aquí no hay error de discretización en los puntos: el vector $(B(t_1),\dots,B(t_n))$ así generado tiene **exactamente** la ley del browniano en esos instantes, porque son sumas de normales independientes con las varianzas correctas. Lo que no se simula es lo que pasa **entre** puntos, que se rellena con segmentos.

*Diagrama: **Una trayectoria, tres rejillas.** Con 4, 16 y 64 pasos, las tres coinciden en los puntos de la rejilla gruesa: cada punto nuevo se sortea dado los extremos (normal con media el promedio y varianza $(b-a)/4$, con $b-a$ el largo del tramo que se parte, como se verá abajo). Al afinar, aparecen oscilaciones más pequeñas.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-5))

Lo que se pierde entre puntos puede importar. En «La partícula» de Procesos estocásticos, el máximo $\max_{[0,1]}B$ cumple $P(\max\ge1)=2(1-\Phi(1))=0{,}3173$. Con 20 000 trayectorias de 1 000 pasos y `default_rng(2026)`, el máximo **de la rejilla** da $0{,}3089$: subestima, porque el verdadero máximo puede caer entre dos puntos. Para corregirlo hace falta el puente.

**Definición 6.7** (puente browniano). Si $B$ es un movimiento browniano, el **puente browniano** (*Brownian bridge*) es el proceso

$$
B^\circ(t)=B(t)-t\,B(1),\qquad 0\le t\le1.
$$

Es decir, se le resta al browniano la recta que une el origen con su punto final, de modo que $B^\circ(0)=B^\circ(1)=0$: un browniano «amarrado» en los dos extremos.

**Teorema 6.8** (ley del puente). El puente $B^\circ$ es un proceso gaussiano centrado de covarianza $\operatorname{Cov}(B^\circ(s),B^\circ(t))=\min(s,t)-st$, y es independiente de $B(1)$. En consecuencia, para $b\in\mathbb R$, el proceso $B^b(t)=B^\circ(t)+tb$ tiene la ley del browniano **condicionado** a $B(1)=b$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-puente-ley).** Las combinaciones lineales de valores de $B$ son normales, así que $(B^\circ(t_1),\dots,B^\circ(t_k),B(1))$ es un vector gaussiano; $B^\circ$ es gaussiano y centrado. Para $s\le t$, con $\operatorname{Cov}(B(s),B(t))=\min(s,t)$,

$$
\operatorname{Cov}(B^\circ(s),B^\circ(t))=s-t\,s-s\,t+st\cdot1=s-st=\min(s,t)-st.
$$

(Los cuatro términos son $\operatorname{Cov}(B(s),B(t))=s$, $-t\operatorname{Cov}(B(s),B(1))=-ts$, $-s\operatorname{Cov}(B(1),B(t))=-st$ y $st\operatorname{Var}B(1)=st$.) Además,

$$
\operatorname{Cov}(B^\circ(t),B(1))=\operatorname{Cov}(B(t),B(1))-t\operatorname{Var}B(1)=t-t=0.
$$

Un vector gaussiano con covarianza cero entre dos bloques tiene los bloques independientes, de modo que $B^\circ$ es independiente de $B(1)$. Como $B(t)=B^\circ(t)+tB(1)$, condicionar en $B(1)=b$ no cambia la ley de $B^\circ$ y da $B(t)=B^\circ(t)+tb$. $\blacksquare$

∎

Esa es la receta para simular: **simula el browniano, réstale la recta**, y suma $tb$ si el puente debe terminar en $b$. La varianza $t(1-t)$ vale 0 en los extremos y $\tfrac14$ en el centro.

*Diagrama: **Del browniano al puente.** Tres paneles con la misma trayectoria: $B(t)$, la recta $t\,B(1)$ que une los extremos y su diferencia, el puente, que vuelve a cero en $t=1$. La banda verde es $\pm2\sqrt{t(1-t)}$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-6))

**Corolario 6.9** (el punto medio). Sean $a<b$ y $m=(a+b)/2$. Dados $B(a)$ y $B(b)$, el valor $B(m)$ es normal con media $\tfrac12(B(a)+B(b))$ y varianza $(b-a)/4$.

**Demostración · [Corolario 6.9](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-puntomedio).** Sea $D=B(m)-\tfrac12(B(a)+B(b))$. Es gaussiano y centrado. Su covarianza con $B(a)$ es $a-\tfrac12(a+a)=0$ y con $B(b)$ es $m-\tfrac12(a+b)=0$, así que es independiente de $(B(a),B(b))$ (vector gaussiano). Su varianza es $m+\tfrac14(a+b+2a)-(a+m)=\tfrac{b-a}{4}$. Entonces $B(m)=\tfrac12(B(a)+B(b))+D$ con $D\sim N(0,(b-a)/4)$ independiente de los extremos. $\blacksquare$

∎

Con eso se **refina** una trayectoria sin cambiar lo ya hecho: se sortea $B(1)$, luego $B(\tfrac12)$, luego $B(\tfrac14)$ y $B(\tfrac34)$, y así (la construcción de Lévy de Procesos estocásticos).

> **Laboratorio interactivo: El puente browniano: fija el punto final y mira las trayectorias pinzadas en los dos extremos, construidas desde el browniano**
>
> Mueve el valor final $b$ y elige cómo se construye el puente: restando la recta al browniano o por puntos medios. La gráfica de arriba dibuja 40 puentes, uno resaltado junto al browniano del que sale y a la recta que se le resta; la de abajo compara la varianza simulada en cada instante con $t(1-t)$. La lectura da la varianza en $t=\tfrac12$, la media del máximo del valor absoluto y la probabilidad de que no pase de 1,3581.
>
> Con «Restando» el puente sale de un browniano al que se le quita la recta t·B(1) y se le suma t·b; con «Puntos medios» se sortea el valor central dado los extremos (media el promedio, varianza (b−a)/4, con b−a el largo del tramo que se parte) y se repite en cada mitad. Las dos construcciones dan el mismo proceso. Con b = 0 la varianza en t = ½ debe dar ¼ y el máximo del valor absoluto debe tener media 0,8687.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-lab-3

Con el puente se corrige el máximo: dentro de un paso de la rejilla, de $a$ a $b$ en un tiempo $h$, el browniano es un puente (escalado) y su máximo se puede decidir con una sola uniforme.

**Proposición 6.10** (el máximo del browniano en un tramo). Sea $B$ un browniano con $B(0)=a$ y $B(h)=b$. Para un nivel $\ell\ge\max(a,b)$,

$$
P\Bigl(\max_{[0,h]}B\ge\ell\ \Big|\ B(0)=a,\,B(h)=b\Bigr)=\exp\Bigl\{-\frac{2(\ell-a)(\ell-b)}{h}\Bigr\}.
$$

**Demostración · [Proposición 6.10](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-max-tramo).** Por el principio de reflexión (Procesos estocásticos, cap. 11), para $b<\ell$ la reflexión de la trayectoria a partir del primer paso por $\ell$ da $P_a(\max\ge\ell,\ B(h)\in db)=\varphi_h(2\ell-a-b)\,db$, con $\varphi_h$ la densidad $N(0,h)$. Dividiendo entre la densidad $\varphi_h(b-a)\,db$ de $B(h)$,

$$
\frac{\varphi_h(2\ell-a-b)}{\varphi_h(b-a)}=\exp\Bigl\{-\frac{(2\ell-a-b)^2-(b-a)^2}{2h}\Bigr\}=\exp\Bigl\{-\frac{4(\ell-a)(\ell-b)}{2h}\Bigr\},
$$

porque $(2\ell-a-b)^2-(b-a)^2=\bigl((2\ell-a-b)-(b-a)\bigr)\bigl((2\ell-a-b)+(b-a)\bigr)=(2\ell-2b)(2\ell-2a)$. Si $b=\ell$ el valor es 1, consistente con la fórmula. $\blacksquare$

∎

**Ejemplo 6.11** (el máximo de la partícula, corregido). En cada tramo de la rejilla de 1 000 pasos se sortea una uniforme $U$ y se declara que el máximo cruzó el nivel 1 si $U<\exp\{-2(1-a)(1-b)/h\}$, o si ya lo cruzó un extremo. Con las mismas 20 000 trayectorias, la estimación pasa de $0{,}3089$ (solo los puntos) a $0{,}3176$, a $0{,}0003$ del exacto $0{,}3173$. Se corrigió sin afinar la rejilla.

El puente también está en la estadística: $\sqrt n\,(F_n(t)-t)$, con $F_n$ la distribución empírica de $n$ uniformes, converge a un puente, y el máximo de su valor absoluto es el estadístico de Kolmogorov-Smirnov ([Inferencia, cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)). Su media es $\sqrt{\pi/2}\,\ln2=0{,}8687$ y $P(\max|B^\circ|\le1{,}3581)=0{,}95$.

## Procesos gaussianos y el browniano fraccionario: Cholesky y el método de la incrustación circulante

Un **proceso gaussiano** está determinado por su media y su núcleo de covarianza $K(s,t)$. En una rejilla de $n$ puntos $t_1<\dots<t_n$, su valor es un vector $X\sim N(0,K)$ con $K_{ij}=K(t_i,t_j)$, y se simula con la factorización de Cholesky $K=LL^\top$: si $Z\sim N(0,I)$, entonces $X=LZ$ tiene covarianza $LL^\top=K$ ([capítulo 5](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html)). Con $K$ de $n\times n$ cuesta del orden de $n^3/3$ operaciones y $n^2$ de memoria. Un caso fácil es el de Ornstein-Uhlenbeck estacionario, $K(s,t)=e^{-|t-s|}$, cuyos valores en una rejilla de paso $h$ forman un AR(1) con $\phi=e^{-h}$, que se simula paso a paso sin matrices.

El ejemplo importante es el que no admite esa recursión.

**Definición 6.12** (browniano fraccionario). El **movimiento browniano fraccionario** (*fractional Brownian motion*) de exponente de Hurst $H\in(0,1)$ es el proceso gaussiano centrado $B_H$ con $B_H(0)=0$ y

$$
\operatorname{Var}\bigl(B_H(t)-B_H(s)\bigr)=|t-s|^{2H}.
$$

Por la identidad de polarización, $\operatorname{Cov}(B_H(s),B_H(t))=\tfrac12\bigl(\operatorname{Var}B_H(s)+\operatorname{Var}B_H(t)-\operatorname{Var}(B_H(t)-B_H(s))\bigr)=\tfrac12\bigl(s^{2H}+t^{2H}-|t-s|^{2H}\bigr)$. Con $H=\tfrac12$ es el browniano. Es de incrementos estacionarios y autosimilar: $B_H(ct)\overset d=c^HB_H(t)$. Lo que cambia con $H$ es la **dependencia entre incrementos**.

**Proposición 6.13** (la correlación de los incrementos). Sea $\gamma(k)=\operatorname{Cov}\bigl(B_H(1),\,B_H(k+1)-B_H(k)\bigr)=\tfrac12\bigl((k+1)^{2H}-2k^{2H}+(k-1)^{2H}\bigr)$, la covarianza de dos incrementos unitarios separados $k$ pasos ($k\ge1$). Entonces $\gamma(1)=2^{2H-1}-1$, que es negativo si $H<\tfrac12$ y positivo si $H>\tfrac12$, y $\gamma(k)\sim H(2H-1)\,k^{2H-2}$ cuando $k\to\infty$. Para $H>\tfrac12$, $\sum_k\gamma(k)=\infty$.

**Demostración · [Proposición 6.13](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-correlacion).** La fórmula de $\gamma$ sale de la covarianza: $\operatorname{Cov}(B_H(1),B_H(k+1)-B_H(k))=\tfrac12\bigl(1+(k+1)^{2H}-k^{2H}\bigr)-\tfrac12\bigl(1+k^{2H}-(k-1)^{2H}\bigr)$. Con $k=1$: $\gamma(1)=\tfrac12(2^{2H}-2)=2^{2H-1}-1$, y $2^{2H-1}>1$ si y solo si $H>\tfrac12$. Para $k$ grande, con $x=1/k$ y el desarrollo de Taylor $(1+x)^{2H}+(1-x)^{2H}-2=2H(2H-1)x^2+O(x^4)$,

$$
\gamma(k)=\tfrac12k^{2H}\bigl[(1+x)^{2H}+(1-x)^{2H}-2\bigr]=H(2H-1)k^{2H-2}\bigl(1+O(k^{-2})\bigr).
$$

La serie $\sum k^{2H-2}$ diverge si y solo si $2H-2\ge-1$; con $H>\tfrac12$ el exponente cumple $2H-2>-1$ y el coeficiente $H(2H-1)$ es positivo, así que $\sum\gamma(k)=\infty$. $\blacksquare$

∎

Con $H=0{,}2$ la correlación vale $-0{,}3402$: a un alza le sigue una baja, y la trayectoria es **rugosa**. Con $H=0{,}8$ vale $0{,}5157$ y la trayectoria es **suave y persistente**, con memoria larga porque las correlaciones decaen tan despacio que su suma diverge. Por eso modela cosas de memoria larga: el tráfico de las redes de datos, autosimilar con $H$ cerca de 0,8 en estudios clásicos del Ethernet de los años noventa, y la volatilidad de los precios, rugosa, con $H$ cerca de 0,1 en trabajos recientes.

*Diagrama: **El mismo ruido, tres exponentes.** Las tres trayectorias salen de la misma $Z$ pasada por el núcleo de covarianza con $H=0{,}2$, $0{,}5$ y $0{,}8$. La rugosidad y la persistencia cambian el carácter de la trayectoria sin cambiar el azar de fondo.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-7))

> **Laboratorio interactivo: El exponente de Hurst: mueve H y mira el browniano fraccionario pasar de rugoso y antipersistente a suave y con tendencia**
>
> Mueve $H$ de 0,05 a 0,95 con la misma serie de normales: la trayectoria resaltada cambia de carácter sin cambiar de azar. La banda verde es $\pm2\,t^{H}$. Abajo, la autocorrelación simulada de los incrementos con 300 trayectorias contra la exacta $\rho(k)$: negativa con $H<\tfrac12$, nula en el browniano, positiva y lenta con $H>\tfrac12$.
>
> Las trayectorias usan la misma serie de normales Z en todo H: al mover el deslizador la misma trayectoria cambia de carácter. Se genera por Cholesky con 256 puntos. La autocorrelación es la de los *incrementos* (el ruido fraccionario): negativa con H < ½, cero con H = ½ y positiva con H > ½.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-lab-2

Cholesky funciona, pero cuesta: con $n=2^{14}$ la matriz tiene 268 millones de entradas y la factorización, del orden de $10^{12}$ operaciones. La **incrustación circulante** (*circulant embedding*, de Davies y Harte) aprovecha que los **incrementos** del browniano fraccionario son estacionarios: forman el **ruido gaussiano fraccionario** (*fractional Gaussian noise*), con covarianza $\operatorname{Cov}(X_i,X_{i+k})=\gamma(k)$ que solo depende de $k$, y la matriz de covarianza de un proceso estacionario es de **Toeplitz** (constante a lo largo de cada diagonal). Una matriz circulante se diagonaliza con la transformada de Fourier, y se calcula con la **transformada rápida de Fourier** (*fast Fourier transform*, FFT) en $O(n\log n)$.

**Proposición 6.14** (simular con una matriz circulante). Sea $C$ una matriz circulante simétrica de $m\times m$ con primera fila $c=(c_0,\dots,c_{m-1})$ y valores propios $\lambda_k=\sum_jc_je^{-2\pi ijk/m}$, todos $\ge0$ (la FFT de $c$). Sean $a,b\in\mathbb R^m$ vectores de normales estándar independientes, $\xi=a+ib$ y

$$
Y_j=\frac1{\sqrt m}\sum_{k=0}^{m-1}\sqrt{\lambda_k}\,\xi_k\,e^{2\pi ijk/m}.
$$

Entonces $\operatorname{Re}Y$ e $\operatorname{Im}Y$ son vectores gaussianos independientes, cada uno con covarianza $C$. La primera fila $c$ se arma con $c_k=\gamma(k)$ para $0\le k\le n$ y $c_{m-k}=\gamma(k)$, con $m=2n$.

**Demostración · [Proposición 6.14](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-circulante).** Sea $F$ la matriz con entradas $F_{jk}=e^{-2\pi ijk/m}$, que cumple $F^*F=mI$ y diagonaliza a $C$: $C=\frac1mF^*\Lambda F$ con $\Lambda=\operatorname{diag}(\lambda_k)$. Con $Y=m^{-1/2}F^*\Lambda^{1/2}\xi$ se tiene $E[\xi\xi^*]=2I$ (porque $E|a_k|^2=E|b_k|^2=1$) y $E[\xi\xi^\top]=0$ (porque $E(a_k^2-b_k^2)=0$ y $E(a_kb_k)=0$). Entonces

$$
E[YY^*]=\tfrac1mF^*\Lambda^{1/2}\,(2I)\,\Lambda^{1/2}F=2C,\qquad E[YY^\top]=\tfrac1mF^*\Lambda^{1/2}\,0\,\Lambda^{1/2}\overline F=0.
$$

Con $Y=U+iV$, parte real e imaginaria,

$$
E[YY^*]=E[UU^\top]+E[VV^\top]+i\bigl(E[VU^\top]-E[UV^\top]\bigr),\qquad E[YY^\top]=E[UU^\top]-E[VV^\top]+i\bigl(E[UV^\top]+E[VU^\top]\bigr).
$$

Las partes reales dan $E[UU^\top]+E[VV^\top]=2C$ y $E[UU^\top]-E[VV^\top]=0$, o sea $E[UU^\top]=E[VV^\top]=C$. Las partes imaginarias son cero en los dos lados (la primera porque $2C$ es real, la segunda porque $E[YY^\top]=0$): $E[VU^\top]=E[UV^\top]$ y $E[UV^\top]=-E[VU^\top]$, de donde $E[UV^\top]=0$. $U$ y $V$ son conjuntamente gaussianos (combinaciones lineales de $a$ y $b$) y no correlacionados, luego independientes. La covarianza de $C$ restringida a las primeras $n$ entradas es la de $\gamma$, pues $c_{|i-j|}=\gamma(|i-j|)$ para $|i-j|\le n$ (la incrustación circular copia $\gamma$ hasta $n$ y la refleja). $\blacksquare$

∎

Con las $n$ primeras entradas de $\operatorname{Re}Y$ se tienen los incrementos con covarianza $\gamma$, y su suma acumulada, escalada por $n^{-H}$, es el browniano fraccionario en $[0,1]$. La parte imaginaria es una segunda muestra independiente, gratis. Para el ruido fraccionario con $0<H<1$ y la incrustación mínima $m=2n$ los valores propios resultan no negativos (resultado conocido); el programa lo comprueba de todos modos, y si alguno fuera negativo se agranda $m$. Con $n=1\,024$ el menor valor propio es $0{,}0063$ para $H=0{,}2$, $1$ para $H=\tfrac12$ y $0{,}3736$ para $H=0{,}8$.

*Diagrama: **Incrustación circulante.** La autocovarianza $\gamma$ se cierra en una fila circulante de longitud $2n$; su FFT da los valores propios; se multiplica la raíz de cada uno por una normal compleja, se aplica otra FFT y la parte real de las primeras $n$ entradas son los incrementos. Abajo, la comparación de costos con Cholesky.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-8))

> **Laboratorio interactivo: Incrustación circulante: sube el número de puntos del browniano fraccionario y compara el tiempo de Cholesky con el de la FFT**
>
> «Medir los tiempos» genera trayectorias con los dos métodos para $n=2^5,2^6,\dots$ hasta el tamaño elegido y dibuja el tiempo en escala logarítmica en los dos ejes: Cholesky sube con pendiente 3 y la FFT casi con pendiente 1. Cholesky se mide hasta $n=1\,024$ y después se extrapola. Los tiempos son los de tu navegador y tu equipo. La trayectoria de abajo es del método rápido, y la lectura compara su autocorrelación con la exacta.
>
> Los tiempos son los de tu navegador y tu equipo, y varían entre corridas; la forma de las curvas no. Cholesky se mide hasta n = 1024 (más tardaría demasiado: se extrapola); la FFT llega hasta 2^16. La trayectoria de abajo es del método rápido con el n elegido y su autocorrelación de rezago 1 se compara con la exacta.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-lab-4

## Ecuaciones diferenciales estocásticas: el esquema de Euler-Maruyama y su orden de convergencia (la integral de Itô está en Finanzas cuantitativas)

Una **ecuación diferencial estocástica** (*stochastic differential equation*, EDE) describe una cantidad que evoluciona con una deriva y un ruido browniano:

$$
dX=a(X)\,dt+b(X)\,dW,\qquad X(0)=X_0,
$$

donde $a$ es la **deriva** (*drift*), la tendencia, y $b$ la **difusión** (*diffusion*), el tamaño del ruido. Qué significa exactamente $\int b\,dW$ es la integral de Itô, que pertenece a [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html) y aquí no se desarrolla: para simular basta la regla $dW\approx\sqrt h\,Z$. Se discretiza el tiempo con paso $h$ y se aplica en cada paso la actualización

$$
X_{k+1}=X_k+a(X_k)\,h+b(X_k)\,\sqrt h\,Z_k,\qquad Z_k\sim N(0,1).\tag{6.1}
$$

con las $Z_k$ independientes. Es el **esquema de Euler-Maruyama** (*Euler-Maruyama method*): el de Euler para ecuaciones diferenciales, más un incremento browniano.

*Diagrama: **Euler-Maruyama.** Izquierda, el programa: $X\leftarrow X+a(X)h+b(X)\sqrt hZ$ y $t\leftarrow t+h$ hasta llegar a $T$. Derecha, veinte trayectorias de la ecuación de Ornstein-Uhlenbeck con $h=0{,}1$ contra la media exacta $e^{-t}$ y la banda de dos desviaciones exactas.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-9))

La diferencia con una ecuación diferencial ordinaria es que el error se mide de dos maneras, porque hay dos preguntas distintas. El **error fuerte** (*strong*) pregunta cuánto se parece la trayectoria simulada a la verdadera, con el **mismo** movimiento browniano: $E|X(T)-X_h(T)|$. El **error débil** (*weak*) pregunta cuánto se parece la **ley**, y se mide con una función de prueba $\varphi$: $|E\varphi(X(T))-E\varphi(X_h(T))|$.

**Teorema 6.15** (orden de Euler-Maruyama, enunciado). Si $a$ y $b$ son lipschitzianas y de crecimiento lineal, el esquema [(6.1)](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#eq:sim06-em) tiene orden fuerte $\tfrac12$: $E|X(T)-X_h(T)|\le C\sqrt h$. Si además $a$, $b$ y $\varphi$ son suficientemente suaves, tiene orden débil 1: $|E\varphi(X(T))-E\varphi(X_h(T))|\le Ch$.

La idea es esta. En un paso, el esquema deja un error local que contiene el término $\tfrac12b\,b'\,((\Delta W)^2-h)$, de tamaño $h$ pero de **media cero**. Al sumar los $1/h$ pasos, esos términos centrados se suman como los de un paseo al azar, $\sqrt{1/h}\cdot h=\sqrt h$: de ahí el orden fuerte $\tfrac12$. Pero en las **medias** se cancelan, y lo que queda es el error determinista de la deriva, de orden $h$: el orden débil 1. Si $b$ es constante (ruido aditivo), $b'=0$ y ese término desaparece: el orden fuerte sube a 1, y el esquema coincide con el de Milstein, que agrega justamente ese término.

**Ejemplo 6.16** (Ornstein-Uhlenbeck, a mano). Para $dX=-X\,dt+dW$ con $X_0=1$ la solución es normal con $E\,X(t)=e^{-t}$ y $\operatorname{Var}X(t)=(1-e^{-2t})/2$, de modo que en $t=1$ valen $0{,}3679$ y $0{,}4323$. El esquema da $X_{k+1}=(1-h)X_k+\sqrt hZ_k$, y sus momentos se calculan **exactos**: la media cumple $m_{k+1}=(1-h)m_k$ y la varianza $v_{k+1}=(1-h)^2v_k+h$. Con $n=1/h$ pasos:

$$
m_n=(1-h)^{1/h},\qquad v_n=\frac{1-(1-h)^{2/h}}{2-h}.
$$

Como $(1-h)^{1/h}=e^{-1-h/2+O(h^2)}=e^{-1}(1-\tfrac h2+O(h^2))$, el error de la media es $-\tfrac12e^{-1}h+O(h^2)$, es decir, $-0{,}184\,h$. Del mismo modo, $(1-h)^{2/h}=e^{-2}(1-h+O(h^2))$ y el error de la varianza es $\tfrac14(1+e^{-2})\,h+O(h^2)=0{,}284\,h$. Los dos errores son proporcionales a $h$: orden débil 1, demostrado para este caso.

| $h$ | media del esquema | error | varianza del esquema | error |
|---|---|---|---|---|
| 0,1 | 0,348678 | −0,019201 | 0,462328 | +0,029996 |
| 0,01 | 0,366032 | −0,001847 | 0,435186 | +0,002854 |
| 0,001 | 0,367695 | −0,000184 | 0,432616 | +0,000284 |

Al dividir $h$ entre 10 el error se divide entre 10. Hay además un riesgo de **estabilidad**: aquí la media se multiplica por $1-h$ en cada paso; con $h>1$ el factor es negativo (oscila) y con $h>2$ explota, mientras la solución verdadera decae.

> **Laboratorio interactivo: Euler-Maruyama: baja el paso y mira el error fuerte frente a la solución exacta del browniano geométrico en log-log, con pendiente ½**
>
> Elige la ecuación y el número de trayectorias. La gráfica de arriba es el error fuerte $E|X(1)-X_h(1)|$ contra $h=2^{-k}$ en escala logarítmica; la recta ajustada debe tener pendiente $\tfrac12$ en el browniano geométrico (ruido multiplicativo) y 1 en Ornstein-Uhlenbeck (ruido aditivo). Los cuadrados verdes son el error débil exacto, de pendiente 1. Abajo, una trayectoria exacta y su aproximación con el mismo browniano; mueve el paso mostrado.
>
> El error fuerte es E|X(1) − X_h(1)|, el de la trayectoria misma, con el *mismo* browniano para la solución exacta y para el esquema. El débil es |E X(1) − E X_h(1)|, el de la media, y se calcula exacto con la recursión del esquema. Cambia de ecuación y compara las pendientes: el ruido aditivo da orden fuerte 1 y el multiplicativo, ½.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-lab-5

### Práctica (en la terminal): Euler-Maruyama en Ornstein-Uhlenbeck con tres pasos

Vas a simular $dX=-X\,dt+dW$ con $X_0=1$ y pasos $h=0{,}1$, $0{,}01$ y $0{,}001$, y a comparar la media y la varianza en $t=1$ con las exactas. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `ou_euler.py` en la carpeta.

```
"""Euler-Maruyama para dX = -X dt + dW, X(0) = 1: media y varianza en t = 1 con pasos h = 0.1, 0.01 y 0.001.

Uso: python ou_euler.py   (en la carpeta simulacion, con el entorno activado)
"""
import math

import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
n = 200_000                      # trayectorias por paso h
exacta_media = math.exp(-1)      # E X(1) = e^{-1}
exacta_var = (1 - math.exp(-2)) / 2   # Var X(1) = (1 - e^{-2}) / 2
print(f"Exactas: E X(1) = {exacta_media:.4f}   Var X(1) = {exacta_var:.4f}")
print(f"{'h':>6} {'media sim':>10} {'err. est.':>9} {'media esquema':>14} {'error':>9} {'var sim':>9} {'var esquema':>12} {'error':>9}")

hs, err_media, err_var = [0.1, 0.01, 0.001], [], []
for h in hs:
    pasos = round(1 / h)
    x = np.ones(n)
    raiz = math.sqrt(h)
    for _ in range(pasos):
        x += -x * h + raiz * rng.standard_normal(n)
    # el esquema, calculado exactamente: m <- (1-h) m ; v <- (1-h)^2 v + h
    media_esq = (1 - h) ** pasos
    var_esq = (1 - (1 - h) ** (2 * pasos)) / (2 - h)
    err_media.append(media_esq - exacta_media)
    err_var.append(var_esq - exacta_var)
    print(f"{h:>6} {x.mean():>10.4f} {x.std(ddof=1) / math.sqrt(n):>9.4f} {media_esq:>14.6f} {media_esq - exacta_media:>+9.6f} "
          f"{x.var(ddof=1):>9.4f} {var_esq:>12.6f} {var_esq - exacta_var:>+9.6f}")

print("Cociente de errores al dividir h entre 10:")
print("  media:", [round(err_media[i] / err_media[i + 1], 2) for i in range(2)])
print("  varianza:", [round(err_var[i] / err_var[i + 1], 2) for i in range(2)])

plt.loglog(hs, np.abs(err_media), "o-", label="|error de la media|")
plt.loglog(hs, np.abs(err_var), "s-", label="|error de la varianza|")
plt.loglog(hs, hs, "k--", label="pendiente 1")
plt.xlabel("paso h")
plt.ylabel("error del esquema en t = 1")
plt.legend()
plt.title("Euler-Maruyama en Ornstein-Uhlenbeck: orden débil 1")
plt.savefig("ou_euler.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python ou_euler.py
```

**Qué observar:** la tabla muestra, para cada $h$, la media y la varianza simuladas con 200 000 trayectorias y las del esquema calculadas exactas. Con $h=0{,}1$ la media simulada es $0{,}3489$ y la varianza $0{,}4604$, contra las exactas $0{,}3679$ y $0{,}4323$: el error es visible. Con $h=0{,}001$ la media simulada es $0{,}3667$ y la varianza $0{,}4343$; ahora el error del esquema, $-0{,}000184$ en la media, es **menor que el error de Monte Carlo** (error estándar $0{,}0015$), y la simulación ya no lo distingue. Por eso el programa imprime también los momentos exactos del esquema: ahí el error baja de $-0{,}019201$ a $-0{,}001847$ y a $-0{,}000184$ en la media, con cociente $10{,}4$ y $10{,}0$ al dividir $h$ entre 10, y de $+0{,}029996$ a $+0{,}002854$ y $+0{,}000284$ en la varianza: el error es proporcional a $h$, el orden débil 1. En `ou_euler.png` los dos errores caen en una recta paralela a la de pendiente 1.

## Procesos de Lévy: Poisson compuesto más browniano y los saltos

Los procesos de esta sección tienen incrementos independientes y estacionarios, como el Poisson y el browniano, pero juntan sus dos comportamientos.

**Definición 6.17** (proceso de Lévy). Un **proceso de Lévy** (*Lévy process*) es un proceso $X$ con $X(0)=0$, incrementos independientes y estacionarios y trayectorias continuas por la derecha con límites por la izquierda, sin saltos en instantes fijos.

El ejemplo más simple, que cubre este capítulo, es la **difusión con saltos** (*jump-diffusion*): un browniano con deriva más un proceso de Poisson compuesto independiente,

$$
X(t)=\mu t+\sigma B(t)+\sum_{i=1}^{N(t)}Y_i,
$$

con $N$ de Poisson de tasa $\lambda$, $Y_i$ independientes e idénticamente distribuidos, e independientes de $B$ y de $N$. El Poisson compuesto es el de [Procesos estocásticos, cap. 4](https://aaramirez.github.io/mate-procesos-estocasticos/04-poisson-compuesto-y-no-homogeneo.html). Es el modelo de Merton (1976) para precios con saltos. El teorema de Lévy-Itô dice que **todo** proceso de Lévy es una suma de esta forma, con la diferencia de que los saltos pequeños pueden ser infinitos y entonces se compensan (la serie de saltos converge solo tras restarle su media). Así se tienen, por ejemplo, el proceso gamma y el de varianza gamma.

**Proposición 6.18** (momentos y exponente característico). Si $E(Y^2)<\infty$, entonces $E\,X(t)=t\,(\mu+\lambda E(Y))$ y $\operatorname{Var}X(t)=t\,(\sigma^2+\lambda E(Y^2))$. Además $E\,e^{i\theta X(t)}=e^{t\psi(\theta)}$ con $\psi(\theta)=i\mu\theta-\tfrac12\sigma^2\theta^2+\lambda\bigl(\varphi_Y(\theta)-1\bigr)$.

**Demostración · [Proposición 6.18](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-levy-mom).** Las tres piezas $\mu t$, $\sigma B(t)$ y $S(t)=\sum_{i\le N(t)}Y_i$ son independientes y la primera es determinista. La media y la varianza de $S(t)$ son $\lambda t\,E(Y)$ y $\lambda t\,E(Y^2)$ (Procesos estocásticos, cap. 4), y $\sigma B(t)$ tiene media 0 y varianza $\sigma^2t$. Las medias se suman y, por la independencia, las varianzas también. La función característica de una suma de independientes es el producto: la de $\sigma B(t)$ es $e^{-\sigma^2\theta^2t/2}$ y la de $S(t)$ es $e^{\lambda t(\varphi_Y(\theta)-1)}$ (el mismo cálculo de la función generatriz con $\varphi_Y$ en lugar de $M_Y$). El producto con $e^{i\mu\theta t}$ da $e^{t\psi(\theta)}$. $\blacksquare$

∎

Para simular, la clave es que los incrementos son independientes y estacionarios: para una rejilla de paso $h$, el incremento en cada paso es

$$
\Delta X=\mu h+\sigma\sqrt h\,Z+\sum_{i=1}^{M}Y_i,\qquad M\sim\text{Poi}(\lambda h),
$$

con $Z$ normal y $M$ de Poisson (o contado con exponenciales) independientes. Y a diferencia de Euler-Maruyama, aquí **no hay error de discretización** en los puntos de la rejilla: el vector $(X(h),X(2h),\dots)$ tiene exactamente la ley correcta. En particular, $X(1)$ se simula en **un solo paso**.

**Ejemplo 6.19** (el trabajo que llega al centro de atención). Se mide en horas de trabajo pendiente. Las llamadas llegan con $\lambda=12$ por hora y cada una trae un trabajo exponencial de media 4 minutos, $E(Y)=1/15$ de hora y $E(Y^2)=2/225$. El cajero descarga una hora de trabajo por hora: deriva $\mu=-1$. Se agrega un ruido browniano $\sigma=0{,}3$ para la variación del ritmo del agente. Entonces $E\,X(1)=-1+12/15=-0{,}2$ (la utilización es $\rho=0{,}8$) y

$$
\operatorname{Var}X(1)=0{,}3^2+12\cdot\tfrac{2}{225}=0{,}09+0{,}1067=0{,}1967.
$$

Los cumulantes del Poisson compuesto son $\kappa_n=\lambda E(Y^n)$ (Procesos estocásticos, cap. 4), así que $\kappa_3=\lambda E(Y^3)=12\cdot6/15^3=0{,}02133$ (el browniano no aporta) y la asimetría es $\kappa_3/\operatorname{Var}^{3/2}=0{,}2446$, una cola derecha moderada. Es la carga **sin** frontera: no es una cola, porque $X$ puede ser negativo. La cola real, que se queda en cero cuando el agente se desocupa, se simula evento por evento en el [capítulo 7](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html).

*Diagrama: **Un proceso de Lévy en tres piezas.** La línea discontinua gris es la parte continua (deriva $-1$ y browniano de desviación 0,3); los escalones son el Poisson compuesto (12 llamadas por hora, duración exponencial de media 4 minutos); la línea gruesa es la suma, una sierra que baja con la deriva y sube con cada llamada.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-diagrama-10))

Con saltos de actividad infinita (proceso gamma, $\alpha$-estables) no se puede sumar un número finito de saltos, pero muchos tienen **incrementos con ley conocida** y se simula esa ley: el incremento de un proceso gamma es gamma, y `scipy.stats.levy_stable` genera estables. El Poisson compuesto de las aseguradoras (ruina de Cramér-Lundberg) está en [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html).

> **Laboratorio interactivo: Saltos de Lévy: mueve la tasa de saltos y la volatilidad y mira el browniano con saltos de Poisson compuesto**
>
> Mueve $\lambda$, la duración media de cada llamada, la volatilidad $\sigma$ y la deriva $\mu$. Arriba, 30 trayectorias de 3 horas, una resaltada, con la media y la banda de $\pm2$ desviaciones exactas; abajo, el histograma de $X(1)$ con la normal de los mismos dos momentos. Baja $\lambda$ y sube la duración: $X(1)$ se aleja de la normal y la asimetría se nota. Con $\lambda=0$ queda solo el browniano con deriva.
>
> X(t) = μt + σB(t) + Σ Yᵢ. La deriva μ = −1 y las llamadas de 4 minutos son las del centro de atención: el cajero «descarga» una hora de trabajo por hora y las llamadas lo cargan. Aquí no hay frontera en cero: no es una cola, es el proceso de Lévy. Con pocas llamadas y duraciones largas, X(1) deja de parecerse a una normal.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#06-lab-6

> **En la práctica.** **Dónde se usa.** El adelgazamiento alimenta los simuladores de eventos discretos de centros de atención y redes (SimPy, en el capítulo 7). `numpy.random.Generator` trae `poisson`, `exponential` y `standard_normal`, y con `numpy.fft` la incrustación circulante se programa en unas diez líneas; el paquete `fbm` de Python la implementa. Para ecuaciones diferenciales estocásticas existen `torchsde` y `DifferentialEquations.jl` (Julia), con Euler-Maruyama, Milstein y esquemas de orden mayor. En finanzas, Monte Carlo con difusiones y saltos valora derivados y mide riesgo.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Con el día del centro, calcula la fracción de candidatas que se conservan y el número esperado de candidatas si se usa $\lambda^*=20$ en lugar de 16,1. ¿Cambia la ley de las llegadas conservadas?

**Pista.** Usa [Proposición 6.5](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-eficiencia): fracción $=m(8,20)/(\lambda^*\cdot12)$ con $m(8,20)=116{,}52$.

**Solución.** Se esperan $20\cdot12=240$ candidatas y se conserva $116{,}52/240=0{,}4855$, el $48{,}55\,\%$. La ley de las conservadas **no cambia**: el teorema vale para toda cota $\lambda^*\ge16$. Solo se gasta más: de 193,2 a 240 candidatas por día.

**Ejercicio 6.2** ★★★. Demuestra que adelgazar con $\lambda^{**}>\lambda^*\ge\sup\lambda$ da el mismo proceso que adelgazar con $\lambda^*$: aceptar cada candidata de tasa $\lambda^{**}$ con probabilidad $\lambda^*/\lambda^{**}$ da un Poisson homogéneo de tasa $\lambda^*$, y luego se aplica el teorema.

**Pista.** Aplica [Teorema 6.4](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-adelgazamiento) a la intensidad constante $\lambda^*$ con cota $\lambda^{**}$. Después compón las dos aceptaciones.

**Solución.** Por [Teorema 6.4](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-adelgazamiento) con intensidad constante $\lambda^*\le\lambda^{**}$, las candidatas conservadas con probabilidad $\lambda^*/\lambda^{**}$ forman un Poisson homogéneo de tasa $\lambda^*$. Aplicar luego el teorema con $\lambda^*$ conserva con $\lambda(s)/\lambda^*$. Una llegada pasa las dos pruebas con probabilidad $\frac{\lambda^*}{\lambda^{**}}\cdot\frac{\lambda(s)}{\lambda^*}=\frac{\lambda(s)}{\lambda^{**}}$, que es la prueba directa con la cota $\lambda^{**}$: los dos procedimientos aceptan con la misma regla (las decisiones son independientes), así que dan el mismo proceso.

**Ejercicio 6.3** ★★☆. Para el puente browniano, demuestra que $\operatorname{Var}B^\circ(t)=t(1-t)$ y que $B^\circ(t)$ y $B^\circ(1-t)$ tienen la misma ley. ¿En qué $t$ es máxima la varianza?

**Pista.** Usa la covarianza de [Teorema 6.8](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html#sim06-puente-ley) con $s=t$.

**Solución.** Con $s=t$ la covarianza es $t-t^2=t(1-t)$, simétrica bajo $t\mapsto1-t$ y gaussiana centrada, así que $B^\circ(t)$ y $B^\circ(1-t)$ tienen la misma ley $N(0,t(1-t))$. Es máxima en $t=\tfrac12$ y vale $\tfrac14$.

**Ejercicio 6.4** ★★☆. Para el browniano fraccionario con $H=0{,}8$, calcula $\gamma(1)$ y $\gamma(2)$ y compara con la aproximación $H(2H-1)k^{2H-2}$.

**Pista.** Usa $\gamma(k)=\tfrac12((k+1)^{2H}-2k^{2H}+(k-1)^{2H})$ con $2H=1{,}6$.

**Solución.** $\gamma(1)=2^{0{,}6}-1=0{,}5157$ y $\gamma(2)=\tfrac12(3^{1{,}6}-2\cdot2^{1{,}6}+1)=\tfrac12(5{,}7995-6{,}0629+1)=0{,}3683$. La aproximación $0{,}48\,k^{-0{,}4}$ da $0{,}48$ y $0{,}364$: ya con $k=2$ es muy buena.

**Ejercicio 6.5** ★★☆. Arma la incrustación circulante con $n=2$ y $H=0{,}8$: la fila $c=(\gamma(0),\gamma(1),\gamma(2),\gamma(1))$ de longitud $m=4$. Calcula sus cuatro valores propios $\lambda_k=c_0+2c_1\cos(\pi k/2)+c_2\cos(\pi k)$ y comprueba que son no negativos y que suman $m\,c_0$.

**Pista.** Usa $\gamma(0)=1$, $\gamma(1)=0{,}5157$ y $\gamma(2)=0{,}3683$ del ejercicio anterior. $\cos(\pi k/2)$ vale $1,0,-1,0$ para $k=0,1,2,3$.

**Solución.** $\lambda_0=1+1{,}0314+0{,}3683=2{,}3997$; $\lambda_1=\lambda_3=1-0{,}3683=0{,}6317$; $\lambda_2=1-1{,}0314+0{,}3683=0{,}3369$. Todos son positivos y suman $2{,}3997+2\cdot0{,}6317+0{,}3369=4{,}0000=4c_0$, como debe ser porque la suma de los valores propios es la traza de $C$, que es $m\,c_0$.

**Ejercicio 6.6** ★★☆. Para Ornstein-Uhlenbeck con $h=0{,}05$, calcula la media del esquema en $t=1$, su error y compáralo con la predicción $-\tfrac12e^{-1}h$.

**Pista.** La media del esquema es $(1-h)^{1/h}$ con $1/h=20$.

**Solución.** $(0{,}95)^{20}=0{,}358486$, error $-0{,}009394$. La predicción es $-\tfrac12e^{-1}\cdot0{,}05=-0{,}009197$: coinciden al $2\,\%$ (la diferencia es de orden $h^2$).

**Ejercicio 6.7** ★★★. Para el browniano geométrico $dX=\mu X\,dt+\sigma X\,dW$ con $X_0=1$, la media exacta es $e^{\mu T}$. Demuestra que la media del esquema de Euler-Maruyama es $(1+\mu h)^{T/h}$, que el error débil es $-\tfrac12\mu^2Te^{\mu T}h+O(h^2)$, y evalúalo con $\mu=2$, $T=1$ y $h=1/64$.

**Pista.** Toma esperanzas en el esquema, $E Z=0$, y desarrolla $\ln(1+\mu h)=\mu h-\mu^2h^2/2+\cdots$.

**Solución.** En cada paso, $E X_{k+1}=E X_k(1+\mu h)+\sigma\sqrt hE(X_kZ_k)=(1+\mu h)EX_k$ porque $Z_k$ es independiente de $X_k$ y centrada. Entonces $EX_n=(1+\mu h)^{T/h}=\exp\{\tfrac Th(\mu h-\tfrac12\mu^2h^2+\cdots)\}=e^{\mu T}(1-\tfrac12\mu^2Th+O(h^2))$. El error es $-\tfrac12\mu^2Te^{\mu T}h$, con $\mu=2$, $T=1$, $h=1/64$: $-0{,}2309$; el valor exacto del esquema es $(1+1/32)^{64}-e^2=-0{,}2228$. El error relativo respecto a $e^2=7{,}389$ es del $3\,\%$, proporcional a $h$.

**Ejercicio 6.8** ★★★. Con los datos del ejemplo del trabajo que llega al centro ($\lambda=12$, $Y$ exponencial de media $1/15$ de hora, $\sigma=0{,}3$, $\mu=-1$), calcula la asimetría de $X(1)$ y explica por qué viene solo de los saltos.

**Pista.** Los cumulantes de orden 3 o más del browniano son cero; los del Poisson compuesto son $\lambda E(Y^n)$, y $E(Y^3)=6\,E(Y)^3$ para una exponencial.

**Solución.** $\kappa_3=\lambda E(Y^3)=12\cdot6/15^3=0{,}02133$ y $\operatorname{Var}=0{,}1967$, así que la asimetría es $0{,}02133/0{,}1967^{3/2}=0{,}2446$. La normal tiene todos los cumulantes de orden mayor que 2 iguales a cero, y la deriva solo mueve la media: la asimetría la ponen únicamente los saltos.

**Ejercicio 6.9** ★★☆. Programa el adelgazamiento del día del centro con `default_rng(2026)`, simula 10 000 días y estima $P(N(8,12)>50)$ y el número medio de llamadas por día. Compáralos con $0{,}3473$ y $116{,}52$.

**Pista.** Por día: `n = rng.poisson(16.1 * 12)`, tiempos `np.sort(8 + 12 * rng.random(n))`, aceptar si `rng.random(n) * 16.1 <= lam(t)`.

**Solución.** Con ese esquema se obtienen $0{,}3476$ para $P(N(8,12)>50)$ y $116{,}59$ llamadas por día, dentro del error de Monte Carlo (error estándar $0{,}0048$ en la probabilidad).

## Con la IA

### Prompt para la IA: Revisa mi adelgazamiento

```
Te voy a pasar mi función que simula un proceso de Poisson no homogéneo por adelgazamiento con una cota lambda_max. Revisa que la cota sea válida en todo el intervalo, que use dos uniformes por candidata y que la fracción aceptada coincida con m(0, T) / (lambda_max · T). Señala el primer error sin reescribir toda la función.
```

### Prompt para la IA: ¿Cholesky o FFT?

```
Te voy a describir un proceso gaussiano con su covarianza y el número de puntos que quiero simular. Dime si Cholesky basta o conviene la incrustación circulante, qué condiciones debe cumplir la covarianza para poder usarla y cómo comprobaría que los valores propios no son negativos.
```

## La idea clave

Un proceso estocástico se simula aprovechando su estructura. Si tiene incrementos independientes (Poisson, browniano, Lévy), se simulan los incrementos y los puntos de la rejilla salen exactos, sin error de discretización; el Poisson no homogéneo se simula por adelgazamiento con una cota $\lambda^*\ge\lambda$, que conserva cada llegada con probabilidad $\lambda(t)/\lambda^*$, y el puente browniano sale de restarle al browniano la recta que une los extremos. Si se conoce la covarianza, se factoriza la matriz con Cholesky, de orden $n^3$, o se usa la incrustación circulante con la FFT, de orden $n\log n$. Si el proceso es la solución de una ecuación diferencial, se discretiza con Euler-Maruyama, y el paso $h$ trae un error con orden fuerte $\tfrac12$ y débil 1. **Un proceso se simula por sus incrementos o por su estructura de covarianza; el paso del tiempo es una fuente más de error.**

## Pruébate

### Pruébate

- **¿Por qué el algoritmo por exponenciales y el de uniformes ordenadas dan el mismo proceso?**
  Respuesta: Porque en los dos la densidad de «$n$ llegadas en $s_1<\dots<s_n$» es $\lambda^ne^{-\lambda T}$.
- **¿Qué condición exige el adelgazamiento y qué pasa si no se cumple?**
  Respuesta: Que $\lambda^*\ge\lambda(t)$ en todo el intervalo; si no, las probabilidades de conservar superarían 1 y se obtiene $\min(\lambda,\lambda^*)$, que recorta los picos.
- **¿Hay error de discretización en los puntos de la rejilla de un browniano simulado?**
  Respuesta: No: sumas de normales independientes dan exactamente la ley en esos puntos; el error está entre puntos.
- **¿Cómo se pasa del browniano al puente?**
  Respuesta: Se resta la recta $t\,B(1)$ (y se suma $t\,b$ si debe terminar en $b$); la varianza queda $t(1-t)$.
- **¿Qué cuesta más, Cholesky o la incrustación circulante, y cuánto?**
  Respuesta: Cholesky, del orden de $n^3$ operaciones y $n^2$ de memoria, contra $n\log n$ y $n$ de la FFT.
- **¿Qué orden tiene Euler-Maruyama?**
  Respuesta: Fuerte $\tfrac12$ con ruido multiplicativo (1 con ruido aditivo) y débil 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se aplica Milstein cuando el ruido tiene varias componentes que no conmutan y por qué hacen falta las áreas de Lévy?
   Pista: busca «Milstein non-commutative noise Levy area».
2. ¿Qué es el cuasi-Monte Carlo y cómo se aplica a trayectorias brownianas con un puente?
   Pista: busca «Brownian bridge construction quasi-Monte Carlo Sobol».
3. ¿Qué hace la incrustación aproximada de Wood y Chan cuando algún valor propio sale negativo y qué se paga a cambio?
   Pista: busca «Wood Chan approximate circulant embedding negative eigenvalues».
4. ¿Qué es el método de Gillespie y cómo se parece al algoritmo por exponenciales?
   Pista: busca «Gillespie stochastic simulation algorithm».
5. ¿Cómo se simula un proceso de Lévy de saltos infinitos truncando los saltos pequeños y reemplazándolos por un browniano?
   Pista: busca «Asmussen Rosinski small jumps approximation Brownian».

## Para saber más

### Para saber más

- [Poisson point process](https://en.wikipedia.org/wiki/Poisson_point_process) · simulación, adelgazamiento y procesos de puntos, en inglés
- [Brownian bridge](https://en.wikipedia.org/wiki/Brownian_bridge) · el puente browniano y su relación con la prueba de Kolmogorov-Smirnov, en inglés
- [Fractional Brownian motion](https://en.wikipedia.org/wiki/Fractional_Brownian_motion) · exponente de Hurst, autosimilitud y métodos de simulación, en inglés
- [Circulant matrix](https://en.wikipedia.org/wiki/Circulant_matrix) · la matriz que se diagonaliza con la FFT, en inglés
- [Euler–Maruyama method](https://en.wikipedia.org/wiki/Euler%E2%80%93Maruyama_method) · el esquema y su convergencia, en inglés
- [Milstein method](https://en.wikipedia.org/wiki/Milstein_method) · el esquema de orden fuerte 1, en inglés
- [Lévy process](https://en.wikipedia.org/wiki/L%C3%A9vy_process) · definición, Lévy-Itô y ejemplos, en inglés
- [Jump diffusion](https://en.wikipedia.org/wiki/Jump_diffusion) · difusión con saltos de Poisson compuesto, en inglés
- [numpy.fft.fft](https://numpy.org/doc/stable/reference/generated/numpy.fft.fft.html) · la transformada rápida de Fourier de NumPy, en inglés
- [numpy.linalg.cholesky](https://numpy.org/doc/stable/reference/generated/numpy.linalg.cholesky.html) · la factorización de Cholesky de NumPy, en inglés
- [numpy.random.Generator.poisson](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.poisson.html) · el generador Poisson de NumPy, en inglés
- [fbm en PyPI](https://pypi.org/project/fbm/) · un paquete de Python que simula browniano fraccionario, en inglés
