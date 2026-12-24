---
titulo: "El muestreador de Gibbs, el recocido simulado y otros métodos"
curso: "Simulación"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El muestreador de Gibbs, el recocido simulado y otros métodos

*Para estimar la media y la varianza de la duración de las llamadas de un centro de atención no hace falta ninguna fórmula nueva si se puede sortear cada parámetro sabiendo el otro: la media dada la varianza, luego la varianza dada la media, y así sin parar. Eso es el muestreador de Gibbs, el Metropolis-Hastings que nunca rechaza; y cuando los parámetros están muy correlacionados avanza en una escalera de pasos diminutos, cuyo costo se mide. Con una temperatura que baja, el mismo mecanismo optimiza: el recocido simulado halla la ruta más corta de un técnico entre quince puntos. Dos métodos más completan el cuadro: el remuestreo por importancia, que corrige una muestra equivocada con pesos, y la aproximación de Robbins-Monro, que busca la raíz de una función observada con ruido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html), de cadenas de Markov Monte Carlo (MCMC, *Markov chain Monte Carlo*), enseñó que para muestrear de una densidad $\pi$ conocida salvo una constante basta una cadena con balance detallado respecto de $\pi$, y dio las herramientas para juzgarla: la aceptación $\alpha(x,y)$, el tamaño efectivo $n_{\text{ef}}$ y $\hat R$. Aquí se usan sin repetirlas. Primero un caso que nunca rechaza, el **muestreador de Gibbs**; luego el mismo motor con temperatura, para optimizar; después el **remuestreo por importancia** y, como temas opcionales, el algoritmo EM (*expectation-maximization*) estocástico y la aproximación de Robbins-Monro.

## El muestreador de Gibbs: las condicionales completas

> **Imagínalo así.** Un equipo de sonido tiene dos perillas, graves y agudos, y quieres el mejor ajuste conjunto. No sabes mover las dos a la vez, pero sí sabes cuál es el mejor ajuste de una cuando la otra está fija. Entonces giras una, luego la otra, luego la primera otra vez: cada giro es fácil y, repetido muchas veces, recorre el espacio de ajustes. Gibbs hace lo mismo con el azar: en cada giro sortea una coordenada sabiendo cómo están las demás.

Sea $\pi$ una densidad en $\mathbb R^d$ (o una función de probabilidad) y sea $x=(x_1,\dots,x_d)$. Se escribe $x_{-j}$ para las coordenadas distintas de la $j$-ésima. La **condicional completa** (*full conditional*) de la coordenada $j$ es la distribución de $x_j$ dadas todas las demás:

$$
\pi(x_j\mid x_{-j})=\frac{\pi(x_1,\dots,x_d)}{\int\pi(x_1,\dots,x_d)\,dx_j}\ \propto\ \pi(x_1,\dots,x_d)\ \text{ como función de }x_j.\tag{11.1}
$$

La segunda igualdad es la que se usa en la práctica: **la condicional completa es la conjunta con todo lo que no depende de $x_j$ tratado como constante**, así que se obtiene mirando la fórmula de $\pi$ y sin integrar nada.

**Definición 11.1** (el muestreador de Gibbs). El **muestreador de Gibbs** (*Gibbs sampler*) de **barrido sistemático** (*systematic scan*) parte de un $x^{(0)}$ con $\pi(x^{(0)})>0$ y, en la iteración $t+1$, actualiza las coordenadas en orden $j=1,\dots,d$, sorteando cada una de su condicional completa con los valores **más recientes** de las demás:

$$
x_j^{(t+1)}\sim\pi\bigl(x_j\mid x_1^{(t+1)},\dots,x_{j-1}^{(t+1)},x_{j+1}^{(t)},\dots,x_d^{(t)}\bigr).\tag{11.2}
$$

Una pasada por las $d$ coordenadas es una iteración. En el **barrido aleatorio** (*random scan*) se elige en cada paso una coordenada $j$ al azar y solo esa se actualiza.

*Diagrama: **El muestreador de Gibbs.** Se parte de un punto de densidad positiva. Mientras queden iteraciones, se recorren las $d$ coordenadas y cada una se reemplaza por una muestra de su condicional completa con lo último que se sabe de las demás; al terminar la pasada se guarda el punto completo. La salida es la sucesión guardada, sin el calentamiento.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-1))

El ejemplo mínimo es la normal bivariada con medias 0, varianzas 1 y correlación $\rho$, $|\rho|<1$. Su condicional completa es normal, y se obtiene al leer la densidad como función de una variable:

$$
x\mid y\sim N\bigl(\rho\,y,\ 1-\rho^2\bigr),\qquad y\mid x\sim N\bigl(\rho\,x,\ 1-\rho^2\bigr).\tag{11.3}
$$

(Es la regla general de la normal multivariante del curso de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html).) El algoritmo son dos líneas por iteración: sortear $x$ dado $y$ y sortear $y$ dado el $x$ recién obtenido. Se ve en la figura: la condicional es un **corte** de la densidad por una recta, y el camino de la cadena es una escalera de pasos horizontales y verticales.

*Diagrama: **Una condicional completa es un corte, y Gibbs es un zigzag.** Izquierda: fijada $y=1{,}2$, la densidad de $x$ sobre esa recta es una campana normal de media $0{,}9\cdot1{,}2=1{,}08$ y desviación $\sqrt{1-0{,}81}=0{,}44$; el nuevo $x$ se sortea de ella. Derecha: 14 iteraciones de Gibbs con $\rho=0{,}9$ desde la esquina inferior izquierda; cada segmento mide del orden de $0{,}44$, mucho menos que lo ancho de la nube.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-2))

> **Laboratorio interactivo: Gibbs en zigzag: muestrea una normal bivariada correlacionada y mira los pasos horizontales y verticales; sube $\rho$ y mira cómo se atasca**
>
> Con $\rho=0$ las dos coordenadas son independientes y cada paso cae en cualquier lugar de la nube. Sube $\rho$ a 0,9 y a 0,99: el paso típico sigue siendo $\sqrt{1-\rho^2}$, la nube mide 1, y la cadena tarda cientos de iteraciones en recorrerla. «Una coordenada» muestra el zigzag paso a paso; la lectura compara la autocorrelación en el retardo 1 con $\rho^2$ y el tamaño efectivo con $(1-\rho^2)/(1+\rho^2)$.
>
> La objetivo es una normal bivariada con medias 0, varianzas 1 y correlación ρ. Cada coordenada se actualiza desde su condicional completa: x dado y es N(ρy, 1 − ρ²) y y dado x es N(ρx, 1 − ρ²). Por eso el paso típico mide unos √(1 − ρ²), por muy ancha que sea la nube. La cadena arranca en (−2,6; −2,6) para que se vea el calentamiento.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-lab-1

Gibbs es el método ideal cuando las condicionales completas son distribuciones conocidas. Eso ocurre más a menudo de lo que parece en la estadística bayesiana, con las **a prioris conjugadas** (*conjugate priors*), que son las que dejan a la **a posteriori** (*posterior*) en la misma familia que la **a priori** (*prior*).

**Observación 11.2** (Las 30 llamadas). **Las 30 llamadas.** El centro de atención del curso registra la duración de 30 llamadas, que se generan con `default_rng(2026)`: la duración en minutos es lognormal, es decir que su logaritmo $y_i$ es normal con media $1{,}3$ y desviación $0{,}6$ (valores que el análisis ignora). Salen 30 duraciones con media de 4,11 minutos, $\bar y=1{,}2982$ y $S=\sum(y_i-\bar y)^2=6{,}8176$. Se quiere el a posteriori de la media $\mu$ y la varianza $\sigma^2$ de $y$.

Se toma la a priori conjugada habitual de la normal: $\mu\mid\sigma^2\sim N(\mu_0,\sigma^2/\kappa_0)$ y $\sigma^2\sim\text{GI}(a_0,b_0)$, con la gamma inversa (GI, *inverse gamma*) $\text{GI}(a,b)$ de densidad proporcional a $(\sigma^2)^{-a-1}e^{-b/\sigma^2}$. Se usan $\mu_0=1$, $\kappa_0=1$, $a_0=2$ y $b_0=1$, poco informativos.

**Proposición 11.3** (las condicionales completas de la normal con a priori conjugada). Con $y_1,\dots,y_n$ normales $N(\mu,\sigma^2)$ independientes y la a priori anterior, y con $\kappa_n=\kappa_0+n$ y $\mu_n=(\kappa_0\mu_0+n\bar y)/\kappa_n$,

