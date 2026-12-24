# Simulación

> Monte Carlo y simulación estocástica: números pseudoaleatorios, generación de variables, vectores y procesos, simulación de eventos discretos, análisis de resultados, reducción de varianza y métodos de Monte Carlo por cadenas de Markov.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-simulacion/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El azar en la computadora

Qué es simular, por qué funciona Monte Carlo y de dónde sacan las máquinas números que parecen al azar.

### 01. Simulación: generalidades y el método de Monte Carlo

Qué es un modelo de simulación, la idea de Monte Carlo y por qué su error baja como uno sobre la raíz de n.

- Modelos de simulación: estáticos y dinámicos, discretos y continuos, deterministas y estocásticos
- Cuándo simular y cuándo no: el modelo analítico primero
- Monte Carlo: una esperanza estimada con un promedio de copias independientes
- Por qué funciona y cuánto se equivoca: la ley de los grandes números y el teorema central del límite (están en Probabilidades avanzadas)
- El error estándar y la regla 1/√n: cuatro veces más simulaciones para la mitad del error
- Integrar por Monte Carlo y la maldición de la dimensión; las cuadraturas determinísticas están en Análisis numérico
- Aplicaciones: inventarios, colas, problemas económicos y seguros

**Laboratorios**

- Lanza dardos a un cuadrado y mira la estimación de π y su intervalo de confianza cerrarse con más dardos
- Monte Carlo contra la cuadrícula: sube la dimensión de una integral y compara el error de los dos métodos con el mismo número de puntos
- ¿Simular o calcular? Elige un problema (cumpleaños, cola M/M/1 o ruina) y compara la respuesta exacta con la simulada y el tiempo de cada una
- La regla 1/√n: mira el error estándar contra n en escala log-log, predice cuántas simulaciones hacen falta para la mitad del error y compruébalo
- El inventario simulado: mueve el punto de pedido y la cantidad y mira el costo medio estimado con su intervalo

**Prácticas**

- Estima en Python con NumPy la integral de exp(−‖x‖²) en el cubo [0, 1]ᵈ para d = 1, 5 y 20 y reporta la estimación con su error estándar. Qué observar: el error de Monte Carlo casi no cambia con la dimensión.

**La idea clave:** Monte Carlo convierte una esperanza en un promedio, y su error baja como σ/√n sin importar la dimensión.

### 02. Variables pseudoaleatorias y sus pruebas

Generadores congruenciales y modernos, su periodo y estructura, las semillas, y las pruebas que deben pasar.

- Números aleatorios y pseudoaleatorios: un algoritmo determinista que debe parecer azar
- Generadores congruenciales lineales y el teorema de periodo máximo de Hull y Dobell
- La estructura en retículo: el teorema de Marsaglia y el caso RANDU
- Generadores modernos: Mersenne Twister, PCG y Philox; semillas, flujos y reproducibilidad
- Pruebas de uniformidad: chi-cuadrado y Kolmogorov-Smirnov (la teoría de los contrastes está en Inferencia estadística)
- Pruebas de independencia: rachas, pruebas seriales y la prueba espectral
- Métodos de barajado: el método de Bays y Durham

**Laboratorios**

- Un congruencial en el plano: cambia a, c y m y mira los pares consecutivos caer en pocas rectas o llenar el cuadrado
- RANDU en tres dimensiones: gira la nube de tríos consecutivos hasta ver los 15 planos
- Hull y Dobell: elige a, c y m y mira el periodo del congruencial y qué condición del teorema se cumple o falla
- Semillas y flujos: corre el mismo experimento con dos semillas, con la misma y con flujos independientes, y mira qué resultados coinciden
- Pruebas de uniformidad: cambia un buen generador por uno malo y mira el histograma, el estadístico chi-cuadrado y la distancia de Kolmogorov-Smirnov
- Rachas: predice cuántas rachas tiene una sucesión aleatoria de 100 bits, escribe una a mano y compara las dos con la prueba

**Prácticas**

- Programa en Python un congruencial con m = 2³¹ y a = 65539 y aplica a sus tríos consecutivos una prueba chi-cuadrado en una rejilla de 10 × 10 × 10 con `scipy.stats.chisquare`; repítela con `numpy.random.default_rng`. Qué observar: el generador viejo pasa la prueba de una dimensión y falla en tres.

**La idea clave:** Un buen generador no es el que parece aleatorio en una prueba, sino el que no falla las pruebas que miran su estructura.

## Parte 2 · Generar lo que se necesita

De uniformes a cualquier distribución, vector o proceso: los métodos generales y los trucos para cada caso.

### 03. El método de la transformada inversa

Generar cualquier variable a partir de una uniforme invirtiendo su función de distribución, en el caso discreto y en el continuo.

- El teorema de la transformada inversa, demostrado con la función cuantil (la transformada integral de probabilidad está en Probabilidad)
- Variables discretas: Bernoulli, binomial, geométrica y Poisson por búsqueda secuencial
- Búsqueda eficiente: ordenar los valores, tablas guía y el método del alias
- Variables continuas: exponencial, Weibull, Pareto y logística
- Cuando F no se invierte a mano: inversión numérica
- El método de composición para mezclas

**Laboratorios**

- La inversa en la gráfica: arrastra u en el eje vertical y mira bajar el valor x por la función de distribución
- El alias: arma una distribución discreta y mira cómo el método la reparte en columnas de igual altura
- Búsqueda secuencial: genera una Poisson con u y mira la búsqueda recorrer la tabla acumulada; ordena los valores y mira cuántas comparaciones se ahorran
- Weibull, Pareto y logística: elige la distribución, mira la fórmula de su inversa y el histograma de mil valores sobre la densidad
- Inversión numérica: resuelve F(x) = u para una F sin inversa cerrada con bisección y con Newton y mira las iteraciones de cada uno
- Composición: arma una mezcla de dos exponenciales y mira primero la moneda que elige el componente y luego el valor generado

**Prácticas**

- Genera en Python cien mil Poisson(λ = 50) por búsqueda secuencial desde cero y desde la moda, y mide el tiempo y el número de comparaciones de cada una. Qué observar: empezar la búsqueda cerca de la moda ahorra casi todas las comparaciones.

**La idea clave:** Si se sabe invertir la función de distribución, una uniforme basta para generar cualquier variable.

### 04. Aceptación y rechazo, y la generación de la normal

Generar con una distribución fácil que envuelve a la difícil, y los métodos clásicos para la normal, la gamma y la beta.

- El método de aceptación y rechazo, demostrado, y la eficiencia 1/c
- Elegir la envolvente: la cota óptima c
- La normal: Box-Muller, el método polar de Marsaglia y el zigurat
- Gamma y beta por rechazo y por relaciones entre distribuciones
- Variables de colas pesadas: Pareto, t de Student y estables
- El método del cociente de uniformes

**Laboratorios**

- Aceptación y rechazo en vivo: elige la densidad objetivo y la envolvente, lanza puntos y mira los aceptados formar el histograma
- El método polar: mira los puntos del disco unitario convertirse en pares de normales
- La cota c: mueve c y la envolvente y mira la tasa de aceptación frente a 1/c; con un c demasiado pequeño, mira el histograma desviarse
- El zigurat: mira los rectángulos apilados bajo la normal y cuántas veces basta una sola comparación para aceptar
- Gamma de dos maneras: compara lado a lado sumar exponenciales y aceptar o rechazar, en tiempo y en histograma
- Cociente de uniformes: mira la región de aceptación en el plano (u, v) para la densidad elegida y los puntos aceptados convertirse en v/u

**Prácticas**

- Genera en Python normales por rechazo con una envolvente exponencial doble y verifica con `scipy.stats.kstest` que la muestra es normal; mide la tasa de aceptación. Qué observar: la tasa de aceptación coincide con 1/c.

**La idea clave:** Para generar una densidad difícil, se propone con una fácil que la cubre y se acepta en la proporción justa.

### 05. Vectores aleatorios, cópulas y estadísticos de orden

Generar vectores gaussianos, dependencia con cópulas, estadísticos de orden y series temporales simples.

- Vectores gaussianos con la factorización de Cholesky (la factorización está en Álgebra lineal)
- Cópulas: el teorema de Sklar y la separación de marginales y dependencia
- Cópulas gaussiana, t y arquimedianas: generar con cada una
- Estadísticos de orden: generar el máximo, el mínimo o el k-ésimo sin ordenar toda la muestra
- Simulación de series temporales: un AR(1) y el arranque en el estado estacionario (los modelos están en Series de tiempo)

**Laboratorios**

- Mismas marginales, distinta dependencia: cambia la cópula y su parámetro y mira la nube y las colas conjuntas
- Cholesky en el plano: mueve la correlación y mira cómo la matriz triangular deforma una nube redonda en una elipse
- Sklar en tres paneles: genera la cópula, aplica los cuantiles marginales y mira la nube final; cambia una marginal sin tocar la dependencia
- El máximo sin ordenar: genera el máximo de n uniformes como U^(1/n) y compáralo con ordenar n valores, en histograma y en tiempo
- AR(1) con y sin calentamiento: arranca en cero o en la distribución estacionaria y mira las primeras observaciones sesgadas

**Prácticas**

- Genera en Python pares con marginales exponenciales y cópula de Clayton, y compara con una cópula gaussiana de la misma correlación de Kendall la probabilidad de que ambos superen su cuantil 99 %. Qué observar: con la misma correlación, la probabilidad de extremos conjuntos cambia mucho entre cópulas.

**La idea clave:** La dependencia se genera aparte de las marginales: la cópula separa las dos cosas.

### 06. Simulación de procesos estocásticos

Poisson homogéneo y no homogéneo, movimiento browniano y fraccionario, ecuaciones diferenciales estocásticas por Euler y procesos de Lévy.

