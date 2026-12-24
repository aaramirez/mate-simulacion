---
titulo: "Aceptación y rechazo, y la generación de la normal"
curso: "Simulación"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aceptación y rechazo, y la generación de la normal

*La función de distribución de la normal no se puede invertir con una fórmula, y la de la gamma tampoco, y aun así una computadora genera millones de normales por segundo. El truco es proponer con una densidad fácil que cubra a la difícil y aceptar cada propuesta con la probabilidad justa. El capítulo demuestra que lo aceptado tiene exactamente la densidad buscada, que se necesitan c intentos en promedio y que la mejor cota es c = sup f/g. Con eso construye la normal con una envolvente doble exponencial (aceptación 0,7602), Box-Muller, el método polar (0,7854) y el zigurat, la gamma de Marsaglia y Tsang, la beta, las colas pesadas y el cociente de uniformes (*ratio of uniforms*).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) generó variables invirtiendo la función de distribución: una uniforme y la función cuantil bastan, si la función cuantil se puede calcular. Aquí se ataca lo que la inversión no resuelve bien: la normal, la gamma, la beta, las densidades conocidas «salvo una constante». Se usan las transformaciones de variables y las distribuciones continuas de [Probabilidad (cap. 6)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) y [(cap. 9)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html), y la uniforme que entrega el generador del [cap. 2](https://aaramirez.github.io/mate-simulacion/02-numeros-pseudoaleatorios.html). Las prácticas se hacen en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html).

## El método de aceptación y rechazo, demostrado, y la eficiencia 1/c

> **Imagínalo así.** Quieres repartir confeti con la forma exacta de una montaña dibujada en un cartón. Solo sabes lanzar confeti parejo sobre una caja rectangular que cubre toda la montaña. Lo lanzas, miras cada pieza y te quedas solo con las que cayeron dentro de la silueta. Las que se quedan están repartidas como la montaña y las demás se tiran. Si la caja es muy grande, desperdicias casi todo; si ajusta, casi nada.

**Aceptación y rechazo** (*acceptance-rejection*, *rejection sampling*) hace eso con densidades. Se quiere generar de la densidad **objetivo** (*target density*) $f$. Se tiene otra densidad $g$, la **propuesta** (*proposal*), de la que se sabe generar y que cumple $f\le c\,g$ con una constante $c<\infty$. La función $c\,g$ se llama **envolvente** (*envelope*): una tapa que cubre a $f$. La fracción de intentos que se aceptan es la **tasa de aceptación** (*acceptance rate*).

**Definición 4.1** (aceptación y rechazo). Dadas $f$, $g$ y $c$ con $f(x)\le c\,g(x)$ para todo $x$, el algoritmo repite:

1. sortear $Y$ con densidad $g$;
2. sortear $U$ uniforme en $(0,1)$, independiente de $Y$;
3. si $U\le \dfrac{f(Y)}{c\,g(Y)}$, devolver $X=Y$ (se **acepta**); si no, **rechazar** el par $(Y,U)$ y volver al paso 1.

*Diagrama: **El algoritmo.** Se sortea la propuesta $Y\sim g$ y una uniforme $U$; si $U\le f(Y)/(c\,g(Y))$ se devuelve $Y$ y si no se tira el par y se empieza otra vez. A la derecha, los tres hechos que el teorema siguiente demuestra: se acepta con probabilidad $1/c$ en cada intento, los intentos son geométricos de media $c$ y hace falta que $f\le c\,g$ en todas partes.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-2))

**Teorema 4.2** (validez de aceptación y rechazo). Sean $Y\sim g$ y $U\sim U(0,1)$ independientes y $f\le c\,g$. Entonces:

- **(i)** $P\bigl(U\le f(Y)/(c\,g(Y))\bigr)=1/c$.
- **(ii)** Condicionada a que se acepte, $Y$ tiene densidad $f$.
- **(iii)** Si se repite con pares independientes, el número de intentos $N$ hasta la primera aceptación es geométrico, $P(N=k)=(1-\tfrac1c)^{k-1}\tfrac1c$, con $E\,N=c$ y $\operatorname{Var}N=c(c-1)$, y el valor aceptado $X$ tiene densidad $f$ y es independiente de $N$.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-ar).** Sea $A$ el suceso «se acepta». Como $f\le c\,g$, el cociente $f(y)/(c\,g(y))$ está en $[0,1]$, y para $y$ fijo la probabilidad de que $U$ lo quede por debajo es ese cociente. Para un conjunto $B$,

$$
P(Y\in B,\ A)=\int_B g(y)\,\frac{f(y)}{c\,g(y)}\,dy=\frac1c\int_B f(y)\,dy.\tag{4.1}
$$

Con $B=\mathbb R$ queda $P(A)=1/c$, que es (i). Dividiendo, $P(Y\in B\mid A)=\int_B f$, que es (ii). Los intentos son pares independientes que aceptan con probabilidad $p=1/c$, así que $N$ es geométrico con $E\,N=1/p=c$ y $\operatorname{Var}N=(1-p)/p^2=c(c-1)$. Por último, el $k$-ésimo intento es el aceptado si los $k-1$ anteriores se rechazan y este se acepta con $Y_k\in B$, y por [(4.1)](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#eq:sim04-conjunta)

$$
P(X\in B,\ N=k)=\bigl(1-\tfrac1c\bigr)^{k-1}\frac1c\int_B f=P(N=k)\int_B f,
$$

un producto: $X\sim f$ y es independiente de $N$. $\blacksquare$

La demostración solo usó que, dado $Y=y$, se acepta con probabilidad $q(y)=f(y)/(c\,g(y))$. Si se acepta con otra probabilidad $q(y)\in[0,1]$, el mismo cálculo muestra que la salida tiene densidad proporcional a $g\,q$.

∎

La eficiencia es $1/c$ y la geometría lo explica: el punto $(Y,\,U\,c\,g(Y))$ es uniforme **bajo la gráfica de** $c\,g$, que tiene área $c$, y se acepta cuando cae bajo la gráfica de $f$, que tiene área 1.

*Diagrama: **Los dardos bajo la gráfica.** Densidad objetivo $f(x)=6x(1-x)$ (una beta de parámetros 2 y 2) en verde, propuesta uniforme y $c=1{,}5$ (envolvente discontinua en naranja). Se lanzan 240 puntos uniformes bajo la envolvente: los de relleno azul caen bajo $f$ y se aceptan; los huecos naranja caen entre $f$ y $c\,g$ y se rechazan. La fracción aceptada se parece a $1/c=2/3$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-1))

El método funciona aunque $f$ se conozca solo **salvo una constante**.

**Corolario 4.3** (densidad sin normalizar). Sea $f=\tilde f/Z$, con $\tilde f\ge0$ calculable y $Z=\int\tilde f$ desconocida, y sea $\tilde f\le\tilde c\,g$. El algoritmo con la prueba $U\le\tilde f(Y)/(\tilde c\,g(Y))$ devuelve $X\sim f$, y la probabilidad de aceptar es $Z/\tilde c$.

**Demostración · [Corolario 4.3](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-sinnorm).** Es el [Teorema 4.2](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-ar) con $c=\tilde c/Z$: $f\le c\,g$, y el cociente de la prueba, $f/(c\,g)=(\tilde f/Z)/((\tilde c/Z)\,g)=\tilde f/(\tilde c\,g)$, no necesita $Z$. La aceptación es $1/c=Z/\tilde c$. $\blacksquare$

∎

Eso permite muestrear distribuciones a posteriori y densidades de la física, donde la constante es una integral imposible; el [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html) usa la misma idea.

**Ejemplo 4.4** (una beta de parámetros 3 y 2). La densidad es $f(x)=12x^2(1-x)$ en $[0,1]$, con máximo $16/9$ en $x=2/3$. Con propuesta uniforme, $f/g=f$ y $c=16/9=1{,}78$: se acepta el 56,25 % de las propuestas. Con la propuesta $g(x)=2x$ (la beta de parámetros 2 y 1, que se genera como $\sqrt U$), $f/g=6x(1-x)$ vale a lo más $3/2$ en $x=1/2$, así que $c=1{,}5$ y se acepta el 66,7 %.

