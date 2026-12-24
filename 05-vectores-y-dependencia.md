---
titulo: "Vectores aleatorios, cópulas y estadísticos de orden"
curso: "Simulación"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Vectores aleatorios, cópulas y estadísticos de orden

*Una llamada que llega a las dos líneas del centro de atención dura, en cada una, un tiempo exponencial de media 4 minutos; pero las dos duraciones no son independientes: el cliente enredado tarda en las dos. Los capítulos anteriores generaban una variable a la vez. Aquí se generan vectores. Un vector normal sale de multiplicar normales independientes por la matriz triangular de Cholesky (se demuestra que la covarianza resultante es la pedida). Un vector con marginales (*marginals*) cualesquiera y la dependencia que se quiera sale de una cópula: el teorema de Sklar (demostrado) separa lo que cada variable es de cómo van juntas, y se generan las cópulas gaussiana, t y de Clayton. Con la misma correlación de Kendall, 0,5, la probabilidad de que las dos llamadas superen a la vez su cuantil 99 % es 0,00029 con Clayton y 0,00273 con la gaussiana, y la de que las dos sean muy cortas, 0,00707 contra 0,00273. El capítulo cierra con dos trucos baratos: el máximo de $n$ uniformes se genera con una sola uniforme, como $U^{1/n}$, y un AR(1) debe arrancar en su distribución estacionaria para no llevar el sesgo del comienzo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) generó una variable con la inversa de su función de distribución $F$, y el [cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html) produjo normales estándar con Box-Muller. Todo lo hecho hasta aquí fue de **una variable a la vez**. Casi cualquier modelo útil tiene varias que se parecen o se contradicen: dos duraciones de llamadas, las pérdidas de dos carteras, las esperas de horas seguidas. Este capítulo usa de esos dos la función cuantil $F^{-1}$ y las normales estándar, y de otros cursos, la normal multivariante ([Probabilidad, cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html)) y los vectores aleatorios ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)).

**Observación 5.1** (El centro de atención). En el centro (ficticio, como todo el curso), un mismo cliente suele llamar a la línea de ventas y a la de soporte el mismo día. La duración de cada llamada es exponencial de media 4 minutos, como siempre en el centro. Pero las dos duraciones de un cliente **no son independientes**: quien tiene un caso enredado tarda en las dos. Con las marginales (*marginals*: la distribución de cada duración por separado) fijas, la pregunta es qué tan seguido ocurre que las dos duren más de 18,4 minutos (el cuantil 99 % de cada una), y la respuesta depende de cómo estén ligadas, no de las marginales.

## Vectores gaussianos con la factorización de Cholesky

> **Imagínalo así.** Una nube redonda de puntos es como un globo inflado por igual en todas las direcciones. Para obtener una nube inclinada y alargada, con la covarianza que se quiera, basta **estirar y torcer el globo** con una matriz. El truco es elegir una matriz triangular: la que hace $LL^{\top}=\Sigma$ es la **factorización de Cholesky**.

Un vector $X\in\mathbb R^d$ es **normal multivariante** (*multivariate normal*) $N(\mu,\Sigma)$ con vector de medias $\mu$ y matriz de covarianza $\Sigma$, simétrica y **definida positiva** (*positive definite*: $t^{\top}\Sigma t>0$ para todo $t\ne0$), si tiene la densidad conocida; aquí solo se usa que su ley queda fijada por su **función generadora de momentos** (*moment generating function*) $E\,e^{t^{\top}X}=e^{t^{\top}\mu+\frac12t^{\top}\Sigma t}$ ([Probabilidad, cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html)). La factorización de Cholesky de una matriz simétrica definida positiva $\Sigma$ es la única matriz triangular inferior $L$ con diagonal positiva tal que $LL^{\top}=\Sigma$ (su existencia y cálculo están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html); en Python, `numpy.linalg.cholesky`).

**Teorema 5.2** (generar una normal multivariante). Sea $Z=(Z_1,\dots,Z_d)$ con las $Z_i$ normales estándar independientes, $\mu\in\mathbb R^d$ y $A$ una matriz $d\times m$ cualquiera, con $Z\in\mathbb R^m$. Entonces $X=\mu+AZ$ tiene ley $N(\mu,AA^{\top})$. En particular, si $L$ es el factor de Cholesky de $\Sigma$, $X=\mu+LZ\sim N(\mu,\Sigma)$.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-lz).** Calculamos la función generadora de momentos. Como las $Z_j$ son independientes, $E\,e^{s^{\top}Z}=\prod_je^{s_j^2/2}=e^{\frac12\|s\|^2}$. Con $s=A^{\top}t$,

$$
E\,e^{t^{\top}X}=e^{t^{\top}\mu}\,E\,e^{(A^{\top}t)^{\top}Z}=e^{t^{\top}\mu+\frac12\|A^{\top}t\|^2}=e^{t^{\top}\mu+\frac12t^{\top}AA^{\top}t}.\tag{5.1}
$$

Es la función generadora de $N(\mu,AA^{\top})$, y esa función determina la ley. $\blacksquare$

∎

El teorema dice más de lo que parece: sirve **cualquier** $A$ con $AA^{\top}=\Sigma$, no solo la triangular (por ejemplo, la raíz cuadrada simétrica o $Q\Lambda^{1/2}$ con $\Sigma=Q\Lambda Q^{\top}$). Cholesky se prefiere porque es la más barata y cuando $\Sigma$ es solo semidefinida se cambia por la descomposición espectral o en valores singulares, que es lo que usa por omisión `numpy.random.Generator.multivariate_normal`. El algoritmo completo es el del diagrama de flujo.

*Diagrama: **Generar $n$ vectores $N(\mu,\Sigma)$.** Se factoriza $\Sigma=LL^{\top}$ una sola vez; después, cada vector necesita $d$ normales estándar independientes y el producto $\mu+LZ$. La factorización cuesta del orden de $d^3/3$ operaciones; cada vector, del orden de $d^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-1))

**Ejemplo 5.3** (dos desviaciones con correlación 0,6). Para dos variables con desviaciones $\sigma_1,\sigma_2$ y correlación $\rho$ el factor es

$$
L=\begin{pmatrix}\sigma_1&0\\ \rho\,\sigma_2&\sigma_2\sqrt{1-\rho^2}\end{pmatrix},\qquad L\,L^{\top}=\begin{pmatrix}\sigma_1^2&\rho\sigma_1\sigma_2\\ \rho\sigma_1\sigma_2&\sigma_2^2\end{pmatrix},\tag{5.2}
$$

pues $(\rho\sigma_2)^2+\sigma_2^2(1-\rho^2)=\sigma_2^2$. Con $\sigma_1=2$, $\sigma_2=3$ (minutos de más o de menos respecto de lo previsto en las dos líneas, cifras ficticias) y $\rho=0{,}6$ queda $L=\begin{pmatrix}2&0\\1{,}8&2{,}4\end{pmatrix}$ y $\Sigma=\begin{pmatrix}4&3{,}6\\3{,}6&9\end{pmatrix}$. Con $Z=(0{,}5;\,-1)$, $X=LZ=(1;\,-1{,}5)$. Con $10\,000$ puntos de la semilla 2026 la covarianza muestral es $\begin{pmatrix}3{,}96&3{,}56\\3{,}56&9{,}13\end{pmatrix}$ y la correlación, $0{,}592$.

*Diagrama: **De una nube redonda a una elipse.** Izquierda, 300 puntos de $Z\sim N(0,I)$ con su círculo de radio 1; centro, la matriz $L$ del ejemplo; derecha, los mismos puntos como $X=LZ$ con la elipse de nivel 1 de $\Sigma$. La primera columna de $L$ es el destino del vector $(1,0)$ y la segunda, el de $(0,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-2))

La lectura geométrica es la del laboratorio: la matriz $L$ lleva el círculo unidad a la elipse de $\Sigma$, y la dependencia está en la inclinación, que sale del término $\rho\sigma_2$ de la primera columna.