- Procesos de Poisson homogéneos: por tiempos exponenciales y por uniformes ordenadas
- Procesos de Poisson no homogéneos: el adelgazamiento de Lewis y Shedler
- El movimiento browniano en una rejilla y el puente browniano
- Procesos gaussianos y el browniano fraccionario: Cholesky y el método de la incrustación circulante
- Ecuaciones diferenciales estocásticas: el esquema de Euler-Maruyama y su orden de convergencia (la integral de Itô está en Finanzas cuantitativas)
- Procesos de Lévy: Poisson compuesto más browniano y los saltos

**Laboratorios**

- Adelgazamiento: dibuja la intensidad λ(t), lanza llegadas con la tasa máxima y mira cuáles se conservan
- El exponente de Hurst: mueve H y mira el browniano fraccionario pasar de rugoso y antipersistente a suave y con tendencia
- El puente browniano: fija el punto final y mira las trayectorias pinzadas en los dos extremos, construidas desde el browniano
- Incrustación circulante: sube el número de puntos del browniano fraccionario y compara el tiempo de Cholesky con el de la FFT
- Euler-Maruyama: baja el paso y mira el error fuerte frente a la solución exacta del browniano geométrico en log-log, con pendiente ½
- Saltos de Lévy: mueve la tasa de saltos y la volatilidad y mira el browniano con saltos de Poisson compuesto

**Prácticas**

- Simula en Python una ecuación de Ornstein-Uhlenbeck con Euler-Maruyama para pasos h = 0,1, 0,01 y 0,001 y compara la media y la varianza en t = 1 con las exactas. Qué observar: el error en la media baja proporcional a h, el orden débil 1 del esquema.

**La idea clave:** Un proceso se simula por sus incrementos o por su estructura de covarianza; el paso del tiempo es una fuente más de error.

## Parte 3 · Simular sistemas y medir el error

Simular un sistema que evoluciona con eventos, leer lo que sale con intervalos de confianza honestos y gastar menos simulaciones para el mismo error.

### 07. Simulación por el método de eventos discretos

El reloj, la lista de eventos y las variables de estado, aplicados a colas con uno y dos servidores.

- Variables de tiempo, contadores, estado y la lista de eventos
- Una cola con un servidor: el programa completo, evento por evento
- Dos servidores en serie
- Dos servidores en paralelo
- Validar contra la teoría: la cola M/M/1 y la ley de Little (la teoría de colas está en Investigación de operaciones)
- Otras aplicaciones: inventarios, reparaciones y un modelo de reclamos con reservas
- Herramientas: SimPy en Python y simmer en R

**Laboratorios**

- El centro de atención animado: mueve la tasa de llegadas y el número de cajeros y mira la cola, la lista de eventos y el reloj avanzar
- Serie contra paralelo: arma los dos sistemas con los mismos servidores y compara la espera media
- Traza a mano: predice el siguiente evento y el nuevo estado de la cola antes de pulsar Avanzar, y compruébalo
- Little en vivo: mira L, λ y W medidos en la simulación y la igualdad L = λW cumplirse con cualquier disciplina de la cola
- Reparaciones: mueve el número de técnicos y la tasa de fallas y mira las máquinas paradas a lo largo del tiempo

**Prácticas**

- Programa en Python una cola de un servidor con SimPy, estima la espera media para ρ = 0,5, 0,8 y 0,95 y compárala con la fórmula de M/M/1. Qué observar: con ρ cerca de 1 la estimación tarda mucho más en estabilizarse.

**La idea clave:** En una simulación de eventos discretos el tiempo salta de evento en evento: el sistema solo cambia cuando algo ocurre.

### 08. Técnicas de análisis de resultados

Media, varianza e intervalos de confianza de lo que sale de una simulación, cuántas corridas hacen falta, el bootstrap y la validación del modelo.

- Estimadores puntuales: la media y la varianza muestrales
- Intervalos de confianza y la regla para decidir cuántas corridas hacer
- Simulaciones de horizonte finito y de estado estacionario: el período de calentamiento
- Réplicas independientes y medias por lotes
- Estimación de errores con el bootstrap
- Validar las entradas: bondad de ajuste chi-cuadrado y Kolmogorov-Smirnov sobre datos reales

**Laboratorios**

- El calentamiento: mira la espera media de la cola empezar vacía, subir y estabilizarse, y mueve el punto de corte
- Medias por lotes: cambia el tamaño del lote y mira la autocorrelación entre lotes y el ancho del intervalo
- ¿Cuántas corridas? Fija el ancho del intervalo que quieres y mira la regla secuencial agregar corridas hasta cumplirlo
- El bootstrap: remuestrea con semilla una muestra de esperas y mira el histograma de las medias bootstrap y el intervalo de percentiles
- Ajusta la entrada: propón una exponencial o una lognormal para datos de tiempos entre llegadas y mira el estadístico KS y la gráfica de cuantiles

**Prácticas**

- Calcula en Python un intervalo de confianza para la espera media con 30 réplicas y otro con medias por lotes de una sola corrida larga; luego estima el error de la mediana con `scipy.stats.bootstrap`. Qué observar: el intervalo ingenuo con observaciones correlacionadas sale demasiado angosto.

**La idea clave:** Los resultados de una simulación son datos con error: sin intervalo de confianza, un número simulado no dice nada.

### 09. Métodos de reducción de varianza

Variables antitéticas, de control, condicionamiento, estratificación y muestreo por importancia: el mismo error con menos simulaciones.

- Variables antitéticas: reducen la varianza cuando la función es monótona, demostrado
- Variables de control y el coeficiente óptimo
- Reducción de varianza por condicionamiento: la varianza total trabaja a favor
- Muestreo estratificado y la asignación óptima
- Muestreo por importancia: cambiar la medida para ver los eventos raros
- Números aleatorios comunes para comparar dos sistemas
- Cuasi-Monte Carlo aleatorizado: secuencias de Sobol y Halton (tema opcional)

**Laboratorios**

- Cuatro estimadores de la misma probabilidad de ruina: compara el error de cada técnica con el mismo número de simulaciones
- Muestreo por importancia: mueve la media de la densidad de propuesta y mira la varianza del estimador de una cola lejana bajar y volver a subir
- Antitéticas: empareja u con 1 − u y mira la varianza bajar con una función monótona y subir con una que no lo es
- El coeficiente óptimo: mueve c en la variable de control y mira la varianza del estimador trazar una parábola con su mínimo en c*
- Estratificado: divide [0, 1] en estratos, mueve la asignación de muestras y compara la proporcional con la óptima
- Números aleatorios comunes: compara dos políticas con las mismas y con distintas semillas y mira el ancho del intervalo de la diferencia

**Prácticas**

- Estima en Python P(Z > 5) para Z normal con Monte Carlo directo y con muestreo por importancia desplazando la media a 5, y compara con `scipy.stats.norm.sf`. Qué observar: el método directo casi nunca ve el evento y el otro da cifras correctas con mil simulaciones.

**La idea clave:** Reducir varianza es usar lo que se sabe del problema: cada técnica cambia el estimador, no el número de simulaciones.

## Parte 4 · Monte Carlo por cadenas de Markov

Cuando no se puede generar directamente de una distribución, se construye una cadena de Markov que la tenga como equilibrio.

### 10. MCMC: el algoritmo de Metropolis-Hastings

Construir una cadena con la distribución deseada como estacionaria, elegir la propuesta y diagnosticar la convergencia.

- El problema: distribuciones conocidas salvo una constante, como las a posteriori
- Repaso: distribución estacionaria y balance detallado (están en Procesos estocásticos)
- El algoritmo de Hastings-Metropolis y la demostración de que deja invariante a π
- Propuestas de paseo aleatorio e independientes, y la tasa de aceptación
- Calentamiento, autocorrelación y tamaño efectivo de muestra
- Diagnósticos: trazas, varias cadenas y el R̂ de Gelman-Rubin
- Una distribución a posteriori de ejemplo; la estadística bayesiana a fondo está en Estadística bayesiana

**Laboratorios**

- Metropolis en el plano: mueve el tamaño de la propuesta y mira la cadena quedarse quieta, explorar bien o rechazar casi todo
- Dos montañas: muestrea una densidad bimodal y mira cuánto tarda la cadena en cruzar de una moda a la otra
- Un paso de Hastings: elige dos estados, la propuesta y π, y mira la probabilidad de aceptación igualar los flujos de ida y de vuelta
- Autocorrelación y tamaño efectivo: mueve la escala de la propuesta y mira la función de autocorrelación y el tamaño efectivo de muestra
- Gelman-Rubin: lanza cuatro cadenas desde puntos dispersos y mira el R̂ bajar a 1 a medida que se mezclan

**Prácticas**

- Programa en Python un Metropolis de paseo aleatorio para la a posteriori de una regresión logística con dos parámetros y estima el tamaño efectivo de muestra con ArviZ. Qué observar: la escala de la propuesta que da una aceptación de entre 25 % y 45 % maximiza la muestra efectiva.

**La idea clave:** Para muestrear de π basta una cadena de Markov con balance detallado respecto de π: la constante de normalización se cancela.

### 11. El muestreador de Gibbs, el recocido simulado y otros métodos

Muestrear coordenada por coordenada, optimizar con temperatura y los algoritmos de remuestreo y de EM estocástico.

- El muestreador de Gibbs: las condicionales completas
- Gibbs como caso de Metropolis-Hastings con aceptación 1
- Gibbs frente a Metropolis-Hastings: cuándo conviene cada uno
- Recocido simulado: MCMC con temperatura para optimizar (como heurística está en Investigación de operaciones)
- El algoritmo de muestreo y remuestreo por importancia (SIR)
- Temas opcionales: EM y EM estocástico, y la optimización estocástica de Robbins-Monro