> **Laboratorio interactivo: Aceptación y rechazo en vivo: elige la densidad objetivo y la envolvente, lanza puntos y mira los aceptados formar el histograma**
>
> Arriba, cada intento es un punto cuya altura es $U\,c\,g(Y)$; abajo, el histograma de los aceptados contra $f$. El laboratorio calcula la cota óptima $c=\sup f/g$ de cada pareja y compara la tasa observada con $1/c$ y con la distancia de Kolmogorov (la mayor diferencia entre la distribución de lo aceptado y la de $f$). Prueba la normal con la doble exponencial y con la Cauchy (la segunda desperdicia más) y la mezcla de dos campanas con la uniforme y con una normal ancha. «Lanzar de a poco» deja ver cómo el histograma se llena.
>
> Cada punto es un intento: su posición horizontal es el valor propuesto Y y su altura, U·c·g(Y). Los que caen bajo la curva verde se aceptan. Cambia la envolvente y mira cómo cambia el hueco entre las dos curvas: ese hueco son los intentos desperdiciados. Con pocos intentos el histograma es ruidoso; con 20 000 se pega a f.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-lab-1

## Elegir la envolvente: la cota óptima c

Dada $g$, ¿qué $c$ usar? Cualquier $c$ que cubra a $f$ sirve, pero el costo es $c$ intentos por valor, así que conviene el menor.

**Proposición 4.5** (la cota óptima). Dada una propuesta $g$, un $c$ es válido si y solo si $c\ge c^*:=\sup_{x:\,g(x)>0} f(x)/g(x)$ (y $f=0$ donde $g=0$), y $c^*$ es el que da el menor número medio de intentos. Además $c^*\ge1$, con $c^*=1$ si y solo si $f=g$ casi en todas partes. Si $c^*=\infty$, ninguna constante sirve.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-optima).** $f\le c\,g$ equivale a $c\ge f(x)/g(x)$ para todo $x$ con $g(x)>0$, es decir, a $c\ge c^*$; y entre los $c$ válidos el menor es $c^*$, que minimiza $E\,N=c$ por el [Teorema 4.2](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-ar). Integrando $f\le c^*g$ se obtiene $1=\int f\le c^*\int g=c^*$. Si $c^*=1$, la función $g-f\ge0$ tiene integral $0$ y por eso es nula casi en todas partes. $\blacksquare$

∎

La cota óptima también dice cuándo el método **no** se puede usar: si $f/g$ no está acotada no hay $c$. Pasa cuando la propuesta tiene colas más ligeras que el objetivo: una propuesta normal no puede cubrir una $t$ de Student, y una Cauchy sí puede cubrir una normal.

**Ejemplo 4.6** (la normal con una envolvente doble exponencial). Sea $f(x)=e^{-x^2/2}/\sqrt{2\pi}$ y $g(x)=\tfrac\lambda2e^{-\lambda|x|}$, la **doble exponencial** (*Laplace*): una exponencial de tasa $\lambda$ con un signo al azar. Entonces

$$
\frac{f(x)}{g(x)}=\frac{2}{\lambda\sqrt{2\pi}}\,e^{\lambda|x|-x^2/2},
$$

que crece hasta $|x|=\lambda$ (donde $\lambda|x|-x^2/2$ es máximo) y luego baja. Su máximo es

$$
c(\lambda)=\sqrt{\frac2\pi}\;\frac{e^{\lambda^2/2}}{\lambda}.\tag{4.2}
$$

Derivando $\ln c(\lambda)=\tfrac{\lambda^2}2-\ln\lambda+\text{const}$ se obtiene $\lambda-1/\lambda=0$: el mejor es $\lambda=1$, con $c=\sqrt{2e/\pi}=1{,}3155$. La prueba de aceptación se simplifica a $U\le e^{-(|Y|-1)^2/2}$, y la aceptación es $1/c=0{,}7602$. Con $\lambda=0{,}5$, $c=1{,}81$; con $\lambda=2$, $c=2{,}95$. Una Cauchy da $c=\sqrt{2\pi/e}=1{,}52$.

*Diagrama: **La normal bajo su envolvente.** A la izquierda, $f$ (verde) y $c\,g$ (naranja discontinua) con $c=\sqrt{2e/\pi}=1{,}3155$ y $g$ la doble exponencial de tasa 1: las curvas se tocan en $|x|=1$. A la derecha, $f/(c\,g)=e^{-(|x|-1)^2/2}$, la probabilidad de aceptar un valor propuesto $x$: vale $e^{-1/2}=0{,}607$ en el centro y 1 en $|x|=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-3))

¿Y si el $c$ elegido es demasiado chico? Entonces la envolvente no cubre a $f$ en alguna zona, y el algoritmo no falla con un aviso: entrega algo distinto.

**Proposición 4.7** (una cota demasiado chica). Si $c<c^*$ y se acepta con la prueba $U\,c\,g(Y)\le f(Y)$, la salida tiene densidad proporcional a $\min(f,\,c\,g)$ y la probabilidad de aceptar es $m/c$, con $m=\int\min(f,c\,g)<1$.

**Demostración · [Proposición 4.7](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-cpeq).** La función $\tilde f=\min(f,c\,g)$ cumple $\tilde f\le c\,g$ y la prueba del algoritmo es $U\le\tilde f(Y)/(c\,g(Y))$, porque $\min(f,cg)/(cg)=\min(f/(cg),1)$ y $U\le1$ siempre. Por el [Corolario 4.3](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-sinnorm) con $\tilde c=c$, la salida tiene densidad $\tilde f/m$ y la aceptación es $m/c$. Como $f$ supera a $c\,g$ en un conjunto de medida positiva, $m<1$. $\blacksquare$

∎

Donde $f>c\,g$ el algoritmo acepta siempre, pero no puede dar más de $c\,g$: esa masa de $f$ se pierde y el histograma se hunde en esa zona.

> **Laboratorio interactivo: La cota c: mueve c y la envolvente y mira la tasa de aceptación frente a 1/c; con un c demasiado pequeño, mira el histograma desviarse**
>
> Arriba, la normal, la doble exponencial de tasa $\lambda$ multiplicada por $c$, la zona donde $f$ queda sin cubrir y el histograma de los aceptados en 20 000 intentos. Abajo, la tasa de aceptación exacta contra $c$ y la recta $1/c$. Pon $\lambda=1$ y recorre $c$ de 1 a 2: pasado $1{,}3155$ el histograma coincide con $f$ y la tasa es $1/c$; antes, el histograma se hunde en $|x|\approx1$ y la tasa queda por debajo de $1/c$. Cambia $\lambda$: el $c$ mínimo sube hacia los dos lados.
>
> Arriba, el histograma de lo que el algoritmo entrega. Si c es al menos el mínimo c_mín = √(2/π)·e^λ²/2/λ, la envolvente cubre a f y el histograma coincide con f. Si c es menor, hay una zona donde f queda por encima de c·g (naranja): ahí el algoritmo acepta siempre, no puede dar más, y el histograma se hunde en esas zonas. Abajo, la tasa exacta vale 1/c mientras c alcanza y se separa de 1/c cuando no. El mínimo de c_mín sobre λ es √(2e/π) = 1,3155 en λ = 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-lab-3

La **dimensión alta** estropea el método.

**Ejemplo 4.8** (un punto al azar en una bola). Para generar un punto uniforme en la bola unidad de $\mathbb R^d$ se propone uno uniforme en el cubo $[-1,1]^d$ y se acepta si cae dentro. La aceptación es el cociente de volúmenes, $V_d/2^d$ con $V_d=\pi^{d/2}/\Gamma(d/2+1)$. Vale $0{,}785$ en $d=2$ (es el $\pi/4$ del método polar), $0{,}524$ en $d=3$, $0{,}00249$ en $d=10$ (unos 400 intentos por punto) y $2{,}46\times10^{-8}$ en $d=20$ (unos 40 millones). En dimensión 20 el método es inútil; la salida es el muestreo por cadenas de Markov del [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html).

### Práctica (en la terminal): Normales por aceptación y rechazo con una envolvente doble exponencial

Vas a generar normales con el algoritmo del capítulo, a medir la tasa de aceptación y a comprobar con `scipy.stats.kstest` (la prueba de **Kolmogorov-Smirnov**, que mide la distancia máxima entre la distribución de la muestra y la teórica) que lo aceptado es normal. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Guarda este programa como `normal_rechazo.py` en la carpeta.