> **Laboratorio interactivo: Cholesky en el plano: mueve la correlación y mira cómo la matriz triangular deforma una nube redonda en una elipse**
>
> El laboratorio dibuja 800 puntos de dos normales estándar independientes (semilla 2026) y los transforma con $M(t)=(1-t)I+tL$, de modo que con el deslizador de $t$ se ve la deformación de la nube redonda a la elipse de $\Sigma$. Mueve $\rho$ y las dos desviaciones, y mira las dos columnas de $L$ como flechas y la correlación de la muestra contra $\rho$. ¿Qué pasa con la inclinación cuando $\rho$ pasa de positivo a negativo? ¿Y con la elipse cuando $\rho$ se acerca a 1?
>
> Con t = 0 los puntos son normales estándar independientes (un círculo). Con t = 1 son X = L Z: la nube tiene la covarianza que pediste. Los dos vectores son las columnas de la matriz que lleva el círculo a la elipse: la primera es (σ₁, ρσ₂) y la segunda (0, σ₂√(1 − ρ²)). La semilla inicial es 2026.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-lab-2

## Cópulas: el teorema de Sklar y la separación de marginales y dependencia

> **Imagínalo así.** Una receta de cocina tiene ingredientes y una forma de combinarlos. Dos recetas pueden tener los mismos ingredientes y quedar muy distintas. Un vector aleatorio es igual: las **marginales** son los ingredientes (cómo se reparte cada variable por separado) y la **cópula** (*copula*) es la receta, el modo en que las variables se mueven juntas. El teorema de Sklar dice que esa separación siempre se puede hacer.

**Definición 5.4** (cópula). Una **cópula** de dimensión 2 es la función de distribución conjunta $C(u,v)=P(U\le u,V\le v)$ de un vector $(U,V)$ cuyas dos marginales son uniformes en $(0,1)$.

Para dos variables $X_1,X_2$ con función de distribución conjunta $H(x_1,x_2)=P(X_1\le x_1,X_2\le x_2)$ y marginales $F_1,F_2$, la pregunta es si existe una cópula $C$ con $H(x_1,x_2)=C\big(F_1(x_1),F_2(x_2)\big)$. Antes de contestar, la herramienta del [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) en sus dos direcciones: si $U\sim U(0,1)$ entonces $F^{-1}(U)$ tiene función de distribución $F$, y la equivalencia $F^{-1}(u)\le x\iff u\le F(x)$; y si $F$ es continua y $X\sim F$, entonces $F(X)\sim U(0,1)$ (la **transformada integral de probabilidad**, *probability integral transform*, de [Probabilidad, cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)).

**Teorema 5.5** (Sklar). (a) Toda función de distribución conjunta $H$ de dimensión 2 con marginales $F_1,F_2$ se escribe $H(x_1,x_2)=C(F_1(x_1),F_2(x_2))$ para alguna cópula $C$, que es **única** si $F_1$ y $F_2$ son continuas. (b) Recíprocamente, para cualquier cópula $C$ y cualesquiera funciones de distribución $F_1,F_2$, la función $C(F_1(x_1),F_2(x_2))$ es una función de distribución conjunta con marginales $F_1$ y $F_2$.

En general (a) pide un argumento de interpolación para marginales con saltos, que no se hace aquí; se demuestra para marginales continuas, que es el caso de la simulación con densidades, y (b) completo.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-sklar).** *(a), marginales continuas.* Sea $(X_1,X_2)\sim H$ y $U_i=F_i(X_i)$. Por la transformada integral, $U_i\sim U(0,1)$, y la función de distribución conjunta $C(u_1,u_2)=P(U_1\le u_1,U_2\le u_2)$ es una cópula. Falta ver que $H=C(F_1,F_2)$, es decir, que los sucesos $\{X_i\le x_i\}$ y $\{U_i\le F_i(x_i)\}=\{F_i(X_i)\le F_i(x_i)\}$ difieren en un suceso de probabilidad 0. Como $F_i$ es no decreciente, $X_i\le x_i$ implica $F_i(X_i)\le F_i(x_i)$. Al revés, si $X_i>x_i$ y $F_i(X_i)=F_i(x_i)$, entonces $X_i$ cae en el tramo donde $F_i$ es constante a partir de $x_i$, un intervalo $(x_i,x^{*}]$ con $x^{*}=\sup\{x:F_i(x)=F_i(x_i)\}$, y $P(x_i<X_i\le x^{*})=F_i(x^{*})-F_i(x_i)=0$ (por continuidad, $F_i(x^{*})=F_i(x_i)$). Entonces

$$
H(x_1,x_2)=P(U_1\le F_1(x_1),\,U_2\le F_2(x_2))=C(F_1(x_1),F_2(x_2)).
$$

*Unicidad.* Una función continua con límites 0 y 1 toma todos los valores de $(0,1)$. Dados $u_1,u_2\in(0,1)$, existen $x_i=F_i^{-1}(u_i)$ con $F_i(x_i)=u_i$, y la igualación anterior fija $C(u_1,u_2)=H(x_1,x_2)$. Así $C$ queda determinada en $(0,1)^2$ y, por continuidad, en el cuadrado cerrado.

*(b).* Sea $(U_1,U_2)\sim C$ y $X_i=F_i^{-1}(U_i)$. Por la equivalencia $F^{-1}(u)\le x\iff u\le F(x)$,

$$
P(X_1\le x_1,X_2\le x_2)=P(U_1\le F_1(x_1),U_2\le F_2(x_2))=C(F_1(x_1),F_2(x_2)),
$$

y poniendo $x_2\to\infty$ sale la marginal $F_1$ (y simétricamente $F_2$). $\blacksquare$

∎

La demostración de (b) **es el algoritmo**: generar $(U_1,U_2)$ con la cópula y aplicar los cuantiles marginales. Dos consecuencias:

- **La cópula no cambia al transformar las variables con funciones crecientes.** Si $g_1,g_2$ son estrictamente crecientes y continuas, $(g_1(X_1),g_2(X_2))$ tiene la misma cópula que $(X_1,X_2)$, porque solo cambian las marginales (ejercicio 4). Por eso las medidas basadas en **rangos** (*ranks*: el lugar de cada dato al ordenar la muestra) dependen solo de la cópula: la $\tau$ de Kendall (*Kendall's tau*), $\tau=P\big((X_1-X_1')(X_2-X_2')>0\big)-P\big((X_1-X_1')(X_2-X_2')<0\big)$ con $(X_1',X_2')$ una copia independiente, y la $\rho$ de Spearman (*Spearman's rho*), que es la correlación de los rangos. La correlación de **Pearson** (*Pearson correlation*), en cambio, depende de las marginales.
- **Fijar las marginales no fija la dependencia.** Hay una cópula para la independencia, $C(u,v)=uv$, otra para la dependencia perfecta creciente, $M(u,v)=\min(u,v)$ ($X_2=F_2^{-1}(F_1(X_1))$), y todas las intermedias.

*Diagrama: **Sklar en tres paneles.** Panel 1: 500 puntos de la cópula gaussiana con $\tau=0{,}5$ en el cuadrado unidad. Panel 2: los cuantiles de dos marginales exponenciales de media 4 minutos los convierten en la nube de minutos. Panel 3: lo que se mide: la $\tau$ de Kendall no cambió, y la correlación de Pearson pasó de $0{,}69$ (uniformes) a $0{,}67$ (exponenciales).* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-3))

> **Laboratorio interactivo: Sklar en tres paneles: genera la cópula, aplica los cuantiles marginales y mira la nube final; cambia una marginal sin tocar la dependencia**
>
> El laboratorio genera 600 puntos de la cópula que elijas con la $\tau$ que fijes (panel 1), muestra las dos funciones cuantil (panel 2) y la nube final con las marginales elegidas (panel 3). La lectura da $\tau$ de Kendall, $\rho$ de Spearman y la correlación de Pearson antes y después. Cambia la segunda marginal a lognormal. ¿Qué medida se mueve y cuáles no?
>
> Izquierda, la cópula (U₁, U₂); al centro, las funciones cuantil F₁⁻¹ y F₂⁻¹ que se aplican a cada coordenada; a la derecha, la nube final (X₁, X₂) = (F₁⁻¹(U₁), F₂⁻¹(U₂)). Cambia una marginal sin tocar la cópula: los rangos no cambian, así que τ de Kendall y ρ de Spearman quedan iguales, y solo la correlación de Pearson se mueve. La semilla inicial es 2026.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-lab-3

