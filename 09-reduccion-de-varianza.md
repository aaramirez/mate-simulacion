---
titulo: "Métodos de reducción de varianza"
curso: "Simulación"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Métodos de reducción de varianza

*Para estimar la probabilidad de ruina del jugador (0,7415) con 1 000 partidas simuladas, el método directo se equivoca en promedio $\pm0{,}0138$. Con las mismas 1 000 partidas se puede bajar a $\pm0{,}0043$ si, en lugar de anotar si la partida terminó en ruina, se anota la probabilidad de ruina que la fórmula da desde donde quedó el jugador después de diez apuestas; o a $\pm0{,}0048$ si se simula una ruleta con las probabilidades intercambiadas y se corrige con un peso. Lo mismo pasa con $P(Z>5)$, que el método directo no ve ni una vez con 100 000 simulaciones y que el muestreo por importancia estima con un error de $7{,}5\,\%$ usando solo 1 000. Este capítulo enseña las cinco técnicas clásicas de reducción de varianza (variables antitéticas, de control, condicionamiento, estratificación e importancia), con la razón de cada una demostrada, los números aleatorios comunes para comparar dos sistemas, y una vista del cuasi-Monte Carlo aleatorizado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html) quedó la mala noticia de Monte Carlo: el error baja como $\sigma/\sqrt n$, y dividirlo entre 10 cuesta 100 veces más simulaciones. Hay una segunda perilla que casi nunca se mira: $\sigma$. Cada técnica de **reducción de varianza** (*variance reduction*) de este capítulo es **otro estimador del mismo número**, insesgado y de menor varianza, que usa algo que se sabe del problema: que la función es monótona, que se conoce la media de una cantidad parecida, que una esperanza condicional se calcula a mano, que la población se parte en grupos, o dónde viven los eventos raros. Del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) se usa el intervalo de confianza con que se mide si la técnica sirvió.

**Observación 9.1** (El jugador). El jugador ficticio de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/06-cadenas-de-markov.html) apuesta un peso por vez al rojo de la ruleta americana ($p=18/38$ de ganar, $q=20/38$ de perder), empieza con 10 y se retira con 20 o en la ruina. La probabilidad de ruina es $\theta=0{,}7415$ (exacta) y una partida dura 91,76 apuestas en promedio. Se estima en todo el capítulo con $n=1\,000$ partidas por cuatro caminos: directo, antitéticas, condicionamiento e importancia. Como $Y=\mathbf 1\{\text{ruina}\}$ es una Bernoulli, su varianza es $\theta(1-\theta)=0{,}1917$: el directo con $n=1\,000$ tiene varianza $1{,}917\times10^{-4}$ y error estándar $0{,}0138$. Todo es ficticio, como se dijo en el cap. 1.

*Diagrama: **Qué se sabe, qué técnica.** Seis preguntas sobre el problema y la técnica que cada respuesta habilita: si la salida es monótona en las uniformes, antitéticas; si hay una cantidad parecida de media conocida, variable de control; si una esperanza condicional se calcula, condicionamiento; si la población se parte en grupos, estratificación; si el evento es raro, importancia; si se comparan dos sistemas, números aleatorios comunes. Debajo, la tabla de los cuatro estimadores de la ruina con $n=1\,000$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-1))

## Variables antitéticas: reducen la varianza cuando la función es monótona, demostrado

> **Imagínalo así.** Para pesar una piedra irregular, dos básculas que se equivocan en sentidos opuestos dan un buen promedio. Tirar un número aleatorio $u$ y también su espejo $1-u$ hace lo mismo: si $u$ trae un resultado alto, el espejo trae uno bajo, y al promediar los errores se compensan.

La idea es usar parejas de uniformes que no son independientes sino **antitéticas** (*antithetic variates*): $U$ y $1-U$, que tienen la misma ley $U(0,1)$ pero van en sentidos contrarios. Sea $\theta=E\,h(U)$ con varianza $\sigma^2=\operatorname{Var}h(U)$. El **estimador antitético** con $n$ parejas (que gasta $2n$ evaluaciones de $h$) es

$$
\hat\theta_{\text{ant}}=\frac1n\sum_{i=1}^n\frac{h(U_i)+h(1-U_i)}2 .\tag{9.1}
$$

Es insesgado, porque cada $h(U_i)$ y cada $h(1-U_i)$ tienen media $\theta$. Su varianza se calcula con la de una suma:

**Proposición 9.2** (la varianza del estimador antitético). Sea $\rho=\operatorname{Corr}\big(h(U),h(1-U)\big)$. Entonces $\operatorname{Var}(\hat\theta_{\text{ant}})=\dfrac{\sigma^2(1+\rho)}{2n}$, mientras que un estimador con $2n$ evaluaciones independientes tiene varianza $\dfrac{\sigma^2}{2n}$. El estimador antitético es mejor si y solo si $\rho<0$, y la varianza se multiplica por $1+\rho$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-var-ant).** Las $n$ parejas son independientes entre sí, y cada pareja promediada $Z_i=\tfrac12(h(U_i)+h(1-U_i))$ tiene $\operatorname{Var}(Z_i)=\tfrac14\big(\sigma^2+\sigma^2+2\rho\sigma^2\big)=\tfrac{\sigma^2(1+\rho)}2$, porque $1-U$ tiene la misma ley que $U$ y por eso $\operatorname{Var}h(1-U)=\sigma^2$. Entonces $\operatorname{Var}(\hat\theta_{\text{ant}})=\operatorname{Var}(Z_i)/n$. $\blacksquare$

∎

Falta saber cuándo $\rho<0$. Si $h$ es creciente, $h(U)$ es grande cuando $U$ es grande y $h(1-U)$ es chica, y al revés: es natural que la correlación sea negativa. La demostración usa una desigualdad con nombre de dos matemáticos.

**Lema 9.3** (desigualdad de Chebyshev para la covarianza). Si $f,g:[0,1]\to\mathbb R$ son acotadas y las dos son no decrecientes (o las dos no crecientes), y $U\sim U(0,1)$, entonces $E[f(U)g(U)]\ge E[f(U)]\,E[g(U)]$. Si una es no decreciente y la otra no creciente, la desigualdad se invierte.

**Demostración · [Lema 9.3](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-chebyshev).** Sea $V$ otra uniforme independiente de $U$. Como $f$ y $g$ crecen juntas, los factores $f(U)-f(V)$ y $g(U)-g(V)$ tienen siempre el mismo signo, y su producto es $\ge0$. Al tomar esperanza, $0\le E[(f(U)-f(V))(g(U)-g(V))]=2E[fg]-2E[f]E[g]$, que es la desigualdad. Si $g$ decrece, se aplica lo anterior a $f$ y $-g$. $\blacksquare$

∎

Con una sola uniforme basta, pero las simulaciones usan muchas: una partida del jugador consume tantas uniformes como apuestas. Hace falta la versión para varias coordenadas, que se llama desigualdad de Harris.

**Proposición 9.4** (desigualdad de Harris). Sea $U=(U_1,\dots,U_d)$ con coordenadas independientes $U(0,1)$, y $f,g$ acotadas y no decrecientes en cada coordenada (con las demás fijas). Entonces $\operatorname{Cov}\big(f(U),g(U)\big)\ge0$.

**Demostración · [Proposición 9.4](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-harris).** Por inducción en $d$. El caso $d=1$ es [Lema 9.3](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-chebyshev). Para $d>1$, condiciona en $(U_1,\dots,U_{d-1})=u$: con $u$ fija, $f(u,\cdot)$ y $g(u,\cdot)$ son no decrecientes en la última coordenada, y el lema da $E[fg\mid u]\ge E[f\mid u]\,E[g\mid u]=:F(u)G(u)$. Las funciones $F$ y $G$ son no decrecientes en cada una de las $d-1$ coordenadas (un promedio de funciones no decrecientes lo es), así que la hipótesis de inducción da $E[FG]\ge E[F]\,E[G]=E[f]\,E[g]$. Juntando, $E[fg]=E\big[E[fg\mid u]\big]\ge E[FG]\ge E[f]E[g]$. $\blacksquare$

∎

**Corolario 9.5** (las antitéticas nunca hacen daño con una $h$ monótona). Si $h$ es acotada y no decreciente (o no creciente) en cada una de sus $d$ coordenadas, entonces $\operatorname{Cov}\big(h(U),h(1-U)\big)\le0$ para $U=(U_1,\dots,U_d)$ con $1-U=(1-U_1,\dots,1-U_d)$, y por tanto $\rho\le0$: el estimador antitético tiene varianza menor o igual que la de $2n$ evaluaciones independientes.

