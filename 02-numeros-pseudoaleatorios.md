---
titulo: "Variables pseudoaleatorias y sus pruebas"
curso: "Simulación"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Variables pseudoaleatorias y sus pruebas

*Toda simulación del curso parte de una lista de números que parecen sacados al azar entre 0 y 1. Pero una computadora es determinista: cada número sale del anterior por una cuenta. Un congruencial de módulo 16 con a = 5 y c = 3 recorre los 16 estados antes de repetirse; con a = 7 se queda en un ciclo de 4. Y RANDU, un generador usado durante décadas, parecía bueno en una prueba de una dimensión y, sin embargo, todos sus tríos consecutivos caen en solo 15 planos. El capítulo demuestra cuándo un congruencial tiene el periodo máximo (Hull y Dobell), por qué sus puntos caen en retículas (Marsaglia), qué generadores se usan hoy y cómo se prueban: uniformidad con ji cuadrada y Kolmogorov-Smirnov, independencia con rachas y la prueba espectral.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html) dejó una promesa: si se sabe sortear $U\sim U(0,1)$, se puede estimar casi cualquier esperanza. Los capítulos 3 a 6 convierten uniformes en cualquier distribución, vector o proceso. Este capítulo se ocupa de la materia prima: de dónde salen las uniformes, qué tan buenas son y cómo se prueba que lo sean. Se usan la distribución uniforme y las transformaciones de [Probabilidad (cap. 6)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html); la teoría de los contrastes de hipótesis está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/), y aquí solo se aplican. Para la práctica hace falta la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html).

**Observación 2.1** (El congruencial chico). **El congruencial chico** es el ejemplo de juguete del capítulo: un generador con módulo $m=16$, tan pequeño que se puede dibujar entero. Sirve para ver periodos, ciclos y retículas con los ojos. Su pariente grande y malo, **RANDU**, aparece en la tercera sección. Los parámetros del congruencial chico son de juguete; los de RANDU y los de las bibliotecas son reales. Los laboratorios y la práctica usan la semilla 2026 donde cabe.

## Números aleatorios y pseudoaleatorios: un algoritmo determinista que debe parecer azar

> **Imagínalo así.** Una coreografía de mil bailarines puede parecer un tumulto desordenado desde la tribuna, y aun así cada paso está escrito en el guion. Quien tiene el guion y la posición inicial puede repetir la función idéntica. Un generador pseudoaleatorio es ese guion: se ve desordenado, pero todo se puede repetir.

Lo que la simulación necesita es una sucesión $U_1,U_2,\dots$ independientes y con distribución $U(0,1)$. Ninguna computadora la produce: lo que tiene son números de una **sucesión determinista** (*deterministic sequence*) que, ante las pruebas, se porta como si lo fuera.

**Definición 2.2** (generador pseudoaleatorio). Un **generador pseudoaleatorio** (*pseudorandom number generator*) es una terna $(S,T,G)$: un conjunto finito de **estados** $S$, una **transición** $T:S\to S$ y una **salida** $G:S\to[0,1)$. Dada una **semilla** (*seed*) $s_0\in S$, produce $s_k=T(s_{k-1})$ y $u_k=G(s_k)$ para $k\ge1$.

Dos propiedades salen de que $S$ sea finito.

**Proposición 2.3** (toda sucesión de un generador se repite). Si $S$ tiene $N$ estados, existen $r\ge0$ y $\ell\ge1$ con $r+\ell\le N$ tales que $s_{k+\ell}=s_k$ para todo $k\ge r$. El menor $\ell$ es el **periodo** (*period*). Si $T$ es una biyección, la sucesión es periódica desde el principio ($r=0$).

**Demostración · [Proposición 2.3](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-periodo).** Los estados $s_0,s_1,\dots,s_N$ son $N+1$ en un conjunto de $N$: dos coinciden, $s_i=s_j$ con $i<j\le N$. Como cada estado determina el siguiente, $s_{i+t}=s_{j+t}$ para todo $t\ge0$. Con $r=i$ y $\ell=j-i$ se cumple $r+\ell=j\le N$. Si $T$ es una biyección y $r$ es el menor posible con $r>0$, entonces $s_{r-1}=T^{-1}(s_r)=T^{-1}(s_{r+\ell})=s_{r+\ell-1}$, contra la minimalidad de $r$. $\blacksquare$

∎

Por eso ninguna sucesión de un generador es «de verdad» independiente. Se pide un periodo enorme, que pase las pruebas de las secciones 5 y 6 y que sea **reproducible** (*reproducible*): la misma semilla y el mismo algoritmo dan la misma sucesión. Esa propiedad, que parece un defecto, es la gran ventaja: un experimento se puede repetir y depurar.

**Definición 2.4** (lo que se le pide a un generador). **(i)** Periodo muy largo, mucho mayor que los números que se van a usar. **(ii)** Uniformidad: cualquier $d$-tupla de salidas consecutivas es uniforme en $[0,1)^d$ para $d$ moderado. **(iii)** Independencia aparente: las pruebas estadísticas no distinguen la sucesión de una de variables independientes. **(iv)** Velocidad y poco uso de memoria. **(v)** Reproducibilidad y la posibilidad de partir la sucesión en **flujos** (*streams*) independientes para cálculo en paralelo.

## Generadores congruenciales lineales y el teorema de periodo máximo de Hull y Dobell

El generador clásico, de Lehmer (1949) y de Thomson y Rotenberg (1958), es una sola línea.

**Definición 2.5** (congruencial lineal). Dados el **módulo** $m\ge2$, el **multiplicador** $a$, el **incremento** $c$ y la semilla $x_0\in\{0,\dots,m-1\}$, el **generador congruencial lineal** (*linear congruential generator*, LCG) es

$$
x_{k+1}=(a\,x_k+c)\bmod m,\qquad u_k=\frac{x_k}{m}\in[0,1).\tag{2.1}
$$

Con $c=0$ se llama **multiplicativo**; con $c\ne0$, **mixto**. El estado es $x_k$, así que hay $N=m$ estados y el periodo es a lo más $m$.

*Diagrama: **El congruencial como algoritmo.** Se eligen $a,c,m$ y la semilla; en cada vuelta se calcula el estado siguiente $x\leftarrow(ax+c)\bmod m$, se divide entre $m$ y se entrega $u$. Debajo, la traza del congruencial chico con $m=16$, $a=5$, $c=3$ y $x_0=7$: $6,1,8,11,10,5,12,15,\dots$* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-1))

Con $m=16$, $a=5$, $c=3$ y $x_0=0$ se recorre 0, 3, 2, 13, 4, 7, 6, 1, 8, 11, 10, 5, 12, 15, 14, 9 y se vuelve a 0: **periodo 16**. Con $a=7$, $c=3$ la sucesión desde 0 es $0,3,8,11$: **periodo 4**. Con $a=5$, $c=4$ el periodo depende de la semilla: desde $x_0=1$ es 2 y desde 0 es 4.

*Diagrama: **El ciclo de un generador como un reloj.** Los 16 estados de un congruencial de módulo 16 como las horas de un reloj. Con $a=5$, $c=3$ (izquierda) hay una sola órbita que pasa por todas las horas. Con $a=7$, $c=3$ (derecha) el reloj se parte en cuatro ciclos de cuatro estados y la semilla 0 solo ve uno.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-2))

¿Qué decide el periodo? Una receta simple: $a-1$ debe ser divisible por todos los primos de $m$, y por 4 si $4\mid m$, y $c$ debe ser primo relativo a $m$. El resultado se llama teorema de Hull y Dobell (1962).