## Cópulas gaussiana, t y arquimedianas: generar con cada una

El centro de atención pide, para el par de duraciones, una dependencia con $\tau=0{,}5$. Tres familias, tres maneras de generarla.

**La cópula gaussiana.** Si $Y=(Y_1,Y_2)\sim N(0,R)$ con $R$ una matriz de correlación (unos en la diagonal), cada $Y_i\sim N(0,1)$ y $U_i=\Phi(Y_i)$ es uniforme, con $\Phi$ la función de distribución normal estándar. La **cópula gaussiana** (*Gaussian copula*) es la de $(U_1,U_2)$.

**Proposición 5.6** (generar con la cópula gaussiana). Sea $Z$ un vector de normales estándar independientes, $L$ el factor de Cholesky de $R$, $Y=LZ$ y $U_i=\Phi(Y_i)$. Entonces $(U_1,U_2)$ tiene la cópula gaussiana $C_R(u_1,u_2)=\Phi_R\big(\Phi^{-1}(u_1),\Phi^{-1}(u_2)\big)$, con $\Phi_R$ la función de distribución de $N(0,R)$. Para dos variables, con $\rho$ el coeficiente de $R$,

$$
Y_1=Z_1,\qquad Y_2=\rho Z_1+\sqrt{1-\rho^2}\,Z_2.\tag{5.3}
$$

**Demostración · [Proposición 5.6](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-gauss).** Por el teorema [Teorema 5.2](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-lz), $Y\sim N(0,LL^{\top})=N(0,R)$; sus marginales son $N(0,1)$ porque $R$ tiene unos en la diagonal, así que $U_i=\Phi(Y_i)\sim U(0,1)$. Como $\Phi$ es estrictamente creciente, $\{U_i\le u_i\}=\{Y_i\le\Phi^{-1}(u_i)\}$, y

$$
P(U_1\le u_1,U_2\le u_2)=P\big(Y_1\le\Phi^{-1}(u_1),Y_2\le\Phi^{-1}(u_2)\big)=\Phi_R\big(\Phi^{-1}(u_1),\Phi^{-1}(u_2)\big).
$$

Las fórmulas [(5.3)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-gauss) son [(5.2)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-l2) con $\sigma_1=\sigma_2=1$. $\blacksquare$

∎

La $\tau$ de Kendall de la cópula gaussiana es $\tau=\tfrac2\pi\arcsin\rho$ (se verifica en la literatura y en el laboratorio), así que $\tau=0{,}5$ pide $\rho=\sin(\pi/4)=0{,}7071$. La **cópula t** (*t copula*) con $\nu$ grados de libertad se genera igual y se divide el vector por $\sqrt{W/\nu}$, con $W$ una $\chi^2_\nu$ independiente de $Z$ (la $\chi^2$ es una suma de cuadrados de normales, del [cap. 4](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html)); después $U_i=T_\nu\big(Y_i/\sqrt{W/\nu}\big)$ con $T_\nu$ la función de distribución $t$. Tiene la misma $\tau=\tfrac2\pi\arcsin\rho$ y colas más pesadas.

**Cópulas arquimedianas.** Si $V$ es una variable positiva con **transformada de Laplace** (*Laplace transform*) $\psi(s)=E\,e^{-sV}$, la **cópula arquimediana** (*Archimedean copula*) asociada es $C(u,v)=\psi\big(\psi^{-1}(u)+\psi^{-1}(v)\big)$. No hace falta saber más para generarla.

**Teorema 5.7** (Marshall-Olkin). Sea $V>0$ con transformada de Laplace $\psi$ (continua y estrictamente decreciente), y sean $E_1,E_2\sim\text{Exp}(1)$ independientes entre sí y de $V$. Entonces $U_i=\psi(E_i/V)$ son uniformes y $(U_1,U_2)$ tiene la cópula $C(u,v)=\psi\big(\psi^{-1}(u)+\psi^{-1}(v)\big)$.

**Demostración · [Teorema 5.7](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-mo).** Dado $V=s$, las $U_i$ son independientes. Como $\psi$ es decreciente, $\{U_i\le u_i\}=\{E_i\ge s\,\psi^{-1}(u_i)\}$ tiene probabilidad $e^{-s\psi^{-1}(u_i)}$. Quitando la condición con la transformada de Laplace de $V$,

$$
P(U_1\le u_1,U_2\le u_2)=E\Big[e^{-V\psi^{-1}(u_1)}\,e^{-V\psi^{-1}(u_2)}\Big]=\psi\big(\psi^{-1}(u_1)+\psi^{-1}(u_2)\big).
$$

Con $u_2=1$ queda $\psi(\psi^{-1}(u_1)+\psi^{-1}(1))=\psi(\psi^{-1}(u_1))=u_1$, pues $\psi(0)=1$ (de modo que $\psi^{-1}(1)=0$): la marginal es uniforme. $\blacksquare$

∎

**Clayton.** Con $V\sim\text{Gamma}(1/\theta,1)$ (de tasa 1), $\psi(s)=E\,e^{-sV}=\int_0^\infty x^{1/\theta-1}e^{-(1+s)x}dx/\Gamma(1/\theta)=(1+s)^{-1/\theta}$, y $\psi^{-1}(u)=u^{-\theta}-1$. La cópula resultante es la de **Clayton** (*Clayton copula*),

$$
C(u,v)=\big(u^{-\theta}+v^{-\theta}-1\big)^{-1/\theta},\qquad \theta>0,\tag{5.4}
$$

y el algoritmo es: $V\sim\text{Gamma}(1/\theta,1)$ (cap. 4), $E_i\sim\text{Exp}(1)$ por inversión y $U_i=(1+E_i/V)^{-1/\theta}$. Su $\tau$ es $\theta/(\theta+2)$, de modo que $\tau=0{,}5$ da $\theta=2$. Hay un camino alternativo, por la **condicional**: se genera $u$ uniforme, se genera $w$ uniforme independiente y se resuelve $\partial C(u,v)/\partial u=w$ para $v$ (ejercicio 5).

**Gumbel.** Con $V$ positiva estable de índice $1/\theta$ (se genera con una fórmula de Kanter, que se cita sin demostrar), $\psi(s)=e^{-s^{1/\theta}}$ y $C(u,v)=\exp\big(-[(-\ln u)^\theta+(-\ln v)^\theta]^{1/\theta}\big)$, con $\tau=1-1/\theta$ y por tanto $\theta=2$ para $\tau=0{,}5$.

*Diagrama: **Generar un par con una cópula y marginales dadas.** Izquierda, la gaussiana: dos normales independientes, el factor de Cholesky y $U_i=\Phi(Y_i)$. Derecha, Clayton por Marshall-Olkin: el factor común $V$, dos exponenciales y $U_i=(1+E_i/V)^{-1/\theta}$. Los dos caminos terminan igual: $X_i=F_i^{-1}(U_i)$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-4))

### Qué cambia: las colas conjuntas

Las tres familias, con la misma $\tau=0{,}5$, producen nubes distintas. Lo que las separa es lo que ocurre en los extremos, que se mide con la **dependencia de cola** (*tail dependence*): $\lambda_L=\lim_{u\to0^+}C(u,u)/u$ (la probabilidad de que una variable sea extremadamente pequeña dado que la otra lo es) y $\lambda_U$ la simétrica de arriba. Para Clayton se calcula en una línea.

**Proposición 5.8** (la cola inferior de Clayton). Para la cópula de Clayton, $\lambda_L=2^{-1/\theta}$ y $\lambda_U=0$.