```
"""Normales por aceptación y rechazo con una envolvente doble exponencial.

Uso: python normal_rechazo.py   (en la carpeta simulacion; escribe normal_rechazo.png)
"""
import math

import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
n = 100_000                       # intentos
c = math.sqrt(2 * math.e / math.pi)   # cota óptima: sup f/g = 1,3155

def normales_por_rechazo(rng, n, c):
    """Devuelve los valores aceptados y la tasa de aceptación de n intentos con la cota c."""
    # Propuesta Y con densidad g(y) = e^(-|y|)/2: una exponencial de tasa 1 con signo al azar
    y = rng.exponential(1.0, n) * rng.choice([-1.0, 1.0], n)
    u = rng.random(n)
    # Se acepta si U <= f(Y) / (c g(Y)); con c = sqrt(2e/pi) eso es exp(-(|Y|-1)^2 / 2)
    f = np.exp(-y**2 / 2) / math.sqrt(2 * math.pi)
    g = np.exp(-np.abs(y)) / 2
    acepta = u <= f / (c * g)
    return y[acepta], acepta.mean()

x, tasa = normales_por_rechazo(rng, n, c)
error = math.sqrt(tasa * (1 - tasa) / n)
print(f"c = {c:.4f}; tasa de aceptación {tasa:.4f} ± {error:.4f}; 1/c = {1 / c:.4f}")
print(f"{len(x)} valores aceptados: media {x.mean():.4f}, desviación {x.std(ddof=1):.4f}")
ks = stats.kstest(x, "norm")
print(f"Kolmogorov-Smirnov contra N(0, 1): D = {ks.statistic:.4f}, valor p = {ks.pvalue:.3f}")

# Una cota demasiado chica no cubre a f: lo que se entrega ya no es normal
x_mal, tasa_mal = normales_por_rechazo(rng, n, 0.8)
ks_mal = stats.kstest(x_mal, "norm")
print(f"Con c = 0,8: tasa {tasa_mal:.4f} (1/c = {1 / 0.8:.4f}); "
      f"Kolmogorov-Smirnov: D = {ks_mal.statistic:.4f}, valor p = {ks_mal.pvalue:.2e}")

# Gráfico: histograma de los aceptados contra la normal
malla = np.linspace(-4, 4, 400)
fig, eje = plt.subplots(figsize=(7, 4))
eje.hist(x, bins=60, density=True, color="#c9b8f0", edgecolor="#7a4fd1", label="aceptados")
eje.plot(malla, stats.norm.pdf(malla), color="#1b8a5a", lw=2.5, label="normal estándar")
eje.set_title("Normales por aceptación y rechazo (envolvente doble exponencial)")
eje.legend()
fig.tight_layout()
fig.savefig("normal_rechazo.png", dpi=130)
plt.show()
```

2. Ejecútalo:

```
python normal_rechazo.py
```

Debe imprimir (con la semilla 2026): $c=1{,}3155$ y una tasa de aceptación de 0,7610 ± 0,0013 contra $1/c=0{,}7602$; 76 104 valores aceptados con media 0,0032 y desviación 0,9980; y Kolmogorov-Smirnov con $D=0{,}0031$ y valor p de 0,452. Con $c=0{,}8$ la tasa sale 0,9215, no $1/c=1{,}25$ (una probabilidad no pasa de 1) y el valor p es del orden de $10^{-59}$. Abre `normal_rechazo.png`.

Qué observar: la tasa de aceptación coincide con $1/c$ dentro de su error estándar, y la prueba de Kolmogorov-Smirnov no rechaza la normalidad. Con la cota chica pasa lo contrario: el programa corre sin avisar nada y la muestra ya no es normal.

## La normal: Box-Muller, el método polar de Marsaglia y el zigurat

La función de distribución de la normal, $\Phi$, no tiene inversa en fórmula cerrada. Se invierte numéricamente con aproximaciones racionales (R lo hace así por omisión), pero hay métodos más baratos y más claros.

### Box-Muller

**Teorema 4.9** (Box-Muller). Sean $U_1,U_2$ uniformes independientes en $(0,1)$. Con $R=\sqrt{-2\ln U_1}$ y $\Theta=2\pi U_2$, las variables $X=R\cos\Theta$ y $Y=R\sin\Theta$ son normales estándar independientes.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-bm).** La idea: en coordenadas polares, la densidad normal en el plano se parte en un radio y un ángulo independientes.

**El radio.** $P(R>r)=P(-2\ln U_1>r^2)=P(U_1<e^{-r^2/2})=e^{-r^2/2}$, así que $R$ tiene densidad $r\,e^{-r^2/2}$ en $r>0$. **El ángulo.** $\Theta$ es uniforme en $[0,2\pi)$ y, como $U_1$ y $U_2$ son independientes, $R$ y $\Theta$ también: su densidad conjunta es $\frac1{2\pi}\,r\,e^{-r^2/2}$.

**El cambio de variables.** La transformación $(r,\theta)\mapsto(x,y)=(r\cos\theta,\,r\sin\theta)$ es una biyección de $(0,\infty)\times[0,2\pi)$ sobre $\mathbb R^2\setminus\{0\}$, con jacobiano

$$
\left|\det\begin{pmatrix}\cos\theta&-r\sin\theta\\ \sin\theta&r\cos\theta\end{pmatrix}\right|=r\cos^2\theta+r\sin^2\theta=r.\tag{4.3}
$$

La densidad de $(X,Y)$ es la de $(R,\Theta)$ dividida entre el jacobiano:

$$
f_{X,Y}(x,y)=\frac{1}{r}\cdot\frac{1}{2\pi}\,r\,e^{-r^2/2}=\frac{1}{2\pi}e^{-(x^2+y^2)/2}=\varphi(x)\,\varphi(y),
$$

con $r^2=x^2+y^2$: el producto de dos densidades normales estándar. $\blacksquare$

∎

Dos uniformes dan dos normales, sin rechazar nada. Su costo es un logaritmo, una raíz, un seno y un coseno por par.

*Diagrama: **Box-Muller en tres paneles.** 300 puntos uniformes del cuadrado unidad $(U_1,U_2)$; los mismos en el plano radio-ángulo, que es un rectángulo; y la nube normal de dos dimensiones que sale con el coseno y el seno. En naranja, los puntos con $U_1<0{,}05$: radios mayores que 2,45, el anillo exterior donde vive la cola.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-4))

### El método polar de Marsaglia

El polar evita el seno y el coseno con una aceptación y rechazo sobre el círculo.

**Teorema 4.10** (método polar). Sea $(V_1,V_2)$ uniforme en el círculo unidad (se obtiene de un punto uniforme del cuadrado $[-1,1]^2$ aceptando el que cae dentro) y $S=V_1^2+V_2^2$. Entonces $S$ es uniforme en $(0,1)$ y el ángulo de $(V_1,V_2)$ es uniforme en $[0,2\pi)$ e independiente de $S$. Por tanto, con $F=\sqrt{-2\ln S/S}$, las variables $X=F\,V_1$ y $Y=F\,V_2$ son normales estándar independientes.

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-polar).** La densidad de $(V_1,V_2)$ es $1/\pi$ en el círculo. En coordenadas polares $(\rho,\Theta)$ el elemento de área es $\rho\,d\rho\,d\Theta$, así que la densidad conjunta es $\frac1\pi\rho=\frac1{2\pi}\cdot2\rho$ en $(0,1)\times[0,2\pi)$: un producto, y por tanto $\rho$ y $\Theta$ son independientes, $\Theta$ es uniforme y $\rho$ tiene densidad $2\rho$. Entonces $P(S\le s)=P(\rho\le\sqrt s)=s$: $S=\rho^2$ es uniforme. Como $(V_1,V_2)=\sqrt S(\cos\Theta,\sin\Theta)$,

$$
F\,V_1=\sqrt{-2\ln S}\,\cos\Theta,\qquad F\,V_2=\sqrt{-2\ln S}\,\sin\Theta,
$$

que es Box-Muller con $U_1=S$ y $U_2=\Theta/(2\pi)$, dos uniformes independientes: se aplica el [Teorema 4.9](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-bm). $\blacksquare$

∎

El cuadrado tiene área 4 y el círculo $\pi$: se acepta con probabilidad $\pi/4=0{,}7854$, se gastan $4/\pi=1{,}27$ pares propuestos (2,55 uniformes) por cada par de normales, pero solo hay un logaritmo y una raíz.

*Diagrama: **El método polar.** A la izquierda, el cuadrado $[-1,1]^2$ con el círculo unidad: los puntos dentro se aceptan (se acepta $\pi/4$) y los de las esquinas se rechazan. A la derecha, el flujo: $V_i=2U_i-1$, $S=V_1^2+V_2^2$, rechazar si $S\ge1$ y, si no, $F=\sqrt{-2\ln S/S}$ y $X=F\,V_1$, $Y=F\,V_2$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-5))