$$
\mu\mid\sigma^2,y\ \sim\ N\!\Bigl(\mu_n,\ \frac{\sigma^2}{\kappa_n}\Bigr),\tag{11.4}
$$

$$
\sigma^2\mid\mu,y\ \sim\ \text{GI}\bigl(a_0+\tfrac{n+1}{2},\ b_0+\tfrac12\bigl[\textstyle\sum_i(y_i-\mu)^2+\kappa_0(\mu-\mu_0)^2\bigr]\bigr).\tag{11.5}
$$

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#sim11-condicionales-normal).** La a posteriori conjunta es proporcional a la verosimilitud (*likelihood*) por la a priori: $(\sigma^2)^{-n/2}e^{-\sum(y_i-\mu)^2/2\sigma^2}\cdot(\sigma^2)^{-1/2}e^{-\kappa_0(\mu-\mu_0)^2/2\sigma^2}\cdot(\sigma^2)^{-a_0-1}e^{-b_0/\sigma^2}$. Como función de $\mu$ (con $\sigma^2$ fija) el exponente es $-\frac1{2\sigma^2}\bigl[\sum(y_i-\mu)^2+\kappa_0(\mu-\mu_0)^2\bigr]$, un polinomio de segundo grado en $\mu$ con coeficiente de $\mu^2$ igual a $\kappa_n$; al completar el cuadrado queda $-\frac{\kappa_n}{2\sigma^2}(\mu-\mu_n)^2$ más términos sin $\mu$. Eso es la densidad $N(\mu_n,\sigma^2/\kappa_n)$. Como función de $\sigma^2$ (con $\mu$ fija) las potencias suman $(\sigma^2)^{-n/2-1/2-a_0-1}=(\sigma^2)^{-(a_0+(n+1)/2)-1}$ y el exponente es $-\frac1{\sigma^2}\bigl\{b_0+\frac12[\sum(y_i-\mu)^2+\kappa_0(\mu-\mu_0)^2]\bigr\}$: la densidad de la gamma inversa del enunciado. $\blacksquare$

∎

La práctica las programa. Para este modelo se conoce además la respuesta exacta (la media marginal es una $t$ y la varianza marginal una gamma inversa con $a_n=a_0+n/2$ y $b_n=b_0+\tfrac12\bigl[S+\kappa_0n(\bar y-\mu_0)^2/\kappa_n\bigr]$), de modo que sirve para verificar que el método es correcto.

**Rao-Blackwell.** Promediar los $\sigma^2_t$ desperdicia información: la condicional completa ya da la media de $\sigma^2$ dado $\mu_t$. El estimador de Rao-Blackwell (el condicionamiento del [cap. 9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html)) promedia esa esperanza condicional en lugar de la muestra: $\frac1n\sum_tE(\sigma^2\mid\mu_t,y)$, con $E(\sigma^2\mid\mu,y)=\dfrac{b_0+\frac12[\sum_i(y_i-\mu)^2+\kappa_0(\mu-\mu_0)^2]}{a_0+(n-1)/2}$. Tiene la misma media y menor varianza (para dos bloques, Liu, Wong y Kong, 1994). Con 400 corridas de 2 000 iteraciones y semilla 2026 los dos promedios dan $0{,}2782$, pero la desviación entre corridas baja de $0{,}00170$ a $0{,}00027$: 39 veces menos varianza. Con $\mu$ el truco es trivial, porque $E(\mu\mid\sigma^2,y)=\mu_n$ no depende de $\sigma^2$.

Una condición que no se ve en las fórmulas: Gibbs solo recorre todo el soporte si este es «de una pieza» por coordenadas. Sea $\pi$ la uniforme sobre $[0,1]^2\cup[2,3]^2$. Desde $(0{,}5;0{,}5)$ la condicional de $x$ dado $y=0{,}5$ es uniforme en $[0,1]$, y la de $y$ dado $x$ también: la cadena **nunca** llega al otro cuadrado, que tiene la mitad de la masa. No es irreducible (ejercicio 3). El teorema de Hammersley y Clifford (sin demostrar) dice que, si $\pi>0$ en un producto de conjuntos, las condicionales completas la determinan.

## Gibbs como caso de Metropolis-Hastings con aceptación 1

Se podría pensar que Gibbs es un método aparte. No lo es: es el Metropolis-Hastings del [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html) con una propuesta tan buena que nunca se rechaza. Esa mirada tiene dos usos: **demuestra** que $\pi$ es estacionaria sin repetir el trabajo, y **justifica** mezclar los dos métodos en un mismo algoritmo (sección siguiente).

Para cada $j$ sea $P_j$ el núcleo que actualiza solo la coordenada $j$ desde su condicional completa. Es el núcleo de Metropolis-Hastings con propuesta $q_j(x,x')=\pi(x'_j\mid x_{-j})$ para $x'=(x'_j,x_{-j})$ (se cambia $x_j$ y las demás se quedan donde están).