**Laboratorios**

- Gibbs en zigzag: muestrea una normal bivariada correlacionada y mira los pasos horizontales y verticales; sube ρ y mira cómo se atasca
- El viajero y el recocido: mueve la temperatura inicial y el enfriamiento y mira la ruta mejorar o quedarse en un óptimo local
- Gibbs es Metropolis: mira cada paso de Gibbs como una propuesta desde la condicional completa y su probabilidad de aceptación, siempre 1
- SIR: genera desde una propuesta, mira los pesos de importancia como tamaños de punto y el remuestreo quedarse con los más pesados
- Robbins-Monro: mueve la ganancia aₙ y mira la iteración encontrar la raíz de una función observada con ruido, o no converger

**Prácticas**

- Programa en Python un Gibbs para la media y la varianza de una normal con a prioris conjugadas y compara las marginales con las exactas. Qué observar: con correlación alta entre parámetros, la cadena avanza a pasos cortos y el tamaño efectivo cae.

**La idea clave:** Una distribución difícil en muchas dimensiones se muestrea por partes: cada coordenada desde su condicional completa.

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

---

# Simulación por el método de eventos discretos

*Un centro de atención recibe una llamada cada 5 minutos y cada agente tarda 4 minutos en atenderla. ¿Cuánto espera en promedio una llamada si hay un agente? ¿Y si hay dos, uno detrás del otro, o los dos a la par? Para un solo agente la fórmula existe (16 minutos de espera), y por eso sirve de prueba: si una simulación del centro no la reproduce, el programa tiene un error. Este capítulo enseña a escribir esa simulación: un reloj que salta de evento en evento, una lista de lo que va a pasar y un estado que solo cambia cuando algo ocurre. Con ella se arman los dos cajeros en serie y en paralelo, se verifica el programa contra M/M/1 y M/M/2, se demuestra la ley de Little con un área, y la misma estructura sirve para un taller de reparaciones y para las reservas de una aseguradora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) convirtió uniformes en exponenciales por inversión, $X=-\ln(1-U)/\lambda$, y el [cap. 6](https://aaramirez.github.io/mate-simulacion/06-simular-procesos.html) simuló un proceso de Poisson. Aquí esas piezas se ensamblan en un sistema que **evoluciona en el tiempo**: llegan clientes, esperan, los atienden y se van. Se usan la exponencial y la cola como cadena de nacimiento y muerte (*birth-death chain*) de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/09-markov-en-tiempo-continuo.html). Las fórmulas de la M/M/1 se enuncian y sirven para **validar**: su teoría completa es de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html). Lo que sostiene la simulación sí se demuestra aquí: el bucle de eventos, la recursión de Lindley, la ley de Little y, en los ejercicios, la M/M/2. Los tiempos van en minutos; las tasas, por minuto en los programas y por hora en el texto.

**Observación 7.1** (El centro de atención). **El centro de atención** del curso (ficticio, como todo lo que sigue) recibe llamadas de Poisson con $\lambda=12$ por hora, una cada 5 minutos en promedio, y cada agente (en el texto, *cajero*) atiende en un tiempo exponencial de media 4 minutos, es decir $\mu=15$ por hora. Hay tres variantes: un cajero; dos cajeros **en serie** (cada llamada pasa por los dos) y dos **en paralelo** con una fila común.

## Variables de tiempo, contadores, estado y la lista de eventos

> **Imagínalo así.** Un médico con la agenda del día no mira el reloj cada minuto: ve que la próxima cita es a las 10:20, **salta** a esa hora, atiende y vuelve a mirar. Simular por eventos discretos es llevar esa agenda.

Un modelo **dinámico** (cap. 1) es de **eventos discretos** (*discrete-event*) cuando su estado cambia solo en instantes aislados, los eventos, y es constante entre ellos. La cola del centro lo es: $n(t)$, el número de llamadas en el sistema, es una escalera que sube con una llegada y baja con una salida. Hay dos maneras de avanzar el tiempo. Con **incrementos fijos** (*fixed-increment*) el reloj avanza $\Delta t$ y en cada paso se pregunta qué ocurrió: si $\Delta t$ es grande se pierde el orden de los eventos y si es chico casi todos los pasos son en vano. Con **avance al próximo evento** (*next-event*) el reloj salta a la hora del evento más cercano, que es la manera de este capítulo.

**Definición 7.2** (las piezas de una simulación de eventos). Una simulación de eventos discretos tiene cinco piezas:

- el **reloj de simulación** (*simulation clock*) $t$, la variable de tiempo, que solo salta de hora de evento en hora de evento;
- las **variables de estado** (*state variables*) que describen el sistema ahora: en la cola, $n$ (llamadas en el sistema) y qué cajeros están ocupados;
- la **lista de eventos** (*future event list*), los eventos ya agendados con su hora, ordenada por hora: una llegada y una salida por cada cajero ocupado;
- las **rutinas de evento** (*event routines*), una por tipo de evento: cambian el estado y agendan eventos nuevos;
- los **contadores estadísticos** (*statistical counters*) que acumulan lo que se quiere medir: el área bajo $n(t)$, la suma de tiempos en el sistema, el número de llamadas atendidas.

*Diagrama: **Las piezas del centro de atención.** El reloj marca 12,4 minutos; el estado es $n=3$ (una llamada en el cajero y dos en la cola); la lista tiene la próxima llegada a las 14,1 y la próxima salida a las 15,2, en ese orden de hora; los contadores acumulan lo que se medirá. Todo el trabajo es mantener estas cuatro cajas coherentes entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-1))

El **bucle de eventos** (*event loop*) es siempre el mismo, para cualquier sistema: sacar de la lista el evento de menor hora, acumular lo que haya que medir durante el tramo que acaba de pasar, saltar el reloj a esa hora y ejecutar la rutina del evento. Lo único que cambia de un sistema a otro son las rutinas.

*Diagrama: **El bucle de eventos discretos.** Inicio con el reloj en cero y la primera llegada agendada. Mientras no se cumpla la condición de parada: (1) sacar el evento de menor hora, (2) acumular el área $n\cdot(\text{hora}-\text{reloj})$, (3) mover el reloj, y según el tipo ejecutar la rutina de llegada o la de salida; después volver a mirar la lista. Al parar, el informe sale de los contadores.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-2))

En el paso 2, $n$ **no cambia** entre dos eventos, así que $\int n\,dt$ se acumula como una suma de rectángulos «alto por ancho»: se mide $L$ sin muestrear $n(t)$ en una rejilla.

> **Laboratorio interactivo: El centro de atención animado: mueve la tasa de llegadas y el número de cajeros y mira la cola, la lista de eventos y el reloj avanzar**
>
> Pulsa «Avanzar un evento» varias veces y sigue la tabla: la primera fila siempre es la que se ejecuta, y su hora es el nuevo reloj. Fíjate en que el reloj da saltos desiguales y en que la lista nunca tiene más de una llegada. Luego sube $\lambda$ hasta 14 con un cajero (la cola se alarga) y pasa a dos cajeros (se acorta); con $\lambda=15$ o más y un cajero, $\rho\ge1$ y la cola no se estabiliza. «Correr 20 000 llamadas» compara lo medido con la teoría de largo plazo.
>
> El tiempo no corre: salta de evento en evento. La tabla es la lista de eventos pendientes, ordenada por hora; cada paso saca la primera fila, mueve el reloj hasta ella, cambia el estado y agenda eventos nuevos. Cada cajero atiende con μ = 15 por hora (4 minutos en promedio); las horas son del modelo, no de tu reloj.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-1

## Una cola con un servidor: el programa completo, evento por evento

Un cajero, cola ordenada por llegada (**FIFO**, *first in, first out*), llegadas de Poisson de tasa $\lambda$ y servicios exponenciales de tasa $\mu$. Es la cola **M/M/1** en la notación de Kendall: llegadas de Markov (Poisson), servicio de Markov (exponencial), un servidor. El estado es $n$ y la fila de quienes esperan; hay dos eventos, **llegada** y **salida**, y sus rutinas están en la figura siguiente.

*Diagrama: **Las dos rutinas de evento.** Llegada: sumar uno a $n$, agendar la próxima llegada (reloj más una exponencial de tasa $\lambda$) y, si el cajero está libre, empezar el servicio y agendar la salida (reloj más una exponencial de tasa $\mu$); si no, la llamada entra a la cola. Salida: restar uno a $n$, contar la llamada, y si hay cola, pasa la primera al cajero y se agenda su salida; si no, el cajero queda libre.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-3))

El programa completo, con la lista de eventos como un **montículo** (*heap*, `heapq`: estructura que entrega siempre el menor elemento), que entrega siempre el de menor hora, y los exponenciales por inversión de la forma `rng.exponential(1 / tasa)`. Se detiene tras 100 000 llamadas atendidas. Cada línea con comentario es una de las piezas de la definición.