**Demostración · [Corolario 9.5](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-ant-monotona).** Sea $f=h$ y $g(u)=-h(1-u)$. Si $h$ es no decreciente en cada coordenada, $h(1-u)$ es no creciente y $g$ es no decreciente en cada coordenada, así que [Proposición 9.4](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-harris) da $\operatorname{Cov}(h(U),-h(1-U))\ge0$, que es el resultado. El caso no creciente es igual con $f=-h$. (La hipótesis «acotada» se relaja a «de cuadrado integrable» truncando $h$ y pasando al límite.) $\blacksquare$

∎

**Ejemplo 9.6** ($E(e^U)=e-1$). Con $h(u)=e^u$ (creciente), $\sigma^2=0{,}2420$ y $\operatorname{Cov}(e^U,e^{1-U})=e-(e-1)^2=-0{,}2342$, así que $\rho=-0{,}9677$ y la pareja promediada tiene varianza $\sigma^2(1+\rho)/2=0{,}003912$ contra $\sigma^2/2=0{,}1210$: **la varianza se divide entre 31**. Con una $h$ no monótona se invierte: con $h(u)=(u-\tfrac12)^2$, $h(1-u)=h(u)$, $\rho=+1$ y la varianza de la pareja es el doble. Con $\operatorname{sen}(2\pi u)$, tampoco monótona, $h(1-u)=-h(u)$, $\rho=-1$ y la varianza es cero: la monotonía es suficiente, no necesaria. El laboratorio lo muestra.

*Diagrama: **Variables antitéticas.** A la izquierda, el algoritmo: de cada $u$ salen dos evaluaciones, $h(u)$ y $h(1-u)$, que se promedian; con $n$ parejas se promedian las $n$ medias. A la derecha, $h(u)=e^u$ con una pareja $u$ y $1-u$ marcada: los dos puntos caen a lados opuestos de la media $\theta=e-1$, y su promedio queda mucho más cerca que el de dos puntos independientes.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-2))

> **Laboratorio interactivo: Antitéticas: empareja u con 1 − u y mira la varianza bajar con una función monótona y subir con una que no lo es**
>
> El laboratorio elige una función $h$ (cuatro monótonas y dos que no lo son) y repite, con semilla, 400 experimentos de 100 evaluaciones: uno con uniformes independientes y otro con 50 parejas $(u,1-u)$. La primera gráfica es el diagrama de dispersión de $h(U)$ contra $h(1-U)$ (la correlación $\rho$ es su forma); la segunda, los histogramas de las dos estimaciones. La lectura da $\rho$, las dos varianzas observadas y el factor $1+\rho$ de [(9.1)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-ant). ¿Para cuál de las funciones sube la varianza? ¿Y cuál se cancela por completo?
>
> Arriba, cada punto es un par (h(U), h(1 − U)): si baja hacia la derecha, las dos evaluaciones se compensan (ρ < 0). Abajo, 400 experimentos con el mismo presupuesto de n evaluaciones: n independientes, o n/2 parejas. La varianza de las parejas es la de las independientes por 1 + ρ.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-lab-3

**El jugador, otra vez.** Una partida es función de las uniformes $U_1,U_2,\dots$ (la apuesta $k$ se gana si $U_k<p$). Entre más grande es cada $U_k$, más abajo queda el saldo, así que $\mathbf 1\{\text{ruina}\}$ es **no decreciente en cada uniforme** (se trunca a las primeras $M$ apuestas y $M\to\infty$ por convergencia monótona) y el corolario se aplica. La pareja usa $U_k$ para un jugador y $1-U_k$ para otro: cuando uno tiene una racha de victorias, el otro tiene una de derrotas. Con $10^6$ parejas (semilla 2026), $\rho=-0{,}349$: la varianza se multiplica por $0{,}651$ y con $n=1\,000$ partidas (500 parejas) baja de $1{,}917\times10^{-4}$ a $1{,}249\times10^{-4}$, error estándar $0{,}0112$ en lugar de $0{,}0138$. Es una mejora modesta, porque el camino depende de cientos de uniformes, pero es gratis.

## Variables de control y el coeficiente óptimo

> **Imagínalo así.** Un panadero pesa 30 panes, pero también anotó la harina de cada tanda, cuyo promedio conoce de antemano. Si en sus 30 panes la harina salió más abundante que ese promedio, es probable que los panes pesen de más, y corrige a la baja. Lo que se conoce sirve para descontar lo que se pasó el azar.

Se quiere $\theta=E(Y)$ y se tiene, simulada en las mismas corridas, otra cantidad $C$ cuya media $\mu_C=E(C)$ **se conoce exactamente**. Una **variable de control** (*control variate*) es esa $C$. Para cualquier número $c$ el estimador

$$
Y_c=Y+c\,(C-\mu_C)\tag{9.2}
$$

es insesgado, porque $E(C-\mu_C)=0$. Se promedia $Y_c$ sobre $n$ corridas. Lo que importa es qué $c$ minimiza la varianza.

**Teorema 9.7** (el coeficiente óptimo y la varianza que queda). Sea $\operatorname{Var}(C)>0$. Entonces $\operatorname{Var}(Y_c)=\operatorname{Var}(Y)+2c\operatorname{Cov}(Y,C)+c^2\operatorname{Var}(C)$ es una parábola en $c$ con mínimo en

$$
c^*=-\frac{\operatorname{Cov}(Y,C)}{\operatorname{Var}(C)},\tag{9.3}
$$

y el valor mínimo es $\operatorname{Var}(Y_{c^*})=(1-\rho^2)\operatorname{Var}(Y)$, con $\rho=\operatorname{Corr}(Y,C)$.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-control).** La fórmula de la varianza es la de la suma, con $\operatorname{Var}(c\,C)=c^2\operatorname{Var}(C)$ y la covarianza cruzada $2c\operatorname{Cov}(Y,C)$; no importa la constante $-c\mu_C$. Como el coeficiente de $c^2$ es positivo, la parábola abre hacia arriba y su mínimo está donde la derivada se anula: $2\operatorname{Cov}(Y,C)+2c\operatorname{Var}(C)=0$, que da [(9.3)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-cstar). Al sustituir, $\operatorname{Var}(Y_{c^*})=\operatorname{Var}(Y)-\operatorname{Cov}(Y,C)^2/\operatorname{Var}(C)=\operatorname{Var}(Y)\big(1-\rho^2\big)$. $\blacksquare$

∎

**La correlación es el capital.** Con $|\rho|=0{,}9$ la varianza se divide entre 5; con $0{,}99$, entre 50; con $0{,}3$ apenas se ahorra un 9 %. El signo no importa, porque $c^*$ lo absorbe. Con $c=2c^*$ la parábola vuelve al valor sin control.

**En la práctica $c^*$ no se conoce**: se estima con la misma muestra, $\hat c=-\hat S_{YC}/\hat S_C^2$, la pendiente de la regresión de $Y$ sobre $C$ con signo cambiado. Eso introduce un sesgo del orden $1/n$, despreciable frente al error $1/\sqrt n$. Una forma limpia de verlo es la **regresión**: el estimador controlado es el valor ajustado de la recta de $Y$ sobre $C$ en $C=\mu_C$, y su error estándar sale de los residuos. Con varias variables de control, es la regresión múltiple.

**Ejemplo 9.8** (una cola vacía al abrir). En el centro de atención con un cajero (utilización $0{,}8$), sea $Y$ la **espera media de los primeros 50 clientes** del día con el centro vacío, sin fórmula cerrada sencilla. La espera sigue la recursión de Lindley del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html), $W_{k+1}=\max(0,W_k+S_k-A_{k+1})$. Una variable de control natural es $C=\frac1{50}\sum_k(S_k-A_{k+1})$, el paseo **sin el máximo**, de media exacta $\mu_C=4-5=-1$ minuto. Con $2\times10^6$ réplicas (semilla 2026): $E(Y)=10{,}17$ minutos, desviación $8{,}00$, $\rho=0{,}730$ y una varianza que queda en $1-\rho^2=0{,}467$: 2,1 veces menos réplicas. El $c^*$ es **estimado**: con 20 000 réplicas sale $-6{,}30$ (el de la figura) y con los dos millones $-6{,}45$, y el de los laboratorios cambia con sus réplicas. La correlación no es mayor porque el máximo rompe la relación lineal cuando la cola se vacía.

*Diagrama: **La variable de control.** A la izquierda, 300 réplicas del centro de atención: la espera media de los primeros 50 clientes ($Y$) contra su variable de control $C$, con la recta de regresión; $\mu_C=-1$ es la línea vertical punteada, y el punto de la recta sobre ella es el estimador controlado. A la derecha, la varianza del estimador $Y_c$ en función de $c$ (una parábola) con su mínimo en $c^*=-6{,}30$ y la varianza sin control ($c=0$) como línea.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-3))

