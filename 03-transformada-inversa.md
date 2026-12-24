---
titulo: "El método de la transformada inversa"
curso: "Simulación"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El método de la transformada inversa

*Una computadora solo sabe sortear uniformes entre 0 y 1. Un centro de atención necesita tiempos entre llamadas exponenciales de media 5 minutos, duraciones de media 4 minutos, el motivo de cada llamada y el número de llamadas por hora. La transformada inversa convierte una uniforme en cualquiera de ellas: se lleva $u$ del eje vertical de la función de distribución al eje horizontal. El capítulo demuestra por qué funciona con la función cuantil, en el caso discreto y en el continuo; mide cuánto cuesta buscar en una tabla (una Poisson de media 50 pide 51 comparaciones desde cero y 6,63 desde la moda); arma el método del alias, que genera en un solo paso sin importar cuántos valores haya; invierte a mano la Weibull, la Pareto y la logística; resuelve $F(x)=u$ con bisección y con Newton cuando no hay fórmula; y combina distribuciones sencillas en una mezcla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 2](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html) construyó el motor: una sucesión de números que se comporta como uniformes independientes entre 0 y 1. Aquí empieza lo que se hace con ellos. Todo método del curso parte de una uniforme $U\sim U(0,1)$ y la transforma; el más general es la transformada inversa. El recíproco, que $F(X)$ es uniforme si $X$ tiene función de distribución continua $F$, es la **transformada integral de probabilidad** (*probability integral transform*) y se demuestra en [Probabilidad (cap. 6)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html); aquí se usa en el sentido contrario y con una demostración que cubre también el caso discreto. Los modelos de Poisson, exponencial, Weibull y demás son de [Probabilidad (cap. 8)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) y [(cap. 9)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html). Para las prácticas hace falta la carpeta del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html).

**Observación 3.1** (El centro de atención). **El centro de atención** es ficticio, como todo el hilo del curso. Recibe llamadas de Poisson con $\lambda=12$ por hora: el tiempo entre dos llamadas es exponencial de **media 5 minutos**. Cada llamada dura en promedio **4 minutos**. El motivo de cada llamada (facturación 0,40, soporte técnico 0,25, ventas 0,15, cambios de plan 0,12 y cancelaciones 0,08) es un dato inventado para este capítulo. Los laboratorios y la práctica usan la semilla 2026.

## El teorema de la transformada inversa, demostrado con la función cuantil (la transformada integral de probabilidad está en Probabilidad)

> **Imagínalo así.** Piensa en un tren con un vagón por valor posible, puestos uno tras otro en un andén de longitud 1. El largo de cada vagón es la probabilidad de ese valor. Para elegir un valor, lanzas un dardo uniforme al andén y miras en qué vagón cae: un vagón largo se lleva más dardos, en proporción a su largo. La función de distribución $F$ es el mapa del andén (dónde termina cada vagón) y la transformada inversa es leerlo al revés.

Sea $X$ una variable aleatoria con función de distribución $F(x)=P(X\le x)$. $F$ no decrece, es continua por la derecha y tiende a 0 y a 1 en los extremos, pero puede tener saltos (valores discretos) y tramos planos (intervalos sin masa), así que no siempre tiene inversa. Para que el método valga en todos los casos se usa la inversa «mejor posible».

**Definición 3.2** (función cuantil generalizada). La **función cuantil** (*quantile function*) o **inversa generalizada** (*generalized inverse*) de $F$ es

$$
F^{\leftarrow}(u)=\inf\{x\in\mathbb R:\ F(x)\ge u\},\qquad u\in(0,1).\tag{3.1}
$$

Es el menor $x$ cuya acumulada llega a $u$. Si $F$ es continua y estrictamente creciente, $F^{\leftarrow}=F^{-1}$.

*Diagrama: **La inversa en la gráfica.** La función de distribución de una exponencial de media 5 minutos. Una uniforme $u=0{,}6$ se lleva en horizontal hasta la curva y baja al eje de $x$: $x=-5\ln(1-0{,}6)=4{,}58$ minutos. Las cuatro rayas finas parten de $u=0{,}2;\,0{,}4;\,0{,}6;\,0{,}8$ y caen en $1{,}12;\,2{,}55;\,4{,}58;\,8{,}05$ minutos: franjas iguales de $u$ (20 % cada una) caen en franjas de $x$ cada vez más anchas.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-1))

El corazón de la demostración es una equivalencia que cambia $F^{\leftarrow}$ por $F$ en una desigualdad.

**Lema 3.3** (la equivalencia de la cuantil). Para todo $u\in(0,1)$ y todo $x\in\mathbb R$,

$$
F^{\leftarrow}(u)\le x\iff u\le F(x).\tag{3.2}
$$

**Demostración · [Lema 3.3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-galois).** Sea $A_u=\{y:F(y)\ge u\}$. No es vacío, porque $F(y)\to1>u$ cuando $y\to\infty$. Está acotado por abajo, porque $F(y)\to0<u$ cuando $y\to-\infty$. Y como $F$ no decrece, si $y\in A_u$ también está en $A_u$ todo $y'>y$: $A_u$ es una semirrecta. Es cerrada a la izquierda: si $y_n\downarrow a$ con $y_n\in A_u$, la continuidad por la derecha da $F(a)=\lim F(y_n)\ge u$. Por tanto $A_u=[F^{\leftarrow}(u),\infty)$. Entonces $x\in A_u$ significa a la vez $F(x)\ge u$ y $F^{\leftarrow}(u)\le x$. $\blacksquare$

∎

**Teorema 3.4** (transformada inversa). Si $U\sim U(0,1)$ y $F$ es una función de distribución cualquiera, la variable $X=F^{\leftarrow}(U)$ tiene función de distribución $F$.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-inversa).** Con el lema, para todo $x$:

$$
P(X\le x)=P\bigl(F^{\leftarrow}(U)\le x\bigr)=P\bigl(U\le F(x)\bigr)=F(x),\tag{3.3}
$$

porque $F(x)\in[0,1]$ y $P(U\le t)=t$ para $t\in[0,1]$. (Que $U$ caiga justo en 0 o en 1 tiene probabilidad 0.) $\blacksquare$

∎

El teorema vale para cualquier $F$. En el **caso discreto**, con valores $x_1<x_2<\dots$ y acumuladas $F_j=F(x_j)$, la definición da

$$
F^{\leftarrow}(u)=x_j\quad\text{si y solo si}\quad F_{j-1}<u\le F_j,\tag{3.4}
$$

con $F_0=0$: el valor cuya «franja» del andén contiene a $u$. En el **caso continuo** con $F$ estrictamente creciente es $X=F^{-1}(U)$, la receta que se lee en la gráfica. La figura muestra qué pasa con un salto o un tramo plano.

*Diagrama: **La cuantil como espejo de $F$.** A la izquierda, una $F$ con un salto en $x=1$ (un átomo de probabilidad 0,3) y un tramo plano entre 2 y 3. A la derecha, su cuantil: la misma curva reflejada en la diagonal. El salto de $F$ se vuelve un tramo plano (todo $u$ entre 0,2 y 0,5 da $x=1$) y el tramo plano se vuelve un salto de 2 a 3.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-2))

Dos propiedades prácticas. $F^{\leftarrow}$ es **no decreciente** (ejercicio 3.10): a una $u$ mayor le toca una $x$ mayor, y esa monotonía será útil en el [cap. 9](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html), con las variables antitéticas. Y como $1-U$ también es uniforme, $F^{\leftarrow}(1-U)$ tiene la misma distribución; por eso los programas escriben $-\ln U$ en lugar de $-\ln(1-U)$: se pierde la monotonía pero se ahorra una resta.