```
import heapq
import numpy as np

lam, mu = 12 / 60, 15 / 60            # por minuto: una llamada cada 5 min, atención de 4 min en promedio
rng = np.random.default_rng(2026)

reloj = 0.0                           # variable de tiempo
n = 0                                 # estado: llamadas en el sistema (la que se atiende y las que esperan)
espera = []                           # horas de llegada de las que esperan, en orden
lista = [(rng.exponential(1 / lam), "llegada")]   # lista de eventos: (hora, tipo)
area_n = 0.0                          # contador: integral de n(t) dt
sumas_W, atendidas = 0.0, 0           # contadores para W
sumas_Wq, empezadas = 0.0, 0          # contadores para Wq: lo que se espera antes de pasar al cajero
llegada_de = {}                       # hora de llegada de cada llamada que sigue en el sistema
siguiente_id, en_servicio = 0, None

while atendidas < 100_000:
    hora, tipo = heapq.heappop(lista)         # 1. el evento más próximo
    area_n += n * (hora - reloj)              # 2. entre eventos el estado no cambia: se acumula el área
    reloj = hora                              # 3. el reloj salta al evento
    if tipo == "llegada":                     # 4. la rutina del evento cambia el estado y agenda otros
        siguiente_id += 1
        llegada_de[siguiente_id] = reloj
        heapq.heappush(lista, (reloj + rng.exponential(1 / lam), "llegada"))
        n += 1
        if n == 1:                            # el cajero estaba libre: empieza a atender
            en_servicio = siguiente_id
            empezadas += 1                    # esperó 0
            heapq.heappush(lista, (reloj + rng.exponential(1 / mu), "salida"))
        else:
            espera.append(siguiente_id)
    else:
        n -= 1
        atendidas += 1
        sumas_W += reloj - llegada_de.pop(en_servicio)
        if espera:                            # hay alguien esperando: pasa al cajero
            en_servicio = espera.pop(0)
            sumas_Wq += reloj - llegada_de[en_servicio]   # espera en la fila de la que pasa al cajero
            empezadas += 1
            heapq.heappush(lista, (reloj + rng.exponential(1 / mu), "salida"))

print(f"W  = {sumas_W / atendidas:.2f} min   (teoría 20)")
print(f"Wq = {sumas_Wq / empezadas:.2f} min   (teoría 16)")
print(f"L  = {area_n / reloj:.3f}        (teoría 4)")
print(f"lambda W = {atendidas / reloj * sumas_W / atendidas:.3f}")
```

Con la semilla 2026 el programa imprime:

```
W  = 20.00 min   (teoría 20)
Wq = 16.03 min   (teoría 16)
L  = 4.009        (teoría 4)
lambda W = 4.009
```

La simulación reproduce las cifras de M/M/1 para $\rho=0{,}8$: $W=20$ minutos en el sistema, $W_q=16$ de espera en la fila (medida directamente, desde que llega la llamada hasta que pasa al cajero, no restando $1/\mu$ a $W$) y $L=4$ llamadas en el sistema. Esa coincidencia no prueba que el programa sea correcto, pero una discrepancia sí prueba que no lo es: es la prueba de humo de toda simulación de colas.

*Diagrama: **Una corrida, evento por evento (semilla 2026).** Arriba, la escalera $n(t)$ con las horas de los primeros ocho eventos (círculos naranja, llegadas; verdes, salidas). Abajo, la tabla del programa: reloj, evento, estado después del evento y lista de pendientes. Cada fila nace de la anterior: se saca el menor de la lista y se agenda lo que corresponda.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-4))

> **Laboratorio interactivo: Traza a mano: predice el siguiente evento y el nuevo estado de la cola antes de pulsar Avanzar, y compruébalo**
>
> Elige el evento que ocurre primero según la lista, cuántas llamadas habrá en el sistema después y cuántos cajeros quedarán ocupados; luego «Comprobar» ejecuta el evento y explica.
>
> Mira la hora de cada evento pendiente, decide cuál ocurre primero y qué le hace al estado una llegada (sube n; si hay un cajero libre, lo ocupa) o una salida (baja n; si alguien espera, entra al cajero). Las horas son décimas de minuto para que puedas sumar a mano. Apuesta las tres respuestas **antes** de comprobar.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-3

Que el programa sea el modelo se demuestra con **invariantes** (*invariants*): afirmaciones que valen después de cada evento.

**Proposición 7.3** (el bucle de eventos es correcto). Sean $0=\tau_0<\tau_1<\tau_2<\cdots$ las horas, en orden, de los eventos del modelo M/M/1 (llegadas con tiempos entre ellas exponenciales de tasa $\lambda$ y servicios exponenciales de tasa $\mu$, todos independientes, un cajero, FIFO). Tras procesar el evento $k$, el programa cumple:

(I1) el reloj vale $\tau_k$ (y por tanto nunca retrocede); (I2) $n=n(\tau_k)$, y la fila contiene, en orden de llegada, las llamadas presentes que no están en el cajero; (I3) la lista contiene exactamente una llegada y, si $n\ge1$, una salida, las dos con hora mayor que el reloj; (I4) el área acumulada es $\int_0^{\tau_k}n(s)\,ds$.

Además, todos los números aleatorios usados son exponenciales independientes, una por cada tiempo entre llegadas y una por cada servicio: el programa genera trayectorias con la ley del modelo.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#sim07-bucle).** Por inducción sobre $k$. *Base* ($k=0$): reloj 0, $n=0$, fila vacía y la lista tiene solo la primera llegada, a una hora $\text{Exp}(\lambda)>0$; el área es 0.

*Paso.* Supón (I1) a (I4) tras el evento $k$. En el modelo, lo único que puede ocurrir después de $\tau_k$ es la próxima llegada o la salida de la llamada en servicio, y por (I3) esas dos horas son las que hay en la lista: $\tau_{k+1}$ es el menor de la lista, el que el programa saca, y (I1) vale. Entre $\tau_k$ y $\tau_{k+1}$ el estado es $n$ por (I2), así que $\int_{\tau_k}^{\tau_{k+1}}n=n\,(\tau_{k+1}-\tau_k)$, lo que el programa suma antes de mover el reloj: vale (I4).

Si el evento es una **llegada**, el modelo sube $n$ en uno; el programa también. La llegada siguiente se agenda a reloj más un $\text{Exp}(\lambda)$ independiente del pasado, como en el modelo, y queda una sola en la lista. Si $n$ era 0, la llamada empieza su servicio con salida a reloj más $\text{Exp}(\mu)$; si no, entra al final de la fila (FIFO). Si el evento es una **salida**, $n$ baja en uno; si la fila no está vacía, el primero pasa al cajero y se agenda su salida a reloj más $\text{Exp}(\mu)$, y si está vacía, el cajero queda libre y no hay salida pendiente. En cada caso valen (I2) y (I3), y las horas agendadas son estrictamente mayores que el reloj porque una exponencial es positiva casi seguramente (los empates tienen probabilidad cero; con otras distribuciones se desempata por orden de agenda). $\blacksquare$

∎

Una verificación independiente es posible porque, para un solo cajero FIFO, la espera en la fila de la llamada $k+1$ satisface una recursión que no necesita ni reloj ni lista.

**Proposición 7.4** (la recursión de Lindley). Sean $A_k$ el tiempo entre las llegadas $k-1$ y $k$, $S_k$ el servicio de la llamada $k$ y $W_q^{(k)}$ su espera en la fila, con $W_q^{(1)}=0$. Entonces

$$
W_q^{(k+1)}=\max\bigl(0,\;W_q^{(k)}+S_k-A_{k+1}\bigr).\tag{7.1}
$$

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#sim07-lindley).** La llamada $k$ llega en $a_k$, empieza su servicio en $a_k+W_q^{(k)}$ y sale en $a_k+W_q^{(k)}+S_k$. La llamada $k+1$ llega en $a_{k+1}=a_k+A_{k+1}$. Si llega antes de la salida de la $k$, es decir si $W_q^{(k)}+S_k>A_{k+1}$, espera hasta esa salida: $W_q^{(k+1)}=W_q^{(k)}+S_k-A_{k+1}$. Si llega después, el cajero está libre y no espera: $W_q^{(k+1)}=0$. Las dos cosas juntas son el máximo. $\blacksquare$

∎

Con la semilla 2026 y 200 000 llamadas, la simulación por eventos da $W_q=16{,}14$ minutos y la recursión, $16{,}29$, contra $16$ exactos; la diferencia es el azar de cada corrida, que se mide con rigor en el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html). Dos programas tan distintos que coinciden dan confianza en ambos. La recursión no sirve para dos cajeros ni para otras **disciplinas de la cola** (*queue discipline*: el orden en que se atiende, como LIFO, *last in, first out*, el último en llegar atiende primero, o SJF, *shortest job first*, el servicio más corto primero); el método de eventos sí.

## Dos servidores en serie

En **serie** (*tandem*), cada llamada pasa por el cajero 1 y, al salir de él, entra a la fila del cajero 2; luego se va. Cada cajero tiene su fila FIFO. El estado es $(n_1,n_2)$, los dos eventos de salida son distintos (**salida de la etapa 1** y **salida de la etapa 2**), y una salida de la etapa 1 **es** una llegada a la etapa 2: en el programa se puede tratar en la misma rutina, sin agendar nada, porque ocurre en el mismo instante. La lista pasa a tener, a lo más, una llegada y una salida por etapa.

```
# la rutina de salida de la etapa k se parece a la de antes, con un paso más
if etapa == 1:
    entra_a_etapa(2, reloj, llamada)      # la salida de 1 es una llegada a 2
else:
    registrar_salida(llamada, reloj)      # la llamada deja el sistema
# en ambas, si había cola en la etapa k, pasa la primera al cajero y se agenda su salida
```