**Demostración · [Proposición 5.8](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-cola).** Por [(5.4)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-clayton), $C(u,u)/u=(2u^{-\theta}-1)^{-1/\theta}/u=\big(u^{\theta}(2u^{-\theta}-1)\big)^{-1/\theta}=(2-u^{\theta})^{-1/\theta}\to2^{-1/\theta}$ cuando $u\to0$. Para la cola superior, $P(U>1-u,V>1-u)=1-2(1-u)+C(1-u,1-u)$, que se desarrolla así. Como $(1-u)^{-\theta}=1+\theta u+\tfrac{\theta(\theta+1)}2u^2+o(u^2)$, queda $2(1-u)^{-\theta}-1=1+2\theta u+\theta(\theta+1)u^2+o(u^2)$, y con $(1+x)^{-1/\theta}=1-\tfrac x\theta+\tfrac{\theta+1}{2\theta^2}x^2+o(x^2)$ y $x=2\theta u+\theta(\theta+1)u^2+o(u^2)$ resulta $C(1-u,1-u)=1-2u+(\theta+1)u^2+o(u^2)$. Entonces $1-2(1-u)+C(1-u,1-u)=(\theta+1)u^2+o(u^2)$, y dividida entre $u$ tiende a 0. $\blacksquare$

∎

Con $\theta=2$, $\lambda_L=2^{-1/2}=0{,}7071$. La gaussiana tiene $\lambda_L=\lambda_U=0$ si $|\rho|<1$ (aunque la correlación sea alta, sus extremos conjuntos son asintóticamente independientes); la $t$ con $\nu=3$ y $\rho=0{,}7071$ tiene $\lambda_L=\lambda_U=0{,}454$; Gumbel tiene $\lambda_U=2-2^{1/\theta}=0{,}5858$ y $\lambda_L=0$.

**Ejemplo 5.9** (las dos duraciones, con $\tau=0{,}5$ y marginales Exp(media 4)). Para cualquier cópula, $P(U>a,V>a)=1-2a+C(a,a)$. Con $a=0{,}99$ (cuantil de 18,42 minutos) y $a=0{,}01$:

| cópula | ambas por encima del cuantil 99 % | ambas por debajo del cuantil 1 % |
|---|---|---|
| independencia | $0{,}00010$ | $0{,}00010$ |
| gaussiana, $\rho=0{,}7071$ | $0{,}00273$ | $0{,}00273$ |
| $t$, $\nu=3$, $\rho=0{,}7071$ | $0{,}00471$ | $0{,}00471$ |
| Clayton, $\theta=2$ | $0{,}00029$ | $0{,}00707$ |
| Gumbel, $\theta=2$ | $0{,}00589$ | $0{,}00148$ |

Con la misma $\tau$, la probabilidad de que las dos llamadas sean extremadamente cortas a la vez va de $0{,}00148$ (Gumbel) a $0{,}00707$ (Clayton), 4,8 veces; la de que las dos sean extremadamente largas, de $0{,}00029$ a $0{,}00589$, 20 veces. La independencia da $0{,}0001$, porque $0{,}01\times0{,}01$. Los de Clayton y Gumbel salen de las fórmulas cerradas; los de la gaussiana y la $t$, de integrar numéricamente.

*Diagrama: **Misma $\tau=0{,}5$, cuatro cópulas.** 800 puntos de cada una en el cuadrado unidad: gaussiana, $t$ con $\nu=3$, Clayton y Gumbel. En naranja, los puntos de las dos esquinas de lado $0{,}05$. Clayton junta los extremos abajo; Gumbel, arriba; la $t$, en los dos lados; la gaussiana los junta menos.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-5))

*Diagrama: **Las colas conjuntas de cada cópula.** Barras con la probabilidad de que ambas variables estén por debajo de su cuantil 1 % (naranja) y por encima de su cuantil 99 % (azul), con $\tau=0{,}5$. Clayton concentra los extremos abajo: $0{,}00707$ contra $0{,}00029$. Gumbel los concentra arriba. La gaussiana y la $t$ son simétricas, la $t$ con más probabilidad.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-6))

¿De dónde sale la cola inferior pesada de Clayton? Del factor común $V$. Dado $V=s$, las dos $U_i=(1+E_i/s)^{-1/\theta}$ son independientes, y con $V$ chico las dos caen cerca de 0. Como una gamma de forma $1/\theta=0{,}5$ acumula casi toda su masa cerca de 0, la mayoría de los pares comparte un $V$ chico y cae junta abajo; los $V$ grandes son raros y empujan las dos hacia 1.

*Diagrama: **El factor común de Clayton.** Tres paneles con $V$ fijo ($0{,}02$; $0{,}5$ y $3$), con 250 puntos cada uno: dado $V$, las dos coordenadas son independientes, y $V$ chico las junta cerca de 0, $V$ grande cerca de 1. A la derecha, los $V$ mezclados con la ley gamma: 700 puntos de la cópula de Clayton.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-7))

> **Laboratorio interactivo: Mismas marginales, distinta dependencia: cambia la cópula y su parámetro y mira la nube y las colas conjuntas**
>
> El laboratorio genera 100 000 pares con la cópula que elijas y la $\tau$ de Kendall que fijes (semilla 2026), muestra 3000 en la nube (en escala uniforme o en minutos con marginales exponenciales de media 4) y compara, en las dos esquinas, la probabilidad simulada con su intervalo de confianza y la exacta. Antes de mirar, apuesta con el botón «Predice». ¿Con qué $\tau$ coinciden más la gaussiana y la $t$? ¿Qué pasa con Gumbel y con Clayton al subir $\tau$?
>
> La semilla inicial es 2026. Todas las cópulas comparten la misma τ de Kendall y las mismas marginales; solo cambia dónde se juntan los extremos. Clayton genera aquí por el método de la condicional. Antes de pulsar «Predice», apuesta: con τ = 0,50, ¿qué cópula tiene la cola de abajo más pesada?
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-lab-1

### Práctica (en la terminal): Clayton contra gaussiana: ¿cuántas veces coinciden los extremos?

Vas a generar un millón de pares con marginales exponenciales de media 4 minutos, una vez con la cópula de Clayton y otra con la gaussiana de la misma $\tau=0{,}5$, y a contar los pares en los dos extremos. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `copula_clayton.py` en la carpeta.

```
"""Clayton contra gaussiana con la misma tau de Kendall: ¿cuántas veces coinciden los extremos?
Uso: python copula_clayton.py   (en la carpeta simulacion, con el entorno activado)
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
n = 1_000_000
tau = 0.5
theta = 2 * tau / (1 - tau)          # Clayton: tau = theta / (theta + 2)
rho = np.sin(np.pi * tau / 2)        # gaussiana: tau = (2/pi) arcsin(rho)
print(f"theta de Clayton = {theta:.4f}; rho de la gaussiana = {rho:.4f}")

# Clayton por Marshall-Olkin: V ~ Gamma(1/theta, 1), E_i ~ Exp(1), U_i = (1 + E_i/V)^(-1/theta)
V = rng.gamma(1 / theta, 1.0, n)
E = rng.exponential(1.0, (n, 2))
U_cl = (1 + E / V[:, None]) ** (-1 / theta)

# Gaussiana por Cholesky de la matriz de correlación
L = np.linalg.cholesky(np.array([[1.0, rho], [rho, 1.0]]))
U_ga = stats.norm.cdf(rng.standard_normal((n, 2)) @ L.T)

# Mismas marginales: exponenciales de media 4 minutos (cuantil de la exponencial)
X_cl = -4 * np.log1p(-U_cl)
X_ga = -4 * np.log1p(-U_ga)
q99 = -4 * np.log(0.01)
q01 = -4 * np.log(0.99)
print(f"cuantil 99 % = {q99:.3f} min; cuantil 1 % = {q01:.4f} min")

# Comprobar la tau y las marginales
for nombre, X, U in (("Clayton", X_cl, U_cl), ("gaussiana", X_ga, U_ga)):
    t = stats.kendalltau(U[:200_000, 0], U[:200_000, 1])[0]
    print(f"{nombre}: tau = {t:.4f}; media de X1 = {X[:, 0].mean():.3f} (debe ser 4)")

# Las dos colas
exacto = {"Clayton": (0.00029, 0.00707), "gaussiana": (0.00273, 0.00273)}
print("\nprobabilidad de que AMBOS superen su cuantil 99 % / AMBOS estén bajo su cuantil 1 %")
print(f"independencia: {0.01**2:.5f} / {0.01**2:.5f}")
for nombre, X in (("Clayton", X_cl), ("gaussiana", X_ga)):
    arriba = np.mean((X[:, 0] > q99) & (X[:, 1] > q99))
    abajo = np.mean((X[:, 0] < q01) & (X[:, 1] < q01))
    print(f"{nombre}: {arriba:.5f} ({int(arriba * n)} pares) / {abajo:.5f} ({int(abajo * n)} pares)"
          f"   exacto: {exacto[nombre][0]:.5f} / {exacto[nombre][1]:.5f}")

# Figura: 3000 pares de cada una, en escala uniforme, con las esquinas resaltadas
fig, ejes = plt.subplots(1, 2, figsize=(10, 4.6))
for ax, U, nombre in ((ejes[0], U_cl, "Clayton"), (ejes[1], U_ga, "gaussiana")):
    P = U[:3000]
    esq = ((P < 0.05).all(axis=1)) | ((P > 0.95).all(axis=1))
    ax.scatter(P[~esq, 0], P[~esq, 1], s=4, alpha=0.5)
    ax.scatter(P[esq, 0], P[esq, 1], s=8, color="tab:red")
    ax.set_title(f"{nombre}, tau = 0,5")
    ax.set_xlabel("u")
    ax.set_ylabel("v")
    ax.set_aspect("equal")
plt.tight_layout()
plt.savefig("copula_clayton.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python copula_clayton.py
```