**Teorema 11.4** (Gibbs es Metropolis-Hastings con aceptación 1). La propuesta $q_j$ tiene probabilidad de aceptación $\alpha_j(x,x')=1$ para todo $x$ y todo $x'$ que difiera de $x$ solo en la coordenada $j$. En consecuencia, $P_j$ cumple el balance detallado respecto de $\pi$,

$$
\pi(x)\,P_j(x,x')=\pi(x')\,P_j(x',x),\tag{11.6}
$$

y $\pi$ es estacionaria para $P_j$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#sim11-gibbs-mh).** Escribe $\pi(x)=\pi(x_j\mid x_{-j})\,\pi(x_{-j})$, donde $\pi(x_{-j})$ es la marginal de las otras coordenadas. Con $x=(x_j,x_{-j})$ y $x'=(x'_j,x_{-j})$, que comparten $x_{-j}$, el cociente de Hastings es

$$
\frac{\pi(x')\,q_j(x',x)}{\pi(x)\,q_j(x,x')}
=\frac{\pi(x'_j\mid x_{-j})\,\pi(x_{-j})\cdot\pi(x_j\mid x_{-j})}{\pi(x_j\mid x_{-j})\,\pi(x_{-j})\cdot\pi(x'_j\mid x_{-j})}=1,
$$

porque los cuatro factores se cancelan por pares. Luego $\alpha_j=\min\{1,1\}=1$ y el núcleo es $P_j(x,x')=q_j(x,x')=\pi(x'_j\mid x_{-j})$ para esos $x'$. El balance detallado de [(11.6)](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#eq:sim11-bd) es entonces la identidad $\pi(x_j\mid x_{-j})\pi(x_{-j})\,\pi(x'_j\mid x_{-j})=\pi(x'_j\mid x_{-j})\pi(x_{-j})\,\pi(x_j\mid x_{-j})$, que es cierta (los dos lados son el mismo producto). Integrando ambos lados de [(11.6)](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#eq:sim11-bd) sobre $x$ se obtiene $\int\pi(x)P_j(x,x')\,dx=\pi(x')$: $\pi$ es estacionaria para $P_j$. $\blacksquare$

∎

*Diagrama: **El cálculo de $\alpha$ en un paso de Gibbs.** Del estado $x$ se propone un valor nuevo de $x_j$ desde su condicional completa. Al escribir $\pi$ como condicional por marginal, el cociente de Hastings tiene los mismos cuatro factores arriba y abajo y vale 1: no hay nada que aceptar o rechazar. El costo se paga antes, al tener que saber sortear la condicional.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-3))

> **Laboratorio interactivo: Gibbs es Metropolis: mira cada paso de Gibbs como una propuesta desde la condicional completa y su probabilidad de aceptación, siempre 1**
>
> Cada paso calcula de verdad $\alpha=\min\{1,\pi(x')q(x',x)/(\pi(x)q(x,x'))\}$ con la densidad sin normalizar. Con la propuesta «la condicional completa» el $\alpha$ de la tabla es 1,0000 en todas las filas y todo se acepta. Cambia a «paso aleatorio»: ahora $\alpha$ varía, hay rechazos y, con $s$ chico, la cadena avanza poco aunque casi todo se acepte. Compara en el plano la curva verde (el corte de la objetivo) con la azul (la propuesta): son la misma solo en Gibbs.
>
> Cada paso es un paso de Metropolis-Hastings sobre una coordenada, con la probabilidad de aceptación calculada de verdad: α = min{1, π(x′)q(x′, x) / (π(x)q(x, x′))}, con π sin normalizar. Con la propuesta de Gibbs, q es la condicional completa y el cociente da 1 en cada paso (salvo el redondeo de la última cifra). Con el paso aleatorio, α cambia y se rechazan propuestas. Las alturas de las curvas sobre la recta se dibujan con el mismo máximo para comparar sus anchos.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-lab-3

El teorema habla de una coordenada. El algoritmo completo es una **composición** de esos núcleos.

**Corolario 11.5** (el Gibbs sistemático deja invariante a la objetivo). El núcleo del barrido sistemático, $P=P_1P_2\cdots P_d$ (primero $P_1$, luego $P_2$, y así), cumple $\pi P=\pi$. El núcleo del barrido aleatorio, $\tfrac1d\sum_jP_j$, cumple además el balance detallado y es reversible.

**Demostración · [Corolario 11.5](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#sim11-barrido-invariante).** Por el teorema, $\pi P_j=\pi$ para cada $j$. Entonces $\pi P_1P_2\cdots P_d=(\pi P_1)P_2\cdots P_d=\pi P_2\cdots P_d=\dots=\pi$. Para el barrido aleatorio, el balance detallado es lineal en el núcleo: si cada $P_j$ cumple $\pi(x)P_j(x,x')=\pi(x')P_j(x',x)$, el promedio $\frac1d\sum_jP_j$ también. $\blacksquare$

∎

Dos cosas que el corolario **no** dice. El barrido sistemático **no** suele ser reversible aunque cada $P_j$ lo sea (ejercicio 4); no importa, basta la estacionariedad. Y la invariancia no es convergencia: hace falta además que la cadena sea irreducible y aperiódica, lo que se cumple (resultado clásico, que se enuncia sin demostrar) si $\pi$ cumple la **condición de positividad** (*positivity condition*): si cada marginal $\pi(x_j)>0$ en un conjunto $A_j$, entonces $\pi>0$ en $A_1\times\cdots\times A_d$. El contraejemplo de los dos cuadrados la viola.

## Gibbs frente a Metropolis-Hastings: cuándo conviene cada uno

Gibbs no rechaza, pero eso no lo hace rápido. Lo que cuenta es el **tamaño efectivo** $n_{\text{ef}}=n/(1+2\sum_{k\ge1}\rho_k)$ del [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html), y la normal bivariada permite calcularlo exacto.

**Proposición 11.6** (el Gibbs de la normal bivariada es un AR(1)). En el Gibbs de la normal bivariada de correlación $\rho$, la sucesión de las coordenadas $x$ es una cadena autorregresiva: $x_{t+1}\mid x_t\sim N(\rho^2x_t,\ 1-\rho^4)$. Su autocorrelación en el retardo $k$ es $\rho^{2k}$ y el tamaño efectivo asintótico es

$$
\frac{n_{\text{ef}}}{n}=\frac{1-\rho^2}{1+\rho^2}.\tag{11.7}
$$

**Demostración · [Proposición 11.6](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#sim11-ar1).** Con $s=\sqrt{1-\rho^2}$ y $Z_1,Z_2$ normales estándar independientes, $y_t=\rho x_t+sZ_2$ y $x_{t+1}=\rho y_t+sZ_1=\rho^2x_t+\rho sZ_2+sZ_1$. Esa es una combinación lineal de normales independientes: normal con media $\rho^2x_t$ y varianza $\rho^2s^2+s^2=s^2(1+\rho^2)=(1-\rho^2)(1+\rho^2)=1-\rho^4$. Es un AR(1) con coeficiente $\phi=\rho^2$ cuya varianza estacionaria es 1 (la de $N(0,1)$), así que $\rho_k=\phi^k=\rho^{2k}$. Entonces $1+2\sum_{k\ge1}\rho_k=1+\frac{2\phi}{1-\phi}=\frac{1+\phi}{1-\phi}$ y $n_{\text{ef}}/n=(1-\phi)/(1+\phi)=(1-\rho^2)/(1+\rho^2)$. $\blacksquare$

∎

*Diagrama: **El precio de la correlación.** Izquierda: tamaño efectivo sobre $n$ del Gibbs bivariado según $\rho$ (curva teórica y puntos simulados): con $\rho=0$, $0{,}5$, $0{,}9$ y $0{,}99$ la teoría da 1; 0,6; 0,105 y 0,010, y la simulación con semilla 2026, 1; 0,61; 0,11 y 0,009. Derecha: la autocorrelación $\rho^{2k}$, que con $\rho=0{,}99$ sigue por encima de 0,5 durante unos 34 retardos.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-4))

Con $\rho=0{,}9$, 1 000 muestras efectivas cuestan unas 9 500 iteraciones; con $\rho=0{,}99$, unas 100 000. La razón es la geometría del zigzag: la condicional mide $\sqrt{1-\rho^2}$ (0,44 y 0,14) y la nube mide 1, de modo que cruzarla toma del orden de $1/(1-\rho^2)$ pasos. Gibbs se mueve **solo a lo largo de los ejes**, y si la nube es una raya oblicua y fina, los ejes son la peor dirección. Metropolis con propuesta redonda sufre lo mismo, pero se arregla dando forma a la propuesta (cap. 10); a Gibbs, con la parametrización o con bloques.

**Observación 11.7** (Las llamadas que abandonan). **Las llamadas que abandonan.** En la regresión logística de las 60 llamadas del cap. 10, con a priori $N(0,10^2)$ para $\beta_0$ y $\beta_1$, las condicionales completas **no** son distribuciones conocidas: Gibbs puro no se puede. Se usa **Metropolis dentro de Gibbs** (*Metropolis-within-Gibbs*): cada coordenada se actualiza con un paso de Metropolis de paseo aleatorio (desviación $0{,}9$ para $\beta_0$ y $0{,}1$ para $\beta_1$). Con 40 000 iteraciones (2 000 de calentamiento) y semilla 2026 se acepta el 48 % en cada coordenada y salen $E(\beta_0)=-5{,}06$ (desviación $1{,}24$), $E(\beta_1)=0{,}515$ ($0{,}134$) y correlación $-0{,}94$; el tamaño efectivo es de unas 500 muestras de 38 000, por la raya fina de este capítulo. Una rejilla amplia (de $-20$ a 5 en $\beta_0$, hasta 1,5 en $\beta_1$) da la referencia $-5{,}140$ (sd $1{,}299$), $0{,}524$ (sd $0{,}140$) y $-0{,}942$.

Con esto se puede ordenar la decisión.

| Situación | Conviene |
|---|---|
| Todas las condicionales completas son conocidas y de fácil sorteo (conjugadas) | Gibbs |
| Alguna condicional es conocida y otras no | Metropolis dentro de Gibbs: Gibbs donde se pueda, un paso de Metropolis en el resto |
| Coordenadas muy correlacionadas | Agrupar en **bloques** (sortear $(x_1,x_2)$ juntas desde su condicional conjunta), reparametrizar o usar una propuesta de Metropolis que siga la forma de la nube |
| Densidad con modos separados | Ninguno solo: los dos se quedan en un modo; hay que combinar con temperaturas o con saltos entre modos |

El bloque es la herramienta más eficaz: si $x_1,x_2$ se sortean **juntas** desde $\pi(x_1,x_2\mid x_3,\dots)$, la correlación entre ellas deja de importar. Una variante es el Gibbs **colapsado** (*collapsed Gibbs*): integrar analíticamente una variable y no sortearla, que casi siempre baja la autocorrelación.

> **En la práctica.** **Dónde vive Gibbs hoy.** BUGS (*Bayesian inference Using Gibbs Sampling*) y JAGS («Just Another Gibbs Sampler») popularizaron el método con modelos jerárquicos; JAGS sigue vivo. PyMC y Stan usan sobre todo métodos con gradiente (NUTS, *No-U-Turn Sampler*), aunque PyMC conserva pasos de Gibbs y de Metropolis para variables discretas. El Gibbs colapsado es el motor clásico de los modelos de tópicos de texto (LDA, *latent Dirichlet allocation*), y el primero de la historia restauró imágenes con el modelo de Ising (Geman y Geman, 1984), de donde sale el nombre: la distribución de Gibbs de la física estadística.

### Práctica (en la terminal): Un Gibbs para la media y la varianza de una normal, y qué le pasa con la correlación

Vas a programar el Gibbs de las 30 llamadas con a prioris conjugadas, comparar sus marginales con las exactas y medir el tamaño efectivo del Gibbs bivariado con $\rho=0$, $0{,}9$ y $0{,}99$. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Si no instalaste ArviZ en el cap. 10, instálalo en el entorno:

```
pip install arviz
```

2. Guarda este programa como `gibbs_normal.py`.

```
"""Gibbs para la media y la varianza de la log-duración de 30 llamadas, con a prioris conjugadas, contra las marginales exactas;
y el Gibbs de una normal bivariada con correlación rho = 0, 0,9 y 0,99 para ver caer el tamaño efectivo.
Uso: python gibbs_normal.py   (en la carpeta simulacion, con el entorno activado; necesita arviz: pip install arviz)
"""
import arviz as az
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

# 1. Los datos: 30 llamadas del centro de atención (ficticias). La duración en minutos es lognormal:
#    la log-duración es normal con media 1,3 y desviación 0,6 (valores que el análisis no conoce).
rng = np.random.default_rng(2026)
dur = np.round(np.exp(rng.normal(1.3, 0.6, 30)), 2)
y = np.log(dur)
n, ybar, S = y.size, y.mean(), ((y - y.mean()) ** 2).sum()
print(f"n = {n}, duración media = {dur.mean():.2f} min, media de log y = {ybar:.4f}, S = {S:.4f}")

# 2. A priori conjugada: mu | s2 ~ N(mu0, s2/k0) y s2 ~ GammaInversa(a0, b0)
mu0, k0, a0, b0 = 1.0, 1.0, 2.0, 1.0
kn = k0 + n
mun = (k0 * mu0 + n * ybar) / kn
an = a0 + n / 2
bn = b0 + 0.5 * (S + k0 * n * (ybar - mu0) ** 2 / kn)
# marginales exactas: s2 | y ~ GammaInversa(an, bn) y mu | y ~ t de 2an grados, centro mun, escala sqrt(bn / (an kn))
exacta_s2 = stats.invgamma(an, scale=bn)
exacta_mu = stats.t(2 * an, loc=mun, scale=np.sqrt(bn / (an * kn)))
print(f"exacta: E(mu) = {exacta_mu.mean():.4f}, sd(mu) = {exacta_mu.std():.4f}, "
      f"E(s2) = {exacta_s2.mean():.4f}, sd(s2) = {exacta_s2.std():.4f}")

# 3. El Gibbs: dos condicionales completas, una normal y una gamma inversa
def gibbs(n_iter, rng, s2_ini=1.0):
    mu_s, s2_s = np.empty(n_iter), np.empty(n_iter)
    s2 = s2_ini
    for t in range(n_iter):
        mu = rng.normal(mun, np.sqrt(s2 / kn))                          # mu | s2, y
        resto = b0 + 0.5 * (((y - mu) ** 2).sum() + k0 * (mu - mu0) ** 2)
        s2 = 1 / rng.gamma(a0 + (n + 1) / 2, 1 / resto)                 # s2 | mu, y
        mu_s[t], s2_s[t] = mu, s2
    return mu_s, s2_s

rng = np.random.default_rng(2026)
quemado = 500
cadenas = [gibbs(5000 + quemado, rng, s2_ini=s) for s in (0.1, 1.0, 5.0, 20.0)]
mu_c = np.array([c[0][quemado:] for c in cadenas])
s2_c = np.array([c[1][quemado:] for c in cadenas])
for nombre, c, ex in (("mu", mu_c, exacta_mu), ("s2", s2_c, exacta_s2)):
    print(f"Gibbs  {nombre}: media {c.mean():.4f}, sd {c.std():.4f}, tamaño efectivo {float(az.ess(c)):.0f} de {c.size} "
          f"| exacta: media {ex.mean():.4f}, sd {ex.std():.4f}")
print(f"correlación entre mu y s2 en la muestra: {np.corrcoef(mu_c.ravel(), s2_c.ravel())[0, 1]:.3f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 3.5))
for eje, c, ex, nom in ((ejes[0], mu_c, exacta_mu, "mu"), (ejes[1], s2_c, exacta_s2, "sigma²")):
    eje.hist(c.ravel(), bins=60, density=True, alpha=0.6, label="Gibbs")
    g = np.linspace(c.min(), c.max(), 300)
    eje.plot(g, ex.pdf(g), "k--", label="exacta")
    eje.set_xlabel(nom)
ejes[0].legend()
plt.tight_layout()
plt.savefig("gibbs_normal.png", dpi=120)
plt.show()

# 4. Con correlación alta, el Gibbs de una normal bivariada avanza a pasos cortos
def gibbs_biv(rho, n_iter, rng):
    x = yy = 0.0
    s = np.sqrt(1 - rho**2)
    out = np.empty((n_iter, 2))
    for t in range(n_iter):
        x = rho * yy + s * rng.normal()      # x | y ~ N(rho y, 1 - rho²)
        yy = rho * x + s * rng.normal()      # y | x ~ N(rho x, 1 - rho²)
        out[t] = x, yy
    return out

rng = np.random.default_rng(2026)
print("rho   n_ef de x (de 4×5000)   n_ef/n   teoría (1-rho²)/(1+rho²)")
for rho in (0.0, 0.9, 0.99):
    c = np.array([gibbs_biv(rho, 5000, rng)[:, 0] for _ in range(4)])
    e = float(az.ess(c))
    print(f"{rho:4}  {e:12.0f}  {e / c.size:14.4f}  {(1 - rho**2) / (1 + rho**2):10.4f}")
```

3. Ejecútalo:

```
python gibbs_normal.py
```

**Qué observar:** con semilla 2026 y ArviZ 1.4, $\bar y=1{,}2982$ y $S=6{,}8176$. La exacta da $E(\mu)=1{,}2886$ (desviación $0{,}0947$) y $E(\sigma^2)=0{,}2782$ ($0{,}0718$); el Gibbs de 4 cadenas de 5 000 iteraciones (500 de calentamiento, arrancando en $\sigma^2=0{,}1$; $1$; $5$ y $20$) da $1{,}2891$ ($0{,}0942$) y $0{,}2785$ ($0{,}0723$): coincide hasta la tercera cifra aunque las cadenas arrancaron lejos. El tamaño efectivo es de 20 391 para $\mu$ y 18 925 para $\sigma^2$, de 20 000 (la correlación entre los dos es 0,004). En la normal bivariada, el tamaño efectivo de $x$ con 20 000 iteraciones es 20 078 con $\rho=0$, 2 229 con $\rho=0{,}9$ (0,111; la teoría da 0,105) y 227 con $\rho=0{,}99$ (0,011; teoría 0,010): con correlación alta la cadena avanza a pasos cortos y el tamaño efectivo cae casi como $1/(1-\rho^2)$.

## Recocido simulado: MCMC con temperatura para optimizar

> **Imagínalo así.** Un herrero calienta el acero al rojo y lo enfría despacio. A alta temperatura los átomos se mueven mucho, incluso hacia configuraciones peores; al enfriar despacio se acomodan en una estructura de mínima energía. Si lo enfría de golpe, queda atrapado en una estructura desordenada (un mínimo local, el temple). **Recocer** (*annealing*) es enfriar despacio.

El Metropolis-Hastings del cap. 10 muestrea de $\pi$; el recocido lo usa para **minimizar** una función $f$ (la «energía») sobre un conjunto $\mathcal X$. La idea es muestrear de

$$
\pi_T(x)=\frac{e^{-f(x)/T}}{Z_T},\qquad Z_T=\sum_{x\in\mathcal X}e^{-f(x)/T},\quad T>0,\tag{11.8}
$$

la **distribución de Boltzmann** (*Boltzmann distribution*) a temperatura $T$, y bajar $T$ poco a poco. Con $T$ grande, $\pi_T$ es casi pareja y la cadena explora todo; con $T$ chica, $\pi_T$ carga sus probabilidades en los valles profundos. El algoritmo es Metropolis para $\pi_T$ con propuesta simétrica: si el vecino $y$ mejora ($\Delta=f(y)-f(x)\le0$) se acepta siempre y si empeora se acepta con probabilidad $e^{-\Delta/T}$, la del cap. 10 aplicada a $\pi_T$. La constante $Z_T$ no se necesita.

*Diagrama: **Recocido simulado.** Se propone un vecino, se calcula $\Delta=f(y)-f(x)$ y se acepta si mejora o, si no, con probabilidad $e^{-\Delta/T}$ (comparando con una uniforme). Después se actualiza el mejor estado visto y se enfría, $T\leftarrow\alpha T$. Al agotar las iteraciones se entrega el mejor estado.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-5))

*Diagrama: **Qué hace la temperatura.** Izquierda: la probabilidad $e^{-\Delta/T}$ de aceptar un empeoramiento $\Delta$; con $\Delta=2$, es 0,51 con $T=3$, 0,14 con $T=1$ y 0,001 con $T=0{,}3$. Derecha: $\pi_T$ sobre nueve estados con un mínimo local (el cuarto) y uno global (el séptimo): con $T=3$ es casi pareja; con $T=0{,}25$ el mínimo global se lleva 0,96 de la probabilidad.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-6))

La razón matemática de que baje $f$ es que $\pi_T$ se concentra en los mínimos al enfriar.

**Teorema 11.8** (la distribución de Boltzmann se concentra en los mínimos). Sea $\mathcal X$ finito, $m=\min_{\mathcal X}f$, $M=\{x:f(x)=m\}$ el conjunto de mínimos globales y $\delta=\min_{x\notin M}f(x)-m>0$ la brecha (si $M\ne\mathcal X$). Entonces, para $T\to0$,

$$
\pi_T(x)\longrightarrow\begin{cases}1/|M|&x\in M\\0&x\notin M,\end{cases}\qquad\text{y}\qquad \pi_T(\mathcal X\setminus M)\le\frac{|\mathcal X|}{|M|}\,e^{-\delta/T}.\tag{11.9}
$$

**Demostración · [Teorema 11.8](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#sim11-recocido).** Dividiendo numerador y denominador de $\pi_T$ por $e^{-m/T}$,

$$
\pi_T(x)=\frac{e^{-(f(x)-m)/T}}{|M|+\sum_{y\notin M}e^{-(f(y)-m)/T}}.
$$

Si $x\in M$, el numerador es 1; si $x\notin M$, es $e^{-(f(x)-m)/T}\le e^{-\delta/T}\to0$. En el denominador, cada sumando con $y\notin M$ tiene exponente $\le-\delta/T$, así que tiende a 0, y como la suma es finita, el denominador tiende a $|M|$. De ahí los límites. Para la cota, $\pi_T(\mathcal X\setminus M)=\dfrac{\sum_{y\notin M}e^{-(f(y)-m)/T}}{|M|+\sum_{y\notin M}e^{-(f(y)-m)/T}}\le\dfrac{|\mathcal X\setminus M|\,e^{-\delta/T}}{|M|}\le\dfrac{|\mathcal X|}{|M|}e^{-\delta/T}$. $\blacksquare$

∎

El teorema dice qué se busca, no cómo llegar sin atascarse: con $T$ chica la cadena casi no atraviesa una barrera de altura $h$ (lo hace con probabilidad del orden de $e^{-h/T}$). La solución es el **calendario de enfriamiento** (*cooling schedule*): empezar caliente y bajar. El **geométrico**, $T_k=T_0\alpha^k$ con $\alpha$ cercano a 1, es el de la práctica, sin garantía. El **logarítmico**, $T_k=c/\ln(k+2)$, sí la tiene: un teorema de Hajek (1988), que se enuncia sin demostrar, dice que si $c$ es al menos la altura de la barrera más profunda entre un mínimo local y el global, la cadena converge en probabilidad al conjunto de mínimos globales. Pero baja tan lento que no sirve como receta: llegar a $T=0{,}05$ con $c=1$ pide más de 480 millones de iteraciones.

**Observación 11.9** (La ruta del técnico). **La ruta del técnico.** Un técnico del operador debe visitar 15 puntos y volver al primero. Los puntos son ficticios: se generan con `default_rng(2026)`, `round(10 * random((15, 2)), 1)` (kilómetros en un cuadrado de $10\times10$). Una ruta al azar (la permutación que sigue de la misma semilla) mide $67{,}47$ km. El óptimo exacto, calculado por programación dinámica (*dynamic programming*; Held-Karp, que con 15 puntos es instantáneo), es de $32{,}02$ km. Una **ruta** es una permutación de los puntos; el vecino se obtiene **invirtiendo un tramo** (movimiento 2-opt: se eligen dos posiciones y se da vuelta lo que hay entre ellas), y la energía $f$ es la longitud de la ruta cerrada.

Con $T_0=3$, $\alpha=0{,}999$ y 6 000 iteraciones ($T$ final de $0{,}007$), el recocido con semilla 2026 llega a **32,02 km**, el óptimo, y con las semillas 1 y 2 también; se acepta alrededor del 11 % de las propuestas. Con $T_0=0{,}05$ (casi en frío) termina en 35,08, 32,02 y 34,06 km según la semilla: casi no acepta empeoramientos y se queda en óptimos locales. Con $T_0=3$ y $\alpha=0{,}99$ (enfriar rápido) termina en 34,06, 34,06 y 32,02: el calendario no mejora a $f$, solo da tiempo para escapar.

*Diagrama: **La ruta del técnico en tres momentos.** Los mismos 15 puntos con una ruta al azar (67,47 km, llena de cruces), con el recocido casi en frío ($T_0=0{,}05$, 35,08 km, un óptimo local) y con $T_0=3$ (32,02 km, sin cruces, el óptimo exacto).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-7))

> **Laboratorio interactivo: El viajero y el recocido: mueve la temperatura inicial y el enfriamiento y mira la ruta mejorar o quedarse en un óptimo local**
>
> Con $T_0=3$, $\alpha=0{,}999$ y 6 000 iteraciones el recocido da el óptimo con la semilla inicial. Baja $T_0$ a 0,05, o $\alpha$ a 0,99, y mira cómo termina en una ruta más larga que el óptimo de 32,02 km (con una línea verde de referencia). Sube las iteraciones a 30 000 para ver cuánto compensa enfriar más despacio. «Otra semilla» no cambia los puntos, solo las inversiones que se prueban.
>
> Quince puntos ficticios (generados con semilla 2026 en un cuadrado de 10 × 10 km) y una ruta cerrada que los visita todos; la energía es su longitud. El vecino se propone invirtiendo un tramo de la ruta (movimiento 2-opt) y se acepta con probabilidad min{1, e^−Δ/T}. El óptimo exacto, 32,02 km, se calculó con programación dinámica (Held-Karp). La ruta inicial, al azar, mide 67,47 km. La semilla cambia las inversiones que se prueban, no los puntos.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-lab-2

El recocido como **heurística de optimización** (otras metaheurísticas, comparaciones con búsqueda tabú y algoritmos genéticos, soluciones exactas de rutas) es tema de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html). Aquí importa lo que lo une con el resto del capítulo: es un MCMC que cambia de objetivo mientras corre. SciPy trae una variante, `scipy.optimize.dual_annealing`.

## El algoritmo de muestreo y remuestreo por importancia (SIR)

> **Imagínalo así.** Quieres elegir al azar a un cliente típico de un operador, pero solo tienes la lista de los que llamaron al centro de atención, que sobrerrepresenta a los que más llaman. Para corregirlo, le asignas a cada uno un peso inverso a cuánto está sobrerrepresentado: los que llaman mucho pesan poco y los que casi nunca llaman pesan mucho. Luego sorteas con esos pesos. Eso es el **remuestreo por importancia**.

Se quiere una muestra de $\pi$ (conocida salvo constante) pero solo se sabe sortear de otra densidad $g$, la **propuesta**, tal que $g>0$ donde $\pi>0$. El algoritmo **SIR** (*sampling importance resampling*), que parte del [muestreo por importancia del cap. 9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html), tiene tres pasos: **generar** $x_1,\dots,x_N\sim g$; **pesar**, $w_i=\pi(x_i)/g(x_i)$ y normalizar, $p_i=w_i/\sum_jw_j$ (la constante desconocida de $\pi$ se cancela en el cociente); y **remuestrear** $m$ veces con reemplazo, eligiendo cada $x_i$ con probabilidad $p_i$.

*Diagrama: **El SIR.** Se generan $N$ puntos de una propuesta fácil, cada uno recibe el peso $\pi/g$, los pesos se normalizan y se remuestrea con reemplazo en proporción a ellos. Un punto de peso grande se repite; uno de peso casi nulo desaparece.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-8))

