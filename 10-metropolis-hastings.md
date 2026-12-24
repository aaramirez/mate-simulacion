---
titulo: "MCMC: el algoritmo de Metropolis-Hastings"
curso: "Simulación"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# MCMC: el algoritmo de Metropolis-Hastings

*Sesenta llamadas del centro de atención, cada una con su espera y con un cliente que colgó o no, y un modelo logístico con dos coeficientes. La distribución a posteriori (posterior) de los coeficientes se escribe en una línea, pero se conoce solo salvo una constante: no hay manera de invertir su distribución, ni una envolvente que sirva para aceptar y rechazar. Este capítulo enseña el truco que la volvió muestreable: construir una cadena de Markov cuya distribución estacionaria sea justo esa. Se demuestra que el algoritmo de Metropolis-Hastings cumple el balance detallado y que la constante de normalización se cancela, se compara la propuesta de paseo aleatorio con la independiente y se mide cómo la escala de los pasos decide la tasa de aceptación y el tamaño efectivo de la muestra. Se aprende a descartar el calentamiento, a leer la autocorrelación y a diagnosticar la convergencia con varias cadenas y el $\hat R$ de Gelman y Rubin, y todo se aplica a la a posteriori de las llamadas que abandonan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí cada variable se generó con una receta propia: invertir $F$ ([cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html)), cubrir la densidad con una envolvente ([cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html)) o transformar vectores sencillos ([cap. 5](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html)). Las tres fallan cuando la densidad vive en muchas dimensiones o se conoce solo salvo una constante. Para ese caso se usan el balance detallado y la distribución estacionaria de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/08-distribucion-estacionaria.html), y del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) el calentamiento, la autocorrelación y las medias por lotes.

## El problema: distribuciones conocidas salvo una constante, como las a posteriori

> **Imagínalo así.** Un montañista de noche, con una linterna que solo ilumina un paso a la redonda, quiere pasar más tiempo donde el terreno es más alto. No conoce el mapa ni la altura total de la sierra: solo puede comparar la altura de donde está con la del siguiente paso. Si el paso sube, lo da; si baja, a veces lo da y a veces se queda. Tras miles de pasos, el tiempo que pasó en cada zona es proporcional a su altura.

La **distribución objetivo** (*target distribution*) $\pi$ es la que se quiere muestrear. En el [cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html) se pedía conocer $f$ completa y una envolvente $cg\ge f$; en dimensión alta la cota $c$ crece tan rápido que casi nada se acepta. Y a menudo ni siquiera se conoce $\pi$ completa, sino una función $\tilde\pi\ge0$ con $\pi=\tilde\pi/Z$ y una constante $Z=\int\tilde\pi$ imposible de calcular. Es lo normal en estadística bayesiana: la distribución **a posteriori** (*posterior*) de un parámetro $\beta$ dados los datos $y$ es

$$
\pi(\beta)=p(\beta\mid y)=\frac{L(\beta)\,p(\beta)}{Z},\qquad Z=\int L(\beta)\,p(\beta)\,d\beta,\tag{10.1}
$$

con la **verosimilitud** (*likelihood*) $L$ y la **a priori** (*prior*) $p$ conocidas punto a punto, y la **evidencia** (*evidence*) $Z$ como una integral sin fórmula.

**Observación 10.1** (Las llamadas que abandonan). Un centro de atención ficticio registra 60 llamadas, cada una con su espera $w_i$ en minutos y un indicador $y_i$ de si el cliente colgó ($y_i=1$) o no. Los datos salen con la semilla 2026 (esperas exponenciales de media 8 minutos, redondeadas a 0,1 minutos): hubo 22 abandonos. El modelo es una **regresión logística** (*logistic regression*), $P(y_i=1)=1/(1+e^{-(\beta_0+\beta_1w_i)})$, con a priori $N(0,10^2)$ independientes para $\beta_0$ y $\beta_1$. La a posteriori sin normalizar es

$$
\tilde\pi(\beta_0,\beta_1)=\exp\Big(-\frac{\beta_0^2+\beta_1^2}{200}\Big)\prod_{i=1}^{60}\frac{e^{y_i(\beta_0+\beta_1w_i)}}{1+e^{\beta_0+\beta_1w_i}}.\tag{10.2}
$$

Con solo dos parámetros la integral $Z$ se hace por una rejilla fina, y eso da una verdad de referencia: $E(\beta_0)=-5{,}140$ (desviación 1,299), $E(\beta_1)=0{,}524$ (desviación 0,140) y correlación $-0{,}942$. Con 20 parámetros la rejilla tendría $100^{20}$ puntos y no habría referencia. Este capítulo muestrea $\tilde\pi$ sin conocer $Z$ y compara contra esos números.

*Diagrama: **La constante que no hace falta.** De $\tilde\pi(x)=x^2e^{-x}$ se conoce el valor en cada punto, pero no el área $Z$ que queda debajo. Dos puntos, $x=1$ y $y=4$, dan el cociente $\tilde\pi(y)/\tilde\pi(x)=0{,}797$, el mismo que el de $\pi=\tilde\pi/Z$. Un algoritmo que solo use cocientes ve lo mismo con $\pi$ y con $\tilde\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-2))

La idea de Monte Carlo por cadenas de Markov (*Markov chain Monte Carlo*, MCMC) es cambiar de objetivo: en lugar de muestras independientes de $\pi$, una **cadena de Markov** $X_0,X_1,\dots$ cuya distribución estacionaria sea $\pi$. Si la cadena la alcanza, sus valores son (casi) muestras de $\pi$ y el promedio $\frac1n\sum h(X_t)$ estima $E_\pi h(X)$ como en el [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), solo que con observaciones correlacionadas, y de ahí sale el costo del método.

## Repaso: distribución estacionaria y balance detallado

El tema completo está en [Procesos estocásticos, cap. 8](https://aaramirez.github.io/mate-procesos-estocasticos/08-distribucion-estacionaria.html); aquí solo lo que se usa. Una cadena con probabilidades de transición $p(x,y)$ tiene a $\pi$ como **distribución estacionaria** (*stationary distribution*) si $\sum_x\pi(x)p(x,y)=\pi(y)$ para todo $y$: si $X_t\sim\pi$, entonces $X_{t+1}\sim\pi$. Verificar eso para una $p$ cualquiera suele ser difícil. Basta una condición más fuerte y local. La cadena cumple el **balance detallado** (*detailed balance*) respecto de $\pi$ si

$$
\pi(x)\,p(x,y)=\pi(y)\,p(y,x)\qquad\text{para todo par }x,y.\tag{10.3}
$$

En palabras: la masa que fluye de $x$ a $y$ en un paso es la que fluye de $y$ a $x$. Una cadena así se llama **reversible** (*reversible*).

**Lema 10.2** (el balance detallado implica la estacionariedad). Si $\pi$ y $p$ cumplen [(10.3)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-balance), entonces $\pi p=\pi$.

**Demostración · [Lema 10.2](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#sim10-lema-balance).** Suma [(10.3)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-balance) sobre $x$: $\sum_x\pi(x)p(x,y)=\sum_x\pi(y)p(y,x)=\pi(y)\sum_xp(y,x)=\pi(y)$, porque las filas de $p$ suman 1. $\blacksquare$

∎

*Diagrama: **El balance detallado como flujos.** Tres estados con $\pi=(0{,}2;\ 0{,}3;\ 0{,}5)$ y una cadena que, entre A y B, deja pasar $\pi(A)p(A,B)=0{,}10$ de ida y $\pi(B)p(B,A)=0{,}10$ de vuelta; entre B y C, $0{,}15$ y $0{,}15$. Las probabilidades de ida y de vuelta son distintas (0,50 y 0,33), pero los flujos, que pesan por $\pi$, coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-3))