> **Laboratorio interactivo: El coeficiente óptimo: mueve c en la variable de control y mira la varianza del estimador trazar una parábola con su mínimo en c***
>
> El laboratorio simula, con semilla, 2 000 réplicas de la espera media de los primeros 50 clientes del centro con un cajero y de su variable de control $C$. La primera gráfica es el diagrama de dispersión de $Y$ contra $C$; la segunda, la varianza muestral de $Y+c(C+1)$ contra $c$: una parábola con el mínimo marcado en $\hat c^*$. Mueves $c$ con el deslizador o con un clic en la gráfica; la lectura da la media controlada con su intervalo del 95 %, la varianza de cada estimador y el cociente con el estimador sin control. ¿Qué $c$ deja la varianza igual a la sin control, y cuánto vale entonces el estimador?
>
> Cada réplica simula los primeros 50 clientes del centro con un cajero (λ = 12, μ = 15 por hora, vacío al abrir). Y es su espera media; C es el promedio de (servicio − tiempo entre llegadas) de esos 50 clientes, cuya media exacta es −1. El estimador controlado es Y + c (C + 1). La parábola es su varianza muestral en función de c: arrastra el punto o haz clic sobre ella.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-lab-4

## Reducción de varianza por condicionamiento: la varianza total trabaja a favor

> **Imagínalo así.** Para el ingreso medio de una ciudad se puede preguntar a personas al azar (cada una trae su ruido) o consultar una tabla confiable del ingreso medio por barrio, que ya promedió el ruido de cada barrio: solo queda la variación entre barrios.

Si una parte del problema se calcula a mano, se calcula y solo se simula el resto. Sea $Y$ lo que se simularía y $X$ el pedazo de la simulación que se hace antes de detenerse. El **estimador por condicionamiento** (*conditional Monte Carlo*, o de Rao-Blackwell) usa $E(Y\mid X)$ en vez de $Y$.

**Teorema 9.9** (condicionar nunca aumenta la varianza). Si $E(Y^2)<\infty$, entonces $E\big[E(Y\mid X)\big]=E(Y)$ y

$$
\operatorname{Var}(Y)=E\big[\operatorname{Var}(Y\mid X)\big]+\operatorname{Var}\big(E(Y\mid X)\big)\ \ge\ \operatorname{Var}\big(E(Y\mid X)\big).\tag{9.4}
$$

Así, $E(Y\mid X)$ es un estimador insesgado de $\theta=E(Y)$ con varianza menor o igual que la de $Y$, y la mejora es exactamente $E[\operatorname{Var}(Y\mid X)]$, la variación de $Y$ que $X$ no explica.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-condicionamiento).** La primera igualdad es la ley de la esperanza total (la esperanza condicional está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/04-esperanza-condicional.html)). Para la segunda, escribe $Y-\theta=(Y-m(X))+(m(X)-\theta)$ con $m(X)=E(Y\mid X)$ y eleva al cuadrado. El término cruzado vale $2E\big[(m(X)-\theta)\,E(Y-m(X)\mid X)\big]=0$, porque $E(Y-m(X)\mid X)=0$. Queda $E[(Y-m(X))^2]+E[(m(X)-\theta)^2]$, y el primero es $E[\operatorname{Var}(Y\mid X)]$. Los dos términos son no negativos, y de ahí la desigualdad. $\blacksquare$

∎

Hay un precio: calcular $E(Y\mid X)$ debe costar poco, y no siempre se puede. Cuando se puede, el ahorro es grande y el costo baja también, porque se simula solo $X$.

**El jugador.** Se simulan solo las primeras $k$ apuestas. Si el jugador ya se arruinó o ganó, $Y$ está decidido; si no, está en un saldo $s$ con $0<s<20$ y, por la propiedad de Markov, lo que falta es una partida nueva desde $s$, cuya probabilidad de ruina es la fórmula de la ruina ([Procesos estocásticos, cap. 6](https://aaramirez.github.io/mate-procesos-estocasticos/06-cadenas-de-markov.html)),

$$
r(s)=\frac{(q/p)^s-(q/p)^{20}}{1-(q/p)^{20}},\qquad q/p=\tfrac{10}9,\qquad r(0)=1,\ r(20)=0.\tag{9.5}
$$

Con $X=(\xi_1,\dots,\xi_k)$ y $S_{k\wedge\tau}$ el saldo a la apuesta $k$ (detenido en la absorción), $E(Y\mid X)=r(S_{k\wedge\tau})$. El estimador $\frac1n\sum_i r\big(S^{(i)}_{k\wedge\tau}\big)$ tiene varianza **exacta** calculable con la distribución de $S_{k\wedge\tau}$ (una recursión de $k$ pasos sobre 21 estados). Con $k=10$ es $0{,}01841$ por partida contra $0{,}1917$ del directo: **se divide entre 10,4**, con error estándar $0{,}0043$ para $n=1\,000$, y cada partida cuesta 10 apuestas, no 92.

*Diagrama: **Condicionamiento.** A la izquierda, una partida del jugador cortada en la apuesta $k=10$: el saldo $s$ de ese momento entra en la fórmula de la ruina $r(s)$ y esa es la cifra que se promedia, en lugar del 0 o el 1 de cómo terminó. A la derecha, la varianza por partida del estimador condicionado contra $k$ (exacta): $0{,}0018$ con $k=1$, $0{,}018$ con $k=10$, $0{,}038$ con $k=20$, y tiende a $0{,}1917$, la del directo, cuando $k$ crece.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-4))

| $k$ (apuestas simuladas) | 1 | 5 | 10 | 20 | 40 | 60 |
|---|---|---|---|---|---|---|
| varianza por partida de $r(S_{k\wedge\tau})$ | 0,00175 | 0,00895 | 0,01841 | 0,03819 | 0,07420 | 0,10240 |
| cociente con el directo (0,1917) | 0,009 | 0,047 | 0,096 | 0,199 | 0,387 | 0,534 |

La tabla muestra el dial: cuanto menos se simula antes de pasar a la fórmula, menos varianza y menos costo. Con $k=0$ se obtiene el valor exacto: la técnica solo sirve donde la fórmula no cubre todo el problema.

**Observación 9.10** (control y condicionamiento no son lo mismo). Con la martingala $C=(q/p)^{S_{k\wedge\tau}}$ ([cap. 10 de Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/10-martingalas.html)), $r(S_{k\wedge\tau})$ es afín en $C$, y el estimador controlado óptimo es $Y-r(S_{k\wedge\tau})+\theta$, con varianza $E[\operatorname{Var}(Y\mid X)]$: justo la que el condicionamiento **descarta** ($0{,}173$ con $k=10$). El control resta la parte explicada; el condicionamiento reemplaza a $Y$ por ella. Cuando $\rho^2=\operatorname{Var}(m(X))/\operatorname{Var}(Y)$ es chico, como aquí ($0{,}096$), conviene el condicionamiento; cuando es cercano a 1, el control no exige calcular $m$ en forma cerrada.