**La exponencial.** $F(x)=1-e^{-\lambda x}$ para $x\ge0$. Despejando $u=1-e^{-\lambda x}$ queda $x=-\ln(1-u)/\lambda$, y con el truco de arriba,

$$
X=-\frac{\ln U}{\lambda}\sim\text{Exp}(\lambda).\tag{3.5}
$$

Para el centro de atención, el tiempo entre llamadas (media 5 minutos) es $-5\ln U$ y la duración (media 4 minutos) es $-4\ln U$. Con las uniformes $0{,}92;\,0{,}35;\,0{,}60$ salen los tiempos $0{,}42;\,5{,}25;\,2{,}55$ minutos y las llamadas llegan en los minutos $0{,}42;\,5{,}67;\,8{,}22$. Es un proceso de Poisson simulado ([Procesos estocásticos, cap. 3](https://aaramirez.github.io/mate-procesos-estocasticos/03-proceso-de-poisson.html)).

> **Laboratorio interactivo: La inversa en la gráfica: arrastra u en el eje vertical y mira bajar el valor x por la función de distribución**
>
> Elige una variable continua (exponencial de media 5 minutos o Weibull) o discreta (Poisson de media 3 o el motivo de la llamada) y arrastra la línea de $u$. En las discretas, la escalera tiene tramos planos: todos los $u$ de un tramo dan el mismo valor. Abajo, mil uniformes sorteadas con semilla forman el histograma, que se acerca a la distribución exacta. Compara la media simulada con la exacta y su intervalo.
>
> Arrastra la línea de u en la gráfica de arriba (o usa el deslizador): el valor x baja por la función de distribución. Abajo, cada uniforme sorteada se convierte con el mismo camino y los valores forman la distribución exacta. En las discretas, la escalera tiene tramos planos: todo u en un tramo da el mismo valor, y los tramos largos son los valores probables.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-lab-1

## Variables discretas: Bernoulli, binomial, geométrica y Poisson por búsqueda secuencial

Para una variable discreta la [(3.4)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-discreta) es un algoritmo: se arma la tabla acumulada y se busca la franja donde cae $u$. La más simple es la **búsqueda secuencial** (*sequential search*): recorre la tabla desde el primer valor.

*Diagrama: **Búsqueda secuencial.** Se sortea $U$ y se avanza por la tabla acumulada hasta el primer $j$ con $U\le F_j$. A la derecha, el ejemplo del centro de atención: el intervalo $(0,1]$ partido en los cinco motivos de llamada; $U=0{,}72$ supera 0,40 y 0,65 y cae en el tercer tramo, ventas, tras tres comparaciones.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-3))

**Bernoulli.** $P(X=1)=p$. La tabla tiene dos entradas: $F_0=1-p$ y $F_1=1$. Entonces $X=0$ si $U\le1-p$ y $X=1$ si no. (Con $1-U$ en lugar de $U$ es la regla habitual «$X=1$ si $U<p$».)

**Geométrica.** Con $P(X=k)=(1-p)^{k-1}p$ para $k=1,2,\dots$, la acumulada $F(k)=1-(1-p)^k$ se invierte a mano: $F(k)\ge u$ equivale a $(1-p)^k\le1-u$, y tomando logaritmos (con $\ln(1-p)<0$, que invierte la desigualdad), $k\ge\ln(1-u)/\ln(1-p)$. El menor entero que lo cumple es

$$
X=\left\lceil\frac{\ln U}{\ln(1-p)}\right\rceil\tag{3.6}
$$

(con $U$ en lugar de $1-U$). Una sola uniforme y dos logaritmos: no hay tabla.

**Binomial y Poisson.** No tienen inversa cerrada, pero sus probabilidades se calculan una a partir de la anterior sin factoriales:

$$
\begin{aligned}
\text{Poisson}(\lambda):&\quad p_0=e^{-\lambda},\quad p_{k+1}=\frac{\lambda}{k+1}\,p_k,\\
\text{Bin}(n,p):&\quad p_0=(1-p)^n,\quad p_{k+1}=\frac{n-k}{k+1}\cdot\frac{p}{1-p}\,p_k.
\end{aligned}\tag{3.7}
$$

Con ellas, la tabla acumulada se construye sobre la marcha, mientras se busca. Una binomial también se puede generar sumando $n$ Bernoulli (cuesta $n$ uniformes); por búsqueda cuesta una uniforme y, en promedio, unos $np+1$ pasos.

El centro de atención lo usa para el número de llamadas de una hora: $N\sim\text{Poisson}(12)$ y de un cuarto de hora, $\text{Poisson}(3)$. (Para $\lambda$ mayor que unos 745, $e^{-\lambda}$ se hace 0 en doble precisión y la recurrencia no arranca: con medias grandes se usan algoritmos de rechazo específicos para la Poisson, que este curso no desarrolla.)

¿Cuánto cuesta la búsqueda? Se cuentan las comparaciones $U\le F_j$.

**Proposición 3.5** (costo de la búsqueda secuencial). Sea $X$ una variable con valores $0,1,2,\dots$ generada por búsqueda secuencial desde 0. El número de comparaciones es $N=X+1$ y su promedio es

$$
E(N)=1+E(X).\tag{3.8}
$$

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-costo).** Por la [(3.4)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-discreta), el algoritmo devuelve $X=k$ exactamente cuando $F_{k-1}<U\le F_k$. Para llegar a ese $k$ compara con $F_0,F_1,\dots,F_k$: son $k+1$ comparaciones, así que $N=X+1$. Se toma esperanza. $\blacksquare$

∎

Con $\text{Poisson}(\lambda)$ el costo es $\lambda+1$: 13 comparaciones para las 12 llamadas por hora del centro y 51 para $\lambda=50$. Los motivos de la llamada cuestan $1\cdot0{,}40+2\cdot0{,}25+3\cdot0{,}15+4\cdot0{,}12+5\cdot0{,}08=2{,}23$.

## Búsqueda eficiente: ordenar los valores, tablas guía y el método del alias

**Ordenar los valores.** El orden de los valores en la lista no cambia la ley de $X$ (la franja de cada valor mide lo mismo) pero sí cuánto se busca.

**Proposición 3.6** (el mejor orden de la lista). Si se busca en una lista de valores con probabilidades $q_1,\dots,q_k$ (en el orden de la lista), el promedio de comparaciones es $\sum_i i\,q_i$ y es mínimo cuando $q_1\ge q_2\ge\dots\ge q_k$.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-orden).** El valor en la posición $i$ cuesta $i$ comparaciones y ocurre con probabilidad $q_i$, de donde el promedio $\sum_i iq_i$. Si hay dos vecinos con $q_i<q_{i+1}$, intercambiarlos cambia el costo en

$$
\bigl(i\,q_{i+1}+(i+1)\,q_i\bigr)-\bigl(i\,q_i+(i+1)\,q_{i+1}\bigr)=q_i-q_{i+1}<0,
$$

es decir, lo baja. Mientras la lista no esté ordenada de mayor a menor hay un par así, y cada intercambio reduce el costo. Como hay un número finito de órdenes, el mínimo se alcanza en una lista ordenada. (Con empates, todos los órdenes decrecientes cuestan lo mismo.) $\blacksquare$

∎

Para la $\text{Poisson}(3)$ de un cuarto de hora, el costo baja de 4,00 a 3,21 al poner primero los valores 2 y 3, y para la $\text{Poisson}(12)$ de una hora, de 13,00 a 6,01. Ordenar se paga una vez, pero se pierde la monotonía.