Para $\lambda=12$ y $\mu=15$ en cada etapa, la teoría da una respuesta simple. Las salidas de una M/M/1 estable son un proceso de Poisson de la misma tasa $\lambda$ que las llegadas (**teorema de Burke**, *Burke's theorem*, que se enuncia sin demostrar), de modo que la segunda etapa ve llegadas de Poisson de tasa 12 y es otra M/M/1; en estado estacionario, además, los dos números de llamadas son independientes. El tiempo en el sistema de cada etapa es $1/(\mu-\lambda)=20$ minutos, y el total es la suma:

$$
W_{\text{serie}}=\frac1{\mu-\lambda}+\frac1{\mu-\lambda}=20+20=40\ \text{min}.\tag{7.2}
$$

La simulación con 100 000 llamadas da $40{,}13$ minutos. Con un solo cajero la llamada espera 20 minutos; con un segundo detrás, que no ayuda a nadie, 40: una etapa más suma su propia fila. Cuando $\lambda$ se acerca a 15, la serie se desborda antes, porque **cada** etapa tiene que ser estable.

## Dos servidores en paralelo

Con dos cajeros en **paralelo** hay dos maneras de organizar la espera, y la diferencia es el tema de esta sección.

*Diagrama: **Tres arreglos con los mismos dos cajeros ($\lambda=12$, $\mu=15$ en cada uno).** En serie, $W=40$ minutos. En paralelo con una **cola común**, $W=4{,}76$. En paralelo con **una fila por cajero**, repartiendo con una moneda, $W=6{,}67$. Debajo de cada valor exacto, el simulado con semilla 2026.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-5))

**Cola común.** Una sola fila; quien llega toma el primer cajero libre. El estado sigue siendo $n$, y ahora hay hasta dos salidas en la lista, una por cajero ocupado; la rutina de llegada busca un cajero libre y la de salida, al liberarse uno, toma al primero de la fila. Es la cola **M/M/2**, un proceso de nacimiento y muerte con tasa de llegada $\lambda$ y de salida $\min(n,2)\mu$. Con $a=\lambda/\mu=0{,}8$ y $\rho=a/2=0{,}4$, su estacionaria es $\pi_n=\pi_0\,a^n/n!$ para $n\le2$ y $\pi_n=\pi_0\,(a^2/2)\,\rho^{\,n-2}$ para $n\ge2$, con

$$
\begin{aligned}
\pi_0&=\Bigl[1+a+\frac{a^2}{2(1-\rho)}\Bigr]^{-1}=0{,}4286,\\
L_q&=\sum_{n\ge3}(n-2)\pi_n=\pi_0\,\frac{a^2}{2}\,\frac{\rho}{(1-\rho)^2}=0{,}1524.
\end{aligned}\tag{7.3}
$$

La probabilidad de tener que esperar es $P(n\ge2)=1-\pi_0-\pi_1=0{,}2286$; la espera, $W_q=L_q/\lambda=0{,}7619$ minutos (la **ley de Little**, *Little's law*, de la sección siguiente); el tiempo en el sistema, $W=W_q+1/\mu=4{,}7619$ minutos, y $L=L_q+a=0{,}9524$. La simulación de 200 000 llamadas, descartadas las primeras 5 000 (la cola empieza vacía) y promediadas las 195 000 restantes, da $W_q=0{,}77$, $W=4{,}77$ y probabilidad de esperar $0{,}232$.

**Dos filas.** Cada llamada elige un cajero con una moneda y se queda en esa fila. Por la descomposición de un proceso de Poisson (cap. 3 de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/03-proceso-de-poisson.html)) cada cajero recibe llegadas de Poisson de tasa $\lambda/2=6$ por hora y es una M/M/1 con $\rho=0{,}4$: $W=1/(15-6)$ horas $=6{,}67$ minutos y $W_q=2{,}67$. La simulación da $W_q=2{,}67$ y $W=6{,}67$.

Con los mismos cajeros y las mismas llegadas, la cola común espera $0{,}76$ minutos y las dos filas $2{,}67$: **unas 3,5 veces más**. La razón es que con dos filas un cajero puede quedar libre mientras en la otra hay alguien esperando; con la fila común no ocurre nunca. Es la *agrupación de colas* (*pooling*). Y **un cajero el doble de rápido** ($\mu=30$) da $W=1/(30-12)$ horas $=3{,}33$ minutos, mejor que los $4{,}76$ de dos lentos con cola común.

> **Laboratorio interactivo: Serie contra paralelo: arma los dos sistemas con los mismos servidores y compara la espera media**
>
> El laboratorio simula 16 réplicas de cada arreglo y muestra la media con su intervalo de confianza del 95 %, el valor exacto y, abajo, $n(t)$ de los tres con las mismas llegadas. Parte de $\lambda=12$ y sube a 14: la serie se dispara. Sube a 16: la serie ya es inestable y los dos paralelos todavía no.
>
> Los tres arreglos usan dos cajeros con μ = 15 por hora cada uno y las mismas llegadas de Poisson. En serie, cada llamada pasa por los dos cajeros; en paralelo con cola común, quien llega toma el primer cajero libre; en paralelo con dos colas, quien llega elige un cajero con una moneda y se queda en su fila. Cada barra promedia 16 réplicas de 4 000 llamadas que empiezan vacías (por eso queda un poco por debajo de lo exacto cuando ρ es grande). Sube λ por encima de 15: la serie se desborda y los paralelos todavía aguantan.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-2

## Validar contra la teoría: la cola M/M/1 y la ley de Little

**Validar** (*validate*) un modelo tiene dos sentidos: comprobar que el programa implementa el modelo que se quería (a veces llamado *verificar*) y comprobar que el modelo se parece a la realidad (depende de datos; se ve en el [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html)). Aquí se hace lo primero, con el caso donde hay respuesta exacta. Para M/M/1 estable ($\rho=\lambda/\mu<1$):

$$
L=\frac{\rho}{1-\rho},\quad L_q=\frac{\rho^2}{1-\rho},\quad W=\frac{1}{\mu-\lambda},\quad W_q=\frac{\rho}{\mu-\lambda}.\tag{7.4}
$$

Para el centro, $\rho=0{,}8$: $L=4$, $L_q=3{,}2$, $W=20$ y $W_q=16$ minutos. Una corrida de 200 000 llamadas, con las 5 000 primeras descartadas, da $W=20{,}14$, $W_q=16{,}14$, $L=4{,}033$ y $L_q=3{,}235$. Las cuatro quedan cerca del 1 % de la teoría. Esas fórmulas están conectadas por una ley que no depende de la distribución de las llegadas ni de los servicios.

**Teorema 7.5** (ley de Little, versión de trayectorias). Sea un sistema donde la llamada $i$ llega en $a_i$ y sale en $d_i\ge a_i$, con $a_1\le a_2\le\cdots$, y sea $W_i=d_i-a_i$ su permanencia. Sean $n(t)=\#\{i:a_i\le t<d_i\}$ y $A(T)=\#\{i:a_i\le T\}$. Si el sistema está **vacío** en el instante $T$ (esto es, $n(T)=0$), entonces

$$
\int_0^T n(t)\,dt=\sum_{i=1}^{A(T)}W_i,\tag{7.5}
$$

y por tanto, con $L_T=\frac1T\int_0^Tn$, $\lambda_T=A(T)/T$ y $W_T=\frac1{A(T)}\sum_{i\le A(T)}W_i$,

$$
L_T=\lambda_T\,W_T.\tag{7.6}
$$

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#sim07-little).** Escribe $n(t)=\sum_i\mathbf 1\{a_i\le t<d_i\}$. Para $t\le T$ solo cuentan las llamadas con $a_i\le T$, es decir, $i\le A(T)$. Y todas ellas ya salieron, $d_i\le T$: si alguna tuviera $a_i\le T<d_i$, entonces $n(T)\ge1$, contra $n(T)=0$. Cada una aporta $\int_0^T\mathbf 1\{a_i\le t<d_i\}\,dt=d_i-a_i=W_i$. La suma es finita, así que se puede intercambiar con la integral, y queda [(7.5)](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#eq:sim07-area). Dividir entre $T$ y multiplicar y dividir por $A(T)$ da $L_T=\frac{A(T)}T\cdot\frac1{A(T)}\sum W_i=\lambda_TW_T$. $\blacksquare$

∎

*Diagrama: **La ley de Little como un área.** Arriba, cada llamada de la corrida con semilla 2026 es una barra desde su llegada hasta su salida, de longitud $W_i$. Abajo, la escalera $n(t)$ hasta que el sistema se vacía en $T=52{,}3$ minutos. El área bajo la escalera, contada por columnas ($n$ por el tiempo) o por filas (cada llamada por su permanencia), es la misma: $84{,}6$ minutos-llamada. Dividida entre $T$ da $L=1{,}617$; dividida entre las 11 llamadas, $W=7{,}69$ minutos, y $\lambda=11/52{,}3=0{,}210$ por minuto: $\lambda W=1{,}617$.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-6))

Para pasar de una trayectoria a la ley, se hace $T\to\infty$. En una M/M/1 con $\rho<1$ el sistema se vacía infinitas veces (la cadena es recurrente positiva, [cap. 9 de Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/09-markov-en-tiempo-continuo.html)): hay instantes $T_k\to\infty$ con $n(T_k)=0$ y, como $L_T$, $\lambda_T$ y $W_T$ convergen casi seguramente a constantes $L$, $\lambda$ y $W$ (el **teorema ergódico para procesos regenerativos**, *ergodic theorem for regenerative processes*: los promedios a lo largo del tiempo convergen cuando el proceso «vuelve a empezar» cada vez que el sistema se vacía; se enuncia sin demostrar), también en esa sucesión, y queda $L=\lambda W$. La ley vale también si el sistema no se vacía, con tal de que $W_n/n\to0$, y para **cualquier** disciplina de la cola.

**Observación 7.6** (la ley de Little se aplica a cualquier subsistema). Aplicada solo a la fila: $L_q=\lambda W_q$ ($12\cdot\frac{16}{60}=3{,}2$). Aplicada solo a los cajeros, cada llamada pasa $1/\mu$ en uno, así que el número medio de cajeros ocupados es $\lambda/\mu$ y, con $c$ cajeros iguales, cada uno está ocupado la fracción $\rho=\lambda/(c\mu)$ del tiempo. Es una identidad de contabilidad, no un modelo: valida cualquier simulación.