La misma idea con otro nombre aparece en el [cap. 11](https://aaramirez.github.io/mate-simulacion/11-gibbs-y-mas.html): promediar la condicional completa en lugar de la muestra de Gibbs.

## Muestreo estratificado y la asignación óptima

> **Imagínalo así.** Una encuesta con demasiados jóvenes por mala suerte se equivoca aunque la muestra sea grande. La salida clásica es fijar de antemano cuántos de cada grupo se entrevistan, según su peso: el azar elige quién, no de qué grupo.

Se parte el espacio en $K$ **estratos** (*strata*) $A_1,\dots,A_K$ con probabilidades conocidas $p_i=P(X\in A_i)$. Dentro del estrato $i$, $Y$ tiene media $\mu_i$ y varianza $\sigma_i^2$, de modo que $\theta=\sum_ip_i\mu_i$. Se hacen $n_i$ simulaciones **dentro** de cada estrato (generando $X$ condicionada a $A_i$), con $\sum n_i=n$ fijo, y el estimador es

$$
\hat\theta_{\text{est}}=\sum_{i=1}^Kp_i\,\bar Y_i,\qquad \operatorname{Var}(\hat\theta_{\text{est}})=\sum_{i=1}^K\frac{p_i^2\,\sigma_i^2}{n_i}.\tag{9.6}
$$

Es insesgado ($E\bar Y_i=\mu_i$). Con una uniforme $U$, un estrato es un intervalo $[a,b)$ y se genera $a+(b-a)V$ con $V\sim U(0,1)$.

**Teorema 9.11** (la asignación proporcional nunca es peor). Con $n_i=np_i$ (la asignación **proporcional**, *proportional allocation*), $\operatorname{Var}(\hat\theta_{\text{est}})=\frac1n\sum_ip_i\sigma_i^2\le\frac{\sigma^2}n$, donde $\sigma^2=\operatorname{Var}(Y)$ es la del muestreo simple, con igualdad si y solo si todas las medias $\mu_i$ son iguales.

**Demostración · [Teorema 9.11](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-proporcional).** Con $n_i=np_i$, [(9.6)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-est) da $\sum p_i^2\sigma_i^2/(np_i)=\frac1n\sum p_i\sigma_i^2$. Por la varianza total [(9.4)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-varianza-total) aplicada a la variable «estrato» $I$ (con $P(I=i)=p_i$), $\sigma^2=E[\operatorname{Var}(Y\mid I)]+\operatorname{Var}(E(Y\mid I))=\sum p_i\sigma_i^2+\sum p_i(\mu_i-\theta)^2$. El segundo sumando es $\ge0$ y vale cero solo si todos los $\mu_i$ coinciden con $\theta$. $\blacksquare$

∎

La varianza que se elimina es la **entre** estratos, $\sum p_i(\mu_i-\theta)^2$; la que queda es la de **dentro**. Se gana cuando los estratos separan valores distintos de $Y$. Si además se sabe qué estratos varían más, conviene gastar más simulaciones en ellos, con la **asignación de Neyman** (*optimal allocation*):

**Teorema 9.12** (asignación de Neyman). Entre todas las asignaciones $n_1+\dots+n_K=n$ (reales positivas), la varianza [(9.6)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-est) se minimiza con $n_i=n\,\dfrac{p_i\sigma_i}{\sum_jp_j\sigma_j}$, y vale entonces $\dfrac1n\Big(\sum_ip_i\sigma_i\Big)^2$, que no supera a la de la asignación proporcional.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-neyman).** Por la desigualdad de Cauchy-Schwarz con los vectores $\big(p_i\sigma_i/\sqrt{n_i}\big)_i$ y $\big(\sqrt{n_i}\big)_i$,

$$
\Big(\sum_ip_i\sigma_i\Big)^2\le\Big(\sum_i\frac{p_i^2\sigma_i^2}{n_i}\Big)\Big(\sum_in_i\Big)=n\operatorname{Var}(\hat\theta_{\text{est}}),
$$

con igualdad si y solo si los dos vectores son proporcionales, es decir, $p_i\sigma_i/\sqrt{n_i}=\kappa\sqrt{n_i}$, o $n_i\propto p_i\sigma_i$. Con esa asignación el mínimo es $\frac1n(\sum p_i\sigma_i)^2$. Y como Cauchy-Schwarz o la desigualdad de Jensen dan $(\sum p_i\sigma_i)^2\le\sum p_i\sigma_i^2$ (la media del cuadrado es mayor que el cuadrado de la media, con pesos $p_i$), la de Neyman no supera a la proporcional. $\blacksquare$

∎

Las $\sigma_i$ no se conocen y se estiman con una **prueba piloto** (*pilot run*: unas decenas de simulaciones por estrato), y los $n_i$ se redondean (con $n_i\ge2$ para estimar la varianza dentro del estrato). Si algún $\sigma_i=0$, se le asigna el mínimo (2) y el resultado no cambia.

**Ejemplo 9.13** (las llamadas del día, por hora). La intensidad del día de 8 a 20 h, la de [Procesos estocásticos, cap. 4](https://aaramirez.github.io/mate-procesos-estocasticos/04-poisson-compuesto-y-no-homogeneo.html) que el [cap. 6](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html) simula por adelgazamiento, es $\lambda(t)=6+10e^{-(t-10)^2/2}+8e^{-(t-17)^2/2}$ llamadas por hora, con dos picos, y el promedio de llamadas es $m(8,20)=116{,}52$. Como integral de Monte Carlo, $m=E\,h(U)$ con $h(u)=12\,\lambda(8+12u)$, de varianza $1\,501{,}0$: con $n=1\,000$ el error estándar es $1{,}23$ llamadas. Los estratos naturales son las horas. Con $K$ estratos iguales, $n\operatorname{Var}$ baja de $1\,501$ a $935$ ($K=4$), $137{,}0$ ($K=12$) y $35{,}4$ ($K=24$) con asignación proporcional, y a $903$, $106{,}0$ y $25{,}3$ con la de Neyman. Con $K=12$ y $n=1\,000$ el error estándar es $0{,}370$ y $0{,}326$, contra $1{,}23$. Con pocos estratos casi no se gana, porque los dos picos quedan dentro de un mismo estrato.

*Diagrama: **Muestreo estratificado.** A la izquierda, el algoritmo: partir $[0,1]$ en $K$ estratos con sus pesos, fijar $n_i$ (proporcional o de Neyman con una prueba piloto), generar $n_i$ puntos dentro de cada estrato, promediar por estrato y combinar con los pesos $p_i$. A la derecha, la intensidad $\lambda(t)$ del día partida en 12 estratos de una hora, con los puntos de una muestra de 36 (proporcional: 3 por estrato) y la media de cada estrato.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-5))

Con dimensión $d$ los estratos de una rejilla son $K^d$ y el método se vuelve impracticable: la salida es el **hipercubo latino** (*Latin hypercube sampling*) y los puntos de baja discrepancia de la última sección.

> **Laboratorio interactivo: Estratificado: divide [0, 1] en estratos, mueve la asignación de muestras y compara la proporcional con la óptima**
>
> El laboratorio estima $m(8,20)=116{,}52$ como $E\,h(U)$, con $h(u)=12\lambda(8+12u)$ y $n$ evaluaciones repartidas en $K$ estratos iguales. El deslizador de la asignación va de la proporcional ($n_i\propto p_i$) a la de Neyman ($n_i\propto p_i\sigma_i$) y más allá (se sobrecarga a los estratos de alta varianza). La primera gráfica muestra la función con los estratos, los puntos de una muestra y la media de cada estrato; la segunda, los histogramas de 400 estimaciones del método simple y del estratificado. La lectura da la varianza exacta de cada asignación. ¿Con cuántos estratos la ganancia de Neyman sobre la proporcional se vuelve apreciable?
>
> Se estima el número esperado de llamadas del día, m(8, 20) = 116,52, como E h(U). Los estratos son tramos iguales de la jornada. Con asignación 0 cada estrato recibe n/K puntos; con 1, se reparte proporcional a la desviación de h dentro del estrato (Neyman); por encima de 1 se castiga de más a los estratos tranquilos. Los puntos de la primera gráfica son una muestra de la asignación elegida.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-lab-5

## Muestreo por importancia: cambiar la medida para ver los eventos raros

> **Imagínalo así.** Para saber cuántas personas miden más de 2 metros no sirve preguntar a mil al azar: casi nadie lo es. Es más eficiente ir a una cancha de baloncesto y corregir el conteo por lo poco representativa que es. Se muestrea donde está la acción y se paga con un peso.

Para estimar $\theta=E_f[h(X)]=\int h(x)f(x)\,dx$ con $f$ la densidad de $X$, se puede muestrear de **otra** densidad $g$ y reponderar:

$$
\theta=\int h(x)\frac{f(x)}{g(x)}\,g(x)\,dx=E_g\big[h(X)\,w(X)\big],\qquad w=\frac fg,\tag{9.7}
$$

siempre que $g(x)>0$ donde $h(x)f(x)\ne0$. El **estimador de importancia** (*importance sampling*) es $\hat\theta_{\text{imp}}=\frac1n\sum h(X_i)w(X_i)$ con $X_i\sim g$ (la **densidad de propuesta**, *proposal density*) y $w$ el **peso**. Es insesgado por la propia [(9.7)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-is). Su varianza es $\frac1n\big(E_g[h^2w^2]-\theta^2\big)$ y puede ser mucho menor... o infinita: todo está en elegir $g$.

**Teorema 9.14** (la densidad de varianza cero). Si $h\ge0$ y $\theta>0$, la densidad $g^*(x)=h(x)f(x)/\theta$ da un estimador de varianza cero: $h(X)w(X)=\theta$ para todo $X\sim g^*$. En general, para cualquier $g$, $E_g[h^2w^2]\ge\big(E_f|h|\big)^2$, con igualdad para $g\propto|h|f$.

**Demostración · [Teorema 9.14](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-importancia).** Con $g^*$, $w=f/g^*=\theta/h$, así que $hw=\theta$ constante y la varianza es cero. La cota: por la desigualdad de Jensen con $\varphi(t)=t^2$, $E_g[h^2w^2]\ge\big(E_g|hw|\big)^2=\big(\int|h|f\big)^2=(E_f|h|)^2$, y la igualdad ocurre si $|h|w$ es constante $g$-casi seguro, o sea $g\propto|h|f$. $\blacksquare$

