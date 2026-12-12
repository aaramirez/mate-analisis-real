# Análisis real

> Los fundamentos del cálculo demostrados: completitud y numerabilidad de los reales, topología de la recta, continuidad y continuidad uniforme, derivada, integral de Riemann e integrales impropias.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-analisis-real/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-real/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Los números reales

Lo que distingue a ℝ de ℚ es la completitud, y de ella sale todo el análisis.

### 01. Los axiomas de ℝ y la completitud

Cuerpo ordenado completo: el supremo, la propiedad arquimediana y las formas equivalentes de la completitud.

- ℝ como cuerpo ordenado completo (la construcción de los números está en Sistemas numéricos)
- Supremo e ínfimo: cómo se trabaja con ellos en una demostración
- La propiedad arquimediana y la densidad de ℚ y de los irracionales
- Intervalos encajados
- Cinco formas de la completitud: supremo, monótonas, encajados, Cauchy y Bolzano-Weierstrass
- Las demostraciones del círculo de equivalencias
- Cortaduras de Dedekind y sucesiones de Cauchy: dos maneras de construir ℝ

**Laboratorios**

- Encuentra el supremo: mueve una cota superior hacia abajo hasta que ya no sea cota
- Intervalos encajados: con racionales solos, mira el hueco donde debía estar √2
- Elige un ε diminuto y mira cuántas copias de ε hacen falta para pasar de 1: ningún ε positivo se queda corto
- Elige dos reales tan cercanos como quieras y mira construirse, paso a paso, un racional entre ellos con la propiedad arquimediana
- El círculo de equivalencias: elige una forma de la completitud y mira la cadena de demostraciones que lleva a las otras cuatro

**Prácticas**

- Con la clase `Fraction` de Python, construye la sucesión de racionales que aproxima √2 y verifica que es de Cauchy. Qué observar: que todos sus términos son racionales y su límite no lo es

**La idea clave:** La completitud es la propiedad que permite afirmar que algo existe sin construirlo.

### 02. Numerabilidad: ℚ se puede contar, ℝ no

Los tamaños de los infinitos en la recta y el conjunto de Cantor, que no tiene longitud y no se puede contar.

- Conjuntos numerables (la cardinalidad está en Lógica y conjuntos)
- ℚ es numerable: el recorrido en diagonal
- ℝ no es numerable: intervalos encajados y la diagonal de Cantor
- Los algebraicos son numerables y casi todos los reales son trascendentes
- El conjunto de Cantor: no numerable y de longitud cero
- Las discontinuidades de una función monótona son numerables

**Laboratorios**

- Construye el conjunto de Cantor quitando tercios y mira la longitud que queda bajar a cero
- La diagonal de Cantor: escribe una lista de decimales y mira construirse el número que falta
- El recorrido en diagonal: mira la flecha recorrer la tabla p/q, saltar las fracciones repetidas y numerar cada racional
- Construye el conjunto de Cantor etapa por etapa y haz zoom en una esquina: el mismo dibujo se repite a cualquier escala
- Agrega saltos a una función creciente y mira que su suma nunca supera f(b) − f(a): por eso los saltos se pueden contar

**Prácticas**

- Genera en Python los extremos de los intervalos del conjunto de Cantor hasta la etapa 10 y suma sus longitudes. Qué observar: que la longitud total es (2/3)¹⁰ y que 1/4 nunca se quita aunque no sea extremo

**La idea clave:** Hay infinitos más grandes que otros: los racionales son pocos aunque estén en todas partes.

## Parte 2 · Topología de la recta

Abiertos, cerrados, compactos y conexos: el vocabulario que convierte la intuición en demostraciones.

### 03. Conjuntos abiertos, cerrados y puntos de acumulación

Entornos, interior, clausura y frontera en ℝ, y el teorema de Bolzano-Weierstrass para conjuntos.

- Entornos y conjuntos abiertos
- Puntos de acumulación, puntos aislados y conjuntos cerrados
- Interior, clausura y frontera
- Uniones e intersecciones: lo que se conserva y lo que no
- Teorema de Bolzano-Weierstrass para conjuntos
- Todo abierto de ℝ es unión numerable de intervalos disjuntos