Falta la garantía de que la cadena llega a $\pi$. Si es **irreducible** (*irreducible*: de cualquier estado se llega a cualquier otro) y **aperiódica** (*aperiodic*: no vuelve a un estado solo en múltiplos de un periodo mayor que 1), el **teorema ergódico** (*ergodic theorem*, [Procesos estocásticos, cap. 8](https://aaramirez.github.io/mate-procesos-estocasticos/08-distribucion-estacionaria.html)) dice que la distribución de $X_t$ converge a $\pi$ y que $\frac1n\sum h(X_t)\to E_\pi h$ casi seguramente. Para espacios continuos vale el análogo con la condición de irreducibilidad respecto de $\pi$ (Tierney, 1994). La receta de MCMC es el camino inverso a lo que se hacía en ese curso: **no se parte de $p$ y se busca $\pi$; se parte de $\pi$ y se construye una $p$ que cumpla** [(10.3)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-balance).

## El algoritmo de Hastings-Metropolis y la demostración de que deja invariante a π

Metropolis-Hastings y Hastings-Metropolis son el mismo algoritmo: el capítulo usa el primer nombre, el más común. Se necesita una **propuesta** (*proposal distribution*) $q(x,\cdot)$: para cada estado $x$, una distribución de la que se sabe muestrear, que sugiere un candidato $y$. En general $q$ no cumple el balance con $\pi$, y por eso se filtra con una **probabilidad de aceptación** (*acceptance probability*):

$$
\alpha(x,y)=\min\Big\{1,\ \frac{\pi(y)\,q(y,x)}{\pi(x)\,q(x,y)}\Big\}=\min\Big\{1,\ \frac{\tilde\pi(y)\,q(y,x)}{\tilde\pi(x)\,q(x,y)}\Big\}.\tag{10.4}
$$

El algoritmo, desde el estado actual $x$:

1. Proponer $y\sim q(x,\cdot)$.
2. Sacar $u\sim U(0,1)$.
3. Si $u\le\alpha(x,y)$, el nuevo estado es $y$; si no, es $x$ otra vez, **repetido**.

El paso 3 importa: un rechazo no se descarta, se cuenta. Lo repetido es el peso de $x$.

*Diagrama: **Metropolis-Hastings.** De cada estado se propone un candidato, se calcula $\alpha$ (con $\tilde\pi$: la constante $Z$ no entra) y se acepta con esa probabilidad, o se repite el estado. Con propuesta simétrica, $q(x,y)=q(y,x)$, queda $\alpha=\min\{1,\tilde\pi(y)/\tilde\pi(x)\}$, el algoritmo original de Metropolis.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-1))

El núcleo de la cadena tiene dos partes: moverse a $y\neq x$ con probabilidad $q(x,y)\alpha(x,y)$ y quedarse con la probabilidad que sobra,

$$
p(x,y)=q(x,y)\,\alpha(x,y)\ \ (y\ne x),\qquad p(x,x)=1-\sum_{y\ne x}q(x,y)\,\alpha(x,y).\tag{10.5}
$$

**Teorema 10.3** (Metropolis-Hastings cumple el balance detallado). Sea $\pi$ una distribución en un espacio discreto, $q$ una propuesta y $\alpha$ como en [(10.4)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-alfa) (con $\alpha(x,y)=1$ si $\pi(x)q(x,y)=0$). Entonces el núcleo [(10.5)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-nucleo) cumple [(10.3)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-balance) respecto de $\pi$, y por tanto $\pi$ es estacionaria. La constante de normalización no interviene: $\alpha$ depende de $\pi$ solo a través de $\pi(y)/\pi(x)=\tilde\pi(y)/\tilde\pi(x)$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#sim10-mh).** Si $x=y$ la igualdad [(10.3)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-balance) es trivial. Sea $x\ne y$. Si $\pi(x)q(x,y)>0$ y $\pi(y)q(y,x)>0$,

$$
\pi(x)p(x,y)=\pi(x)q(x,y)\min\Big\{1,\frac{\pi(y)q(y,x)}{\pi(x)q(x,y)}\Big\}=\min\{\pi(x)q(x,y),\ \pi(y)q(y,x)\}.
$$

El lado derecho no cambia al intercambiar $x$ e $y$, así que es también $\pi(y)p(y,x)$. Si $\pi(x)q(x,y)=0$, entonces $\pi(x)p(x,y)=0$; y como $\alpha(y,x)=\min\{1,0\}=0$ cuando $\pi(y)q(y,x)>0$, también $\pi(y)p(y,x)=0$ (y si $\pi(y)q(y,x)=0$ ambos lados valen 0). El caso $\pi(y)q(y,x)=0$ es simétrico. Con el balance, el lema de la sección anterior da $\pi p=\pi$. Y como el cociente $\pi(y)/\pi(x)=\tilde\pi(y)/\tilde\pi(x)$, la constante $Z$ se cancela. $\blacksquare$

∎

En espacios continuos, con $\pi$ y $q$ densidades respecto de la medida de Lebesgue, la demostración es el mismo cálculo con densidades en lugar de probabilidades: la parte que se mueve tiene densidad $\pi(x)q(x,y)\alpha(x,y)=\min\{\pi(x)q(x,y),\pi(y)q(y,x)\}$, simétrica en $(x,y)$; la parte que se queda es una masa puntual sobre la diagonal, que también es simétrica. Por eso $\int\pi(x)\,p(x,A)\,dx=\pi(A)$ para todo conjunto $A$.

**Convergencia.** El teorema demuestra que $\pi$ es estacionaria, no que la cadena llegue a ella. Eso exige que $q$ conecte los estados: si $q(x,y)>0$ para todo $y$ en el soporte de $\pi$ (o, para un paseo aleatorio, si su densidad es positiva en todas partes), la cadena es irreducible y aperiódica, y el teorema ergódico aplica. Falla si $q$ deja zonas inalcanzables, y en la práctica falla de forma suave cuando $\pi$ tiene dos montañas separadas por un valle casi vacío (se verá más abajo).

La historia es de 1953: Metropolis, Rosenbluth, Rosenbluth, Teller y Teller propusieron el caso simétrico para muestrear las posiciones de un conjunto de moléculas con energía de Boltzmann $\pi\propto e^{-E/kT}$; Hastings lo generalizó en 1970 con el cociente de propuestas. Desde 1990 es la herramienta de la estadística bayesiana.

*Diagrama: **Un paso con dos propuestas.** A la izquierda, un paseo aleatorio sobre la densidad de dos montañas: $y_1$ sube y se acepta siempre; $y_2$ cae al pie y se acepta con probabilidad 0,153 (el cociente de las densidades). A la derecha, una propuesta independiente $q=N(0,3^2)$: $\alpha$ compara los pesos $w=\pi/q$ de los dos puntos; aquí el candidato es mucho peor que el estado actual y se acepta con probabilidad 0,015.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-4))

> **Laboratorio interactivo: Un paso de Hastings: elige dos estados, la propuesta y π, y mira la probabilidad de aceptación igualar los flujos de ida y de vuelta**
>
> Cuatro estados en fila, A a D, con pesos de $\pi$ que mueves con deslizadores y una propuesta que elige el vecino de la derecha con probabilidad $b$. Eliges $x$ y $y$ y el laboratorio calcula $q$, $\alpha$ en los dos sentidos y los dos flujos, que dibuja como barras; también la matriz de transición y la ley límite de la cadena contra $\pi$. Con la casilla marcada, los flujos coinciden para cualquier par. Desmárcala y usa $b\neq50\,\%$: ¿qué par de estados se desbalancea primero y a qué distribución converge entonces la cadena?
>
> Cuatro estados en fila, A a D. La propuesta elige el vecino de la derecha con probabilidad b y el de la izquierda con 1 − b (en los extremos, si no hay vecino, la propuesta es quedarse). Elige x, y, los pesos de π (sin normalizar) y b. Arriba, lo que pasa en un paso: la masa que fluye de x a y y la que vuelve. Con la corrección de Hastings son iguales para cualquier par. Desmarca la casilla y usa b distinto de 50 %: se rompe el balance y la cadena deja de tener a π como ley límite.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-lab-3

## Propuestas de paseo aleatorio e independientes, y la tasa de aceptación

Dos familias de propuestas cubren casi todo.