**Empezar en la moda.** Casi toda la masa está cerca de un valor central. Se empieza en la **moda** (*mode*) $m$, el valor más probable (una Poisson de media entera $\lambda$ tiene dos, $\lambda-1$ y $\lambda$; se usa la mayor, 50 para $\lambda=50$), se compara $U\le F(m)$ y se camina hacia abajo o hacia arriba hasta encontrar el valor. Genera los mismos valores que la búsqueda desde 0 y visita $|X-m|+1$ valores de la tabla, así que el costo es $1+E|X-m|$. Como $|X-m|$ es del orden de la desviación $\sigma$ (para una variable casi normal, $E|X-m|\approx\sqrt{2/\pi}\,\sigma\approx0{,}8\,\sigma$) y una Poisson tiene $\sigma=\sqrt\lambda$, el costo crece como $\sqrt\lambda$ y no como $\lambda$. Con $\lambda=50$: 51 visitas desde cero y 6,63 desde la moda (con $E|X-50|=5{,}63$, cerca de $0{,}8\cdot\sqrt{50}=5{,}64$).

*Diagrama: **Cuánto se busca en una Poisson de media 50.** Valores de la tabla visitados para producir cada valor $x$: $x+1$ desde cero y $|x-50|+1$ desde la moda. Casi toda la probabilidad está entre 36 y 64, donde la primera visita unos 50 valores y la segunda, menos de 15.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-4))

> **Laboratorio interactivo: Búsqueda secuencial: genera una Poisson con u y mira la búsqueda recorrer la tabla acumulada; ordena los valores y mira cuántas comparaciones se ahorran**
>
> Arrastra la línea de $u$ sobre las barras de la tabla acumulada de una Poisson y mira cuáles se visitan hasta devolver el valor. Elige el orden (desde 0, valores ordenados por probabilidad o desde la moda) y mueve $\lambda$: el costo exacto de cada orden se compara con el de 5 000 sorteos. Con $\lambda=12$, el orden natural visita 13 valores en promedio.
>
> Cada barra es una entrada de la tabla acumulada. Arrastra la línea de u (o usa el deslizador): la búsqueda recorre las barras en el orden elegido hasta la primera cuya acumulada llega a u. Con λ = 12 (llamadas por hora del centro de atención), la búsqueda desde 0 visita 13 valores en promedio; ordenar los valores por probabilidad y empezar en la moda ahorran visitas. En la lectura, el promedio exacto se compara con el de 5 000 sorteos con la semilla.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-lab-3

**Tablas guía** (*guide tables*). Otra idea: no empezar siempre en el primer valor, sino en un valor cercano al que va a salir. Se parte el intervalo $[0,1)$ en $k$ celdas iguales $C_i=[i/k,(i+1)/k)$ (con $k$ el número de valores) y se guarda, para cada celda, el primer valor que cubre su borde izquierdo:

$$
g_i=\min\{j:\ F_j\ge i/k\},\qquad i=0,\dots,k-1.\tag{3.9}
$$

Para generar: $i=\lfloor kU\rfloor$, $j=g_i$ y mientras $U>F_j$ se hace $j\leftarrow j+1$.

*Diagrama: **La tabla guía con cinco celdas** (una por motivo de llamada). Cada celda dice dónde empezar: $g=1,1,1,2,3$. Con $U=0{,}72$ se cae en la celda 3, se empieza en el valor 2 (soporte técnico), $0{,}72>F_2=0{,}65$ y $0{,}72\le F_3=0{,}80$: sale ventas con dos comparaciones.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-5))

**Proposición 3.7** (la tabla guía es correcta y barata). La tabla guía devuelve $F^{\leftarrow}(U)$ y, con $k$ celdas para $k$ valores, hace en promedio a lo más 3 comparaciones, sin importar $k$ ni la distribución.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-guia-ok).** *Correcta.* Sea $J$ el valor que debe salir: el menor $j$ con $F_j\ge U$. Como $U\ge i/k$ en la celda $i$, todo $j$ con $F_j\ge U$ cumple $F_j\ge i/k$, o sea $j\ge g_i$. Entonces $g_i\le J$ y la búsqueda hacia adelante desde $g_i$ no se pasa de $J$ y se detiene en él.

*Barata.* Sea $I_j=(F_{j-1},F_j]$ la franja del valor $j$. Las comparaciones son $J-g_i+1$, una por cada $j$ entre $g_i$ y $J$, y todas esas franjas cortan la celda $C_i$: la de $J$ contiene a $U$, y para $g_i\le j<J$ el punto $F_j$ está en $I_j$ y cumple $i/k\le F_j<U<(i+1)/k$. Así, las comparaciones no superan $N_i=\#\{j:\ I_j\cap C_i\ne\varnothing\}$. Como cada celda tiene probabilidad $1/k$,

$$
E(\text{comparaciones})\le\frac1k\sum_{i}N_i=\frac1k\sum_j\#\{i:\ I_j\cap C_i\ne\varnothing\}.
$$

Una franja $I_j$ de largo $p_j$ corta una primera celda y una más por cada múltiplo de $1/k$ que contenga, que son a lo más $kp_j+1$. En total corta a lo más $kp_j+2$ celdas. Sumando sobre los $k$ valores, $\sum_iN_i\le k\sum_jp_j+2k=3k$, y el promedio es a lo más $3$. $\blacksquare$

∎

**El método del alias** (*alias method*). La tabla guía busca poco; el alias no busca nada. La idea, de Walker (1974), es repartir la distribución en $k$ columnas de igual altura $1/k$, cada una con a lo más **dos** valores: el propio y un «alias». Entonces se elige una columna al azar (todas son equiprobables) y una moneda sesgada decide entre sus dos valores.

**Teorema 3.8** (existencia de las columnas del alias). Para cualquier distribución $(p_1,\dots,p_k)$ existen $k$ columnas de capacidad $1/k$ cada una, con a lo más dos valores por columna, tales que la masa total del valor $i$ repartida en las columnas es $p_i$.

**Demostración · [Teorema 3.8](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-alias).** Se prueba algo más general, por inducción en $k$: masas $q_1,\dots,q_k\ge0$ con suma $kc$ caben en $k$ columnas de capacidad $c$, con a lo más dos valores por columna. Para $k=1$, $q_1=c$ llena la columna. Sea $k\ge2$. El promedio de las masas es $c$, así que hay un valor $i$ con $q_i\le c$ y un valor $j\ne i$ con $q_j\ge c$ (si todas valen $c$, cada valor llena una columna y ya está). Se llena una columna con toda la masa $q_i$ y con $c-q_i$ de la masa de $j$; se puede, porque $q_j\ge c\ge c-q_i$. Quedan $k-1$ valores (el $i$ se agotó) con masas $q_j'=q_j-(c-q_i)\ge0$ para $j$ y $q_l$ para los demás, de suma $kc-c=(k-1)c$. La hipótesis de inducción las acomoda en $k-1$ columnas. El caso del teorema es $q_i=p_i$, $c=1/k$. $\blacksquare$

∎

La demostración es un algoritmo (el de Vose, de 1991): se multiplican las probabilidades por $k$, se separan en «pequeñas» ($<1$) y «grandes» ($\ge1$) y se completa una pequeña con una grande, $k$ veces.

*Diagrama: **Cinco motivos en cinco columnas.** A la izquierda, las probabilidades desiguales (0,40; 0,25; 0,15; 0,12; 0,08). A la derecha, las mismas probabilidades en columnas de altura 0,20: la de facturación se llena sola; las de soporte, ventas y cambios de plan se completan con facturación; la de cancelaciones, con soporte técnico. Cada columna tiene a lo más dos valores.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-6))

*Diagrama: **El alias en dos fases.** A la izquierda, la construcción (una vez): se escalan las probabilidades, se separan en pequeñas y grandes y se completa cada pequeña con una grande. A la derecha, el muestreo: un solo $U$ da la columna $J=\lfloor kU\rfloor$ y la fracción $V=kU-J$, que decide entre el valor propio y el alias.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-7))