**Proposición 11.10** (el SIR converge a la objetivo). Si $\pi$ y $g$ son densidades con $\pi\ll g$ y $X^*$ es un punto remuestreado, entonces para todo $x$, cuando $N\to\infty$,

$$
P(X^*\le x\mid x_1,\dots,x_N)=\frac{\sum_iw_i\,\mathbf 1\{x_i\le x\}}{\sum_iw_i}\ \longrightarrow\ \int_{-\infty}^{x}\pi(t)\,dt\tag{11.10}
$$

con probabilidad 1.

**Demostración · [Proposición 11.10](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#sim11-sir).** La igualdad es la definición del remuestreo: dada la lista, $X^*=x_i$ con probabilidad $w_i/\sum_jw_j$. Con $\pi$ normalizada, $E_g[\pi(X)/g(X)]=\int\pi=1$ y $E_g[\tfrac{\pi(X)}{g(X)}\mathbf 1\{X\le x\}]=\int_{-\infty}^x\pi$. Por la ley fuerte de los grandes números, el numerador y el denominador divididos por $N$ convergen casi seguramente a $\int_{-\infty}^x\pi$ y a 1. El cociente converge al cociente de los límites. Si $\pi$ solo se conoce salvo una constante $c$, ambos límites se multiplican por $c$ y el cociente no cambia. $\blacksquare$

∎

Dos advertencias. La convergencia es en $N$: con $N$ finito la remuestra **no** es una muestra exacta de $\pi$, y tiene valores repetidos (si $m$ se acerca a $N$, muchos). Y la rapidez depende de que $g$ cubra bien a $\pi$. El número que lo mide es el **tamaño efectivo de los pesos** (*effective sample size* de los pesos), $N_{\text{ef}}=1/\sum_ip_i^2$: vale $N$ si todos los pesos son iguales y vale 1 si un solo punto carga todo el peso. Para la mezcla $0{,}5\,N(-3,1)+0{,}5\,N(3,1)$ del cap. 10 y $N=10\,000$ puntos con la semilla 2026:

| Propuesta $N(0,\sigma_g^2)$ | $\sigma_g=1$ | $\sigma_g=2$ | $\sigma_g=4$ | $\sigma_g=8$ |
|---|---|---|---|---|
| Tamaño efectivo de los pesos | 56,3 | 3 735,0 | 5 248,4 | 3 189,8 |

Con $\sigma_g=1$ la propuesta casi no visita los modos en $\pm3$ y los pesos se degeneran: de 10 000 puntos, unos 56 valen algo. Con $\sigma_g=8$ se desperdicia el 70 % de los puntos. Con $\sigma_g=4$, que es lo bastante ancha para cubrir los dos modos, el tamaño efectivo es de 5 248 (el 52 %). Remuestreando $m=1\,000$ puntos con esa propuesta salen 913 valores distintos, con media 0,196 (exacta 0) y desviación 3,153 (exacta $\sqrt{10}=3{,}162$).

```
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
N, m = 10_000, 1_000
pi = lambda x: 0.5 * stats.norm.pdf(x, -3, 1) + 0.5 * stats.norm.pdf(x, 3, 1)
x = rng.normal(0, 4, N)                         # 1. generar desde la propuesta
w = pi(x) / stats.norm.pdf(x, 0, 4)             # 2. pesar
p = w / w.sum()                                  # 3. normalizar
print("tamaño efectivo de los pesos:", 1 / (p**2).sum())
x_remuestra = x[rng.choice(N, m, p=p)]           # 4. remuestrear con reemplazo
```

*Diagrama: **Los pesos hacen el trabajo.** Izquierda: 60 puntos de la propuesta $N(0,4^2)$ sobre el eje, cada uno con un círculo de área proporcional a su peso: pesan los de las zonas de los dos modos, no los de las colas. Derecha: tras remuestrear 60 puntos, los de mayor peso aparecen apilados (repetidos) y varios de los originales desaparecen.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-9))