> **Laboratorio interactivo: El método polar: mira los puntos del disco unitario convertirse en pares de normales**
>
> Haz clic o toca el cuadrado para elegir un punto $(V_1,V_2)$: la lectura calcula $S$, $F$ y el par $(X,Y)$ que le toca, o dice que se rechaza. Todos los aceptados juntos forman la nube normal de la derecha y las coordenadas, el histograma. Cuenta cuántos pares hubo que proponer y compáralo con $4/\pi$; con «Comparar con Box-Muller» mira cuántas uniformes gasta cada método.
>
> Haz clic o toca el cuadrado para elegir un punto (V₁, V₂): si cae en el círculo, la lectura muestra S, el factor F y el par (X, Y) que produce; si cae en una esquina, se rechaza. Los puntos dentro del círculo, todos juntos, dan una nube normal en el panel de la derecha. «Comparar con Box-Muller» agrega la cuenta de uniformes que gastaría ese otro método.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-lab-2

### El zigurat

El zigurat (*ziggurat algorithm*, de Marsaglia y Tsang) es el que usan hoy las bibliotecas: casi siempre acepta tras **una sola comparación** y no evalúa exponenciales. Se trabaja con la mitad derecha de la campana, $\tilde f(x)=e^{-x^2/2}$ para $x\ge0$, y el signo se pone al final con una moneda.

La idea es envolver $\tilde f$ no con una curva sino con una **pila de rectángulos** de **la misma área** $v$, como los pisos de un zigurat. Con $n$ capas hay una base $B$ y $n-1$ rectángulos encima. Se escoge $r>0$ y se define $v=r\,\tilde f(r)+\int_r^\infty\tilde f$. La capa $k$ ($1\le k\le n-1$) es el rectángulo $[0,x_k]\times[\tilde f(x_k),\tilde f(x_{k+1})]$ con $x_1=r>x_2>\dots>x_n=0$, y el área igual a $v$ obliga a

$$
\tilde f(x_{k+1})=\tilde f(x_k)+\frac{v}{x_k}.\tag{4.4}
$$

La base es el rectángulo $[0,x_0]\times[0,\tilde f(r)]$ con $x_0=v/\tilde f(r)$: su parte $x<r$ está bajo la curva y su parte $x>r$ representa la cola. Se busca $r$ por bisección hasta que la última capa llegue justo a la altura $\tilde f(0)=1$. Para $n=256$ sale $r=3{,}6541528854$ y $v=0{,}0049286732$; para $n=128$, $r=3{,}4426198559$ y $v=0{,}0099125630$.

*Diagrama: **El zigurat con 8 capas.** Siete rectángulos y la base bajo la mitad de la campana. En cada capa $k$, la parte hasta el ancho de la siguiente, $x<x_{k+1}$, queda toda bajo la curva (azul-verde): se acepta sin evaluar $f$. La cuña entre $x_{k+1}$ y $x_k$ (naranja) hay que comparar con la curva. Con $n=8$ la capa base tiene $r=2{,}34$ y $v=0{,}176$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-6))

**Definición 4.11** (algoritmo del zigurat). 1. Elegir una capa $k$ uniforme entre $0,\dots,n-1$ y $x=U\,x_k$ (en la base, con $x_0$).
2. Si $x<x_{k+1}$ (en la base, $x<r$): devolver $x$.
3. Si $k=0$: sortear de la cola con $x'=-\ln(U_1)/r$, $y=-\ln U_2$; si $2y\ge x'^2$ devolver $r+x'$, y si no repetir este paso.
4. Si $k\ge1$: sortear $y$ uniforme entre $\tilde f(x_k)$ y $\tilde f(x_{k+1})$; si $y<\tilde f(x)$ devolver $x$; si no, volver al paso 1.

*Diagrama: **El flujo del zigurat.** Capa al azar, $x=U\,x_k$ y una comparación: si $x<x_{k+1}$ se acepta (casi siempre). Si no, la base va a la cola de Marsaglia y las demás capas sortean una altura en la cuña y comparan con $f$; el rechazo vuelve al inicio.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-7))

**Proposición 4.12** (el zigurat es correcto). El algoritmo devuelve valores con densidad proporcional a $\tilde f$ en $x\ge0$.

**Demostración · [Proposición 4.12](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-zig-ok).** Primero la cola: con $t=x'$, la densidad objetivo es proporcional a $e^{-(r+t)^2/2}=e^{-r^2/2}\,e^{-rt}\,e^{-t^2/2}$, y la propuesta $\text{Exp}(r)$ tiene densidad $r\,e^{-rt}$; el cociente es proporcional a $e^{-t^2/2}\le1$. Es aceptación y rechazo con la prueba $U_2'\le e^{-t^2/2}$, o sea $-\ln U_2'\ge t^2/2$, que es $2y\ge t^2$: el paso 3 da $\tilde f$ restringida a $x>r$.

Ahora el resto. Cada capa tiene área $v$, así que escoger $k$ uniforme y luego un punto $(x,y)$ uniforme en la capa es lo mismo que escoger un punto uniforme en la unión de las capas. Una ronda del algoritmo termina con un valor $x\in B$ (para $B\subset[0,r]$) cuando el punto cae en la parte que queda **bajo la curva** de alguna capa: la probabilidad es $\frac1{nv}$ por el área de la región bajo $\tilde f$ sobre $B$ en las capas, que sumando las alturas de todas las capas a $x$ fijo da $\int_B\tilde f$. En efecto, a $x$ fijo las capas $k\ge1$ aportan alturas entre $\tilde f(x_k)$ y $\min(\tilde f(x),\tilde f(x_{k+1}))$ cuando $x<x_k$, la base aporta $\tilde f(r)$ para $x\le r$, y estos tramos dividen $[0,\tilde f(x)]$ sin huecos ni traslapes: la suma es $\tilde f(x)$. Para $B\subset(r,\infty)$, la ronda llega a la cola con probabilidad $\frac1n\cdot\frac{1}{v}\int_r^\infty\tilde f$ (la parte de la base que no está bajo la curva) y la cola reparte con densidad $\tilde f/\int_r^\infty\tilde f$: la probabilidad de terminar en $B$ es de nuevo $\frac1{nv}\int_B\tilde f$. En toda la recta una ronda termina con densidad $\tilde f/(nv)$ y, si no termina, se repite con rondas independientes; normalizando, la salida tiene densidad proporcional a $\tilde f$. $\blacksquare$

∎

La comparación fácil basta en la capa $k$ con probabilidad $x_{k+1}/x_k$, y en la base con probabilidad $r\,\tilde f(r)/v$. Sumando sobre las capas elegidas al azar, la fracción de las rondas que terminan con una sola comparación es $0{,}728$ con $n=8$, $0{,}9724$ con $n=128$ y **$0{,}9851$ con $n=256$**. NumPy usa el zigurat con 256 capas en `Generator.standard_normal`; su generador heredado, `RandomState`, usa una versión de Box-Muller.

> **Laboratorio interactivo: El zigurat: mira los rectángulos apilados bajo la normal y cuántas veces basta una sola comparación para aceptar**
>
> Elige 4, 8, 16, …, 256 capas. Los puntos violeta cayeron en la parte «segura» de un rectángulo y se aceptaron con una comparación; los azules pasaron por la cuña o la cola; los naranjas se rechazaron. La lectura da el porcentaje de rondas con una sola comparación contra su teoría, $r$, $v$ y la distancia de Kolmogorov del resultado a la normal. Sube las capas y mira cómo desaparece la zona naranja.
>
> Las capas tienen la misma área. Un punto violeta cayó en la parte de un rectángulo que queda toda bajo la curva (no hace falta evaluar la densidad); uno azul cayó en la cuña o en la cola y salió aceptado; uno naranja se rechazó y hubo que sortear de nuevo. Sube el número de capas: las cuñas se adelgazan y casi todo se acepta de una vez. Con 256 capas la comparación fácil basta cerca del 98,5 % de las veces.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-lab-4

## Gamma y beta por rechazo y por relaciones entre distribuciones

**Observación 4.13** (El centro de atención). **El centro de atención** es el de siempre y es ficticio: llamadas con tasa $\lambda=12$ por hora, una cada 5 minutos. La espera hasta la tercera llamada es una $\text{Gamma}(3,12)$ (forma 3 y **tasa** 12, como en todo el curso): media 15 minutos y desviación $\sqrt3/12\cdot60=8{,}66$ minutos, lo que ya se calculó en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/03-proceso-de-poisson.html). Aquí se aprende a generarla.

**Forma entera.** Si $k$ es entero, $\text{Gamma}(k,\lambda)$ es la suma de $k$ exponenciales independientes de tasa $\lambda$, y cada una sale por inversión del [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html), $-\ln U/\lambda$. Se suma en una sola operación: $-\frac1\lambda\ln(U_1U_2\cdots U_k)$. Cuesta $k$ uniformes y un solo logaritmo.