Para generar se usa un solo $U$: $J=\lfloor kU\rfloor$ elige la columna y $V=kU-J$ decide: si $V<\text{prob}[J]$ sale el valor propio y si no, el alias. Esto funciona porque $J$ y $V$ son independientes, con $J$ uniforme en $\{0,\dots,k-1\}$ y $V\sim U(0,1)$: para $v\in[0,1]$, $P(J=j,\,V\le v)=P\bigl(U\in[\tfrac jk,\tfrac{j+v}{k}]\bigr)=v/k$.

**Proposición 3.9** (el muestreo con alias es correcto). Si $m_{ij}$ es la masa del valor $i$ en la columna $j$ (con $\sum_jm_{ij}=p_i$ y $\sum_im_{ij}=1/k$), el algoritmo devuelve $i$ con probabilidad $p_i$.

**Demostración · [Proposición 3.9](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-alias-ok).** Dado que se elige la columna $j$, el valor propio sale si $V$ es menor que la fracción de la columna que ocupa, $k\,m_{\text{propio},j}$, y el alias sale con la fracción restante, $k\,m_{\text{alias},j}$. Entonces $P(X=i\mid J=j)=k\,m_{ij}$ para cada valor $i$ de esa columna, y

$$
P(X=i)=\sum_j\frac1k\cdot k\,m_{ij}=\sum_jm_{ij}=p_i.\ \blacksquare
$$

∎

Para $k$ valores: la búsqueda secuencial cuesta $O(k)$ por dato; la tabla guía, a lo más 3 comparaciones en promedio, y el alias, **un paso**, los dos con $O(k)$ de preparación. Para millones de datos de la misma distribución discreta, el alias es el método de elección.

> **Laboratorio interactivo: El alias: arma una distribución discreta y mira cómo el método la reparte en columnas de igual altura**
>
> Mueve los pesos de los cinco motivos: la tabla del alias se rearma y cada columna muestra su valor propio y su alias. «Sortear uno» enseña los dos pasos con un solo $U$: la columna $J$ y la fracción $V$. Con 20 000 sorteos, las frecuencias se acercan a las probabilidades exactas dentro del error esperado.
>
> Mueve los pesos: se normalizan para sumar 1 y la tabla se rearma sola (los valores con mucha probabilidad regalan un pedazo a los de poca). Cada columna mide 1/5 = 0,20 de ancho de probabilidad. «Sortear uno» muestra los dos pasos: la columna J = ⌊5U⌋ y la fracción V = 5U − J, que decide entre el valor propio y su alias. «Sortear 20 000» compara las frecuencias con las probabilidades exactas.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-lab-2

### Práctica (en la terminal): Genera cien mil Poisson de media 50 por búsqueda secuencial, desde cero y desde la moda

Vas a programar la transformada inversa discreta para $\text{Poisson}(50)$ con una tabla acumulada, buscando de dos maneras: desde el valor 0 y desde la moda (50). Medirás cuántos valores de la tabla visita cada una y cuánto tarda. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `poisson_busqueda.py` dentro de `simulacion`.

```
"""Poisson(50) por transformada inversa: búsqueda secuencial desde 0 y desde la moda.

Uso: python poisson_busqueda.py   (en la carpeta simulacion; escribe poisson_busqueda.png)
"""
import time

import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
lam, n, moda = 50, 100_000, 50

# Tabla acumulada F(0), F(1), ..., F(200): sobra, el resto de la cola es despreciable
k = np.arange(201)
cdf = np.cumsum(stats.poisson.pmf(k, lam))
cdf[-1] = 1.0
cdf = cdf.tolist()  # las listas de Python son más rápidas que los arreglos dentro de un bucle

u = rng.random(n)  # las mismas uniformes para los dos métodos

def desde_cero(u):
    """Busca el primer k con u <= F(k). Visita k + 1 valores de la tabla."""
    x, visitas = [], 0
    for ui in u:
        j = 0
        while ui > cdf[j]:
            j += 1
        x.append(j)
        visitas += j + 1
    return np.array(x), visitas

def desde_la_moda(u):
    """Compara con F(moda) y abre la búsqueda hacia el lado que toca. Visita |k - moda| + 1 valores."""
    x, visitas = [], 0
    for ui in u:
        if ui <= cdf[moda]:  # el valor es la moda o está debajo
            j = moda
            while j > 0 and ui <= cdf[j - 1]:
                j -= 1
        else:  # está arriba de la moda
            j = moda + 1
            while ui > cdf[j]:
                j += 1
        x.append(j)
        visitas += abs(j - moda) + 1
    return np.array(x), visitas

t0 = time.perf_counter()
x0, v0 = desde_cero(u)
t_cero = time.perf_counter() - t0
t0 = time.perf_counter()
x1, v1 = desde_la_moda(u)
t_moda = time.perf_counter() - t0

print(f"Desde 0:    media {x0.mean():.3f}, varianza {x0.var(ddof=1):.3f}, "
      f"{v0 / n:.2f} valores visitados por dato, {t_cero:.2f} s")
print(f"Desde moda: media {x1.mean():.3f}, varianza {x1.var(ddof=1):.3f}, "
      f"{v1 / n:.2f} valores visitados por dato, {t_moda:.2f} s")
print("Los dos métodos dan exactamente los mismos valores:", bool((x0 == x1).all()))
print(f"Exacto: {(stats.poisson.pmf(k, lam) * (k + 1)).sum():.2f} y "
      f"{(stats.poisson.pmf(k, lam) * (np.abs(k - moda) + 1)).sum():.2f} valores visitados")

t0 = time.perf_counter()
x2 = rng.poisson(lam, n)
print(f"numpy.random.Generator.poisson: media {x2.mean():.3f}, {1000 * (time.perf_counter() - t0):.1f} ms")

fig, ejes = plt.subplots(1, 2, figsize=(10, 4.2))
ejes[0].hist(x0, bins=np.arange(25, 78) - 0.5, density=True, alpha=0.6, label="simulado")
ejes[0].plot(k[25:78], stats.poisson.pmf(k[25:78], lam), "o-", ms=3, label="Poisson(50) exacta")
ejes[0].set_title("Los valores generados")
ejes[0].set_xlabel("valor")
ejes[0].legend()
ejes[1].plot(k[20:81], k[20:81] + 1, label="desde 0")
ejes[1].plot(k[20:81], np.abs(k[20:81] - moda) + 1, label="desde la moda")
ejes[1].set_title("Valores visitados para producir cada valor")
ejes[1].set_xlabel("valor generado")
ejes[1].legend()
fig.tight_layout()
fig.savefig("poisson_busqueda.png", dpi=130)
plt.show()
```

2. Ejecútalo:

```
python poisson_busqueda.py
```

Debe imprimir (con la semilla 2026): media 49,959 y varianza 50,050 en las dos búsquedas, con los mismos valores; 50,96 valores visitados por dato desde 0 (exacto, 51,00) y 6,64 desde la moda (exacto, 6,63). Los tiempos dependen de tu equipo: en el que se probó, 0,33 s y 0,11 s, y `Generator.poisson`, 5,5 ms. Abre `poisson_busqueda.png`.

Qué observar: empezar la búsqueda cerca de la moda ahorra casi todas las visitas (de 51 a 6,6) y entrega los mismos valores. El tiempo baja menos que las visitas (cerca de tres veces), porque cada dato cuesta también el bucle de Python. Y la versión de NumPy, escrita en C, es mucho más rápida que las dos: el método importa, pero la implementación también. Cambia `lam` a 10 y a 400 (con `k = np.arange(1001)`) y mira cómo cambia la distancia entre los métodos.