**Teorema 2.6** (Hull y Dobell: periodo máximo del congruencial mixto). Sean $m\ge2$ y $0\le a,c<m$. La función $f(x)=(ax+c)\bmod m$ es un solo ciclo de longitud $m$ (con cualquier semilla el periodo es $m$) si y solo si se cumplen las tres condiciones: **(i)** $\gcd(c,m)=1$; **(ii)** todo primo $p$ que divide a $m$ divide a $a-1$; **(iii)** si $4\mid m$, entonces $4\mid a-1$.

La demostración necesita dos hechos y un lema de teoría de números que se **enuncia** (la valuación $v_p(n)$ es el exponente de $p$ en $n$).

**Lema 2.7** (proyección de un ciclo). Si $f$ es un ciclo de longitud $m$ y $d\mid m$, entonces la función inducida $\bar f(x)=(ax+c)\bmod d$ en $\{0,\dots,d-1\}$ es un ciclo de longitud $d$.

**Demostración · [Lema 2.7](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-proy).** Como $f$ es un ciclo, es una biyección de $\mathbb Z_m$, así que $a$ es invertible módulo $m$ y por tanto módulo $d$: $\bar f$ es una biyección de $\mathbb Z_d$. La órbita $x_0,f(x_0),f^2(x_0),\dots$ recorre los $m$ residuos módulo $m$ y, reducida módulo $d$, recorre los $d$ residuos módulo $d$: es la órbita de $\bar f$ desde $x_0\bmod d$. Por la [Proposición 2.3](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-periodo), la órbita de una biyección es periódica desde el inicio y con periodo a lo más $d$; como pasa por los $d$ residuos distintos, su periodo es exactamente $d$: $\bar f$ es un ciclo de longitud $d$. $\blacksquare$

∎

**Lema 2.8** (exponente de un primo en $a^n-1$, sin demostración). Sea $p$ primo y $a\ne1$ un entero con $a\equiv1\pmod p$, y además $a\equiv1\pmod 4$ si $p=2$. Entonces para todo $n\ge1$,

$$
v_p(a^n-1)=v_p(a-1)+v_p(n).\tag{2.2}
$$

La idea: $a^n-1=(a-1)\,s_n$ con $s_n=1+a+\dots+a^{n-1}$. Si $p\nmid n$, $s_n\equiv n\not\equiv0\pmod p$; para $n=p$, $s_p\equiv p\pmod{p^2}$ (aquí interviene la condición sobre 4 cuando $p=2$); el caso general se obtiene escribiendo $n=p^jr$ con $p\nmid r$ y aplicando lo anterior $j$ veces. Es el **lema del levantamiento del exponente** (*lifting the exponent*).

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-hd).** Sean $m=p_1^{e_1}\cdots p_r^{e_r}$ y $s_n=1+a+\dots+a^{n-1}$ (con $s_0=0$). Por inducción, $f^n(x)=a^nx+c\,s_n$, y en particular $f^n(0)=c\,s_n$.

**Necesidad.** Supón que $f$ es un ciclo de longitud $m$. Sea $p$ un primo de $m$. Por el [Lema 2.7](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-proy) con $d=p$, $\bar f(x)=ax+c$ en $\mathbb Z_p$ es un ciclo de longitud $p\ge2$, en particular **no tiene puntos fijos**. Si $p\mid c$, entonces $\bar f(0)=0$ es un punto fijo: contradicción, así que $p\nmid c$; como esto vale para todo primo de $m$, $\gcd(c,m)=1$, la condición (i). Si $a\not\equiv1\pmod p$, $1-a$ es invertible módulo $p$ y $x^*=c(1-a)^{-1}$ cumple $ax^*+c=x^*$: otro punto fijo, imposible. Así $p\mid a-1$: la condición (ii). Si $4\mid m$, el [Lema 2.7](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-proy) con $d=4$ da un ciclo de longitud 4 de $x\mapsto ax+c$ en $\mathbb Z_4$; por (i) y (ii), $c$ y $a$ son impares. Si fuera $a\equiv3\pmod4$, entonces $f(f(x))=a^2x+(a+1)c\equiv x\pmod 4$ (porque $a^2\equiv1$ y $4\mid a+1$), y $f\circ f$ sería la identidad: no hay ciclo de longitud 4. Luego $a\equiv1\pmod4$: la condición (iii).

**Suficiencia.** Se supone (i), (ii) y (iii). *Paso 1: una potencia de primo.* Sea $q=p^e$ con $p\mid a-1$, $p\nmid c$, y $4\mid a-1$ si $p=2$ y $e\ge2$. Se ve que $f^n(0)=c\,s_n\equiv0\pmod q$ si y solo si $q\mid n$. Como $p\nmid c$, $c\,s_n\equiv0\pmod q$ equivale a $q\mid s_n$, o sea a $v_p(s_n)\ge e$. Si $a=1$, $s_n=n$ y listo. Si $a\ne1$ y vale el [Lema 2.8](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-lte) (es decir, $p$ impar, o $p=2$ con $4\mid a-1$), $v_p(s_n)=v_p(a^n-1)-v_p(a-1)=v_p(n)$, y $v_p(n)\ge e$ equivale a $p^e\mid n$. Queda el caso $p=2$, $e=1$ con $a$ impar: $s_n$ es suma de $n$ impares, así que $s_n\equiv n\pmod 2$ y de nuevo $2\mid s_n$ si y solo si $2\mid n$. *Paso 2: todas las potencias a la vez* (nótese que $a$ es invertible módulo $m$, porque $a\equiv1$ módulo cada primo de $m$). Con el paso 1, $f^n(0)\equiv0\pmod{p_i^{e_i}}$ para todo $i$ si y solo si $p_i^{e_i}\mid n$ para todo $i$, es decir, si y solo si $m\mid n$ (los $p_i^{e_i}$ son primos relativos). Así el menor $n\ge1$ con $f^n(0)=0$ es exactamente $m$: la órbita de 0 vuelve a 0 después de $m$ pasos, y los $m$ puntos $0,f(0),\dots,f^{m-1}(0)$ son distintos (si dos coincidieran, la órbita volvería a 0 antes de $m$ pasos). Son todos los residuos: $f$ es un ciclo de longitud $m$. $\blacksquare$

∎

**Ejemplo 2.9** (aplicar Hull y Dobell). Con $m=16=2^4$ el único primo es 2 y $4\mid16$: se pide $c$ impar y $a\equiv1\pmod4$. Funcionan $a=5,c=3$, pero no $a=7$ ($4\nmid6$) ni $c=4$ ($\gcd(4,16)=4$). Con $m=2^{31}$ basta $a\equiv1\pmod 4$ y $c$ impar. Para $m=64$ hay $16\cdot32=512$ pares $(a,c)$ con periodo completo, los mismos que da la fuerza bruta.

*Diagrama: **Hull y Dobell como decisión.** Tres preguntas en orden: ¿$\gcd(c,m)=1$?, ¿todo primo de $m$ divide a $a-1$?, ¿si $4\mid m$, $4\mid a-1$? Cada «no» da un periodo menor que $m$ y las tres «sí» dan el periodo máximo. Los tres ejemplos con $m=16$ de arriba cae cada uno en su salida.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-3))

> **Laboratorio interactivo: Hull y Dobell: elige a, c y m y mira el periodo del congruencial y qué condición del teorema se cumple o falla**
>
> Elige $a$, $c$, $m$ y la semilla (o pulsa un ejemplo). La lista marca cada condición con «cumple» o «falla» y la gráfica muestra los estados sobre un círculo con una flecha de cada uno al siguiente (con $m>48$ muestra $x_k$ contra $k$). La lectura compara el periodo que dice el teorema con el que se obtiene al iterar, y el botón de contar hace la comparación para todos los pares $(a,c)$ de un $m\le256$: coinciden siempre.
>
> El teorema de Hull y Dobell dice cuándo el periodo es m, es decir, cuándo el generador visita todos los estados antes de repetirse. La lectura compara lo que dice el teorema con lo que se obtiene al iterar. Con c = 0 el teorema no aplica: el periodo máximo es m − 1 y lo alcanza un multiplicador que sea raíz primitiva cuando m es primo.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-lab-3