> **Laboratorio interactivo: Little en vivo: mira L, λ y W medidos en la simulación y la igualdad L = λW cumplirse con cualquier disciplina de la cola**
>
> Cambia la disciplina: con «último en llegar, primero en salir» el tiempo medio en el sistema es el mismo que con FIFO, pero la dispersión se multiplica por más de dos (una desviación estándar de unos 53 minutos contra 20); con «el servicio más corto primero», $W$ baja a unos 11 minutos. En todos, $L=\lambda W$. Mueve «Mirar hasta la llamada» para ver las dos curvas pegarse.
>
> Un solo servidor con μ = 15 por hora. L es el promedio en el tiempo de las llamadas en el sistema; λ es llamadas que llegaron entre tiempo transcurrido; W es el tiempo medio en el sistema de las llamadas que ya salieron. Cambia la disciplina: la forma del histograma y su dispersión cambian, pero L = λW sigue valiendo. La diferencia que queda al principio es de borde: hay llamadas aún dentro. La línea teórica vale para las tres primeras disciplinas, que no miran la duración del servicio; el servicio más corto primero la baja.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-4

## Otras aplicaciones: inventarios, reparaciones y un modelo de reclamos con reservas

La estructura (reloj, lista, estado, rutinas) no cambia con el sistema. Tres ejemplos ficticios.

**Un inventario.** Es el almacén de repuestos del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html): demanda de Poisson de 4 por día (de a una unidad), plazo de 2 días, guardar una unidad un día cuesta 1, cada pedido 40 y cada unidad perdida 15. Allí la política era $(s,Q)$ (pedir siempre $Q$); aquí es su variante $(s,S)$: al quedar la **posición** (en mano más lo pedido) en $s$ o menos, se pide $S$ menos la posición, y esa cantidad se **suma** al inventario cuando llega el pedido. Los eventos son **demanda** y **llegada del pedido** (con su cantidad); el costo de guardar se acumula como el área, $1\cdot\text{inventario}\cdot(\text{hora}-\text{reloj})$ por tramo. Con 20 réplicas de 2 000 días (semilla 2026), la política $(s,S)=(9,29)$, la mejor de una búsqueda entre $s$ de 3 a 12 y $S-s$ de 8 a 30, cuesta $21{,}63\pm0{,}09$ por día (intervalo del 95 %), con $0{,}141$ unidades perdidas y $0{,}194$ pedidos por día. La regla del cap. 1, $s=7$ con $Q=20$, equivale aquí a $(7,27)$ y cuesta $22{,}42\pm0{,}13$: subir el punto de pedido a 9 ahorra unos 0,8 por día. (No son las cifras del cap. 1, 19,4 por día para $(7,20)$: allí se cobra el inventario del final del día y aquí el de todo el día, unas dos unidades más.) Mover $s$ y la cantidad pedida y comparar costos es el camino del laboratorio de inventario del cap. 1; la teoría está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html).

**Un taller de reparaciones.** Ocho máquinas ficticias; cada una funciona un tiempo exponencial de media 10 horas y falla; cada reparación, hecha por un técnico, dura en promedio 4 horas ($\mu_r=0{,}25$ por hora) y las máquinas sin técnico esperan. A diferencia de las llamadas, aquí la **población finita** (*finite population*, un número fijo de clientes posibles) importa: cuantas más máquinas paradas, menos pueden fallar. Los eventos son **falla** y **fin de reparación**; el estado es el número $k$ de máquinas paradas. Es un proceso de nacimiento y muerte con tasas $(8-k)\cdot0{,}1$ de $k$ a $k+1$ y $\min(k,c)\cdot0{,}25$ de $k$ a $k-1$, y su estacionaria sale con las ecuaciones de corte $\pi_k\,(8-k)\,0{,}1=\pi_{k+1}\min(k+1,c)\,0{,}25$.

| Técnicos $c$ | Paradas en promedio (exacto) | Simulado (20 000 h) | Disponibilidad |
|---|---|---|---|
| 1 | 5,508 | 5,560 | 0,312 |
| 2 | 3,472 | 3,400 | 0,566 |
| 3 | 2,591 | 2,621 | 0,676 |

La **disponibilidad** (*availability*) es la fracción de las ocho máquinas que funciona, $1-\text{paradas}/8$. Pasar de uno a dos técnicos casi duplica la disponibilidad; el tercero aporta mucho menos. Si las reparaciones no fueran exponenciales, la simulación seguiría igual.

*Diagrama: **Las ocho máquinas.** A la izquierda, las máquinas paradas durante 100 horas con un técnico (naranja) y con dos (azul), una corrida cada una; la línea discontinua es la media exacta de largo plazo (5,51 y 3,47). A la derecha, la distribución exacta del número de paradas: con un técnico casi nunca hay cero máquinas paradas; con dos, la probabilidad se corre hacia 2 y 3.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-7))

> **Laboratorio interactivo: Reparaciones: mueve el número de técnicos y la tasa de fallas y mira las máquinas paradas a lo largo del tiempo**
>
> La escalera muestra las primeras 150 horas; las barras, el tiempo que el taller pasó con $k$ máquinas paradas, simulado contra exacto. Con 10 horas entre fallas y 8 máquinas, mueve $c$ de 1 a 4 y mira la media bajar; luego fija $c=2$ y acorta el tiempo entre fallas a 5 horas: la media sube a unas 5,5 de 8 máquinas. ¿Qué pasa con $N=4$ y 4 técnicos?
>
> Una máquina que funciona falla al cabo de un tiempo exponencial; cada reparación dura en promedio 4 horas y la hace un técnico (los que sobran, esperan en una fila). A diferencia de las llamadas, aquí la población es finita: cuantas más máquinas paradas, menos pueden fallar. Con pocos técnicos, las paradas se acumulan; con muchos, el último técnico casi no aporta.
>
> Se usa en la página: https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-lab-5

**Reclamos con reservas.** Una aseguradora ficticia tiene una **reserva** (*reserve*) inicial $u=5$ (en miles de pesos), recibe **primas** (*premiums*, lo que cobra a sus clientes) de 2,5 por día de forma continua y paga **reclamos** (*claims*, lo que los clientes cobran por siniestros) que llegan como un Poisson de tasa 2 por día, con montos exponenciales de media 1. Con una prima de $(1+\theta)\lambda m=2{,}5$ y $\theta=0{,}25$ (el recargo sobre el reclamo medio), ¿cuál es la probabilidad de **ruina** (*ruin*), de que la reserva baje de cero alguna vez? El estado es la reserva $R(t)$, que sube linealmente entre reclamos y baja de golpe con cada uno. Es **continuo**, pero el modelo sigue siendo de eventos discretos: entre dos reclamos la trayectoria es una recta conocida, así que la ruina solo puede ocurrir **en un reclamo**, el único evento que hay que agendar.

```
# la rutina del reclamo (reserva R, instante t, prima c por día)
dt = rng.exponential(1 / lam)           # tiempo hasta el reclamo
t += dt
R += prima * dt - rng.exponential(m)    # primas del tramo menos el monto del reclamo
if R < 0:                               # ruina: el evento termina la trayectoria
    ruina = True
```

*Diagrama: **Seis reservas en 30 días.** Cada trayectoria parte de 5, sube 2,5 por día y cae con cada reclamo; las que cruzan el cero se marcan con un punto y terminan. En esta muestra, dos de las seis se arruinan antes del día 30.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-8))

Para montos exponenciales hay una fórmula de la teoría del riesgo (el modelo de Cramér-Lundberg, que desarrollará el curso [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html), en preparación): con horizonte infinito, $\psi(u)=\frac1{1+\theta}\,e^{-\theta u/((1+\theta)m)}$, que para $u=5$ vale $0{,}8\,e^{-1}=0{,}2943$. La simulación estima un horizonte finito, y la ruina que ocurre después del horizonte se pierde: con 20 000 trayectorias, la fracción arruinada es $0{,}2875$ a 50 días, $0{,}2923$ a 200 y $0{,}2930$ a 1 000, con un intervalo de $\pm0{,}0063$. Lección general: la simulación debe correr hasta que lo que queda fuera del horizonte sea despreciable, y eso se ve cuando la estimación deja de cambiar.

## Herramientas: SimPy en Python y simmer en R

Escribir la lista de eventos a mano enseña cómo funciona, pero en proyectos grandes se usa una biblioteca. **SimPy** (Python) modela un sistema como **procesos**: funciones generadoras que describen la vida de una entidad con `yield`. `env.timeout(d)` dice «espérame $d$ unidades»; `Resource` es un cajero con su fila; `yield cajero.request()` es ponerse en la fila. Detrás, SimPy mantiene lo de este capítulo: un reloj `env.now` y una lista de eventos ordenada. En R, **simmer** hace lo mismo con **trayectorias**: `seize`, `timeout`, `release` y un generador de llegadas.

| Esta unidad | SimPy | simmer |
|---|---|---|
| reloj | `env.now` | `now(env)` |
| lista de eventos | interna de `env` | interna de `env` |
| llegadas | un proceso con `env.timeout(...)` y `env.process(...)` | `add_generator("llamada", tray, función)` |
| cajero con fila | `simpy.Resource(env, capacity=1)` | `add_resource("cajero", 1)` |
| rutina de llegada y de salida | las líneas antes y después de `yield` | `seize` y `release` |
| duración del servicio | `env.timeout(rng.exponential(...))` | `timeout(function() rexp(...))` |

### Práctica (en la terminal): Una cola de un servidor con SimPy, y el mismo guion en R con simmer

Vas a programar la cola del centro con SimPy, estimar la espera media para $\rho=0{,}5$, $0{,}8$ y $0{,}95$ y compararla con la fórmula $W_q=\rho/(\mu-\lambda)$. Trabaja en la carpeta `simulacion` del [cap. 1](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html), con el entorno activado:

```
# Windows
cd $HOME\simulacion
.venv\Scripts\activate

# macOS y Linux
cd ~/simulacion
source .venv/bin/activate
```

1. Instala SimPy en el entorno:

```
pip install simpy
```

2. Guarda este programa como `cola_simpy.py`.

```
"""Cola de un servidor con SimPy: espera media en cola para rho = 0,5, 0,8 y 0,95 contra la fórmula de M/M/1.
Uso: python cola_simpy.py   (en la carpeta simulacion, con el entorno activado)
"""
import matplotlib.pyplot as plt
import numpy as np
import simpy

MU = 15 / 60  # cada cajero atiende 15 llamadas por hora = 0,25 por minuto (media de 4 minutos)

def simular(lam, n_clientes, rng):
    """Una corrida: devuelve la espera en cola (minutos) de cada uno de los n_clientes."""
    env = simpy.Environment()
    cajero = simpy.Resource(env, capacity=1)
    esperas = []

    def cliente(env):
        llegada = env.now
        with cajero.request() as turno:
            yield turno                                   # espera su turno
            esperas.append(env.now - llegada)
            yield env.timeout(rng.exponential(1 / MU))    # se atiende

    def fuente(env):
        for _ in range(n_clientes):
            yield env.timeout(rng.exponential(1 / lam))   # tiempo hasta la próxima llamada
            env.process(cliente(env))

    env.process(fuente(env))
    env.run()
    return np.array(esperas)

rng = np.random.default_rng(2026)
marcas = [1_000, 10_000, 100_000]
fig, ejes = plt.subplots(1, 3, figsize=(12, 3.6), sharex=True)
for eje, rho in zip(ejes, (0.5, 0.8, 0.95)):
    lam = rho * MU
    teoria = rho / (MU - lam)                             # Wq de M/M/1, en minutos
    w = simular(lam, 100_000, rng)
    acum = np.cumsum(w) / np.arange(1, w.size + 1)
    print(f"rho={rho}: lambda={lam * 60:.2f} por hora, Wq teórica={teoria:.2f} min")
    print("   una corrida, media acumulada:", {n: round(float(acum[n - 1]), 2) for n in marcas})
    medias = np.array([simular(lam, 10_000, rng).mean() for _ in range(10)])
    print(f"   10 corridas de 10 000: media {medias.mean():.2f}, desviación entre corridas {medias.std(ddof=1):.2f}")
    eje.plot(np.arange(1, w.size + 1), acum, label="media acumulada")
    eje.axhline(teoria, ls="--", color="k", label="teoría")
    eje.set_xscale("log")
    eje.set_title(f"rho = {rho}")
    eje.set_xlabel("clientes simulados")
ejes[0].set_ylabel("espera media en cola (min)")
ejes[0].legend()
plt.tight_layout()
plt.savefig("cola_simpy.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python cola_simpy.py
```