## Variables continuas: exponencial, Weibull, Pareto y logística

Cuando $F$ tiene una inversa cerrada, la transformada inversa es una fórmula. Además de la exponencial ([(3.5)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-exp)), tres familias de uso constante.

**Weibull** (*Weibull distribution*), con forma $\alpha>0$ y escala $\beta>0$: $F(x)=1-e^{-(x/\beta)^\alpha}$ para $x\ge0$. Despejando $u=F(x)$:

$$
X=\beta\bigl(-\ln(1-U)\bigr)^{1/\alpha}\ \overset{d}{=}\ \beta\bigl(-\ln U\bigr)^{1/\alpha}.\tag{3.10}
$$

Con $\alpha=1$ es la exponencial de media $\beta$. Si las duraciones del centro fueran Weibull de forma 2 con media 4 minutos, $\beta=4/\Gamma(1{,}5)=4{,}51$ y la desviación sería 2,09 minutos, más regular que la exponencial (4 minutos).

**Pareto** (*Pareto distribution*), con forma $\alpha>0$ y mínimo $x_m>0$: $F(x)=1-(x_m/x)^\alpha$ para $x\ge x_m$, de donde

$$
X=x_m\,(1-U)^{-1/\alpha}\ \overset{d}{=}\ x_m\,U^{-1/\alpha}.\tag{3.11}
$$

Es la cola pesada típica: la media $\alpha x_m/(\alpha-1)$ existe solo si $\alpha>1$ y la varianza, solo si $\alpha>2$. Con $\alpha=3$ y $x_m=8/3\approx2{,}667$ minutos, la media es 4 y $P(X>20)=(x_m/20)^3=0{,}0024$: llamadas larguísimas son raras pero posibles.

**Logística** (*logistic distribution*), con posición $\mu$ y escala $s>0$: $F(x)=1/\bigl(1+e^{-(x-\mu)/s}\bigr)$. Su inversa es la función «logit»:

$$
X=\mu+s\,\ln\frac{U}{1-U}.\tag{3.12}
$$

Es simétrica alrededor de $\mu$, con $P(X>\mu+2s)=1/(1+e^2)=0{,}1192$; es la curva de la regresión logística de los [caps. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html) y 11.

*Diagrama: **Tres inversas cerradas.** La función de distribución de cada una y el mismo $u=0{,}7$ llevado al eje de $x$: Weibull (forma 2, escala 4,51), Pareto (forma 3, mínimo $8/3$) y logística estándar, con la fórmula de su inversa debajo.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-8))

Otras se invierten igual: la uniforme en $[a,b]$ ($a+(b-a)U$), la de Cauchy ($\tan\bigl(\pi(U-\tfrac12)\bigr)$) o el máximo de $n$ uniformes ($U^{1/n}$, [cap. 5](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html)). La regla: se escribe $u=F(x)$ y se despeja $x$.

> **Laboratorio interactivo: Weibull, Pareto y logística: elige la distribución, mira la fórmula de su inversa y el histograma de mil valores sobre la densidad**
>
> Elige la familia y mueve su parámetro de forma. La lectura muestra la fórmula de la inversa con los números puestos, la media exacta y la simulada con su intervalo. Con Pareto de forma 2 o menos no hay varianza, y con 1,2 apenas hay media: la media simulada salta de una semilla a otra.
>
> Elige la distribución y mueve su parámetro de forma. La fórmula de la inversa aparece en la lectura con los números puestos. Arriba, la función cuantil: las uniformes parejas del eje horizontal se amontonan donde la curva es plana y se separan donde sube de golpe. Pareto con forma 1 o menos no tiene media, y con forma 2 o menos no tiene varianza: mira cómo la media simulada no se estabiliza.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-lab-4

## Cuando F no se invierte a mano: inversión numérica

Muchas distribuciones útiles no tienen $F^{-1}$ en fórmula: la normal, la gamma (salvo casos especiales), la $t$. La espera hasta la segunda llamada del centro, por ejemplo, es una $\text{Gamma}(2,\,1/5)$ (forma 2, tasa $1/5$ por minuto):

$$
F(x)=1-\Bigl(1+\frac x5\Bigr)e^{-x/5},\qquad f(x)=\frac{x}{25}\,e^{-x/5}.\tag{3.13}
$$

Resolver $F(x)=u$ no tiene solución cerrada con funciones elementales. Pero se puede **resolver la ecuación en cada sorteo** con un método numérico: la **bisección** (*bisection method*) o el método de **Newton** (*Newton's method*), que se resumen abajo; su teoría completa es de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) (curso en preparación). Como $F$ no decrece, $F(x)-u$ cambia de signo una sola vez y se puede acotar la raíz.

*Diagrama: **Qué hacer con $F$ continua.** Se sortea $U$. Si se puede despejar $x$, se escribe la fórmula; si no, se resuelve $F(x)=U$ con un método numérico. Con la densidad a la mano se usa Newton, con la bisección de respaldo; sin ella, la bisección.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-9))

**Bisección.** Se parte de un intervalo $[a,b]$ con $F(a)<u\le F(b)$, se toma el punto medio y se descarta la mitad que no contiene la raíz. Tras $n$ pasos el intervalo mide $(b-a)/2^n$, así que para un error menor que $\varepsilon$ bastan

$$
n\ge\log_2\frac{b-a}{\varepsilon}\tag{3.14}
$$

pasos: un intervalo de 100 minutos y $\varepsilon=10^{-6}$ piden 27. Es lento (un decimal cada 3,3 pasos) pero **no falla**.

**Newton.** Con la densidad $f=F'$ se aproxima $F$ por su tangente y se salta a donde la tangente vale $u$:

$$
x_{n+1}=x_n-\frac{F(x_n)-u}{f(x_n)}.\tag{3.15}
$$

Cerca de la raíz (con $f>0$ allí) el error se eleva al cuadrado en cada paso, así que los dígitos correctos se duplican (la demostración está en Análisis numérico). El precio es la fragilidad: donde $f$ es casi cero, la tangente casi plana lanza el iterado a cualquier parte, incluso fuera del dominio. La receta robusta mantiene un intervalo que contiene la raíz, propone el paso de Newton y, si cae fuera, toma el punto medio.

Para la $\text{Gamma}(2,\,1/5)$ del centro, con $u=0{,}9$ la raíz es $x=19{,}45$ minutos (la mediana, con $u=0{,}5$, es 8,39). Bisección en $[0,100]$ tarda 31 pasos para llegar a $10^{-10}$ en $F$; Newton desde $x_0=3$, 6. Desde $x_0=60$, la densidad vale casi 0 y el primer paso lleva a un $x$ negativo: el método sin respaldo falla. En este caso particular hay un atajo, porque la $\text{Gamma}(2,\,1/5)$ es la suma de dos exponenciales ($-5\ln(U_1U_2)$), pero no existe para todas las distribuciones.

**En las bibliotecas.** `scipy.stats` tiene el método `ppf` (la cuantil) en cada distribución y lo usa en `rvs` cuando no hay algo mejor; para la normal, `scipy.special.ndtri` usa aproximaciones racionales. Otra técnica es **tabular** $F$ en una malla fina y buscar con interpolación.