**Paseo aleatorio** (*random walk*): $y=x+\varepsilon$ con $\varepsilon$ de una densidad simétrica $g$ (casi siempre normal de desviación $\sigma$). Como $q(x,y)=g(y-x)=q(y,x)$, el cociente de propuestas vale 1 y queda $\alpha=\min\{1,\pi(y)/\pi(x)\}$: subir se acepta siempre, bajar se acepta con la razón de las alturas. La propuesta es local y casi siempre conecta todo el espacio. Su parámetro de ajuste es la escala $\sigma$.

**Independiente** (*independence sampler*): $y\sim q$ sin mirar a $x$. Con los **pesos de importancia** (*importance weights*, del [cap. 9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html)) $w=\pi/q$ se obtiene $\alpha=\min\{1,w(y)/w(x)\}$. Es primo del rechazo del [cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html): cuando $w\le c$ en todas partes, la cadena acepta al menos con la tasa $1/c$ de aquel y repite estados en lugar de tirarlos (resultado conocido que aquí no se demuestra). Pero necesita una $q$ de colas al menos tan pesadas como las de $\pi$ (si $w$ no está acotado, la cadena se atora en los valores con $w$ grande). Se usa cuando se tiene una buena aproximación de $\pi$.

**La tasa de aceptación y la escala.** Con el paseo aleatorio, $\sigma$ decide todo, y los dos extremos fallan. Con $\sigma$ diminuta casi todo se acepta, pero cada paso mide casi nada y la cadena apenas se mueve. Con $\sigma$ enorme casi todo cae donde $\pi$ es chica y se rechaza: la cadena avanza a saltos y pasa la mayor parte del tiempo quieta. Para la normal estándar hay una fórmula exacta.

**Proposición 10.4** (aceptación del paseo aleatorio para la normal). Si $\pi=N(0,1)$ y $y=x+\sigma Z$ con $Z\sim N(0,1)$ independiente, la probabilidad de aceptación en el estado estacionario, $E_\pi[\alpha(X,Y)]$, vale $\dfrac2\pi\arctan\dfrac2\sigma$.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#sim10-aceptacion).** Sea $X\sim\pi$ y $Y=X+\sigma Z$. Se acepta con probabilidad $\min\{1,\pi(Y)/\pi(X)\}$, que es 1 cuando $\pi(Y)\ge\pi(X)$ y la razón en caso contrario. El segundo caso, por la simetría $g(y-x)=g(x-y)$ y renombrando $x\leftrightarrow y$, vale

$$
E\Big[\frac{\pi(Y)}{\pi(X)}\,1_{\{\pi(Y)<\pi(X)\}}\Big]=\iint\pi(y)\,g(y-x)\,1_{\{\pi(y)<\pi(x)\}}\,dx\,dy=P\big(\pi(X)<\pi(Y)\big),
$$

así que $E[\alpha]=P(\pi(Y)\ge\pi(X))+P(\pi(X)<\pi(Y))=2P(|Y|<|X|)$ (para la normal, $\pi(Y)\ge\pi(X)$ equivale a $|Y|\le|X|$). Ahora $|Y|<|X|$ equivale a $(Y-X)(Y+X)<0$, es decir $AB<0$ con $A=\sigma Z$ y $B=2X+\sigma Z$. Son normales centradas con varianzas $\sigma^2$ y $4+\sigma^2$, y covarianza $\sigma^2$, de correlación $\rho=\sigma/\sqrt{4+\sigma^2}$. Para dos normales centradas, $P(AB<0)=\arccos(\rho)/\pi$, y $\arccos\big(\sigma/\sqrt{4+\sigma^2}\big)=\arctan(2/\sigma)$. Luego $E[\alpha]=(2/\pi)\arctan(2/\sigma)$. $\blacksquare$

∎

La fórmula da 96,8 % con $\sigma=0{,}1$; 70,5 % con $\sigma=1$; 44,2 % con $\sigma=2{,}4$; 24,2 % con $\sigma=5$ y 2,5 % con $\sigma=50$, y la simulación la reproduce. No es la aceptación lo que se quiere maximizar sino el tamaño efectivo de muestra de la sección siguiente, y resulta que su máximo cae en el medio: en una dimensión, con una aceptación cercana a 44 %; en dimensión alta, con una cercana a 23,4 % y $\sigma\approx2{,}38/\sqrt d$ veces la desviación de $\pi$ (Roberts, Gelman y Gilks, 1997). La regla práctica es **apuntar a una aceptación de entre 25 % y 45 %**.

*Diagrama: **Tres escalas para la misma normal.** Con $\sigma=0{,}1$ la cadena acepta 97 % y en 400 pasos recorre apenas una fracción del rango. Con $\sigma=2{,}4$ acepta 41 % en esta muestra (44 % en promedio) y recorre varias veces de $-3$ a $3$. Con $\sigma=50$ acepta 1 % y la traza (*trace plot*: la cadena graficada contra la iteración) son tramos planos. Misma semilla 2026, mismo objetivo.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-5))

*Diagrama: **Escala, aceptación y tamaño efectivo.** La aceptación (verde) baja con $\sigma$. El tamaño efectivo sobre $n$ (azul claro, de 60 000 pasos por escala) sube, alcanza su máximo, cerca de 0,23 con $\sigma\approx2{,}8$ y 40 % de aceptación, y baja. La banda marca las aceptaciones de 25 % a 45 %.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-6))

> **Laboratorio interactivo: Metropolis en el plano: mueve el tamaño de la propuesta y mira la cadena quedarse quieta, explorar bien o rechazar casi todo**
>
> El laboratorio muestrea la a posteriori de las 60 llamadas en el plano $(\beta_0,\beta_1)$, que se ve como una cresta angosta e inclinada. Mueves la escala de la propuesta, el número de iteraciones y el punto de salida (clic en el plano); ves la trayectoria, las propuestas rechazadas en naranja y la traza de $\beta_1$, y la lectura compara las medias simuladas con las exactas ($-5{,}140$ y $0{,}524$) y da el tamaño efectivo. Marca la casilla de la forma de la a posteriori para que los pasos sigan la cresta. ¿Qué aceptación da el mayor tamaño efectivo con la propuesta redonda y cuál con la alineada?
>
> Arriba, el plano (β₀, β₁) de las 60 llamadas: la a posteriori es una cresta angosta e inclinada. Haz clic en el plano para cambiar el punto de salida. Con σ chica casi todo se acepta pero la cadena apenas se mueve; con σ grande casi todo se rechaza y se queda quieta. Marca la casilla para proponer pasos con la forma de la cresta (la matriz de covarianza de la a posteriori) y mira cómo cambia el tamaño efectivo. Abajo, la traza de β₁.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-lab-1

> **Laboratorio interactivo: Dos montañas: muestrea una densidad bimodal y mira cuánto tarda la cadena en cruzar de una moda a la otra**
>
> La densidad es $0{,}5\,N(-3,1)+0{,}5\,N(3,1)$ y la cadena sale de la moda izquierda. Mueves $\sigma$ y $n$; la traza marca en naranja cada cruce, el histograma se superpone a la densidad exacta y la lectura da la fracción del tiempo en la montaña derecha (exacta, 0,5). El botón repite la cadena 100 veces y mide cuántos pasos tardan en llegar a la derecha. Con $\sigma=0{,}5$, ¿cuánto crees que tarda en promedio?
>
> La densidad objetivo es 0,5 N(−3, 1) + 0,5 N(3, 1): dos montañas separadas por un valle casi vacío. La cadena sale de la moda izquierda. Con σ chica nunca cruza el valle (los pasos que caen en él casi siempre se rechazan o son demasiado cortos); con σ del orden de la distancia entre las modas cruza fácil. El botón repite la cadena 100 veces y mide cuántos pasos tarda en llegar a la derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-lab-2