∎

La $g^*$ no se puede usar (pide conocer $\theta$), pero guía: **que $g$ se parezca a $|h|f$**, con masa donde $h$ es grande y $f$ no es despreciable. Y advierte: una $g$ de colas más livianas que $|h|f$ da pesos enormes en la cola y **varianza infinita**.

**Ejemplo 9.15** ($P(Z>5)$ y $P(Z>3)$). Sea $Z\sim N(0,1)$ y $\theta=P(Z>a)$. Para $a=5$, $\theta=2{,}8665\times10^{-7}$: con 1 000 simulaciones el error relativo del directo es $59$, y con 100 000 de semilla 2026 no cae **ni un** punto. Con la propuesta $g=N(\mu,1)$, $w(x)=\varphi(x)/\varphi(x-\mu)=e^{-\mu x+\mu^2/2}$, y el segundo momento sale completando el cuadrado:

$$
E_g[h^2w^2]=\int_a^\infty\frac{\varphi(x)^2}{\varphi(x-\mu)}\,dx=\int_a^\infty\frac{e^{-(x+\mu)^2/2+\mu^2}}{\sqrt{2\pi}}\,dx=e^{\mu^2}\,\bar\Phi(a+\mu),\tag{9.8}
$$

con $\bar\Phi=1-\Phi$, de modo que $\operatorname{Var}(\hat\theta_{\text{imp}})=\frac1n\big(e^{\mu^2}\bar\Phi(a+\mu)-\bar\Phi(a)^2\big)$. Para $a=5$ se minimiza en $\mu\approx5{,}10$, y con $\mu=5$ el error relativo con $n=1\,000$ es $0{,}0753$: **la varianza baja unas $6\times10^5$ veces**. Para $a=3$ ($\theta=1{,}3499\times10^{-3}$) el directo tiene error relativo $0{,}86$ y $\mu=3$ lo lleva a $0{,}058$ (un factor 218). La práctica del capítulo lo corre.

*Diagrama: **Muestreo por importancia.** A la izquierda, el algoritmo: simular de la propuesta $g$ en lugar de $f$, calcular el peso $w=f/g$ en cada punto y promediar $h\cdot w$. A la derecha, el caso $P(Z>5)$: la densidad objetivo $N(0,1)$ (el umbral 5 queda a la derecha de todo su dibujo), la propuesta $N(5,1)$, y debajo el peso $w(x)=e^{-5x+12{,}5}$, que vale $e^{-12{,}5}=3{,}7\times10^{-6}$ en el umbral y baja de ahí.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-6))

*Diagrama: **El error depende de a dónde se corre la propuesta.** Error relativo del estimador de importancia con $n=1\,000$ contra la media $\mu$ de la propuesta $N(\mu,1)$, en escala logarítmica, para $P(Z>5)$ (morado) y $P(Z>3)$ (verde). Cada curva baja hasta un mínimo cerca del umbral ($\mu\approx5{,}10$ y $3{,}16$) y vuelve a subir: correr de más es tan malo como quedarse corto, y el error relativo del método directo (líneas punteadas) queda muy arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-7))

> **Laboratorio interactivo: Muestreo por importancia: mueve la media de la densidad de propuesta y mira la varianza del estimador de una cola lejana bajar y volver a subir**
>
> El laboratorio estima $P(Z>a)$ (el umbral $a$ de 3 a 6) con $n$ simulaciones, con semilla, de la propuesta $N(\mu,1)$. La primera gráfica dibuja la densidad objetivo, la propuesta y el umbral; la segunda, el error relativo exacto del estimador contra $\mu$ (fórmula [(9.8)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-segundo)) y el $\mu$ elegido; la tercera, el histograma de 300 repeticiones del estimador contra el valor verdadero. La lectura da la estimación con su intervalo, el número de puntos que caen sobre el umbral y el **tamaño efectivo** de la muestra (*effective sample size*, que el [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html) usa para las cadenas) $(\sum w)^2/\sum w^2$. ¿Qué pasa con $\mu=0$ (el método directo)? ¿Y con $\mu=7$?
>
> Arriba, la densidad que se quiere (N(0, 1)) y la de la que se simula. En el medio, el error relativo exacto √(Var/n)/θ del estimador: baja hasta un mínimo cerca del umbral y vuelve a subir. Abajo, 300 repeticiones del estimador con n simulaciones, divididas por el valor verdadero: la barra más angosta es el mejor μ. Con μ = 0 es el método directo (la propuesta es la objetivo). Con n = 10 000 el cálculo tarda un instante.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-lab-2

**El jugador con la ruleta cambiada.** Se simula con las probabilidades intercambiadas: gana cada apuesta con $q=20/38$ (la medida $Q$). La razón de verosimilitud de una partida con $u$ victorias y $d$ derrotas es $\dfrac{p^uq^d}{q^up^d}=(p/q)^{u-d}$ y depende solo del saldo final: vale $(q/p)^{10}=2{,}868$ si termina en ruina y $(p/q)^{10}=0{,}3487$ si termina en 20. Hay una trampa que enseña: estimar la ruina directamente, $E_Q\big[(q/p)^{10}\mathbf 1\{\text{ruina}\}\big]$, **empeora** la varianza (de $0{,}1917$ a $1{,}577$ por partida), porque la ruina no es un evento raro sino el más probable. El raro es **ganar** ($0{,}2585$ bajo $P$). Como $\theta=1-P(\text{gana})$, se estima el complemento:

$$
\hat\theta_{\text{imp}}=1-\frac1n\sum_{i=1}^n(p/q)^{10}\,\mathbf 1\{\text{gana la partida }i\},\qquad \text{partidas simuladas bajo }Q.\tag{9.9}
$$

Bajo $Q$ el jugador gana con probabilidad $0{,}7415$ (por la simetría del camino), así que $\mathbf 1\{\text{gana}\}$ es una Bernoulli de esa probabilidad y la varianza por partida es $0{,}3487^2\cdot0{,}7415\cdot0{,}2585=0{,}02331$: **8,2 veces menos** que la del directo; con $n=1\,000$, error estándar $0{,}0048$. Los pesos son solo dos valores, y por eso no hay pesos descontrolados.

*Diagrama: **Cuatro estimadores de la misma ruina.** Error estándar con $n=1\,000$ partidas del jugador, exacto salvo las antitéticas (simuladas con $10^6$ parejas): directo $0{,}0138$, antitéticas $0{,}0112$, importancia $0{,}0048$ y condicionamiento con $k=10$ apuestas $0{,}0043$. A la derecha, el cociente de varianzas con el directo (1; 0,651; 0,122; 0,096) y la fila del costo en apuestas simuladas por partida (92; 92; 92; 10).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-8))

> **Laboratorio interactivo: Cuatro estimadores de la misma probabilidad de ruina: compara el error de cada técnica con el mismo número de simulaciones**
>
> El laboratorio simula, con semilla, partidas del jugador y estima la ruina (0,7415) por los cuatro caminos con $n$ partidas cada uno: directo, antitéticas (parejas con $U$ y $1-U$), condicionamiento (se simulan $k$ apuestas y se evalúa $r(s)$) e importancia (ruleta con $p$ y $q$ intercambiadas, con el peso [(9.9)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-is-jugador)). Repite el experimento 300 veces y dibuja, en cuatro filas, los histogramas de las estimaciones sobre la línea de 0,7415. La lectura da la desviación observada de cada uno, la teórica, y el factor de ahorro en simulaciones respecto al directo. ¿Qué $k$ hace que el condicionamiento deje de ganarle a la importancia?
>
> Cada experimento hace n partidas del jugador (empieza con 10, se retira con 0 o 20, gana cada apuesta con 18/38) y estima la probabilidad de ruina. Las cuatro filas usan el mismo n: directo, antitéticas (n/2 parejas con U y 1 − U), condicionamiento (se simulan k apuestas y se evalúa la fórmula de la ruina desde el saldo) e importancia (ruleta con p y q intercambiadas, ruina = 1 − 0,3487 · 1{gana}). El histograma más angosto es el mejor estimador.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-lab-1

### Práctica (en la terminal): Estima P(Z > 5) con Monte Carlo directo y con muestreo por importancia desplazando la media a 5, y compara con la cola exacta de scipy.stats.norm

Vas a estimar $P(Z>5)=2{,}8665\times10^{-7}$ con simulación directa, con muestreo por importancia (propuesta $N(5,1)$) y a barrer la media de la propuesta. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `cola_importancia.py` en la carpeta.