**El caso multiplicativo.** Con $c=0$, $x_k=a^kx_0\bmod m$ y el estado 0 es absorbente, así que el periodo nunca llega a $m$. Para $m$ primo, el periodo máximo es $m-1$ y se alcanza exactamente cuando $a$ es una **raíz primitiva** (*primitive root*) módulo $m$, esto es, cuando su orden multiplicativo es $m-1$ (teorema de la teoría elemental de números, que se enuncia sin demostración; el ejemplo $m=31$, $a=3$ lo cumple y su periodo es 30). Para $m=2^e$ con $e\ge3$, el periodo máximo es $2^{e-2}$ y se alcanza con $a\equiv3$ o $5\pmod 8$ y semilla impar: con $m=64$, $a=13\equiv5\pmod8$, periodo 16. Es el caso de RANDU, $m=2^{31}$ y $a=65539\equiv3\pmod8$, cuyo periodo es $2^{29}=536\,870\,912$ con semilla impar (ejercicio 2.3).

**Un periodo completo no hace bueno a un generador.** Hull y Dobell garantizan que no se repite antes de tiempo, no que los números parezcan independientes. Con $m=2^e$, los $j$ bits más bajos de $x_k$ tienen periodo exactamente $2^j$ y el último solo alterna $0,1,0,1,\dots$ (ejercicio 2.4): por eso importan los bits **altos** y la estructura que sigue.

## La estructura en retículo: el teorema de Marsaglia y el caso RANDU

Los puntos de un congruencial forman un **retículo** (*lattice*): una cuadrícula regular, posiblemente torcida, que se repite en todo el espacio. Toma pares consecutivos $(u_k,u_{k+1})$ de un congruencial y dibújalos en el cuadrado unidad. Con $m=16$, $a=5$, $c=3$ son 16 puntos de una cuadrícula torcida. Con $m=256$ y $a=137$ son 256 puntos sobre 21 rectas paralelas. Con $m=256$ y $a=129$, todos caen en **tres** rectas paralelas a la diagonal, y eso a pesar de que el periodo es completo.

*Diagrama: **Pares consecutivos y rectas.** Los 256 pares de dos congruenciales con $m=256$ y $c=1$. A la izquierda, $a=137$: 21 rectas ocupadas, separadas 0,06. A la derecha, $a=129$ (cumple Hull y Dobell): tres rectas. Las rectas son los niveles de $z_1u+z_2v$ para el vector entero $z$ más corto que cumple la condición de la proposición que sigue; esos vectores forman la **red dual** (*dual lattice*).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-4))

El hecho que explica estas rectas, y sus generalizaciones, es elemental.

**Proposición 2.10** (las $d$-tuplas caen en hiperplanos). Sea $z=(z_1,\dots,z_d)\in\mathbb Z^d$ con $z_1+z_2a+z_3a^2+\dots+z_da^{d-1}\equiv0\pmod m$. Para un congruencial con $x_{k+1}=(ax_k+c)\bmod m$ existe una constante $\varepsilon\in[0,1)$, que depende solo de $z$, $a$, $c$, $m$, tal que todas las $d$-tuplas $(u_k,\dots,u_{k+d-1})$ cumplen $z\cdot u_k\in\varepsilon+\mathbb Z$. Con $c=0$, $\varepsilon=0$: $z\cdot u_k$ es un entero.

**Demostración · [Proposición 2.10](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-planos).** Como $x_{k+j}=a^jx_k+c\,s_j\pmod m$ con $s_j=1+a+\dots+a^{j-1}$,

$$
\sum_{j=0}^{d-1}z_{j+1}x_{k+j}\equiv x_k\sum_{j=0}^{d-1}z_{j+1}a^j+c\sum_{j=0}^{d-1}z_{j+1}s_j\equiv0+\gamma\pmod m,
$$

donde $\gamma$ no depende de $k$. Dividiendo entre $m$, $z\cdot u_k\equiv\gamma/m\pmod1$. Con $c=0$ se tiene $\gamma=0$. $\blacksquare$

∎

Como $u_k\in[0,1)^d$, $z\cdot u_k$ vive en un intervalo de largo $\|z\|_1=\sum|z_i|$, y por tanto toma a lo más $\lfloor\|z\|_1\rfloor+1$ valores del conjunto $\varepsilon+\mathbb Z$: los puntos están en esa cantidad de hiperplanos paralelos, separados $1/\|z\|_2$. Lo único que falta es saber cuán corto puede ser $z$: hay siempre uno corto.

**Teorema 2.11** (Marsaglia (1968)). Todas las $d$-tuplas consecutivas de un congruencial de módulo $m$ caen en una familia de a lo más $\lfloor(d!\,m)^{1/d}\rfloor+1$ hiperplanos paralelos.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-marsaglia).** El conjunto $\Lambda=\{z\in\mathbb Z^d:\ z_1+az_2+\dots+a^{d-1}z_d\equiv0\pmod m\}$ es un retículo de $\mathbb Z^d$ de índice $m$ (es el núcleo del homomorfismo sobreyectivo $z\mapsto(z_1+az_2+\dots)\bmod m$), de determinante $m$. El cuerpo $\{z:\|z\|_1\le r\}$ es convexo, simétrico y tiene volumen $2^dr^d/d!$. Por el **teorema de Minkowski** (*Minkowski's convex body theorem*, que se enuncia sin demostrar: un cuerpo convexo simétrico de volumen mayor que $2^d\det\Lambda$ contiene un punto no nulo del retículo), si $2^dr^d/d!>2^dm$, es decir, $r>(d!\,m)^{1/d}$, hay un $z\in\Lambda$ no nulo con $\|z\|_1\le r$; como hay finitos puntos del retículo en un cuerpo acotado, existe $z\ne0$ con $\|z\|_1\le(d!\,m)^{1/d}$. La [Proposición 2.10](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-planos) da el recuento. $\blacksquare$

∎

Las cotas para $m=2^{31}$: $\sqrt{2m}=65\,536$ rectas en el plano, $(6m)^{1/3}\approx2\,344$ planos en el espacio y $(24m)^{1/4}\approx476$ hiperplanos en dimensión 4. Un generador razonable no está lejos de esas cotas. RANDU está a años luz.

**Definición 2.12** (RANDU). **RANDU** es el congruencial multiplicativo con $a=65\,539=2^{16}+3$ y $m=2^{31}$, y $c=0$. Se distribuyó con las computadoras de IBM en los años sesenta, y sirvió por mucho tiempo en la ciencia aplicada. Su multiplicador se escogió porque $2^{16}+3$ hace barata la multiplicación en una máquina de 32 bits.

**Teorema 2.13** (la relación de RANDU). Para RANDU, $x_{k+2}\equiv6x_{k+1}-9x_k\pmod{2^{31}}$. En consecuencia $9u_k-6u_{k+1}+u_{k+2}$ es un entero, y como cada $u\in(0,1)$, ese entero está entre $-5$ y $9$: todos los tríos consecutivos caen en **a lo más 15 planos paralelos**, separados $1/\sqrt{118}=0{,}0921$.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-randu-rel).** Con $a=2^{16}+3$: $a^2=2^{32}+6\cdot2^{16}+9=2^{32}+6(a-3)+9=2^{32}+6a-9$, y como $2^{32}\equiv0\pmod{2^{31}}$, $a^2\equiv6a-9$. Entonces $x_{k+2}=a^2x_k\equiv6ax_k-9x_k=6x_{k+1}-9x_k$. Es el caso $z=(9,-6,1)$ de la [Proposición 2.10](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-planos): $9-6a+a^2\equiv9-6a+6a-9=0$. Dividiendo entre $2^{31}$, $9u_k-6u_{k+1}+u_{k+2}\in\mathbb Z$. Como $u_k,u_{k+1},u_{k+2}\in(0,1)$, esa combinación está en $(-6,10)$ (se acerca a $-6$ cuando $u,w\to0$ y $v\to1$, y a $10$ cuando $u,w\to1$ y $v\to0$, sin alcanzarlos), así que vale un entero de $-5$ a $9$: 15 valores. La distancia entre dos planos $9u-6v+w=k$ y $=k+1$ es $1/\|(9,-6,1)\|=1/\sqrt{118}$. $\blacksquare$