**Forma cualquiera.** Para $\alpha$ no entero la suma no existe. El método de Marsaglia y Tsang es un rechazo cuya propuesta sale de una normal.

**Proposición 4.14** (Marsaglia y Tsang). Sea $\alpha\ge1$, $d=\alpha-\tfrac13$ y $b=1/\sqrt{9d}$. Se sortea $X\sim N(0,1)$ y $U\sim U(0,1)$; si $V=(1+bX)^3>0$ y $\ln U<\tfrac{X^2}2+d-dV+d\ln V$, se devuelve $dV$. Entonces $dV\sim\text{Gamma}(\alpha,1)$.

**Demostración · [Proposición 4.14](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-mt).** Si $V=(1+bX)^3$ con $X$ normal, el cambio de variable $x=(v^{1/3}-1)/b$, con $dx/dv=v^{-2/3}/(3b)$, da la densidad de $V$ en $v>0$:

$$
f_V(v)=\frac{1}{\sqrt{2\pi}}\,e^{-x^2/2}\,\frac{v^{-2/3}}{3b}.
$$

La de $dV$ ha de ser proporcional a $\text{Gamma}(\alpha,1)$: la densidad de $V$ deseada es proporcional a $v^{\alpha-1}e^{-dv}=v^{d-2/3}e^{-dv}$. El cociente de lo deseado entre lo propuesto es, salvo constantes,

$$
v^{d-2/3}e^{-dv}\cdot e^{x^2/2}\,v^{2/3}=v^{d}\,e^{-dv}\,e^{x^2/2}.
$$

Normalizado para valer 1 en $x=0$ ($v=1$), $q(x)=\exp\bigl(\tfrac{x^2}2+d-dv+d\ln v\bigr)$: es exactamente el cociente de la prueba. Falta ver que $q\le1$ para todo $x$ con $v>0$, que es la condición de la aceptación y rechazo. Con $t=bx$ y $d=1/(9b^2)$, la condición $\ln q\le0$ equivale a $h(t)=3\ln(1+t)-(1+t)^3+1+\tfrac92t^2\le0$ para $t>-1$. Como $h(0)=0$ y

$$
h'(t)=\frac3{1+t}-3(1+t)^2+9t=-\frac{3t^3}{1+t},
$$

que es positiva en $(-1,0)$ y negativa en $(0,\infty)$, $h$ sube hasta $0$ y baja luego: $h\le0$. Las propuestas con $1+bx\le0$ no dan un $V$ positivo y se rechazan: equivale a $q=0$ ahí. Por la observación que sigue al [Teorema 4.2](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-ar), el $V$ aceptado tiene densidad proporcional a $f_V\,q$, que es proporcional a la gamma: $dV\sim\text{Gamma}(\alpha,1)$. $\blacksquare$

∎

La aceptación es altísima: $0{,}9517$ con $\alpha=1$, $0{,}9889$ con $\alpha=3$ y $0{,}9971$ con $\alpha=10$, y el costo no depende de la forma, a diferencia de la suma. Para $\alpha<1$ se usa $G_\alpha=G_{\alpha+1}\,U^{1/\alpha}$.

**Proposición 4.15** (gamma de forma menor que 1). Si $G\sim\text{Gamma}(\alpha+1,1)$ y $U\sim U(0,1)$ son independientes, $G\,U^{1/\alpha}\sim\text{Gamma}(\alpha,1)$.

**Demostración · [Proposición 4.15](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-gamma-menor).** Para $s>-\alpha$, $E\bigl[U^{s/\alpha}\bigr]=\int_0^1u^{s/\alpha}du=\dfrac{\alpha}{\alpha+s}$ y $E[G^s]=\dfrac{\Gamma(\alpha+1+s)}{\Gamma(\alpha+1)}=\dfrac{(\alpha+s)\Gamma(\alpha+s)}{\alpha\,\Gamma(\alpha)}$. Por independencia, $E\bigl[(GU^{1/\alpha})^s\bigr]=\Gamma(\alpha+s)/\Gamma(\alpha)$, que es $E[Y^s]$ para $Y\sim\text{Gamma}(\alpha,1)$. Los momentos $E(Y^s)$ de una variable positiva, en un intervalo abierto de $s$, determinan su ley (transformada de Mellin). $\blacksquare$

∎

**La beta.** De dos gammas independientes, $G_a/(G_a+G_b)\sim\text{Beta}(a,b)$ (esa relación está en Probabilidad). Para parámetros chicos hay un rechazo directo, el de Jöhnk.

**Proposición 4.16** (método de Jöhnk). Sean $U,V$ uniformes independientes, $X=U^{1/a}$, $Y=V^{1/b}$. Si $X+Y\le1$, se devuelve $X/(X+Y)\sim\text{Beta}(a,b)$. La probabilidad de aceptar es $\dfrac{\Gamma(a+1)\Gamma(b+1)}{\Gamma(a+b+1)}$.

**Demostración · [Proposición 4.16](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-johnk).** $X$ tiene densidad $a\,x^{a-1}$ en $(0,1)$ e $Y$, $b\,y^{b-1}$. Con el cambio $x=zw$, $y=z(1-w)$ (jacobiano $z$), la densidad conjunta de $(Z,W)=(X+Y,\,X/(X+Y))$ es

$$
ab\,(zw)^{a-1}\bigl(z(1-w)\bigr)^{b-1}z=ab\,z^{a+b-1}\,w^{a-1}(1-w)^{b-1}
$$

en $\{0<z\le 1,\ 0<w<1\}$ cuando se exige $X+Y\le1$: un producto de una función de $z$ y una de $w$. Dado $Z\le1$, $W$ es independiente de $Z$ y tiene densidad proporcional a $w^{a-1}(1-w)^{b-1}$: $\text{Beta}(a,b)$. La probabilidad de aceptar es la integral de esa densidad: $ab\,B(a,b)\int_0^1z^{a+b-1}dz=\dfrac{ab\,B(a,b)}{a+b}=\dfrac{\Gamma(a+1)\Gamma(b+1)}{\Gamma(a+b+1)}$. $\blacksquare$

∎

Con $a=b=\tfrac12$ la aceptación es $\pi/4$ (y la salida es la ley del arcoseno); con $a=2$, $b=3$ es $0{,}1$, y con $a=b=5$ es $0{,}004$: solo sirve para parámetros chicos.

Las demás variables de uso común son relaciones entre las ya hechas.

| Variable | Cómo se genera | Costo |
|---|---|---|
| $\text{Exp}(\lambda)$ | $-\ln U/\lambda$ (inversión) | 1 uniforme |
| $\text{Gamma}(k,\lambda)$, $k$ entero | suma de $k$ exponenciales | $k$ uniformes |
| $\text{Gamma}(\alpha,\lambda)$ | Marsaglia y Tsang | casi 1 intento |
| $\chi^2_\nu$ | $\text{Gamma}(\nu/2,\text{ tasa }\tfrac12)$ | el de la gamma |
| $\text{Beta}(a,b)$ | $G_a/(G_a+G_b)$ o Jöhnk | dos gammas |
| $t_\nu$ | $Z/\sqrt{\chi^2_\nu/\nu}$ | una normal y una ji cuadrada |
| lognormal | $e^{\mu+\sigma Z}$ | una normal |

*Diagrama: **El mapa de las relaciones.** De la uniforme salen la exponencial (inversión) y la normal (Box-Muller). La suma de exponenciales es una gamma; dos gammas dan una beta; la suma de cuadrados de normales es una ji cuadrada, que es una gamma; la normal entre la raíz de una ji cuadrada es una $t$, y la $t$ con un grado de libertad, el cociente de dos normales, es la Cauchy.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-8))

> **Laboratorio interactivo: Gamma de dos maneras: compara lado a lado sumar exponenciales y aceptar o rechazar, en tiempo y en histograma**
>
> La espera hasta la $k$-ésima llamada del centro de atención en minutos (una cada 5). Los dos histogramas coinciden con la gamma exacta. «Medir con k de 1 a 60» grafica el tiempo de cada método: el de la suma crece con $k$ y el de Marsaglia y Tsang es casi plano. Los milisegundos son los de tu navegador y cambian de una vez a otra; lo estable es el cruce. Con $k=3$ gana la suma; con $k$ grande, el rechazo.
>
> La espera hasta la k-ésima llamada del centro de atención (12 por hora, una cada 5 minutos) es una gamma de forma k. Se puede generar sumando k exponenciales (k uniformes y un logaritmo del producto) o por aceptación y rechazo con una normal transformada (Marsaglia y Tsang). Los dos dan el mismo histograma. Los tiempos son del navegador de tu equipo y cambian de una medición a otra: lo que importa es la forma, no los milisegundos.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-lab-5