**Qué observar:** con la misma $\tau\approx0{,}5005$ y las mismas marginales (media 4), las colas son muy distintas. La probabilidad de que **ambas superen el cuantil 99 %** (18,42 minutos) es $0{,}00029$ con Clayton (286 pares de un millón) y $0{,}00277$ con la gaussiana (2766 pares), contra $0{,}0001$ si fueran independientes. La de que **ambas estén bajo el cuantil 1 %** (0,04 minutos) es $0{,}00700$ con Clayton (6996 pares) y $0{,}00276$ con la gaussiana: el orden se invierte. Clayton concentra los extremos abajo (su dependencia de cola inferior es $2^{-1/2}=0{,}7071$ y la superior, 0), y la gaussiana los reparte igual en las dos esquinas. Las cifras simuladas coinciden con las exactas ($0{,}00029$ y $0{,}00707$; $0{,}00273$) dentro del error de Monte Carlo. Mirar una sola cola habría dado la conclusión contraria.

## Estadísticos de orden: generar el máximo, el mínimo o el $k$-ésimo sin ordenar toda la muestra

> **Imagínalo así.** Quien quiere saber cuál es la llamada más larga de un turno no necesita ordenar todas las llamadas: le basta mirar cada una y quedarse con la mayor. Aquí hay algo mejor: si el turno tiene $n$ llamadas independientes, el valor de la más larga se puede **generar directamente**, con un solo número aleatorio, sin generar las otras $n-1$.

El **estadístico de orden** $k$ (*order statistic*) de $X_1,\dots,X_n$ es $X_{(k)}$, el $k$-ésimo valor al ordenar la muestra de menor a mayor; $X_{(1)}$ es el mínimo y $X_{(n)}$ el máximo. Su teoría (densidad conjunta, distribución empírica) está en [Inferencia estadística, cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html). Ordenar $n$ valores cuesta del orden de $n\log n$ comparaciones. Lo que sigue lo evita.

**Teorema 5.10** (el máximo de $n$ uniformes). Sean $U_1,\dots,U_n$ uniformes independientes en $(0,1)$ y $U_{(n)}$ su máximo. Entonces $P(U_{(n)}\le x)=x^n$ para $0\le x\le1$, y por tanto $U_{(n)}$ tiene la misma ley que $V^{1/n}$ con $V\sim U(0,1)$. Si $X_1,\dots,X_n$ son independientes con función de distribución $F$, su máximo tiene la ley de $F^{-1}(V^{1/n})$ y su mínimo, la de $F^{-1}\big(1-(1-V)^{1/n}\big)$.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-max).** Todas las $U_i\le x$ si y solo si el máximo es $\le x$, y por independencia $P(U_{(n)}\le x)=x^n$. La variable $V^{1/n}$ cumple $P(V^{1/n}\le x)=P(V\le x^n)=x^n$, la misma función de distribución. Para $F$ general se toma $X_i=F^{-1}(U_i)$ (cap. 3), que tiene ley $F$; como $F^{-1}$ es no decreciente, $\max_iF^{-1}(U_i)=F^{-1}(\max_iU_i)=F^{-1}(U_{(n)})$. Para el mínimo, $P(U_{(1)}>x)=(1-x)^n$, así que $U_{(1)}$ tiene la ley de $1-(1-V)^{1/n}$, y se aplica $F^{-1}$ de la misma forma. $\blacksquare$

∎

Son dos operaciones, una potencia y un cuantil, y no importa si $n$ es 10 o $10^9$. Es la transformada inversa del [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) aplicada a la función de distribución $x^n$.

**Ejemplo 5.11** (la llamada más larga de 50). Un turno tiene 50 llamadas, cada una exponencial de media 4 minutos, con $F^{-1}(u)=-4\ln(1-u)$. La más larga se genera como $X_{(50)}=-4\ln\big(1-V^{1/50}\big)$. Su mediana sale con $V=0{,}5$: $0{,}5^{1/50}=0{,}98623$ y $X=-4\ln(0{,}01377)=17{,}14$ minutos. La media es $4\,H_{50}=17{,}997$ minutos, con $H_{50}=\sum_{k\le50}1/k$, y la probabilidad de que ninguna pase de 10 minutos, $(1-e^{-2{,}5})^{50}=0{,}0138$.

Con la misma idea se obtiene el límite de los máximos: si $M=U_{(n)}$, $P\big(n(1-M)>y\big)=(1-y/n)^n\to e^{-y}$, de modo que $n(1-M)$ se parece a una exponencial de tasa 1 cuando $n$ crece.

*Diagrama: **El máximo como $U^{1/n}$.** Izquierda, la función de distribución $x^n$ para $n=1,2,5,20$: con $U=0{,}6$ y $n=5$ se sube hasta la curva y se baja hasta $0{,}6^{1/5}=0{,}9028$. Derecha, el histograma de $n(1-\text{máx})$ con $n=1000$ y 20 000 réplicas, sobre la exponencial de tasa 1.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-8))

**El $k$-ésimo y la muestra ordenada.** El máximo es el caso $k=n$. Para otros $k$ se puede generar $U_{(k)}$ con una $\text{Beta}(k,n-k+1)$ (cap. 4), cuya densidad $\tfrac{n!}{(k-1)!(n-k)!}x^{k-1}(1-x)^{n-k}$ sale de contar cuántas de las $n$ uniformes caen debajo de $x$. Y si se quiere **toda** la muestra ya ordenada, también sin ordenar:

**Proposición 5.12** (la muestra ordenada, de mayor a menor). Sean $U_{(1)}<\dots<U_{(n)}$ los estadísticos de orden de $n$ uniformes. Las razones $W_n=U_{(n)}$, $W_k=U_{(k)}/U_{(k+1)}$ para $k=1,\dots,n-1$ son independientes y $P(W_k\le r)=r^k$. Es decir, $W_k$ tiene la ley de $V_k^{1/k}$ con $V_k$ uniforme, y

$$
U_{(n)}=V_n^{1/n},\qquad U_{(k)}=U_{(k+1)}\,V_k^{1/k}\quad(k=n-1,\dots,1).\tag{5.5}
$$

**Demostración · [Proposición 5.12](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-orden).** El vector $(U_{(1)},\dots,U_{(n)})$ tiene densidad $n!$ en el conjunto $0<u_1<\dots<u_n<1$ (hay $n!$ ordenamientos igual de probables de la muestra). Hacemos el cambio $w_n=u_n$, $w_k=u_k/u_{k+1}$, cuya inversa es $u_k=w_kw_{k+1}\cdots w_n$ y lleva $\{0<u_1<\dots<u_n<1\}$ a $(0,1)^n$. La matriz jacobiana es triangular, porque $\partial u_k/\partial w_j=0$ si $j<k$, y su diagonal es $\partial u_k/\partial w_k=w_{k+1}\cdots w_n$. El determinante es $\prod_{k=1}^{n}w_{k+1}\cdots w_n=\prod_{j=2}^{n}w_j^{\,j-1}$, porque $w_j$ aparece en $\partial u_k/\partial w_k$ para cada $k<j$, es decir $j-1$ veces. La densidad de $w$ es entonces $n!\prod_{j=1}^{n}w_j^{\,j-1}=\prod_{j=1}^{n}\big(j\,w_j^{\,j-1}\big)$, pues $\prod_jj=n!$. Es un producto: las $W_j$ son independientes y $W_j$ tiene densidad $j\,w^{j-1}$, o sea función de distribución $r^j$. $\blacksquare$