∎

Con un millón de tríos de RANDU (semilla 1) aparecen **los 15 valores** de $k$, con frecuencias desde 0,9 % en los extremos ($k=-5$ y $k=9$) hasta 11,2 % en el centro. El vector $(9,-6,1)$ es además el más corto de la red dual (se verifica buscando entre todos los vectores con coordenadas de valor absoluto $\le 12$), de longitud $\sqrt{118}=10{,}86$ y de norma 1 $\|z\|_1=9+6+1=16$, muy por debajo de la cota de Marsaglia $\|z\|_1\le2344$ (que mide en norma 1).

*Diagrama: **RANDU, vista de dos maneras.** Los mismos 3 000 tríos consecutivos en el cubo unidad. A la izquierda, desde un ángulo cualquiera: una nube. A la derecha, mirando paralelo a los planos $9u-6v+w=k$: todos los puntos se alinean en 15 franjas.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-5))

*Diagrama: **Los 15 planos.** Frecuencia del entero $k=9u-6v+w$ en un millón de tríos de RANDU: de $-5$ a $9$, con un máximo de 11,2 % y mínimos de 0,9 %. Cada valor de $k$ es un plano; el resto del cubo está vacío.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-6))

> **Laboratorio interactivo: Un congruencial en el plano: cambia a, c y m y mira los pares consecutivos caer en pocas rectas o llenar el cuadrado**
>
> Elige $m$, $a$ y $c$ (o un ejemplo). Los puntos son los pares $(u_k,u_{k+1})$; las rectas naranjas son los niveles de $z_1u+z_2v$ para el vector más corto de la red dual, que se calcula con la reducción de Lagrange y Gauss. Con $m=256$, $a=129$ verás tres rectas; con $a=137$, 21 rectas. Con $a=1$ los puntos caen en una sola recta paralela a la diagonal. Con RANDU (módulo $2^{31}$) el plano luce bien: la estructura mala vive en tres dimensiones.
>
> Cada punto es un par de números consecutivos del generador, con semilla x₀ = 1. Con m pequeño se ve la retícula entera; con m grande y un mal multiplicador, los puntos se apilan en pocas rectas paralelas. Las rectas se calculan con el vector más corto de la red dual (reducción de Lagrange y Gauss), y la lectura da su separación.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-lab-1

En dos dimensiones, el vector más corto es $(-32765,32767)$, de longitud 46 338: sus 65 533 rectas posibles (a lo más $|z_1|+|z_2|+1$) llenan el plano: la estructura mala solo se ve en tres.

> **Laboratorio interactivo: RANDU en tres dimensiones: gira la nube de tríos consecutivos hasta ver los 15 planos**
>
> Arrastra la nube con el ratón o el dedo, o mueve el giro y la inclinación. «Mirar de canto» pone la cámara paralela a los planos: 15 franjas verticales, y al girar unos grados la estructura se disuelve. Con el generador bueno no hay posición donde se vea una. La lectura comprueba con enteros exactos que cada trío cumple $9u-6v+w=k$ con $k$ entero.
>
> Arrastra con el ratón o con el dedo para girar, o usa los deslizadores. «Mirar de canto» coloca la cámara paralela a los planos 9u − 6v + w = k: en RANDU se cuentan 15 franjas verticales; gira unos grados y la estructura se disuelve. Con el generador bueno no hay posición donde aparezca.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-lab-2

Una simulación en tres dimensiones con RANDU **no ve** el espacio entre los planos. Un generador se juzga por **todas** sus $d$-tuplas, no por un solo número.

## Generadores modernos: Mersenne Twister, PCG y Philox; semillas, flujos y reproducibilidad

Tres generadores se reparten el trabajo hoy.

**MT19937**, el **Mersenne Twister** (Matsumoto y Nishimura, 1998; su nombre viene de su periodo, el primo de Mersenne $2^{19937}-1$), tiene un estado de 624 palabras de 32 bits. Es lineal sobre el cuerpo de dos elementos (desplazamientos y **XOR**, *exclusive or*: la suma de bits módulo 2, que da 1 si los bits son distintos), está equidistribuido en 623 dimensiones y es el de `random` en Python y R. Por ser lineal sobre $\mathbb F_2$, las pruebas de complejidad lineal de TestU01 lo detectan.

**PCG** (O'Neill, 2014) es un congruencial lineal con estado de 128 bits (módulo $2^{128}$), pero con una idea nueva: la **salida no es el estado**, sino una permutación de sus bits (en **PCG64**, la versión de PCG con estado de 128 bits, la salida es XSL-RR, *xor shift low, random rotate*: se combinan con XOR los bits altos con los bajos y se rota el resultado). La retícula del estado queda escondida. Su periodo es $2^{128}$ y admite $2^{127}$ flujos distintos. Es el generador de `numpy.random.default_rng`.

**Philox** (Salmon y otros, 2011) es un generador **por contador** (*counter-based*): la salida $k$ es un **cifrado de bloque** (*block cipher*: un algoritmo de criptografía que revuelve un bloque de bits con una clave), de pocas rondas, del contador $k$. No hay estado que se vaya actualizando: se puede calcular la salida $k$ sin las anteriores, con lo que cada hilo de una **GPU** (*graphics processing unit*, unidad de procesamiento gráfico) calcula la suya. Está en NumPy (`Philox`) y en cuRAND (de NVIDIA); **JAX** (biblioteca de Google para calcular en GPU) usa una familia parecida (Threefry) y reparte el azar partiendo claves con `jax.random.split`.

*Diagrama: **Tres generadores y un reparto de flujos.** A la izquierda, las tarjetas de MT19937, PCG64 y Philox con su estado, su periodo y dónde se usan. A la derecha, la semilla 2026 pasa por `SeedSequence`, que mezcla sus bits; `spawn(3)` produce tres semillas hijas y cada una alimenta un `PCG64`: tres flujos que no se solapan ni se parecen.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-7))

**Semillas y reproducibilidad.** La semilla es el único dato que hay que guardar para repetir un experimento. Tres reglas, que valen en todos los lenguajes:

1. **Fijar la semilla y registrarla.** Un experimento sin semilla no se puede depurar; el curso usa 2026.
2. **Una semilla no es un flujo.** Dos corridas con semillas cualesquiera no son, en general, independientes. Con un congruencial, las semillas $1,2,3,\dots$ producen primeras salidas casi proporcionales a la semilla ($x_1=65539\,s\bmod2^{31}$ para RANDU): las corridas vecinas se parecen. Para repartir el trabajo se usan **flujos** diseñados: `SeedSequence.spawn` en NumPy, el parámetro de clave de Philox, los saltos de PCG o las claves de JAX.
3. **El orden importa.** La misma semilla da la misma sucesión solo si se consumen los números en el mismo orden; con un flujo por tarea, el resultado no depende de cuántos procesadores haya.