**Laboratorios**

- Toca un punto de un conjunto y mira si cabe un entorno entero dentro: interior, frontera o exterior
- Une infinitos cerrados y mira aparecer un conjunto que no es cerrado
- Interseca los abiertos (−1/n, 1/n) uno por uno y mira quedar solo {0}, que ya no es abierto
- Bolzano-Weierstrass por bisección: mira partir el intervalo en mitades y quedarse siempre con la que guarda infinitos puntos del conjunto
- Dibuja un abierto de la recta y mira separarse sus componentes, cada una marcada con un racional que la numera

**Prácticas**

- En GeoGebra, dibuja los conjuntos {1/n} y {1/n} ∪ {0} con sus entornos. Qué observar: que 0 es punto de acumulación del primero sin pertenecerle, y por eso solo el segundo es cerrado

**La idea clave:** Un conjunto es cerrado si contiene todos los puntos a los que se puede acercar.

### 04. Compacidad y conexidad en la recta

El teorema de Heine-Borel y por qué los conexos de ℝ son los intervalos.

- Recubrimientos abiertos y subrecubrimientos finitos
- Teorema de Heine-Borel: compacto es cerrado y acotado
- Compacidad por sucesiones
- Conjuntos conexos: no se pueden partir en dos abiertos
- Los conexos de ℝ son los intervalos
- Compacidad y conexidad en espacios generales están en Topología

**Laboratorios**

- Recubre [0, 1] con intervalos abiertos que tú dibujas y mira al algoritmo elegir un subrecubrimiento finito
- El recubrimiento de (0, 1] con (1/n, 2) que no admite subrecubrimiento finito
- Con semilla, lanza una sucesión en [0, 1] y otra en (0, 1] y mira extraer una subsucesión convergente; en la segunda el límite puede escaparse a 0
- ℝ no es compacto: recubre [0, ∞) con los intervalos (n − 1, n + 1) y mira que quitar uno solo deja un hueco
- Intenta separar un intervalo con dos abiertos disjuntos que arrastras; con [0, 1] ∪ [2, 3] sí lo logras

**Prácticas**

- Programa en Python la elección de un subrecubrimiento finito para un recubrimiento de [0, 1] con intervalos al azar. Qué observar: que siempre termina en [0, 1] y que en (0, 1] se puede construir uno que nunca termina

**La idea clave:** Compacto quiere decir que lo infinito se puede reducir a lo finito.

## Parte 3 · Continuidad y derivada

Demostrar los teoremas que el cálculo usa sin demostrar, y ver qué pasa cuando se quita una hipótesis.

### 05. Funciones continuas: las demostraciones

Continuidad por sucesiones y por abiertos, y los teoremas de Bolzano y de Weierstrass demostrados.

- Límite de funciones: la definición ε-δ y la caracterización por sucesiones
- Continuidad: tres definiciones equivalentes
- Continuidad y compacidad: el teorema de los valores extremos, con demostración
- Continuidad y conexidad: el teorema del valor intermedio, con demostración
- Clasificación de las discontinuidades
- Funciones monótonas: sus discontinuidades son de salto
- La función de Thomae: continua en los irracionales, discontinua en los racionales

**Laboratorios**

- La función de Thomae: haz zoom en un punto y mira por qué es continua si el punto es irracional
- Quita una hipótesis (cerrado, acotado o continua) y mira fallar el teorema de los valores extremos
- Elige sucesiones que se acercan a 0 en sen(1/x) y mira f(xₙ) ir a límites distintos: la caracterización por sucesiones a la vista
- Dibuja un intervalo abierto en el eje y y mira su preimagen en el eje x: abierta si f es continua, con un borde cerrado si tiene un salto
- Recorre sen(1/x), 1/x, el signo de x y x sen(1/x) en el origen y mira los límites laterales decidir el tipo de discontinuidad

**Prácticas**