```
"""P(Z > 5) para Z normal estándar: Monte Carlo directo y muestreo por importancia con propuesta N(mu, 1).
Uso: python cola_importancia.py   (en la carpeta simulacion, con el entorno activado; escribe cola_importancia.png)
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
A = 5.0
exacta = stats.norm.sf(A)
print(f"exacta  P(Z > {A:.0f}) = {exacta:.4e}")

# 1. Monte Carlo directo
for n in (1_000, 100_000):
    x = rng.standard_normal(n)
    aciertos = int((x > A).sum())
    print(f"directo n = {n:>7}: {aciertos} puntos sobre el umbral, estimación {aciertos / n:.4e}")

# 2. Muestreo por importancia: se simula de N(mu, 1) y se corrige con el peso w(x) = f(x) / g(x) = exp(-mu x + mu^2 / 2)
def importancia(mu, n, rng):
    x = rng.normal(mu, 1.0, n)
    y = (x > A) * np.exp(-mu * x + mu**2 / 2)
    return y.mean(), y.std(ddof=1) / np.sqrt(n), (x > A).mean()

est, ee, frac = importancia(5.0, 1_000, rng)
print(f"importancia mu = 5, n = 1000: {est:.4e} +- {ee:.2e}  (error relativo {abs(est - exacta) / exacta:.1%}; "
      f"{frac:.0%} de los puntos cae sobre el umbral)")
print(f"  intervalo del 95 %: [{est - 1.96 * ee:.3e}, {est + 1.96 * ee:.3e}]  contiene la exacta: {est - 1.96 * ee <= exacta <= est + 1.96 * ee}")

# 3. El error relativo exacto contra mu: Var = (exp(mu^2) * sf(A + mu) - sf(A)^2) / n
mus = np.linspace(0, 8, 321)
var = np.exp(mus**2) * stats.norm.sf(A + mus) - exacta**2
rel = np.sqrt(var / 1000) / exacta
j = int(np.argmin(rel))
print(f"error relativo teórico con n = 1000: mu = 0 -> {rel[0]:.1f}; mu = 5 -> {rel[200]:.4f}; mínimo en mu = {mus[j]:.2f} -> {rel[j]:.4f}")

# 4. Tres valores de mu, 200 repeticiones cada uno
print("   mu   media de 200 estimaciones   desviación observada   teórica")
for mu in (3.0, 5.0, 7.0):
    r = np.random.default_rng(2026)
    v = np.array([importancia(mu, 1000, r)[0] for _ in range(200)])
    teo = np.sqrt((np.exp(mu**2) * stats.norm.sf(A + mu) - exacta**2) / 1000)
    print(f"  {mu:>4.1f}   {v.mean():.4e}               {v.std(ddof=1):.3e}            {teo:.3e}")

# 5. Figura
fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
x = np.linspace(-4, 9, 500)
ejes[0].plot(x, stats.norm.pdf(x), label="objetivo N(0, 1)")
ejes[0].plot(x, stats.norm.pdf(x, 5, 1), label="propuesta N(5, 1)")
ejes[0].axvline(A, color="k", ls="--", lw=1, label="umbral 5")
ejes[0].set_xlabel("x")
ejes[0].legend()
ejes[1].semilogy(mus, rel)
ejes[1].axhline(rel[0], color="k", ls=":", lw=1, label="directo (mu = 0)")
ejes[1].set_xlabel("media mu de la propuesta")
ejes[1].set_ylabel("error relativo con n = 1000")
ejes[1].legend()
plt.tight_layout()
plt.savefig("cola_importancia.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python cola_importancia.py
```

**Qué observar:** el directo no ve **nunca** el evento: con 1 000 y con 100 000 simulaciones salen 0 puntos sobre el umbral y la estimación es 0. Con importancia y $\mu=5$, 1 000 simulaciones dan $2{,}76\times10^{-7}$ con error estándar $2{,}2\times10^{-8}$ (el intervalo del 95 % contiene la exacta, $2{,}8665\times10^{-7}$), y la mitad de los puntos cae sobre el umbral. El error relativo teórico con $n=1\,000$ es 59 con $\mu=0$, $0{,}0753$ con $\mu=5$ y su mínimo, $0{,}0751$, está en $\mu=5{,}10$. En 200 repeticiones, la desviación del estimador es $6{,}9\times10^{-8}$ con $\mu=3$, $1{,}8\times10^{-8}$ con $\mu=5$ y $6{,}0\times10^{-8}$ con $\mu=7$: baja y vuelve a subir. Si `plt.show()` abre una ventana, ciérrala: `cola_importancia.png` ya quedó guardado.

## Números aleatorios comunes para comparar dos sistemas

> **Imagínalo así.** Para saber si unas llantas nuevas frenan mejor que las viejas se prueban en la misma pista, el mismo día y con el mismo conductor. Si cada llanta se probara en un día distinto, la diferencia entre días (lluvia, temperatura) taparía la diferencia entre llantas. Probarlas en las mismas condiciones quita el ruido común.

Muchas veces no se quiere el valor de un sistema, sino **la diferencia entre dos**: ¿cuánto mejora la espera si se cambia la política? Sean $Y_A$ y $Y_B$ las salidas de los dos sistemas y $\Delta=E(Y_B)-E(Y_A)$. Para el estimador $\hat\Delta=\bar Y_B-\bar Y_A$ de $n$ réplicas,

$$
\operatorname{Var}(\hat\Delta)=\frac{\operatorname{Var}(Y_A)+\operatorname{Var}(Y_B)-2\operatorname{Cov}(Y_A,Y_B)}n .\tag{9.10}
$$

Con réplicas independientes la covarianza es cero. Si los dos sistemas se alimentan con **los mismos números aleatorios** (*common random numbers*, CRN), las salidas se mueven juntas, la covarianza es positiva y la varianza de la diferencia baja. Es una variable de control en que el control es el otro sistema.

**Proposición 9.16** (los números comunes no hacen daño si las dos salidas van en el mismo sentido). Sean $Y_A=h_A(U)$ y $Y_B=h_B(U)$ con $U=(U_1,\dots,U_d)$ de coordenadas independientes uniformes, ambas acotadas y no decrecientes (o ambas no crecientes) en cada coordenada. Entonces $\operatorname{Cov}(Y_A,Y_B)\ge0$, y la diferencia con los mismos $U$ tiene menos varianza que con $U$ independientes.

**Demostración · [Proposición 9.16](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-crn-signo).** La covarianza es no negativa por [Proposición 9.4](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-harris) con $f=h_A$ y $g=h_B$. Con aleatorios independientes la covarianza vale cero y [(9.10)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-crn) queda con $+0$ en lugar de $-2\operatorname{Cov}$. $\blacksquare$

∎

En una cola atendida en el orden de llegada (*first in, first out*, FIFO), el tiempo de un cliente en el sistema crece con cada tiempo de servicio y decrece con cada tiempo entre llegadas, para **cualquier** política: los dos sistemas son monótonos en el mismo sentido y la proposición se aplica si $S_k$ y $A_k$ salen por inversión de las mismas uniformes. Como $A_k$ crece con su uniforme y $S_k$ también, en las coordenadas de las llegadas ambas salidas decrecen: basta sustituir $U_i$ por $1-U_i$ en ellas (no cambia la ley) para que las dos queden no decrecientes en todas las coordenadas y Harris aplique. La receta: un flujo para llegadas y otro para servicios ([cap. 2](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html)), y el trabajo se asigna **al cliente $k$** (no al cajero ni al orden de los eventos). Si un sistema consume un número aleatorio de más, los flujos se desfasan y la correlación se pierde.

**Ejemplo 9.17** (A: un cajero rápido; B: dos cajeros). En el centro de atención, ¿es mejor **un** cajero que atiende al doble de rápido ($\mu=30$ por hora) o **dos** cajeros como los de siempre ($\mu=15$ cada uno, cola común)? En estado estacionario el tiempo medio en el sistema es $3{,}33$ minutos con el rápido y $4{,}76$ con los dos (el M/M/2 del hilo): una diferencia de $1{,}43$. Se simulan los primeros 200 clientes de un día con el centro vacío, con las mismas llegadas $A_k$ y el mismo trabajo $S_k$ del cliente $k$ (el rápido tarda $S_k/2$). Con 20 000 réplicas (semilla 2026), $\Delta=1{,}431\pm0{,}001$ minutos. Cada sistema tiene desviación $0{,}54$ y $0{,}56$ por réplica; con los mismos números la correlación es $0{,}960$ y con flujos independientes $0{,}000$. La desviación de la diferencia baja de $0{,}781$ a $0{,}157$: **la varianza se divide entre 24,6 y el intervalo se angosta 5 veces**. Con 30 réplicas el intervalo del 95 % es $1{,}47\pm0{,}052$ con CRN y $1{,}35\pm0{,}225$ con independientes (en 300 experimentos los dos cubren a $\Delta$, 94,7 % y 95,3 %, con ancho medio $0{,}059$ y $0{,}296$). Igualar a CRN con 30 réplicas cuesta unas $30\times24{,}6\approx740$ independientes.