> **Laboratorio interactivo: SIR: genera desde una propuesta, mira los pesos de importancia como tamaños de punto y el remuestreo quedarse con los más pesados**
>
> Mueve el centro y la desviación de la propuesta: cuando cubre los dos modos del objetivo, los círculos son parejos y la remuestra copia a $\pi$; cuando se corre a un lado o se angosta, unos pocos círculos gigantes cargan el peso y la lectura avisa que se degeneró. Sube $N$ y $m$ para ver la remuestra acercarse al objetivo.
>
> La objetivo es la mezcla 0,5 N(−3, 1) + 0,5 N(3, 1) del capítulo 10; se evalúa solo salvo constante, porque los pesos se normalizan. Cada punto generado de la propuesta g recibe el peso w ∝ π(x)/g(x); el remuestreo toma m puntos con reemplazo con probabilidad proporcional a su peso, así que los pesados se repiten y los livianos desaparecen. De los N círculos solo se dibujan los primeros 500.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-lab-4

El SIR es la semilla de los **filtros de partículas** (*particle filters*): en problemas que evolucionan en el tiempo se genera, se pesa y se remuestrea una y otra vez para seguir un estado oculto. En estadística bayesiana, si la propuesta es la a priori, el peso de cada punto es su verosimilitud.

## Temas opcionales: EM y EM estocástico, y la optimización estocástica de Robbins-Monro