- Grafica en NumPy la función de Thomae sobre los racionales de denominador hasta 200. Qué observar: que los puntos altos son pocos y cerca de cada irracional todos los valores son pequeños

**La idea clave:** Los grandes teoremas de las funciones continuas son la completitud de ℝ con otra ropa.

### 06. Continuidad uniforme y condición de Lipschitz

Un mismo δ para todos los puntos: el teorema de Heine y las funciones de Lipschitz.

- Continuidad uniforme: el δ que no depende del punto
- x² en ℝ y 1/x en (0, 1): continuas pero no uniformemente
- Teorema de Heine: continua sobre un compacto implica uniformemente continua
- Condición de Lipschitz y funciones de Hölder
- Extender una función uniformemente continua a la clausura
- Para qué sirve: la integral de Riemann y la aproximación

**Laboratorios**

- Mueve el punto en 1/x con ε fijo y mira cómo el δ necesario se encoge hacia cero
- El cono de Lipschitz: desliza un doble cono sobre la gráfica y mira si siempre queda por fuera
- Heine paso a paso: en un compacto, los δ de cada punto forman un recubrimiento; mira elegir uno finito y quedarse con el menor δ
- Compara √x y x cerca de cero con conos de exponente α y mira qué α deja la gráfica siempre por fuera: la condición de Hölder
- Acércate a 0 en sen(1/x) y en x sen(1/x) sobre (0, 1] y mira cuál tiene un valor natural para completarse en la clausura

**Prácticas**

- Calcula en Python, para ε = 0,01, el mayor δ admisible en cada punto de una malla para √x y para 1/x. Qué observar: que en √x el mínimo de los δ es positivo y en 1/x tiende a cero

**La idea clave:** Uniforme significa que la misma tolerancia sirve en todas partes.

### 07. La derivada con rigor

El teorema del valor medio demostrado, la propiedad de Darboux y la derivada de la función inversa.

- Derivabilidad y la aproximación lineal con resto o(h)
- Valor medio: de los extremos a Rolle y a Lagrange, sin huecos (la fórmula de Taylor está en Cálculo en una variable)
- Derivada acotada implica Lipschitz
- El teorema de Darboux: las derivadas no saltan
- x² sen(1/x): derivable, con derivada discontinua
- El teorema de la función inversa en una variable
- Funciones continuas que no son derivables en ningún punto (están en Sucesiones y series)

**Laboratorios**

- Haz zoom en x² sen(1/x) y en su derivada cerca de cero: la función se alisa y la derivada no
- Darboux en vivo: elige un valor entre f′(a) y f′(b) y busca el punto donde la derivada lo toma
- Quita una hipótesis de Rolle (continuidad en el borde o derivabilidad en un punto) y mira desaparecer la tangente horizontal
- Refleja la gráfica de f sobre y = x y mira la pendiente de la inversa valer 1/f′, y volverse vertical donde f′ = 0
- Predice si existe una función cuya derivada sea el signo de x, y compruébalo integrando: aparece |x|, que no es derivable en 0

**Prácticas**

- Con SymPy deriva x² sen(1/x) fuera del cero, y calcula el cociente incremental en cero con valores cada vez menores. Qué observar: que la derivada en cero existe y vale 0, aunque la fórmula de f′ no tiene límite

**La idea clave:** Una derivada puede ser discontinua, pero nunca salta: siempre cumple el valor intermedio.

## Parte 4 · La integral de Riemann

Qué funciones se pueden integrar, por qué el teorema fundamental es cierto y cómo se integra hasta el infinito.

### 08. La integral de Riemann: qué funciones son integrables

Sumas de Darboux, la condición de integrabilidad de Riemann y las funciones que no la cumplen.

- Integrales superior e inferior de Darboux
- La condición de integrabilidad de Riemann, con demostración
- Las continuas y las monótonas son integrables
- La función de Dirichlet no es integrable
- La función de Thomae sí lo es, con infinitos saltos
- El criterio de Lebesgue: medida cero (la integral de Lebesgue está en Teoría de la medida)