*Diagrama: **Números aleatorios comunes.** A la izquierda, el flujo: las llegadas $A_k$ y los trabajos $S_k$ alimentan a los dos sistemas, y de las dos salidas se toma la diferencia. A la derecha, 200 réplicas del tiempo medio en el sistema, $Y_A$ contra $Y_B$: con números independientes la nube es redonda (correlación cercana a $0$), con números comunes se alinea sobre una recta (correlación $0{,}96$); la diferencia $Y_B-Y_A$ es la distancia a la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-9))

CRN sirve para comparar, no para estimar un nivel absoluto.

> **Laboratorio interactivo: Números aleatorios comunes: compara dos políticas con las mismas y con distintas semillas y mira el ancho del intervalo de la diferencia**
>
> El laboratorio compara, con semilla, un cajero que atiende al doble de rápido contra dos cajeros normales en los primeros 200 clientes del día. Eliges el número de réplicas y qué nube ver (con números comunes o independientes); los dos intervalos se muestran siempre. La primera gráfica es la dispersión de $Y_B$ contra $Y_A$ con la diagonal; la segunda, los intervalos del 95 % de la diferencia con CRN y con aleatorios independientes, sobre el valor de referencia $1{,}431$. «Repetir 200 veces» mide cuántas veces cada intervalo contiene a $\Delta$ y su ancho promedio. ¿Cuántas réplicas independientes hacen falta para igualar el ancho que da CRN con 30? (La teoría dice unas 740.)
>
> El sistema A es un cajero que atiende al doble de rápido (μ = 30 por hora); el B son dos cajeros de μ = 15 con cola común. Las llegadas son de Poisson con λ = 12 por hora. Cada réplica es un día: los primeros 200 clientes con el centro vacío, y la cifra es el tiempo medio en el sistema. Con números comunes los dos sistemas ven las mismas llegadas y el mismo trabajo del cliente k; con flujos independientes, cada uno el suyo. Eliges el número de réplicas y qué nube ver; los dos intervalos se muestran siempre. La referencia, 1,431 minutos, sale de 20 000 réplicas.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-lab-6

## Cuasi-Monte Carlo aleatorizado: secuencias de Sobol y Halton (tema opcional)

Lo anterior mejora el estimador manteniendo las uniformes aleatorias. El **cuasi-Monte Carlo** (*quasi-Monte Carlo*, QMC) cambia las uniformes: usa **puntos de baja discrepancia** (*low-discrepancy*), fabricados de forma determinista para cubrir el cubo $[0,1]^d$ casi parejo. Los más usados son las secuencias de **Halton** (la coordenada $j$ del punto $k$ es el desarrollo de $k$ en la base prima $b_j$, espejado) y de **Sobol** (en base 2).

La **discrepancia** (*discrepancy*) $D_n^*$ mide la peor diferencia entre la fracción de puntos en una caja $[0,x)$ y su volumen. La desigualdad de Koksma-Hlawka (se cita) acota el error por $V(h)\,D_n^*$, con $V(h)$ la variación de $h$, y $D_n^*=O\big((\log n)^d/n\big)$: casi $1/n$, no $1/\sqrt n$. Pero la cota es determinista y no da intervalo de confianza.

La salida es **aleatorizar**: desplazar los puntos módulo 1 o mezclar sus dígitos (*scrambling* de Owen), de modo que cada punto sea uniforme (estimador insesgado) y el conjunto conserve su baja discrepancia. Con $R$ aleatorizaciones se promedian los $R$ estimadores y su dispersión da el error estándar ([cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html)). En SciPy, `scipy.stats.qmc.Sobol(d, scramble=True, seed=…)` y `qmc.Halton`; con Sobol conviene $n=2^m$ (`random_base2(m)`).

**Ejemplo 9.18** (la integral del cap. 1 en dimensión 5). Se estima $\int_{[0,1]^5}e^{-\|x\|^2}dx=0{,}746824^5=0{,}232323$ con 100 aleatorizaciones. Con azar puro el error cuadrático medio es $5{,}1\times10^{-3}$ con $n=2^{10}$ y $1{,}1\times10^{-3}$ con $2^{14}$ (la teoría, $0{,}1503/\sqrt n$). Con Sobol aleatorizado es $5{,}6\times10^{-5}$ y $1{,}5\times10^{-6}$ (91 y 770 veces menos) y con Halton aleatorizado $3{,}5\times10^{-4}$ y $2{,}2\times10^{-5}$. La pendiente de Sobol en escala logarítmica es cercana a $-1{,}3$ en lugar de $-0{,}5$: el integrando es suave.

*Diagrama: **Puntos al azar y puntos de baja discrepancia.** Arriba, 128 puntos en el cuadrado: independientes (con huecos y montones), Sobol aleatorizado y Halton aleatorizado (cubren parejo). Abajo, el error cuadrático medio de la integral en dimensión 5 contra $n$ en escala logarítmica: el azar cae con pendiente $-1/2$ y Sobol y Halton aleatorizados caen mucho más rápido.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#09-diagrama-10))

Hay límites: con integrandos con saltos (un indicador) la ventaja se reduce mucho, y con dimensión efectiva alta se parece al azar. Ayuda ordenar las coordenadas por importancia, como en el puente browniano del [cap. 6](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html).

> **En la práctica.** **Dónde vive la reducción de varianza.** El muestreo por importancia es el motor de la simulación de eventos raros en confiabilidad y redes (desborde de un búfer, pérdida de paquetes del orden de una en un millón) y del renderizado por trazado de caminos. En finanzas, las antitéticas y las variables de control (la opción con fórmula como control de una exótica) son estándar al valorar derivados. Los simuladores de eventos discretos reservan un flujo por fuente de azar para hacer números comunes; en Python, `SeedSequence.spawn` y un `Generator` por fuente. SciPy trae `scipy.stats.qmc` (Sobol, Halton, hipercubo latino).

## Ejercicios

**Ejercicio 9.1** ★☆☆. Con $h(u)=u^2$ calcula $\sigma^2$, $\operatorname{Cov}\big(h(U),h(1-U)\big)$, $\rho$ y el factor por el que las antitéticas multiplican la varianza.

**Pista.** $E\big[U^2(1-U)^2\big]=\int_0^1u^2(1-u)^2du=\frac1{30}$.

**Solución.** $\sigma^2=\frac15-\frac19=\frac4{45}$, $\operatorname{Cov}=\frac1{30}-\frac19=-\frac7{90}$, $\rho=-\frac78$ y el factor $1+\rho=\frac18$ ([Proposición 9.2](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-var-ant)): 8 veces menos.

**Ejercicio 9.2** ★☆☆. Con $\operatorname{Var}(Y)=4$, $\operatorname{Var}(C)=1$ y $\operatorname{Cov}(Y,C)=1{,}8$, calcula $c^*$, $\rho$ y la varianza del estimador controlado.

**Pista.** Usa [(9.3)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-cstar) y $(1-\rho^2)\operatorname{Var}(Y)$.

**Solución.** $c^*=-1{,}8$; $\rho^2=0{,}81$; la varianza queda $4(1-0{,}81)=0{,}76$, es decir, 5,26 veces menos simulaciones para el mismo error.

**Ejercicio 9.3** ★★☆. Demuestra que con $h(u)=(u-\tfrac12)^2$ las antitéticas **duplican** la varianza frente a dos evaluaciones independientes. ¿Contradice a [Corolario 9.5](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-ant-monotona)?

**Pista.** Observa que $h(1-u)=h(u)$.

**Solución.** Como $h(1-u)=h(u)$, $\rho=1$ y la pareja tiene varianza $\sigma^2(1+\rho)/2=\sigma^2$, el doble de $\sigma^2/2$. No contradice el corolario: $h$ baja y luego sube, no es monótona.

**Ejercicio 9.4** ★★☆. Sean $X,Y$ exponenciales independientes de tasa 1 y $\theta=P(X+Y>2)=3e^{-2}$. Condicionando en $X$, halla el estimador y su varianza, y compárala con $\theta(1-\theta)=0{,}2412$ (compruébalo con una simulación de semilla 2026).

**Pista.** $P(X+Y>2\mid X)$ vale 1 si $X>2$ y $e^{-(2-X)}$ si no.