> **Laboratorio interactivo: Inversión numérica: resuelve F(x) = u para una F sin inversa cerrada con bisección y con Newton y mira las iteraciones de cada uno**
>
> Elige una $F$ (la espera hasta la 2.ª o la 5.ª llamada, o la normal), mueve $u$ y el punto de partida de Newton, y dibuja las primeras iteraciones: los puntos medios de la bisección y las tangentes de Newton. La tabla y la gráfica del error muestran la diferencia de velocidad. Prueba x₀ = 60 en la 2.ª llamada y luego marca el respaldo.
>
> Las tres F no tienen inversa en forma cerrada (la gamma entera y la normal). La bisección gana un decimal cada 3,3 iteraciones; Newton duplica los dígitos correctos cada iteración, pero necesita la densidad y puede salirse del dominio. Prueba con la espera hasta la 2.ª llamada, u = 0,9 y x₀ = 60: la tangente es casi plana y Newton salta a un x negativo; marca la casilla del respaldo y se arregla. En la tabla, el paso 0 es el primer punto medio de la bisección y el punto de partida x₀ de Newton.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-lab-5

## El método de composición para mezclas

A veces la densidad es una **mezcla** (*mixture*) de densidades más simples, y el **método de composición** (*composition method*) la genera:

$$
f(x)=\sum_{i=1}^mp_i\,f_i(x),\qquad p_i\ge0,\ \sum_ip_i=1.\tag{3.16}
$$

Se genera en dos pasos: primero se elige el componente $I$ con $P(I=i)=p_i$ (una variable discreta, por búsqueda o alias) y después se genera $X$ de $f_I$.

**Teorema 3.10** (método de composición). Si $I$ toma el valor $i$ con probabilidad $p_i$ y, dado $I=i$, $X$ tiene función de distribución $F_i$, entonces $X$ tiene la función de distribución de la mezcla, $F=\sum_ip_iF_i$ (y la densidad [(3.16)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-mezcla) si las $F_i$ tienen densidad $f_i$).

**Demostración · [Teorema 3.10](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#sim03-composicion).** Por la ley de la probabilidad total, sobre la partición $\{I=i\}$,

$$
P(X\le x)=\sum_iP(I=i)\,P(X\le x\mid I=i)=\sum_ip_iF_i(x).\ \blacksquare
$$

∎

**Las duraciones del centro.** Supón que el 80 % de las llamadas son consultas rápidas (exponencial de media 2 minutos) y el 20 %, trámites largos (exponencial de media 12 minutos). La media es $0{,}8\cdot2+0{,}2\cdot12=4$ minutos, la misma de antes, pero las duraciones ya no son exponenciales: la varianza es $E(X^2)-4^2=2(0{,}8\cdot4+0{,}2\cdot144)-16=48$, con desviación 6,93 minutos contra 4 de la exponencial. La probabilidad de pasar de 20 minutos es $0{,}8e^{-10}+0{,}2e^{-20/12}=0{,}0378$, casi seis veces la de una exponencial de media 4 ($e^{-5}=0{,}0067$). Dos uniformes bastan: $U_1$ elige el componente ($U_1\le0{,}8$: rápida) y $U_2$ lo invierte ($-2\ln U_2$ o $-12\ln U_2$).

*Diagrama: **Composición para la mezcla de duraciones.** La moneda $U_1$ elige entre rápida y larga y $U_2$ aplica la inversa del componente elegido. A la derecha, la cola $P(X>x)$ en escala logarítmica: la mezcla (continua) suma $0{,}8\,P(\text{rápida}>x)$ y $0{,}2\,P(\text{larga}>x)$ (discontinuas) y supera con mucho a la exponencial de la misma media.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-diagrama-10))

¿Para qué componer, si se podría invertir $F=\sum p_iF_i$ numéricamente? Porque cada paso es barato y exacto: una moneda y una fórmula, sin iteraciones; el costo es perder la monotonía. Sirve también para **descomponer** una densidad complicada en trozos sencillos, como en varios algoritmos del [cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html).

> **Laboratorio interactivo: Composición: arma una mezcla de dos exponenciales y mira primero la moneda que elige el componente y luego el valor generado**
>
> Mueve el peso $p$ de las llamadas rápidas y las medias de los dos componentes. «Generar una duración» muestra las dos uniformes: $U_1$ cae en uno de los dos tramos del intervalo y $U_2$ baja por la función de distribución del componente elegido. Con 20 000 duraciones, el histograma se acerca a la mezcla exacta. Con $p=0{,}8$ y medias 2 y 12 se ve la cola larga: $P(X>20)=0{,}0378$.
>
> Primero la moneda (U₁ decide el componente: rápida si U₁ ≤ p) y después la inversa del componente elegido (U₂ da la duración). Con p = 0,8 y medias 2 y 12 minutos la media total es 4 minutos, la misma de las duraciones del centro de atención, pero con mucha más cola: P(X > 20 min) pasa de 0,0067 (exponencial de media 4) a 0,0378. Mueve las medias hasta que se parezcan: la mezcla se vuelve una exponencial.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#03-lab-6

> **En la práctica.** **Dónde vive la transformada inversa hoy.** Casi todas las bibliotecas la usan como método de fondo. En `scipy.stats`, `rvs` de las distribuciones sin algoritmo propio recurre a la cuantil `ppf`, y los puntos de baja discrepancia de `scipy.stats.qmc` (Sobol, Halton) se transforman con `ppf` porque la inversa es monótona y conserva su estructura. `numpy.random.Generator` usa para la exponencial y la normal algoritmos más rápidos que la inversión (como el **zigurat**, *ziggurat algorithm*, un método de rechazo por capas del [cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html)), pero `choice` con probabilidades usa la acumulada y una búsqueda binaria. En simulación de colas, los tiempos exponenciales son la fórmula $-\ln U/\lambda$ en el corazón de simuladores como SimPy (cap. 7). En riesgo y confiabilidad, la Weibull y la Pareto se generan con las fórmulas de este capítulo, y en el trazado de rayos elegir una luz según su peso se hace con una acumulada o con el alias.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Las duraciones del centro son exponenciales de media 4 minutos. ¿Qué duración le toca a $u=0{,}3$ por la inversa $F^{-1}(u)$? ¿Y a $u=0{,}8647$? ¿Qué $u$ da la mediana?

**Pista.** $F(x)=1-e^{-x/4}$, así que $F^{-1}(u)=-4\ln(1-u)$.

**Solución.** $F^{-1}(0{,}3)=-4\ln0{,}7=1{,}43$ minutos. $F^{-1}(0{,}8647)=-4\ln0{,}1353=8{,}00$ minutos (porque $1-e^{-2}=0{,}8647$). La mediana es la duración con $F=0{,}5$: $u=0{,}5$, $x=-4\ln0{,}5=2{,}77$ minutos, menor que la media 4 por la cola larga.

**Ejercicio 3.2** ★☆☆. Con las probabilidades de los motivos de llamada (0,40; 0,25; 0,15; 0,12; 0,08), ¿qué motivo sale con $u=0{,}62$, con $u=0{,}93$ y con $u=0{,}40$? ¿Cuántas comparaciones hace la búsqueda secuencial en cada caso?

**Pista.** Las acumuladas son $0{,}40;\,0{,}65;\,0{,}80;\,0{,}92;\,1{,}00$ y se sale con el primer $F_j\ge u$.

**Solución.** $u=0{,}62$: soporte técnico ($0{,}40<0{,}62\le0{,}65$), 2 comparaciones. $u=0{,}93$: cancelaciones ($0{,}92<0{,}93$), 5 comparaciones. $u=0{,}40$: facturación, porque $0{,}40\le F_1=0{,}40$, 1 comparación (el borde pertenece al tramo de la izquierda, como dice la definición de $F^{\leftarrow}$).

**Ejercicio 3.3** ★☆☆. Demuestra la [(3.6)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-geometrica) y calcula $X$ para $p=0{,}2$ y $U=0{,}05$. ¿Cuántas comparaciones haría la búsqueda secuencial para ese mismo valor y cuántas en promedio?