∎

La recursión [(5.5)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-orden) usa $n$ uniformes y $n$ potencias para dar la muestra ordenada completa, contra $n\log n$ comparaciones de ordenar. Aplicando $F^{-1}$ a cada $U_{(k)}$ se obtiene la muestra ordenada de $F$. Con la semilla 2026 y $n=5$, las cinco uniformes ordenadas son $0{,}1063;\ 0{,}2994;\ 0{,}4920;\ 0{,}6340;\ 0{,}7088$.

*Diagrama: **La muestra ordenada sin ordenar.** El máximo sale con $U^{1/n}$; cada estadístico de orden menor es el anterior multiplicado por $V^{1/k}$ con $V$ uniforme nueva. A la derecha, el ejemplo con $n=5$: cada punto es el anterior por un factor menor que 1.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-9))

> **Laboratorio interactivo: El máximo sin ordenar: genera el máximo de n uniformes como U^(1/n) y compáralo con ordenar n valores, en histograma y en tiempo**
>
> El laboratorio genera 20 000 máximos (o mínimos) de $n$ uniformes con $U^{1/n}$ y otras réplicas ordenando $n$ valores, y dibuja los dos histogramas de $y=n(1-\text{máx})$ sobre la densidad exacta. Debajo mide el tiempo de cada método en tu navegador (los tiempos son de tu equipo). Sube $n$ hasta $10^6$. ¿Dónde se ve que el histograma se parece a la exponencial? ¿Cuántas veces es más lento ordenar?
>
> La variable que se dibuja es y = n (1 − máximo) (o n · mínimo en el otro caso), que para n grande se parece a una exponencial de tasa 1. Los tiempos son del navegador de tu equipo: cambian de una máquina a otra, pero no su orden de magnitud. La semilla inicial es 2026.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-lab-4

## Simulación de series temporales: un AR(1) y el arranque en el estado estacionario

Las esperas de horas consecutivas en el centro no son independientes: una hora de esperas largas suele ir seguida de otra. El modelo más sencillo de esa memoria es el **autorregresivo de orden 1** (*autoregressive*, AR(1)): con media $\mu$, coeficiente $\phi$ con $|\phi|<1$ y ruido $\varepsilon_n$ normal estándar independiente,

$$
X_n=\mu+\phi\,(X_{n-1}-\mu)+\sigma\,\varepsilon_n,\qquad n\ge1.\tag{5.6}
$$

Los modelos de series temporales, su estimación y su identificación están en [Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) (en preparación); aquí interesa **cómo se simula**, y el único detalle delicado es **dónde se arranca**. Se simula con un ciclo: dado $X_{n-1}$, se genera una normal y se aplica [(5.6)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-ar1). Es una cadena de Markov con espacio continuo, y como en el [cap. 8 de Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/08-distribucion-estacionaria.html), tiene una ley estacionaria.

**Observación 5.13** (la espera media por hora (ficticia)). La espera media, en minutos, de cada hora del turno se modela con $\mu=10$, $\phi=0{,}8$ y $\sigma=1$ (cifras ficticias): una hora con esperas altas hace probable que la siguiente también lo sea. Si se arranca la simulación en $X_0=0$ (un centro vacío), las primeras observaciones están muy por debajo de 10 solo por el arranque, no porque el modelo lo diga.

**Teorema 5.14** (el arranque en el estado estacionario). Sea $|\phi|<1$. (a) Desde $X_0=x_0$ fijo, $X_n$ es normal con $E(X_n)=\mu+\phi^n(x_0-\mu)$ y $\operatorname{Var}(X_n)=\sigma^2\dfrac{1-\phi^{2n}}{1-\phi^2}$. (b) Si $X_0\sim N\big(\mu,\sigma^2/(1-\phi^2)\big)$, independiente de los ruidos, entonces $X_n\sim N\big(\mu,\sigma^2/(1-\phi^2)\big)$ para todo $n$: el proceso es estacionario.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-ar).** (a) Iterando [(5.6)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-ar1), $X_n-\mu=\phi^n(X_0-\mu)+\sigma\sum_{k=1}^n\phi^{\,n-k}\varepsilon_k$, una combinación lineal de normales independientes: es normal. Con $X_0=x_0$ la media es $\phi^n(x_0-\mu)$ y la varianza $\sigma^2\sum_{k=1}^n\phi^{2(n-k)}=\sigma^2(1-\phi^{2n})/(1-\phi^2)$, por la suma geométrica.

(b) $X_1=\mu+\phi(X_0-\mu)+\sigma\varepsilon_1$ es normal (suma de independientes normales), con media $\mu$ y varianza $\phi^2\frac{\sigma^2}{1-\phi^2}+\sigma^2=\sigma^2\frac{\phi^2+1-\phi^2}{1-\phi^2}=\frac{\sigma^2}{1-\phi^2}$. Es la ley de $X_0$, y por inducción la de todo $X_n$ (el paso siguiente solo usa que $X_n$ tiene esa ley y es independiente de $\varepsilon_{n+1}$). $\blacksquare$

∎

Con $\mu=10$, $\phi=0{,}8$, $\sigma=1$ la varianza estacionaria es $1/0{,}36=2{,}7778$ (desviación $1{,}6667$). Arrancando en cero, $E(X_n)=10(1-0{,}8^n)$ vale $2{,}00$ en $n=1$, $6{,}72$ en $n=5$, $8{,}93$ en $n=10$ y $9{,}88$ en $n=20$; el sesgo baja de 5 % de la media desde $n=14$. Si se promedian las 10 primeras observaciones sin calentar, la media estimada queda 35,7 % por debajo de 10.

*Diagrama: **Dos arranques para el mismo AR(1).** Izquierda, 12 trayectorias que arrancan en 0: la media sobre 20 000 réplicas (naranja) sube como $10(1-0{,}8^n)$. Derecha, 12 trayectorias que arrancan en la ley estacionaria: la media vale 10 desde el principio y no hay sesgo que quitar.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-diagrama-10))

Hay dos remedios. El primero, el de arriba: **arrancar ya en la distribución estacionaria**, posible aquí porque se conoce; así no hay que descartar nada. El segundo, cuando la estacionaria no se conoce (casi siempre, en un sistema complicado): simular y **descartar el calentamiento** (*warm-up* o *burn-in*), las primeras observaciones. Cuántas descartar y cómo se detecta es el tema del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html) para sistemas simulados y del [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html) para cadenas de Markov Monte Carlo.

> **Laboratorio interactivo: AR(1) con y sin calentamiento: arranca en cero o en la distribución estacionaria y mira las primeras observaciones sesgadas**
>
> El laboratorio simula 400 réplicas de un AR(1) con media 10 y las dibuja, junto con la media simulada y la esperanza exacta $10(1-\phi^n)$, y la varianza simulada contra la exacta. Cambia $\phi$ y $\sigma$ y alterna entre arrancar en cero y arrancar en la estacionaria. La lectura da en qué $n$ el sesgo baja de 5 % y cuánto subestima la media quien promedia las primeras 10 observaciones. ¿Qué pasa con el calentamiento cuando $\phi$ se acerca a 1?
>
> El proceso es X_n = 10 + φ (X_n−1 − 10) + σ ε_n con ruido normal estándar. Con el arranque en cero, las primeras observaciones están lejos de la media 10: es el sesgo del arranque, que se cura esperando (calentamiento) o arrancando ya en la distribución estacionaria N(10; σ²/(1 − φ²)). La semilla inicial es 2026.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#05-lab-5