Dos métodos más, a modo de mapa.

**EM.** Para maximizar la verosimilitud $L(\theta;x)$ cuando faltan datos $z$ (variables latentes, *latent variables*), el algoritmo **EM** alterna el **paso E**, que calcula $Q(\theta\mid\theta_t)=E[\log p(x,z\mid\theta)\mid x,\theta_t]$, y el **paso M**, $\theta_{t+1}=\arg\max_\theta Q(\theta\mid\theta_t)$. La verosimilitud nunca baja entre iteraciones (Dempster, Laird y Rubin, 1977; se enuncia sin demostrar). Si la esperanza del paso E no se puede calcular, el **EM estocástico** (*stochastic EM*) sortea los datos faltantes $z_t\sim p(z\mid x,\theta_t)$ (con Gibbs, si hace falta) y hace el paso M con los datos completados: $\theta_t$ deja de converger a un punto y fluctúa alrededor del máximo, y se promedia.

**Robbins-Monro.** Se quiere la raíz $\theta^*$ de una función $M(\theta)$ que no se puede evaluar, solo observar con ruido: en cada $\theta$ se obtiene una variable $Y$ con $E(Y\mid\theta)=M(\theta)$. La iteración de **Robbins y Monro** (1951) es

$$
\theta_{n+1}=\theta_n-a_n\,Y_n,\qquad Y_n\ \text{con}\ E(Y_n\mid\theta_n)=M(\theta_n),\tag{11.11}
$$

y converge a $\theta^*$ (en probabilidad, y casi seguramente bajo condiciones algo más fuertes) cuando $M$ cruza el cero con pendiente positiva y los **pasos** cumplen

$$
\sum_na_n=\infty,\qquad\sum_na_n^2<\infty.\tag{11.12}
$$

La primera condición permite llegar de lejos a la raíz; la segunda apaga el ruido. El caso típico es $a_n=a/n^\gamma$, que las cumple si $\tfrac12<\gamma\le1$. (El teorema se enuncia sin demostrar; el ejercicio 6 prueba el caso lineal.)

**Observación 11.11** (El percentil 90 sin conocer la distribución). **El percentil 90 de la espera.** Las esperas de las llamadas del centro son exponenciales de media 8 minutos, pero el método no lo sabe: en cada paso se observa una espera $X_n$ nueva y solo se mira si cayó por debajo de $\theta_n$. Con $Y_n=\mathbf 1\{X_n\le\theta_n\}-0{,}9$ se tiene $E(Y_n\mid\theta_n)=F(\theta_n)-0{,}9$, que se anula en el percentil 90, $\theta^*=8\ln10=18{,}4207$ minutos, y tiene pendiente $F'(\theta^*)=0{,}1/8=0{,}0125>0$.

Con 2 000 pasos, $\theta_0=10$, 300 repeticiones y $a=40$, salvo que se diga otra cosa, el valor final se distribuye así:

| Ganancia | media de $\theta_{2000}$ | desviación entre corridas |
|---|---|---|
| constante, $\gamma=0$ y $a=3$ | 18,83 | 3,18 |
| $\gamma=0{,}6$ | 18,42 | 1,28 |
| $\gamma=0{,}75$ | 18,42 | 0,78 |
| $\gamma=1$ | 19,96 | 2,48 |
| $\gamma=1{,}5$ | 22,77 | 10,81 |