**Qué observar:** con semilla 2026 y $\mu=0{,}25$ por minuto, la espera teórica es $4$, $16$ y $76$ minutos. La media acumulada de una corrida de 100 000 llamadas queda en $4{,}28$, $3{,}70$ y $3{,}90$ a las 1 000, 10 000 y 100 000 llamadas para $\rho=0{,}5$; en $11{,}65$, $16{,}96$ y $16{,}59$ para $\rho=0{,}8$; y en $35{,}50$, $89{,}85$ y $73{,}65$ para $\rho=0{,}95$. El promedio de 10 corridas de 10 000 llamadas es $4{,}05$ (desviación entre corridas $0{,}22$), $15{,}79$ ($1{,}38$) y $63{,}55$ ($25{,}85$). Con $\rho$ cerca de 1 la estimación tarda mucho más en estabilizarse: la desviación entre corridas es el 5 % de la media con $\rho=0{,}5$ y el 41 % con $\rho=0{,}95$, y empezar vacío subestima (el **calentamiento**, *warm-up*: descartar el tramo inicial antes de promediar; es del [cap. 8](https://aaramirez.github.io/mate-simulacion/08-analisis-de-resultados.html)). Si `plt.show()` abre una ventana, ciérrala.

**El mismo guion en R.** En R instalado, o en [webR](https://webr.r-wasm.org/latest/) (R en el navegador, sin instalar nada; `simmer` se instala allí con `install.packages("simmer")`), guarda esto como `cola_simmer.R`:

```
# Cola de un servidor con simmer: espera media en cola para rho = 0,5, 0,8 y 0,95 contra la fórmula de M/M/1.
# Uso: Rscript cola_simmer.R   (en la carpeta simulacion; antes, install.packages("simmer") una vez)
library(simmer)
set.seed(2026)

mu <- 15 / 60                      # 15 llamadas por hora = 0,25 por minuto

corrida <- function(rho, n_clientes) {
  lam <- rho * mu
  cliente <- trajectory("cliente") |>
    seize("cajero", 1) |>
    timeout(function() rexp(1, mu)) |>
    release("cajero", 1)
  env <- simmer("centro") |>
    add_resource("cajero", capacity = 1) |>
    add_generator("llamada", cliente, function() rexp(1, lam))
  run(env, until = n_clientes / lam)
  llamadas <- get_mon_arrivals(env)
  llamadas <- llamadas[llamadas$finished, ]
  mean(llamadas$end_time - llamadas$start_time - llamadas$activity_time)   # espera en cola
}

for (rho in c(0.5, 0.8, 0.95)) {
  teoria <- rho / (mu - rho * mu)
  una <- corrida(rho, 100000)
  varias <- replicate(10, corrida(rho, 10000))
  cat(sprintf("rho = %.2f  teoria = %6.2f min  una corrida de 100000 = %6.2f  10 corridas de 10000: media %6.2f, desviacion %5.2f\n",
              rho, teoria, una, mean(varias), sd(varias)))
}
```

Ejecútalo con `Rscript cola_simmer.R`. R y NumPy no comparten generador: con semilla 2026 da, en una corrida de 100 000 llamadas, $3{,}99$, $17{,}07$ y $81{,}02$ minutos y, en 10 corridas de 10 000, medias de $4{,}06$, $16{,}22$ y $70{,}98$: las mismas conclusiones con otros números.

*Diagrama: **La media acumulada de la espera, desde una cola vacía.** Una corrida de 100 000 llamadas para cada $\rho$, en escala logarítmica, con el valor exacto en línea discontinua (4, 16 y 76 minutos). Es la misma corrida de SimPy de la práctica (semilla 2026), con las mismas cifras. Con $\rho=0{,}5$ la curva se acerca al valor en pocos miles de llamadas (3,9 al final); con $\rho=0{,}95$ vale 35,5 minutos a las 1 000 llamadas, sube a 89,9 a las 10 000, llega a 93 hacia las 23 000 y termina en 73,7: tarda decenas de miles de llamadas en asentarse.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-9))

*Diagrama: **Por qué $\rho$ cerca de 1 es difícil.** La curva exacta $W_q=4\rho/(1-\rho)$ minutos, que crece sin tope hacia $\rho=1$, y tres estimaciones simuladas con SimPy (promedio de 10 corridas de 10 000 llamadas, las de la práctica) con su intervalo del 95 %. Sobre la curva, el intervalo en $\rho=0{,}95$ es de $\pm16$ minutos, 20 % de la espera misma.* ([ver el diagrama](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#07-diagrama-10))

> **En la práctica.** **Dónde viven los eventos discretos.** Los centros de atención se dimensionan con simulaciones que parten de la fórmula de Erlang C y la corrigen con lo que no admite (abandonos, horarios, habilidades); las fábricas, los hospitales y los puertos se modelan igual. SimPy y `simmer` son de código abierto; AnyLogic, Arena y Simul8, comerciales, y todos descansan en el bucle de este capítulo.

## Ejercicios

**Ejercicio 7.1** ★☆☆. En la cola de un cajero con $\lambda=12$ y $\mu=15$ por hora, el reloj marca 10,0 minutos, hay 2 llamadas en el sistema (una en el cajero y una esperando), la próxima llegada está agendada a las 12,3 y la salida de la llamada en servicio a las 11,1. Describe el estado, el reloj y la lista después de procesar un evento, y después del siguiente. Supón que el siguiente servicio dura 3,0 minutos y el siguiente tiempo entre llegadas 5,0 minutos.

**Pista.** El menor de la lista es 11,1. Una salida con cola hace que la primera llamada de la fila pase al cajero.

**Solución.** Primero, la **salida** a las 11,1: el reloj pasa a 11,1; $n$ baja de 2 a 1; la llamada que esperaba pasa al cajero y se agenda su salida a $11{,}1+3{,}0=14{,}1$. La lista es: llegada 12,3 y salida 14,1. Segundo, la **llegada** a las 12,3: $n$ sube a 2, el cajero está ocupado y la llamada entra a la fila; se agenda la próxima llegada a $12{,}3+5{,}0=17{,}3$. La lista es: salida 14,1 y llegada 17,3.

**Ejercicio 7.2** ★☆☆. Una tienda recibe 30 clientes por hora y cada uno permanece en ella 12 minutos en promedio. ¿Cuántos clientes hay en la tienda en promedio? Si en la caja esperan 3 minutos en promedio, ¿cuántos hay en la fila de la caja?

**Pista.** Ley de Little con el tiempo en las mismas unidades que la tasa: 12 minutos son $0{,}2$ horas.

**Solución.** $L=\lambda W=30\cdot0{,}2=6$ clientes. En la fila, $L_q=\lambda W_q=30\cdot0{,}05=1{,}5$ clientes (3 minutos son $0{,}05$ horas). La ley no necesita saber cómo llegan ni cuánto dura cada uno.

**Ejercicio 7.3** ★★☆. Dos cajeros en serie con $\mu_1=15$ y $\mu_2=20$ por hora y llegadas $\lambda=12$ por hora. Calcula $W$ con el teorema de Burke y comprueba tu resultado simulando con el programa de este capítulo ampliado a dos etapas, con 100 000 llamadas.

**Pista.** La segunda etapa ve llegadas de Poisson de tasa 12 y es M/M/1 con $\mu_2=20$.

**Solución.** $W=\frac1{15-12}+\frac1{20-12}$ horas $=\frac13+\frac18=0{,}4583$ h $=27{,}5$ minutos (20 en la primera etapa y 7,5 en la segunda); la simulación da un valor muy cercano. El cuello de botella es la primera etapa.

**Ejercicio 7.4** ★★☆. Demuestra que la distribución estacionaria de M/M/2 es la de [(7.3)](https://aaramirez.github.io/mate-simulacion/07-eventos-discretos.html#eq:sim07-mm2) y que, con $\lambda=12$ y $\mu=15$, $P(\text{esperar})=0{,}2286$. Después calcula $W_q=L_q/\lambda$ y compáralo con la simulación del capítulo.

**Pista.** Ecuaciones de corte: $\lambda\pi_n=\min(n+1,2)\mu\,\pi_{n+1}$. Para $n\ge1$, $\pi_{n+1}=\rho\pi_n$ con $\rho=\lambda/(2\mu)$.

**Solución.** De $\lambda\pi_0=\mu\pi_1$, $\pi_1=a\pi_0$ con $a=0{,}8$; de $\lambda\pi_1=2\mu\pi_2$, $\pi_2=\frac{a^2}2\pi_0$; para $n\ge2$, $\pi_{n+1}=\rho\pi_n$ con $\rho=0{,}4$, y $\pi_n=\pi_0\frac{a^2}2\rho^{n-2}$. La suma es $\pi_0\bigl[1+a+\frac{a^2}{2}\frac1{1-\rho}\bigr]=1$, que da $\pi_0=1/2{,}3333=0{,}4286$. $P(n\ge2)=1-\pi_0-\pi_1=1-0{,}4286-0{,}3429=0{,}2286$. $L_q=\sum_{n\ge3}(n-2)\pi_n=\pi_0\frac{a^2}2\sum_{j\ge1}j\rho^j=\pi_0\frac{a^2}2\frac\rho{(1-\rho)^2}=0{,}1524$ y $W_q=0{,}1524/12$ horas $=0{,}7619$ minutos, contra $0{,}77$ de la simulación.

**Ejercicio 7.5** ★★★. Aplica la ley de Little a los cajeros para demostrar que, en M/M/1, la fracción de tiempo en que el cajero está ocupado es $\rho=\lambda/\mu$, y que en M/M/2 cada cajero está ocupado la fracción $\rho=\lambda/(2\mu)$ del tiempo. Comprueba el primer resultado con $P(n\ge1)$ en la distribución geométrica de M/M/1.

**Pista.** El «sistema» es la caja del cajero: una llamada permanece en ella $1/\mu$ en promedio y el número de llamadas en ella es 0 o 1.

**Solución.** En el subsistema «cajero» cada llamada pasa en promedio $1/\mu$ y llegan $\lambda$ por unidad de tiempo, así que $L_{\text{cajero}}=\lambda/\mu$. Con un solo cajero, $L_{\text{cajero}}=P(\text{ocupado})$, luego $P(\text{ocupado})=\rho$. Con $\pi_n=(1-\rho)\rho^n$, $P(n\ge1)=1-\pi_0=\rho$. Con dos cajeros, $L_{\text{cajeros}}=\lambda/\mu=2\rho$ cajeros ocupados en promedio, es decir $\rho$ por cajero si trabajan igual.

**Ejercicio 7.6** ★★★. En el modelo de reclamos con reservas, ¿cuántas trayectorias hacen falta para estimar $\psi(5)\approx0{,}2943$ con una semiamplitud del intervalo de $\pm0{,}005$ al 95 %? Demuestra que la ruina solo puede ocurrir en un instante de reclamo y estima $\psi(5)$ con un horizonte de 1 000 días y ese número de trayectorias.

**Pista.** Entre reclamos $R(t)=R(t_k)+c\,(t-t_k)$ es creciente. El error de una proporción es $\sqrt{p(1-p)/n}$.

**Solución.** Entre dos reclamos la reserva crece linealmente (con $c>0$), así que su mínimo en el tramo es el valor justo después del reclamo anterior; solo ahí puede ser negativa. Con $z=1{,}96$, $n\ge z^2\,p(1-p)/0{,}005^2=3{,}8416\cdot0{,}2077/0{,}000025\approx31\,900$ trayectorias. Con ese $n$ y 1 000 días se espera una estimación entre $0{,}289$ y $0{,}299$.

**Ejercicio 7.7** ★★★. Los clientes del centro **abandonan** si esperan más de un tiempo exponencial de media 10 minutos (cada uno trae el suyo). Diseña el programa de eventos: ¿qué cambia en la lista y en las rutinas? Dos diseños: un evento «abandono» por cada cliente que espera, o decidir el abandono cuando le toca el turno. ¿Cuál necesita cancelar eventos de la lista?

**Pista.** Si el abandono se agenda al entrar a la fila, pero el cliente pasa al cajero antes, ese evento ya no corresponde a nadie.

**Solución.** Con un evento «abandono» agendado al entrar a la fila, hay que **cancelarlo** si el cliente llega al cajero antes de su hora: se marca como inválido y la rutina lo ignora al sacarlo de la lista (cancelación perezosa). El otro diseño guarda con cada cliente su hora límite $a_i+P_i$ y, al quedar libre un cajero, descarta los de la cabeza de la fila cuya hora límite ya pasó. Para contar abandonos los dos dan la misma ley en FIFO; para el número de personas en la fila en cada instante, hace falta el primero. Datos de este tipo se usan en el [cap. 10](https://aaramirez.github.io/mate-simulacion/10-metropolis-hastings.html).

## Con la IA

### Prompt para la IA: Revisa mi bucle de eventos

```
Te voy a pasar mi programa de una cola de un servidor con heapq. Revisa, en orden: si saco el evento de menor hora, si acumulo el área de n antes de mover el reloj, si la llegada siempre agenda la siguiente y si la salida pasa al primero de la fila al cajero. Señala el primer error que veas sin arreglarlo por mí.
```

## La idea clave

Una simulación de eventos discretos es un reloj, una lista de eventos y un estado: se saca el evento de menor hora, el reloj salta hasta él, la rutina cambia el estado y agenda lo que sigue; lo medido se acumula como áreas. Con ese esqueleto se arman uno y dos cajeros, en serie y en paralelo, y se valida contra M/M/1, M/M/2 y la ley de Little, $L=\lambda W$, que se demuestra con un área. **En una simulación de eventos discretos el tiempo salta de evento en evento: el sistema solo cambia cuando algo ocurre.**

## Pruébate

### Pruébate

- **¿Qué contiene la lista de eventos de la cola de un cajero y por qué nunca tiene más de una llegada?**
  Respuesta: Los eventos agendados con su hora: la próxima llegada y, si el cajero está ocupado, su salida. Cada llegada agenda la siguiente.
- **¿Por qué el área bajo $n(t)$ se acumula antes de mover el reloj?**
  Respuesta: Porque $n$ vale lo mismo en todo el tramo anterior; se suma $n\cdot(\text{hora}-\text{reloj})$ con el reloj todavía en su valor viejo.
- **¿Por qué dos cajeros con una fila común esperan menos que con una fila por cajero?**
  Respuesta: Porque con la fila común nadie queda esperando mientras un cajero está libre; con dos filas puede pasar.
- **¿Qué dice la ley de Little y qué no necesita saber?**
  Respuesta: $L=\lambda W$: no necesita saber la distribución de las llegadas, la de los servicios ni la disciplina.
- **¿Por qué se simula M/M/1 aunque tenga fórmula?**
  Respuesta: Para validar el programa: si no reproduce el caso exacto, no se puede confiar en él cuando se le agrega lo que ya no tiene fórmula.
- **¿Por qué con $\rho=0{,}95$ la estimación tarda más en estabilizarse que con $\rho=0{,}5$?**
  Respuesta: Porque las esperas de llamadas seguidas están muy correlacionadas y la varianza de la media crece mucho cuando $\rho\to1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué las salidas de una M/M/1 estable forman un proceso de Poisson (el teorema de Burke) y qué papel juega la reversibilidad?
   Pista: busca «Burke's theorem reversibility M/M/1 departures».
2. ¿Qué es un proceso regenerativo y cómo permite probar que los promedios en el tiempo convergen?
   Pista: busca «regenerative process renewal reward theorem queue».
3. ¿Qué cambia en la simulación si los servicios no son exponenciales (por ejemplo, constantes o lognormales) y por qué ya no basta con el número de llamadas como estado?
   Pista: busca «M/G/1 queue Pollaczek Khinchine».
4. ¿Qué es el modelo de Engset para una población finita de fuentes y en qué se diferencia de una cola con llegadas de Poisson?
   Pista: busca «Engset model finite source queue».

## Para saber más

### Para saber más

- [SimPy](https://simpy.readthedocs.io/en/latest/) · la documentación de la biblioteca de simulación de eventos discretos en Python, en inglés
- [simmer](https://r-simmer.org/) · simulación de eventos discretos en R con trayectorias, en inglés
- [Little's law](https://en.wikipedia.org/wiki/Little%27s_law) · el enunciado, las hipótesis y los ejemplos, en inglés
- [Lindley equation](https://en.wikipedia.org/wiki/Lindley_equation) · la recursión de la espera de una cola de un servidor, en inglés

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