**Pista.** $F(k)=1-(1-p)^k\ge u$ equivale a $k\ge\ln(1-u)/\ln(1-p)$ (el logaritmo de $1-p$ es negativo). Aquí el primer valor es 1, así que llegar a $X$ cuesta $X$ comparaciones.

**Solución.** El menor entero $k\ge\ln(1-u)/\ln(1-p)$ es el techo de ese cociente; con $1-U$ en lugar de $U$, $X=\lceil\ln U/\ln0{,}8\rceil=\lceil-2{,}9957/(-0{,}2231)\rceil=\lceil13{,}43\rceil=14$. La búsqueda secuencial visita los valores $1,2,\dots,14$: 14 comparaciones. En promedio, como $N=X$ (el primer valor es 1), $E(N)=E(X)=1/p=5$ comparaciones.

**Ejercicio 3.4** ★★☆. Con duraciones Pareto de forma 2,5 y mínimo 2,4 minutos (media 4), ¿qué valores de $u$ producen una llamada de más de 20 minutos? Comprueba que coincide con $P(X>20)$. La varianza existe, pero ¿por qué el intervalo de confianza para la media es poco fiable con esta cola?

**Pista.** $X=x_m(1-u)^{-1/2{,}5}>20$ equivale a $(1-u)^{-0{,}4}>20/x_m$. La varianza de una Pareto de forma $\alpha>2$ es $\alpha x_m^2/\bigl((\alpha-1)^2(\alpha-2)\bigr)$; el momento de orden 4 existe solo si $\alpha>4$.

**Solución.** $(1-u)^{-0{,}4}>20/2{,}4=8{,}33$ equivale a $1-u<8{,}33^{-2{,}5}=0{,}00499$, o sea $u>0{,}99501$: solo el 0,499 % de las uniformes, que es $P(X>20)=(2{,}4/20)^{2{,}5}$, como debe ser. La varianza es $2{,}5\cdot2{,}4^2/(1{,}5^2\cdot0{,}5)=12{,}8$, con desviación 3,58: finita, así que la media converge y su error estándar teórico con $n=1000$ es $0{,}113$. Pero como $\alpha=2{,}5<4$, el momento de orden 4 es infinito y la varianza de $S^2$ también: el intervalo $\bar x\pm1{,}96\,S/\sqrt n$ se apoya en un $S$ muy inestable. Con la semilla 2026 y 1 000 repeticiones de $n=1000$, las medias promedian 4,001 (desviación 0,111, como se espera), pero $S$ va de 1,81 a 32,4 (mediana 2,80, menor que 3,58 porque casi siempre falta un valor extremo) y el intervalo cubre la media en el 93,2 % de las repeticiones, no en el 95 %.

**Ejercicio 3.5** ★★☆. Demuestra la [(3.12)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-logistica), comprueba que $F^{\leftarrow}(1-u)=2\mu-F^{\leftarrow}(u)$ y calcula $P(X>\mu+2s)$.

**Pista.** Despeja $x$ de $u=1/(1+e^{-(x-\mu)/s})$: $1/u-1=e^{-(x-\mu)/s}$.

**Solución.** $1/u-1=(1-u)/u=e^{-(x-\mu)/s}$, así que $(x-\mu)/s=\ln\bigl(u/(1-u)\bigr)$. Entonces $F^{\leftarrow}(1-u)=\mu+s\ln\bigl((1-u)/u\bigr)=\mu-s\ln\bigl(u/(1-u)\bigr)=2\mu-F^{\leftarrow}(u)$. Por último, $P(X>\mu+2s)=1-F(\mu+2s)=1-\dfrac1{1+e^{-2}}=\dfrac1{1+e^{2}}=0{,}1192$.

**Ejercicio 3.6** ★★☆. Arma la tabla del alias para $p=(0{,}1;\,0{,}2;\,0{,}3;\,0{,}4)$ con el algoritmo de la sección 3 y comprueba que la masa de cada valor sale bien. ¿Qué valor devuelve $U=0{,}83$?

**Pista.** Multiplica por $k=4$: $(0{,}4;\,0{,}8;\,1{,}2;\,1{,}6)$. Los pequeños son los valores 1 y 2; los grandes, 3 y 4.

**Solución.** Una tabla posible (último pequeño con último grande): el 2 (0,8) con el 4, alias 4 (el 4 queda con 1,4); el 1 (0,4) con el 4, alias 4 (el 4 queda con 0,8 y pasa a pequeño); el 4 (0,8) con el 3, alias 3 (el 3 queda con 1,0); el 3, propio 1,0. Masas en unidades de columna: valor 1: 0,4; valor 2: 0,8; valor 3: $1{,}0+0{,}2=1{,}2$; valor 4: $0{,}6+0{,}2+0{,}8=1{,}6$; dividiendo entre 4 salen $0{,}1;\,0{,}2;\,0{,}3;\,0{,}4$. Con $U=0{,}83$: $kU=3{,}32$, $J=3$ (la columna del valor 4, contando desde 0) y $V=0{,}32<0{,}8$: sale el valor propio, el 4.

**Ejercicio 3.7** ★★☆. Calcula, para la $\text{Poisson}(3)$ de un cuarto de hora del centro de atención, el promedio de valores visitados desde 0, con la lista ordenada por probabilidad y desde la moda ($m=3$). Hazlo con un programa y confirma con simulación (semilla 2026).

**Pista.** Visitas: $k+1$ desde 0; la posición $i$ del valor en la lista ordenada; $|k-3|+1$ desde la moda. Pondera con `stats.poisson.pmf`.

**Solución.** Desde 0: $1+E(X)=4{,}00$. Ordenada (los valores en el orden 2, 3, 4, 1, 5, 6, 0, …): $3{,}214$. Desde la moda: $2{,}344$. En NumPy: `k=np.arange(60); p=stats.poisson.pmf(k,3)` y `(p*(k+1)).sum()` para el primero; para el segundo, `idx=np.lexsort((k,-p)); pos=np.empty(60,int); pos[idx]=np.arange(60); (p*(pos+1)).sum()`; para el tercero, `(p*(abs(k-3)+1)).sum()`. La moda gana a la lista ordenada porque usa también el orden de $F$ para decidir hacia qué lado ir.

**Ejercicio 3.8** ★★☆. Para la mezcla de duraciones (0,8 de media 2 y 0,2 de media 12), calcula la media, la varianza y $P(X>20)$ y comprueba con una simulación de $10^5$ duraciones con `default_rng(2026)`.

**Pista.** Media: $\sum p_im_i$. $E(X^2)=\sum p_i\cdot2m_i^2$ (la exponencial tiene $E(X^2)=2m^2$). Para simular usa dos arreglos de uniformes: uno para la moneda y otro para la inversa.

**Solución.** Media 4; $E(X^2)=2(0{,}8\cdot4+0{,}2\cdot144)=64$, varianza $64-16=48$ (desviación 6,93); $P(X>20)=0{,}8e^{-10}+0{,}2e^{-5/3}=0{,}03781$. En código: `rng=np.random.default_rng(2026); n=100000; c=rng.random(n)<0.8; x=np.where(c,-2*np.log(1-rng.random(n)),-12*np.log(1-rng.random(n)))`. Sale media $4{,}0095$, desviación $7{,}019$ y fracción mayor de 20 igual a $0{,}03835$, compatibles con los exactos.

**Ejercicio 3.9** ★★★. Demuestra que si $U\sim U(0,1)$ y $F$ es una función de distribución, $F^{\leftarrow}(U^{1/n})$ tiene la distribución del máximo de $n$ variables independientes con función de distribución $F$ (para uniformes, el máximo como $U^{1/n}$ es el resultado del [cap. 5](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html); aquí se generaliza). Con las duraciones exponenciales de media 4, ¿cuánto vale la duración máxima esperada entre 3 llamadas? Comprueba con una simulación.