```
import numpy as np

semilla = np.random.SeedSequence(2026)
hijos = semilla.spawn(3)                      # tres semillas hijas independientes
generadores = [np.random.default_rng(h) for h in hijos]
print([g.random(2).round(4).tolist() for g in generadores])
```

> **Laboratorio interactivo: Semillas y flujos: corre el mismo experimento con dos semillas, con la misma y con flujos independientes, y mira qué resultados coinciden**
>
> El experimento es promediar las primeras $n$ uniformes; se corre dos veces (A y B) en 300 repeticiones. Con la misma semilla, los 300 pares coinciden exactamente. Con semillas consecutivas y RANDU, el resultado de A y el de B se parecen mucho cuando $n$ es pequeño. Con flujos independientes (semillas mezcladas con un **hash**, una función que revuelve los bits de un número), la nube es redonda y la correlación ronda 0. Cambia de generador y de $n$ y compara.
>
> El experimento es muy simple: promediar las n primeras uniformes de una corrida (el valor verdadero es 0,5). Se corre dos veces, A y B, en 300 repeticiones. **Misma semilla**: los resultados coinciden, y así se reproduce un experimento. **Semillas consecutivas** (1 y 2, 2 y 3, …): con un congruencial, las primeras salidas de semillas vecinas son vecinas y los resultados se parecen. **Flujos independientes**: cada corrida deriva su semilla con un mezclador de bits, como hace `SeedSequence.spawn` de NumPy.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-lab-4

## Pruebas de uniformidad: ji cuadrada y Kolmogorov y Smirnov

Probar un generador es un contraste de hipótesis: $H_0$: las salidas son i.i.d. (independientes e idénticamente distribuidas) $U(0,1)$. Se calcula un **estadístico** (*test statistic*) cuya distribución bajo $H_0$ se conoce, y el **valor p** (*p-value*) es la probabilidad, bajo $H_0$, de un valor tan extremo como el observado. Si es menor que el nivel (digamos 0,05), se rechaza. Un generador sin defectos **rechaza el 5 % de las veces** al nivel del 5 %; lo que delata a uno malo es que falle de modo sistemático y con valores p diminutos.

**La ji cuadrada** (*chi-square test*). Se divide $[0,1)$ en $k$ cajas iguales y se cuentan las $n$ salidas: $O_1,\dots,O_k$, con valor esperado $n/k$ cada una. El estadístico es

$$
\chi^2=\sum_{i=1}^{k}\frac{(O_i-n/k)^2}{n/k},\tag{2.3}
$$

que, bajo $H_0$, es aproximadamente $\chi^2_{k-1}$ si $n/k\ge5$ (la distribución límite está en [Inferencia estadística, cap. 9](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html)). La media exacta es sencilla de calcular (ejercicio 2.6): $E(\chi^2)=k-1$. Rechazar cuando $\chi^2$ es **grande** detecta conteos desparejos; pero un $\chi^2$ **demasiado pequeño** (valor p cercano a 1) también delata: los conteos están más parejos de lo que da el azar, como pasa con un generador de periodo corto recorrido completo. Con $d$ dimensiones se usan $k^d$ celdas, como en la práctica.

**Ejemplo 2.14** (mil números de NumPy). Con `numpy.random.default_rng(2026)` y 1000 uniformes en 10 cajas, los conteos son 90, 79, 99, 100, 96, 110, 100, 120, 92 y 114, con $\chi^2=13{,}18$ y 9 grados de libertad: valor p $=0{,}155$, y el crítico del 5 % es $16{,}92$. No se rechaza. Con RANDU y semilla 1, la misma prueba da $\chi^2=14{,}20$ (valor p 0,115): en una dimensión RANDU pasa.

**Kolmogorov y Smirnov** (*Kolmogorov-Smirnov test*). Compara toda la **función de distribución empírica** (*empirical distribution function*) $F_n(x)=\frac1n\#\{i:u_i\le x\}$ con la de la uniforme, $F(x)=x$:

$$
D_n=\sup_{0\le x\le1}|F_n(x)-x|.\tag{2.4}
$$

No depende de agrupar en cajas. Se calcula con la muestra ordenada $u_{(1)}\le\dots\le u_{(n)}$: $D_n=\max_i\max\{\,i/n-u_{(i)},\,u_{(i)}-(i-1)/n\}$.

**Proposición 2.15** (la ley de $D_n$ no depende de la distribución). Si $X_1,\dots,X_n$ son i.i.d. con función de distribución **continua** $F$, la ley de $\sup_x|F_n(x)-F(x)|$ es la misma para todas esas $F$.

**Demostración · [Proposición 2.15](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-ks-libre).** Como $F$ es continua, $U_i=F(X_i)$ son i.i.d. $U(0,1)$ ([Probabilidad, cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)). Y $F$ es no decreciente: $X_i\le x$ implica $U_i\le F(x)$, y recíprocamente $U_i\le F(x)$ implica $X_i\le x$ salvo en un conjunto de probabilidad cero. Por eso $F_n^X(x)=F_n^U(F(x))$, y como $F$ recorre $[0,1]$, $\sup_x|F^X_n(x)-F(x)|=\sup_{t\in[0,1]}|F^U_n(t)-t|$. $\blacksquare$

∎

Por eso se pueden tabular los valores críticos una sola vez. Para $n$ grande, $\sqrt n\,D_n$ converge a una distribución (la de Kolmogorov) con cuantil del 95 % igual a 1,358: se rechaza al 5 % si $D_n>1{,}358/\sqrt n$ (la distribución y su tratamiento están en [Inferencia estadística, cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)). Con los mismos mil números de `default_rng(2026)`, $D=0{,}0431$ y el crítico es $1{,}358/\sqrt{1000}=0{,}0429$: el valor p exacto es $0{,}047$. Un buen generador, con una semilla particular, **rechaza al borde del 5 %**: una en veinte. Lo sensato es mirar muchas semillas, y es lo que hace el laboratorio.

*Diagrama: **Las dos pruebas sobre los mismos 1000 números.** A la izquierda, el histograma en 10 cajas contra los 100 esperados: $\chi^2=13{,}18$, por debajo del crítico 16,92. A la derecha, la distribución empírica contra la diagonal, con la mayor distancia $D=0{,}0431$ en rojo, apenas encima del crítico 0,0429.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-8))

> **Laboratorio interactivo: Pruebas de uniformidad: cambia un buen generador por uno malo y mira el histograma, el estadístico de ji cuadrada y la distancia de Kolmogorov y Smirnov**
>
> Elige un generador, el número $n$ de salidas y las cajas. Con mulberry32 las dos pruebas no rechazan (salvo una vez de cada veinte); con el promedio de dos uniformes ambas rechazan con $n$ grande, porque la densidad es triangular; los cuadrados medios de von Neumann caen en ciclos cortos y se ve en el histograma; el congruencial de módulo 1024 da una ji cuadrada sospechosamente pequeña. «Repetir con 200 semillas» da la proporción de rechazos: cerca del 5 % para un generador sano.
>
> Dos pruebas de uniformidad: ji cuadrada (compara los conteos de las cajas con n/k) y Kolmogorov y Smirnov (la mayor distancia entre la distribución empírica y la diagonal). Un generador bueno rechaza el 5 % de las veces al nivel del 5 %: eso es lo que mide «Repetir con 200 semillas». Un congruencial de periodo corto puede ser *demasiado* uniforme: su ji cuadrada sale casi nula.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-lab-5

