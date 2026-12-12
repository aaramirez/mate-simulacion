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