**La multimodalidad.** La cadena puede ser correcta en el límite y inservible en un tiempo razonable. Con la bimodal del laboratorio, saliendo de $-3$ y con 100 cadenas, el tiempo medio hasta pasar a la derecha es de unos 1 017 pasos con $\sigma=0{,}5$, 214 con $\sigma=1$, 34 con $\sigma=2$ y 12 con $\sigma=3$. Cuanto más separadas las montañas y más estrecho el valle, peor: el cruce exige un paso del orden de la distancia entre modas, que se rechaza casi siempre. Las salidas son propuestas más grandes, varias cadenas desde puntos dispersos (ver abajo) o el temple paralelo (ver «Para investigar»). El [cap. 11](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html) usa la temperatura para optimizar (recocido), no para muestrear.

## Calentamiento, autocorrelación y tamaño efectivo de muestra

La cadena no arranca en $\pi$: arranca donde el analista pone $x_0$. Las primeras iteraciones reflejan ese punto de salida más que a $\pi$. El **calentamiento** (*burn-in*, también *warm-up*) es el tramo inicial que se descarta, igual que en el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) para la cola. No hay fórmula para $d$: se mira la traza.

*Diagrama: **El calentamiento.** Una cadena de Metropolis para la normal estándar con $\sigma=1$ que sale de 15 tarda unos 25 pasos en llegar a la masa. El histograma de las 600 iteraciones tiene una cola larga hacia 15 que no es de la normal, y su media es $0{,}71$ (la verdadera, 0); sin las primeras 40, la media es $0{,}15$ y el histograma sigue la densidad.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-7))

**Autocorrelación.** Aun después del calentamiento, $X_t$ y $X_{t+1}$ se parecen: el estado nuevo es el viejo, o uno cercano. Para una cadena estacionaria con varianza $\sigma_h^2=\operatorname{Var}(h(X))$, la **autocorrelación** (*autocorrelation*) a desfase $k$ es $\rho_k=\operatorname{Corr}(h(X_t),h(X_{t+k}))$. Esas correlaciones inflan la varianza del promedio, como ya vio el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) en el AR(1).

**Proposición 10.5** (la varianza del promedio de una cadena). Si $h(X_t)$ es estacionaria con varianza $\sigma_h^2$ y $\sum_k|\rho_k|<\infty$, el promedio $\bar h_n=\frac1n\sum_{t=1}^nh(X_t)$ cumple

$$
n\operatorname{Var}(\bar h_n)\ \longrightarrow\ \sigma_h^2\,\tau,\qquad \tau=1+2\sum_{k=1}^\infty\rho_k.\tag{10.6}
$$

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#sim10-varianza-media).** Como $\operatorname{Cov}(h(X_s),h(X_t))=\sigma_h^2\rho_{|s-t|}$, y hay $n-|k|$ pares $(s,t)$ con $s-t=k$,

$$
n\operatorname{Var}(\bar h_n)=\frac1n\sum_{s,t}\sigma_h^2\rho_{|s-t|}=\sigma_h^2\sum_{|k|<n}\Big(1-\frac{|k|}n\Big)\rho_{|k|}=\sigma_h^2\Big[1+2\sum_{k=1}^{n-1}\Big(1-\frac kn\Big)\rho_k\Big].
$$

Cada sumando está dominado por $|\rho_k|$, que es sumable, y $1-k/n\to1$ para cada $k$ fijo; por convergencia dominada la suma tiende a $\sum_{k\ge1}\rho_k$. $\blacksquare$

∎

A $\tau$ se le llama **tiempo de autocorrelación integrado** (*integrated autocorrelation time*). El promedio de $n$ pasos de la cadena tiene la varianza de un promedio de $n/\tau$ datos independientes. Eso define el **tamaño efectivo de muestra** (*effective sample size*):

$$
n_{\text{ef}}=\frac n{1+2\sum_{k\ge1}\rho_k}.\tag{10.7}
$$

Con un AR(1) de coeficiente $\varphi$, $\rho_k=\varphi^k$ y $\tau=(1+\varphi)/(1-\varphi)$: con $\varphi=0{,}9$, cada paso vale $1/19$ de un dato independiente. Para el error de la media hay que reemplazar $\sigma_h/\sqrt n$ por $\sigma_h/\sqrt{n_{\text{ef}}}$; de hecho, para cadenas de Markov con buenas propiedades de mezcla vale un teorema central del límite con esa varianza asintótica $\sigma_h^2\tau$ (Jones, 2004), la misma cantidad que las medias por lotes del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) estiman sin pasar por $\rho_k$.

**Cómo se estima.** La suma infinita no se puede calcular de los datos: para desfases grandes $\hat\rho_k$ es puro ruido. Se suman las autocorrelaciones muestrales por pares consecutivos y se corta en el primer par de suma no positiva (la regla de Geyer). Es lo que hacen `arviz.ess` y las herramientas de Stan y PyMC, con refinamientos que combinan varias cadenas y usan rangos para ser robustos a colas pesadas.

*Diagrama: **Autocorrelación y tamaño efectivo.** Para la normal estándar y 60 000 pasos: con $\sigma=0{,}1$ la autocorrelación casi no baja y $n_{\text{ef}}/n=0{,}2\,\%$ (144 datos independientes); con $\sigma=2{,}4$ baja a cero en unos 15 desfases y $n_{\text{ef}}/n=22{,}6\,\%$; con $\sigma=50$ la cadena pasa quieta largos tramos y $n_{\text{ef}}/n=1{,}5\,\%$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-8))

> **Laboratorio interactivo: Autocorrelación y tamaño efectivo: mueve la escala de la propuesta y mira la función de autocorrelación y el tamaño efectivo de muestra**
>
> Cadena de Metropolis para la normal estándar con semilla. Mueves $\sigma$ y $n$; ves la traza, la autocorrelación contra la banda $\pm1{,}96/\sqrt n$ de una sucesión independiente y, abajo, $n_{\text{ef}}/n$ contra $\sigma$ (con la aceptación exacta $\tfrac2\pi\arctan\tfrac2\sigma$ y la banda de 25 % a 45 %). La lectura compara el error ingenuo $\sigma_h/\sqrt n$, el error con $n_{\text{ef}}$ y el error real de la media. ¿Con qué $\sigma$ alcanza su máximo $n_{\text{ef}}/n$ y qué aceptación tiene ahí?
>
> Objetivo: la normal estándar. Arriba, la traza; en medio, la autocorrelación de la cadena (la banda gris es lo que fluctuaría una sucesión independiente); abajo, para todas las escalas, el tamaño efectivo sobre n y la aceptación. Mueve σ: con pasos chicos o enormes las autocorrelaciones tardan en bajar y el tamaño efectivo se cae; el máximo cae con la aceptación entre 25 % y 45 %.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-lab-4

## Diagnósticos: trazas, varias cadenas y el R̂ de Gelman-Rubin

Nada garantiza que la cadena ya haya llegado. Lo primero es **mirar la traza**: una buena parece ruido alrededor de un nivel; una mala muestra tendencias, tramos planos o saltos entre niveles. Pero una sola cadena puede estar tranquila y estar en la montaña equivocada. Por eso se corren **varias cadenas** (típicamente cuatro) desde puntos dispersos: si todas terminan en la misma distribución, la salida no importa.

El **$\hat R$ de Gelman y Rubin** (*potential scale reduction factor*) vuelve cuantitativa esa idea. Con $m$ cadenas de $n$ iteraciones, sean $\bar x_j$ y $s_j^2$ la media y la varianza de la cadena $j$. La varianza *dentro* y la varianza *entre* cadenas son

$$
W=\frac1m\sum_{j=1}^ms_j^2,\qquad B=\frac n{m-1}\sum_{j=1}^m(\bar x_j-\bar{\bar x})^2,
$$

y se estima la varianza de $\pi$ por $\widehat{\operatorname{var}}^+=\frac{n-1}nW+\frac1nB$. Entonces

$$
\hat R=\sqrt{\frac{\widehat{\operatorname{var}}^+}{W}}.\tag{10.8}
$$