**Una prueba no basta**: RANDU pasa la de una dimensión y falla la de tres. **Aprobar no demuestra nada**: solo dice que la prueba no distingue. Por eso se usan baterías de cientos de pruebas: **TestU01** (SmallCrush, Crush y BigCrush, de L'Ecuyer y Simard), **PractRand** y **Diehard**. PCG y Philox las superan; Mersenne Twister falla algunas de complejidad lineal.

### Práctica (en la terminal): RANDU contra NumPy: la prueba de ji cuadrada en una y en tres dimensiones

Vas a programar RANDU, a aplicarle la prueba de ji cuadrada en una dimensión y, a sus tríos consecutivos, en una rejilla de $10\times10\times10$ celdas con `scipy.stats.chisquare`, y a repetirla con `numpy.random.default_rng`. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `randu_chi2.py` en la carpeta.

```
"""RANDU contra numpy.random.default_rng: prueba de ji cuadrada en una y en tres dimensiones.

Uso: python randu_chi2.py   (en la carpeta simulacion; escribe randu_chi2.png)
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

def congruencial(n, a=65539, c=0, m=2**31, semilla=1):
    """x <- (a x + c) mod m con enteros exactos de Python; devuelve n números en [0, 1)."""
    x = semilla
    salida = np.empty(n, dtype=np.int64)
    for i in range(n):
        x = (a * x + c) % m
        salida[i] = x
    return salida / m

def chi_cuadrada(u, d, cajas=10):
    """Agrupa u en d-adas consecutivas sin traslape y prueba que caen parejo en cajas**d celdas."""
    n = len(u) // d
    puntos = u[: n * d].reshape(n, d)
    celda = np.floor(puntos * cajas).astype(int) @ (cajas ** np.arange(d - 1, -1, -1))
    conteos = np.bincount(celda, minlength=cajas**d)
    return stats.chisquare(conteos), n

n = 100_000
randu = congruencial(3 * n)                    # RANDU: a = 65539, m = 2**31, semilla impar
nuevo = np.random.default_rng(2026).random(3 * n)

print(f"{'generador':<22}{'dim':>4}{'tríos/números':>15}{'chi2':>10}{'gl':>6}{'valor p':>12}")
for nombre, u in (("RANDU", randu), ("default_rng", nuevo)):
    for d in (1, 3):
        (res, k) = chi_cuadrada(u[:n] if d == 1 else u, d)
        print(f"{nombre:<22}{d:>4}{k:>15}{res.statistic:>10.1f}{(10**d) - 1:>6}{res.pvalue:>12.3g}")

# La causa: en RANDU, 9u - 6v + w es un entero para todos los tríos consecutivos
t = randu[:-2], randu[1:-1], randu[2:]
s = 9 * t[0] - 6 * t[1] + t[2]
print(f"RANDU: 9u - 6v + w toma {len(np.unique(np.round(s)))} valores enteros distintos; "
      f"distancia máxima al entero más cercano {np.abs(s - np.round(s)).max():.1e}")
t = nuevo[:-2], nuevo[1:-1], nuevo[2:]
s2 = 9 * t[0] - 6 * t[1] + t[2]
print(f"default_rng: la misma combinación está a {np.abs(s2 - np.round(s2)).mean():.3f} del entero más cercano en promedio")

fig, ejes = plt.subplots(1, 2, figsize=(10, 3.8), sharey=True)
ejes[0].hist(s, bins=400, color="#4c78a8")
ejes[0].set_title("RANDU: 9u - 6v + w")
ejes[1].hist(s2, bins=400, color="#4c78a8")
ejes[1].set_title("default_rng: 9u - 6v + w")
for e in ejes:
    e.set_xlabel("valor de 9u - 6v + w")
ejes[0].set_ylabel("número de tríos")
fig.tight_layout()
fig.savefig("randu_chi2.png", dpi=130)
plt.show()
```

2. Ejecútalo:

```
python randu_chi2.py
```

Debe imprimir (con la semilla 2026 para NumPy y la semilla 1 para RANDU, que tiene que ser impar): RANDU en una dimensión, $\chi^2=11{,}6$ con 9 grados de libertad y valor p $0{,}235$; RANDU en tres dimensiones, $\chi^2=1\,593{,}3$ con 999 grados de libertad y valor p $4{,}9\times10^{-30}$; `default_rng` en una dimensión, $8{,}4$ y $0{,}497$, y en tres, $938{,}2$ y $0{,}915$. Después, 15 valores enteros de $9u-6v+w$ para RANDU, con distancia máxima 0 al entero, y $0{,}250$ en promedio para `default_rng`. Abre `randu_chi2.png`.

Qué observar: el generador viejo pasa la prueba de una dimensión (valor p 0,235) y falla en tres de manera aplastante (valor p de $10^{-30}$), mientras el generador moderno pasa las dos. El histograma de RANDU tiene 15 picos en los enteros de $-5$ a $9$; el de `default_rng`, una campana suave. Cambia `n` a 10 000: la prueba aún no distingue a RANDU (valor p 0,23). Una prueba tiene **potencia** limitada: un defecto sutil pide más datos.

## Pruebas de independencia: rachas, pruebas seriales y la prueba espectral

Un histograma parejo no dice nada del orden: la sucesión $0{,}1;\,0{,}2;\,0{,}3;\dots;\,1$ lo tiene. Las pruebas de independencia miran los números consecutivos.

**La prueba de rachas** (*runs test*). Se convierte la sucesión en bits, $b_i=1$ si $u_i>1/2$ y 0 si no. Una **racha** es una tira maximal de bits iguales: $0\,0\,1\,1\,1\,0$ tiene 3. Sea $R$ el número de rachas de $n$ bits. (La teoría de las rachas, con aplicaciones a otros datos, está en [Inferencia estadística, cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html).)

**Proposición 2.16** (distribución del número de rachas). Si $b_1,\dots,b_n$ son i.i.d. con $P(b_i=1)=1/2$, entonces $R-1\sim\text{Bin}(n-1,\tfrac12)$. En particular

$$
E(R)=1+\frac{n-1}{2},\qquad\operatorname{Var}(R)=\frac{n-1}{4}.\tag{2.5}
$$

**Demostración · [Proposición 2.16](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-rachas).** $R=1+\sum_{i=1}^{n-1}I_i$, con $I_i=1$ si $b_i\ne b_{i+1}$: cada cambio de bit abre una racha nueva. Sea $d_i=b_i\oplus b_{i+1}$ (suma módulo 2), que vale exactamente $I_i$. La aplicación $(b_1,\dots,b_n)\mapsto(b_1,d_1,\dots,d_{n-1})$ es una biyección de $\{0,1\}^n$ en sí mismo (se recupera $b_{i+1}=b_i\oplus d_i$). Como $(b_1,\dots,b_n)$ es uniforme en $\{0,1\}^n$, su imagen es uniforme: $b_1,d_1,\dots,d_{n-1}$ son independientes y cada uno vale 1 con probabilidad $1/2$. Entonces $\sum I_i\sim\text{Bin}(n-1,1/2)$, con media $(n-1)/2$ y varianza $(n-1)/4$. $\blacksquare$

∎

Con $n=100$ bits: $E(R)=50{,}5$ y $\operatorname{Var}(R)=24{,}75$ (desviación 4,97). La distribución es exacta, no aproximada: la región donde se acepta, de 41 a 60 rachas, tiene probabilidad $0{,}9561$ y cada cola vale $0{,}0219$. Quien escribe a mano «una sucesión al azar» **alterna demasiado**: alternar con probabilidad 0,7 en vez de 0,5 da 70 rachas en promedio, y con $R=68$ el valor p exacto es $0{,}0006$. Muy pocas rachas delatan, en cambio, un generador con dependencia positiva.

*Diagrama: **El número de rachas de 100 bits.** Arriba, 12 bits con sus 6 rachas numeradas. Abajo, la distribución exacta de $R=1+\text{Bin}(99,\tfrac12)$: media 50,5, región de aceptación de 41 a 60 (95,6 %) y dos colas de 2,2 %. $R=50$ es típico de monedas y $R=68$, de una sucesión escrita a mano.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-9))