Con ganancia constante (que viola $\sum a_n^2<\infty$) la iteración **no converge**: oscila alrededor de la raíz. Con $\gamma=1{,}5$ se viola $\sum a_n=\infty$: la iteración se frena donde caiga y queda lejos, con mucha dispersión. Entre $\tfrac12$ y 1 converge, y aquí el mejor es $\gamma=0{,}75$. Con $\gamma=1$ el paso $a/n$ solo da la tasa óptima $1/\sqrt n$ si $a\,M'(\theta^*)>\tfrac12$, y aquí $40\cdot0{,}0125=0{,}5$ está en el borde: la convergencia es lenta y con sesgo.

*Diagrama: **Robbins-Monro con las mismas observaciones.** Cuatro trayectorias de $\theta_n$ hacia la raíz 18,42, en escala logarítmica: con ganancia constante $a=3$ oscila sin asentarse; con $\gamma=0{,}75$ se acerca y se queda; con $\gamma=1$ llega lento; con $\gamma=1{,}5$ se frena antes de llegar.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-diagrama-10))

> **Laboratorio interactivo: Robbins-Monro: mueve la ganancia $a_n$ y mira la iteración encontrar la raíz de una función observada con ruido, o no converger**
>
> Mueve $a$ y $\gamma$ y mira diecinueve trayectorias a la vez y el histograma de dónde termina la iteración en 200 corridas. Con $\gamma=0$ (ganancia constante) las trayectorias no se asientan; con $\gamma>1$ se frenan lejos de la raíz; con $\gamma$ entre 0,5 y 1 convergen. ¿Con qué $a$ y $\gamma$ queda la desviación final por debajo de 1 minuto?
>
> Se busca el percentil 90 de las esperas de las llamadas (exponenciales de media 8 minutos) sin conocer la distribución: en cada paso solo se observa una espera X y si cayó por debajo de θ. La función de regresión es M(θ) = P(X ≤ θ) − 0,9, observada con ruido Y_n = 1{X_n ≤ θ_n} − 0,9, y la iteración es θ_n+1 = θ_n − a_n Y_n. Las condiciones clásicas piden Σa_n = ∞ (se puede llegar lejos) y Σa_n² < ∞ (el ruido se apaga): con a_n = a/n^γ, eso es ½ < γ ≤ 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#11-lab-5