La lógica: si las cadenas salieron de puntos dispersos y todavía no se mezclaron, las medias $\bar x_j$ difieren y $B$ es grande, $\widehat{\operatorname{var}}^+$ sobrestima la varianza y $W$ la subestima, y $\hat R>1$. Cuando todas cubren la misma distribución, $\hat R\to1$. Para observaciones independientes con la misma ley, $E(\widehat{\operatorname{var}}^+)=\sigma^2$ exactamente (ejercicio 6).

*Diagrama: **El $\hat R$ con cuatro cadenas.** Cuatro cadenas de Metropolis ($\sigma=1$, normal estándar) que salen de $-8$, $-3$, $3$ y $8$ se mezclan en unas decenas de iteraciones. $\hat R$, con la segunda mitad de las primeras $n$ iteraciones, vale 4,2 con $n=20$, baja de 1,1 hacia la iteración 75 y de 1,01 hacia la 630: olvidar el punto de salida lleva menos que precisar la media.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-9))

En la práctica actual se usa el **$\hat R$ dividido** (*split-$\hat R$*), que parte cada cadena en dos mitades para detectar tendencias, con rangos normalizados para ser robusto a colas pesadas (Vehtari et al., 2021), y se exige $\hat R<1{,}01$ (el umbral clásico era 1,1). Además se pide un tamaño efectivo de unos 100 por cadena, porque $\hat R$ y $n_{\text{ef}}$ miden cosas distintas.

**Observación 10.6** ($\hat R$ es necesario, no suficiente). Un $\hat R$ cerca de 1 solo dice que las cadenas se parecen entre sí. Si todas salen de la misma montaña de una bimodal y la propuesta es corta, ninguna ve la otra, $\hat R\approx1$ y la media sale $-3$ cuando debería ser 0. Por eso los puntos de salida deben estar **dispersos**, en lo posible más que $\pi$, y por eso la traza se mira además de calcular números.

> **Laboratorio interactivo: Gelman-Rubin: lanza cuatro cadenas desde puntos dispersos y mira el R̂ bajar a 1 a medida que se mezclan**
>
> Cuatro cadenas de Metropolis con semilla, cada una con su color, que salen de $-d$, $-d/3$, $d/3$ y $d$. La primera gráfica es la traza de las cuatro y la segunda es $\hat R$ contra $n$ (con la segunda mitad de cada cadena) con las líneas de 1,1 y 1,01. Cambias el objetivo (una montaña o dos), $\sigma$ y $d$. Marca «salen del mismo punto» con la bimodal y $\sigma$ chica: ¿qué dice $\hat R$ y qué dice la media?
>
> Cuatro cadenas con salidas en −d, −d/3, d/3 y d. R-hat (R̂) compara la varianza entre cadenas con la de dentro de cada una, usando la segunda mitad de las primeras n iteraciones. Con una montaña, R-hat baja a 1 cuando las cadenas se mezclan. Con dos montañas y σ chica, las cadenas se quedan en su montaña y R-hat se queda alto. Y con las cuatro saliendo del mismo punto R-hat puede dar cerca de 1 aunque nadie haya visto la otra montaña: R-hat cerca de 1 es necesario, no suficiente.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-lab-5

## Una distribución a posteriori de ejemplo; la estadística bayesiana a fondo está en Estadística bayesiana

Las 60 llamadas con la a posteriori [(10.2)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-llamadas) reúnen todo lo anterior. La a posteriori es una cresta inclinada (correlación $-0{,}942$ entre $\beta_0$ y $\beta_1$): un intercepto más negativo se compensa con una pendiente más grande. Un paseo aleatorio con propuesta **redonda** da pasos iguales en las dos direcciones, y la cresta es angosta en una y larga en la otra: o se sale de la cresta (rechazo) o avanza a lo largo de ella en pasos minúsculos. Con 20 000 pasos desde $(-1;\,0{,}1)$ (sin el primer 10 %), la aceptación y el tamaño efectivo de $\beta_1$ son:

| propuesta | aceptación | $n_{\text{ef}}$ de $\beta_1$ (de 18 000) |
|---|---|---|
| redonda, $\sigma=0{,}2$ | 27,9 % | 30 |
| redonda, $\sigma=1$ | 5,1 % | 106 |
| con la forma de la a posteriori, $k=0{,}5$ | 75,3 % | 594 |
| con la forma de la a posteriori, $k=1{,}68$ | 34,5 % | 2 074 |
| con la forma de la a posteriori, $k=4$ | 10,5 % | 1 022 |

«Con la forma» quiere decir que el paso es $k\,Lz$ con $LL^\top$ la covarianza de la a posteriori y $z$ normal estándar; para dos parámetros el factor óptimo ronda $2{,}38/\sqrt2=1{,}68$. La aceptación que maximiza $n_{\text{ef}}$ vuelve a estar entre 25 % y 45 %. Pero la mejora grande no viene de la escala sino de la **forma**: dar los pasos a lo largo de la cresta multiplica por 70 el tamaño efectivo. El óptimo es plano entre $k\approx1$ y $1{,}7$: con otra semilla, o con la $\hat\Sigma$ estimada de otra corrida piloto, gana uno u otro (la práctica da $k=1$).

*Diagrama: **Dos propuestas sobre la misma a posteriori.** Curvas de nivel exactas (rejilla) de $(\beta_0,\beta_1)$ y 300 iteraciones desde $(-1;\,0{,}1)$. A la izquierda, la propuesta redonda de $\sigma=0{,}2$: aceptación 23 % en estas 300 iteraciones, pero pasos que no siguen la cresta y una trayectoria que casi no avanza. A la derecha, la propuesta con la forma de la a posteriori y $k=1{,}68$ (aceptación 36 %): la trayectoria sigue la cresta.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#10-diagrama-10))

Sin conocer la forma de antemano se puede **reparametrizar** (*reparametrize*: cambiar de parámetros). Si se centra la espera, $\eta_i=\beta_0'+\beta_1(w_i-\bar w)$ con $\bar w=8{,}51$ minutos, la correlación entre los dos coeficientes cae de $-0{,}942$ a $-0{,}080$ y una propuesta redonda de $\sigma=0{,}3$ acepta 41 % con $n_{\text{ef}}(\beta_1)=3\,116$, cien veces más que la redonda sin centrar. Eso es lo que hace de manera automática el Metropolis adaptativo y lo que hacen en Stan y PyMC el Monte Carlo hamiltoniano (*Hamiltonian Monte Carlo*, HMC) y su variante NUTS (*No-U-Turn Sampler*). Cómo escribir bien el modelo, elegir la a priori, interpretar la a posteriori y comparar modelos es de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/07-computacion-bayesiana.html); aquí solo importa que la cadena funcione.

### Práctica (en la terminal): Un Metropolis de paseo aleatorio para la a posteriori de las llamadas que abandonan, con cuatro cadenas, el tamaño efectivo y el R̂ de ArviZ

Vas a programar el algoritmo a mano, sin bibliotecas de MCMC, para la regresión logística de las 60 llamadas y usar ArviZ (la biblioteca de diagnósticos que acompaña a PyMC y a Stan) para medir el tamaño efectivo y el $\hat R$ con varias escalas de la propuesta. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Instala ArviZ en el entorno (la versión 1, con Python 3.11 o más reciente):

```
pip install arviz
```

2. Guarda este programa como `mh_llamadas.py` en la carpeta.