> **Laboratorio interactivo: Rachas: predice cuántas rachas tiene una sucesión aleatoria de 100 bits, escribe una a mano y compara las dos con la prueba**
>
> Primero apuesta con el deslizador y pulsa «Revelar»: el histograma de 10 000 sucesiones de 100 bits se compara con la binomial exacta. Después pulsa los 100 cuadros para escribir una sucesión «al azar» a mano: la lectura da $R$, la racha más larga y el valor p exacto de la prueba. Los botones de relleno muestran una sucesión del generador y otra que alterna demasiado.
>
> Una racha es una tira maximal de bits iguales: 0 0 1 1 1 0 tiene 3 rachas. Con 100 bits al azar, R tiene media 50,5 y varianza 24,75 (desviación 4,97). Las personas alternan demasiado: evitan las tiras largas, y R sale grande. La prueba rechaza al 5 % cuando R cae fuera de la región central que reúne el 95 % de la probabilidad.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-lab-6

**Pruebas seriales** (*serial tests*). Se agrupan las salidas en pares $(u_{2i-1},u_{2i})$ (o en $d$-adas) y se cuenta cuántos caen en cada una de $k^2$ celdas del cuadrado (o $k^d$ del cubo): es la ji cuadrada con $k^2-1$ grados de libertad (o $k^d-1$). Es la que delata a RANDU en la práctica.

**La prueba espectral** (*spectral test*). Es la forma teórica de una prueba serial: en vez de simular, mira la geometría del generador y no necesita datos. Para un congruencial, $\nu_d$ es la **longitud del vector no nulo más corto** del retículo dual $\Lambda$ de la [Proposición 2.10](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-planos); los hiperplanos que sostienen a las $d$-tuplas están separados $1/\nu_d$ como máximo, y un buen generador necesita $\nu_d$ grande para $d$ pequeño (así los planos son densos). Para RANDU, $\nu_3=\sqrt{118}=10{,}86$ y la separación es $0{,}0921$, enorme: casi una décima del lado. Con $m=2^{31}$ el mejor $\nu_3$ posible ronda $1\,448$ (cota de Hermite).

> **En la práctica.** **Dónde viven hoy estas ideas.** `numpy.random.default_rng` usa PCG64; `random` de Python y R usan Mersenne Twister; las GPU usan Philox (cuRAND) o Threefry (JAX), que generan en paralelo sin estado compartido. Con `scipy.stats` están `chisquare` y `kstest`; PyMC y Stan reciben la semilla como parámetro.

## Métodos de barajado: el método de Bays y Durham

Una manera barata de mejorar un generador malo es **barajar** su salida: guardar unas cuantas en una tabla y entregarlas en un orden que decide el propio generador (Bays y Durham, 1976).

**Definición 2.17** (barajado de Bays y Durham). Dado un generador base que produce enteros $x\in\{0,\dots,m-1\}$ y una tabla $V[0..k-1]$: **(0)** se llena $V$ con las primeras $k$ salidas y se toma $Y$ como la siguiente. **(1)** $j\leftarrow\lfloor kY/m\rfloor$. **(2)** Se entrega $Y\leftarrow V[j]$. **(3)** Se repone $V[j]$ con la siguiente salida del generador base. Se vuelve a (1).

*Diagrama: **El barajado de Bays y Durham.** Preparación de la tabla, elegir la casilla con la última salida, entregar su contenido y reponerla con una salida nueva. Abajo, un ejemplo con $k=8$: si $Y=0{,}72$, $j=5$, sale $V[5]=0{,}15$ y esa casilla recibe una salida nueva.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#02-diagrama-10))

Sin demostración: dos salidas consecutivas ya no son vecinas en la sucesión base. Aplicado a RANDU con $k=128$, la fracción de tríos consecutivos que satisfacen $9u-6v+w\in\mathbb Z$ pasa de 1 a $3\times10^{-5}$, y la ji cuadrada en $10\times10\times10$ con $10^5$ tríos da $\chi^2=967{,}7$ (valor p $0{,}756$) en lugar de $1\,593{,}3$ (valor p $5\times10^{-30}$). El barajado disfraza el defecto, no lo corrige; Knuth lo presenta como el *algoritmo B*, y hoy basta usar un generador sano.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Con $m=16$, $a=5$, $c=3$ y semilla $x_0=7$, escribe las primeras 8 salidas $x_1,\dots,x_8$ y las primeras 3 uniformes $u_k=x_k/16$. ¿Cuál es el periodo?

**Pista.** Aplica $x\leftarrow(5x+3)\bmod16$. Para el periodo usa el [Teorema 2.6](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-hd).

**Solución.** $x=6,1,8,11,10,5,12,15,\dots$ y $u_1,u_2,u_3=0{,}375;\,0{,}0625;\,0{,}5$. Como $\gcd(3,16)=1$, $2\mid4$ y $4\mid4$, el periodo es 16.

**Ejercicio 2.2** ★☆☆. ¿Cuántos pares $(a,c)$ con $0\le a,c<64$ dan un congruencial de módulo 64 con periodo completo?

**Pista.** Con $m=64=2^6$ las condiciones son $c$ impar y $a\equiv1\pmod4$.

**Solución.** $c$ impar: 32 valores. $a\equiv1\pmod4$: $a=1,5,\dots,61$, o sea 16 valores. Total $16\cdot32=512$, el número que confirma la fuerza bruta.

**Ejercicio 2.3** ★★★. Demuestra que RANDU, con semilla impar, tiene periodo exactamente $2^{29}$.

**Pista.** El periodo es el orden de $a=65539$ módulo $2^{31}$ (una semilla impar es invertible). Calcula $v_2(a^2-1)$ y usa el [Lema 2.8](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-lte) con $a^2$.