## Variables de colas pesadas: Pareto, t de Student y estables

Una variable tiene **cola pesada** (*heavy tail*) si $P(X>x)$ baja como una potencia de $x$ y no como una exponencial. Generarlas bien es delicado: cualquier envolvente debe tener colas **al menos tan pesadas** como el objetivo, o no hay $c$.

**Pareto.** Con $P(X>x)=(x_m/x)^\alpha$ para $x\ge x_m$, la inversión del [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) da $X=x_m\,U^{-1/\alpha}$. Con $\alpha=2$ y $x_m=1$, $P(X>5)=0{,}04$ (una normal bajaría a $3\times10^{-7}$ en ese punto) y el cuantil de 99,9 % es $31{,}6$. La media existe si $\alpha>1$ y la varianza si $\alpha>2$.

**t de Student.** Se puede generar como $Z/\sqrt{\chi^2_\nu/\nu}$ (tabla de arriba) o por rechazo con una envolvente Cauchy.

**Proposición 4.17** (la t cubierta por la Cauchy). Sea $f_\nu$ la densidad $t_\nu$ con $\nu>1$ y $g$ la Cauchy estándar. Entonces $\sup f_\nu/g=2\pi f_\nu(1)$, que se alcanza en $x=\pm1$.

**Demostración · [Proposición 4.17](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-t-cauchy).** $f_\nu/g$ es proporcional a $(1+x^2)\bigl(1+x^2/\nu\bigr)^{-(\nu+1)/2}$. La derivada logarítmica es $\dfrac{2x}{1+x^2}-\dfrac{(\nu+1)x}{\nu+x^2}$, y se anula en $x=0$ o cuando $2(\nu+x^2)=(\nu+1)(1+x^2)$, esto es, $(\nu-1)(x^2-1)=0$, o sea $x=\pm1$ si $\nu>1$. Cerca de $0$ la derivada vale $x(\nu-1)/\nu>0$ para $x>0$: $x=0$ es mínimo local; y el cociente tiende a $0$ en $\pm\infty$. Entonces el máximo está en $x=\pm1$ y vale $f_\nu(1)/g(1)=2\pi f_\nu(1)$. $\blacksquare$

∎

Los valores: $c=1{,}209$ para $\nu=2$, $1{,}299$ para $\nu=3$ y $1{,}380$ para $\nu=5$, con aceptaciones de 0,827, 0,770 y 0,725.

*Diagrama: **Colas pesadas y envolventes.** A la izquierda, $P(X>x)$ en escala logarítmica en los dos ejes: la normal cae como una parábola y las potencias (Pareto, $t_3$, Cauchy) como rectas. A la derecha, el cociente de $f_{t_3}$ entre dos envolventes: contra la normal crece sin cota (no hay $c$) y contra la Cauchy queda por debajo de $1{,}299$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-9))

**Estables.** Una ley $\alpha$-**estable** (*stable*) se conserva al sumar copias independientes, salvo escala, y es el límite de sumas normalizadas. La simétrica de escala 1 tiene función característica $e^{-|t|^\alpha}$ con $0<\alpha\le2$: $\alpha=2$ es la normal de varianza 2 y $\alpha=1$ la Cauchy. Casi nunca tiene densidad en fórmula cerrada, pero se genera con una fórmula.

**Observación 4.18** (el método de Chambers, Mallows y Stuck). Para $\alpha\ne1$ y $\beta=0$ (simétrica): con $V\sim U(-\tfrac\pi2,\tfrac\pi2)$ y $W\sim\text{Exp}(1)$ independientes,

$$
X=\frac{\sin(\alpha V)}{(\cos V)^{1/\alpha}}\left(\frac{\cos\bigl((1-\alpha)V\bigr)}{W}\right)^{(1-\alpha)/\alpha}
$$

es estable simétrica de escala 1; con $\alpha=1$, $X=\tan V$ (Cauchy). La fórmula se enuncia sin demostrar. Se comprueba con $E\cos(tX)=e^{-|t|^\alpha}$: con $10^5$ simulaciones, $\alpha=1{,}5$ y $t=1$ da $0{,}368$ contra $e^{-1}=0{,}3679$. En SciPy está como `scipy.stats.levy_stable`.

Las colas pesadas rompen la regla $1/\sqrt n$ del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html): con varianza infinita (la $t$ con $\nu\le2$, la Pareto con $\alpha\le2$) el teorema central del límite no vale con la normalización $\sqrt n$: en el borde ($\nu=2$, $\alpha=2$) hay convergencia a la normal, pero con $\sqrt{n\ln n}$, más lenta, y solo con $\nu<2$ o $\alpha<2$ falla del todo (el límite es una ley estable). Sin media (Cauchy) tampoco la ley de los grandes números: el promedio de $n$ Cauchy es otra Cauchy.

## El método del cociente de uniformes

Kinderman y Monahan (1977) generan a partir de una idea geométrica: el cociente de dos coordenadas de un punto uniforme en cierta región del plano tiene la densidad buscada.

**Teorema 4.19** (cociente de uniformes). Sea $h\ge0$ integrable con $0<\int h<\infty$ y $C_h=\{(u,v):\ 0<u\le\sqrt{h(v/u)}\}$. Su área es $\tfrac12\int h$. Si $(U,V)$ es uniforme en $C_h$, entonces $X=V/U$ tiene densidad $h/\!\int h$.

**Demostración · [Teorema 4.19](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-cu).** Con el cambio $(u,v)\mapsto(u,x)$, $x=v/u$, o $v=ux$, el jacobiano es $\left|\partial v/\partial x\right|=u$, y el elemento de área es $du\,dv=u\,du\,dx$. La región se vuelve $\{(u,x):0<u\le\sqrt{h(x)}\}$. Su área es

$$
\int\!\!\int_0^{\sqrt{h(x)}}u\,du\,dx=\int\frac{h(x)}2\,dx=\frac12\int h.
$$

La densidad conjunta de $(U,X)$ es $u\big/\bigl(\tfrac12\int h\bigr)$ en la región, y la marginal de $X$ es

$$
\frac{\int_0^{\sqrt{h(x)}}u\,du}{\tfrac12\int h}=\frac{h(x)/2}{\tfrac12\int h}=\frac{h(x)}{\int h}.\ \blacksquare
$$

∎

La región $C_h$ no se sabe muestrear directamente, pero cabe en un rectángulo, y ahí se aplica aceptación y rechazo.

**Proposición 4.20** (el rectángulo). Si $h$ y $x^2h(x)$ están acotadas, $C_h\subset[0,u^+]\times[v^-,v^+]$ con $u^+=\sup\sqrt{h(x)}$, $v^+=\sup_{x>0}x\sqrt{h(x)}$ y $v^-=\inf_{x<0}x\sqrt{h(x)}$ (y $v^+=0$ o $v^-=0$ si $h=0$ en el lado correspondiente). El algoritmo: sortear $U'\sim U(0,u^+)$, $V'\sim U(v^-,v^+)$ y aceptar si $U'^2\le h(V'/U')$, devolviendo $V'/U'$; se acepta con probabilidad $\dfrac{\tfrac12\int h}{u^+(v^+-v^-)}$.

**Demostración · [Proposición 4.20](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#sim04-cu-rect).** Si $(u,v)\in C_h$ y $x=v/u$: $u\le\sqrt{h(x)}\le u^+$. Para $x>0$, $0<v=ux\le x\sqrt{h(x)}\le v^+$, y para $x<0$, $v^-\le x\sqrt{h(x)}\le ux=v<0$. Un punto uniforme del rectángulo, condicionado a caer en $C_h$, es uniforme en $C_h$, y el teorema da la ley de $V/U$. La probabilidad de caer en $C_h$ es el cociente de áreas. $\blacksquare$

∎

**Ejemplo 4.21** (la normal por cociente de uniformes). Con $h(x)=e^{-x^2/2}$: $u^+=1$ y $x\,e^{-x^2/4}$ tiene su máximo en $x=\sqrt2$, así que $v^+=\sqrt2\,e^{-1/2}=0{,}8578$ y $v^-=-v^+$. El rectángulo mide $1{,}7155$ de área y la región, $\tfrac12\sqrt{2\pi}=1{,}2533$: se acepta $\sqrt{\pi e}/4=0{,}7306$. La prueba $u^2\le e^{-v^2/(2u^2)}$ se simplifica a $(v/u)^2\le-4\ln u$. Con otra uniforme $V'$ para el eje $v$, eso es el generador `random.normalvariate` de Python.

**Ejemplo 4.22** (la Cauchy es un semicírculo). Con $h(x)=1/(1+x^2)$, la desigualdad $u^2\le1/(1+v^2/u^2)$ se reduce a $u^2+v^2\le1$ con $u>0$: la región es un semicírculo. El rectángulo es $[0,1]\times[-1,1]$, de área 2, y se acepta $(\pi/2)/2=\pi/4$. El cociente $v/u$ es la tangente del ángulo de un punto uniforme del semicírculo: una Cauchy, sin calcular ninguna tangente.

*Diagrama: **El cociente de uniformes para la normal.** A la izquierda, la región $\{u\le\sqrt{h(v/u)}\}$, una gota dentro del rectángulo de $u\in[0,1]$ y $v\in[-0{,}858;\,0{,}858]$; los puntos azules caen dentro y se aceptan, los naranjas se rechazan; la recta discontinua es $v/u=\tfrac12$. A la derecha, el histograma de $v/u$ de los aceptados contra la normal estándar.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-diagrama-10))