```
"""Metropolis de paseo aleatorio para la a posteriori de «las llamadas que abandonan» (regresión logística con dos parámetros)
y el tamaño efectivo de muestra con ArviZ.
Uso: python mh_llamadas.py   (en la carpeta simulacion, con el entorno activado y arviz instalado)
"""
import arviz as az
import matplotlib.pyplot as plt
import numpy as np

# 1. Los datos: 60 llamadas con su espera (minutos) y si el cliente colgó (1) o no (0)
rng = np.random.default_rng(2026)
espera = np.round(rng.exponential(8.0, 60), 1)
p_verdad = 1 / (1 + np.exp(-(-3.0 + 0.25 * espera)))
abandona = (rng.random(60) < p_verdad).astype(int)
print("abandonos:", abandona.sum(), "de", len(abandona))

# 2. El logaritmo de la a posteriori SIN normalizar: verosimilitud logística + a priori N(0, 10^2) en cada coeficiente
def log_post(b):
    eta = b[0] + b[1] * espera
    return np.sum(abandona * eta - np.logaddexp(0.0, eta)) - (b[0] ** 2 + b[1] ** 2) / 200.0

# 3. Metropolis de paseo aleatorio: propuesta normal con matriz de covarianza `forma` (ya multiplicada por la escala al cuadrado)
def metropolis(rng, x0, forma, n):
    L = np.linalg.cholesky(forma)
    x = np.array(x0, dtype=float)
    lx = log_post(x)
    cadena = np.empty((n, 2))
    aceptadas = 0
    for t in range(n):
        y = x + L @ rng.standard_normal(2)
        ly = log_post(y)
        if np.log(rng.random()) < ly - lx:       # alfa = min(1, pi(y)/pi(x)): la constante de normalización se cancela
            x, lx = y, ly
            aceptadas += 1
        cadena[t] = x
    return cadena, aceptadas / n

# 4. Una corrida piloto con propuesta redonda para conocer la forma de la a posteriori
piloto, tasa = metropolis(rng, [0.0, 0.0], 0.2**2 * np.eye(2), 6000)
sigma_hat = np.cov(piloto[1000:].T)
print(f"piloto con propuesta redonda de escala 0,2: aceptación {tasa:.3f}")

# 5. Cuatro cadenas desde puntos dispersos para cada escala k: propuesta N(0, k^2 * sigma_hat)
inicios = [(-8.0, 0.0), (0.0, 0.0), (1.0, 0.9), (-3.0, -0.1)]
N, CALENTAMIENTO = 5000, 1000
print("\n   k  aceptación  ess(b0)  ess(b1)  rhat(b0)")
resultados = {}
for k in (0.2, 0.5, 1.0, 1.68, 2.5, 4.0):
    cadenas, tasas = [], []
    for j, x0 in enumerate(inicios):
        c, a = metropolis(np.random.default_rng([2026, j]), x0, k**2 * sigma_hat, N)
        cadenas.append(c[CALENTAMIENTO:])
        tasas.append(a)
    cad = np.array(cadenas)                       # forma (cadenas, iteraciones, parámetros)
    datos = az.from_dict({"posterior": {"b0": cad[..., 0], "b1": cad[..., 1]}})
    ess, rhat = az.ess(datos), az.rhat(datos)
    resultados[k] = (np.mean(tasas), float(ess["b0"]), float(ess["b1"]), cad)
    print(f"{k:5.2f}  {np.mean(tasas):9.3f}  {float(ess['b0']):7.0f}  {float(ess['b1']):7.0f}  {float(rhat['b0']):8.3f}")

# 6. Resumen de la mejor escala y comparación con la a posteriori exacta (por rejilla): E(b0) = -5,140, E(b1) = 0,524
mejor = max(resultados, key=lambda k: resultados[k][1])
cad = resultados[mejor][3].reshape(-1, 2)
print(f"\nmejor escala: k = {mejor}, aceptación {resultados[mejor][0]:.3f}")
print(f"E(b0) = {cad[:, 0].mean():.3f} (sd {cad[:, 0].std():.3f})   E(b1) = {cad[:, 1].mean():.3f} (sd {cad[:, 1].std():.3f})"
      f"   correlación {np.corrcoef(cad.T)[0, 1]:.3f}")

# 7. Figuras: la traza de las cuatro cadenas con la mejor escala y el tamaño efectivo contra la aceptación
fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
for j in range(4):
    ejes[0].plot(resultados[mejor][3][j, :400, 1], lw=0.9)
ejes[0].set_xlabel("iteración (después del calentamiento)")
ejes[0].set_ylabel("b1")
ejes[0].set_title(f"cuatro cadenas, k = {mejor}")
ks = sorted(resultados)
ejes[1].plot([resultados[k][0] for k in ks], [resultados[k][2] for k in ks], "o-")
ejes[1].axvspan(0.25, 0.45, alpha=0.15)
ejes[1].set_xlabel("tasa de aceptación")
ejes[1].set_ylabel("tamaño efectivo de b1 (4 x 4000 pasos)")
plt.tight_layout()
plt.savefig("mh_llamadas.png", dpi=120)
plt.show()
```

3. Ejecútalo (tarda unos 20 segundos):

```
python mh_llamadas.py
```

**Qué observar:** se generan los mismos 22 abandonos de 60 del capítulo. La corrida piloto con propuesta redonda de escala 0,2 acepta 27,4 % y sirve solo para estimar la forma. Con cuatro cadenas de 4 000 iteraciones después del calentamiento, el tamaño efectivo de $\beta_1$ es 248 con $k=0{,}2$ (aceptación 85,8 %), 1 107 con $k=0{,}5$ (67,7 %), 2 209 con $k=1$ (44,0 %), 1 993 con $k=1{,}68$ (25,6 %), 1 355 con $k=2{,}5$ (13,9 %) y 545 con $k=4$ (6,3 %): la escala con aceptación entre 25 % y 45 % maximiza el tamaño efectivo, y las dos orillas lo dejan en una cuarta parte o menos. Todas dan $\hat R<1{,}03$ (con $k=0{,}2$, 1,025; con $k\ge0{,}5$, menos de 1,01). Con la mejor escala, la media es $-5{,}18$ (desviación $1{,}31$) para $\beta_0$ y $0{,}527$ (desviación $0{,}141$) para $\beta_1$, con correlación $-0{,}945$, contra los $-5{,}140$ ($1{,}299$), $0{,}524$ ($0{,}140$) y $-0{,}942$ de la rejilla: la diferencia está dentro del error de Monte Carlo con ese tamaño efectivo. Si `plt.show()` abre una ventana, ciérrala: `mh_llamadas.png` ya quedó guardado.

> **En la práctica.** **Dónde vive Metropolis-Hastings.** PyMC y Stan son los lenguajes de modelado bayesiano más usados; sus muestreadores principales son variantes del Monte Carlo hamiltoniano (NUTS), que usa el gradiente de $\log\tilde\pi$ para dar pasos largos que se aceptan casi siempre, pero el mismo esqueleto: propuesta, razón de aceptación, balance detallado. ArviZ calcula $\hat R$ y el tamaño efectivo para los dos. Metropolis de paseo aleatorio, con propuestas adaptativas, sigue en la física estadística (el modelo de Ising, las simulaciones de moléculas), en la inferencia filogenética y en la genética de poblaciones, donde el gradiente no existe o no se puede calcular. En un centro de atención, MCMC estima la distribución de los parámetros de un modelo de abandono o de llegadas con los datos de unos pocos días, y a partir de ella se simula el sistema con parámetros inciertos.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Cuatro estados A, B, C y D con $\pi=(0{,}1;\ 0{,}2;\ 0{,}4;\ 0{,}3)$ y una propuesta que elige el vecino de la derecha o el de la izquierda con probabilidad $1/2$ (en los extremos, si falta vecino, se queda). Calcula $\alpha(B,C)$, $\alpha(C,B)$, $p(B,C)$, $p(C,B)$ y $p(B,B)$, y comprueba el balance detallado entre B y C.

**Pista.** $\alpha(x,y)=\min\{1,\pi(y)/\pi(x)\}$ porque la propuesta es simétrica; $p(B,B)=1-p(B,A)-p(B,C)$.

**Solución.** $\alpha(B,C)=\min\{1,0{,}4/0{,}2\}=1$ y $\alpha(C,B)=0{,}2/0{,}4=0{,}5$. Entonces $p(B,C)=\frac12\cdot1=0{,}5$ y $p(C,B)=\frac12\cdot0{,}5=0{,}25$. Como $\alpha(B,A)=0{,}1/0{,}2=0{,}5$, $p(B,A)=0{,}25$ y $p(B,B)=1-0{,}25-0{,}5=0{,}25$. Balance entre B y C: $\pi(B)p(B,C)=0{,}2\cdot0{,}5=0{,}10$ y $\pi(C)p(C,B)=0{,}4\cdot0{,}25=0{,}10$.