**Solución.** $g(X)=1$ si $X>2$, $e^{-(2-X)}$ si no; $E\,g=3e^{-2}$ y $E\,g^2=e^{-2}+e^{-4}(e^2-1)=2e^{-2}-e^{-4}=0{,}2523$, así que $\operatorname{Var}\,g(X)=0{,}0875$: 2,8 veces menos.

**Ejercicio 9.5** ★★☆. Con $h(u)=u$ y dos estratos $[0,\tfrac12)$, $[\tfrac12,1)$, compara $n\operatorname{Var}$ del muestreo simple con el de la asignación proporcional.

**Pista.** Dentro de un estrato de largo $\frac12$, la varianza de $U$ es $(1/2)^2/12$.

**Solución.** Simple: $\frac1{12}$. Proporcional: $\sum p_i\sigma_i^2=\frac1{48}$, 4 veces menos; la varianza entre estratos es $\frac1{16}$ y $\frac1{48}+\frac1{16}=\frac1{12}$ ([Teorema 9.11](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-proporcional)).

**Ejercicio 9.6** ★★★. Para $\theta=P(Z>3)$ con $g=N(\mu,1)$, calcula con [(9.8)](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#eq:sim09-segundo) el error relativo con $n=1\,000$ para $\mu=0$, $3$ y $6$. ¿Qué enseña el último?

**Pista.** Usa `scipy.stats.norm.sf`; con $\mu=0$ debe salir la varianza de una Bernoulli.

**Solución.** $\mu=0$: $0{,}86$; $\mu=3$: $0{,}058$; $\mu=6$: varianza $e^{36}\bar\Phi(9)-\bar\Phi(3)^2=4{,}85\times10^{-4}$ por simulación y error relativo $0{,}52$, nueve veces peor que con $\mu=3$: pasarse del umbral pone casi todos los puntos donde el peso es diminuto, y unos pocos con peso grande dominan.

**Ejercicio 9.7** ★★★. Sea $X\sim\text{Exp}(1)$, $\theta=P(X>10)$ y $g=\text{Exp}(\lambda')$. Calcula $E_g[h^2w^2]$, demuestra que es infinito si $\lambda'\ge2$ y halla el $\lambda'$ que la minimiza.

**Pista.** $E_g[h^2w^2]=\int_{10}^\infty e^{-2x}/(\lambda'e^{-\lambda'x})\,dx$; minimiza su logaritmo.

**Solución.** Vale $\frac1{\lambda'}\int_{10}^\infty e^{-(2-\lambda')x}dx$, finita solo si $\lambda'<2$: entonces $\dfrac{e^{-10(2-\lambda')}}{\lambda'(2-\lambda')}$. El mínimo cumple $-\frac1{\lambda'}+\frac1{2-\lambda'}+10=0$, o sea $5\lambda'^2-11\lambda'+1=0$ y $\lambda'=(11-\sqrt{101})/10=0{,}0950$ (media $10{,}5$, pasado el umbral): la varianza relativa por simulación es $13{,}3$ contra $22\,025$ del directo.

**Ejercicio 9.8** ★★★. Con $Y_A=U$ y $Y_B=U^2$ calcula $\operatorname{Var}(Y_B-Y_A)$ con los mismos $U$ y con $U$ y $U'$ independientes. ¿Qué dice [Proposición 9.16](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html#sim09-crn-signo)? Compruébalo con $10^5$ réplicas simuladas.

**Pista.** $E(U^3)=\frac14$ y $\operatorname{Var}(U^2)=\frac4{45}$.

**Solución.** $\operatorname{Cov}=\frac14-\frac12\cdot\frac13=\frac1{12}>0$, como predice la proposición. Con los mismos $U$: $\frac1{12}+\frac4{45}-\frac2{12}=\frac1{180}$; con independientes: $\frac{31}{180}$, 31 veces más.

## Con la IA

### Prompt para la IA: Revisa mi estimador de un evento raro

```
Te paso el código con que estimo la probabilidad de un evento raro por simulación (cómo genero los datos, qué propuesta uso, cómo calculo los pesos y el intervalo). Revisa, en orden: si el estimador es insesgado ($g>0$ donde $hf\neq0$), si la propuesta tiene colas al menos tan pesadas como $|h|f$, si los pesos son muy desparejos (tamaño efectivo $(\sum w)^2/\sum w^2$) y si comparo contra el método directo o contra un valor exacto. Señala el primer riesgo de varianza infinita y cómo comprobarlo simulando.
```

## La idea clave

Se estima el mismo número con menos varianza usando algo que se sabe. Las antitéticas funcionan con $h$ monótona (la varianza se multiplica por $1+\rho$); la variable de control, con $c^*=-\operatorname{Cov}(Y,C)/\operatorname{Var}(C)$, deja $(1-\rho^2)\operatorname{Var}(Y)$; el condicionamiento reemplaza $Y$ por $E(Y\mid X)$, porque la varianza total nunca sube; la estratificación (proporcional nunca peor, y la de Neyman la mejor) quita la variación entre grupos; la importancia (con $g\propto|h|f$ de varianza cero) pone la masa donde está el evento raro y lo paga con un peso. Con el jugador y $n=1\,000$, las varianzas son $1{,}92\times10^{-4}$ (directo), $1{,}25\times10^{-4}$, $2{,}33\times10^{-5}$ y $1{,}84\times10^{-5}$. Los números comunes bajan la varianza de una diferencia (24,6 veces en el centro) y el cuasi-Monte Carlo cambia el azar por puntos que cubren parejo. **Reducir varianza es usar lo que se sabe del problema: cada técnica cambia el estimador, no el número de simulaciones.**

## Pruébate

### Pruébate

- **¿Cuándo las antitéticas empeoran el estimador?**
  Respuesta: Cuando $\rho>0$ (por ejemplo con una $h$ simétrica respecto de $\tfrac12$): la varianza se multiplica por $1+\rho>1$.
- **¿De qué depende cuánto ahorra una variable de control?**
  Respuesta: Solo de $\rho^2$: la varianza queda $(1-\rho^2)\operatorname{Var}(Y)$, sin importar el signo.
- **¿Por qué condicionar nunca sube la varianza?**
  Respuesta: Porque $\operatorname{Var}(Y)=E[\operatorname{Var}(Y\mid X)]+\operatorname{Var}(E(Y\mid X))$ y el primer término es no negativo.
- **¿Qué quita la estratificación proporcional?**
  Respuesta: La varianza entre estratos; la de dentro se queda. Nunca es peor que el muestreo simple.
- **¿Por qué es peligrosa una propuesta de importancia de colas livianas?**
  Respuesta: Los pesos $f/g$ crecen en la cola y el segundo momento puede ser infinito.
- **¿Por qué los números comunes bajan la varianza de una diferencia pero no la de un nivel?**
  Respuesta: Inducen covarianza positiva entre los sistemas, y en $\operatorname{Var}(Y_B-Y_A)$ la covarianza resta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo por importancia autonormalizado y por qué sirve cuando $f$ solo se conoce salvo una constante?
   Pista: busca «self-normalized importance sampling effective sample size».
2. ¿Cómo se elige la propuesta de importancia con el método de entropía cruzada?
   Pista: busca «cross-entropy method rare event simulation Rubinstein».
3. ¿Qué es el muestreo por importancia adaptativo y la «división en niveles» (*multilevel splitting*) para eventos raros?
   Pista: busca «multilevel splitting rare event simulation».
4. ¿Cómo funciona el hipercubo latino y en qué se diferencia de la estratificación?
   Pista: busca «Latin hypercube sampling McKay Beckman Conover».
5. ¿Qué es el *scrambling* de Owen y por qué las redes digitales aleatorizadas tienen varianza $O(n^{-3}(\log n)^{d-1})$ para integrandos suaves?
   Pista: busca «Owen scrambled net variance».

## Para saber más

### Para saber más

- [scipy.stats.qmc](https://docs.scipy.org/doc/scipy/reference/stats.qmc.html) · Sobol, Halton, hipercubo latino y discrepancia en SciPy, en inglés
- [Control variates](https://en.wikipedia.org/wiki/Control_variates) · la variable de control y el coeficiente óptimo, en inglés
- [Variance reduction](https://en.wikipedia.org/wiki/Variance_reduction) · panorama de las técnicas, en inglés
- [Importance sampling](https://en.wikipedia.org/wiki/Importance_sampling) · definición, densidad óptima y pesos, en inglés
- [Antithetic variates](https://en.wikipedia.org/wiki/Antithetic_variates) · la técnica y su condición de monotonía, en inglés
- [Quasi-Monte Carlo method](https://en.wikipedia.org/wiki/Quasi-Monte_Carlo_method) · discrepancia, Koksma-Hlawka y secuencias, en inglés