La iteración de Robbins-Monro es el ancestro de la **optimización estocástica** de hoy: el **descenso de gradiente estocástico** (*stochastic gradient descent*) con el que se entrenan las redes neuronales es exactamente [(11.11)](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#eq:sim11-rm) con $Y_n$ un gradiente calculado sobre un lote de datos y $a_n$ la tasa de aprendizaje (*learning rate*).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Para la normal bivariada con medias 0, varianzas 1 y $\rho=0{,}6$, escribe las dos condicionales completas y su desviación. Si la cadena está en $(x,y)=(1;-0{,}5)$ y la siguiente $Z$ normal estándar para actualizar $x$ vale $0{,}5$, ¿cuál es el nuevo $x$?

**Pista.** Usa [(11.3)](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html#eq:sim11-biv): $x\mid y\sim N(\rho y,1-\rho^2)$.

**Solución.** $x\mid y\sim N(0{,}6\,y,\ 0{,}64)$ y $y\mid x\sim N(0{,}6\,x,\ 0{,}64)$, de desviación $0{,}8$ en los dos casos. Con $y=-0{,}5$ la media es $-0{,}3$ y el nuevo $x=-0{,}3+0{,}8\cdot0{,}5=0{,}1$.

**Ejercicio 11.2** ★★☆. La densidad $\pi(x,y)=2$ en el triángulo $0<x<y<1$ y 0 fuera. Calcula sus condicionales completas, programa el Gibbs con `default_rng(2026)` y comprueba por simulación que la marginal de $y$ tiene densidad $2y$ (por tanto, $E(y)=2/3$) y que $E(x)=1/3$.

**Pista.** Dado $y$, $x$ vive en $(0,y)$ con densidad constante; dado $x$, $y$ vive en $(x,1)$.

**Solución.** $x\mid y\sim U(0,y)$ y $y\mid x\sim U(x,1)$. En código: `x = y * rng.random(); y = x + (1 - x) * rng.random()`. La marginal de $y$ es $\int_0^y2\,dx=2y$, con $E(y)=\int_0^12y^2\,dy=2/3$, y $E(x)=E(E(x\mid y))=E(y/2)=1/3$. Con 100 000 iteraciones las medias muestrales salen $0{,}664$ para $y$ y $0{,}331$ para $x$, cercanas a $2/3$ y $1/3$ (el soporte es conexo y la cadena es irreducible).

**Ejercicio 11.3** ★★☆. Para la uniforme sobre $[0,1]^2\cup[2,3]^2$, demuestra que el Gibbs sistemático no es irreducible. Propón una modificación del algoritmo que lo arregle y diga por qué respeta la distribución objetivo.

**Pista.** Mira la condicional de $x$ dado $y\in[0,1]$. Una modificación: de vez en cuando proponer un salto del bloque $(x,y)$ al cuadrado opuesto.

**Solución.** Si $y\in[0,1]$, la condicional de $x$ es uniforme en $[0,1]$, y la de $y$ dado $x\in[0,1]$ también: desde un cuadrado nunca se sale, y lo mismo desde el otro. Hay dos clases de comunicación y la cadena no es irreducible. Arreglo: con probabilidad $\tfrac12$ por iteración, proponer $(x+2\epsilon,y+2\epsilon)$ con $\epsilon=\pm1$ al azar y aceptar con la regla de Metropolis-Hastings. La propuesta es simétrica y $\pi$ es constante en el soporte, así que $\alpha=1$ si cae en el soporte y 0 si no; la mezcla cumple el balance detallado y comunica los dos cuadrados.

**Ejercicio 11.4** ★★★. Sean $P_1,P_2$ núcleos que cumplen el balance detallado respecto de $\pi$ (en el espacio $L^2(\pi)$ son autoadjuntos). Demuestra que $P=P_1P_2$ cumple el balance detallado respecto de $\pi$ si y solo si $P_1P_2=P_2P_1$.

**Pista.** El balance detallado de $P$ equivale a que $P$ sea autoadjunto: $P=P^*$, con $(P_1P_2)^*=P_2^*P_1^*$.

**Solución.** El balance detallado de un núcleo $P$ es $\langle f,Pg\rangle_\pi=\langle Pf,g\rangle_\pi$ para todas las $f,g$ en $L^2(\pi)$, es decir $P=P^*$. Como $P_1^*=P_1$ y $P_2^*=P_2$, $(P_1P_2)^*=P_2^*P_1^*=P_2P_1$. Entonces $P_1P_2$ es autoadjunto si y solo si $P_1P_2=P_2P_1$. Para el Gibbs sistemático en la normal bivariada, $P_1P_2\ne P_2P_1$ (actualizar $x$ y luego $y$ no es lo mismo que al revés), así que no es reversible; sí cumple $\pi P=\pi$ por el corolario.

**Ejercicio 11.5** ★★☆. Sea $\mathcal X=\{a,b,c\}$ con $f(a)=0$, $f(b)=1$, $f(c)=2$. Calcula $\pi_T$ con $T=1$ y con $T=0{,}1$, y comprueba la cota $\pi_T(\mathcal X\setminus M)\le\frac{|\mathcal X|}{|M|}e^{-\delta/T}$ del teorema del recocido.

**Pista.** $M=\{a\}$, $\delta=1$, $|\mathcal X|/|M|=3$. Los pesos son $1$, $e^{-1/T}$ y $e^{-2/T}$.

**Solución.** Con $T=1$: pesos $1$; $0{,}3679$; $0{,}1353$; suma $1{,}5032$; $\pi_T=(0{,}6652;\ 0{,}2447;\ 0{,}0900)$ y $\pi_T(\{b,c\})=0{,}3348\le3e^{-1}=1{,}10$ (cota trivial). Con $T=0{,}1$: pesos $1$; $4{,}54\times10^{-5}$; $2{,}06\times10^{-9}$; $\pi_T(\{b,c\})=4{,}54\times10^{-5}$ y la cota da $3e^{-10}=1{,}36\times10^{-4}$: se cumple. Con $T=0{,}1$ el mínimo se lleva el $99{,}995\,\%$.

**Ejercicio 11.6** ★★★. Sea $M(\theta)=\theta-\theta^*$ y $Y_n=M(\theta_n)+\varepsilon_n$ con $\varepsilon_n$ independientes de media 0 y varianza $\sigma^2$. Con $a_n=a/n$ y $a>0$, demuestra que $E[(\theta_n-\theta^*)^2]\to0$.

**Pista.** Sea $v_n=E[(\theta_n-\theta^*)^2]$. De $\theta_{n+1}-\theta^*=(1-a_n)(\theta_n-\theta^*)-a_n\varepsilon_n$ sale una recursión para $v_n$. Después, un argumento de «límite superior».

**Solución.** Elevando al cuadrado y tomando esperanza (el cruce se anula porque $\varepsilon_n$ es independiente de $\theta_n$ y de media 0): $v_{n+1}=(1-a/n)^2v_n+a^2\sigma^2/n^2\le(1-2a/n+a^2/n^2)v_n+d/n^2$ con $d=a^2\sigma^2$. Para $n\ge N_0$, $a^2/n^2\le a/n$, así que $v_{n+1}\le(1-a/n)v_n+d/n^2$. Dado $\varepsilon>0$, toma $N_1\ge N_0$ con $d/n\le a\varepsilon/2$ para $n\ge N_1$: entonces $d/n^2\le(a/n)(\varepsilon/2)$ y $u_n=v_n-\varepsilon/2$ cumple $u_{n+1}\le(1-a/n)u_n$ para $n\ge N_1$. Si algún $u_n\le0$, también los siguientes. Si todos son positivos, $0<u_n\le u_{N_1}\prod_{k=N_1}^{n-1}(1-a/k)\to0$ porque $\sum a/k$ diverge. En ambos casos $\limsup v_n\le\varepsilon/2<\varepsilon$; como $\varepsilon$ es arbitrario, $v_n\to0$. $\blacksquare$

**Ejercicio 11.7** ★★★. Con el hilo: simula el SIR del capítulo (objetivo $0{,}5N(-3,1)+0{,}5N(3,1)$, $N=10\,000$, `default_rng(2026)` nuevo para cada propuesta) con $\sigma_g=1,2,4,8$ y calcula el tamaño efectivo de los pesos. Explica por qué la propuesta más ancha no es la mejor. ¿Qué $\sigma_g$ esperarías óptima si la objetivo fuera $N(0,1)$ puro?

**Pista.** El tamaño efectivo es $1/\sum p_i^2$. La varianza de los pesos crece si $g$ tiene colas más livianas que $\pi$ o si desperdicia masa donde $\pi$ es casi cero.

**Solución.** Con una `default_rng(2026)` nueva para cada $\sigma_g$ salen $56{,}3$ ($\sigma_g=1$), $3\,735{,}0$ (2), $5\,248{,}4$ (4) y $3\,189{,}8$ (8). Con la propuesta ancha, los pesos $\pi/g$ son pequeños casi en todas partes y solo unos pocos puntos caen cerca de los modos: se pierde eficiencia por exceso de dispersión, no por defecto. Con la objetivo $N(0,1)$ y propuestas $N(0,\sigma_g^2)$, el óptimo es $\sigma_g=1$ (la propia objetivo, de pesos constantes y tamaño efectivo $N$); con $\sigma_g^2\le\tfrac12$ la varianza de los pesos es infinita.

## Con la IA

### Prompt para la IA: Revisa mi muestreador de Gibbs

```
Te voy a pasar un Gibbs para una regresión con dos coeficientes. Revisa, en orden: si cada coordenada se actualiza con el valor más reciente de las otras (y no con el de la iteración anterior), si la condicional completa que programé es de verdad proporcional a la conjunta mirando solo los términos que contienen esa coordenada, y si descarto un calentamiento. Después dime cuánto vale la correlación entre mis dos coeficientes en la muestra y qué tamaño efectivo esperar. Señala el primer error que veas sin arreglarlo por mí.
```

## La idea clave

Cuando una distribución en muchas dimensiones no se sabe muestrear completa, se sortea por partes: cada coordenada desde su condicional completa. Eso es Metropolis-Hastings con aceptación 1, y deja invariante a $\pi$; su costo es la correlación, que baja el tamaño efectivo a $n(1-\rho^2)/(1+\rho^2)$. Con una temperatura que baja, $\pi_T\propto e^{-f/T}$ se concentra en los mínimos y el mismo motor optimiza. El SIR corrige una muestra ajena con pesos, y Robbins-Monro busca raíces observadas con ruido. **Una distribución difícil en muchas dimensiones se muestrea por partes: cada coordenada desde su condicional completa.**

## Pruébate

### Pruébate

- **¿Qué es la condicional completa de una coordenada y cómo se obtiene sin integrar?**
  Respuesta: Es la conjunta vista como función de esa coordenada, con lo demás como constante.
- **¿Qué le pasa al tamaño efectivo del Gibbs de una normal bivariada cuando $\rho\to1$?**
  Respuesta: Cae como $(1-\rho^2)/(1+\rho^2)$: la cadena es un AR(1) con coeficiente $\rho^2$.
- **¿Para qué sirve la temperatura en el recocido simulado?**
  Respuesta: Para aceptar a veces empeoramientos, con probabilidad $e^{-\Delta/T}$, y escapar de óptimos locales.
- **¿Qué mide el tamaño efectivo de los pesos del SIR y qué indica un valor muy chico?**
  Respuesta: $1/\sum p_i^2$; si es muy chico, unos pocos puntos cargan el peso y la propuesta no cubre a la objetivo.
- **¿Qué dos condiciones deben cumplir los pasos de Robbins-Monro?**
  Respuesta: $\sum a_n=\infty$ (para poder llegar a la raíz) y $\sum a_n^2<\infty$ (para que el ruido se apague).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se hace Gibbs en una regresión logística, donde las condicionales no son conocidas, y qué es la aumentación de datos con variables Pólya-Gamma?
   Pista: busca «Polya-Gamma data augmentation logistic regression Gibbs».
2. ¿Qué es el cambio de etiquetas (*label switching*) cuando se hace Gibbs en un modelo de mezclas y cómo se corrige?
   Pista: busca «label switching mixture model Gibbs sampler Stephens».
3. ¿Qué es la dinámica de Langevin con gradiente estocástico (*stochastic gradient Langevin dynamics*, SGLD) y cómo une Robbins-Monro con MCMC?
   Pista: busca «stochastic gradient Langevin dynamics Welling Teh».
4. ¿Qué son el remuestreo sistemático y el estratificado en el SIR y por qué tienen menos varianza que el multinomial?
   Pista: busca «systematic resampling stratified resampling particle filter Douc Cappé».

## Para saber más

### Para saber más

- [Gibbs sampling](https://en.wikipedia.org/wiki/Gibbs_sampling) · el algoritmo, sus variantes (colapsado, por bloques) y sus aplicaciones, en inglés
- [Simulated annealing](https://en.wikipedia.org/wiki/Simulated_annealing) · el recocido simulado, sus calendarios de enfriamiento y la analogía física, en inglés
- [Importance sampling](https://en.wikipedia.org/wiki/Importance_sampling) · muestreo por importancia, pesos y tamaño efectivo, en inglés
- [Stochastic approximation](https://en.wikipedia.org/wiki/Stochastic_approximation) · Robbins-Monro, Kiefer-Wolfowitz y las condiciones de los pasos, en inglés
- [Expectation-maximization algorithm](https://en.wikipedia.org/wiki/Expectation%E2%80%93maximization_algorithm) · el EM y sus variantes estocásticas, en inglés
- [Particle filter](https://en.wikipedia.org/wiki/Particle_filter) · el SIR aplicado a sistemas que cambian en el tiempo, en inglés
- [Held-Karp algorithm](https://en.wikipedia.org/wiki/Held%E2%80%93Karp_algorithm) · la programación dinámica exacta del viajante, usada para el óptimo de la ruta, en inglés
- [JAGS](https://mcmc-jags.sourceforge.io/) · «Just Another Gibbs Sampler», el programa que popularizó el método en modelos jerárquicos, en inglés
- [Metaheurísticas](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html) · el recocido como heurística de optimización, en Investigación de operaciones