**Ejercicio 10.2** ★☆☆. Con la fórmula de la proposición de la sección 4, calcula la aceptación del paseo aleatorio para la normal estándar con $\sigma=1$ y con $\sigma=5$. Después simula 100 000 pasos con la semilla 2026 y compara.

**Pista.** $\arctan 2=1{,}1071$ y $\arctan0{,}4=0{,}3805$. Para simular, repite el bucle de la práctica con $\log\pi(x)=-x^2/2$.

**Solución.** Con $\sigma=1$: $\frac2\pi\cdot1{,}1071=0{,}705$. Con $\sigma=5$: $\frac2\pi\cdot0{,}3805=0{,}242$. La simulación con `default_rng(2026)` y 100 000 pasos da 0,706 y 0,242, dentro del error de Monte Carlo (alrededor de 0,002 por la autocorrelación).

**Ejercicio 10.3** ★☆☆. Demuestra que si se usa la propuesta independiente $q(x,y)=\pi(y)$, la aceptación vale 1 siempre y la cadena produce muestras independientes de $\pi$.

**Pista.** Sustituye en [(10.4)](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html#eq:sim10-alfa).

**Solución.** $\alpha(x,y)=\min\{1,\pi(y)q(y,x)/(\pi(x)q(x,y))\}=\min\{1,\pi(y)\pi(x)/(\pi(x)\pi(y))\}=1$. El nuevo estado es siempre el candidato $y\sim\pi$, sin mirar a $x$: la sucesión son variables independientes de $\pi$. El método es de utilidad solo como límite: si se supiera muestrear de $\pi$ no haría falta MCMC, pero indica el ideal al que se acerca una buena propuesta independiente.

**Ejercicio 10.4** ★★☆. Se quiere muestrear $\pi(k)=(1-p)p^k$, $k=0,1,2,\dots$, con la propuesta que suma o resta 1 con probabilidad $1/2$ (si la resta sale de $\{0,1,\dots\}$ se rechaza). Calcula $\alpha$, el núcleo $p(k,k\pm1)$ y $p(0,0)$, y verifica el balance detallado. Con $p=0{,}8$, ¿qué fracción del tiempo pasa la cadena en 0 y cuánto vale $E(X)$?

**Pista.** Para $k\ge0$: $\alpha(k,k+1)=\min\{1,p\}$ y $\alpha(k+1,k)=\min\{1,1/p\}$.

**Solución.** $\alpha(k,k+1)=p$ y $\alpha(k+1,k)=1$; $\alpha(0,-1)=0$. Así $p(k,k+1)=p/2$, $p(k+1,k)=1/2$ y $p(0,0)=\frac12+\frac12(1-p)=1-p/2$. Balance: $\pi(k)p(k,k+1)=(1-p)p^k\cdot p/2=(1-p)p^{k+1}\cdot\frac12=\pi(k+1)p(k+1,k)$. Con $p=0{,}8$: $\pi(0)=0{,}2$ de las iteraciones y $E(X)=p/(1-p)=4$; $p(0,0)=0{,}6$.

**Ejercicio 10.5** ★★☆. Demuestra que para un AR(1) estacionario con $\rho_k=\varphi^k$, $0<\varphi<1$, el tiempo de autocorrelación es $\tau=(1+\varphi)/(1-\varphi)$. Con $\varphi=0{,}95$ y $n=10\,000$, calcula $n_{\text{ef}}$ y el factor por el que se subestima el error estándar si se usa $\sigma_h/\sqrt n$.

**Pista.** Suma la serie geométrica $\sum_{k\ge1}\varphi^k$.

**Solución.** $\sum_{k\ge1}\varphi^k=\varphi/(1-\varphi)$, así que $\tau=1+2\varphi/(1-\varphi)=(1+\varphi)/(1-\varphi)$. Con $\varphi=0{,}95$, $\tau=1{,}95/0{,}05=39$ y $n_{\text{ef}}=10\,000/39=256{,}4$. El error correcto es $\sigma_h/\sqrt{256{,}4}$ y el ingenuo $\sigma_h/\sqrt{10\,000}$; el ingenuo es $\sqrt{39}=6{,}24$ veces menor.

**Ejercicio 10.6** ★★☆. Sean $m$ cadenas independientes de $n$ observaciones independientes e idénticamente distribuidas con varianza $\sigma^2$. Demuestra que $E(W)=\sigma^2$, $E(B)=\sigma^2$ y por tanto $E(\widehat{\operatorname{var}}^+)=\sigma^2$.

**Pista.** $W$ es el promedio de varianzas muestrales, y las medias $\bar x_j$ son $m$ variables independientes con varianza $\sigma^2/n$.

**Solución.** Cada $s_j^2$ es una varianza muestral insesgada, así que $E(W)=\sigma^2$. Las medias $\bar x_j$ son independientes con varianza $\sigma^2/n$, y la varianza muestral de $m$ de ellas es insesgada para $\sigma^2/n$: $E\big[\frac1{m-1}\sum(\bar x_j-\bar{\bar x})^2\big]=\sigma^2/n$. Multiplicar por $n$ da $E(B)=\sigma^2$. Entonces $E(\widehat{\operatorname{var}}^+)=\frac{n-1}n\sigma^2+\frac1n\sigma^2=\sigma^2$. Con salidas dispersas, $E(B)>\sigma^2$ y el estimador sobrestima: de ahí que $\hat R>1$ avise.

**Ejercicio 10.7** ★★★. El objetivo es $N(0,1)$ y la propuesta independiente es $q=N(0,s^2)$. Calcula $w(x)=\pi(x)/q(x)$ y demuestra que está acotada si y solo si $s\ge1$. Con $s=0{,}8$, calcula $w(3)$ y $w(4)$ y explica qué le pasa a la cadena cuando pasa por $x=4$.

**Pista.** $w(x)=s\exp\big(-\tfrac{x^2}2(1-s^{-2})\big)$.

**Solución.** $w(x)=\dfrac{e^{-x^2/2}/\sqrt{2\pi}}{e^{-x^2/(2s^2)}/(s\sqrt{2\pi})}=s\exp\big(-\tfrac{x^2}2(1-s^{-2})\big)$. Si $s\ge1$, el exponente es $\le0$ y $w\le w(0)=s$. Si $s<1$, $1-s^{-2}<0$ y $w(x)\to\infty$ con $|x|$. Con $s=0{,}8$: $w(3)=0{,}8\,e^{2{,}53}=10{,}1$ y $w(4)=0{,}8\,e^{4{,}5}=72$. Desde $x=4$ se acepta un candidato $y$ con probabilidad $\min\{1,w(y)/72\}$, casi siempre muy menor que 1: la aceptación media es de $1/72\approx1{,}4\,\%$ (porque $E_q[w]=1$), así que la cadena se queda en 4 unas 70 iteraciones antes de moverse. La propuesta de colas ligeras castiga la cola de $\pi$.

**Ejercicio 10.8** ★★★. Sean $p_1$ y $p_2$ dos núcleos que dejan invariante a $\pi$. Demuestra que la mezcla $\tfrac12p_1+\tfrac12p_2$ y la composición $p_1p_2$ (primero $p_1$ y luego $p_2$) también la dejan invariante. ¿Cuál de las dos conserva el balance detallado en general?

**Pista.** Para la composición, $\pi p_1p_2=(\pi p_1)p_2$.

**Solución.** Mezcla: $\pi(\tfrac12p_1+\tfrac12p_2)=\tfrac12\pi+\tfrac12\pi=\pi$. Composición: $\pi p_1p_2=(\pi p_1)p_2=\pi p_2=\pi$. Si $p_1$ y $p_2$ son reversibles, la mezcla lo es (el balance es lineal en el núcleo). La composición no lo es en general: $\pi(x)(p_1p_2)(x,y)=\sum_z\pi(x)p_1(x,z)p_2(z,y)$ se convierte por balance en $\sum_z\pi(z)p_1(z,x)\,p_2(z,y)$, y para reconocer $\pi(y)(p_1p_2)(y,x)$ hace falta que $p_1$ y $p_2$ conmuten. Eso importa en el [cap. 11](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html): el Gibbs sistemático es una composición, que deja invariante a $\pi$ aunque no sea reversible.

**Ejercicio 10.9** ★★★. Con los datos de la práctica, reescribe el modelo con la espera centrada, $\eta_i=\beta_0'+\beta_1(w_i-\bar w)$, y con $\beta_0=\beta_0'-\beta_1\bar w$ en la a priori. Corre un Metropolis con propuesta redonda de $\sigma=0{,}3$ (20 000 pasos desde $(-0{,}7;\ 0{,}5)$, semilla 2026) y compara su aceptación y el tamaño efectivo de $\beta_1$ con los de la propuesta redonda del capítulo ($\sigma=0{,}2$ sin centrar). ¿Cambia la distribución de $\beta_1$?

**Pista.** Es un cambio de variables lineal con jacobiano 1: la a posteriori de $\beta_1$ es la misma. Mide el tamaño efectivo con `az.ess` o con la suma truncada de autocorrelaciones.

**Solución.** Con la semilla 2026, la propuesta redonda de $\sigma=0{,}3$ en las variables centradas acepta 41,4 % y da $n_{\text{ef}}(\beta_1)=3\,116$ (de 18 000 tras quitar el primer 10 %), contra 27,9 % y 30 para $\sigma=0{,}2$ sin centrar. La distribución de $\beta_1$ no cambia (media 0,524 y desviación 0,140 en la rejilla); lo que cambia es la correlación entre los dos parámetros, de $-0{,}942$ a $-0{,}080$, y con ella la eficiencia de la propuesta redonda.

## Con la IA

### Prompt para la IA: Revisa mi muestreador de Metropolis-Hastings

```
Te voy a pasar el código de un Metropolis-Hastings para una a posteriori y sus resultados. Revisa, en orden: si la razón de aceptación usa $\tilde\pi$ y la corrección $q(y,x)/q(x,y)$ cuando la propuesta no es simétrica, si el estado se repite cuando se rechaza, si trabajo con logaritmos para no desbordar, qué tasa de aceptación obtengo y si está entre 25 % y 45 % para un paseo aleatorio, si descarté un calentamiento, cuántas cadenas usé y desde qué puntos, y si reporto el tamaño efectivo y el $\hat R$ y no solo la media. Dime cuál de esos errores explicaría una a posteriori demasiado angosta o una media sesgada, y cómo lo comprobaría con una simulación donde conozca la respuesta.
```

## La idea clave

Para muestrear de $\pi$ basta una cadena de Markov con balance detallado respecto de $\pi$, y Metropolis-Hastings la construye con la razón de aceptación $\alpha=\min\{1,\tilde\pi(y)q(y,x)/(\tilde\pi(x)q(x,y))\}$, en la que la constante de normalización se cancela. La cadena es correcta en el límite pero cuesta autocorrelación: el tamaño efectivo $n_{\text{ef}}=n/(1+2\sum\rho_k)$ mide cuántos datos independientes valen las $n$ iteraciones, y la escala de la propuesta lo maximiza con una aceptación de 25 % a 45 %. Se descarta el calentamiento y se diagnostica con varias cadenas dispersas y el $\hat R$, que es necesario y no suficiente. **Para muestrear de $\pi$ basta una cadena de Markov con balance detallado respecto de $\pi$: la constante de normalización se cancela.**

## Pruébate

### Pruébate

- **¿Por qué no hace falta conocer la constante de normalización?**
  Respuesta: Porque la razón de aceptación solo usa el cociente $\pi(y)/\pi(x)=\tilde\pi(y)/\tilde\pi(x)$, en el que $Z$ aparece arriba y abajo.
- **¿Qué pasa con el estado cuando se rechaza un candidato?**
  Respuesta: Se repite: el estado $x$ vuelve a contarse en la cadena. Descartarlo sesgaría la muestra hacia donde se acepta más.
- **¿Para qué sirve el cociente $q(y,x)/q(x,y)$?**
  Respuesta: Corrige una propuesta asimétrica para que el flujo de $x$ a $y$ iguale al de $y$ a $x$; con propuesta simétrica vale 1.
- **¿Cuál es una buena tasa de aceptación para un paseo aleatorio?**
  Respuesta: Entre 25 % y 45 % (44 % en una dimensión y 23,4 % en dimensión alta): ni casi todo ni casi nada.
- **¿Qué mide el tamaño efectivo de muestra?**
  Respuesta: Cuántas observaciones independientes valen las $n$ de la cadena: $n/(1+2\sum\rho_k)$, de modo que el error del promedio sea $\sigma_h/\sqrt{n_{\text{ef}}}$.
- **¿Cómo se calcula el error estándar de la media de una cadena?**
  Respuesta: Como $\sigma_h/\sqrt{n_{\text{ef}}}$ (el *Monte Carlo standard error*): con el tamaño efectivo en lugar de $n$, porque las observaciones están correlacionadas.
- **¿Qué dice $\hat R$ cerca de 1 y qué no dice?**
  Respuesta: Dice que varias cadenas con salidas dispersas se parecen entre sí; no dice que hayan visto todas las montañas ni que el tamaño efectivo alcance.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ergodicidad geométrica y cuándo la tiene un Metropolis de paseo aleatorio con una $\pi$ de colas pesadas?
   Pista: busca «geometric ergodicity random walk Metropolis heavy tails Mengersen Tweedie».
2. ¿Cómo elige NUTS la longitud de la trayectoria sin que el usuario la fije, y qué significa «no dar la vuelta en U»?
   Pista: busca «No-U-Turn Sampler Hoffman Gelman 2014 trajectory length».
3. ¿Qué es el Metropolis adaptativo y qué condiciones necesita para que $\pi$ siga siendo la límite si la propuesta cambia durante la corrida?
   Pista: busca «adaptive Metropolis Haario Saksman Tamminen diminishing adaptation».
4. ¿Qué es el algoritmo de Langevin ajustado por Metropolis (*Metropolis-adjusted Langevin algorithm*, MALA) y qué propuesta asimétrica usa?
   Pista: busca «Metropolis-adjusted Langevin algorithm Roberts Tweedie 1996».
5. ¿Qué es el muestreador de rebanadas (*slice sampler*) y por qué casi no necesita elegir una escala de propuesta?
   Pista: busca «slice sampling Neal 2003».
6. ¿Qué es el temple en paralelo (*parallel tempering*) y cómo ayuda con las distribuciones multimodales?
   Pista: busca «parallel tempering replica exchange Metropolis-coupled MCMC».

## Para saber más

### Para saber más

- [Metropolis–Hastings algorithm](https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm) · el algoritmo, sus variantes, la demostración y la historia, en inglés
- [Markov chain Monte Carlo](https://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo) · panorama de los métodos MCMC y sus diagnósticos, en inglés
- [The Markov chain Monte Carlo Interactive Gallery](https://chi-feng.github.io/mcmc-demo/) · animaciones de Metropolis, Gibbs, HMC y NUTS sobre densidades de juguete, en inglés
- [Rank-normalization, folding, and localization: an improved R̂](https://arxiv.org/abs/1903.08008) · el artículo del \hat R dividido y de rangos y del tamaño efectivo actuales, en inglés
- [Inference from iterative simulation using multiple sequences](https://doi.org/10.1214/ss/1177011136) · el artículo original de Gelman y Rubin (1992), en inglés
- [Practical Markov chain Monte Carlo](https://doi.org/10.1214/ss/1177011137) · Geyer (1992) sobre calentamiento, autocorrelación y estimación de la varianza, en inglés
- [Weak convergence and optimal scaling of random walk Metropolis algorithms](https://doi.org/10.1214/aoap/1034625254) · Roberts, Gelman y Gilks (1997): la aceptación óptima de 23,4 %, en inglés
- [arviz.ess](https://python.arviz.org/en/stable/api/generated/arviz.ess.html) · el tamaño efectivo en ArviZ, en inglés