**Solución.** $a^2-1=(a-1)(a+1)=65538\cdot65540=(2\cdot32769)\cdot(4\cdot16385)$, con $v_2=1+2=3$. El número $a^2$ cumple $a^2\equiv1\pmod 4$ (de hecho mod 8), así que por el [(2.2)](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#eq:sim02-lte), $v_2\!\left((a^2)^{n}-1\right)=3+v_2(n)$. La condición $a^{2n}\equiv1\pmod{2^{31}}$ equivale a $3+v_2(n)\ge31$, o sea $2^{28}\mid n$: el orden de $a^2$ es $2^{28}$. Como $a^{2^{29}}=(a^2)^{2^{28}}\equiv1$, el orden de $a$ divide a $2^{29}$ pero no a $2^{28}$ (si $a^{2^{28}}\equiv1$, el orden de $a^2$ dividiría a $2^{27}$). El orden de $a$ es $2^{29}$. Con semilla impar $x_0$, $a^kx_0\equiv x_0\iff a^k\equiv1$, así que el periodo es $2^{29}=536\,870\,912$.

**Ejercicio 2.4** ★★☆. En un congruencial con $m=2^e$ que cumple Hull y Dobell, demuestra que el bit menos significativo de $x_k$ alterna $0,1,0,1,\dots$ y que los $j$ bits más bajos tienen periodo exactamente $2^j$.

**Pista.** Para el primer caso, $a$ y $c$ son impares. Para el segundo, usa el [Lema 2.7](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-proy) con $d=2^j$.

**Solución.** Con $a$ y $c$ impares, $x_{k+1}=ax_k+c$ tiene la paridad de $x_k+1$: si $x_k$ es par, $ax_k+c$ es impar, y si es impar, $ax_k$ es impar y $ax_k+c$ es par. Así el bit bajo alterna. Para los $j$ bits bajos, $x_k\bmod2^j$ es la sucesión del congruencial $\bar f(x)=(ax+c)\bmod2^j$, que por el [Lema 2.7](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html#sim02-proy) es un ciclo de longitud $2^j$ (porque $f$ lo es en módulo $2^e$ y $2^j\mid2^e$): su periodo es $2^j$, mucho menos que el de $x_k$.

**Ejercicio 2.5** ★★☆. Con `numpy.random.default_rng(2026)`, simula 10 000 sucesiones de 100 bits y estima $P(41\le R\le60)$. Compara con el valor exacto $0{,}9561$ y con el error estándar de la estimación.

**Pista.** Saca los bits con `bits = rng.integers(0, 2, (10000, 100))` y cuenta los cambios: `(bits[:, 1:] != bits[:, :-1]).sum(axis=1) + 1`. El error estándar de una proporción $\hat p$ es $\sqrt{\hat p(1-\hat p)/n}$.

**Solución.** Con la semilla 2026 sale $0{,}9588$ (media de $R$ 50,46 y varianza 24,68). El error estándar es $\sqrt{0{,}956\cdot0{,}044/10^4}=0{,}0021$, y la diferencia con el valor exacto es $0{,}0027$, 1,3 errores estándar: coincide.

**Ejercicio 2.6** ★★★. Con $n$ números uniformes en $k$ cajas, el vector de conteos es multinomial. Demuestra que $E(\chi^2)=k-1$ exactamente, sin aproximaciones.

**Pista.** Cada $O_i\sim\text{Bin}(n,1/k)$. Usa $E\bigl((O_i-n/k)^2\bigr)=\operatorname{Var}(O_i)$.

**Solución.** $E(O_i)=n/k$ y $\operatorname{Var}(O_i)=n\frac1k\left(1-\frac1k\right)$. Entonces $E\!\left[\frac{(O_i-n/k)^2}{n/k}\right]=\frac{n\frac1k(1-\frac1k)}{n/k}=1-\frac1k$, y sumando sobre las $k$ cajas, $E(\chi^2)=k\left(1-\frac1k\right)=k-1$, la media de una $\chi^2_{k-1}$. (Las cajas no son independientes: los conteos suman $n$; por eso son $k-1$ los grados de libertad y no $k$.)

**Ejercicio 2.7** ★★★. Demuestra que el congruencial con $a=1$ ($x_{k+1}=(x_k+c)\bmod m$) tiene periodo $m/\gcd(c,m)$. ¿Qué dice el teorema de Hull y Dobell?

**Pista.** $x_k=x_0+kc\bmod m$. El periodo es el menor $k\ge1$ con $kc\equiv0\pmod m$.

**Solución.** $kc\equiv0\pmod m$ equivale a $m\mid kc$, es decir, a $\frac m{g}\mid k\frac cg$ con $g=\gcd(c,m)$; como $\frac m g$ y $\frac cg$ son primos relativos, a $\frac mg\mid k$. El menor $k\ge1$ es $m/g$. Es $m$ si y solo si $\gcd(c,m)=1$, que es la condición (i): las otras dos valen sin esfuerzo porque $a-1=0$ es divisible por todo. Es un generador de periodo máximo y terrible: $u_{k+1}=u_k+c/m\bmod1$, una progresión.

## Con la IA

### Prompt para la IA: Revisa mi demostración de Hull y Dobell

```
Te voy a pasar mi demostración de que el congruencial mixto tiene periodo $m$ si y solo si $\gcd(c,m)=1$, los primos de $m$ dividen a $a-1$ y $4\mid a-1$ cuando $4\mid m$. Revisa si la necesidad usa bien la proyección módulo un primo y módulo 4, y si la suficiencia justifica el caso $p=2$ con $e=1$ aparte. Señala el primer paso que falle sin darme la demostración completa.
```

## La idea clave

Un generador es un estado, una transición y una salida, y su periodo es finito. Hull y Dobell dicen cuándo un congruencial alcanza el periodo $m$: $\gcd(c,m)=1$, los primos de $m$ dividen a $a-1$ y $4\mid a-1$ si $4\mid m$. Pero periodo completo no es calidad: los puntos caen en retículas, Marsaglia acota los hiperplanos y RANDU, con $x_{k+2}=6x_{k+1}-9x_k$, tiene solo 15 planos: pasa la ji cuadrada en una dimensión y falla en tres, con valor p de $10^{-30}$. Hoy se usan PCG y Philox, con semillas registradas y flujos independientes por tarea, y se prueban con ji cuadrada, Kolmogorov y Smirnov, rachas y la prueba espectral. **Un buen generador no es el que parece aleatorio en una prueba, sino el que no falla las pruebas que miran su estructura.**

## Pruébate

### Pruébate

- **¿Por qué todo generador pseudoaleatorio acaba repitiéndose?**
  Respuesta: Porque tiene finitos estados y la transición es determinista: al repetirse un estado, se repite todo lo que sigue.
- **¿Qué tres condiciones dan periodo máximo en un congruencial mixto?**
  Respuesta: $\gcd(c,m)=1$; todo primo de $m$ divide a $a-1$; y si $4\mid m$, $4\mid a-1$.
- **¿Qué relación cumple RANDU y qué consecuencia tiene?**
  Respuesta: $x_{k+2}=6x_{k+1}-9x_k$ módulo $2^{31}$: los tríos consecutivos caen en 15 planos paralelos.
- **¿Qué diferencia hay entre una semilla y un flujo?**
  Respuesta: La semilla fija un punto de partida; un flujo es una sucesión diseñada para no solaparse con otras, como las que da `SeedSequence.spawn`.
- **¿Qué valor esperado tiene el número de rachas en 100 bits al azar?**
  Respuesta: 50,5, con varianza 24,75.
- **Un buen generador rechaza una prueba al nivel del 5 %, ¿es mala señal?**
  Respuesta: No: lo hace una de cada veinte veces; mala señal es fallar siempre y con valores p diminutos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué se diferencia un generador para criptografía de uno para simulación?
   Pista: busca «cryptographically secure pseudorandom number generator».
2. ¿En qué consiste la prueba de los espaciamientos de cumpleaños (*birthday spacings*) de TestU01 y por qué delata a los congruenciales?
   Pista: busca «birthday spacings test Marsaglia LCG TestU01».
3. ¿Qué hace `SeedSequence` internamente para mezclar la semilla y por qué lo hace?
   Pista: busca «NumPy SeedSequence entropy pool hashing».
4. ¿Cómo se salta hacia adelante en un generador (`jumped`, `advance`) sin generar todos los números intermedios?
   Pista: busca «PCG advance LCG jump ahead» y «Mersenne Twister jump polynomial».

## Para saber más

### Para saber más

- [RANDU](https://en.wikipedia.org/wiki/RANDU) · la historia y la estructura del generador, en inglés
- [NumPy: bit generators](https://numpy.org/doc/stable/reference/random/bit_generators/index.html) · MT19937, PCG64, Philox y SFC64 y sus periodos, en inglés
- [NumPy: ejecución en paralelo](https://numpy.org/doc/stable/reference/random/parallel.html) · SeedSequence.spawn y los flujos, en inglés
- [TestU01](https://simul.iro.umontreal.ca/testu01/tu01.html) · la batería de pruebas de L'Ecuyer y Simard, en inglés