**Laboratorios**

- Refina la partición en la función de Dirichlet y en la de Thomae y mira cuál cierra la brecha entre suma superior e inferior
- Agrega saltos a una función escalonada y mira que sigue siendo integrable mientras sean finitos
- Elige ε y mira al laboratorio buscar una partición cuya suma superior menos la inferior quede por debajo de ε
- Las monótonas son integrables: mira los rectángulos de diferencia apilarse en una columna de ancho h y altura f(b) − f(a)
- Cubre los racionales de [0, 1] con intervalos de longitud ε/2ⁿ y mira que la longitud total no pasa de ε: medida cero

**Prácticas**

- Calcula en NumPy las sumas superior e inferior de la función de Thomae en [0, 1] con particiones uniformes de n = 10 a 10 000. Qué observar: que la inferior es siempre 0 y la superior baja a 0, aunque despacio

**La idea clave:** Una función es integrable si su oscilación se puede encerrar en rectángulos de área total tan pequeña como se quiera.

### 09. El teorema fundamental del cálculo, con todas sus hipótesis

Las dos partes del teorema demostradas desde la definición, y lo que pasa cuando la función no es continua.

- Propiedades de la integral demostradas desde las sumas de Darboux
- La función área es Lipschitz y es derivable donde f es continua
- El teorema fundamental, primera y segunda parte
- Una derivada acotada que no es integrable Riemann (la función de Volterra)
- Integración por partes y cambio de variable, con sus hipótesis exactas
- Los teoremas del valor medio para integrales

**Laboratorios**

- Mete un salto en f y mira la función área: continua, pero con un pico en su derivada
- Mueve la partición y mira cómo la regla de Barrow sale de sumar el valor medio en cada pedazo
- Mueve dos puntos x e y y mira |F(x) − F(y)| quedarse debajo de M|x − y|: la función área es Lipschitz
- La función de Volterra por etapas: mira construirse el conjunto tipo Cantor de medida positiva y oscilar la derivada acotada
- Valor medio para integrales: con f continua mira aparecer el punto c donde f(c) es el promedio; mete un salto y mira que puede no existir

**Prácticas**

- Integra en SymPy la función signo en [−1, 2] y deriva la función área. Qué observar: que la función área es |x| − 1, continua en todas partes y no derivable justo en el salto

**La idea clave:** El teorema fundamental pide continuidad donde se deriva: sin ella, integrar y derivar dejan de ser inversas.

### 10. Integrales impropias: valor principal y convergencia condicional

Criterios finos de convergencia, el valor principal de Cauchy y la relación entre integrales y series.

- Las dos especies, con la definición por límites (el cálculo básico está en Cálculo en una variable)
- El criterio de Cauchy para integrales impropias
- Convergencia condicional: ∫₀^∞ sen x / x
- Criterios de Dirichlet y de Abel para integrales
- El valor principal de Cauchy
- Integrales y series: el criterio de la integral demostrado
- Integrales que dependen de un parámetro e intercambio de límites

**Laboratorios**

- Mueve el extremo superior de ∫₀ᴿ sen x / x y mira el área oscilar hacia π/2
- Valor principal: acerca los dos lados de la singularidad de 1/x al mismo ritmo y a ritmos distintos
- Lado a lado, ∫ sen x / x y ∫ |sen x| / x: mueve R y mira una estabilizarse y la otra crecer como ln R
- Mira las esquinas entre la escalera de Σ 1/k y la curva 1/x apilarse y su suma converger a la constante de Euler
- Mueve el parámetro t en ∫₀^∞ e^(−tx) sen x / x dx y mira la curva de valores, que en t = 0 da π/2

**Prácticas**

- Evalúa ∫₀^∞ sen x / x con `scipy.integrate.quad` usando el peso `weight='sin'` y sin él, y con SymPy. Qué observar: que la cuadratura ingenua protesta y que la exacta da π/2

**La idea clave:** Una integral impropia puede converger por cancelación aunque la integral del valor absoluto diverja.