> **En la práctica.** **Dónde vive esto.** `numpy.random.Generator.multivariate_normal` genera vectores normales (por omisión con la descomposición en valores singulares, con opciones `'eigh'` y `'cholesky'`); `scipy.stats.multivariate_normal` y `scipy.stats.multivariate_t` los generan y evalúan densidades. Las cópulas están en `statsmodels.distributions.copula` (gaussiana, $t$, Clayton, Gumbel y Frank) y en el paquete `copula` de R, con generación, ajuste y pruebas. En finanzas y seguros la cópula se usa para sumar pérdidas dependientes (de carteras, de ramos), y la elección de la familia importa justamente por las colas: una gaussiana subestima la probabilidad de que muchas cosas salgan mal a la vez si los datos muestran dependencia de cola. En trazado de rayos y en simulación de escenarios se usa $U^{1/n}$ para el máximo de $n$ muestras sin generar las demás, y la regla de Cholesky es la base de generar procesos gaussianos (cap. 6).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Calcula el factor de Cholesky de $\Sigma=\begin{pmatrix}1&-0{,}5\\-0{,}5&1\end{pmatrix}$ y genera con él el vector $X=LZ$ para $Z=(1;\,2)$.

**Pista.** Usa [(5.2)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-l2) con $\sigma_1=\sigma_2=1$ y $\rho=-0{,}5$.

**Solución.** $L=\begin{pmatrix}1&0\\-0{,}5&\sqrt{0{,}75}\end{pmatrix}=\begin{pmatrix}1&0\\-0{,}5&0{,}8660\end{pmatrix}$. Con $Z=(1;2)$, $X=(1;\ -0{,}5+2\cdot0{,}8660)=(1;\ 1{,}2321)$. Se comprueba $LL^{\top}$: la entrada $(2,2)$ es $0{,}25+0{,}75=1$ y la $(1,2)$, $-0{,}5$.

**Ejercicio 5.2** ★☆☆. Demuestra que el mínimo de $n$ uniformes se genera como $1-(1-V)^{1/n}$ y que $E(U_{(1)})=1/(n+1)$. Después genera con la semilla 2026 mil mínimos de $n=20$ uniformes con la fórmula y compara su media con el valor exacto.

**Pista.** $P(U_{(1)}>x)=(1-x)^n$; la esperanza es $\int_0^1P(U_{(1)}>x)\,dx$.

**Solución.** $P(U_{(1)}\le x)=1-(1-x)^n$, y $1-(1-V)^{1/n}$ la tiene: $P(1-(1-V)^{1/n}\le x)=P(1-V\ge(1-x)^n)=1-(1-x)^n$. Además $E(U_{(1)})=\int_0^1(1-x)^ndx=1/(n+1)$. Con $n=20$ el valor exacto es $1/21=0{,}0476$; la desviación del mínimo es $\sqrt{20/(21^2\cdot22)}=0{,}0454$ y la media de mil réplicas tiene error estándar de $0{,}0014$, así que la media simulada debe quedar dentro de $0{,}0476\pm0{,}003$.

**Ejercicio 5.3** ★★☆. Demuestra que si $A$ es cualquier matriz con $AA^{\top}=\Sigma$, entonces $\mu+AZ\sim N(\mu,\Sigma)$ (no solo la triangular). Aplícalo a $\Sigma=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ con $A=Q\Lambda^{1/2}$, donde los valores propios son 3 y 1 y los vectores propios son $(1,1)/\sqrt2$ y $(1,-1)/\sqrt2$.

**Pista.** El teorema [Teorema 5.2](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-lz) ya vale para toda $A$; solo hay que verificar $AA^{\top}$.