> **Laboratorio interactivo: Cociente de uniformes: mira la región de aceptación en el plano (u, v) para la densidad elegida y los puntos aceptados convertirse en v/u**
>
> Elige la normal, la exponencial, la Cauchy o la gamma de forma 3. El plano muestra la región (verde), el rectángulo que la encierra y los puntos lanzados. La recta por el origen de pendiente $x=v/u$ corta la región en un trozo de largo $\sqrt{h(x)}$: arrastra el deslizador o haz clic en el plano y mira cómo ese largo sigue la forma de $h$. La lectura compara la aceptación observada con el cociente de áreas.
>
> Las densidades sin normalizar son: normal h = e^−x²/2; exponencial h = e^−x con x ≥ 0; Cauchy h = 1/(1 + x²); gamma de forma 3, h = x²e^−x con x ≥ 0. Se lanzan puntos uniformes en el rectángulo; se acepta el que cae en la región u ≤ √h(v/u) y se devuelve x = v/u. Cada recta por el origen de pendiente x corta la región en un trozo de largo √h(x): por eso la densidad resultante es proporcional a h. Mueve la recta con el deslizador o haz clic en el plano, y cambia de densidad: la región de la Cauchy es un semicírculo, estirado aquí por la escala de los ejes.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/04-aceptacion-y-rechazo.html#04-lab-6

> **En la práctica.** **Dónde vive cada método hoy.** `numpy.random.Generator` usa el zigurat para normales y exponenciales y, según su código fuente, el método de Marsaglia y Tsang para gammas; su generador heredado, `RandomState`, usa una versión de Box-Muller. `random.normalvariate` de Python usa el cociente de uniformes de Kinderman y Monahan, y `random.gauss`, el par de Box-Muller. R genera normales por inversión con una aproximación racional (`rnorm`). En las GPU (*graphics processing units*), `curand_normal` produce normales con Box-Muller, porque no rechaza nada. Las densidades «salvo una constante» de la estadística bayesiana usan aceptación y rechazo cuando hay una buena envolvente, y MCMC (cap. 10) cuando no la hay.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Para generar una $\text{Beta}(2,2)$, de densidad $f(x)=6x(1-x)$, con propuesta uniforme: ¿cuál es la cota óptima $c$, qué porcentaje de propuestas se acepta y cuántas se necesitan en promedio para 1000 valores?

**Pista.** El máximo de $6x(1-x)$ está en $x=1/2$.

**Solución.** $c=f(1/2)/1=3/2$. Se acepta $1/c=2/3$ (66,7 %), y para 1000 valores se necesitan $1000\cdot c=1500$ propuestas en promedio. Es la situación de la figura de los dardos.

**Ejercicio 4.2** ★☆☆. Para la normal por doble exponencial de tasa 1 ($c=1{,}3155$), cada intento gasta tres uniformes (la exponencial, el signo y $U$). ¿Cuántas uniformes se gastan en promedio por normal? Compara con Box-Muller y con el método polar.

**Pista.** Intentos por valor aceptado: $c$.

**Solución.** $3c=3{,}95$ uniformes por normal con el rechazo. Box-Muller gasta 1 por normal (2 por par) y el polar $2\cdot\frac4\pi/2=4/\pi=1{,}27$ por normal. El rechazo con doble exponencial es el que más uniformes gasta; el polar y Box-Muller le ganan, y el zigurat, con una uniforme casi siempre, todavía más.

**Ejercicio 4.3** ★★☆. Demuestra que la varianza del número de intentos de aceptación y rechazo es $c(c-1)$. Con $c=1{,}3155$, ¿cuánto vale la desviación? ¿Y con $c=10$?

**Pista.** $N$ es geométrico con éxito $p=1/c$.

**Solución.** Para una geométrica con éxito $p$, $\operatorname{Var}N=(1-p)/p^2=(1-1/c)\,c^2=c(c-1)$. Con $c=1{,}3155$: $\sqrt{1{,}3155\cdot0{,}3155}=0{,}644$. Con $c=10$: $\sqrt{90}=9{,}49$, casi tan grande como la media: el costo de cada valor fluctúa mucho.

**Ejercicio 4.4** ★★☆. Sea $f(x)\propto e^{-x^2/2}\,(1+\sin^2 3x)$ en $\mathbb R$ (no se conoce su constante). Propón una envolvente normal $g=N(0,1)$ y calcula $\tilde c$ y la probabilidad de aceptar $Z/\tilde c$ con $Z=\int\tilde f$. Justifica por qué no hace falta $Z$ para generar.

**Pista.** $1+\sin^2 3x\le2$, y $Z=\sqrt{2\pi}\,(1+E\sin^23X)$ con $X$ normal.

**Solución.** Con $\tilde f=e^{-x^2/2}(1+\sin^23x)$ y $g=\varphi$ ($g=e^{-x^2/2}/\sqrt{2\pi}$), $\tilde f/g=\sqrt{2\pi}(1+\sin^23x)\le2\sqrt{2\pi}=\tilde c$. La prueba del algoritmo es $U\le\tilde f/(\tilde c g)=(1+\sin^23Y)/2$ y no involucra $Z$ (se acepta con probabilidad $(1+\sin^2 3Y)/2$). $Z=\sqrt{2\pi}\,(1+E\sin^2 3X)$ con $E\sin^23X=\tfrac12(1-E\cos6X)=\tfrac12(1-e^{-18})\approx\tfrac12$, de modo que $Z\approx1{,}5\sqrt{2\pi}$ y la aceptación es $Z/\tilde c\approx1{,}5/2=0{,}75$.

**Ejercicio 4.5** ★★☆. Demuestra el recíproco de Box-Muller: si $X,Y$ son normales estándar independientes, $R^2/2=(X^2+Y^2)/2$ es $\text{Exp}(1)$ y el ángulo de $(X,Y)$ es uniforme e independiente de $R$. ¿Qué dice eso de la suma de dos normales al cuadrado?

**Pista.** Pasa a coordenadas polares: la densidad es $\frac1{2\pi}e^{-r^2/2}\,r\,dr\,d\theta$.

**Solución.** En polares, $f_{X,Y}\,dx\,dy=\frac1{2\pi}e^{-r^2/2}r\,dr\,d\theta$: un producto de una función de $r$ y una constante en $\theta$, así que $R$ y $\Theta$ son independientes, $\Theta$ uniforme. Con $w=r^2/2$, $dw=r\,dr$ y la densidad de $W=R^2/2$ es $e^{-w}$: $\text{Exp}(1)$. Entonces $X^2+Y^2=2W$ es una exponencial de tasa $\tfrac12$, es decir, una $\chi^2_2=\text{Gamma}(1,\tfrac12)$.

**Ejercicio 4.6** ★★☆. Simula con `numpy.random.default_rng(2026)` mil esperas hasta la tercera llamada del centro de atención ($\text{Gamma}(3,12)$ por hora) por suma de tres exponenciales, y verifica con `scipy.stats.kstest` contra la gamma exacta. ¿Qué media y desviación en minutos espera la teoría, y qué valor de $D$ deja el 5 % de falsos rechazos?

**Pista**

`scipy.stats.gamma(3, scale=5)` en minutos; el valor crítico es $1{,}36/\sqrt n$.

**Solución.** Teoría: media 15 min, desviación 8,66 min. Con $n=1000$ el valor crítico del 5 % es $1{,}36/\sqrt{1000}=0{,}043$: un $D$ menor no rechaza. El código es `x = -np.log(rng.random((1000, 3))).sum(axis=1) * 5` y `stats.kstest(x, stats.gamma(3, scale=5).cdf)`. Con otra semilla el valor $p$ cambia, pero no queda sistemáticamente pequeño.