**Pista.** Si $X_1,\dots,X_n$ son independientes, $P(\max\le x)=F(x)^n$. Y $P(U^{1/n}\le t)=t^n$.

**Solución.** Por la [(3.2)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-galois), $P\bigl(F^{\leftarrow}(U^{1/n})\le x\bigr)=P\bigl(U^{1/n}\le F(x)\bigr)=P\bigl(U\le F(x)^n\bigr)=F(x)^n=P(\max\le x)$. Con una sola uniforme, sin generar los $n$ valores ni ordenarlos. Para tres exponenciales de media 4, $E(\max)=4\bigl(1+\tfrac12+\tfrac13\bigr)=7{,}33$ minutos. En una simulación: `x=-4*np.log(1-rng.random(10**5)**(1/3)); x.mean()` da un valor cercano.

**Ejercicio 3.10** ★★★. Demuestra que $F^{\leftarrow}$ es no decreciente y continua por la izquierda.

**Pista.** Para lo primero, si $u\le u'$ entonces $A_{u'}\subset A_u$. Para lo segundo, toma $u_n\uparrow u$ y usa la [(3.2)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-galois) con $a=\lim F^{\leftarrow}(u_n)$.

**Solución.** *No decreciente.* Si $u\le u'$, todo $y$ con $F(y)\ge u'$ cumple $F(y)\ge u$, así que $A_{u'}\subset A_u$ y el ínfimo del conjunto menor es mayor o igual: $F^{\leftarrow}(u)\le F^{\leftarrow}(u')$. *Continua por la izquierda.* Sea $u_n\uparrow u$ con $u_n<u$. Por lo anterior, $F^{\leftarrow}(u_n)$ crece y está acotada por $F^{\leftarrow}(u)$; sea $a$ su límite, $a\le F^{\leftarrow}(u)$. Para todo $n$, $F^{\leftarrow}(u_n)\le a$, y por la [(3.2)](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html#eq:sim03-galois) eso es $u_n\le F(a)$. Pasando al límite, $u\le F(a)$, y otra vez por la equivalencia, $F^{\leftarrow}(u)\le a$. Entonces $a=F^{\leftarrow}(u)$. (A la derecha no es continua en general: es el salto de 2 a 3 de la figura del espejo.)

## Con la IA

### Prompt para la IA: Revisa mi tabla del alias

```
Te paso las probabilidades de 6 valores y la tabla de propios y alias que armé a mano con el algoritmo de Vose. Comprueba que cada columna suma 1/6 y que cada valor recibe en total su probabilidad. Si hay un error, dime en qué paso apareció, sin darme la tabla corregida.
```

### Prompt para la IA: ¿Inversión, rechazo o composición?

```
Te describo una variable que necesito simular en un centro de atención (una duración con densidad por tramos, o una discreta con miles de valores). Dime si conviene la inversa, la composición o el alias, su costo por dato y qué comprobar con una prueba de ajuste. No escribas el código: explícame el razonamiento.
```

## La idea clave

La función cuantil $F^{\leftarrow}(u)=\inf\{x:F(x)\ge u\}$ cumple $F^{\leftarrow}(u)\le x\iff u\le F(x)$, y de ahí sale que $F^{\leftarrow}(U)$ tiene función de distribución $F$ para cualquier $F$, discreta o continua. En el caso discreto la inversión es buscar en la tabla acumulada: cuesta $1+E(X)$ comparaciones desde 0, menos si se empieza en la moda (6,63 contra 51 para una Poisson de media 50) o con una tabla guía (a lo más 3), y nada con el método del alias, que reparte cualquier distribución de $k$ valores en $k$ columnas con a lo más dos valores. En el caso continuo es una fórmula cuando $F$ se despeja ($-\ln U/\lambda$, Weibull, Pareto, logística) y, cuando no, una ecuación que se resuelve con bisección (siempre) o con Newton (rápido, con respaldo). La composición genera mezclas con una moneda y la inversa del componente: con la misma media de 4 minutos, una mezcla de rápidas y largas tiene desviación 6,93 y casi seis veces más llamadas de más de 20 minutos. **Si se sabe invertir la función de distribución, una uniforme basta para generar cualquier variable.**

## Pruébate

### Pruébate

- **¿Por qué hace falta la cuantil generalizada y no solo $F^{-1}$?**
  Respuesta: Porque $F$ puede tener saltos y tramos planos; la cuantil siempre existe y cumple $F^{\leftarrow}(u)\le x\iff u\le F(x)$.
- **¿Cuál es la cuantil de una exponencial de media 5 minutos y qué hace el truco de usar $U$ en lugar de $1-U$?**
  Respuesta: $-5\ln(1-u)$; como $1-U$ es uniforme, $-5\ln U$ tiene la misma ley, aunque pierde la monotonía en $u$.
- **¿Cuántas comparaciones hace en promedio la búsqueda secuencial de una Poisson de media 50 desde cero y desde la moda?**
  Respuesta: 51 desde cero ($1+E(X)$) y 6,63 desde la moda ($1+E|X-50|$).
- **¿Qué orden de la lista minimiza las comparaciones y por qué?**
  Respuesta: De mayor a menor probabilidad: intercambiar vecinos desordenados reduce el costo en $q_{i+1}-q_i$.
- **¿Qué garantiza el teorema del alias?**
  Respuesta: Que cualquier distribución de $k$ valores cabe en $k$ columnas de altura $1/k$ con a lo más dos valores cada una.
- **¿Cuándo falla Newton al invertir una $F$ y qué lo arregla?**
  Respuesta: Cuando la densidad es casi 0 o se parte lejos de la raíz; la bisección de respaldo mantiene la raíz acotada.
- **¿Cómo se genera una mezcla por composición y qué se pierde?**
  Respuesta: Una moneda elige el componente y su inversa da el valor; se usan dos uniformes y se pierde la monotonía en una sola $U$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué algoritmo usan `scipy.special.ndtri` y `qnorm` de R para la cuantil de la normal?
   Pista: busca «Wichura normal quantile function algorithm».
2. ¿Cómo se genera una variable truncada, por ejemplo una exponencial condicionada a durar más de 10 minutos, con la inversa?
   Pista: busca «truncated distribution inverse transform sampling».
3. ¿Cómo se genera una Poisson de media muy grande, donde la recurrencia no sirve?
   Pista: busca «Poisson random variate generation transformed rejection Hörmann».
4. ¿Por qué `numpy.random.Generator` usa el zigurat para la normal si la inversa es monótona y exacta?
   Pista: busca «ziggurat algorithm versus inversion speed normal random numbers».
5. ¿Qué es la distribución hiperexponencial y por qué modela tiempos de servicio muy variables?
   Pista: busca «hyperexponential distribution coefficient of variation».

## Para saber más

### Para saber más

- [Inverse transform sampling](https://en.wikipedia.org/wiki/Inverse_transform_sampling) · el método y su demostración, en inglés
- [Quantile function](https://en.wikipedia.org/wiki/Quantile_function) · la función cuantil y la inversa generalizada, en inglés
- [Alias method](https://en.wikipedia.org/wiki/Alias_method) · el método de Walker y el algoritmo de Vose, en inglés
- [Pareto distribution](https://en.wikipedia.org/wiki/Pareto_distribution) · la cola pesada y cuándo existen la media y la varianza, en inglés
- [scipy.stats.rv_continuous.ppf](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.rv_continuous.ppf.html) · la cuantil en SciPy, en inglés
- [numpy.random.Generator.choice](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.choice.html) · muestrear de una lista con probabilidades, en inglés