**Solución.** El teorema se demostró para $A$ arbitraria. Con $Q=\tfrac1{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ y $\Lambda^{1/2}=\operatorname{diag}(\sqrt3,1)$, $A=Q\Lambda^{1/2}=\tfrac1{\sqrt2}\begin{pmatrix}\sqrt3&1\\\sqrt3&-1\end{pmatrix}$ y $AA^{\top}=Q\Lambda Q^{\top}=\begin{pmatrix}2&1\\1&2\end{pmatrix}$: la entrada $(1,1)$ es $\tfrac12(3+1)=2$ y la $(1,2)$, $\tfrac12(3-1)=1$.

**Ejercicio 5.4** ★★☆. Demuestra que si $g_1,g_2$ son estrictamente crecientes y continuas, $(g_1(X_1),g_2(X_2))$ tiene la misma cópula que $(X_1,X_2)$ (con marginales continuas), y que entonces su $\tau$ de Kendall es igual. Da un ejemplo en que la correlación de Pearson cambia.

**Pista.** $g_i(X_i)\le g_i(x_i)\iff X_i\le x_i$. Usa que $F_{g(X)}(g(x))=F_X(x)$.

**Solución.** La marginal de $g_i(X_i)$ es $G_i(y)=F_i(g_i^{-1}(y))$, así que $G_i(g_i(x))=F_i(x)$, y $\{g_i(X_i)\le g_i(x_i)\}=\{X_i\le x_i\}$. Entonces $P(g_1(X_1)\le g_1(x_1),g_2(X_2)\le g_2(x_2))=H(x_1,x_2)=C(F_1(x_1),F_2(x_2))=C(G_1(g_1(x_1)),G_2(g_2(x_2)))$, y como $g_i$ recorre todo el rango, la cópula de $(g_1(X_1),g_2(X_2))$ es $C$. La $\tau$ depende solo del signo de $(X_1-X_1')(X_2-X_2')$, que no cambia con funciones crecientes. Pearson: con la cópula gaussiana de $\tau=0{,}5$, pasar de uniformes a exponenciales de media 4 baja la correlación de $0{,}69$ a $0{,}67$; con una lognormal baja mucho más (lab 3).

**Ejercicio 5.5** ★★☆. Obtén el método de la condicional para Clayton: calcula $\partial C(u,v)/\partial u$ y despeja $v$ de $\partial C/\partial u=w$. Verifica que con $w$ uniforme, $v=\big(1+u^{-\theta}(w^{-\theta/(1+\theta)}-1)\big)^{-1/\theta}$.

**Pista.** $\dfrac{\partial}{\partial u}(u^{-\theta}+v^{-\theta}-1)^{-1/\theta}=u^{-\theta-1}(u^{-\theta}+v^{-\theta}-1)^{-1/\theta-1}$.

**Solución.** De $w=u^{-\theta-1}(u^{-\theta}+v^{-\theta}-1)^{-(1+\theta)/\theta}$ se obtiene $(u^{-\theta}+v^{-\theta}-1)=(wu^{\theta+1})^{-\theta/(1+\theta)}=w^{-\theta/(1+\theta)}u^{-\theta}$. Entonces $v^{-\theta}=1+u^{-\theta}\big(w^{-\theta/(1+\theta)}-1\big)$ y la fórmula sigue. $\partial C/\partial u=P(V\le v\mid U=u)$, así que si $w$ es uniforme independiente de $u$, $V=C_{2|1}^{-1}(w\mid u)$ tiene la condicional correcta (transformada inversa del cap. 3 aplicada a la condicional).

**Ejercicio 5.6** ★★★. Demuestra que si $(U_1,U_2)$ tiene la cópula de Clayton y $\theta\to0^+$, $C(u,v)\to uv$ (la independencia), y que cuando $\theta\to\infty$, $C(u,v)\to\min(u,v)$.

**Pista.** Para $\theta\to0$, $u^{-\theta}=e^{-\theta\ln u}\approx1-\theta\ln u$. Para $\theta\to\infty$, factoriza el mayor de $u^{-\theta}$ y $v^{-\theta}$.

**Solución.** Con $\theta\to0$: $u^{-\theta}+v^{-\theta}-1\approx1-\theta(\ln u+\ln v)$ y $(1-\theta\ln(uv))^{-1/\theta}\to e^{\ln(uv)}=uv$. Con $\theta\to\infty$ y, digamos, $u\le v$: $C=u\,\big(1+(u/v)^{\theta}-u^{\theta}\big)^{-1/\theta}$. El paréntesis está entre $1-u^{\theta}>0$ y 2 y no depende de $\theta$ más que por esas potencias; elevado a $-1/\theta\to0$ da un límite 1. Entonces $C\to u=\min(u,v)$.

**Ejercicio 5.7** ★★☆. Programa con la semilla 2026 un millón de pares con la cópula de Gumbel $\theta=2$ y marginales exponenciales de media 4 (con $V$ estable por la fórmula de Kanter: $V=\frac{\sin(\alpha\Theta)}{(\sin\Theta)^{1/\alpha}}\Big(\frac{\sin((1-\alpha)\Theta)}{W}\Big)^{(1-\alpha)/\alpha}$, $\alpha=1/\theta$, $\Theta\sim U(0,\pi)$, $W\sim\text{Exp}(1)$ y $U_i=\exp(-(E_i/V)^{\alpha})$) y estima $P(\text{ambos}>q_{99\%})$. Compárala con $0{,}00589$.

**Pista.** Es la práctica con otra cópula: cambia solo cómo se generan las $U_i$.

**Solución.** Con $10^6$ pares se esperan unos 5890 en la esquina superior, con error estándar $\sqrt{0{,}00589\cdot0{,}99411/10^6}=7{,}6\times10^{-5}$; la estimación debe quedar dentro de $0{,}00589\pm0{,}00015$. La cola inferior, $0{,}00148$, es menor que la de la gaussiana: la dependencia de Gumbel mira arriba.

**Ejercicio 5.8** ★★★. Demuestra, con la fórmula de [Teorema 5.14](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#sim05-ar), que quien promedia las primeras $m$ observaciones $X_1,\dots,X_m$ de un AR(1) que arranca en 0 estima la media $\mu$ con sesgo $-\mu\,\dfrac{\phi(1-\phi^m)}{m(1-\phi)}$. Evalúa con $\mu=10$, $\phi=0{,}8$ y $m=10$.

**Pista.** $E(X_n)=\mu(1-\phi^n)$, y $\sum_{n=1}^m\phi^n=\phi(1-\phi^m)/(1-\phi)$.

**Solución.** $E\big(\tfrac1m\sum_{n=1}^mX_n\big)=\mu-\tfrac\mu m\sum_{n=1}^m\phi^n=\mu-\mu\tfrac{\phi(1-\phi^m)}{m(1-\phi)}$. Con $\mu=10$, $\phi=0{,}8$ y $m=10$: $0{,}8(1-0{,}1074)/(10\cdot0{,}2)=0{,}3570$, de modo que el sesgo es $-3{,}57$, o 35,7 % de la media.

**Ejercicio 5.9** ★★★. Con la recursión [(5.5)](https://aaramirez.github.io/mate-simulacion/05-vectores-y-dependencia.html#eq:sim05-orden), demuestra que $U_{(1)}$ generado por ella tiene esperanza $1/(n+1)$. Hazlo con la forma $U_{(1)}=\prod_{k=1}^nV_k^{1/k}$ y con la independencia de los $V_k$.

**Pista.** $E(V^{1/k})=\int_0^1v^{1/k}dv=\dfrac{k}{k+1}$, y el producto de esperanzas telescopa.

**Solución.** $U_{(1)}=\prod_{k=1}^nV_k^{1/k}$ (se desarrolla la recursión de $k=n$ a $k=1$), y por independencia $E(U_{(1)})=\prod_{k=1}^n\frac{k}{k+1}=\frac1{n+1}$, que coincide con la esperanza del mínimo del ejercicio 2.

## Con la IA

### Prompt para la IA: Pon a prueba mi cópula

```
Te voy a pasar un programa que genera pares con una cópula de Clayton y marginales exponenciales para estimar la probabilidad de que ambas variables superen su cuantil 99 %. Revisa, en orden, de dónde sale el factor común, por qué las $U_i$ son uniformes, si apliqué bien el cuantil de la exponencial y si el número de pares alcanza para ver el evento. Señala el primer paso donde la estimación puede salir mal sin que el programa lo diga.
```

## La idea clave

La dependencia se genera aparte de las marginales: la cópula separa las dos cosas. Un vector normal sale de normales independientes y una matriz con $LL^{\top}=\Sigma$; un vector con la dependencia que se quiera, de una cópula (gaussiana por Cholesky, Clayton por un factor común gamma) a la que se aplican las funciones cuantil de las marginales; y con la misma $\tau$ las colas conjuntas pueden diferir 20 veces arriba y 4,8 veces abajo. El máximo de $n$ uniformes se genera con una sola, $U^{1/n}$, y toda la muestra ordenada con $n$ potencias. Y una serie como el AR(1) se arranca en su distribución estacionaria, o se calienta, para no llevar el sesgo del comienzo.

## Pruébate

### Pruébate

- **¿Qué dice el teorema de Sklar?**
  Respuesta: Que toda función de distribución conjunta es una cópula aplicada a las marginales, $H=C(F_1,F_2)$, y que es única si las marginales son continuas.
- **Si $L$ es el factor de Cholesky de $\Sigma$ y $Z$ son normales estándar independientes, ¿qué ley tiene $\mu+LZ$?**
  Respuesta: $N(\mu,LL^{\top})=N(\mu,\Sigma)$.
- **¿Qué medida de dependencia cambia al cambiar las marginales sin tocar la cópula?**
  Respuesta: La correlación de Pearson; la $\tau$ de Kendall y la $\rho$ de Spearman no cambian.
- **¿Por qué Clayton tiene dependencia de cola inferior pero no superior?**
  Respuesta: Porque su factor común $V$ gamma de forma $1/\theta$ acumula masa cerca de 0 y los pares con $V$ chico caen juntos cerca de 0; $\lambda_L=2^{-1/\theta}$ y $\lambda_U=0$.
- **¿Cómo se genera el máximo de $n$ uniformes con un solo número aleatorio?**
  Respuesta: Como $U^{1/n}$, porque su función de distribución es $x^n$ y se invierte.
- **¿Por qué un AR(1) que arranca en cero tiene las primeras observaciones sesgadas?**
  Respuesta: Porque $E(X_n)=\mu(1-\phi^n)$ está lejos de $\mu$ al principio; se arregla arrancando en la estacionaria $N(\mu,\sigma^2/(1-\phi^2))$ o descartando el calentamiento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se ajusta una cópula a datos con las pseudo-observaciones (los rangos divididos entre $n+1$) y qué es la cópula empírica?
   Pista: busca «empirical copula pseudo-observations rank Genest».
2. ¿Qué son las cópulas de vid (*vine copulas*) y por qué sirven para dimensión alta, cuando una sola familia arquimediana no basta?
   Pista: busca «vine copula pair-copula construction Aas».
3. ¿Cómo se contrasta la bondad de ajuste de una cópula ajustada a datos (*copula goodness-of-fit*) y qué estadístico se usa?
   Pista: busca «copula goodness-of-fit test Genest Rémillard Beaudoin».
4. ¿Qué dependencia de cola tienen las cópulas de Frank y de Joe, y cómo se estima $\lambda$ a partir de datos?
   Pista: busca «Frank copula Joe copula tail dependence coefficient estimation».
5. ¿Por qué la cópula gaussiana se criticó en la valoración de productos de crédito estructurado antes de 2008?
   Pista: busca «Gaussian copula credit derivatives tail dependence critique».

## Para saber más

### Para saber más

- [Copula (statistics)](https://en.wikipedia.org/wiki/Copula_%28statistics%29) · definición, Sklar, familias y dependencia de cola, en inglés
- [Cholesky decomposition](https://en.wikipedia.org/wiki/Cholesky_decomposition) · factorización, algoritmo y uso para generar vectores correlacionados, en inglés
- [Order statistic](https://en.wikipedia.org/wiki/Order_statistic) · distribución del máximo, del mínimo y del k-ésimo, en inglés
- [Non-Uniform Random Variate Generation](https://luc.devroye.org/rnbookindex.html) · Luc Devroye, el libro de referencia, gratuito en su sitio; ver el capítulo V (espaciamientos y estadísticos de orden) y el XI (distribuciones multivariantes), en inglés
- [NumPy: normal multivariante](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.multivariate_normal.html) · normal multivariante en NumPy, con sus métodos de factorización, en inglés
- [statsmodels: copulas](https://www.statsmodels.org/stable/distributions.html) · cópulas gaussiana, t y arquimedianas en Python, en inglés
- [Autoregressive model](https://en.wikipedia.org/wiki/Autoregressive_model) · el AR(1) y su estacionariedad, en inglés