**Ejercicio 4.7** ★★★. En el método de Jöhnk con $a=b=\tfrac12$, demuestra que la probabilidad de aceptar es $\pi/4$ y que la salida es la ley del arcoseno, de densidad $\frac1{\pi\sqrt{x(1-x)}}$. ¿Qué aceptación da con $a=b=5$ y qué conviene hacer?

**Pista.** $\Gamma(3/2)=\sqrt\pi/2$, $\Gamma(2)=1$ y $B(\tfrac12,\tfrac12)=\pi$.

**Solución.** La aceptación es $\Gamma(\tfrac32)^2/\Gamma(2)=\pi/4$. La salida es $\text{Beta}(\tfrac12,\tfrac12)$, de densidad $x^{-1/2}(1-x)^{-1/2}/B(\tfrac12,\tfrac12)=1/(\pi\sqrt{x(1-x)})$. Con $a=b=5$, $\Gamma(6)^2/\Gamma(11)=14\,400/3\,628\,800=0{,}004$: unos 250 intentos por valor. Conviene $G_5/(G_5+G_5')$ con dos gammas de Marsaglia y Tsang.

**Ejercicio 4.8** ★★★. Demuestra que con el cociente de uniformes para $h(x)=1/(1+x^2)$ la región es el semicírculo $u^2+v^2\le1$, $u>0$, y escribe el algoritmo completo. ¿Cuántos pares de uniformes hacen falta por valor, en promedio?

**Pista.** Sustituye $x=v/u$ en $u^2\le h(x)$. El área del semicírculo es $\pi/2$.

**Solución.** $u^2\le1/(1+v^2/u^2)=u^2/(u^2+v^2)$ equivale a $u^2+v^2\le1$ (con $u>0$). Algoritmo: sortear $U'\in(0,1)$, $V'\in(-1,1)$; si $U'^2+V'^2\le1$, devolver $V'/U'$; si no, repetir. La aceptación es $(\pi/2)/2=\pi/4$, así que se necesitan $4/\pi=1{,}27$ pares por valor.

## Con la IA

### Prompt para la IA: Revisa mi demostración del algoritmo

```
Te voy a pasar mi demostración de que aceptación y rechazo devuelve una variable con densidad $f$, la que calcula $P(Y\in B, A)$ y la divide entre $P(A)$. Revisa si usé bien que $U$ es independiente de $Y$ y que $f/(cg)\le1$. Señala el primer paso débil sin darme la demostración completa.
```

### Prompt para la IA: ¿Qué método uso?

```
Quiero generar una variable con esta densidad (te la paso): dime si conviene inversión, aceptación y rechazo, una relación entre distribuciones o el cociente de uniformes, qué envolvente propondrías, cuánto vale la cota $c$ y cuál sería la tasa de aceptación. Pídeme el código en Python y la prueba de Kolmogorov-Smirnov para comprobarlo.
```

## La idea clave

La aceptación y el rechazo genera de una densidad $f$ difícil usando otra, $g$, fácil y con $c\,g\ge f$: se propone $Y\sim g$ y se acepta con probabilidad $f(Y)/(c\,g(Y))$. Lo aceptado tiene exactamente la densidad $f$, cada intento acepta con probabilidad $1/c$, la mejor cota es $c=\sup f/g$ y $f$ puede conocerse solo salvo una constante. Una cota demasiado chica no avisa y entrega $\min(f,cg)$. La normal con una envolvente doble exponencial tiene $c=\sqrt{2e/\pi}=1{,}3155$ y acepta el 76,02 %; Box-Muller, el polar (0,7854) y el zigurat (98,5 % con una sola comparación) son las formas de generarla, y la gamma de Marsaglia y Tsang, la beta de Jöhnk, las colas pesadas y el cociente de uniformes cubren el resto. **Para generar una densidad difícil, se propone con una fácil que la cubre y se acepta en la proporción justa.**

## Pruébate

### Pruébate

- **¿Qué condición debe cumplir la envolvente $c\,g$ y qué pasa si no se cumple en alguna zona?**
  Respuesta: Debe cubrir a $f$ en todas partes; si no, se genera $\min(f,cg)$ normalizada y no $f$, sin ninguna advertencia.
- **Si $c=2$, ¿cuántos intentos hacen falta en promedio y qué fracción se rechaza?**
  Respuesta: Dos intentos por valor aceptado y se rechaza la mitad.
- **¿Por qué se puede usar aceptación y rechazo con una densidad conocida solo salvo una constante?**
  Respuesta: Porque la prueba usa el cociente $\tilde f/(\tilde c\,g)$, en el que la constante no aparece.
- **¿Cuál es la mejor cota $c$ para una $g$ dada?**
  Respuesta: $c=\sup_x f(x)/g(x)$, el cociente máximo de las dos densidades.
- **¿Por qué no sirve una propuesta normal para generar una $t$ de Student?**
  Respuesta: Porque $f_t/\varphi$ crece sin cota en las colas: la normal tiene colas más ligeras y no hay constante $c$ finita.
- **¿Qué ahorra el método polar respecto de Box-Muller y qué cuesta?**
  Respuesta: Evita el seno y el coseno, pero rechaza el $1-\pi/4=21{,}5\ \%$ de los pares propuestos.
- **¿Por qué el zigurat casi siempre acepta con una sola comparación?**
  Respuesta: Porque los rectángulos apilados cubren a la campana casi sin huecos: la parte a la izquierda del ancho de la capa siguiente queda toda bajo la curva.
- **¿Qué muestra el cociente de uniformes?**
  Respuesta: Que el cociente $V/U$ de un punto uniforme en $\{u\le\sqrt{h(v/u)}\}$ tiene densidad proporcional a $h$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo por rechazo adaptativo (*adaptive rejection sampling*) y por qué solo funciona con densidades log-cóncavas?
   Pista: busca «adaptive rejection sampling Gilks Wild log-concave».
2. ¿Qué es una **preselección** (*squeeze*) y cómo acelera el rechazo sin cambiar el resultado?
   Pista: busca «squeeze rejection sampling Marsaglia».
3. ¿Cómo implementa NumPy el zigurat con 256 capas y qué uso hace de los bits del generador?
   Pista: busca «numpy random ziggurat 256 layers legacy_gauss».
4. ¿Cómo invierte R la función $\Phi$ en `rnorm`?
   Pista: busca «Wichura Applied Statistics algorithm 241 qnorm».
5. ¿Qué dice el libro de Devroye sobre el cociente de uniformes generalizado con un parámetro $r$?
   Pista: busca «Devroye Non-Uniform Random Variate Generation ratio of uniforms».
6. ¿Cómo se generan las estables asimétricas ($\beta\ne0$) y por qué $\alpha=1$ es un caso aparte?
   Pista: busca «Chambers Mallows Stuck asymmetric alpha=1».

## Para saber más

### Para saber más

- [Rejection sampling](https://en.wikipedia.org/wiki/Rejection_sampling) · el método general y sus variantes, en inglés
- [Box-Muller transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform) · la transformación y su versión polar, en inglés
- [Marsaglia polar method](https://en.wikipedia.org/wiki/Marsaglia_polar_method) · el método polar con sus costos, en inglés
- [Ziggurat algorithm](https://en.wikipedia.org/wiki/Ziggurat_algorithm) · la construcción de las capas y su historia, en inglés
- [Ratio of uniforms](https://en.wikipedia.org/wiki/Ratio_of_uniforms) · la región de aceptación y ejemplos, en inglés
- [The Ziggurat Method for Generating Random Variables](https://www.jstatsoft.org/article/view/v005i08) · el artículo original de Marsaglia y Tsang, en inglés
- [Non-Uniform Random Variate Generation](https://luc.devroye.org/rnbookindex.html) · el libro de Luc Devroye, gratis en su sitio, en inglés
- [Stable distribution](https://en.wikipedia.org/wiki/Stable_distribution) · las leyes estables y su generación, en inglés
- [La normal de NumPy: Generator.standard_normal](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.standard_normal.html) · la normal de NumPy, en inglés
- [Rendimiento de los generadores de NumPy](https://numpy.org/doc/stable/reference/random/performance.html) · compara el zigurat con Box-Muller, en inglés
- [scipy.stats.kstest](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kstest.html) · la prueba de la práctica, en inglés
- [scipy.stats.levy_stable](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.levy_stable.html) · las leyes estables en SciPy, en inglés
