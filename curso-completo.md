# Cálculo en varias variables

> Curvas, campos escalares y vectoriales, derivadas parciales, gradiente, Taylor y extremos, funciones implícita e inversa, integrales múltiples, integrales de línea y de superficie, y los teoremas de Green, Stokes y Gauss.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-calculo-varias-variables/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Curvas y campos

Las funciones que salen de ℝ o llegan a ℝ, cómo se dibujan y qué significa que sean continuas.

### 01. Curvas en el plano y en el espacio

Funciones vectoriales de una variable: trayectoria, velocidad, recta tangente y longitud de arco.

- Funciones de ℝ en ℝ² y ℝ³: el movimiento de una partícula
- Rectas y planos en forma paramétrica
- Límite, continuidad y derivada de una función vectorial
- Vector velocidad y recta tangente
- Longitud de arco y reparametrización por longitud de arco
- Movimiento circular, parabólico y la hélice
- Curvatura y torsión están en Geometría diferencial

**Laboratorios**

- Mueve el parámetro t y mira la partícula recorrer la hélice con su vector velocidad
- Reparametriza la misma curva y mira cambiar la velocidad pero no el camino
- Arrastra el punto base y los vectores directores y mira cómo los parámetros s y t barren una recta o un plano
- Tiro parabólico: cambia el ángulo y la velocidad inicial y mira la trayectoria con los vectores velocidad y aceleración en cada instante
- Rueda un círculo y mira un punto de su borde dibujar la cicloide, con la velocidad que se anula en cada pico

**Prácticas**

- Calcula con SymPy la longitud de una vuelta de la hélice y de la cicloide, y dibújalas en GeoGebra 3D. Qué observar: que la longitud de la cicloide da un número exacto, 8 veces el radio

**La idea clave:** Una curva es un camino y una parametrización es una manera de recorrerlo.

### 02. Campos escalares: gráficas, curvas de nivel y continuidad

Funciones de ℝⁿ en ℝ: el relieve, sus curvas de nivel y el límite que depende del camino.

- Funciones de varias variables: dominio y rango
- La gráfica como superficie y el mapa de curvas de nivel
- Superficies de nivel en ℝ³
- Bolas, puntos interiores y frontera: lo necesario de la topología de ℝⁿ (el resto está en Topología)
- Límite a lo largo de una curva y límite en un punto
- Un límite que cambia con la dirección: xy/(x² + y²)
- Continuidad, límites iterados y continuidad uniforme

**Laboratorios**

- Levanta el mapa de curvas de nivel hasta convertirlo en el relieve 3D, y al revés
- Acércate al origen por rectas y parábolas en xy²/(x² + y⁴) y mira el límite cambiar según el camino
- Escribe una función y mira sombrearse su dominio en el plano, con los bordes incluidos o excluidos
- Mueve el valor c de x² + y² − z² = c y mira la superficie de nivel pasar de una hoja a dos atravesando el cono
- Límites iterados paso a paso en (x² − y²)/(x² + y²): primero en x y luego en y, y al revés, y mira dar 1 y −1

**Prácticas**

- Dibuja con `matplotlib` (`contour` y `plot_surface`) tres campos escalares del capítulo. Qué observar: que donde las curvas de nivel están juntas la superficie es empinada

**La idea clave:** En varias variables hay infinitos caminos para acercarse a un punto, y el límite tiene que dar lo mismo por todos.

## Parte 2 · Derivar en varias variables

La derivada como la mejor aproximación lineal, y lo que permite: planos tangentes, extremos y ecuaciones implícitas.

### 03. Derivadas parciales, direccionales y diferenciabilidad

Cuándo una función de varias variables tiene un plano tangente, y por qué las parciales no bastan.

- Derivadas parciales: congelar todas las variables menos una
- Derivadas direccionales
- Una función con todas las derivadas direccionales que no es continua
- Diferenciabilidad: la aproximación lineal y la matriz jacobiana
- Condición suficiente: parciales continuas
- Derivadas de orden superior y el teorema de Schwarz sobre las parciales cruzadas

**Laboratorios**

- Corta el relieve con un plano vertical en cualquier dirección y mira la pendiente de la curva que queda
- Haz zoom en un punto de la superficie: si es diferenciable, se vuelve un plano
- x²y/(x⁴ + y²) tiene todas las derivadas direccionales en el origen: acércate por la parábola y = x² y mira el valor quedarse en 1/2
- Aplica una función de ℝ² en ℝ² a un cuadradito y compara su imagen con el paralelogramo que da la matriz jacobiana
- Calcula las parciales cruzadas de xy(x² − y²)/(x² + y²) en el origen y mira que dan 1 y −1: la hipótesis de Schwarz que falla

**Prácticas**

- Con SymPy calcula las parciales de xy(x² − y²)/(x² + y²) y las cruzadas en el origen. Qué observar: que fₓᵧ(0,0) y fᵧₓ(0,0) dan distinto, y qué hipótesis de Schwarz falla

**La idea clave:** Diferenciable significa que, de cerca, la función es una transformación lineal.

### 04. El gradiente, el plano tangente y la regla de la cadena

La dirección de máximo crecimiento, el plano tangente a una superficie y cómo se deriva una composición.

- El gradiente y la derivada direccional como producto escalar
- Dirección de máximo crecimiento y perpendicular a las curvas de nivel
- Plano tangente a z = f(x, y) y a F(x, y, z) = 0
- La regla de la cadena como producto de matrices jacobianas
- Teorema del valor medio en varias variables
- Funciones homogéneas y la fórmula de Euler
- El descenso por gradiente: la idea que entrena los modelos de aprendizaje automático

**Laboratorios**

- Arrastra un punto sobre el mapa topográfico y mira el gradiente apuntar cuesta arriba, perpendicular a la curva de nivel
- Descenso por gradiente: elige el punto de partida y el tamaño del paso y mira la bola bajar o rebotar
- Arrastra un punto sobre z = f(x, y) y mira el plano tangente acompañarlo, con su ecuación actualizada
- Recorre una curva sobre un mapa de temperaturas y mira el cambio que sientes salir del gradiente por tu velocidad
- Escala un punto por λ y mira el valor de una función homogénea multiplicarse por λᵏ, y la fórmula de Euler cumplirse

**Prácticas**

- Programa en NumPy el descenso por gradiente sobre la función de Rosenbrock y compara con `scipy.optimize.minimize`. Qué observar: cómo el camino zigzaguea en el valle curvo y cuánto depende del paso

**La idea clave:** El gradiente apunta hacia donde la función crece más rápido y es perpendicular a sus curvas de nivel.

### 05. Fórmula de Taylor, extremos y multiplicadores de Lagrange

Clasificar puntos críticos con la matriz hessiana y optimizar con restricciones.

- La fórmula de Taylor de orden dos y la matriz hessiana
- Puntos críticos: máximos, mínimos y puntos de silla
- El criterio del hessiano en dos variables y su forma general con autovalores
- Extremos absolutos en regiones cerradas y acotadas
- Optimizar con restricciones: el método de los multiplicadores de Lagrange
- Por qué funciona: gradientes paralelos en el punto óptimo
- La programación lineal y no lineal está en Investigación de operaciones

**Laboratorios**

- Mueve los coeficientes de una forma cuadrática y mira la superficie pasar de cuenco a silla
- Lagrange en vivo: desliza la curva de nivel de f hasta que toque la restricción, con los dos gradientes dibujados
- Mueve el punto y compara la superficie con su paraboloide de Taylor de orden dos
- Clasificador de puntos críticos: escribe f y mira, paso a paso, los puntos críticos, la hessiana y sus autovalores
- Recorre el interior y el borde de un disco y mira competir los candidatos hasta elegir el máximo y el mínimo absolutos

**Prácticas**

- Encuentra y clasifica con SymPy los puntos críticos de x³ − 3xy² (la silla de mono) y de tres funciones más, calculando los autovalores del hessiano. Qué observar: qué pasa con el criterio cuando el hessiano es nulo

**La idea clave:** En un óptimo con restricción, el gradiente de la función es combinación de los gradientes de las restricciones.

### 06. Los teoremas de la función implícita y de la función inversa

Cuándo una ecuación define una función y cuándo un cambio de variables se puede deshacer.

- x² + y² = 1: una ecuación que define funciones a trozos
- Derivación implícita
- El teorema de la función implícita
- El teorema de la función inversa y el determinante jacobiano
- La demostración con el teorema del punto fijo de contracciones
- Superficies dadas en forma implícita y paramétrica

**Laboratorios**

- Mueve un punto sobre una curva F(x, y) = 0 y mira dónde se puede despejar y en función de x y dónde no
- Una transformación del plano deforma una cuadrícula: mira dónde el jacobiano se anula y la cuadrícula se pliega
- El folium de Descartes x³ + y³ = 3xy: mira el punto donde la curva se cruza consigo misma y el teorema de la función implícita no aplica
- Mira la iteración de punto fijo resolver f(x) = y paso a paso, en un entorno donde la jacobiana es invertible
- La esfera como ecuación y como parametrización: mueve θ y φ y mira la cuadrícula de parámetros cubrirla

**Prácticas**

- Con SymPy calcula dy/dx para el folio de Descartes por derivación implícita y dibújalo con `matplotlib.contour`. Qué observar: que los puntos donde ∂F/∂y = 0 son justo donde la curva tiene tangente vertical o se cruza

**La idea clave:** Si la derivada es invertible en un punto, la función también lo es cerca de ese punto.

## Parte 3 · Integrar en varias variables

Sumar sobre regiones del plano y del espacio, y elegir las coordenadas que las vuelven sencillas.

### 07. Integrales dobles y triples

Sumas de Riemann sobre rectángulos y cajas, el teorema de Fubini y los límites de integración en regiones no triviales.

- Sumas de Riemann en un rectángulo
- Condiciones de integrabilidad
- El teorema de Fubini: integrales iteradas
- Regiones generales: tipo I y tipo II
- Cambiar el orden de integración
- Integrales triples y volúmenes
- Áreas, masas, centros de masa y momentos de inercia

**Laboratorios**

- Rebana un sólido en x o en y y mira que el volumen es el mismo
- Dibuja una región y mira los límites de integración en los dos órdenes
- Refina la cuadrícula del rectángulo y mira las columnas aproximar el volumen bajo la superficie
- Integra e^(y²) en el triángulo en los dos órdenes y mira que en uno se traba y en el otro sale
- Gira una lámina alrededor de distintos ejes y compara su momento de inercia

**Prácticas**

- Calcula con `scipy.integrate.dblquad` y con SymPy la misma integral doble en los dos órdenes. Qué observar: que en un orden la primitiva no es elemental y en el otro sí

**La idea clave:** Una integral múltiple se calcula como integrales simples anidadas, y elegir el orden puede ser todo el problema.

### 08. Cambio de variables: polares, cilíndricas y esféricas

El jacobiano como factor de escala del área, y las coordenadas que simplifican cada región.

- El determinante jacobiano mide cuánto se estira el área
- Coordenadas polares
- La integral de Gauss: ∫ e^(−x²) dx = √π
- Coordenadas cilíndricas y esféricas
- El cambio de variables general
- Integrales múltiples impropias
- Derivar bajo el signo integral: la regla de Leibniz

**Laboratorios**

- Una cuadrícula polar se lleva a un rectángulo: mira cómo el área de cada celda crece con r
- El truco de Gauss: eleva la integral al cuadrado y mira la campana girar en coordenadas polares
- Mueve ρ, θ y φ y mira el punto y el ladrillo esférico de volumen ρ² sen φ dρ dθ dφ
- Elige la sustitución que convierte un paralelogramo en un rectángulo y mira el jacobiano calcularse paso a paso
- Mueve p en ∫∫ 1/(x² + y²)ᵖ fuera del disco unitario y mira la frontera entre convergencia y divergencia, distinta de la de una variable

**Prácticas**

- Calcula con SymPy el volumen de una esfera en esféricas y la integral de Gauss en polares, y verifica con Monte Carlo en NumPy. Qué observar: que el muestreo al azar se acerca al valor exacto con un error del orden de 1/√n

**La idea clave:** Al cambiar de coordenadas, el jacobiano es el precio de cambio entre áreas.

## Parte 4 · Análisis vectorial

Campos que circulan y fluyen, y los teoremas que relacionan el interior de una región con su borde.

### 09. Campos vectoriales: divergencia, rotacional y laplaciano

El viento sobre el mapa: cuánto se dispersa y cuánto gira, medido con derivadas.

- Campos vectoriales en el plano y en el espacio
- Líneas de flujo
- La divergencia: fuentes y sumideros
- El rotacional: cuánto gira el campo
- El laplaciano, y su forma en coordenadas esféricas
- Identidades: rot(grad f) = 0 y div(rot F) = 0

**Laboratorios**

- Suelta partículas en un campo vectorial que tú defines y mira las líneas de flujo
- Pon una ruedita de paletas en el campo y mira dónde gira: el rotacional a la vista
- Achica una cajita alrededor de un punto y mira el flujo neto dividido por su volumen tender a la divergencia
- Elige una f y suelta la ruedita en su campo gradiente: no gira en ningún punto, rot(grad f) = 0
- Lado a lado, el laplaciano de una función radial en cartesianas y en esféricas, término a término

**Prácticas**

- Dibuja con `matplotlib.quiver` y `streamplot` cinco campos del capítulo y calcula su divergencia y rotacional con `sympy.vector`. Qué observar: que donde la divergencia es positiva las líneas nacen y donde el rotacional es grande se enroscan

**La idea clave:** La divergencia mide cuánto sale de un punto y el rotacional cuánto gira alrededor de él.

### 10. Integrales de línea, potenciales e independencia del camino

El trabajo de una fuerza a lo largo de una curva, y cuándo solo depende de los extremos.

- Integral de línea de un campo escalar respecto de la longitud de arco
- Integral de línea de un campo vectorial: el trabajo
- Curvas rectificables y la independencia de la parametrización
- Campos conservativos y funciones potenciales
- Independencia del camino y el teorema fundamental para integrales de línea
- El campo que gira alrededor del origen: rotacional nulo sin potencial
- Ecuaciones exactas: la aplicación está en Ecuaciones diferenciales ordinarias

**Laboratorios**

- Dibuja dos caminos entre los mismos puntos y compara el trabajo en un campo conservativo y en uno que no lo es
- El campo que gira: da vueltas al origen y mira acumularse 2π en cada vuelta
- Pinta la densidad de un alambre curvo y mira su masa como integral respecto de la longitud de arco
- Parte el camino en segmentos y mira sumarse F·Δr en cada uno hasta dar el trabajo
- Busca el potencial paso a paso: integra P en x, deriva en y y ajusta, para un campo que tú das

**Prácticas**

- Calcula con SymPy la integral de línea de (−y, x)/(x² + y²) sobre circunferencias de varios radios. Qué observar: que siempre da 2π, aunque el rotacional sea cero

**La idea clave:** Un campo conservativo es un gradiente: su trabajo depende solo del punto de partida y del de llegada.

### 11. El teorema de Green

La circulación por el borde de una región plana es la suma del rotacional en su interior.

- Curvas cerradas simples y su orientación
- El teorema de Green, con demostración para regiones simples
- Regiones con agujeros
- Calcular áreas con una integral de línea: el planímetro
- La forma de flujo: divergencia en el plano
- Green y la condición para tener potencial en regiones simplemente conexas

**Laboratorios**

- Dibuja una región y mira las circulaciones de las celdas interiores cancelarse hasta dejar solo el borde
- El planímetro: recorre el borde de una figura y mira medirse su área
- Región con agujero: recorre el borde exterior en un sentido y el interior en el otro y mira que suman la integral del rotacional
- Mira el campo atravesar el borde de una región y compara el flujo neto con la divergencia acumulada adentro
- Predice si la circulación es positiva, negativa o cero mirando solo el campo, y compruébalo sumando el rotacional

**Prácticas**

- Calcula el área de un polígono con la fórmula del agrimensor (Green aplicado a un polígono) en NumPy y compara con la suma de las áreas de sus triángulos. Qué observar: que basta con las coordenadas de los vértices, en orden

**La idea clave:** Lo que gira dentro de una región se puede medir recorriendo solo su borde.

### 12. Integrales de superficie y los teoremas de Stokes y de Gauss

Superficies, flujo a través de ellas y los dos grandes teoremas del análisis vectorial.

- Superficies paramétricas e implícitas, y su vector normal
- Área de una superficie e integrales de superficie
- El flujo de un campo a través de una superficie orientada
- El teorema de Stokes: circulación por el borde y rotacional en la superficie
- El teorema de Gauss o de la divergencia
- Interpretación física: carga, fluidos y la ley de Gauss
- Una sola idea detrás de todo: ∫ de dω sobre la región es ∫ de ω sobre el borde (las formas diferenciales están en Geometría diferencial)

**Laboratorios**

- Infla una superficie con el mismo borde y mira que el flujo del rotacional no cambia
- Mueve una esfera dentro de un campo con una fuente y mira que el flujo solo cambia cuando la fuente entra o sale
- Arrastra la parametrización y mira el vector normal r_u × r_v; luego recorre la banda de Möbius y mira que no se deja orientar
- Gira un plano dentro de un campo uniforme y mira el flujo variar como el coseno del ángulo
- Aproxima una esfera con parches y mira la suma de áreas |r_u × r_v| Δu Δv acercarse a 4π

**Prácticas**

- Verifica con SymPy el teorema de la divergencia para F = (x, y, z) sobre la esfera unitaria, calculando las dos integrales. Qué observar: que las dos dan 4π y que una se calcula mucho más fácil que la otra

**La idea clave:** Green, Stokes y Gauss dicen lo mismo: integrar una derivada en una región es integrar la función en su borde.

---

# Curvas en el plano y en el espacio

*En la sierra de los Dos Cerros hay un sendero circular, el del mirador, que pasa por las dos cumbres. Una caminante lo recorre: en cada instante está en un punto del mapa, y su altura sube y baja. Esa descripción, un instante y un punto, es una función de una variable con valores en el plano o en el espacio. Este capítulo estudia esas funciones: cómo se derivan componente a componente, qué es su vector velocidad, cómo se mide la longitud del camino con una integral y por qué un mismo camino admite muchas maneras de recorrerlo. Termina con tres movimientos clásicos: el circular, el tiro parabólico y la hélice, más la cicloide que dibuja una rueda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Funciones de ℝ en ℝ² y ℝ³: el movimiento de una partícula

Este curso recorre un paisaje inventado, la **sierra de los Dos Cerros**. Su relieve es la función $h(x,y)=4-(x^2-1)^2-y^2$, con $x$ e $y$ en kilómetros hacia el este y el norte y la altura en hectómetros (cientos de metros). Tiene dos cumbres de 400 m, el **Cerro Oeste** en $(-1,0)$ y el **Cerro Este** en $(1,0)$, y entre ellas un collado de 300 m, **El Paso**, en el origen. El [capítulo 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html) estudia ese relieve como función de dos variables. Aquí empezamos por algo más sencillo: un camino.

El **sendero del mirador** es la circunferencia de radio 1 km con centro en El Paso. Pasa por las dos cumbres. Una caminante lo recorre en sentido antihorario, y en cada instante $t$ está en un punto $(x(t),y(t))$ del mapa. Esa regla, que a cada número le asigna un punto, es el objeto del capítulo.

> **Imagínalo así.** Piensa en el registro de un reloj con **GPS** (*Global Positioning System*, el sistema de posicionamiento por satélite): una lista de renglones, cada uno con una hora y una posición. Si el reloj anotara la posición en todos los instantes, no solo cada segundo, la lista sería una función del tiempo con valores en el mapa. Dos personas pueden dejar el mismo rastro en el mapa con registros muy distintos: una camina, la otra trota y se detiene a mirar el paisaje. El rastro es el camino; el registro es la manera de recorrerlo.

**Definición 1.1** (función vectorial y curva parametrizada). Sea $I\subseteq\mathbb R$ un intervalo. Una **función vectorial** (*vector-valued function*) de una variable es una función $\mathbf r:I\to\mathbb R^n$, $\mathbf r(t)=(x_1(t),\dots,x_n(t))$; las funciones reales $x_k$ son sus **componentes**. Si $\mathbf r$ es continua, se llama **curva parametrizada** (*parametrized curve*) o camino, $t$ es el **parámetro** y el conjunto imagen $\mathbf r(I)\subseteq\mathbb R^n$ es la **traza** o **trayectoria** (*trace*) de la curva.

El sendero es $\mathbf r(t)=(\cos t,\sin t)$ con $0\le t\le2\pi$: en $t=0$ la caminante está en el Cerro Este, en $t=\pi/2$ en el punto más al norte, $(0,1)$, y en $t=\pi$ en el Cerro Oeste. La función tiene dos componentes, $x(t)=\cos t$ e $y(t)=\sin t$, que son funciones de una variable como las del curso de [Cálculo](https://aaramirez.github.io/mate-calculo/). La figura muestra las tres piezas a la vez.

*Diagrama: **Una función vectorial: parámetro, punto y componentes.** Cada instante del intervalo $[0,2\pi]$ va a un punto de la circunferencia; a la derecha, las componentes $x(t)=\cos t$ e $y(t)=\sin t$ como gráficas de una variable, con los mismos instantes marcados en el mismo color. La traza (la circunferencia) no muestra el tiempo; las componentes sí.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-1))

Una curva y una función de dos variables se pueden combinar. Si la caminante está en $\mathbf r(t)$, su altura es $h(\mathbf r(t))$, una función de $t$ sola:

$$
h(\cos t,\sin t)=4-(\cos^2t-1)^2-\sin^2t=4-\sin^2t-\sin^4t .\tag{1.1}
$$

La altura vale 4 en $t=0$ y $t=\pi$, las cumbres, y baja a 2 en $t=\pi/2$ y $3\pi/2$: en los puntos más al norte y más al sur del sendero la caminante está a 200 m. La composición de un campo con una curva será la puerta de la regla de la cadena del [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html).

*Diagrama: **El sendero del mirador sobre la sierra.** A la izquierda, el mapa de curvas de nivel de la sierra con el sendero en naranja y el sentido en que crece $t$; la curva de nivel 3, en azul grueso, es un ocho que se cruza en El Paso. A la derecha, la altura a lo largo del sendero, [(1.1)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-altura-sendero): dos cumbres de 4 hm y dos mínimos de 2 hm.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-2))

Al sumarle la altura como tercera coordenada, $\mathbf c(t)=(\cos t,\sin t,4-\sin^2t-\sin^4t)$ es una curva en el espacio que va pegada al relieve: el sendero «de verdad», con sus subidas y bajadas. Otra curva en el espacio, que vuelve en todo el capítulo, es la **hélice** (*helix*)

$$
\mathbf r(t)=(4\cos t,\;4\sin t,\;3t),\tag{1.2}
$$

el camino de un punto que gira alrededor del eje $z$ a distancia 4 mientras sube a ritmo constante, como una rampa en espiral de un estacionamiento. En una vuelta, de $t=0$ a $t=2\pi$, sube $6\pi$.

> **Laboratorio interactivo: Mueve el parámetro t y mira la partícula recorrer la hélice con su vector velocidad**
>
> Mueve $t$ entre $0$ y $2\pi$ o pulsa «Animar». La partícula naranja está en $\mathbf r(t)$ y la flecha es su velocidad $\mathbf r'(t)$, que se estudia en la sección 4. El tramo morado es lo ya recorrido, y la sombra punteada en el piso es la circunferencia de radio 4. La lectura da la posición, la velocidad, la rapidez (siempre 5) y el camino recorrido. Gira la vista arrastrando con el ratón o con el dedo.
>
> Mueve t o pulsa «Animar». Arrastra sobre la figura (también con el dedo) para girar la vista, o usa el deslizador «Girar la vista». La velocidad se dibuja a la mitad de su tamaño.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-lab-1

La traza no determina la parametrización. La circunferencia unidad es la traza de $(\cos t,\sin t)$ con $t\in[0,2\pi]$, de $(\cos 2t,\sin 2t)$ con $t\in[0,\pi]$ (el doble de rápido), de $(\cos t^2,\sin t^2)$ con $t\in[0,\sqrt{2\pi}]$ (cada vez más rápido) y de $(\cos t,-\sin t)$ (al revés). Incluso $(\cos 2t,\sin2t)$ con $t\in[0,2\pi]$ tiene la misma traza, pero la recorre dos veces. Lo que comparten las parametrizaciones «buenas» de un mismo camino, y lo que puede cambiar, se precisa en la sección 5 con la noción de reparametrización.

*Diagrama: **El mismo camino, dos maneras de recorrerlo.** Un cuarto de circunferencia recorrido con $\mathbf r(t)=(\cos t,\sin t)$ y con $\boldsymbol\rho(u)=(\cos u^2,\sin u^2)$. En los dos dibujos hay siete instantes igualmente espaciados: a la izquierda los puntos quedan a la misma distancia y las velocidades miden lo mismo; a la derecha se separan, y la velocidad crece desde cero.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-3))

> **Laboratorio interactivo: Reparametriza la misma curva y mira cambiar la velocidad pero no el camino**
>
> Elige el camino (el sendero o una elipse) y la manera de recorrerlo, $t=\varphi(u)$ con $u\in[0,1]$. Las once marcas moradas están en $u=0;\,0{,}1;\dots;1$: donde se juntan, el punto va lento. Abajo, la distancia recorrida contra $u$: cada parametrización da una curva distinta, pero todas llegan a la misma longitud total. La opción «por longitud de arco» reparte las marcas a la misma distancia sobre el camino.
>
> Cambia la manera de recorrer el camino y mira las once marcas: donde quedan juntas, el punto va lento; donde se separan, va rápido. El dibujo del camino no cambia nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-lab-2

## Rectas y planos en forma paramétrica

Las curvas más simples son las rectas. Una recta queda determinada por un punto $P$ y una dirección $\mathbf v\ne\mathbf 0$, y sus puntos son los que se alcanzan desde $P$ avanzando un múltiplo de $\mathbf v$:

$$
\mathbf r(t)=P+t\,\mathbf v,\qquad t\in\mathbb R .\tag{1.3}
$$

Con $P=(1,0,2)$ y $\mathbf v=(2,-1,1)$, las ecuaciones paramétricas son $x=1+2t$, $y=-t$, $z=2+t$. El parámetro $t$ cuenta cuántas veces se avanzó $\mathbf v$: $t=1$ da $(3,-1,3)$ y $t=-1$ da $(-1,1,1)$. El segmento de $A$ a $B$ es el caso $\mathbf r(t)=A+t(B-A)$ con $t\in[0,1]$, que sale de $A$ en $t=0$ y llega a $B$ en $t=1$. La recta y el plano en el plano cartesiano están en el [capítulo 1 de Geometría](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html); aquí interesa su forma como función del parámetro.

Un plano necesita dos parámetros. Si $\mathbf u$ y $\mathbf v$ no son paralelos, los puntos $P+s\,\mathbf u+t\,\mathbf v$ con $s,t\in\mathbb R$ barren un plano: $s$ avanza en la dirección de $\mathbf u$ y $t$ en la de $\mathbf v$, como las coordenadas de una cuadrícula oblicua. El producto vectorial $\mathbf n=\mathbf u\times\mathbf v$ es perpendicular a los dos y da la ecuación cartesiana $\mathbf n\cdot(X-P)=0$ (el producto vectorial está en el [capítulo 6 de Geometría](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)).

**Ejemplo 1.2** (el plano por tres puntos). Por $A=(1,0,0)$, $B=(0,2,0)$ y $C=(0,0,3)$ pasa el plano $A+s\,\mathbf u+t\,\mathbf v$ con $\mathbf u=B-A=(-1,2,0)$ y $\mathbf v=C-A=(-1,0,3)$. La normal es $\mathbf u\times\mathbf v=(2\cdot3-0\cdot0,\;0\cdot(-1)-(-1)\cdot3,\;(-1)\cdot0-2\cdot(-1))=(6,3,2)$, y la ecuación, $6(x-1)+3y+2z=0$, es decir, $6x+3y+2z=6$. Los tres puntos la cumplen. ¿Dónde corta este plano a la recta $(1+2t,-t,2+t)$? Sustituyendo: $6+12t-3t+4+2t=6$, así que $t=-4/11$ y el punto es $(3/11,4/11,18/11)$.

*Diagrama: **Rectas y planos: un punto más vectores por parámetros.** A la izquierda, la recta $P+t\,\mathbf v$ con $P=(1,0,2)$ y $\mathbf v=(2,-1,1)$, con los puntos de $t=-1,0,1,2$. A la derecha, el plano por $A$, $B$ y $C$ con la cuadrícula de líneas de $s$ constante y de $t$ constante, los vectores $\mathbf u$ y $\mathbf v$ y la normal $(6,3,2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-4))

La parametrización del plano es una función de $\mathbb R^2$ en $\mathbb R^3$: la primera **superficie parametrizada** del curso. El [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) parametriza la esfera de la misma manera, con dos ángulos en lugar de $s$ y $t$.

> **Laboratorio interactivo: Arrastra el punto base y los vectores directores y mira cómo los parámetros s y t barren una recta o un plano**
>
> Elige recta o plano, y arrastra el punto naranja $P$ o las puntas de $\mathbf u$ (verde) y $\mathbf v$ (morado); la altura se cambia con «componente z». El punto azul es $P+s\,\mathbf u+t\,\mathbf v$: mueve $s$ y $t$, o pulsa «Barrer». La lectura da las ecuaciones paramétricas, la normal y la ecuación cartesiana. Con «Poner v paralelo a u» la normal se anula y el plano se derrumba en una recta.
>
> Arrastra el punto naranja o las puntas de u y v (se mueven en horizontal; la altura se cambia con «componente z»). Arrastra en un lugar vacío para girar la vista. «Barrer» mueve s y t para que veas cómo el punto azul recorre la recta o el plano.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-lab-3

## Límite, continuidad y derivada de una función vectorial

Para hablar de velocidad hace falta un límite, y para un límite hace falta medir distancias. En $\mathbb R^n$ se usa la **norma euclídea** $\|\mathbf x\|=\sqrt{x_1^2+\dots+x_n^2}$, y la distancia entre $\mathbf x$ e $\mathbf y$ es $\|\mathbf x-\mathbf y\|$.

**Definición 1.3** (límite y continuidad de una función vectorial). Sea $\mathbf r:I\to\mathbb R^n$ y $t_0$ un punto de $I$ o un extremo de $I$. Se dice que $\lim_{t\to t_0}\mathbf r(t)=\mathbf L$ si para todo $\varepsilon>0$ existe $\delta>0$ tal que $\|\mathbf r(t)-\mathbf L\|<\varepsilon$ siempre que $t\in I$ y $0<|t-t_0|<\delta$. La función es **continua** en $t_0\in I$ si $\lim_{t\to t_0}\mathbf r(t)=\mathbf r(t_0)$.

Es la definición de límite del [curso de Cálculo](https://aaramirez.github.io/mate-calculo/02-limites.html) con la norma en lugar del valor absoluto. No hace falta aprender nada nuevo para calcularlo, porque se reduce a las componentes.

**Teorema 1.4** (límite componente a componente). $\lim_{t\to t_0}\mathbf r(t)=\mathbf L=(L_1,\dots,L_n)$ si y solo si $\lim_{t\to t_0}x_k(t)=L_k$ para cada $k=1,\dots,n$. En particular, $\mathbf r$ es continua si y solo si lo son todas sus componentes.

La idea: una componente no puede estar lejos si el vector está cerca, y el vector no puede estar lejos si todas las componentes están cerca.

**Demostración · [Teorema 1.4](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-componentes).** Para todo $\mathbf x\in\mathbb R^n$ y todo $k$,

$$
|x_k|\le\|\mathbf x\|\le|x_1|+\dots+|x_n| ,\tag{1.4}
$$

la primera porque $x_k^2\le x_1^2+\dots+x_n^2$ y la segunda porque, al elevar al cuadrado, el lado derecho tiene todos los $x_k^2$ más productos dobles no negativos. Si $\mathbf r(t)\to\mathbf L$, dado $\varepsilon$ se toma el $\delta$ de la definición, y $|x_k(t)-L_k|\le\|\mathbf r(t)-\mathbf L\|<\varepsilon$. Recíprocamente, si cada $x_k(t)\to L_k$, dado $\varepsilon$ se elige $\delta_k$ con $|x_k(t)-L_k|<\varepsilon/n$ y $\delta=\min_k\delta_k$; entonces $\|\mathbf r(t)-\mathbf L\|\le\sum_k|x_k(t)-L_k|<\varepsilon$. $\blacksquare$

∎

**Definición 1.5** (derivada de una función vectorial). La **derivada** de $\mathbf r$ en $t$ es el vector

$$
\mathbf r'(t)=\lim_{h\to0}\frac{\mathbf r(t+h)-\mathbf r(t)}{h},\tag{1.5}
$$

si el límite existe. Por [Teorema 1.4](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-componentes), existe si y solo si existen las derivadas de las componentes, y $\mathbf r'(t)=(x_1'(t),\dots,x_n'(t))$. Se dice que $\mathbf r$ es **de clase $C^1$** si es derivable y $\mathbf r'$ es continua.

El numerador de [(1.5)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-derivada) es el vector que va de $\mathbf r(t)$ a $\mathbf r(t+h)$, una cuerda de la curva. Al dividir por $h$ y achicar $h$, esa cuerda reescalada gira hasta quedar tangente.

*Diagrama: **El cociente de diferencias se vuelve el vector tangente.** Sobre la parábola $\mathbf r(t)=(t,t^2)$, desde $\mathbf r(1/2)$ salen los vectores $[\mathbf r(1/2+h)-\mathbf r(1/2)]/h$ para $h=1$, $1/2$ y $1/4$. Valen $(1,2)$, $(1;\,1{,}5)$ y $(1;\,1{,}25)$, y se acercan a $\mathbf r'(1/2)=(1,1)$, en naranja.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-5))

Las reglas de derivación pasan a las funciones vectoriales con una precaución: hay tres productos (por un escalar, escalar entre vectores y vectorial), y cada uno tiene su regla.

**Proposición 1.6** (reglas de derivación). Sean $\mathbf r,\mathbf s:I\to\mathbb R^n$ y $\varphi:I\to\mathbb R$ derivables. Entonces **(a)** $(\mathbf r+\mathbf s)'=\mathbf r'+\mathbf s'$; **(b)** $(\varphi\,\mathbf r)'=\varphi'\,\mathbf r+\varphi\,\mathbf r'$; **(c)** $(\mathbf r\cdot\mathbf s)'=\mathbf r'\cdot\mathbf s+\mathbf r\cdot\mathbf s'$; **(d)** si $n=3$, $(\mathbf r\times\mathbf s)'=\mathbf r'\times\mathbf s+\mathbf r\times\mathbf s'$, en ese orden; **(e)** si $\varphi:J\to I$ es derivable, $(\mathbf r\circ\varphi)'(u)=\varphi'(u)\,\mathbf r'(\varphi(u))$.

**Demostración · [Proposición 1.6](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-reglas).** Todas se reducen a las componentes y a las reglas de una variable. Para (c), $\mathbf r\cdot\mathbf s=\sum_kx_ky_k$, y la regla del producto da $\sum_k(x_k'y_k+x_ky_k')=\mathbf r'\cdot\mathbf s+\mathbf r\cdot\mathbf s'$. Para (d), la primera componente de $\mathbf r\times\mathbf s$ es $x_2y_3-x_3y_2$, cuya derivada es $(x_2'y_3-x_3'y_2)+(x_2y_3'-x_3y_2')$, la primera componente de $\mathbf r'\times\mathbf s+\mathbf r\times\mathbf s'$; las otras dos son iguales. El orden importa porque $\mathbf a\times\mathbf b=-\mathbf b\times\mathbf a$. Para (e), cada componente cumple la regla de la cadena de una variable, $(x_k\circ\varphi)'=\varphi'\cdot(x_k'\circ\varphi)$. La (a) y la (b) son iguales. $\blacksquare$

∎

**Corolario 1.7** (norma constante, derivada perpendicular). Si $\mathbf r$ es derivable y $\|\mathbf r(t)\|$ es constante, entonces $\mathbf r(t)\cdot\mathbf r'(t)=0$ para todo $t$.

**Demostración · [Corolario 1.7](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-norma-constante).** $\mathbf r\cdot\mathbf r=\|\mathbf r\|^2$ es constante, así que su derivada es cero. Por la regla (c), $0=\mathbf r'\cdot\mathbf r+\mathbf r\cdot\mathbf r'=2\,\mathbf r\cdot\mathbf r'$. $\blacksquare$

∎

Una partícula que se mueve sobre una esfera centrada en el origen tiene siempre la velocidad perpendicular al radio. En el sendero, $\mathbf r(t)=(\cos t,\sin t)$ y $\mathbf r'(t)=(-\sin t,\cos t)$, y su producto escalar es $-\cos t\sin t+\sin t\cos t=0$.

La integral también se calcula componente a componente: $\int_a^b\mathbf r(t)\,dt=\bigl(\int_a^bx_1,\dots,\int_a^bx_n\bigr)$. Con ella vale el teorema fundamental, $\int_a^b\mathbf r'(t)\,dt=\mathbf r(b)-\mathbf r(a)$, y una desigualdad que se usa en la sección 5.

**Lema 1.8** (la norma de la integral). Si $\mathbf r:[a,b]\to\mathbb R^n$ es continua, $\displaystyle\Bigl\|\int_a^b\mathbf r(t)\,dt\Bigr\|\le\int_a^b\|\mathbf r(t)\|\,dt$.

**Demostración · [Lema 1.8](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-desigualdad-integral).** Sea $\mathbf v=\int_a^b\mathbf r(t)\,dt$. Si $\mathbf v=\mathbf 0$ no hay nada que probar. Si no, como el producto escalar por un vector fijo pasa adentro de la integral (es lineal en cada componente),

$$
\|\mathbf v\|^2=\mathbf v\cdot\mathbf v=\int_a^b\mathbf v\cdot\mathbf r(t)\,dt\le\int_a^b\|\mathbf v\|\,\|\mathbf r(t)\|\,dt=\|\mathbf v\|\int_a^b\|\mathbf r(t)\|\,dt,
$$

por la desigualdad de Cauchy-Schwarz. Se divide entre $\|\mathbf v\|>0$. $\blacksquare$

∎

**Observación 1.9** (no hay valor medio para curvas). El [teorema del valor medio](https://aaramirez.github.io/mate-calculo/05-valor-medio.html) falla para funciones vectoriales. En el sendero, $\mathbf r(2\pi)-\mathbf r(0)=\mathbf 0$, pero $\mathbf r'(t)$ nunca es el vector cero: no existe $c$ con $\mathbf r(2\pi)-\mathbf r(0)=2\pi\,\mathbf r'(c)$. Lo que sí sobrevive es la desigualdad: por el lema, $\|\mathbf r(b)-\mathbf r(a)\|\le(b-a)\max_{[a,b]}\|\mathbf r'\|$ si $\mathbf r$ es $C^1$. El [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) vuelve sobre esto para funciones de varias variables con valores reales, donde el teorema sí vale.

## Vector velocidad y recta tangente

Si $\mathbf r(t)$ es la posición de una partícula en el instante $t$, el cociente $[\mathbf r(t+h)-\mathbf r(t)]/h$ es su desplazamiento por unidad de tiempo, y su límite $\mathbf r'(t)$ es la **velocidad** (*velocity*). Su norma $\|\mathbf r'(t)\|$ es la **rapidez** (*speed*), lo que marca el velocímetro, y $\mathbf r''(t)$ es la **aceleración** (*acceleration*). La velocidad tiene dirección; la rapidez es un número.

La caminante del sendero anda a 4 km/h. Con $t$ en horas, su posición es $\mathbf r(t)=(\cos4t,\sin4t)$, su velocidad $\mathbf r'(t)=4(-\sin4t,\cos4t)$ y su rapidez $\|\mathbf r'(t)\|=4$. Una vuelta completa, de 2π km, le toma $2\pi/4\approx1{,}571$ h, unos 94 minutos.

**Definición 1.10** (curva regular y recta tangente). Una curva $\mathbf r:I\to\mathbb R^n$ de clase $C^1$ es **regular** (*regular curve*) si $\mathbf r'(t)\ne\mathbf 0$ para todo $t\in I$. En un punto donde $\mathbf r'(t_0)\ne\mathbf 0$, la **recta tangente** es

$$
L(\lambda)=\mathbf r(t_0)+\lambda\,\mathbf r'(t_0),\qquad\lambda\in\mathbb R,\tag{1.6}
$$

y el **vector tangente unitario** es $\mathbf T(t_0)=\mathbf r'(t_0)/\|\mathbf r'(t_0)\|$.

**Ejemplo 1.11** (tangente a una elipse y a la hélice). La elipse $\mathbf r(t)=(2\cos t,\sin t)$ tiene $\mathbf r'(t)=(-2\sin t,\cos t)$. En $t=\pi/4$: $\mathbf r=(\sqrt2,\tfrac{\sqrt2}{2})$ y $\mathbf r'=(-\sqrt2,\tfrac{\sqrt2}{2})$, así que la tangente es $(\sqrt2-\sqrt2\lambda,\;\tfrac{\sqrt2}{2}+\tfrac{\sqrt2}{2}\lambda)$. Al eliminar $\lambda$ queda $x+2y=2\sqrt2$, que es la recta tangente de la [geometría de las cónicas](https://aaramirez.github.io/mate-geometria/04-conicas.html). En la hélice [(1.2)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-helice), $\mathbf r'(t)=(-4\sin t,4\cos t,3)$; en $t=0$, la tangente es $(4,\,4\lambda,\,3\lambda)$, una recta que sale del punto $(4,0,0)$ hacia arriba y hacia el eje $y$.

*Diagrama: **Velocidad y recta tangente, y cuándo la velocidad se anula.** A la izquierda, la elipse con el vector $\mathbf r'(\pi/4)$ y la recta tangente punteada. A la derecha, $\mathbf r(t)=(t^2,t^3)$: las velocidades se achican al acercarse al origen, $\mathbf r'(0)=(0,0)$ y la traza tiene una **cúspide** (*cusp*).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-6))

La regularidad es una propiedad de la parametrización, no solo de la traza. La curva $(t^2,t^3)$ no es regular en $t=0$, y su traza tiene ahí una punta. Pero $(t^3,t^3)$ tampoco es regular en $0$ y su traza es la recta $y=x$, sin punta: el punto simplemente se detiene un instante. Lo que garantiza la regularidad es lo contrario: si $\mathbf r'(t_0)\ne\mathbf 0$, cerca de $t_0$ la traza es suave, sin puntas, y tiene la recta tangente [(1.6)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-tangente).

## Longitud de arco y reparametrización por longitud de arco

El reloj con GPS calcula la distancia recorrida sumando las distancias en línea recta entre posiciones consecutivas: aproxima el camino por una **poligonal** (*polygonal path*) inscrita. Si la curva es razonable, agregar vértices alarga la poligonal y la acerca al camino; la longitud del camino es el valor al que tienden esas sumas.

**Definición 1.12** (longitud de una curva). Sea $\mathbf r:[a,b]\to\mathbb R^n$ continua. A cada partición $P=\{a=t_0<t_1<\dots<t_m=b\}$ le corresponde la poligonal de longitud $\ell(P)=\sum_{i=1}^m\|\mathbf r(t_i)-\mathbf r(t_{i-1})\|$. La **longitud** de la curva es $L=\sup_P\ell(P)$, y la curva es **rectificable** (*rectifiable*) si ese supremo es finito.

Al agregar un punto a una partición, la poligonal no se acorta, por la desigualdad triangular: el lado que se parte en dos se reemplaza por dos lados cuya suma es mayor o igual. Por eso la longitud es un supremo y no un mínimo.

*Diagrama: **La longitud como límite de poligonales inscritas.** La circunferencia unidad con polígonos inscritos de 4, 8 y 16 lados, de longitudes $5{,}657$, $6{,}123$ y $6{,}243$. Se acercan a $2\pi\approx6{,}283$ por debajo: cada cuerda es más corta que su arco.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-7))

**Teorema 1.13** (longitud de una curva C¹). Si $\mathbf r:[a,b]\to\mathbb R^n$ es de clase $C^1$, la curva es rectificable y

$$
L=\int_a^b\|\mathbf r'(t)\|\,dt .\tag{1.7}
$$

La idea: en cada tramo corto la velocidad casi no cambia, así que el tramo se parece a un segmento recorrido a rapidez constante, de longitud rapidez por tiempo.

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-longitud-integral).** *Cada poligonal es a lo sumo la integral.* Por el teorema fundamental y [Lema 1.8](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-desigualdad-integral), para cada tramo

$$
\|\mathbf r(t_i)-\mathbf r(t_{i-1})\|=\Bigl\|\int_{t_{i-1}}^{t_i}\mathbf r'(t)\,dt\Bigr\|\le\int_{t_{i-1}}^{t_i}\|\mathbf r'(t)\|\,dt,
$$

y al sumar, $\ell(P)\le\int_a^b\|\mathbf r'\|$. Así $L\le\int_a^b\|\mathbf r'\|<\infty$.

*La integral es a lo sumo $L$.* Sea $\varepsilon>0$. Como $\mathbf r'$ es continua en el compacto $[a,b]$, es uniformemente continua (por [Teorema 1.4](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-componentes), basta aplicarlo a cada componente; la continuidad uniforme está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html)): existe $\delta$ con $\|\mathbf r'(t)-\mathbf r'(s)\|<\varepsilon$ si $|t-s|<\delta$. Se toma una partición con todos los tramos más cortos que $\delta$ y se llama $\Delta_i=t_i-t_{i-1}$. En el tramo $i$, $\|\mathbf r'(t)\|\le\|\mathbf r'(t_i)\|+\varepsilon$, y

$$
\|\mathbf r'(t_i)\|\,\Delta_i=\Bigl\|\int_{t_{i-1}}^{t_i}\mathbf r'(t_i)\,dt\Bigr\|\le\Bigl\|\int_{t_{i-1}}^{t_i}\mathbf r'(t)\,dt\Bigr\|+\int_{t_{i-1}}^{t_i}\|\mathbf r'(t_i)-\mathbf r'(t)\|\,dt\le\|\mathbf r(t_i)-\mathbf r(t_{i-1})\|+\varepsilon\Delta_i .
$$

Juntando, $\int_{t_{i-1}}^{t_i}\|\mathbf r'\|\le\|\mathbf r(t_i)-\mathbf r(t_{i-1})\|+2\varepsilon\Delta_i$, y al sumar, $\int_a^b\|\mathbf r'\|\le\ell(P)+2\varepsilon(b-a)\le L+2\varepsilon(b-a)$. Como $\varepsilon$ es arbitrario, $\int_a^b\|\mathbf r'\|\le L$. $\blacksquare$

∎

En el sendero, $\|\mathbf r'\|=1$ y $L=\int_0^{2\pi}1\,dt=2\pi$ km. En la hélice, $\|\mathbf r'(t)\|=\sqrt{16\sin^2t+16\cos^2t+9}=5$, y una vuelta mide $\int_0^{2\pi}5\,dt=10\pi\approx31{,}416$. La elipse $(2\cos t,\sin t)$ es más terca: $L=\int_0^{2\pi}\sqrt{4\sin^2t+\cos^2t}\,dt\approx9{,}688$, una integral sin primitiva elemental que solo se calcula numéricamente. La longitud de la gráfica de una función $y=f(x)$, del [curso de Cálculo](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html), es el caso $\mathbf r(x)=(x,f(x))$, con $\|\mathbf r'\|=\sqrt{1+f'(x)^2}$.

¿Cambia la longitud si el camino se recorre de otra manera? No, y eso confirma que la longitud es del camino y no de la parametrización.

**Definición 1.14** (reparametrización). Sea $\mathbf r:[a,b]\to\mathbb R^n$ una curva y $\varphi:[c,d]\to[a,b]$ biyectiva, de clase $C^1$ y con $\varphi'(u)\ne0$ en todo $u$. La curva $\boldsymbol\rho=\mathbf r\circ\varphi$ es una **reparametrización** (*reparametrization*) de $\mathbf r$. Si $\varphi'>0$ conserva la **orientación** (el sentido del recorrido); si $\varphi'<0$, la invierte.

**Proposición 1.15** (la longitud no depende de la parametrización). Si $\mathbf r$ es $C^1$ y $\boldsymbol\rho=\mathbf r\circ\varphi$ es una reparametrización, las dos curvas tienen la misma longitud.

**Demostración · [Proposición 1.15](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-longitud-invariante).** Si $\varphi'>0$, por la regla (e) y el cambio de variable $t=\varphi(u)$,

$$
\int_c^d\|\boldsymbol\rho'(u)\|\,du=\int_c^d\|\mathbf r'(\varphi(u))\|\,\varphi'(u)\,du=\int_a^b\|\mathbf r'(t)\|\,dt .
$$

Si $\varphi'<0$, $|\varphi'|=-\varphi'$, y el cambio de variable invierte los límites, lo que compensa el signo. $\blacksquare$

∎

Entre todas las maneras de recorrer un camino regular hay una privilegiada: la que avanza una unidad de longitud por unidad de parámetro.

**Teorema 1.16** (parametrización por longitud de arco). Sea $\mathbf r:[a,b]\to\mathbb R^n$ regular, de longitud $L$, y sea

$$
s(t)=\int_a^t\|\mathbf r'(u)\|\,du,\tag{1.8}
$$

la **función longitud de arco** (*arc length function*). Entonces $s:[a,b]\to[0,L]$ es biyectiva y $C^1$, con inversa $t(s)$ también $C^1$, y la curva $\tilde{\mathbf r}(s)=\mathbf r(t(s))$ cumple $\|\tilde{\mathbf r}'(s)\|=1$ para todo $s\in[0,L]$.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-por-arco).** Por el teorema fundamental del cálculo, $s'(t)=\|\mathbf r'(t)\|$, que es continua y positiva porque la curva es regular. Así $s$ es $C^1$ y estrictamente creciente, con $s(a)=0$ y $s(b)=L$, y es una biyección sobre $[0,L]$. Por el teorema de la [derivada de la inversa](https://aaramirez.github.io/mate-calculo/04-derivada.html), $t(s)$ es derivable con $t'(s)=1/s'(t(s))>0$, que es continua. Por la regla (e), $\tilde{\mathbf r}'(s)=t'(s)\,\mathbf r'(t(s))=\mathbf r'(t(s))/\|\mathbf r'(t(s))\|$, un vector unitario. $\blacksquare$

∎

En la hélice, $s(t)=5t$, así que $t=s/5$ y

$$
\tilde{\mathbf r}(s)=\Bigl(4\cos\frac s5,\;4\sin\frac s5,\;\frac{3s}{5}\Bigr),\qquad 0\le s\le10\pi .
$$

Ahora el parámetro dice cuánto camino se lleva: en $s=10\pi$ se completó una vuelta. En el sendero el parámetro original ya era la longitud de arco, porque la rapidez es 1. En la elipse, en cambio, $s(t)$ es una integral elíptica que no se invierte con fórmulas; el laboratorio 2 la invierte con una tabla numérica.

*Diagrama: **Reparametrizar por longitud de arco, paso a paso.** Primero se comprueba que la curva es $C^1$ y regular (si no, se parte en tramos regulares). Luego se calcula $s(t)$, se invierte para obtener $t(s)$ y se compone. A la derecha, la hélice como ejemplo: rapidez 5, $s=5t$ y una vuelta de longitud $10\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-8))

> **En la práctica.** **La distancia que marca el GPS es una poligonal.** Un reloj o un teléfono anotan la posición cada uno o pocos segundos, y la aplicación suma las distancias entre puntos consecutivos: calcula $\ell(P)$ para una partición fija. Por eso dos aplicaciones pueden dar distancias distintas para el mismo paseo. Si muestrean menos a menudo, recortan las curvas y la poligonal queda por debajo; si el error de cada posición es grande, el zigzag del ruido la alarga. La parametrización por longitud de arco también se usa en los motores de videojuegos y en los programas de animación: para que una cámara recorra una trayectoria a velocidad constante, el programa tabula $s(t)$ y lo invierte numéricamente, como el laboratorio 2.

## Movimiento circular, parabólico y la hélice

Tres movimientos clásicos salen de unas pocas derivadas.

**Movimiento circular uniforme.** Una partícula que gira en una circunferencia de radio $R$ con velocidad angular constante $\omega$ (radianes por unidad de tiempo) tiene posición $\mathbf r(t)=R(\cos\omega t,\sin\omega t)$, velocidad $\mathbf r'(t)=R\omega(-\sin\omega t,\cos\omega t)$ y aceleración $\mathbf r''(t)=-\omega^2\,\mathbf r(t)$. La rapidez es $R\omega$, la velocidad es perpendicular al radio ([Corolario 1.7](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-norma-constante)) y la aceleración apunta al centro con módulo $\omega^2R$: es la **aceleración centrípeta** (*centripetal acceleration*). Para la caminante, $R=1$ km y $\omega=4$ rad/h, y su aceleración, pequeñísima, es de 16 km/h² hacia El Paso. Aunque la rapidez sea constante, hay aceleración, porque la dirección de la velocidad cambia.

**Tiro parabólico.** Un proyectil lanzado desde el origen con rapidez $v_0$ y ángulo $\alpha$, sin rozamiento, tiene aceleración constante $\mathbf r''(t)=(0,-g)$, con $g=9{,}8$ m/s². Integrando dos veces, componente a componente, con $\mathbf r'(0)=v_0(\cos\alpha,\sin\alpha)$ y $\mathbf r(0)=\mathbf 0$:

$$
\mathbf r(t)=\Bigl(v_0\cos\alpha\;t,\;\;v_0\sin\alpha\;t-\tfrac12gt^2\Bigr).\tag{1.9}
$$

Al despejar $t$ de la primera componente y sustituir en la segunda, $y=x\tan\alpha-\dfrac{g\,x^2}{2v_0^2\cos^2\alpha}$: la traza es una parábola. El proyectil vuelve al suelo en $T=2v_0\sin\alpha/g$, a la distancia $v_0^2\sin(2\alpha)/g$, que es máxima en $\alpha=45^\circ$; ángulos complementarios dan el mismo alcance. Con $v_0=20$ m/s y $\alpha=45^\circ$, el vuelo dura $2{,}886$ s, el alcance es $40{,}82$ m y la altura máxima, $10{,}20$ m.

> **Laboratorio interactivo: Tiro parabólico: cambia el ángulo y la velocidad inicial y mira la trayectoria con los vectores velocidad y aceleración en cada instante**
>
> Mueve el ángulo, la velocidad inicial y el instante, o pulsa «Lanzar». La flecha naranja es la velocidad, siempre tangente a la parábola, y la verde la aceleración, la misma en todo el vuelo. La lectura da la posición, la velocidad y la rapidez en el instante, y el tiempo de vuelo, la altura máxima y el alcance. Marca «ángulo complementario» para ver otro tiro con el mismo alcance.
>
> Cambia el ángulo y la velocidad inicial, y mueve el instante o pulsa «Lanzar». La velocidad cambia de dirección y de tamaño; la aceleración es la misma flecha en todo el vuelo. La escala de los ejes se ajusta sola.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-lab-4

**La hélice.** La hélice [(1.2)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-helice) combina un movimiento circular en el plano $xy$ con uno uniforme en el eje $z$. Su aceleración, $\mathbf r''(t)=(-4\cos t,-4\sin t,0)$, es horizontal y apunta al eje: la parte vertical del movimiento no acelera. Que una vuelta mida $10\pi$ se ve sin integrales: al cortar el cilindro de radio 4 por una generatriz y extenderlo sobre la mesa, la hélice se vuelve la diagonal de un rectángulo de base $8\pi$ y altura $6\pi$.

*Diagrama: **Una vuelta de la hélice mide $10\pi$.** A la izquierda, la hélice enrollada en su cilindro. A la derecha, el cilindro desenrollado: la base es la circunferencia, $2\pi\cdot4=8\pi$, la altura es $6\pi$, y la hélice es la diagonal, de longitud $\sqrt{(8\pi)^2+(6\pi)^2}=10\pi$. Es el triángulo 3-4-5 multiplicado por $2\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-9))

**La cicloide.** Una rueda de radio $R$ rueda sin deslizar sobre el suelo. ¿Qué camino sigue un punto de su borde? Si la rueda giró un ángulo $t$, su centro avanzó la longitud de arco que tocó el suelo, $Rt$, y está en $(Rt,R)$. El punto, que empezó abajo tocando el suelo, giró $t$ en sentido horario alrededor del centro, así que está en

$$
\mathbf r(t)=(Rt,R)+R(-\sin t,-\cos t)=R\,(t-\sin t,\;1-\cos t).\tag{1.10}
$$

Esa curva es la **cicloide** (*cycloid*). Su velocidad es $\mathbf r'(t)=R(1-\cos t,\sin t)$ y su rapidez,

$$
\|\mathbf r'(t)\|=R\sqrt{2-2\cos t}=2R\,\Bigl|\sin\frac t2\Bigr| ,
$$

usando $1-\cos t=2\sin^2(t/2)$. La rapidez vale cero en $t=0,2\pi,4\pi,\dots$: cada vez que el punto toca el suelo, se detiene un instante, y la cicloide forma una cúspide. En lo alto, $t=\pi$, va a $2R$, el doble que el centro. La longitud de un arco es $\int_0^{2\pi}2R\sin(t/2)\,dt=\bigl[-4R\cos(t/2)\bigr]_0^{2\pi}=8R$: un número exacto, sin $\pi$, que encontró Christopher Wren en 1658.

*Diagrama: **Tres movimientos.** Circular uniforme: la velocidad es tangente y la aceleración apunta al centro. Tiro parabólico desde el origen con 20 m/s a 45°: la velocidad cambia y la aceleración es siempre $(0,-9{,}8)$. Cicloide: la velocidad se anula en las cúspides, donde el punto toca el suelo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-diagrama-10))

> **Laboratorio interactivo: Rueda un círculo y mira un punto de su borde dibujar la cicloide, con la velocidad que se anula en cada pico**
>
> Mueve el ángulo girado $t$ o pulsa «Rodar», y cambia el radio $R$. El punto rosa deja el rastro de la cicloide, y la flecha naranja es su velocidad, perpendicular al segmento punteado que lo une con el punto de contacto. En las cúspides ($t=2\pi$, $4\pi$) la flecha desaparece. La lectura da la rapidez $2R|\sin(t/2)|$ y el camino recorrido, que suma $8R$ por arco.
>
> Mueve t o pulsa «Rodar». Mira la flecha naranja cerca de t = 2π y de t = 4π: se achica hasta desaparecer. Arriba de la rueda el punto va al doble de rápido que el centro.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#01-lab-5

### Práctica (en la terminal): Las longitudes de la hélice y de la cicloide con SymPy, y las dos curvas en GeoGebra 3D

Vas a calcular con SymPy la longitud de una vuelta de la hélice y de un arco de la cicloide, y a comparar con poligonales inscritas. Necesitas Python 3.10 o más reciente. Todas las prácticas del curso usan la misma carpeta, `varias-variables`, con su entorno virtual; estos comandos la crean e instalan las bibliotecas.

```
# Windows
mkdir $HOME\varias-variables
cd $HOME\varias-variables
python -m venv .venv
.venv\Scripts\activate
pip install sympy numpy scipy matplotlib

# macOS y Linux
mkdir -p ~/varias-variables
cd ~/varias-variables
python3 -m venv .venv
source .venv/bin/activate
pip install sympy numpy scipy matplotlib
```

1. Guarda este programa como `longitudes.py` dentro de `varias-variables`.

```
"""Longitud de una vuelta de la hélice y de un arco de la cicloide con SymPy.

Uso: python longitudes.py
"""
import math

import sympy as sp

t = sp.symbols("t", real=True)
R = sp.symbols("R", positive=True)

# Hélice r(t) = (4 cos t, 4 sen t, 3t)
helice = (4 * sp.cos(t), 4 * sp.sin(t), 3 * t)
rapidez = sp.simplify(sp.sqrt(sum(sp.diff(c, t) ** 2 for c in helice)))
L = sp.integrate(rapidez, (t, 0, 2 * sp.pi))
print("Hélice (4 cos t, 4 sen t, 3t)")
print("  rapidez:", rapidez)
print("  una vuelta:", L, "=", sp.N(L, 8))

# Cicloide r(t) = R (t - sen t, 1 - cos t)
cicloide = (R * (t - sp.sin(t)), R * (1 - sp.cos(t)))
cuadrado = sp.simplify(sum(sp.diff(c, t) ** 2 for c in cicloide))
print("\nCicloide R (t - sen t, 1 - cos t)")
print("  rapidez al cuadrado:", cuadrado)
# 2 - 2 cos t = 4 sen^2(t/2), y en [0, 2 pi] el seno de t/2 no es negativo
print("  comprobación:", sp.simplify(cuadrado - (2 * R * sp.sin(t / 2)) ** 2))
L2 = sp.integrate(2 * R * sp.sin(t / 2), (t, 0, 2 * sp.pi))
print("  un arco:", L2)

# La poligonal inscrita en la hélice se acerca a 10 pi
print("\nPoligonales inscritas en una vuelta de la hélice:")
for n in (4, 10, 100, 1000):
    pts = [(4 * math.cos(2 * math.pi * k / n), 4 * math.sin(2 * math.pi * k / n), 6 * math.pi * k / n)
           for k in range(n + 1)]
    poli = sum(math.dist(pts[k], pts[k + 1]) for k in range(n))
    print(f"  {n:4d} lados: {poli:.6f}")
```

2. Córrelo:

```
# Windows
python longitudes.py

# macOS y Linux
python3 longitudes.py
```

En esta máquina, la salida fue:

```
Hélice (4 cos t, 4 sen t, 3t)
  rapidez: 5
  una vuelta: 10*pi = 31.415927

Cicloide R (t - sen t, 1 - cos t)
  rapidez al cuadrado: R**2*(2 - 2*cos(t))
  comprobación: 0
  un arco: 8*R

Poligonales inscritas en una vuelta de la hélice:
     4 lados: 29.450055
    10 lados: 31.087801
   100 lados: 31.412619
  1000 lados: 31.415893
```

3. Abre [GeoGebra 3D](https://www.geogebra.org/3d) en el navegador (no pide registro) y escribe en la barra de entrada, una por vez, `Curve(4cos(t), 4sin(t), 3t, t, 0, 2pi)` y `Curve(t - sin(t), 0, 1 - cos(t), t, 0, 4pi)`. La segunda es la cicloide de radio 1 dibujada en el plano $xz$. Gira la vista con el ratón o con el dedo.

**Qué observar:** SymPy da la rapidez constante 5 de la hélice y la vuelta de $10\pi$. Para la cicloide no simplifica la raíz por su cuenta: hay que darle la identidad $2-2\cos t=4\sin^2(t/2)$, y la comprobación da 0. Con ella, la longitud de un arco es exactamente $8R$, ocho veces el radio, sin $\pi$. Las poligonales se acercan a $10\pi$ desde abajo, como dice [Teorema 1.13](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-longitud-integral). En GeoGebra, mira la cicloide de perfil: las cúspides tocan el eje $x$ en $0$, $2\pi$ y $4\pi$.

## Curvatura y torsión están en Geometría diferencial

Con la parametrización por longitud de arco, el vector tangente $\mathbf T(s)=\tilde{\mathbf r}'(s)$ es unitario, y lo único que puede cambiar es su dirección. Qué tan rápido gira, $\|\mathbf T'(s)\|$, es la **curvatura** (*curvature*) de la curva; qué tan rápido se sale del plano en que gira es la **torsión** (*torsion*). Las rectas tienen curvatura cero, las circunferencias de radio $R$ tienen curvatura $1/R$ y las curvas planas tienen torsión cero. La hélice es la curva con curvatura y torsión constantes, las dos distintas de cero. Esas dos funciones, con el triedro de Frenet, determinan la forma de una curva salvo un movimiento rígido; su estudio es de [Geometría diferencial](https://aaramirez.github.io/mate-geometria-diferencial/temario.html). Las curvas de Bézier y los *splines* con que se dibujan fuentes tipográficas y trayectorias en los programas de diseño están en [Computación gráfica](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html).

## Ejercicios

**Ejercicio 1.1** ★☆☆. Parametriza el segmento de $A=(1,2,0)$ a $B=(3,-1,4)$ y encuentra el punto donde cruza el plano $z=2$.

**Pista.** Usa $A+t(B-A)$ con $t\in[0,1]$ y despeja $t$ de la tercera componente.

**Solución.** $\mathbf r(t)=(1+2t,\;2-3t,\;4t)$, $0\le t\le1$. La condición $4t=2$ da $t=1/2$, y el punto es $(2,\tfrac12,2)$, el punto medio del segmento.

**Ejercicio 1.2** ★☆☆. Para $\mathbf r(t)=(t,t^2,t^3)$, calcula $\mathbf r'(t)$, $\mathbf r''(t)$ y la recta tangente en $t=1$.

**Pista.** Deriva cada componente.

**Solución.** $\mathbf r'(t)=(1,2t,3t^2)$ y $\mathbf r''(t)=(0,2,6t)$. En $t=1$, $\mathbf r(1)=(1,1,1)$ y $\mathbf r'(1)=(1,2,3)$, así que la tangente es $(1+\lambda,\;1+2\lambda,\;1+3\lambda)$.

**Ejercicio 1.3** ★☆☆. La caminante recorre el sendero con $\mathbf r(t)=(\cos4t,\sin4t)$, $t$ en horas. ¿En qué instantes de la primera vuelta está a 2 hm de altura? Usa [(1.1)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-altura-sendero).

**Pista.** La altura $4-\sin^2\theta-\sin^4\theta$ vale 2 cuando $\sin^2\theta=1$, con $\theta=4t$.

**Solución.** $\sin^2(4t)=1$ cuando $4t=\pi/2$ o $3\pi/2$, es decir, $t=\pi/8\approx0{,}393$ h (unos 24 minutos) y $t=3\pi/8\approx1{,}178$ h (unos 71 minutos). Son los puntos $(0,1)$ y $(0,-1)$ del sendero.

**Ejercicio 1.4** ★★☆. Calcula la longitud de la curva $\mathbf r(t)=(t^2,t^3)$ entre $t=0$ y $t=1$. ¿Es regular en todo $[0,1]$? ¿Vale igual [(1.7)](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#eq:cv01-longitud)?

**Pista.** $\|\mathbf r'(t)\|=\sqrt{4t^2+9t^4}=t\sqrt{4+9t^2}$ para $t\ge0$; usa la sustitución $w=4+9t^2$.

**Solución.** $L=\int_0^1t\sqrt{4+9t^2}\,dt=\frac1{27}\bigl[(4+9t^2)^{3/2}\bigr]_0^1=\frac{13\sqrt{13}-8}{27}\approx1{,}440$. La curva no es regular en $t=0$, donde $\mathbf r'(0)=\mathbf 0$, pero sí es $C^1$, y [Teorema 1.13](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html#cv01-longitud-integral) solo pide eso: la fórmula vale.

**Ejercicio 1.5** ★★☆. Reparametriza por longitud de arco la circunferencia de radio 3, $\mathbf r(t)=(3\cos t,3\sin t)$, a partir de $(3,0)$, y comprueba que la rapidez es 1.

**Pista.** $\|\mathbf r'(t)\|=3$, así que $s=3t$.

**Solución.** $s(t)=3t$, $t=s/3$ y $\tilde{\mathbf r}(s)=(3\cos(s/3),3\sin(s/3))$ con $0\le s\le6\pi$. Su derivada es $(-\sin(s/3),\cos(s/3))$, de norma 1.

**Ejercicio 1.6** ★★☆. Con $v_0=20$ m/s y $g=9{,}8$ m/s², ¿con qué ángulos el proyectil cae a 30 m?

**Pista.** El alcance es $v_0^2\sin(2\alpha)/g$. Hay dos ángulos complementarios.

**Solución.** $\sin2\alpha=30\cdot9{,}8/400=0{,}735$, así que $2\alpha\approx47{,}31^\circ$ o $2\alpha\approx132{,}69^\circ$, y $\alpha\approx23{,}65^\circ$ o $\alpha\approx66{,}35^\circ$. Suman $90^\circ$.

**Ejercicio 1.7** ★★☆. Sea $\mathbf r$ de clase $C^2$ en $\mathbb R^3$. Demuestra que $(\mathbf r\times\mathbf r')'=\mathbf r\times\mathbf r''$. Deduce que si la aceleración es siempre paralela a la posición (una fuerza central, como la gravedad del Sol sobre un planeta), $\mathbf r\times\mathbf r'$ es constante y el movimiento ocurre en un plano.

**Pista.** Regla (d) y $\mathbf a\times\mathbf a=\mathbf 0$. Para el plano: un vector constante $\mathbf c$ es perpendicular a $\mathbf r(t)$ para todo $t$.

**Solución.** $(\mathbf r\times\mathbf r')'=\mathbf r'\times\mathbf r'+\mathbf r\times\mathbf r''=\mathbf r\times\mathbf r''$. Si $\mathbf r''=\lambda(t)\,\mathbf r$, esto es $\lambda\,\mathbf r\times\mathbf r=\mathbf 0$, así que $\mathbf c=\mathbf r\times\mathbf r'$ es constante. Como $\mathbf c\cdot\mathbf r(t)=0$ para todo $t$, si $\mathbf c\ne\mathbf 0$ la partícula se mueve en el plano por el origen con normal $\mathbf c$. Es la conservación del momento angular, el primer paso para deducir las leyes de Kepler.

**Ejercicio 1.8** ★★★. Sea $\mathbf r$ de clase $C^2$ con $\mathbf r'(t)\ne\mathbf 0$. Demuestra que la rapidez es constante si y solo si la aceleración es perpendicular a la velocidad en todo instante.

**Pista.** Deriva $\|\mathbf r'\|^2=\mathbf r'\cdot\mathbf r'$.

**Solución.** $\dfrac{d}{dt}\|\mathbf r'\|^2=2\,\mathbf r'\cdot\mathbf r''$. Si la rapidez es constante, el lado izquierdo es cero y $\mathbf r'\perp\mathbf r''$. Recíprocamente, si $\mathbf r'\cdot\mathbf r''=0$ siempre, $\|\mathbf r'\|^2$ tiene derivada cero en un intervalo y es constante. El movimiento circular uniforme y la hélice son ejemplos; el tiro parabólico no.

**Ejercicio 1.9** ★★★. Sea $\mathbf r(t)=(t,\,t\sin(1/t))$ para $0<t\le1$ y $\mathbf r(0)=(0,0)$. Demuestra que $\mathbf r$ es continua en $[0,1]$ pero no es rectificable.

**Pista.** Para la continuidad en 0, $|t\sin(1/t)|\le t$. Para la longitud, toma la partición con los puntos $t_k=\dfrac{2}{(2k+1)\pi}$, donde $\sin(1/t_k)=\pm1$ con signos alternados.

**Solución.** La continuidad en $t>0$ es la de las funciones elementales, y en $0$ sale de $\|\mathbf r(t)\|\le\sqrt2\,t\to0$. En $t_k$, la segunda componente vale $\pm t_k$ con signos alternados, así que dos puntos consecutivos están a distancia al menos $t_k+t_{k+1}\ge t_{k+1}$. Con la partición $0<t_N<\dots<t_1<t_0\le1$, la poligonal mide al menos $\sum_{k=1}^Nt_k=\frac2\pi\sum_{k=1}^N\frac1{2k+1}$, que crece sin cota con $N$ porque la serie armónica diverge. El supremo es infinito: la curva oscila tanto cerca del origen que no tiene longitud.

## Con la IA

### Prompt para la IA: Practica parametrizaciones

```
Propónme cinco curvas descritas con palabras (un segmento, una circunferencia que no está centrada en el origen, la intersección de un cilindro con un plano, una espiral, el borde de un cuadrado) y pídeme una parametrización de cada una con su intervalo. Revisa la mía: si es correcta pero distinta de la tuya, explícame la reparametrización que pasa de una a la otra.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración de que la longitud de una curva $C^1$ no cambia al reparametrizarla, incluido el caso en que la reparametrización invierte la orientación. Señálame cada paso que no esté justificado, sin escribirme la demostración completa.
```

## La idea clave

Una función $\mathbf r:I\to\mathbb R^n$ describe un movimiento: a cada instante le asigna un punto. Sus límites, su continuidad, su derivada y su integral se calculan componente a componente, y la derivada $\mathbf r'(t)$ es la velocidad, tangente a la trayectoria donde no se anula. La longitud del camino es el supremo de las poligonales inscritas y, para curvas $C^1$, la integral de la rapidez; no cambia si el camino se recorre de otra manera, y toda curva regular se puede recorrer a rapidez 1 con la longitud de arco como parámetro. Una curva es un camino y una parametrización es una manera de recorrerlo.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una curva parametrizada y su traza?**
  Respuesta: La curva es la función $\mathbf r(t)$; la traza es el conjunto de puntos que recorre. Muchas parametrizaciones tienen la misma traza.
- **¿Cuánto mide una vuelta de la hélice $(4\cos t,4\sin t,3t)$?**
  Respuesta: $10\pi$: la rapidez es constantemente 5 y la vuelta dura $2\pi$.
- **¿Por qué la velocidad de una partícula sobre una esfera es perpendicular al radio?**
  Respuesta: Porque $\|\mathbf r\|^2$ es constante; al derivar, $2\,\mathbf r\cdot\mathbf r'=0$.
- **¿Qué pasa con la velocidad de la cicloide cuando el punto toca el suelo?**
  Respuesta: Se anula: $\|\mathbf r'(t)\|=2R|\sin(t/2)|=0$ en $t=2\pi k$, y la traza tiene una cúspide.
- **¿Vale el teorema del valor medio para curvas?**
  Respuesta: No: en la circunferencia, $\mathbf r(2\pi)-\mathbf r(0)=\mathbf 0$ y la velocidad nunca es cero. Vale la desigualdad $\|\mathbf r(b)-\mathbf r(a)\|\le(b-a)\max\|\mathbf r'\|$.
- **¿Cuál es el alcance de un tiro a 20 m/s y 45°?**
  Respuesta: $v_0^2/g=400/9{,}8\approx40{,}82$ m.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el perímetro de una elipse no tiene una fórmula con funciones elementales, y qué son las integrales elípticas?
   Pista: busca «perimeter of an ellipse elliptic integral Ramanujan approximation».
2. ¿Qué es la braquistócrona y por qué la cicloide es la curva de descenso más rápido? ¿Y la tautócrona?
   Pista: busca «brachistochrone problem Bernoulli 1696» y «tautochrone Huygens pendulum».
3. ¿Cómo calcula un receptor GPS su posición a partir de las señales de los satélites?
   Pista: busca «GPS trilateration pseudorange».
4. ¿Qué es la paradoja de la costa y qué tiene que ver con las curvas que no son rectificables?
   Pista: busca «coastline paradox Richardson Mandelbrot».
5. ¿Cómo puede una curva continua pasar por todos los puntos de un cuadrado?
   Pista: busca «Peano curve space-filling curve».

## Para saber más

### Para saber más

- [Vector functions (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/VectorFunctions.aspx) · funciones vectoriales con ejemplos y gráficas, en inglés
- [Arc length with vector functions (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/VectorArcLength.aspx) · longitud de arco y reparametrización con ejemplos resueltos, en inglés
- [Multivariable Calculus 18.02SC (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) · el curso completo del MIT con videos y ejercicios, en inglés
- [Active Calculus Multivariable](https://activecalculus.org/multi/) · libro abierto con actividades y figuras interactivas, en inglés
- [GeoGebra 3D](https://www.geogebra.org/3d) · la calculadora de la práctica, para dibujar curvas y superficies en el espacio
- [SymPy: cálculo](https://docs.sympy.org/latest/tutorials/intro-tutorial/calculus.html) · derivadas e integrales simbólicas como las de la práctica, en inglés

---

# Campos escalares: gráficas, curvas de nivel y continuidad

*La altura de la sierra de los Dos Cerros depende de dos números, cuánto al este y cuánto al norte. Esa función de dos variables se dibuja de dos maneras: como un relieve en el espacio o como un mapa con curvas de nivel, el mismo que usan los excursionistas. Este capítulo estudia las funciones de varias variables con valores reales: su dominio, su gráfica, sus curvas y superficies de nivel, y lo que significa que tengan límite en un punto. Ahí aparece la diferencia con una variable: a un punto del plano se llega por infinitos caminos, y una función puede acercarse a valores distintos por cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Funciones de varias variables: dominio y rango

En el [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), la caminante recorría el sendero del mirador y su altura dependía de un solo número, el tiempo. Ahora la pregunta es otra: ¿qué altura tiene la sierra en cada punto del mapa? La respuesta depende de dos números, $x$ (kilómetros al este de El Paso) e $y$ (kilómetros al norte), y es la función

$$
h(x,y)=4-(x^2-1)^2-y^2 ,\tag{2.1}
$$

con la altura en hectómetros. Funciones así aparecen en todas partes: la temperatura en cada punto de una habitación depende de tres coordenadas; el precio de una canasta, de las cantidades de cada producto; el error de un modelo de aprendizaje automático, de millones de parámetros.

> **Imagínalo así.** Un campo escalar es como un termómetro en cada punto de un lugar. No importa cuántas coordenadas haga falta para ubicar el punto, dos en un mapa o tres en una habitación: en cada punto hay un solo número. Un campo vectorial, que llega en el [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html), tendría en cada punto una flecha, como una veleta.

**Definición 2.1** (campo escalar, dominio y rango). Un **campo escalar** (*scalar field*) es una función $f:D\to\mathbb R$ con $D\subseteq\mathbb R^n$; también se dice **función de $n$ variables**. Los puntos se escriben en negrita, $\mathbf x=(x_1,\dots,x_n)$, o con letras sueltas, $(x,y)$ o $(x,y,z)$. El **dominio** es $D$ y el **rango** (*range*) es el conjunto de valores $f(D)=\{f(\mathbf x):\mathbf x\in D\}$. Cuando se da solo una fórmula, se sobreentiende el **dominio natural**: todos los puntos donde la fórmula tiene sentido.

**Ejemplo 2.2** (tres dominios). **(a)** La sierra [(2.1)](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#eq:cv02-sierra) es un polinomio y está definida en todo $\mathbb R^2$. Su rango es $(-\infty,4]$: como $(x^2-1)^2\ge0$ e $y^2\ge0$, $h\le4$, con igualdad en las cumbres $(\pm1,0)$; sobre el eje $y$, $h(0,y)=3-y^2$ toma todos los valores de $(-\infty,3]$, y sobre el eje $x$, entre $x=0$ y $x=1$, $h(x,0)=4-(x^2-1)^2$ toma todos los de $[3,4]$. **(b)** $f(x,y)=\sqrt{1-x^2-y^2}$ pide $x^2+y^2\le1$: el dominio es el disco cerrado de radio 1, y el rango, $[0,1]$. **(c)** $g(x,y)=\sqrt{y-x^2}+\ln(4-x^2-y^2)$ pide $y\ge x^2$ por la raíz y $x^2+y^2<4$ por el logaritmo: la región sobre la parábola y dentro del círculo, con el borde de la parábola incluido y el arco del círculo excluido.

*Diagrama: **El dominio vive en el plano; el rango, en la recta.** A la izquierda, el disco cerrado, dominio de $\sqrt{1-x^2-y^2}$, que la función lleva al intervalo $[0,1]$. A la derecha, el dominio de $g$: el borde de la parábola, con línea continua, pertenece al dominio; el arco de la circunferencia, punteado, no.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-1))

La diferencia entre bordes incluidos y excluidos, que en una variable era la de $[a,b]$ y $(a,b)$, se vuelve importante en el plano: un borde puede ser una curva entera, y parte de él puede estar y parte no. La sección 4 le da nombre.

> **Laboratorio interactivo: Escribe una función y mira sombrearse su dominio en el plano, con los bordes incluidos o excluidos**
>
> Elige un ejemplo o escribe tu función con `x`, `y`, `+ - * / ^`, `sqrt`, `ln`, `exp`, `sin`, `cos`, `tan`, `asin` y `abs`. El laboratorio busca las condiciones que impone cada operación (raíz: $\ge0$; logaritmo: $>0$; denominador: $\ne0$), sombrea los puntos que las cumplen todas y dibuja cada borde continuo si está incluido o punteado si no. Toca un punto del plano para evaluar la función o ver qué condición falla.
>
> Elige un ejemplo o escribe tu propia función. Toca o haz clic en un punto del plano para evaluarla ahí. Línea continua: el borde está en el dominio; punteada: no está.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-3

## La gráfica como superficie y el mapa de curvas de nivel

Una función de una variable se dibuja con su gráfica en el plano. Con dos variables, la gráfica necesita tres dimensiones.

**Definición 2.3** (gráfica). La **gráfica** (*graph*) de $f:D\subseteq\mathbb R^n\to\mathbb R$ es el conjunto $\{(\mathbf x,f(\mathbf x)):\mathbf x\in D\}\subseteq\mathbb R^{n+1}$. Si $n=2$, es la superficie $z=f(x,y)$ en el espacio: sobre cada punto $(x,y)$ del dominio, a la altura $f(x,y)$.

La gráfica de la sierra es el relieve que se vería desde un avión: dos cumbres de 400 m, el Cerro Oeste sobre $(-1,0)$ y el Cerro Este sobre $(1,0)$, y entre ellas un collado de 300 m, El Paso, sobre el origen. Desde El Paso, el camino sube hacia el este y hacia el oeste y baja hacia el norte y hacia el sur, como una silla de montar.

*Diagrama: **La gráfica de $h$: la sierra en 3D.** La superficie $z=h(x,y)$ sobre el cuadrado $[-1{,}6;\,1{,}6]^2$, sombreada según su inclinación. Las alturas están en hectómetros y las distancias en kilómetros, así que la escala vertical está exagerada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-2))

Dibujar una superficie en el papel exige perspectiva, y lo que queda detrás se tapa. Los cartógrafos encontraron hace siglos otra manera: cortar el relieve con planos horizontales a alturas fijas y dibujar en el mapa las curvas de corte.

**Definición 2.4** (conjunto de nivel). Para $c\in\mathbb R$, el **conjunto de nivel** $c$ de $f$ es $L_c=\{\mathbf x\in D:f(\mathbf x)=c\}$. Si $n=2$ suele ser una curva, la **curva de nivel** (*level curve*, *contour line*); si $n=3$, una **superficie de nivel** (*level surface*). El conjunto de varias curvas de nivel dibujadas en el plano es el **mapa de curvas de nivel** (*contour map*).

La curva de nivel $c$ es la proyección sobre el piso del corte de la gráfica con el plano $z=c$. Un excursionista que camina por una curva de nivel no sube ni baja.

*Diagrama: **Cortar con planos horizontales y bajar los cortes al piso.** El relieve de la sierra en alambre, cortado a las alturas 2, 3 y 3,5. Los cortes, bajados al piso, forman el mapa de curvas de nivel: una curva grande para el nivel 2, el ocho para el 3 y dos óvalos para el 3,5.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-3))

En la sierra, la curva de nivel $c$ es $(x^2-1)^2+y^2=4-c$. Su forma se lee con un cambio de variable: con $u=x^2\ge0$, es la circunferencia $(u-1)^2+y^2=r^2$, de centro $(1,0)$ y radio $r=\sqrt{4-c}$, en el plano $(u,y)$, y cada punto con $u>0$ da dos puntos $x=\pm\sqrt u$ en el mapa.

- Si $c>4$, no hay puntos: nada sube más de 400 m.
- Si $c=4$, $r=0$ y quedan las dos cumbres, $(\pm1,0)$.
- Si $3<c<4$, $r<1$, la circunferencia queda entera en $u>0$, y cada cerro tiene su óvalo alrededor.
- Si $c=3$, $r=1$, la circunferencia toca $u=0$ y los dos óvalos se tocan en El Paso: la curva es un **ocho** que se cruza a sí mismo en el origen.
- Si $c<3$, $r>1$, solo un arco de la circunferencia tiene $u\ge0$, y en el mapa queda una sola curva cerrada que rodea a los dos cerros.

El ocho, $(x^2-1)^2+y^2=1$, es la frontera de la región donde la sierra supera los 300 m; el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html) calcula su área, $8\sqrt2/3\approx3{,}771$ km², y el [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) explica por qué en el cruce no se puede despejar $y$ en función de $x$.

*Diagrama: **El mapa topográfico de la sierra.** Óvalos alrededor de cada cerro para los niveles 3,5 y 3,9, el ocho para el nivel 3 y curvas que rodean a los dos cerros por debajo. A la derecha, el perfil sobre el eje $x$: las líneas punteadas marcan dónde cruza cada nivel, y se juntan hacia los bordes, donde la ladera es más empinada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-4))

El mapa dice también qué tan empinado es el terreno. Sobre el eje $x$, del lado este, los niveles 3, 2, 1 y 0 se cruzan en $x=1{,}414$; $1{,}554$; $1{,}653$ y $1{,}732$. Entre niveles que difieren en 1 hm, la distancia horizontal se achica: 140 m, 99 m, 79 m. La pendiente media en cada tramo es el desnivel dividido entre esa distancia, y crece. **Donde las curvas de nivel se juntan, la superficie es empinada**; donde se separan, es suave. El [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) convierte esa observación en un vector, el gradiente.

Otros dos relieves sirven de comparación. El cuenco $x^2+y^2$ tiene por curvas de nivel circunferencias de radio $\sqrt c$, que con niveles igualmente espaciados se juntan al alejarse del centro. La silla $x^2-y^2$ tiene hipérbolas, y su nivel 0 son las dos rectas $y=\pm x$ que se cruzan en el origen: el mismo dibujo de El Paso visto de cerca.

> **Laboratorio interactivo: Levanta el mapa de curvas de nivel hasta convertirlo en el relieve 3D, y al revés**
>
> Con «Levantar el mapa» en 0 ves el mapa desde arriba, con las curvas de colores (azul las bajas, naranja las altas). Al subirlo, cada curva sube a su altura, la vista se inclina y aparece la superficie. Elige el campo (la sierra, un cuenco, una silla o una campana) y el número de curvas, y gira la vista arrastrando con el ratón o con el dedo. La lectura da los niveles dibujados y qué forma tienen sus curvas.
>
> Con «Levantar el mapa» en 0 ves el mapa desde arriba; en 1, el relieve completo. Arrastra sobre la figura (o con el dedo) para girar. Fíjate dónde quedan juntas las curvas: ahí la superficie es empinada.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-1

### Práctica (en la terminal): Curvas de nivel y superficies con Matplotlib

Vas a dibujar con `contour` y `plot_surface` tres campos escalares del capítulo: la sierra, la silla y $xy/(x^2+y^2)$. Usa la carpeta `varias-variables` del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `curvas_de_nivel.py` dentro de `varias-variables`.

```
"""Curvas de nivel (contour) y superficies (plot_surface) de tres campos escalares.

Uso: python curvas_de_nivel.py
"""
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(-2, 2, 401)
X, Y = np.meshgrid(x, x)

with np.errstate(invalid="ignore", divide="ignore"):
    campos = {
        "la sierra: 4 - (x^2 - 1)^2 - y^2": 4 - (X**2 - 1) ** 2 - Y**2,
        "la silla: x^2 - y^2": X**2 - Y**2,
        "xy / (x^2 + y^2)": X * Y / (X**2 + Y**2),
    }
niveles = {
    "la sierra: 4 - (x^2 - 1)^2 - y^2": [-4, -2, 0, 1, 2, 3, 3.5, 3.9],
    "la silla: x^2 - y^2": np.arange(-3.5, 4, 1),
    "xy / (x^2 + y^2)": np.linspace(-0.45, 0.45, 7),
}
alturas = {"la sierra: 4 - (x^2 - 1)^2 - y^2": (-4, 4), "la silla: x^2 - y^2": (-4, 4), "xy / (x^2 + y^2)": (-0.6, 0.6)}

fig = plt.figure(figsize=(13, 8))
for k, (nombre, Z) in enumerate(campos.items()):
    ax = fig.add_subplot(2, 3, k + 1)
    cs = ax.contour(X, Y, Z, levels=niveles[nombre], cmap="viridis")
    ax.clabel(cs, fontsize=8)
    ax.set_aspect("equal")
    ax.set_title(nombre)
    ax3 = fig.add_subplot(2, 3, k + 4, projection="3d")
    z0, z1 = alturas[nombre]
    ax3.plot_surface(X, Y, np.clip(Z, z0, z1), cmap="viridis", rstride=8, cstride=8, linewidth=0)
    ax3.set_zlim(z0, z1)

fig.tight_layout()
plt.savefig("curvas_de_nivel.png", dpi=110)

# Distancia entre curvas de nivel vecinas sobre el eje x, del lado este de la sierra
print("Sierra, eje x (y = 0), lado este:")
for c in [3.5, 3, 2, 1, 0, -2, -4]:
    xc = np.sqrt(1 + np.sqrt(4 - c))  # donde 4 - (x^2 - 1)^2 = c, con x > 1
    print(f"  nivel {c:5.1f}: x = {xc:.3f}")
plt.show()
```

2. Córrelo. Se abre una ventana con las seis gráficas (también quedan en `curvas_de_nivel.png`); en la vista 3D, arrastra para girar.

```
# Windows
python curvas_de_nivel.py

# macOS y Linux
python3 curvas_de_nivel.py
```

En esta máquina, la terminal mostró:

```
Sierra, eje x (y = 0), lado este:
  nivel   3.5: x = 1.307
  nivel   3.0: x = 1.414
  nivel   2.0: x = 1.554
  nivel   1.0: x = 1.653
  nivel   0.0: x = 1.732
  nivel  -2.0: x = 1.857
  nivel  -4.0: x = 1.957
```

**Qué observar:** donde las curvas de nivel están juntas, la superficie es empinada. En la sierra, las curvas se aprietan hacia los bordes del cuadrado y la superficie cae en picada; la tabla lo dice con números (de 3 a 2 hay 140 m, de 1 a 0 solo 79 m). En la silla, las hipérbolas se juntan lejos del origen. En $xy/(x^2+y^2)$ todas las curvas de nivel son rectas que llegan al origen, y la superficie se ve como un abanico retorcido con un pliegue en el centro: es el límite que no existe de la sección 6.

> **En la práctica.** **Los mapas de relieve salen de cuadrículas de alturas.** La misión SRTM (*Shuttle Radar Topography Mission*) del transbordador Endeavour midió con radar, en febrero de 2000, la altura de casi toda la tierra firme entre los 56° S y los 60° N. El resultado es un **modelo digital de elevación** (*digital elevation model*, DEM): una tabla de alturas sobre una cuadrícula de un segundo de arco, unos 30 m, es decir, el campo escalar $h(x,y)$ muestreado. Los **sistemas de información geográfica** (*geographic information systems*, SIG), las aplicaciones de excursionismo y `matplotlib.contour` dibujan las curvas de nivel recorriendo esa cuadrícula celda por celda y buscando dónde la altura cruza cada nivel, como el algoritmo de los cuadrados marchantes (*marching squares*). Los mapas del tiempo hacen lo mismo con otros campos escalares: las isobaras son curvas de nivel de la presión, y las isotermas, de la temperatura.

## Superficies de nivel en ℝ³

La gráfica de un campo de tres variables, $w=F(x,y,z)$, vive en $\mathbb R^4$ y no se puede dibujar. Sus conjuntos de nivel, en cambio, son superficies en el espacio. La temperatura de una habitación tiene **superficies isotermas**; la densidad de un tejido en una tomografía tiene superficies que separan hueso de músculo.

El campo $F(x,y,z)=x^2+y^2+z^2$, el cuadrado de la distancia al origen, tiene por superficies de nivel las esferas de radio $\sqrt c$ (con $c>0$), el origen solo (con $c=0$) o nada (con $c<0$). Más interesante es $F(x,y,z)=x^2+y^2-z^2$, cuyas superficies de nivel son tres de las cuádricas del [capítulo 7 de Geometría](https://aaramirez.github.io/mate-geometria/07-cuadricas.html):

- Con $c>0$, $x^2+y^2=c+z^2$: en cada altura $z$, una circunferencia de radio $\sqrt{c+z^2}\ge\sqrt c$. Es un **hiperboloide de una hoja** (*one-sheeted hyperboloid*), una sola pieza con una cintura de radio $\sqrt c$.
- Con $c=0$, $x^2+y^2=z^2$: el **cono** doble, con vértice en el origen.
- Con $c<0$, $z^2=x^2+y^2+|c|\ge|c|$: no hay puntos con $|z|<\sqrt{|c|}$, y la superficie se parte en dos piezas, un **hiperboloide de dos hojas** (*two-sheeted hyperboloid*).

Al bajar $c$ de positivo a negativo, la cintura se estrecha hasta cerrarse en el vértice del cono y luego la superficie se separa: el nivel $c=0$ es la frontera entre los dos comportamientos.

*Diagrama: **Superficies de nivel de $x^2+y^2-z^2$.** Con $c=-1$, dos hojas separadas; con $c=0$, el cono doble; con $c=1$, una hoja con cintura de radio 1. El cono es la superficie de transición.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-5))

> **Laboratorio interactivo: Mueve el valor c de x² + y² − z² = c y mira la superficie de nivel pasar de una hoja a dos atravesando el cono**
>
> Mueve $c$ entre $-2$ y $2$, o pulsa «Barrer c». La superficie se dibuja sombreada, y el cono de referencia, en alambre gris. Con «plano de corte» ves la circunferencia de radio $\sqrt{c+k^2}$ en que la superficie corta al plano $z=k$, o el aviso de que no lo toca. Gira la vista arrastrando con el ratón o con el dedo.
>
> Baja c despacio desde 2: la cintura del hiperboloide se estrecha, se cierra en el cono cuando c = 0 y se separa en dos hojas cuando c es negativo. Arrastra sobre la figura (o con el dedo) para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-4

Una superficie dada como gráfica, $z=f(x,y)$, también es una superficie de nivel: el nivel 0 del campo de tres variables $F(x,y,z)=z-f(x,y)$. Al revés no siempre: la esfera $x^2+y^2+z^2=1$ no es la gráfica de ninguna función de $(x,y)$, porque sobre cada punto del disco hay dos alturas. Cuándo una superficie de nivel es, cerca de un punto, una gráfica, lo responde el teorema de la función implícita del [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html).

## Bolas, puntos interiores y frontera: lo necesario de la topología de ℝⁿ (el resto está en Topología)

Para hablar de límites hace falta decir qué significa «cerca». En $\mathbb R^n$ se usan la norma euclídea $\|\mathbf x\|$ y la distancia $\|\mathbf x-\mathbf y\|$ del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), que cumple la **desigualdad triangular** $\|\mathbf x-\mathbf z\|\le\|\mathbf x-\mathbf y\|+\|\mathbf y-\mathbf z\|$ (consecuencia de la desigualdad de Cauchy-Schwarz).

**Definición 2.5** (bola abierta). La **bola abierta** (*open ball*) de centro $\mathbf a\in\mathbb R^n$ y radio $r>0$ es $B(\mathbf a,r)=\{\mathbf x\in\mathbb R^n:\|\mathbf x-\mathbf a\|<r\}$. En $\mathbb R$ es el intervalo $(a-r,a+r)$; en $\mathbb R^2$, el disco sin su circunferencia; en $\mathbb R^3$, la esfera maciza sin su superficie. Con $\le$ en lugar de $<$ se obtiene la **bola cerrada**.

**Definición 2.6** (interior, frontera, abierto y cerrado). Sea $A\subseteq\mathbb R^n$. Un punto $\mathbf a$ es **interior** a $A$ si existe $r>0$ con $B(\mathbf a,r)\subseteq A$; es **exterior** si existe $r>0$ con $B(\mathbf a,r)$ fuera de $A$; y es de la **frontera** (*boundary*) de $A$ si toda bola $B(\mathbf a,r)$ contiene puntos de $A$ y puntos fuera de $A$. El conjunto $A$ es **abierto** (*open*) si todos sus puntos son interiores, y **cerrado** (*closed*) si contiene a todos los puntos de su frontera. Es **acotado** si cabe en alguna bola. Un punto $\mathbf a$ es **de acumulación** de $A$ si toda bola $B(\mathbf a,r)$ contiene puntos de $A$ distintos de $\mathbf a$.

*Diagrama: **Interior, frontera y exterior: mirar con una bola pequeña.** Alrededor del punto interior cabe una bola dentro de $D$; la de un punto de la frontera, por pequeña que sea, tiene puntos de $D$ y de fuera; la del punto exterior no toca a $D$. El conjunto tiene parte del borde (línea continua) y parte no (punteada): no es abierto ni cerrado. A la derecha, la bola abierta $B(\mathbf a,r)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-6))

**Proposición 2.7** (la bola abierta es un conjunto abierto). Toda bola abierta $B(\mathbf a,r)$ es un conjunto abierto.

La idea: un punto de la bola tiene un margen hasta el borde, $r-\|\mathbf x-\mathbf a\|$, y una bola de ese radio cabe dentro.

**Demostración · [Proposición 2.7](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-bola-abierta).** Sea $\mathbf x\in B(\mathbf a,r)$ y $\rho=r-\|\mathbf x-\mathbf a\|>0$. Si $\mathbf y\in B(\mathbf x,\rho)$, por la desigualdad triangular $\|\mathbf y-\mathbf a\|\le\|\mathbf y-\mathbf x\|+\|\mathbf x-\mathbf a\|<\rho+\|\mathbf x-\mathbf a\|=r$, así que $\mathbf y\in B(\mathbf a,r)$. Luego $B(\mathbf x,\rho)\subseteq B(\mathbf a,r)$ y $\mathbf x$ es interior. $\blacksquare$

∎

Con estas definiciones, el disco cerrado del ejemplo (b) es cerrado y acotado; el semiplano $\{y>0\}$ es abierto y no acotado; y el dominio de $g$ del ejemplo (c) no es abierto (los puntos de la parábola no son interiores) ni cerrado (los del arco son de su frontera y no le pertenecen). Hay conjuntos abiertos y cerrados a la vez: $\mathbb R^n$ entero y el vacío.

Por las desigualdades del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), $|x_k|\le\|\mathbf x\|\le|x_1|+\dots+|x_n|$, toda bola contiene un cuadrado con el mismo centro y todo cuadrado contiene una bola. Por eso da lo mismo definir «abierto» con bolas o con cuadrados: las nociones de límite y continuidad no dependen de esa elección. Los conjuntos cerrados y acotados de $\mathbb R^n$ son los **compactos** del teorema de Heine-Borel, que está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html). La teoría general de abiertos, cerrados y continuidad, sin norma, es de [Topología](https://aaramirez.github.io/mate-topologia/temario.html).

## Límite a lo largo de una curva y límite en un punto

En una variable, a un punto de la recta se llega por dos lados, y el límite existe si los dos límites laterales coinciden. En el plano hay infinitos caminos: rectas en todas las direcciones, parábolas, espirales. Para que el límite exista, todos tienen que llevar al mismo valor.

**Definición 2.8** (límite de un campo escalar). Sea $f:D\subseteq\mathbb R^n\to\mathbb R$ y $\mathbf a$ un punto de acumulación de $D$. Se dice que $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=L$ si para todo $\varepsilon>0$ existe $\delta>0$ tal que

$$
\begin{gathered}\mathbf x\in D,\ 0<\|\mathbf x-\mathbf a\|<\delta\\\Longrightarrow\ |f(\mathbf x)-L|<\varepsilon .\end{gathered}\tag{2.2}
$$

La condición $0<\|\mathbf x-\mathbf a\|$ dice que el valor en $\mathbf a$ no cuenta, y $\delta$ es el radio de una bola agujereada alrededor de $\mathbf a$. Como en una variable, el límite, si existe, es único, y valen el álgebra de límites (suma, producto, cociente con límite del denominador distinto de cero) y el teorema del sándwich, con las mismas demostraciones del [curso de Cálculo](https://aaramirez.github.io/mate-calculo/02-limites.html) cambiando $|x-a|$ por $\|\mathbf x-\mathbf a\|$.

**Definición 2.9** (límite a lo largo de una curva). Sea $\mathbf r:I\to D$ una curva con $\mathbf r(t)\to\mathbf a$ cuando $t\to t_0$ y $\mathbf r(t)\ne\mathbf a$ para $t\ne t_0$. El **límite de $f$ a lo largo de $\mathbf r$** es $\lim_{t\to t_0}f(\mathbf r(t))$, un límite de una función de una variable.

**Teorema 2.10** (el límite se hereda a todos los caminos). Si $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=L$, entonces $\lim_{t\to t_0}f(\mathbf r(t))=L$ para toda curva $\mathbf r$ como en [Definición 2.9](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-limite-curva).

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-caminos).** Dado $\varepsilon>0$, sea $\delta$ el de [(2.2)](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#eq:cv02-limite). Como $\mathbf r(t)\to\mathbf a$, existe $\eta>0$ tal que $0<|t-t_0|<\eta$ implica $\|\mathbf r(t)-\mathbf a\|<\delta$, y además $\mathbf r(t)\ne\mathbf a$ y $\mathbf r(t)\in D$. Entonces $0<\|\mathbf r(t)-\mathbf a\|<\delta$ y, por [(2.2)](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#eq:cv02-limite), $|f(\mathbf r(t))-L|<\varepsilon$. $\blacksquare$

∎

**Corolario 2.11** (criterio de los dos caminos). Si hay dos curvas que llegan a $\mathbf a$ a lo largo de las cuales $f$ tiene límites distintos, o una a lo largo de la cual $f$ no tiene límite, entonces $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)$ no existe.

*Diagrama: **En el plano hay infinitos caminos para llegar a un punto.** Rectas en varias direcciones, parábolas tangentes a un eje, una parábola de eje horizontal y una espiral, todas hacia el origen. A la derecha, la lógica del teorema: dos caminos con límites distintos prueban que no hay límite; muchos caminos con el mismo valor no prueban que lo haya.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-7))

El corolario sirve para **negar** un límite. Para **probarlo** hace falta controlar todos los puntos cercanos a la vez, y la herramienta más común son las coordenadas polares alrededor de $\mathbf a$: si $|f(\mathbf a+r(\cos\theta,\sin\theta))-L|\le g(r)$ para todo ángulo $\theta$, con $g(r)\to0$ cuando $r\to0^+$, el límite es $L$, porque la cota no depende de la dirección.

**Ejemplo 2.12** (un límite que sí existe). Sea $f(x,y)=\dfrac{x^2y}{x^2+y^2}$. En polares, $f=\dfrac{r^3\cos^2\theta\sin\theta}{r^2}=r\cos^2\theta\sin\theta$, y $|f|\le r$. Dado $\varepsilon$, basta $\delta=\varepsilon$: si $0<\sqrt{x^2+y^2}<\varepsilon$, entonces $|f(x,y)|<\varepsilon$. El límite en el origen es 0. La cota también se obtiene sin polares: $x^2\le x^2+y^2$, así que $|f|\le|y|\le\|(x,y)\|$.

## Un límite que cambia con la dirección: xy/(x² + y²)

Sea $f(x,y)=\dfrac{xy}{x^2+y^2}$ para $(x,y)\ne(0,0)$. Sobre los ejes vale 0: $f(x,0)=0$ y $f(0,y)=0$. Sobre la recta $y=mx$, con $x\ne0$,

$$
f(x,mx)=\frac{mx^2}{x^2+m^2x^2}=\frac{m}{1+m^2},\tag{2.3}
$$

un valor que depende de la pendiente: $1/2$ sobre $y=x$, $-1/2$ sobre $y=-x$, $2/5$ sobre $y=2x$. Por el criterio de los dos caminos, el límite en el origen no existe. En polares se ve mejor: $f=\cos\theta\sin\theta=\tfrac12\sin2\theta$, que no depende de $r$. La función es constante sobre cada recta que sale del origen, y sus curvas de nivel son esas rectas.

*Diagrama: **$xy/(x^2+y^2)$: cada recta llega al origen con su propio valor.** A la izquierda, las curvas de nivel, que son rectas por el origen, en naranja donde la función es positiva y en azul donde es negativa. A la derecha, el valor sobre la recta de ángulo $\theta$, $\tfrac12\sin2\theta$, entre $-\tfrac12$ y $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-8))

Esta función también enseña que la continuidad en cada variable por separado no basta. Si se define $f(0,0)=0$, la función $x\mapsto f(x,0)=0$ es continua, y lo mismo $y\mapsto f(0,y)=0$, pero $f$ no es continua en el origen, porque ni siquiera tiene límite ahí. Mirar solo en las direcciones de los ejes es mirar dos de los infinitos caminos.

Un ejemplo más sutil muestra que tampoco bastan todas las rectas. Sea, fuera del origen,

$$
f(x,y)=\frac{xy^2}{x^2+y^4}.\tag{2.4}
$$

Sobre el eje $y$ vale 0, y sobre la recta $y=mx$, $f(x,mx)=\dfrac{m^2x}{1+m^4x^2}\to0$ cuando $x\to0$: todas las rectas dan 0. Pero sobre la parábola $x=y^2$,

$$
f(y^2,y)=\frac{y^4}{y^4+y^4}=\frac12
$$

para todo $y\ne0$. El límite no existe. Más en general, sobre $x=ky^2$ la función vale $k/(1+k^2)$: las curvas de nivel son parábolas tangentes al eje $y$ en el origen, que se cuelan entre todas las rectas.

*Diagrama: **$xy^2/(x^2+y^4)$: todas las rectas dan 0, la parábola da $\tfrac12$.** A la izquierda, en gris, rectas por el origen, y en color, curvas de nivel $x=ky^2$; sobre $x=y^2$ la función vale $\tfrac12$ en todos los puntos. A la derecha, el valor contra la distancia al origen: por la recta $y=x$ baja a 0; por la parábola se queda en $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-9))

> **Laboratorio interactivo: Acércate al origen por rectas y parábolas en xy²/(x² + y⁴) y mira el límite cambiar según el camino**
>
> Elige el camino (una recta $y=mx$, el eje $y$ o una parábola $x=ky^2$) y mueve «Acercarse al origen» o pulsa «Acercarse». A la izquierda, el mapa de colores de la función con el camino encima; a la derecha, el valor a lo largo del camino y, punteado en verde, su límite. Todas las rectas terminan en 0; la parábola $x=ky^2$ se queda en $k/(1+k^2)$.
>
> Prueba varias rectas: todas terminan en 0. Luego elige la parábola x = y² (o mueve k): el valor se queda en k/(1 + k²) hasta el final. Fíjate en el mapa: las franjas de color tienen forma de parábola, no de recta.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-2

La moraleja es la del teorema de la sección anterior: ninguna familia de caminos, por grande que sea, prueba que un límite existe. Las rectas son infinitas, y aun así una parábola las burla. Probar exige una cota que valga para todos los puntos cercanos a la vez.

*Diagrama: **¿Existe el límite? Un procedimiento.** Si $f$ es continua en el punto, el límite es el valor. Si no, se prueban caminos: dos valores distintos bastan para negar el límite. Si todos dan lo mismo, hay que buscar una cota que dependa solo de la distancia al punto. A la derecha, los tres ejemplos del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-10))

## Continuidad, límites iterados y continuidad uniforme

**Definición 2.13** (continuidad). Un campo $f:D\to\mathbb R$ es **continuo** en $\mathbf a\in D$ si para todo $\varepsilon>0$ existe $\delta>0$ con $|f(\mathbf x)-f(\mathbf a)|<\varepsilon$ para todo $\mathbf x\in D$ con $\|\mathbf x-\mathbf a\|<\delta$. Si $\mathbf a$ es de acumulación de $D$, equivale a $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=f(\mathbf a)$. Es continuo en $D$ si lo es en cada punto.

Las proyecciones $\mathbf x\mapsto x_k$ son continuas, porque $|x_k-a_k|\le\|\mathbf x-\mathbf a\|$ (basta $\delta=\varepsilon$). Por el álgebra de límites, sumas, productos y cocientes de continuas son continuos (los cocientes, donde el denominador no se anula). Así, todo polinomio en $x_1,\dots,x_n$ es continuo en $\mathbb R^n$, en particular la sierra, y toda función racional lo es en su dominio. La composición de un campo continuo con una función continua de una variable ($e^{-x^2-y^2}$, $\sqrt{1-x^2-y^2}$) es continua, y también la composición con una curva continua, $t\mapsto f(\mathbf r(t))$, como la altura a lo largo del sendero del capítulo 1.

**Proposición 2.14** (desigualdades estrictas dan abiertos). Si $g:\mathbb R^n\to\mathbb R$ es continua, el conjunto $\{\mathbf x:g(\mathbf x)>0\}$ es abierto y el conjunto $\{\mathbf x:g(\mathbf x)\ge0\}$ es cerrado.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-abiertos).** Si $g(\mathbf a)>0$, se toma $\varepsilon=g(\mathbf a)$ en la definición de continuidad: existe $\delta$ con $|g(\mathbf x)-g(\mathbf a)|<g(\mathbf a)$ si $\|\mathbf x-\mathbf a\|<\delta$, y entonces $g(\mathbf x)>0$. Así $B(\mathbf a,\delta)$ queda dentro del conjunto, y $\mathbf a$ es interior. Para el segundo: el mismo argumento muestra que $\{g<0\}$ es abierto, así que ningún punto con $g<0$ es de la frontera de $\{g\ge0\}$ (tiene una bola entera fuera). Todo punto de esa frontera cumple $g\ge0$ y pertenece al conjunto. $\blacksquare$

∎

Eso justifica lo que hace el laboratorio del dominio: las condiciones estrictas ($\ln$, denominadores) dan bordes excluidos, y las condiciones con igual (raíces) dan bordes incluidos. La continuidad en conjuntos cerrados y acotados tiene una consecuencia que el [capítulo 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) usa para buscar extremos.

**Teorema 2.15** (Weierstrass: máximo y mínimo en un compacto). Si $K\subseteq\mathbb R^n$ es cerrado y acotado y $f:K\to\mathbb R$ es continua, $f$ alcanza en $K$ un valor máximo y un valor mínimo.

La demostración usa la compacidad de $K$ y está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html). En la ventana del mapa, $[-2,2]^2$, la sierra alcanza su máximo 4 en las cumbres y su mínimo $h(\pm2,\pm2)=-9$ en las esquinas. En el plano entero, en cambio, $h$ no tiene mínimo: $\mathbb R^2$ no es acotado.

**Límites iterados.** Otra tentación es calcular el límite doble en dos pasos de una variable: primero $x\to0$ con $y$ fijo y después $y\to0$. Eso da un **límite iterado** (*iterated limit*), $\lim_{y\to0}\bigl(\lim_{x\to0}f(x,y)\bigr)$, que en general es otra cosa.

**Ejemplo 2.16** (dos órdenes, dos resultados). Sea $f(x,y)=\dfrac{x^2-y^2}{x^2+y^2}$. Con $y\ne0$ fijo, $\lim_{x\to0}f(x,y)=\dfrac{-y^2}{y^2}=-1$, y luego $\lim_{y\to0}(-1)=-1$. En el otro orden, con $x\ne0$ fijo, $\lim_{y\to0}f(x,y)=\dfrac{x^2}{x^2}=1$, y luego $\lim_{x\to0}1=1$. Los dos límites iterados existen y son distintos, y el límite doble no existe: sobre la recta $y=mx$, $f=\dfrac{1-m^2}{1+m^2}$, que vale 1 en el eje $x$, $-1$ en el eje $y$ y 0 en la diagonal.

> **Laboratorio interactivo: Límites iterados paso a paso en (x² − y²)/(x² + y²): primero en x y luego en y, y al revés, y mira dar 1 y −1**
>
> Elige el orden. Con «Valor fijo» eliges la recta horizontal (o vertical) por la que se hace el primer límite, y con «La variable que se mueve» acercas el punto al eje. A la derecha, la gráfica de la función sobre esa recta: siempre termina en $-1$ en el primer orden y en $1$ en el segundo. «Paso a paso» recorre los dos órdenes con varios valores fijos; «Ir por la diagonal» muestra un tercer valor, 0.
>
> Fija y y acerca x a 0: la gráfica de la derecha termina en −1 para cualquier y fijo. Cambia el orden: ahora termina en 1. «Paso a paso» recorre los dos límites con varios valores fijos.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-5

**Teorema 2.17** (si existe el límite doble, los iterados que existen coinciden con él). Si $\lim_{(x,y)\to(0,0)}f(x,y)=L$ y, para cada $y\ne0$ cercano a 0, existe $g(y)=\lim_{x\to0}f(x,y)$, entonces $\lim_{y\to0}g(y)=L$.

**Demostración · [Teorema 2.17](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-iterado).** Dado $\varepsilon>0$, sea $\delta$ tal que $|f(x,y)-L|<\varepsilon$ si $0<\|(x,y)\|<\delta$. Fijo $y$ con $0<|y|<\delta/2$, para todo $x$ con $|x|<\delta/2$ se tiene $0<\|(x,y)\|<\delta$ y $|f(x,y)-L|<\varepsilon$. Haciendo $x\to0$, la desigualdad no estricta se conserva en el límite: $|g(y)-L|\le\varepsilon$. Como vale para todo $y$ con $0<|y|<\delta/2$, $g(y)\to L$. $\blacksquare$

∎

El teorema explica el ejemplo: si hubiera límite doble, los dos iterados tendrían que valer lo mismo. Los recíprocos fallan. En $xy/(x^2+y^2)$ los dos iterados valen 0 y no hay límite doble. Y en $f(x,y)=x\sin(1/y)$ (con $f(x,0)=0$) hay límite doble, porque $|f|\le|x|\to0$, pero para $x\ne0$ fijo, $\lim_{y\to0}x\sin(1/y)$ no existe, así que uno de los iterados ni siquiera está definido.

**Continuidad uniforme.** En la definición de continuidad, el $\delta$ puede depender del punto $\mathbf a$. Si un mismo $\delta$ sirve para todos los puntos, la continuidad es **uniforme** (*uniform continuity*): para todo $\varepsilon>0$ existe $\delta>0$ tal que $\|\mathbf x-\mathbf y\|<\delta$ implica $|f(\mathbf x)-f(\mathbf y)|<\varepsilon$, para todo par de puntos $\mathbf x,\mathbf y\in D$. El campo $f(x,y)=1/(x^2+y^2)$ es continuo en el disco agujereado $0<x^2+y^2<1$ pero no uniformemente: los puntos $(t,0)$ y $(t/2,0)$ están a distancia $t/2$, que tiende a 0, y sus valores difieren en $3/t^2$, que crece sin cota.

El **teorema de Heine-Cantor** dice que una función continua en un conjunto cerrado y acotado es uniformemente continua; su demostración, para cualquier espacio métrico, está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html). Ya se usó en el [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html) para la fórmula de la longitud, y vuelve en el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html), al integrar funciones continuas en un rectángulo.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Encuentra el dominio y el rango de **(a)** $f(x,y)=\ln(x^2+y^2-1)$ y **(b)** $g(x,y)=\sqrt{x-y}$. Di si cada dominio es abierto, cerrado o ninguno de los dos.

**Pista.** Logaritmo: argumento $>0$. Raíz: argumento $\ge0$. Usa [Proposición 2.14](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-abiertos).

**Solución.** (a) $x^2+y^2>1$, el exterior del círculo unidad, abierto; el rango es $\mathbb R$, porque $x^2+y^2-1$ toma todos los valores positivos. (b) $x\ge y$, el semiplano bajo la recta $y=x$ con la recta incluida, cerrado; el rango es $[0,\infty)$.

**Ejercicio 2.2** ★☆☆. Describe las curvas de nivel de $f(x,y)=y-x^2$ y de $g(x,y)=x^2+4y^2$, y dibuja tres de cada una.

**Pista.** Despeja: $y=x^2+c$; $x^2+4y^2=c$.

**Solución.** Las de $f$ son las parábolas $y=x^2+c$, todas trasladadas verticalmente de la misma. Las de $g$ son elipses $\dfrac{x^2}{c}+\dfrac{y^2}{c/4}=1$ con semiejes $\sqrt c$ y $\sqrt c/2$ si $c>0$, el origen si $c=0$ y nada si $c<0$.

**Ejercicio 2.3** ★☆☆. Calcula $\displaystyle\lim_{(x,y)\to(1,2)}\frac{x^2y+3}{x+y}$ y justifica cada paso.

**Pista.** Es un cociente de polinomios con denominador distinto de cero en $(1,2)$.

**Solución.** El numerador y el denominador son polinomios, continuos en $\mathbb R^2$, y el denominador vale $3\ne0$ en $(1,2)$. El cociente es continuo ahí y el límite es el valor: $\dfrac{1\cdot2+3}{3}=\dfrac53$.

**Ejercicio 2.4** ★★☆. Demuestra que $\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^2y^2}{x^2+y^2}=0$ y que $\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^2-y^2}{x^2+y^2}$ no existe.

**Pista.** Para el primero, polares o $y^2\le x^2+y^2$. Para el segundo, rectas $y=mx$.

**Solución.** En polares, $\dfrac{x^2y^2}{x^2+y^2}=r^2\cos^2\theta\sin^2\theta\le r^2\to0$. En el segundo, sobre $y=mx$ vale $\dfrac{1-m^2}{1+m^2}$: 1 con $m=0$ y 0 con $m=1$. Dos caminos, dos valores: no hay límite.

**Ejercicio 2.5** ★★☆. Sea $A=\{(x,y):0<x\le1\}$. Encuentra su frontera y decide si es abierto o cerrado.

**Pista.** Mira los puntos con $x=0$ y con $x=1$.

**Solución.** La frontera son las dos rectas $x=0$ y $x=1$: toda bola centrada en ellas tiene puntos de $A$ y de fuera. $A$ no es abierto, porque los puntos con $x=1$ están en $A$ y no son interiores; no es cerrado, porque los puntos con $x=0$ son de la frontera y no están en $A$.

**Ejercicio 2.6** ★★☆. Sea $f(x,y)=x\sin(1/y)$ si $y\ne0$ y $f(x,0)=0$. Calcula el límite doble en el origen y los dos límites iterados, si existen.

**Pista.** $|\sin|\le1$. Para $x\ne0$ fijo, ¿qué hace $\sin(1/y)$ cuando $y\to0$?

**Solución.** $|f(x,y)|\le|x|\le\|(x,y)\|$, así que el límite doble es 0. Primero $x\to0$ con $y\ne0$ fijo: $x\sin(1/y)\to0$, y luego $y\to0$ da 0, que coincide con el límite doble, como dice [Teorema 2.17](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-iterado). Primero $y\to0$ con $x\ne0$ fijo: $x\sin(1/y)$ oscila entre $-|x|$ y $|x|$ y no tiene límite; ese iterado no existe.

**Ejercicio 2.7** ★★☆. ¿Para qué valores de $c$ es vacía la superficie de nivel $x^2+y^2-z^2=c$ cortada con el plano $z=1$? ¿Y con el plano $z=0$?

**Pista.** El corte con $z=k$ es $x^2+y^2=c+k^2$.

**Solución.** Con $z=1$ el corte es $x^2+y^2=c+1$, vacío si $c<-1$. Con $z=0$ es $x^2+y^2=c$, vacío si $c<0$: es el hueco entre las dos hojas del hiperboloide.

**Ejercicio 2.8** ★★★. ¿Para qué valores de $\alpha>0$ existe $\displaystyle\lim_{(x,y)\to(0,0)}\frac{|x|^\alpha\,|y|}{x^2+y^2}$?

**Pista.** En polares, la expresión es $r^{\alpha-1}|\cos\theta|^\alpha|\sin\theta|$. Separa los casos $\alpha>1$, $\alpha=1$ y $\alpha<1$.

**Solución.** Si $\alpha>1$, la expresión está acotada por $r^{\alpha-1}\to0$, y el límite es 0. Si $\alpha=1$, vale $|\cos\theta\sin\theta|$, que depende de la dirección (0 en los ejes, $\tfrac12$ en la diagonal): no hay límite. Si $\alpha<1$, sobre la diagonal $y=x$ vale $\tfrac12|x|^{\alpha-1}$, que crece sin cota: no hay límite. Existe solo para $\alpha>1$.

**Ejercicio 2.9** ★★★. Demuestra que $f(x,y)=\sqrt{|xy|}$ es uniformemente continua en el cuadrado $[-2,2]^2$ pero no en $\mathbb R^2$.

**Pista.** En el cuadrado, Heine-Cantor. En el plano, compara $(n,0)$ con $(n,1/n)$.

**Solución.** $f$ es continua (composición de continuas) y el cuadrado es cerrado y acotado, así que por el teorema de Heine-Cantor es uniformemente continua ahí. En $\mathbb R^2$, los puntos $(n,0)$ y $(n,1/n)$ están a distancia $1/n$, que tiende a 0, y $f(n,1/n)-f(n,0)=1$. Con $\varepsilon=1/2$ ningún $\delta$ sirve: siempre hay un par de puntos más cercanos que $\delta$ con valores que difieren en 1.

## Con la IA

### Prompt para la IA: Busca el camino que rompe el límite

```
Dame cinco funciones de dos variables definidas fuera del origen, unas con límite en el origen y otras sin él, sin decirme cuáles. Para cada una, yo propondré un camino o una cota. Si digo que el límite no existe, pídeme los dos caminos; si digo que existe, pídeme la cota y revisa que no dependa de la dirección.
```

### Prompt para la IA: Lee un mapa topográfico conmigo

```
Describe con palabras un mapa de curvas de nivel inventado, con dos cumbres, un collado y un valle, dando los niveles y por dónde pasan las curvas. Hazme preguntas: dónde está el punto más alto, por dónde subiría con menos pendiente, dónde hay un punto de silla. Corrígeme usando solo lo que dice el mapa.
```

## La idea clave

Un campo escalar asigna un número a cada punto de una región de $\mathbb R^n$. Con dos variables se ve como una superficie o como un mapa de curvas de nivel, que se juntan donde el relieve es empinado; con tres, sus superficies de nivel dibujan cuádricas y otras superficies. Las bolas abiertas dan sentido a «cerca», y con ellas se definen los puntos interiores y de frontera, los conjuntos abiertos y cerrados y el límite. El límite exige el mismo valor por todos los caminos: dos caminos distintos bastan para negarlo, y para probarlo hace falta una cota que no dependa de la dirección. En varias variables hay infinitos caminos para acercarse a un punto, y el límite tiene que dar lo mismo por todos.

## Pruébate

### Pruébate

- **¿Qué forma tiene la curva de nivel 3 de la sierra y dónde se cruza?**
  Respuesta: Es un ocho, $(x^2-1)^2+y^2=1$, que se cruza en El Paso, el origen.
- **Si dos curvas de nivel vecinas están muy juntas en el mapa, ¿qué dice eso del terreno?**
  Respuesta: Que es empinado: el mismo desnivel ocurre en poca distancia horizontal.
- **¿Por qué el dominio de $\sqrt{y-x^2}+\ln(4-x^2-y^2)$ no es abierto ni cerrado?**
  Respuesta: Contiene el borde de la parábola (no todos sus puntos son interiores) y no contiene el arco de la circunferencia (no contiene toda su frontera).
- **¿Qué valor tiene $xy/(x^2+y^2)$ sobre la recta $y=2x$?**
  Respuesta: $2/5$, que es $m/(1+m^2)$ con $m=2$.
- **¿Basta que todas las rectas por el origen den el mismo límite?**
  Respuesta: No: en $xy^2/(x^2+y^4)$ todas dan 0 y la parábola $x=y^2$ da $\tfrac12$.
- **¿Qué superficie es $x^2+y^2-z^2=-1$?**
  Respuesta: Un hiperboloide de dos hojas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un segundo de arco y por qué la resolución de los modelos de elevación como el SRTM se da en segundos de arco y no en metros?
   Pista: busca «arc-second DEM resolution latitude».
2. ¿Por qué en $\mathbb R^n$ todas las normas definen los mismos conjuntos abiertos, y qué falla en dimensión infinita?
   Pista: busca «equivalence of norms finite dimensional proof».
3. ¿Qué es un espacio métrico y cuáles de las definiciones de este capítulo (bola, abierto, límite) se pueden copiar tal cual?
   Pista: busca «metric space open ball topology».
4. ¿Cómo funciona el algoritmo *marching cubes* para dibujar superficies de nivel en imágenes médicas, y por qué estuvo patentado?
   Pista: busca «marching cubes Lorensen Cline 1987 patent».
5. ¿Por qué en los mapas del tiempo el viento sopla casi paralelo a las isobaras y no de la alta a la baja presión?
   Pista: busca «geostrophic wind isobars Coriolis».

## Para saber más

### Para saber más

- [Functions of several variables (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/MultiVrbleFcns.aspx) · dominios, curvas y superficies de nivel con ejemplos, en inglés
- [Limits (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/Limits.aspx) · límites en varias variables y el método de los caminos, en inglés
- [matplotlib.pyplot.contour](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contour.html) · la función de la práctica, con sus opciones, en inglés
- [3D surface (Matplotlib)](https://matplotlib.org/stable/gallery/mplot3d/surface3d.html) · el ejemplo oficial de plot_surface, en inglés
- [Shuttle Radar Topography Mission (Wikipedia)](https://en.wikipedia.org/wiki/Shuttle_Radar_Topography_Mission) · la misión que midió el relieve de casi toda la Tierra, en inglés
- [OpenTopography](https://www.opentopography.org/) · modelos digitales de elevación públicos para descargar y visualizar, en inglés

---

# Derivadas parciales, direccionales y diferenciabilidad

*En la sierra de los Dos Cerros, una caminante parada en el punto P = (1/2, 1/2) quiere saber cuánto sube si camina hacia el este, cuánto si camina hacia el norte y cuánto en cualquier otra dirección. Cada pregunta se responde con una derivada de una variable: se corta el relieve con un plano vertical y se mide la pendiente del perfil. Pero tener pendiente en todas las direcciones no basta para tener un plano tangente: hay funciones con todas sus derivadas direccionales que ni siquiera son continuas. Este capítulo define la derivada de verdad, la mejor aproximación lineal, con su matriz jacobiana; demuestra que las parciales continuas la garantizan y prueba el teorema de Schwarz sobre las parciales cruzadas, con el ejemplo donde fallan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html) dibujó la sierra de los Dos Cerros: el relieve

$$
h(x,y)=4-(x^2-1)^2-y^2,
$$

con $x$ y $y$ en kilómetros hacia el este y hacia el norte, y la altura en hectómetros (cientos de metros). Tiene dos cumbres, el **Cerro Oeste** $(-1,0)$ y el **Cerro Este** $(1,0)$, de 400 m, y entre ellas **El Paso** $(0,0)$, a 300 m. Ese capítulo también mostró que en varias variables un límite puede depender del camino. Aquí se deriva, y el mismo problema reaparece: una función puede tener pendiente en todas las direcciones sin ser derivable.

En una variable, la derivada del [capítulo 4 de Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html) tiene tres caras que coinciden: la pendiente de la tangente, el límite de un cociente y la mejor aproximación lineal. En varias variables se separan. La pendiente en una dirección es fácil de definir y no basta; la aproximación lineal es la definición buena.

## Derivadas parciales: congelar todas las variables menos una

> **Imagínalo así.** Imagina que la sierra es una mesa de arena y la cortas con un cuchillo vertical que va de oeste a este, justo por donde estás parado. La cara del corte es un perfil, una curva de una sola variable: la altura según cuánto avances hacia el este. Su pendiente en tu posición dice cuánto subes por cada kilómetro hacia el este. Cortar de sur a norte da otro perfil y otra pendiente. Cada corte deja quieta una coordenada y mueve la otra.

Ese corte es una **derivada parcial** (*partial derivative*): se fijan todas las variables menos una y se deriva como en una variable.

**Definición 3.1** (derivada parcial). Sea $f\colon U\to\mathbb R$ con $U\subset\mathbb R^n$ abierto y $\mathbf a\in U$. La **derivada parcial** de $f$ respecto de $x_i$ en $\mathbf a$ es

$$
\frac{\partial f}{\partial x_i}(\mathbf a)=\lim_{t\to0}\frac{f(\mathbf a+t\,\mathbf e_i)-f(\mathbf a)}{t},\tag{3.1}
$$

si el límite existe, donde $\mathbf e_i$ es el $i$-ésimo vector de la base canónica. En dos variables se escribe $f_x=\dfrac{\partial f}{\partial x}$ y $f_y=\dfrac{\partial f}{\partial y}$.

Como $U$ es abierto, hay una bola $B(\mathbf a,r)\subset U$ (las bolas y los abiertos son del [cap. 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html)), y $f(\mathbf a+t\mathbf e_i)$ está definida para $|t|<r$. La función $t\mapsto f(\mathbf a+t\mathbf e_i)$ es de una sola variable, y todas las reglas de Cálculo sirven: para hallar $f_x$ se deriva respecto de $x$ tratando $y$ como una constante.

**Ejemplo 3.2** (las parciales de la sierra). Derivando $h$ respecto de $x$ con $y$ fija, y respecto de $y$ con $x$ fija:

$$
h_x(x,y)=-4x(x^2-1),\qquad h_y(x,y)=-2y .\tag{3.2}
$$

En $P=(\tfrac12,\tfrac12)$ la altura es $h(P)=\tfrac{51}{16}\approx3{,}19$ hm, y $h_x(P)=\tfrac32$, $h_y(P)=-1$. Hacia el este el terreno sube $1{,}5$ hm por km (150 m por cada kilómetro); hacia el norte baja $1$ hm por km. En las dos cumbres y en El Paso, $h_x=h_y=0$: el terreno es plano en las dos direcciones de los ejes.

*Diagrama: **Dos cortes por el punto P.** El plano $y=\tfrac12$ corta la sierra en el perfil naranja, $h(x,\tfrac12)=\tfrac{15}{4}-(x^2-1)^2$, que en $P$ sube con pendiente $\tfrac32$. El plano $x=\tfrac12$ la corta en el perfil morado, $h(\tfrac12,y)=\tfrac{55}{16}-y^2$, que en $P$ baja con pendiente $-1$. Las rectas punteadas son las tangentes a cada perfil.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-1))

*Diagrama: **Cada parcial es la derivada de una función de una variable.** A la izquierda, el perfil de la sierra a lo largo de $y=\tfrac12$, con sus dos picos, y la tangente en $x=\tfrac12$. A la derecha, el perfil a lo largo de $x=\tfrac12$, una parábola, y su tangente en $y=\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-2))

En tres o más variables es igual. Con $f(x,y,z)=x\,e^{yz}$: $f_x=e^{yz}$, $f_y=xz\,e^{yz}$ y $f_z=xy\,e^{yz}$. Cada parcial mide la sensibilidad de $f$ a una sola variable cuando las demás no se mueven; por eso los economistas hablan del efecto de una variable *ceteris paribus*, «lo demás constante».

Las parciales viven en el software de mapas. Un **modelo digital de elevación** (*digital elevation model*, DEM), como los que la misión **SRTM** (*Shuttle Radar Topography Mission*, misión topográfica del radar del transbordador) de la NASA levantó desde el transbordador en el año 2000, es una cuadrícula de alturas. Para calcular la pendiente de cada celda, programas como `gdaldem slope` de **GDAL** (*Geospatial Data Abstraction Library*, biblioteca de abstracción de datos geoespaciales) estiman $\partial z/\partial x$ y $\partial z/\partial y$ con cocientes de diferencias entre celdas vecinas: la [(3.1)](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#eq:cv03-parcial) con un $t$ del tamaño de la celda.

## Derivadas direccionales

La caminante no está obligada a ir al este o al norte. Para una dirección cualquiera, dada por un vector unitario $\mathbf u$, el corte se hace con el plano vertical que contiene a $\mathbf u$.

**Definición 3.3** (derivada direccional). Sea $\mathbf u\in\mathbb R^n$ con $\|\mathbf u\|=1$. La **derivada direccional** (*directional derivative*) de $f$ en $\mathbf a$ en la dirección $\mathbf u$ es

$$
D_{\mathbf u}f(\mathbf a)=\lim_{t\to0}\frac{f(\mathbf a+t\mathbf u)-f(\mathbf a)}{t},\tag{3.3}
$$

si el límite existe. Equivale a $\varphi'(0)$, donde $\varphi(t)=f(\mathbf a+t\mathbf u)$ es el perfil en esa dirección.

Con $\mathbf u=\mathbf e_i$ se recupera la parcial: $D_{\mathbf e_i}f=\partial f/\partial x_i$. Se pide $\|\mathbf u\|=1$ para que $t$ mida distancia: con $\mathbf u$ de largo 2 el cociente daría el doble. Y si se da la vuelta, la pendiente cambia de signo: $D_{-\mathbf u}f(\mathbf a)=-D_{\mathbf u}f(\mathbf a)$, como se ve cambiando $t$ por $-t$.

**Ejemplo 3.4** (una dirección cualquiera en la sierra). En $P=(\tfrac12,\tfrac12)$, con $\mathbf u=(\tfrac35,\tfrac45)$, el perfil es

$$
\varphi(t)=4-\Bigl(\bigl(\tfrac12+\tfrac35t\bigr)^2-1\Bigr)^2-\bigl(\tfrac12+\tfrac45t\bigr)^2 .
$$

Por la regla de la cadena de una variable, $\varphi'(t)=-2\bigl((\tfrac12+\tfrac35t)^2-1\bigr)\cdot2(\tfrac12+\tfrac35t)\cdot\tfrac35-2(\tfrac12+\tfrac45t)\cdot\tfrac45$, y en $t=0$:

$$
D_{\mathbf u}h(P)=-2\cdot\bigl(-\tfrac34\bigr)\cdot1\cdot\tfrac35-\tfrac45=\tfrac{9}{10}-\tfrac{8}{10}=\tfrac1{10}.
$$

En esa dirección, casi al norte-noreste, el camino es casi plano: sube 10 m por km. Hacia el noreste, $\mathbf u=(1,1)/\sqrt2$, la misma cuenta da $\tfrac{1}{2\sqrt2}\approx0{,}354$.

Una regularidad salta a la vista: en los tres casos $D_{\mathbf u}h(P)=\tfrac32u_1-u_2$, una combinación lineal de las componentes de $\mathbf u$ con las parciales como coeficientes. No es casualidad, y tampoco es automático: la sección sobre diferenciabilidad muestra que eso pasa cuando la función es diferenciable, y el [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) lo escribe como un producto escalar.

*Diagrama: **Dieciséis direcciones desde P.** Sobre el mapa de curvas de nivel, cada flecha sale de $P$ en una dirección y mide $|D_{\mathbf u}h(P)|$: naranja si el camino sube, azul si baja. La tabla da los valores en hectómetros por kilómetro. La subida más fuerte, $1{,}803$, apunta al este-sudeste, y hay dos direcciones en las que el camino es plano.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-3))

> **Laboratorio interactivo: Corta el relieve con un plano vertical en cualquier dirección y mira la pendiente de la curva que queda**
>
> Elige el punto con los deslizadores y gira la dirección $\theta$ del corte. Arriba, el plano vertical corta la sierra en el perfil naranja; abajo, ese perfil como función de una variable, con su tangente en el punto. La lectura compara el cociente de la definición con $t=0{,}0001$ y la derivada exacta, y avisa cuándo es una parcial.
>
> Mueve θ y mira cambiar el perfil y su pendiente en el punto. Con θ = 0° el corte va hacia el este y su pendiente es la parcial hₓ; con 90°, hacia el norte, y da h_y. Arrastra sobre la figura de arriba para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-lab-1

## Una función con todas las derivadas direccionales que no es continua

En una variable, derivable implica continua. En varias, tener parciales no lo implica. El [cap. 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html) estudió

$$
q(x,y)=\frac{xy}{x^2+y^2},\qquad q(0,0)=0,
$$

que vale $\tfrac12$ sobre la recta $y=x$ y no es continua en el origen. Sin embargo, $q(t,0)=q(0,t)=0$ para todo $t$, así que $q_x(0,0)=q_y(0,0)=0$. Las dos parciales existen porque solo miran dos rectas, justo las dos donde $q$ es nula.

La tentación es pedir más: todas las direcciones a la vez. Tampoco alcanza, porque una recta, por muchas que se tomen, sigue siendo una recta, y la función puede esconder su salto en una curva.

> **Imagínalo así.** Piensa en un faro que ilumina el origen desde todas las direcciones, una a la vez, con un haz recto y fino. En cada haz todo parece en orden. Pero una cresta curva, que entra al origen tangente a uno de los haces sin seguir ninguno, nunca queda iluminada entera. Las derivadas direccionales son esos haces; la cresta es la parábola $y=x^2$ del ejemplo que sigue.

Antes de verlo, una forma de juzgar a ojo si una función tiene «plano tangente»: mirarla con una lupa que agranda por igual las tres direcciones. Si al acercarse la superficie se vuelve un plano, hay algo que buscar; si conserva una arista o una punta, no.

> **Laboratorio interactivo: Haz zoom en un punto de la superficie: si es diferenciable, se vuelve un plano**
>
> Elige la función y sube el zoom: cada paso agranda $\times2$ las tres direcciones alrededor del punto. La malla naranja es el plano que forman las parciales. La lectura da el mayor alejamiento entre la superficie y ese plano dividido entre el tamaño de la ventana: con la sierra se divide entre 2 a cada paso; con $\sqrt{|xy|}$ no baja nunca de 1.
>
> Sube el zoom paso a paso. La lupa agranda x, y y la altura por el mismo factor, así que una superficie diferenciable se aplana sobre su plano. Prueba √|xy|: se ve igual a todas las escalas. Arrastra sobre la figura para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-lab-2

**Proposición 3.5** (todas las direcciones, sin continuidad). Sea $g(x,y)=\dfrac{x^2y}{x^4+y^2}$ si $(x,y)\ne(0,0)$ y $g(0,0)=0$. Entonces $g$ tiene derivada direccional en el origen en todas las direcciones $\mathbf u=(a,b)$:

$$
D_{\mathbf u}g(0,0)=\frac{a^2}{b}\ \ \text{si } b\ne0,\qquad D_{\mathbf u}g(0,0)=0\ \ \text{si } b=0,
$$

y sin embargo $g$ no es continua en el origen.

La idea: por cada recta $g$ tiende a 0, pero sobre la parábola $y=x^2$ vale siempre $\tfrac12$.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-cresta).** Si $b\ne0$, para $t\ne0$,

$$
\frac{g(ta,tb)-g(0,0)}{t}=\frac{1}{t}\cdot\frac{t^3a^2b}{t^4a^4+t^2b^2}=\frac{a^2b}{t^2a^4+b^2}\ \xrightarrow[t\to0]{}\ \frac{a^2b}{b^2}=\frac{a^2}{b}.
$$

Si $b=0$, $\mathbf u=(\pm1,0)$ y $g(\pm t,0)=0$, así que el cociente es $0$. Para la continuidad, sobre la parábola $y=x^2$ con $x\ne0$: $g(x,x^2)=\dfrac{x^4}{x^4+x^4}=\tfrac12$. Los puntos $(x,x^2)$ tienden al origen cuando $x\to0$, y $g$ en ellos no tiende a $g(0,0)=0$. $\blacksquare$

∎

Más aún: sobre cada parábola $y=mx^2$, $g=\dfrac{m}{1+m^2}$, constante. Las curvas de nivel de $g$ son parábolas que se juntan en el origen, y en cualquier entorno del origen $g$ toma todos los valores entre $-\tfrac12$ y $\tfrac12$.

*Diagrama: **Un salto escondido en las parábolas.** Las curvas de nivel de $g$ son parábolas $y=mx^2$: naranjas donde $g>0$, azules donde $g<0$, con $g=\tfrac12$ sobre $y=x^2$ y $g=-\tfrac12$ sobre $y=-x^2$. Las rectas punteadas atraviesan todas las parábolas, y por ellas $g\to0$. A la derecha, los valores y las derivadas direccionales.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-4))

> **Laboratorio interactivo: x²y/(x⁴ + y²) tiene todas las derivadas direccionales en el origen: acércate por la parábola y = x² y mira el valor quedarse en 1/2**
>
> Elige el camino y acércate al origen con el deslizador. Por la parábola $y=mx^2$ el punto naranja recorre una curva de nivel y $g$ no cambia; con $m=1$ se queda en la cresta, a altura $\tfrac12$. Por una recta, $g\to0$ y la lectura muestra el cociente $g(t\mathbf u)/t$ acercándose a $a^2/b$. Arrastra la superficie para ver la cresta y el valle.
>
> Con la parábola y = x² (m = 1), acércate al origen: g se queda en 1/2. Cambia a una recta: g baja a 0, y el cociente g(t u)/t da la derivada direccional. Arrastra sobre la figura para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-lab-3

La fórmula $D_{\mathbf u}g(0,0)=a^2/b$ tiene un segundo defecto: no es lineal en $\mathbf u$. Con $\mathbf u=(1,1)/\sqrt2$ da $\tfrac{1}{\sqrt2}$, y con $\mathbf u=(1,-1)/\sqrt2$ da $-\tfrac1{\sqrt2}$, pero con $\mathbf u=(0,1)$ da $0$, y ninguna combinación lineal $\alpha u_1+\beta u_2$ produce esos tres valores. La sección siguiente muestra que una función diferenciable no puede hacer eso.

## Diferenciabilidad: la aproximación lineal y la matriz jacobiana

La salida es volver a la tercera cara de la derivada. En una variable, $f$ es derivable en $a$ si y solo si

$$
f(a+h)=f(a)+f'(a)\,h+r(h)\qquad\text{con}\quad \frac{r(h)}{h}\to0,
$$

como prueba el [capítulo 7 de Análisis real](https://aaramirez.github.io/mate-analisis-real/07-derivada.html): la recta tangente aproxima a $f$ con un error que se apaga más rápido que $h$. Esa frase se generaliza sin cambios si «multiplicar por el número $f'(a)$» se reemplaza por «aplicar una transformación lineal», y $|h|$ por la norma $\|\mathbf h\|$.

**Definición 3.6** (función diferenciable). Sea $f\colon U\to\mathbb R^m$ con $U\subset\mathbb R^n$ abierto y $\mathbf a\in U$. La función $f$ es **diferenciable** (*differentiable*) en $\mathbf a$ si existe una transformación lineal $T\colon\mathbb R^n\to\mathbb R^m$ tal que

$$
\lim_{\mathbf h\to\mathbf 0}\frac{\|f(\mathbf a+\mathbf h)-f(\mathbf a)-T\mathbf h\|}{\|\mathbf h\|}=0 .\tag{3.4}
$$

$T$ se llama la **diferencial** (*differential* o *total derivative*) de $f$ en $\mathbf a$ y su matriz es $Df(\mathbf a)$. La función $f$ es diferenciable en $U$ si lo es en cada punto.

El límite es en $\mathbf h\in\mathbb R^n$, por **todos** los caminos a la vez, con el sentido del [cap. 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html). Esa es la diferencia con las direccionales, que solo se acercan por rectas. Las transformaciones lineales y sus matrices son las del [capítulo 10 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html).

**Ejemplo 3.7** (el producto xy es diferenciable). Con $f(x,y)=xy$ en $(a,b)$ y $\mathbf h=(h,k)$: $f(a+h,b+k)-ab=bh+ak+hk$. La parte lineal es $T(h,k)=bh+ak$ y el resto es $hk$. Como $|hk|\le\tfrac12(h^2+k^2)$,

$$
\frac{|hk|}{\|\mathbf h\|}\le\tfrac12\|\mathbf h\|\to0 .
$$

Así $f$ es diferenciable en todo punto, con $Df(a,b)=(b\ \ a)$, la fila de sus parciales.

Ese último hecho es general: si la diferencial existe, sus entradas tienen que ser las parciales, y además decide todas las direccionales.

**Proposición 3.8** (lo que da la diferenciabilidad). Si $f$ es diferenciable en $\mathbf a$ con diferencial $T$, entonces:

1. $f$ es continua en $\mathbf a$;
2. para todo $\mathbf u$ unitario existe $D_{\mathbf u}f(\mathbf a)=T\mathbf u$, que es lineal en $\mathbf u$;
3. en particular, la columna $j$ de la matriz de $T$ es $\partial f/\partial x_j(\mathbf a)$, y $T$ es única.

La idea: la ecuación [(3.4)](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#eq:cv03-diferenciable) vale por todos los caminos, en particular por las rectas $\mathbf h=t\mathbf u$.

**Demostración · [Proposición 3.8](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-consecuencias).** Sea $r(\mathbf h)=f(\mathbf a+\mathbf h)-f(\mathbf a)-T\mathbf h$, de modo que $\|r(\mathbf h)\|/\|\mathbf h\|\to0$.

(1) Toda transformación lineal de $\mathbb R^n$ en $\mathbb R^m$ es acotada: existe $C$ con $\|T\mathbf h\|\le C\|\mathbf h\|$ (basta escribir $\mathbf h=\sum h_j\mathbf e_j$ y usar la desigualdad triangular). Entonces $\|f(\mathbf a+\mathbf h)-f(\mathbf a)\|\le C\|\mathbf h\|+\|r(\mathbf h)\|$, y los dos términos tienden a $0$.

(2) Con $\mathbf h=t\mathbf u$, $t\ne0$, la linealidad da $T(t\mathbf u)=tT\mathbf u$, y

$$
\frac{f(\mathbf a+t\mathbf u)-f(\mathbf a)}{t}-T\mathbf u=\frac{r(t\mathbf u)}{t},\qquad \Bigl\|\frac{r(t\mathbf u)}{t}\Bigr\|=\frac{\|r(t\mathbf u)\|}{\|t\mathbf u\|}\to0 .
$$

Así el cociente de [(3.3)](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#eq:cv03-direccional) tiende a $T\mathbf u$.

(3) Con $\mathbf u=\mathbf e_j$, (2) dice que $T\mathbf e_j$, la columna $j$ de la matriz, es $\partial f/\partial x_j(\mathbf a)$. Como las columnas quedan determinadas por $f$, $T$ es única. $\blacksquare$

∎

Para una $f$ con valores en $\mathbb R^m$, la parcial $\partial f/\partial x_j$ se toma componente a componente; por eso la matriz se arma así.

**Definición 3.9** (matriz jacobiana). Si $f=(f_1,\dots,f_m)$ tiene todas sus parciales en $\mathbf a$, su **matriz jacobiana** (*Jacobian matrix*) es la matriz $m\times n$

$$
Df(\mathbf a)=\begin{pmatrix}\dfrac{\partial f_1}{\partial x_1}&\cdots&\dfrac{\partial f_1}{\partial x_n}\\ \vdots&&\vdots\\ \dfrac{\partial f_m}{\partial x_1}&\cdots&\dfrac{\partial f_m}{\partial x_n}\end{pmatrix}(\mathbf a).
$$

La fila $i$ son las parciales de la componente $f_i$; la columna $j$ dice cómo se mueve $f$ cuando solo cambia $x_j$.

Una $f$ puede tener matriz jacobiana sin ser diferenciable: $q$ y $g$ tienen la matriz nula en el origen. La definición pide que esa matriz, además, aproxime bien. Tres casos conocidos caben en ella. Si $n=1$, $f$ es una curva $\mathbf r(t)$ y $D\mathbf r(t)$ es la columna $\mathbf r'(t)$, la velocidad del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html). Si $m=1$, $Df(\mathbf a)$ es una fila, la que el [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) convierte en el gradiente. Y una $f$ con valores en $\mathbb R^m$ es diferenciable si y solo si cada componente lo es, porque la norma de un vector tiende a 0 si y solo si cada componente tiende a 0.

**Ejemplo 3.10** (la sierra, el cuadrado y las polares). **(a)** La sierra en $P$: $Dh(P)=\bigl(\tfrac32\ \ -1\bigr)$, y la aproximación lineal es $h(P+\mathbf h)\approx\tfrac{51}{16}+\tfrac32h_1-h_2$. Para el punto $(0{,}6;\ 0{,}45)$, con $\mathbf h=(0{,}1;\ -0{,}05)$, da $3{,}1875+0{,}15+0{,}05=3{,}3875$; el valor exacto es $3{,}3879$. El error, $0{,}0004$, es de segundo orden. **(b)** $F(x,y)=(x^2-y^2,\,2xy)$, el cuadrado de un número complejo:

$$
DF(x,y)=\begin{pmatrix}2x&-2y\\2y&2x\end{pmatrix},\qquad DF(1,\tfrac12)=\begin{pmatrix}2&-1\\1&2\end{pmatrix}.
$$

**(c)** Las coordenadas polares, $F(r,\theta)=(r\cos\theta,\,r\sin\theta)$, tienen $DF=\begin{pmatrix}\cos\theta&-r\sin\theta\\ \sin\theta&r\cos\theta\end{pmatrix}$, cuyo determinante es $r$. El [cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html) hace de ese número el factor que convierte áreas.

*Diagrama: **Acercarse a P.** Tres mapas de la sierra centrados en $P$, cada uno con una ventana cuatro veces más chica: 2 km, 500 m y 125 m de lado. Las curvas de nivel pasan de dobladas a rectas paralelas e igualmente espaciadas. Eso es la diferenciabilidad vista en un mapa: de cerca, $h$ es una función lineal más una constante.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-5))

*Diagrama: **La matriz jacobiana imita a F.** El cuadradito de lado $0{,}4$ con esquina en $\mathbf a=(1,\tfrac12)$ va por $F(x,y)=(x^2-y^2,2xy)$ a un cuadrilátero de lados curvos (azul). El paralelogramo naranja es $F(\mathbf a)+DF(\mathbf a)\cdot(\text{cuadradito})$: sus lados son las columnas $(2,1)$ y $(-1,2)$ por $0{,}4$. Cerca de la esquina las dos figuras se confunden.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-6))

> **Laboratorio interactivo: Aplica una función de ℝ² en ℝ² a un cuadradito y compara su imagen con el paralelogramo que da la matriz jacobiana**
>
> Elige la función, la esquina $\mathbf a$ y el lado $\varepsilon$. A la izquierda, el cuadradito; a la derecha, su imagen curva y el paralelogramo de $DF(\mathbf a)$, con sus dos columnas como flechas. La lectura da la matriz y el error dividido entre $\varepsilon$, que se achica con $\varepsilon$; también compara el área de la imagen con el determinante.
>
> Achica ε y mira cómo la imagen curva y el paralelogramo naranja se vuelven indistinguibles: eso es ser diferenciable. Las dos flechas naranjas son las columnas de DF(a) multiplicadas por ε.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-lab-4

La [Proposición 3.8](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-consecuencias) da un criterio rápido para descartar: si $f$ no es continua en $\mathbf a$, o si alguna direccional falta o no es lineal en $\mathbf u$, $f$ no es diferenciable. Así quedan fuera $q$ y $g$ en el origen. El caso de $\sqrt{|xy|}$ es más fino: es continua, sus parciales en el origen son $0$, pero sobre la diagonal $\sqrt{|t\cdot t|}=|t|$, y el cociente $|t|/t$ no tiene límite: falta la direccional en $(1,1)/\sqrt2$.

*Diagrama: **Qué implica qué.** Las flechas azules son teoremas: parciales continuas implica diferenciable (sección siguiente); diferenciable implica continua y todas las direccionales, lineales en $\mathbf u$, y eso implica que existen las parciales. Ninguna flecha se invierte; junto a cada vuelta punteada va su contraejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-7))

> **En la práctica.** **Jacobianas que calcula la máquina.** Los programas que entrenan redes neuronales o simulan robots necesitan matrices jacobianas de funciones con miles de variables, y no las escriben a mano. La **diferenciación automática** (*automatic differentiation*) las obtiene ejecutando la regla de la cadena del [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) operación por operación: `torch.autograd.functional.jacobian` en PyTorch y `jax.jacfwd` o `jax.jacrev` en **JAX** (la biblioteca de Google para cálculo numérico con diferenciación automática) devuelven $Df(\mathbf a)$ exacta salvo el redondeo. En robótica, la jacobiana de un brazo convierte las velocidades de sus articulaciones en la velocidad de la pinza, y su determinante señala las posturas en que el brazo pierde movilidad. SymPy la da en forma simbólica con `Matrix.jacobian`.

## Condición suficiente: parciales continuas

Comprobar [(3.4)](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#eq:cv03-diferenciable) con un límite en $\mathbb R^n$ es trabajoso. En la práctica casi nunca hace falta, gracias a un criterio que solo mira las parciales.

**Teorema 3.11** (condición suficiente de diferenciabilidad). Sea $f\colon U\to\mathbb R$, $U\subset\mathbb R^n$ abierto. Si todas las parciales $\partial f/\partial x_j$ existen en una bola $B(\mathbf a,r)\subset U$ y son continuas en $\mathbf a$, entonces $f$ es diferenciable en $\mathbf a$.

La idea: ir de $\mathbf a$ a $\mathbf a+\mathbf h$ por una escalera de tramos paralelos a los ejes. En cada tramo solo cambia una variable, y el teorema del valor medio de una variable ([capítulo 5 de Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)) cambia el incremento por una parcial en un punto intermedio. La continuidad de las parciales hace que esos puntos intermedios no importen.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-suficiente).** Se hace para $n=2$; con $n$ variables la escalera tiene $n$ tramos y la cuenta es la misma. Sea $\mathbf a=(a_1,a_2)$ y $\mathbf h=(h_1,h_2)$ con $\|\mathbf h\|<r$; los puntos de la escalera están en la bola, que es convexa. Se escribe

$$
f(\mathbf a+\mathbf h)-f(\mathbf a)=\bigl[f(a_1+h_1,a_2)-f(a_1,a_2)\bigr]+\bigl[f(a_1+h_1,a_2+h_2)-f(a_1+h_1,a_2)\bigr].
$$

En el primer corchete solo cambia $x$: la función $s\mapsto f(s,a_2)$ es derivable entre $a_1$ y $a_1+h_1$ con derivada $f_x(s,a_2)$, y el valor medio da un $\xi_1$ entre ellos con

$$
f(a_1+h_1,a_2)-f(a_1,a_2)=h_1\,f_x(\xi_1,a_2).
$$

En el segundo solo cambia $y$, y da un $\xi_2$ entre $a_2$ y $a_2+h_2$ con $f(a_1+h_1,a_2+h_2)-f(a_1+h_1,a_2)=h_2\,f_y(a_1+h_1,\xi_2)$. Con $T\mathbf h=h_1f_x(\mathbf a)+h_2f_y(\mathbf a)$, el resto es

$$
r(\mathbf h)=h_1\bigl[f_x(\xi_1,a_2)-f_x(\mathbf a)\bigr]+h_2\bigl[f_y(a_1+h_1,\xi_2)-f_y(\mathbf a)\bigr].
$$

Los puntos $(\xi_1,a_2)$ y $(a_1+h_1,\xi_2)$ están a distancia menor que $\|\mathbf h\|$ de $\mathbf a$, así que tienden a $\mathbf a$ cuando $\mathbf h\to\mathbf 0$, y por la continuidad de $f_x$ y $f_y$ en $\mathbf a$ los dos corchetes tienden a $0$. Como $|h_1|,|h_2|\le\|\mathbf h\|$,

$$
\frac{|r(\mathbf h)|}{\|\mathbf h\|}\le\bigl|f_x(\xi_1,a_2)-f_x(\mathbf a)\bigr|+\bigl|f_y(a_1+h_1,\xi_2)-f_y(\mathbf a)\bigr|\to0. \qquad\blacksquare
$$

∎

*Diagrama: **Una escalera de dos tramos.** Dentro de la bola $B(\mathbf a,r)$ se va de $\mathbf a$ a $\mathbf a+\mathbf h$ primero en horizontal (naranja) y después en vertical (morado). En cada tramo el valor medio da un punto, $\xi_1$ o $\xi_2$; a la derecha, los cuatro pasos de la cuenta.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-8))

**Definición 3.12** (funciones de clase C¹). $f$ es de **clase $C^1$** en $U$ (*continuously differentiable*) si todas sus parciales existen y son continuas en $U$.

Por el teorema, toda función $C^1$ es diferenciable. Los polinomios lo son, y también las sumas, productos, cocientes (donde el denominador no se anula) y composiciones de funciones elementales, porque sus parciales salen con las reglas de una variable y son continuas. La sierra $h$ es un polinomio: es diferenciable en todo $\mathbb R^2$, y por eso la lupa del laboratorio de la sección anterior la aplana en cualquier punto.

La condición es suficiente pero no necesaria. La función $f(\mathbf x)=\|\mathbf x\|^2\sin(1/\|\mathbf x\|)$, con $f(\mathbf 0)=0$, cumple $|f(\mathbf h)|\le\|\mathbf h\|^2$, así que es diferenciable en el origen con diferencial nula; pero $f_x(x,0)=2x\sin(1/|x|)-\operatorname{sgn}(x)\cos(1/|x|)$ oscila entre $-1$ y $1$ cerca de $0$ y no es continua ahí.

*Diagrama: **Un orden para decidir.** Primero se descarta lo fácil: discontinuidad o parciales que faltan. Si las parciales son continuas, el teorema decide. Si no, se arma la candidata $L=Df(\mathbf a)$ con las parciales y se estudia el cociente del resto. El atajo de la derecha refuta sin calcular límites en $\mathbb R^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-10))

## Derivadas de orden superior y el teorema de Schwarz sobre las parciales cruzadas

Las parciales de $f$ son funciones, y se pueden derivar otra vez. Con dos variables hay cuatro **derivadas parciales segundas** (*second-order partial derivatives*). En este curso, el orden de los subíndices es el orden en que se deriva:

$$
f_{xx}=\frac{\partial^2f}{\partial x^2},\qquad f_{xy}=(f_x)_y=\frac{\partial^2f}{\partial y\,\partial x},\qquad f_{yx}=(f_y)_x=\frac{\partial^2f}{\partial x\,\partial y},\qquad f_{yy}=\frac{\partial^2f}{\partial y^2}.
$$

$f_{xy}$ y $f_{yx}$ son las **parciales cruzadas** (*mixed partial derivatives*). En la sierra, de [(3.2)](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#eq:cv03-parciales-h): $h_{xx}=4-12x^2$, $h_{yy}=-2$ y $h_{xy}=h_{yx}=0$. En las cumbres $h_{xx}=-8$, y en El Paso $h_{xx}=4$: el perfil este-oeste es cóncavo en una cumbre y convexo en el paso. El [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) ordena estas cuatro derivadas en una matriz y con ellas clasifica cumbres y pasos.

Con $f(x,y)=x^2y^3+e^{xy}$: $f_x=2xy^3+ye^{xy}$, $f_y=3x^2y^2+xe^{xy}$, y

$$
f_{xy}=6xy^2+e^{xy}+xye^{xy}=f_{yx}.
$$

Las cruzadas coinciden, aunque se calcularon por caminos distintos. No es casualidad.

**Teorema 3.13** (Schwarz). Sea $f\colon U\to\mathbb R$, $U\subset\mathbb R^2$ abierto. Si $f_x$, $f_y$, $f_{xy}$ y $f_{yx}$ existen en una bola $B(\mathbf a,r)\subset U$ y $f_{xy}$ y $f_{yx}$ son continuas en $\mathbf a$, entonces $f_{xy}(\mathbf a)=f_{yx}(\mathbf a)$.

La idea: la **segunda diferencia** en un rectángulo,

$$
\Delta(h,k)=f(a+h,b+k)-f(a+h,b)-f(a,b+k)+f(a,b),\tag{3.5}
$$

se puede leer por columnas o por filas. Por columnas, el valor medio dos veces la convierte en $hk\,f_{xy}$ en un punto del rectángulo; por filas, en $hk\,f_{yx}$ en otro punto. Al encoger el rectángulo, la continuidad hace que los dos números coincidan.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-schwarz).** Sea $\mathbf a=(a,b)$ y sean $h,k\ne0$ con el rectángulo de esquinas $(a,b)$ y $(a+h,b+k)$ dentro de la bola. Sea $\varphi(x)=f(x,b+k)-f(x,b)$, de modo que $\Delta=\varphi(a+h)-\varphi(a)$. Como $f_x$ existe en la bola, $\varphi$ es derivable con $\varphi'(x)=f_x(x,b+k)-f_x(x,b)$, y el valor medio da $\xi$ entre $a$ y $a+h$ con

$$
\Delta=h\bigl[f_x(\xi,b+k)-f_x(\xi,b)\bigr].
$$

Ahora $y\mapsto f_x(\xi,y)$ es derivable con derivada $f_{xy}(\xi,y)$, y el valor medio da $\eta$ entre $b$ y $b+k$ con $\Delta=hk\,f_{xy}(\xi,\eta)$. Con $\psi(y)=f(a+h,y)-f(a,y)$ se repite todo en el otro orden: primero en $y$ y después en $x$, y se obtiene $\Delta=hk\,f_{yx}(\xi',\eta')$ con $(\xi',\eta')$ en el rectángulo. Igualando y dividiendo entre $hk$,

$$
f_{xy}(\xi,\eta)=f_{yx}(\xi',\eta').
$$

Cuando $(h,k)\to(0,0)$, los dos puntos tienden a $\mathbf a$, y por la continuidad de las cruzadas en $\mathbf a$ el lado izquierdo tiende a $f_{xy}(\mathbf a)$ y el derecho a $f_{yx}(\mathbf a)$. $\blacksquare$

∎

*Diagrama: **La segunda diferencia, leída de dos maneras.** Las esquinas del rectángulo llevan signo $+$ (verde) o $-$ (naranja). Agrupando por columnas, $\Delta=hk\,f_{xy}(\xi,\eta)$; por filas, $\Delta=hk\,f_{yx}(\xi',\eta')$. Abajo, lo que pasa en el contraejemplo: $\Delta/(hk)$ depende de la forma del rectángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-diagrama-9))

El teorema se atribuye también a Clairaut, que lo usó en el siglo dieciocho con una demostración incompleta; Hermann Schwarz dio en 1873 una con hipótesis precisas. Las hipótesis importan, como muestra el ejemplo clásico de Peano.

**Ejemplo 3.14** (parciales cruzadas distintas). Sea $f(x,y)=\dfrac{xy(x^2-y^2)}{x^2+y^2}$ y $f(0,0)=0$. Como $f$ se anula sobre los ejes, $f_x(0,0)=f_y(0,0)=0$. Fuera del origen,

$$
f_x=\frac{y(x^4+4x^2y^2-y^4)}{(x^2+y^2)^2},\qquad f_y=\frac{x(x^4-4x^2y^2-y^4)}{(x^2+y^2)^2},
$$

así que sobre los ejes $f_x(0,y)=-y$ y $f_y(x,0)=x$ (también en el origen). Entonces

$$
f_{xy}(0,0)=\lim_{k\to0}\frac{f_x(0,k)-f_x(0,0)}{k}=-1,\qquad f_{yx}(0,0)=\lim_{h\to0}\frac{f_y(h,0)-f_y(0,0)}{h}=1 .
$$

¿Qué hipótesis falla? Fuera del origen $f_{xy}=f_{yx}=\dfrac{(x^2-y^2)(x^4+10x^2y^2+y^4)}{(x^2+y^2)^3}$, que vale $1$ sobre el eje $x$ y $-1$ sobre el eje $y$: no es continua en el origen. En el rectángulo, $\Delta(h,k)=f(h,k)$ y $\Delta/(hk)=\dfrac{h^2-k^2}{h^2+k^2}$, que depende de la forma del rectángulo y no solo de su tamaño.

Es un ejemplo fino: $|f_x|\le2|y|$ y $|f_y|\le2|x|$, así que $f$ es $C^1$ y diferenciable en todo el plano; solo fallan las derivadas segundas. Si todas las parciales de orden $\le k$ existen y son continuas, $f$ es de **clase $C^k$**, y aplicando Schwarz una y otra vez el orden de derivación no importa hasta el orden $k$. Para las funciones de este curso, que son $C^2$ salvo puntos aislados, $f_{xy}=f_{yx}$, y eso sostiene la simetría de la matriz del [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) y la identidad $\operatorname{rot}(\nabla f)=\mathbf 0$ del [cap. 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html).

> **Laboratorio interactivo: Calcula las parciales cruzadas de xy(x² − y²)/(x² + y²) en el origen y mira que dan 1 y −1: la hipótesis de Schwarz que falla**
>
> Mueve $h$ y $k$, los lados del rectángulo de la segunda diferencia, o usa los botones. A la izquierda, la superficie con el rectángulo apoyado en ella; a la derecha, el rectángulo de frente con el signo de cada esquina. La lectura da $\Delta/(hk)$ y las dos cruzadas: con $k\ll h$ se acerca a $1=f_{yx}(0,0)$ y con $h\ll k$ a $-1=f_{xy}(0,0)$.
>
> Achica k mucho más que h (botón o deslizadores) y mira Δ/(hk) acercarse a 1; al revés, a −1. Las dos parciales cruzadas en el origen son estos dos límites, tomados en distinto orden. Arrastra la superficie para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#03-lab-5

### Práctica (en la terminal): Parciales cruzadas con SymPy: el caso en que no conmutan

Vas a calcular con SymPy las parciales de $f=xy(x^2-y^2)/(x^2+y^2)$, las cruzadas en el origen con la definición y las cruzadas fuera del origen. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `parciales_cruzadas.py` dentro de `varias-variables`.

```
"""Parciales cruzadas de f = xy(x² − y²)/(x² + y²) en el origen, con SymPy.

Uso: python parciales_cruzadas.py
"""
import sympy as sp

x, y, h, k = sp.symbols("x y h k", real=True)
f = x * y * (x**2 - y**2) / (x**2 + y**2)   # y f(0, 0) = 0

# 1. Primeras parciales fuera del origen (reglas de derivación)
fx = sp.factor(sp.diff(f, x))
fy = sp.factor(sp.diff(f, y))
print("f_x =", fx)
print("f_y =", fy)

# 2. Primeras parciales en el origen, con la definición: f(h, 0) = f(0, k) = 0
print("f_x(0,0) =", sp.limit(f.subs({x: h, y: 0}) / h, h, 0))
print("f_y(0,0) =", sp.limit(f.subs({x: 0, y: k}) / k, k, 0))

# 3. Las parciales sobre los ejes: f_x(0, y) y f_y(x, 0)
fx_eje = sp.simplify(fx.subs(x, 0))
fy_eje = sp.simplify(fy.subs(y, 0))
print("f_x(0, y) =", fx_eje, "   f_y(x, 0) =", fy_eje)

# 4. Las cruzadas en el origen, otra vez con la definición
fxy0 = sp.limit((fx_eje.subs(y, k) - 0) / k, k, 0)   # derivar f_x respecto de y
fyx0 = sp.limit((fy_eje.subs(x, h) - 0) / h, h, 0)   # derivar f_y respecto de x
print("f_xy(0,0) =", fxy0, "   f_yx(0,0) =", fyx0)

# 5. Fuera del origen las cruzadas coinciden, pero no son continuas en (0, 0)
fxy = sp.factor(sp.diff(f, x, y))
print("f_xy - f_yx fuera del origen:", sp.simplify(fxy - sp.diff(f, y, x)))
print("f_xy =", fxy)
print("f_xy sobre el eje x:", sp.simplify(fxy.subs(y, 0)), "  sobre el eje y:", sp.simplify(fxy.subs(x, 0)))
m = sp.symbols("m", real=True)
print("f_xy sobre la recta y = m x:", sp.simplify(fxy.subs(y, m * x)))
```

2. Córrelo:

```
# Windows
python parciales_cruzadas.py

# macOS y Linux
python3 parciales_cruzadas.py
```

En esta máquina, la salida fue:

```
f_x = y*(x**4 + 4*x**2*y**2 - y**4)/(x**2 + y**2)**2
f_y = x*(x**4 - 4*x**2*y**2 - y**4)/(x**2 + y**2)**2
f_x(0,0) = 0
f_y(0,0) = 0
f_x(0, y) = -y    f_y(x, 0) = x
f_xy(0,0) = -1    f_yx(0,0) = 1
f_xy - f_yx fuera del origen: 0
f_xy = (x - y)*(x + y)*(x**4 + 10*x**2*y**2 + y**4)/(x**2 + y**2)**3
f_xy sobre el eje x: 1   sobre el eje y: -1
f_xy sobre la recta y = m x: -(m - 1)*(m + 1)*(m**4 + 10*m**2 + 1)/(m**2 + 1)**3
```

**Qué observar:** que $f_{xy}(0,0)=-1$ y $f_{yx}(0,0)=1$ dan distinto, aunque fuera del origen las dos cruzadas son la misma función. La hipótesis de Schwarz que falla es la continuidad de las cruzadas en el origen: sobre la recta $y=mx$, $f_{xy}$ vale una constante que depende de $m$ (1 con $m=0$, $-1$ cuando $m\to\infty$), así que no tiene límite en $(0,0)$. Fíjate también en el paso 2: `sympy.diff` no sirve en el punto donde la fórmula no está definida, y hay que volver a la definición con `limit`.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Calcula $f_x$ y $f_y$ para $f(x,y)=x^3y-2xy^2+e^x\sin y$.

**Pista.** Para $f_x$, $y$ es una constante; para $f_y$, $x$ lo es.

**Solución.** $f_x=3x^2y-2y^2+e^x\sin y$ y $f_y=x^3-4xy+e^x\cos y$.

**Ejercicio 3.2** ★☆☆. Muestra con la definición que en El Paso todas las derivadas direccionales de $h$ valen $0$. ¿Pasa lo mismo en el Cerro Este?

**Pista.** Con $\mathbf u=(a,b)$, escribe $\varphi(t)=h(ta,tb)$ y desarrolla.

**Solución.** $\varphi(t)=4-(t^2a^2-1)^2-t^2b^2=3+2a^2t^2-b^2t^2-a^4t^4$, así que $\varphi(t)-\varphi(0)=O(t^2)$ y $\varphi'(0)=0$. En el Cerro Este, $h(1+ta,tb)=4-(2ta+t^2a^2)^2-t^2b^2=4+O(t^2)$, y también $D_{\mathbf u}h=0$ en toda dirección.

**Ejercicio 3.3** ★☆☆. Escribe la matriz jacobiana de $F(x,y,z)=(xyz,\ x^2+z)$ y evalúala en $(1,2,3)$.

**Pista.** Es una matriz de $2\times3$: una fila por componente, una columna por variable.

**Solución.** $DF=\begin{pmatrix}yz&xz&xy\\2x&0&1\end{pmatrix}$, y $DF(1,2,3)=\begin{pmatrix}6&3&2\\2&0&1\end{pmatrix}$.

**Ejercicio 3.4** ★★☆. Demuestra con la definición [(3.4)](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#eq:cv03-diferenciable) que $f(x,y)=x^2+y^2$ es diferenciable en todo $(a,b)$, y halla $Df(a,b)$.

**Pista.** Desarrolla $f(a+h,b+k)-f(a,b)$ y separa la parte lineal en $(h,k)$.

**Solución.** $f(a+h,b+k)-f(a,b)=2ah+2bk+(h^2+k^2)$. Con $T(h,k)=2ah+2bk$, el resto es $\|\mathbf h\|^2$, y $\|\mathbf h\|^2/\|\mathbf h\|=\|\mathbf h\|\to0$. Así $Df(a,b)=(2a\ \ 2b)$.

**Ejercicio 3.5** ★★☆. Para $f(x,y)=\sqrt{|xy|}$: calcula $f_x(0,0)$ y $f_y(0,0)$, estudia la derivada direccional en $\mathbf u=(1,1)/\sqrt2$ y concluye si $f$ es diferenciable en el origen.

**Pista.** Sobre los ejes $f$ es nula. Sobre la diagonal, $f(t/\sqrt2,t/\sqrt2)=|t|/\sqrt2$.

**Solución.** $f(t,0)=f(0,t)=0$, así que las dos parciales son $0$. En la diagonal el cociente es $\dfrac{|t|}{\sqrt2\,t}$, que vale $\pm\tfrac1{\sqrt2}$ según el signo de $t$: no existe $D_{\mathbf u}f(0,0)$. Por la [Proposición 3.8](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-consecuencias), $f$ no es diferenciable en el origen, aunque es continua.

**Ejercicio 3.6** ★★☆. Usa la aproximación lineal de la sierra en el Cerro Este para estimar $h(1{,}1;\ 0{,}1)$, y compara con el valor exacto. ¿Por qué el error es mucho mayor que el del ejemplo en $P$?

**Pista.** En el Cerro Este, $Dh=(0\ \ 0)$.

**Solución.** La aproximación da $h\approx4$. El valor exacto es $4-0{,}21^2-0{,}01=3{,}9459$, con error $0{,}054$. El error lineal es de segundo orden, del tamaño de las derivadas segundas por $\|\mathbf h\|^2$, y en la cumbre la curvatura es grande: $h_{xx}=-8$ y $h_{yy}=-2$, frente a $h_{xx}=1$ en $P$. La fórmula de Taylor del [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) estima el error como $\tfrac12(-8)(0{,}1)^2+\tfrac12(-2)(0{,}1)^2=-0{,}05$.

**Ejercicio 3.7** ★★☆. Calcula las cuatro derivadas segundas de $f(x,y)=x\,e^{xy}$ y comprueba que las cruzadas coinciden.

**Pista.** $f_x=e^{xy}+xye^{xy}$ y $f_y=x^2e^{xy}$.

**Solución.** $f_{xx}=2ye^{xy}+xy^2e^{xy}$, $f_{yy}=x^3e^{xy}$, y $f_{xy}=(f_x)_y=2xe^{xy}+x^2ye^{xy}=(f_y)_x=f_{yx}$.

**Ejercicio 3.8** ★★★. Sea $f(\mathbf x)=\|\mathbf x\|^2\sin(1/\|\mathbf x\|)$ en $\mathbb R^2$, con $f(\mathbf 0)=0$. Demuestra que $f$ es diferenciable en el origen y que $f_x$ no es continua ahí. ¿Contradice eso el [Teorema 3.11](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-suficiente)?

**Pista.** Para la diferenciabilidad, acota $|f(\mathbf h)|/\|\mathbf h\|$. Para $f_x$, mira $f_x(x,0)$ con $x\ne0$.

**Solución.** $|f(\mathbf h)|/\|\mathbf h\|\le\|\mathbf h\|\to0$, así que $f$ es diferenciable en $\mathbf 0$ con $Df(\mathbf 0)=(0\ \ 0)$. Para $x\ne0$, $f(x,0)=x^2\sin(1/|x|)$ y $f_x(x,0)=2x\sin(1/|x|)-\operatorname{sgn}(x)\cos(1/|x|)$; el primer término tiende a $0$ y el segundo oscila, así que $f_x$ no tiene límite en el origen. No hay contradicción: el teorema da una condición suficiente, no necesaria.

**Ejercicio 3.9** ★★★. Para la función del [Ejemplo 3.14](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html#cv03-ej-cruzadas), demuestra que $f$ es diferenciable en el origen y explica por qué eso no contradice el teorema de Schwarz.

**Pista.** Acota $|f(x,y)|$ usando $|x^2-y^2|\le x^2+y^2$.

**Solución.** $|f(x,y)|\le|xy|\le\tfrac12\|\mathbf x\|^2$, así que $|f(\mathbf h)|/\|\mathbf h\|\to0$ y $f$ es diferenciable con $Df(\mathbf 0)=(0\ \ 0)$. Además $|f_x|\le2|y|$ y $|f_y|\le2|x|$, así que $f$ es $C^1$. Schwarz no pide diferenciabilidad sino la continuidad de las cruzadas en el punto, y esa falla: $f_{xy}$ vale $1$ en el eje $x$ y $-1$ en el eje $y$.

## Con la IA

### Prompt para la IA: Diferenciable o no

```
Dame seis funciones de dos variables definidas a trozos en el origen, mezclando casos diferenciables y no diferenciables. Para cada una, espera a que yo diga si es continua, si tiene parciales, si tiene todas las direccionales y si es diferenciable, con un argumento. Corrige cada respuesta y, si me equivoco, dame un camino o una dirección que lo muestre, sin resolverlo todo.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración de que las parciales continuas implican diferenciabilidad en tres variables. Revísala paso a paso: dime si uso bien el teorema del valor medio, si los puntos intermedios están donde deben y si la acotación final del resto es correcta.
```

## La idea clave

Las derivadas parciales y direccionales miden la pendiente de la función a lo largo de rectas, y por eso no alcanzan: $q=xy/(x^2+y^2)$ tiene parciales sin ser continua, y $g=x^2y/(x^4+y^2)$ tiene todas las direccionales y esconde un salto en la parábola $y=x^2$. La derivada de verdad es la aproximación lineal: una transformación $Df(\mathbf a)$, la matriz jacobiana de las parciales, que imita a $f$ con un error que se apaga más rápido que $\|\mathbf h\|$ por todos los caminos. Si existe, la función es continua y todas sus direccionales son $Df(\mathbf a)\mathbf u$; las parciales continuas la garantizan, y con derivadas segundas continuas el orden de derivación no importa (Schwarz). Diferenciable significa que, de cerca, la función es una transformación lineal.

## Pruébate

### Pruébate

- **¿Qué valen $h_x$ y $h_y$ en $P=(\tfrac12,\tfrac12)$ y qué significan?**
  Respuesta: $h_x=\tfrac32$ y $h_y=-1$: hacia el este se sube 150 m por km y hacia el norte se bajan 100 m por km.
- **¿Por qué la derivada direccional pide $\|\mathbf u\|=1$?**
  Respuesta: Para que $t$ mida distancia; con un vector de largo 2 el cociente daría el doble.
- **¿Tener todas las derivadas direccionales en un punto garantiza la continuidad?**
  Respuesta: No: $x^2y/(x^4+y^2)$ las tiene en el origen y vale $\tfrac12$ sobre la parábola $y=x^2$.
- **Si $f$ es diferenciable en $\mathbf a$, ¿cómo se calcula $D_{\mathbf u}f(\mathbf a)$?**
  Respuesta: Es $Df(\mathbf a)\mathbf u$: la matriz jacobiana aplicada a $\mathbf u$, lineal en $\mathbf u$.
- **¿Qué condición fácil de comprobar garantiza la diferenciabilidad?**
  Respuesta: Que las parciales existan cerca del punto y sean continuas en él (clase $C^1$).
- **¿Qué hipótesis de Schwarz falla en $xy(x^2-y^2)/(x^2+y^2)$?**
  Respuesta: La continuidad de las parciales cruzadas en el origen; por eso $f_{xy}(0,0)=-1$ y $f_{yx}(0,0)=1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el método de Horn para estimar la pendiente en un modelo digital de elevación y por qué usa los ocho vecinos de cada celda?
   Pista: busca «Horn 1981 slope algorithm gdaldem».
2. ¿Qué diferencia hay entre la derivada de Gateaux y la de Fréchet, y cuál de las dos es la diferencial de este capítulo?
   Pista: busca «Gateaux derivative vs Fréchet derivative».
3. ¿Qué fallaba en la demostración de Clairaut sobre las parciales cruzadas, y qué aportó Peano con su contraejemplo?
   Pista: busca «symmetry of second derivatives history Clairaut Schwarz Peano».
4. ¿En qué se diferencian los modos directo e inverso de la diferenciación automática, y cuál conviene para la jacobiana de una función de ℝ¹⁰⁰⁰ en ℝ³?
   Pista: busca «jacfwd vs jacrev JAX».
5. ¿Qué es la singularidad de un brazo robótico y cómo se detecta con el determinante de su jacobiana?
   Pista: busca «manipulator Jacobian singularity».

## Para saber más

### Para saber más

- [Partial derivatives (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/PartialDerivatives.aspx) · las parciales con muchos ejemplos resueltos, en inglés
- [Directional derivatives (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/DirectionalDeriv.aspx) · la derivada direccional y su cálculo, en inglés
- [Higher order partial derivatives (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/HighOrderPartialDerivs.aspx) · derivadas segundas y el teorema de Clairaut, en inglés
- [MIT OpenCourseWare 18.02SC: Multivariable Calculus](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) · el curso completo del MIT con clases y ejercicios, en inglés
- [gdaldem (GDAL)](https://gdal.org/en/stable/programs/gdaldem.html) · pendientes y sombreados de un modelo de elevación a partir de derivadas parciales, en inglés
- [The Autodiff Cookbook (JAX)](https://docs.jax.dev/en/latest/notebooks/autodiff_cookbook.html) · jacobianas con jacfwd y jacrev, en inglés

---

# El gradiente, el plano tangente y la regla de la cadena

*La caminante de la sierra de los Dos Cerros quiere subir lo más rápido posible. ¿Hacia dónde camina? La respuesta es un vector, el gradiente: apunta cuesta arriba, mide la pendiente máxima y cruza las curvas de nivel en ángulo recto. Con él, cada derivada direccional es un producto escalar y el plano tangente a una superficie se escribe en una línea. Cuando la caminante recorre el sendero del mirador, lo que siente cambiar es el gradiente por su velocidad: es la regla de la cadena, que en general multiplica matrices jacobianas. El capítulo demuestra la regla, el teorema del valor medio y la fórmula de Euler de las funciones homogéneas, y termina en el descenso por gradiente, la idea con que se entrenan los modelos de aprendizaje automático.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html) definió la derivada de $f\colon\mathbb R^n\to\mathbb R^m$ como la mejor aproximación lineal, $Df(\mathbf a)$, y probó que entonces cada derivada direccional es $D_{\mathbf u}f(\mathbf a)=Df(\mathbf a)\mathbf u$. Para un campo escalar ($m=1$), $Df(\mathbf a)$ es una fila de $n$ números. Escrita como vector, esa fila tiene una lectura geométrica muy fuerte, y es el tema de este capítulo.

El paisaje es el mismo: la sierra de los Dos Cerros, $h(x,y)=4-(x^2-1)^2-y^2$, con $x$, $y$ en kilómetros y la altura en hectómetros, sus cumbres en $(\pm1,0)$ a 400 m y El Paso en el origen a 300 m.

## El gradiente y la derivada direccional como producto escalar

> **Imagínalo así.** Una canica soltada en una ladera rueda por la línea de máxima pendiente. Una flecha que señalara hacia dónde sube más rápido, con un largo que dijera cuánto, sería el gradiente; la canica rueda en el sentido opuesto.

**Definición 4.1** (gradiente). Si $f\colon U\to\mathbb R$, $U\subset\mathbb R^n$ abierto, tiene todas sus parciales en $\mathbf a$, su **gradiente** (*gradient*) en $\mathbf a$ es el vector

$$
\nabla f(\mathbf a)=\left(\frac{\partial f}{\partial x_1}(\mathbf a),\dots,\frac{\partial f}{\partial x_n}(\mathbf a)\right).
$$

El símbolo $\nabla$ se lee «nabla». Es la matriz jacobiana $Df(\mathbf a)$, de una fila, escrita como vector.

En la sierra, con las parciales del [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html),

$$
\nabla h(x,y)=\bigl(-4x(x^2-1),\ -2y\bigr),\qquad \nabla h\bigl(\tfrac12,\tfrac12\bigr)=\bigl(\tfrac32,\,-1\bigr).\tag{4.1}
$$

En las dos cumbres y en El Paso, $\nabla h=\mathbf 0$. Si $f$ es diferenciable, aplicar la fila $Df(\mathbf a)$ al vector $\mathbf u$ es lo mismo que hacer el producto escalar de $\nabla f(\mathbf a)$ con $\mathbf u$, y la proposición del cap. 3 se lee así:

**Teorema 4.2** (la derivada direccional es un producto escalar). Si $f$ es diferenciable en $\mathbf a$ y $\|\mathbf u\|=1$, entonces

$$
D_{\mathbf u}f(\mathbf a)=\nabla f(\mathbf a)\cdot\mathbf u=\sum_{i=1}^n\frac{\partial f}{\partial x_i}(\mathbf a)\,u_i .\tag{4.2}
$$

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-producto).** Por la proposición «lo que da la diferenciabilidad» del [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html), $D_{\mathbf u}f(\mathbf a)=Df(\mathbf a)\mathbf u$, y las entradas de la fila $Df(\mathbf a)$ son las parciales. El producto de una fila por una columna es la suma de los productos, que es el producto escalar. $\blacksquare$

∎

Eso explica la regularidad que el cap. 3 encontró a mano en $P=(\tfrac12,\tfrac12)$: $D_{\mathbf u}h(P)=\tfrac32u_1-u_2$. Con $\mathbf u=(\tfrac35,\tfrac45)$ da $\tfrac9{10}-\tfrac8{10}=\tfrac1{10}$, sin derivar ningún perfil. La hipótesis importa: la función $g=x^2y/(x^4+y^2)$ del cap. 3 tiene gradiente nulo en el origen y direccionales no nulas, porque no es diferenciable.

*Diagrama: **El gradiente de la sierra.** Sobre el mapa de curvas de nivel, en una cuadrícula de puntos, flechas en la dirección de $\nabla h$: todas apuntan cuesta arriba, hacia la cumbre más cercana, y cruzan las curvas de nivel en ángulo recto. Se achican cerca de las cumbres y de El Paso, donde $\nabla h=\mathbf 0$. La flecha azul es $\nabla h(P)=(\tfrac32,-1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-1))

## Dirección de máximo crecimiento y perpendicular a las curvas de nivel

Como $\|\mathbf u\|=1$, el producto escalar es $\nabla f\cdot\mathbf u=\|\nabla f\|\cos\alpha$, donde $\alpha$ es el ángulo entre el gradiente y la dirección ([capítulo 6 de Geometría](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)). La derivada direccional es la proyección del gradiente sobre $\mathbf u$, y de ahí sale todo.

**Teorema 4.3** (dirección de máximo crecimiento). Si $f$ es diferenciable en $\mathbf a$ y $\nabla f(\mathbf a)\ne\mathbf 0$, entonces, entre todas las direcciones unitarias $\mathbf u$:

1. $D_{\mathbf u}f(\mathbf a)$ es máxima en $\mathbf u=\nabla f(\mathbf a)/\|\nabla f(\mathbf a)\|$, donde vale $\|\nabla f(\mathbf a)\|$;
2. es mínima en la dirección opuesta, donde vale $-\|\nabla f(\mathbf a)\|$;
3. se anula en las direcciones perpendiculares a $\nabla f(\mathbf a)$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-maximo).** Por la desigualdad de Cauchy-Schwarz, $|\nabla f(\mathbf a)\cdot\mathbf u|\le\|\nabla f(\mathbf a)\|\,\|\mathbf u\|=\|\nabla f(\mathbf a)\|$, con igualdad si y solo si $\mathbf u$ es paralelo a $\nabla f(\mathbf a)$. Así $-\|\nabla f\|\le D_{\mathbf u}f\le\|\nabla f\|$; con $\mathbf u=\nabla f/\|\nabla f\|$ se alcanza la cota de arriba, porque $\nabla f\cdot\nabla f/\|\nabla f\|=\|\nabla f\|$, y con $-\mathbf u$ la de abajo. La tercera afirmación es $\nabla f\cdot\mathbf u=0$. $\blacksquare$

∎

En $P$, $\|\nabla h(P)\|=\sqrt{\tfrac94+1}=\tfrac{\sqrt{13}}2\approx1{,}803$ hm por km: la ladera más empinada sube 180 m por cada kilómetro, una pendiente del 18 %, en la dirección de $-33{,}7^\circ$ (medidos desde el este), hacia el sudeste.

*Diagrama: **Una proyección.** A la izquierda, $\nabla h(P)$ y un vector unitario $\mathbf u$; la sombra del gradiente sobre $\mathbf u$ mide $\|\nabla h\|\cos\alpha$, la derivada direccional. A la derecha, $D_{\mathbf u}h(P)$ según el ángulo $\theta$ de $\mathbf u$: una onda de amplitud $1{,}80$ con el máximo en la dirección del gradiente y ceros a $90^\circ$ de ella.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-2))

Los ceros son las direcciones en que el camino es plano, y un camino plano es una curva de nivel. Para decirlo con precisión hace falta derivar $f$ a lo largo de una curva, que es el primer caso de la regla de la cadena.

**Lema 4.4** (derivar a lo largo de una curva). Sea $\mathbf r\colon I\to U$ una curva derivable en $t_0$ y $f$ diferenciable en $\mathbf r(t_0)$. Entonces $t\mapsto f(\mathbf r(t))$ es derivable en $t_0$ y

$$
\frac{d}{dt}f(\mathbf r(t))\Big|_{t_0}=\nabla f(\mathbf r(t_0))\cdot\mathbf r'(t_0).\tag{4.3}
$$

**Demostración · [Lema 4.4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-curva).** Sea $\mathbf a=\mathbf r(t_0)$ y $\mathbf k(s)=\mathbf r(t_0+s)-\mathbf a$. Por la diferenciabilidad, $f(\mathbf a+\mathbf k)-f(\mathbf a)=\nabla f(\mathbf a)\cdot\mathbf k+\rho(\mathbf k)$, donde $\varepsilon(\mathbf k)=\rho(\mathbf k)/\|\mathbf k\|\to0$ si $\mathbf k\to\mathbf 0$; se pone $\varepsilon(\mathbf 0)=0$, y así $\rho(\mathbf k)=\varepsilon(\mathbf k)\|\mathbf k\|$ vale también en $\mathbf k=\mathbf 0$. Dividiendo entre $s\ne0$,

$$
\frac{f(\mathbf r(t_0+s))-f(\mathbf a)}{s}=\nabla f(\mathbf a)\cdot\frac{\mathbf k(s)}{s}+\varepsilon(\mathbf k(s))\,\frac{\|\mathbf k(s)\|}{s}.
$$

Cuando $s\to0$, $\mathbf k(s)/s\to\mathbf r'(t_0)$; el factor $\|\mathbf k(s)\|/|s|$ queda acotado, porque tiende a $\|\mathbf r'(t_0)\|$, y $\varepsilon(\mathbf k(s))\to0$ porque $\mathbf k(s)\to\mathbf 0$ (la curva es continua en $t_0$). $\blacksquare$

∎

**Corolario 4.5** (el gradiente es perpendicular a las curvas de nivel). Si $\mathbf r(t)$ es una curva derivable contenida en el conjunto de nivel $\{f=c\}$ y $f$ es diferenciable, entonces $\nabla f(\mathbf r(t))\cdot\mathbf r'(t)=0$: el gradiente es perpendicular a la velocidad de cualquier curva que se mueve dentro del nivel.

**Demostración · [Corolario 4.5](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-perpendicular).** $f(\mathbf r(t))=c$ para todo $t$, así que su derivada es $0$, y por el [Lema 4.4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-curva) esa derivada es $\nabla f(\mathbf r(t))\cdot\mathbf r'(t)$. $\blacksquare$

∎

Donde el gradiente no se anula, el teorema de la función implícita del [cap. 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) garantiza que el nivel es, cerca del punto, una curva suave, y entonces su recta tangente es la perpendicular a $\nabla f$. En la sierra, el nivel 3 es el ocho $(x^2-1)^2+y^2=1$, que se cruza a sí mismo en El Paso: justo donde $\nabla h=\mathbf 0$, el corolario no dice nada y la curva no tiene una sola tangente.

*Diagrama: **Perpendicular, salvo donde se anula.** Las curvas de nivel 2,5, 3 y 3,5 cerca de El Paso. Sobre el ocho del nivel 3, el gradiente cruza la curva en ángulo recto y apunta hacia adentro de cada lazo, cuesta arriba. En El Paso, $\nabla h=\mathbf 0$ y la curva se cruza: tiene dos tangentes.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-4))

> **Laboratorio interactivo: Arrastra un punto sobre el mapa topográfico y mira el gradiente apuntar cuesta arriba, perpendicular a la curva de nivel**
>
> Arrastra el punto o usa los botones. La flecha naranja es $\nabla h$; la recta morada, la tangente a la curva de nivel que pasa por el punto (en negro). La lectura da la pendiente máxima en metros por kilómetro y en porcentaje, y compara lo que se sube en 10 m en la dirección del gradiente con lo que cambia la altura en 10 m por la curva de nivel.
>
> Arrastra el punto por el mapa (o toca donde quieras ponerlo). La flecha naranja es ∇h, escalada; la recta morada, la tangente a la curva de nivel. Acércate a una cumbre o al Paso y mira la flecha encogerse hasta desaparecer.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-lab-1

> **En la práctica.** **Pendientes en los mapas.** En un mapa topográfico, donde las curvas de nivel se amontonan el terreno es empinado: la distancia entre curvas es inversa a $\|\nabla h\|$. Los **sistemas de información geográfica** (*geographic information systems*, SIG) calculan sobre un **modelo digital de elevación** (*digital elevation model*, DEM) la **pendiente** (*slope*), que es $\|\nabla h\|$ convertida en ángulo o porcentaje, y la **orientación** (*aspect*), que es la dirección de $-\nabla h$, hacia donde mira la ladera. `gdaldem slope` y `gdaldem aspect` de **GDAL** (*Geospatial Data Abstraction Library*, biblioteca de abstracción de datos geoespaciales) lo hacen celda por celda, y de esos dos mapas parten los estudios de deslizamientos y de escorrentía.

## Plano tangente a z = f(x, y) y a F(x, y, z) = 0

La aproximación lineal del cap. 3, $f(\mathbf x)\approx f(\mathbf a)+\nabla f(\mathbf a)\cdot(\mathbf x-\mathbf a)$, tiene por gráfica un plano. Es el plano al que se pegaba la superficie en la lupa del cap. 3.

**Definición 4.6** (plano tangente a una gráfica). Si $f\colon U\subset\mathbb R^2\to\mathbb R$ es diferenciable en $(a,b)$, el **plano tangente** (*tangent plane*) a la gráfica $z=f(x,y)$ en $(a,b,f(a,b))$ es

$$
z=f(a,b)+f_x(a,b)\,(x-a)+f_y(a,b)\,(y-b).\tag{4.4}
$$

Un vector normal al plano es $(f_x(a,b),\,f_y(a,b),\,-1)$.

El normal sale de escribir la ecuación como $f_x(x-a)+f_y(y-b)-(z-f(a,b))=0$, que es la ecuación de un plano con normal $(f_x,f_y,-1)$ ([capítulo 1 de Geometría](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html)).

**Ejemplo 4.7** (el plano tangente a la sierra en P). Con $h(P)=\tfrac{51}{16}$ y $\nabla h(P)=(\tfrac32,-1)$:

$$
z=\tfrac{51}{16}+\tfrac32\bigl(x-\tfrac12\bigr)-\bigl(y-\tfrac12\bigr)=\tfrac{47}{16}+\tfrac32x-y .
$$

Su normal es $(\tfrac32,-1,-1)$, o el opuesto $(-\tfrac32,1,1)$, que apunta hacia arriba. En las cumbres y en El Paso el gradiente se anula y el plano es horizontal: $z=4$ y $z=3$. En una cumbre la sierra queda por debajo del plano; en El Paso lo cruza, porque sube hacia los cerros y baja hacia el norte y el sur. El [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) distingue esos casos.

*Diagrama: **El plano tangente en P.** La sierra con el plano $z=\tfrac{47}{16}+\tfrac32x-y$, que la toca en $P$ y sube hacia el este y baja hacia el norte como ella. La flecha morada es el vector normal. A la derecha, la ecuación del plano y la del normal.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-3))

La esfera $x^2+y^2+z^2=9$ no es una sola gráfica $z=f(x,y)$. Para una superficie de nivel $F(x,y,z)=c$, el [Corolario 4.5](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-perpendicular) en tres variables dice que $\nabla F(\mathbf p)$ es perpendicular a la velocidad de cualquier curva de la superficie que pase por $\mathbf p$. Todas esas velocidades llenan un plano, el que tiene a $\nabla F(\mathbf p)$ por normal.

**Proposición 4.8** (plano tangente a una superficie de nivel). Si $F$ es diferenciable en $\mathbf p$, $F(\mathbf p)=c$ y $\nabla F(\mathbf p)\ne\mathbf 0$, el plano tangente a la superficie $F(x,y,z)=c$ en $\mathbf p$ es

$$
\nabla F(\mathbf p)\cdot(\mathbf x-\mathbf p)=0 ,
$$

y contiene la recta tangente de toda curva derivable de la superficie que pase por $\mathbf p$.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-plano-implicito).** Si $\mathbf r(t)$ está en la superficie y $\mathbf r(t_0)=\mathbf p$, el [Lema 4.4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-curva) aplicado a $F(\mathbf r(t))=c$ da $\nabla F(\mathbf p)\cdot\mathbf r'(t_0)=0$. Así $\mathbf r'(t_0)$ es perpendicular a $\nabla F(\mathbf p)$, y la recta $\mathbf p+s\,\mathbf r'(t_0)$ está en el plano $\nabla F(\mathbf p)\cdot(\mathbf x-\mathbf p)=0$. $\blacksquare$

∎

**Ejemplo 4.9** (la esfera y la gráfica como caso particular). Para la esfera $F=x^2+y^2+z^2=9$ en $\mathbf p=(1,2,2)$: $\nabla F=(2,4,4)$, y el plano es $2(x-1)+4(y-2)+4(z-2)=0$, o sea $x+2y+2z=9$. El normal es paralelo al radio. Una gráfica $z=f(x,y)$ es la superficie de nivel $0$ de $F=f(x,y)-z$, con $\nabla F=(f_x,f_y,-1)$: la proposición devuelve la [(4.4)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-plano).

> **Laboratorio interactivo: Arrastra un punto sobre z = f(x, y) y mira el plano tangente acompañarlo, con su ecuación actualizada**
>
> Arrastra el punto negro sobre la sierra, o usa los deslizadores; arrastrar en otra parte gira la vista. El plano naranja es el tangente, con su vector normal en morado. La lectura escribe la ecuación en las dos formas y avisa cuando el plano es horizontal.
>
> Arrastra el punto negro sobre la sierra (o usa los deslizadores): el plano lo acompaña. Arrastra en otra parte de la figura para girarla. Lleva el punto a una cumbre y al Paso: en los dos el plano queda horizontal.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-lab-3

Los gráficos por computadora usan estos normales en cada píxel: la luz que refleja una superficie depende del ángulo entre su normal y la dirección de la luz, como se ve en el [capítulo 6 de Computación gráfica](https://aaramirez.github.io/computacion-grafica/06-sombreado.html). El [cap. 12](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) agrega los normales de las superficies paramétricas.

## La regla de la cadena como producto de matrices jacobianas

La caminante recorre el **sendero del mirador**, la circunferencia $\mathbf r(t)=(\cos t,\sin t)$ que pasa por las dos cumbres, a 1 km por hora. Su altura es $h(\mathbf r(t))$, y la pregunta es a qué ritmo sube o baja. El [Lema 4.4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-curva) responde: el gradiente por la velocidad.

**Ejemplo 4.10** (la caminante del sendero del mirador). Como $\cos^2t-1=-\sin^2t$, la altura a lo largo del sendero es

$$
h(\mathbf r(t))=4-\sin^4t-\sin^2t ,
$$

que vale 4 en las cumbres ($t=0$ y $t=\pi$) y 2 en $t=\tfrac\pi2$ y $t=\tfrac{3\pi}2$. En $t=\tfrac\pi4$ la caminante está en $(\tfrac{\sqrt2}2,\tfrac{\sqrt2}2)$, a $3{,}25$ hm. Allí $\nabla h=(\sqrt2,-\sqrt2)$ y $\mathbf r'(\tfrac\pi4)=(-\tfrac{\sqrt2}2,\tfrac{\sqrt2}2)$, así que

$$
\frac{d}{dt}h(\mathbf r(t))\Big|_{\pi/4}=\sqrt2\cdot\bigl(-\tfrac{\sqrt2}2\bigr)+(-\sqrt2)\cdot\tfrac{\sqrt2}2=-2 .
$$

Baja 2 hm por hora, 200 m por cada kilómetro de sendero. Derivando la fórmula en $t$ sale lo mismo: $-4\sin^3t\cos t-2\sin t\cos t$ vale $-1-1=-2$ en $\tfrac\pi4$.

*Diagrama: **La caminante del sendero.** A la izquierda, el sendero sobre el mapa, con la posición en $t=\tfrac\pi4$, la velocidad $\mathbf r'(t)$, tangente al sendero, y el gradiente $\nabla h$. A la derecha, la altura a lo largo del sendero, con máximos de 4 en las cumbres, y su derivada punteada, que vale $-2$ en $\tfrac\pi4$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-6))

En general, $g$ lleva $\mathbb R^p$ a $\mathbb R^n$ y $f$ lleva $\mathbb R^n$ a $\mathbb R^m$. Cada una, de cerca, es lineal; componer dos transformaciones lineales es multiplicar sus matrices ([capítulo 2 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html)). La regla de la cadena dice que esa intuición es exacta.

**Teorema 4.11** (regla de la cadena). Sean $U\subset\mathbb R^p$ y $V\subset\mathbb R^n$ abiertos, $g\colon U\to V$ diferenciable en $\mathbf a$ y $f\colon V\to\mathbb R^m$ diferenciable en $g(\mathbf a)$. Entonces $f\circ g$ es diferenciable en $\mathbf a$ y

$$
D(f\circ g)(\mathbf a)=Df\bigl(g(\mathbf a)\bigr)\,Dg(\mathbf a),\tag{4.5}
$$

un producto de matrices de $m\times n$ por $n\times p$.

La idea: los dos restos son pequeños frente a $\|\mathbf h\|$, y una matriz no cambia eso.

**Demostración · [Teorema 4.11](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-cadena).** Sea $\mathbf b=g(\mathbf a)$, $A=Dg(\mathbf a)$ y $B=Df(\mathbf b)$. Se escriben los dos restos:

$$
g(\mathbf a+\mathbf h)=\mathbf b+A\mathbf h+\mathbf r(\mathbf h),\qquad f(\mathbf b+\mathbf k)=f(\mathbf b)+B\mathbf k+\boldsymbol\rho(\mathbf k),
$$

con $\|\mathbf r(\mathbf h)\|/\|\mathbf h\|\to0$ y $\boldsymbol\rho(\mathbf k)=\varepsilon(\mathbf k)\|\mathbf k\|$, donde $\varepsilon(\mathbf k)\to\mathbf 0$ cuando $\mathbf k\to\mathbf 0$ y $\varepsilon(\mathbf 0)=\mathbf 0$. Con $\mathbf k=\mathbf k(\mathbf h)=A\mathbf h+\mathbf r(\mathbf h)$,

$$
f(g(\mathbf a+\mathbf h))-f(\mathbf b)-BA\mathbf h=B\,\mathbf r(\mathbf h)+\varepsilon(\mathbf k(\mathbf h))\,\|\mathbf k(\mathbf h)\| .
$$

Hay que ver que los dos términos, divididos entre $\|\mathbf h\|$, tienden a $\mathbf 0$. Las transformaciones lineales son acotadas: $\|B\mathbf v\|\le C_B\|\mathbf v\|$ y $\|A\mathbf h\|\le C_A\|\mathbf h\|$. El primero: $\|B\mathbf r(\mathbf h)\|/\|\mathbf h\|\le C_B\|\mathbf r(\mathbf h)\|/\|\mathbf h\|\to0$. El segundo: $\|\mathbf k(\mathbf h)\|\le C_A\|\mathbf h\|+\|\mathbf r(\mathbf h)\|$, así que $\|\mathbf k(\mathbf h)\|/\|\mathbf h\|$ queda acotado cerca de $\mathbf 0$, y $\mathbf k(\mathbf h)\to\mathbf 0$, de modo que $\varepsilon(\mathbf k(\mathbf h))\to\mathbf 0$. El producto tiende a $\mathbf 0$. Entonces $f\circ g$ es diferenciable en $\mathbf a$ con diferencial $BA$. $\blacksquare$

∎

Entrada por entrada, con $z=f(x,y)$, $x=x(s,t)$ y $y=y(s,t)$:

$$
\frac{\partial z}{\partial s}=\frac{\partial z}{\partial x}\frac{\partial x}{\partial s}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial s},\qquad
\frac{\partial z}{\partial t}=\frac{\partial z}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial t}.\tag{4.6}
$$

Se lee en un árbol: un camino de $z$ a $s$ por cada variable intermedia; se multiplica a lo largo de cada camino y se suman los caminos.

*Diagrama: **El árbol de la cadena.** $z$ depende de $x$ y de $y$, que dependen de $s$ y de $t$. Para $\partial z/\partial s$ hay dos caminos, el naranja por $x$ y el morado por $y$: se multiplican las ramas de cada uno y se suman. A la derecha, lo mismo como producto de matrices jacobianas.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-5))

**Ejemplo 4.12** (la sierra en coordenadas polares). Con $x=r\cos\theta$, $y=r\sin\theta$, la [(4.6)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-arbol) da

$$
\frac{\partial h}{\partial r}=h_x\cos\theta+h_y\sin\theta,\qquad \frac{\partial h}{\partial\theta}=-h_x\,r\sin\theta+h_y\,r\cos\theta .
$$

La primera es la derivada direccional en la dirección radial $(\cos\theta,\sin\theta)$; la segunda, con $r=1$, es la derivada a lo largo del sendero del mirador, la del ejemplo anterior. En $(r,\theta)=(1,\tfrac\pi4)$, con $\nabla h=(\sqrt2,-\sqrt2)$: $\partial h/\partial r=\sqrt2\cdot\tfrac{\sqrt2}2-\sqrt2\cdot\tfrac{\sqrt2}2=0$ y $\partial h/\partial\theta=-1-1=-2$. Alejarse del centro no cambia la altura en primer orden; toda la variación va a lo largo del sendero.

**Ejemplo 4.13** (dos giros que se componen). Sean $g(r,\theta)=(r\cos\theta,r\sin\theta)$ y $f(x,y)=(x^2-y^2,2xy)$, el cuadrado complejo del cap. 3. En $(r,\theta)=(1,\tfrac\pi6)$, $g=(\tfrac{\sqrt3}2,\tfrac12)$ y

$$
Df\,Dg=\begin{pmatrix}\sqrt3&-1\\1&\sqrt3\end{pmatrix}\begin{pmatrix}\tfrac{\sqrt3}2&-\tfrac12\\ \tfrac12&\tfrac{\sqrt3}2\end{pmatrix}=\begin{pmatrix}1&-\sqrt3\\ \sqrt3&1\end{pmatrix}.
$$

La composición es $f\circ g=(r^2\cos2\theta,\,r^2\sin2\theta)$, y derivándola directamente se obtiene la misma matriz: un giro de $60^\circ$ con estiramiento 2, producto de un giro de $30^\circ$ y de un giro de $30^\circ$ con estiramiento 2.

*Diagrama: **Componer es multiplicar.** El cuadrado unidad en el plano $(r,\theta)$, su imagen por $Dg$ (un giro de $30^\circ$) y la imagen de esa por $Df$ (otro giro de $30^\circ$ con estiramiento 2). El resultado es la imagen por el producto $Df\cdot Dg$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-7))

> **Laboratorio interactivo: Recorre una curva sobre un mapa de temperaturas y mira el cambio que sientes salir del gradiente por tu velocidad**
>
> Elige el mapa, la temperatura de la sierra o su altura, y el recorrido. La caminante va con el tiempo $t$ en horas; arriba se ven su velocidad y el gradiente del mapa, y abajo lo que siente a lo largo del recorrido, con la tangente en el instante actual. La lectura calcula $\nabla\cdot\mathbf r'$ y lo compara con la pendiente de la gráfica.
>
> Mueve t (o pulsa «Animar») y compara la pendiente de la gráfica de abajo con ∇·r′ de la lectura. Donde la velocidad es perpendicular al gradiente, la gráfica está plana: la caminante va por una curva de nivel.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-lab-4

La temperatura del laboratorio, $T=22+1{,}5x-0{,}65\,h$ en grados Celsius, baja 0,65 °C por cada hectómetro de altura, el ritmo medio de la atmósfera, y sube hacia el este. Su gradiente es $\nabla T=(1{,}5;\ 0)-0{,}65\,\nabla h$, otra aplicación de la regla de la cadena. Sobre el sendero, en $t=\tfrac\pi4$, la caminante siente $dT/dt=\nabla T\cdot\mathbf r'$, que vale $1{,}5\cdot(-\tfrac{\sqrt2}2)-0{,}65\cdot(-2)$, unos 0,24 °C por hora: baja de altura y se aleja del este, y gana más por lo primero.

> **En la práctica.** **La regla de la cadena en las bibliotecas de aprendizaje automático.** Una red neuronal es una composición de muchas capas, $f_L\circ\dots\circ f_1$, y su jacobiana es el producto $Df_L\cdots Df_1$ de la [(4.5)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-cadena). PyTorch (`loss.backward()`) y JAX (`jax.grad`) evalúan ese producto de izquierda a derecha, empezando por la salida: es la **retropropagación** (*backpropagation*). Como la salida es un solo número, cada producto parcial es una fila, mucho más barata que una jacobiana completa.

## Teorema del valor medio en varias variables

El teorema de una variable, $f(b)-f(a)=f'(c)(b-a)$, se traslada a cualquier segmento. Si $\mathbf a$ y $\mathbf b$ están en $\mathbb R^n$, el **segmento** que los une es $\{\mathbf a+t(\mathbf b-\mathbf a):0\le t\le1\}$, y un conjunto es **convexo** (*convex*) si contiene el segmento entre dos cualesquiera de sus puntos.

**Teorema 4.14** (valor medio). Sea $f\colon U\to\mathbb R$ diferenciable en un abierto $U$ que contiene el segmento de $\mathbf a$ a $\mathbf b$. Entonces existe $\mathbf c$ en ese segmento, distinto de los extremos, con

$$
f(\mathbf b)-f(\mathbf a)=\nabla f(\mathbf c)\cdot(\mathbf b-\mathbf a).\tag{4.7}
$$

La idea: restringida al segmento, $f$ es una función de una variable, y se le aplica el teorema de una variable.

**Demostración · [Teorema 4.14](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-valor-medio).** Sea $\varphi(t)=f(\mathbf a+t(\mathbf b-\mathbf a))$ para $t$ en un intervalo abierto que contiene a $[0,1]$ (existe porque $U$ es abierto y el segmento es compacto; basta saber que $\varphi$ está definida y es derivable en $[0,1]$). Por el [Lema 4.4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-curva), con $\mathbf r(t)=\mathbf a+t(\mathbf b-\mathbf a)$ y $\mathbf r'(t)=\mathbf b-\mathbf a$, $\varphi$ es derivable y $\varphi'(t)=\nabla f(\mathbf r(t))\cdot(\mathbf b-\mathbf a)$; en particular es continua en $[0,1]$. El teorema del valor medio de una variable ([capítulo 5 de Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)) da $t_0\in(0,1)$ con $\varphi(1)-\varphi(0)=\varphi'(t_0)$. Con $\mathbf c=\mathbf r(t_0)$ queda la [(4.7)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-valor-medio). $\blacksquare$

∎

**Ejemplo 4.15** (del Paso al Cerro Este). Entre El Paso $(0,0)$ y el Cerro Este $(1,0)$ hay $h(1,0)-h(0,0)=1$ hm de desnivel. Sobre el segmento, $\nabla h(c,0)\cdot(1,0)=-4c(c^2-1)$, y la ecuación $4c-4c^3=1$ tiene dos soluciones en $(0,1)$: $c\approx0{,}2696$ y $c\approx0{,}8376$. En esos dos puntos la pendiente hacia el este es exactamente la media, 1 hm por km. El teorema garantiza al menos uno; aquí hay dos.

*Diagrama: **Dos puntos con la pendiente media.** El perfil de la sierra de El Paso al Cerro Este, la secante punteada de pendiente 1 y las dos tangentes paralelas a ella, en $c\approx0{,}270$ y $c\approx0{,}838$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-8))

**Corolario 4.16** (gradiente nulo y cotas). Sea $U$ abierto y convexo y $f$ diferenciable en $U$. **(a)** Si $\nabla f=\mathbf 0$ en $U$, $f$ es constante en $U$. **(b)** Si $\|\nabla f\|\le M$ en $U$, entonces $|f(\mathbf b)-f(\mathbf a)|\le M\|\mathbf b-\mathbf a\|$ para todo $\mathbf a,\mathbf b\in U$.

**Demostración · [Corolario 4.16](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-constante).** Por el teorema y Cauchy-Schwarz, $|f(\mathbf b)-f(\mathbf a)|=|\nabla f(\mathbf c)\cdot(\mathbf b-\mathbf a)|\le\|\nabla f(\mathbf c)\|\,\|\mathbf b-\mathbf a\|$. Con $\nabla f=\mathbf 0$ da (a), y con la cota $M$ da (b). $\blacksquare$

∎

La parte (a) vale también en un abierto **conexo** (*connected*), de una sola pieza: en un abierto así, dos puntos se unen por una poligonal, y se aplica el corolario en cada tramo ([Topología](https://aaramirez.github.io/mate-topologia/temario.html) estudia la conexidad). En un abierto con dos pedazos, $f$ solo es constante en cada uno.

Con valores en $\mathbb R^m$ no hay igualdad. El sendero $\mathbf r(t)=(\cos t,\sin t)$ cumple $\mathbf r(2\pi)-\mathbf r(0)=\mathbf 0$, pero $\mathbf r'(t)$ tiene norma 1 siempre: ningún $c$ da $\mathbf 0=\mathbf r'(c)\cdot2\pi$. Sobrevive la desigualdad, $\|\mathbf r(b)-\mathbf r(a)\|\le\sup\|\mathbf r'\|\,(b-a)$.

## Funciones homogéneas y la fórmula de Euler

Si se duplican todos los insumos de una fábrica, ¿se duplica la producción? Hay funciones que responden a los cambios de escala con una regla fija.

**Definición 4.17** (función homogénea). $f\colon\mathbb R^n\setminus\{\mathbf 0\}\to\mathbb R$ es **homogénea de grado $k$** (*homogeneous of degree k*) si

$$
f(\lambda\mathbf x)=\lambda^kf(\mathbf x)\qquad\text{para todo }\mathbf x\ne\mathbf 0\text{ y todo }\lambda>0 .
$$

$x^2+xy+y^2$ es homogénea de grado 2; $\sqrt{x^2+y^2}$, de grado 1; $x^3-3xy^2$, de grado 3; y $xy/(x^2+y^2)$, la función del cap. 2 sin límite en el origen, de grado 0: es constante sobre cada rayo, y por eso cada rayo llega al origen con su propio valor. La **función de Cobb-Douglas** de la economía, $Q=AK^\alpha L^\beta$, con capital $K$ y trabajo $L$, es homogénea de grado $\alpha+\beta$: con $\alpha+\beta=1$ duplicar los dos insumos duplica la producción (rendimientos constantes a escala).

*Diagrama: **Estirar el punto escala el valor.** Las curvas de nivel 1, 4 y 9 de $x^2+xy+y^2$ son elipses, copias de la primera agrandadas 2 y 3 veces. Sobre un rayo desde el origen, $a$, $2a$ y $3a$ tienen valores 1, 4 y 9. A la derecha, otras funciones homogéneas con su grado y la fórmula de Euler.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-9))

**Teorema 4.18** (fórmula de Euler). Sea $f$ diferenciable en $\mathbb R^n\setminus\{\mathbf 0\}$. Entonces $f$ es homogénea de grado $k$ si y solo si

$$
\mathbf x\cdot\nabla f(\mathbf x)=k\,f(\mathbf x)\qquad\text{para todo }\mathbf x\ne\mathbf 0 .\tag{4.8}
$$

En dos variables: $x\,f_x+y\,f_y=k\,f$.

La idea: derivar respecto de $\lambda$ la identidad $f(\lambda\mathbf x)=\lambda^kf(\mathbf x)$ y poner $\lambda=1$. Para el recíproco, ver que $f(\lambda\mathbf x)/\lambda^k$ no depende de $\lambda$.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-euler).** Fijo $\mathbf x\ne\mathbf 0$, la curva $\lambda\mapsto\lambda\mathbf x$ tiene velocidad $\mathbf x$, y por el [Lema 4.4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-curva), $\frac{d}{d\lambda}f(\lambda\mathbf x)=\nabla f(\lambda\mathbf x)\cdot\mathbf x$. Si $f$ es homogénea, derivando $f(\lambda\mathbf x)=\lambda^kf(\mathbf x)$ se obtiene $\nabla f(\lambda\mathbf x)\cdot\mathbf x=k\lambda^{k-1}f(\mathbf x)$, y en $\lambda=1$ queda la [(4.8)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-euler). Recíprocamente, si vale la [(4.8)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-euler), sea $\psi(\lambda)=\lambda^{-k}f(\lambda\mathbf x)$ para $\lambda>0$. Entonces

$$
\psi'(\lambda)=-k\lambda^{-k-1}f(\lambda\mathbf x)+\lambda^{-k}\nabla f(\lambda\mathbf x)\cdot\mathbf x=\lambda^{-k-1}\bigl(-kf(\lambda\mathbf x)+(\lambda\mathbf x)\cdot\nabla f(\lambda\mathbf x)\bigr)=0,
$$

usando la [(4.8)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-euler) en el punto $\lambda\mathbf x$. Así $\psi$ es constante en $(0,\infty)$ y $\psi(\lambda)=\psi(1)=f(\mathbf x)$, que es la homogeneidad. $\blacksquare$

∎

Con $f=x^2+xy+y^2$: $xf_x+yf_y=x(2x+y)+y(x+2y)=2(x^2+xy+y^2)$. Con Cobb-Douglas, $K\,Q_K+L\,Q_L=(\alpha+\beta)Q$: si a cada insumo se le paga su productividad marginal y $\alpha+\beta=1$, los pagos agotan exactamente la producción.

> **Laboratorio interactivo: Escala un punto por λ y mira el valor de una función homogénea multiplicarse por λᵏ, y la fórmula de Euler cumplirse**
>
> Elige la función, el punto $a$ (ángulo y distancia) y el factor $\lambda$. El mapa muestra las curvas de nivel, el rayo desde el origen y las curvas de nivel que pasan por $a$ y por $\lambda a$. La lectura compara $f(\lambda a)$ con $\lambda^kf(a)$ y los dos lados de la fórmula de Euler. Con $x^2+y$ la igualdad se rompe.
>
> Mueve λ y compara f(λa) con λᵏ f(a). Después cambia a x² + y, que no es homogénea: la igualdad se rompe, y la fórmula de Euler también.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-lab-5

## El descenso por gradiente: la idea que entrena los modelos de aprendizaje automático

El [Teorema 4.3](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-maximo) tiene una cara práctica: $-\nabla f$ es la dirección en que $f$ baja más rápido. Para buscar un mínimo basta caminar en esa dirección, a pasos cortos, y volver a mirar.

**Definición 4.19** (descenso por gradiente). Dados un punto inicial $\mathbf x_0$ y un **tamaño de paso** (*learning rate* o *step size*) $\eta>0$, el **descenso por gradiente** (*gradient descent*) genera

$$
\mathbf x_{k+1}=\mathbf x_k-\eta\,\nabla f(\mathbf x_k),\qquad k=0,1,2,\dots\tag{4.9}
$$

y se detiene cuando $\|\nabla f(\mathbf x_k)\|$ es menor que una tolerancia. Con $+\eta\nabla f$ es el **ascenso por gradiente**, que busca máximos.

Cada paso baja si es suficientemente corto: por la diferenciabilidad, $f(\mathbf x-\eta\nabla f(\mathbf x))=f(\mathbf x)-\eta\|\nabla f(\mathbf x)\|^2+o(\eta)$, y si $\nabla f(\mathbf x)\ne\mathbf 0$ el término negativo gana para $\eta$ pequeño. Pero un paso muy largo puede pasarse del fondo y caer más arriba en la ladera de enfrente. La función más simple muestra el umbral.

**Proposición 4.20** (el umbral del paso en un valle cuadrático). Para $f(x,y)=\tfrac12(x^2+10y^2)$, el descenso por gradiente converge al mínimo $(0,0)$ desde cualquier punto inicial si y solo si $0<\eta<\tfrac2{10}$.

**Demostración · [Proposición 4.20](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#cv04-paso).** Como $\nabla f=(x,10y)$, la iteración es $x_{k+1}=(1-\eta)x_k$ y $y_{k+1}=(1-10\eta)y_k$, así que $x_k=(1-\eta)^kx_0$ y $y_k=(1-10\eta)^ky_0$. Las dos tienden a 0 para todo punto inicial si y solo si $|1-\eta|<1$ y $|1-10\eta|<1$, es decir, $0<\eta<2$ y $0<\eta<\tfrac15$. La segunda condición es la que manda. $\blacksquare$

∎

Desde $(-9;\ 1{,}6)$, con $\eta=0{,}05$ los factores son $0{,}95$ en $x$ y $0{,}5$ en $y$: el camino baja suave al fondo del valle y avanza despacio, 178 pasos hasta quedar a menos de $0{,}001$ del mínimo. Con $\eta=0{,}18$, el factor en $y$ es $-0{,}8$: rebota entre las laderas, pero llega en 46 pasos. Con $\eta=0{,}21$, el factor es $-1{,}1$ y los rebotes crecen sin cota. El paso lo limita la dirección más curva y el avance lo frena la más plana; el [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) llama a esas curvaturas autovalores de la matriz hessiana.

*Diagrama: **Descenso por gradiente.** A la izquierda, dos caminos en el valle $\tfrac12(x^2+10y^2)$ desde $(-9;\ 1{,}6)$: con paso $0{,}05$ (azul) baja suave y avanza lento; con paso $0{,}18$ (naranja) zigzaguea. A la derecha, el algoritmo: elegir $\mathbf x_0$ y $\eta$, calcular el gradiente, dar el paso y repetir hasta que el gradiente sea casi cero.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-diagrama-10))

En la sierra, el ascenso desde $(0{,}2;\ 1{,}2)$ con $\eta=0{,}1$ sube al Cerro Este en 66 pasos. Cerca de la cumbre las curvaturas valen 8 y 2, así que el umbral es $\eta<\tfrac28=0{,}25$: con $\eta=0{,}26$ el camino se queda saltando alrededor de la cumbre, a unos 80 m de ella, sin llegar. Y el método solo ve la pendiente local: desde $(-0{,}2;\ 1{,}2)$ sube al Cerro Oeste, y si los cerros tuvieran alturas distintas podría terminar en el más bajo.

> **Laboratorio interactivo: Descenso por gradiente: elige el punto de partida y el tamaño del paso y mira la bola bajar o rebotar**
>
> Elige el paisaje, toca el mapa para soltar la bola y mueve el paso $\eta$ y el número de pasos. El camino naranja une las posiciones sucesivas. La lectura dice dónde terminó, cuánto vale $\|\nabla f\|$ y si el camino converge, zigzaguea o se escapa, con el umbral teórico de cada paisaje.
>
> Toca el mapa para elegir dónde soltar la bola. Sube el paso η poco a poco: primero el camino se acorta en menos pasos, después zigzaguea y, pasado un umbral, se escapa. En la sierra el método sube (ascenso) hacia la cumbre más cercana.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#04-lab-2

> **En la práctica.** **Así se entrenan los modelos.** Entrenar un modelo de aprendizaje automático es minimizar una función de pérdida que depende de millones de parámetros. Los optimizadores de PyTorch (`torch.optim.SGD`, `torch.optim.Adam`) aplican la [(4.9)](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html#eq:cv04-descenso) con el gradiente que calcula la retropropagación. La variante **estocástica** (*stochastic gradient descent*, SGD) estima el gradiente con un lote pequeño de datos; **Adam** ajusta el paso de cada parámetro según sus gradientes anteriores. La regresión con regularización del [capítulo 2 de Aprendizaje estadístico](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html) se resuelve así cuando hay muchos datos, y los métodos que usan además la curvatura, como Newton, son de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

### Práctica (en la terminal): Descenso por gradiente sobre la función de Rosenbrock

La función de Rosenbrock, $f(x,y)=(1-x)^2+100(y-x^2)^2$, tiene su mínimo en $(1,1)$ al fondo de un valle estrecho y curvo, y es la prueba clásica de los optimizadores. Vas a programar el descenso con NumPy, probar cuatro pasos y comparar con `scipy.optimize.minimize` y su método **BFGS** (*Broyden–Fletcher–Goldfarb–Shanno*, por sus cuatro autores), que además estima la curvatura. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `descenso_rosenbrock.py` dentro de `varias-variables`.

```
"""Descenso por gradiente sobre la función de Rosenbrock, comparado con scipy.optimize.minimize.

Uso: python descenso_rosenbrock.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import minimize

def f(p):
    x, y = p
    return (1 - x)**2 + 100 * (y - x**2)**2

def gradiente(p):
    x, y = p
    return np.array([-2 * (1 - x) - 400 * x * (y - x**2), 200 * (y - x**2)])

def descenso(inicio, paso, iteraciones=30000, tolerancia=1e-6):
    p = np.array(inicio, dtype=float)
    camino = [p.copy()]
    for k in range(1, iteraciones + 1):
        p = p - paso * gradiente(p)
        camino.append(p.copy())
        if not np.all(np.isfinite(p)) or np.abs(p).max() > 1e6:
            return np.array(camino), k, "diverge"
        if np.linalg.norm(gradiente(p)) < tolerancia:
            return np.array(camino), k, "converge"
    return np.array(camino), iteraciones, "sin terminar"

inicio = (-1.2, 1.0)
print(f"Inicio {inicio}, f = {f(inicio):.2f}. El mínimo está en (1, 1), con f = 0.\n")
caminos = {}
for paso in (0.0002, 0.001, 0.0019, 0.0025):
    camino, k, estado = descenso(inicio, paso)
    caminos[paso] = camino
    x, y = camino[-1]
    valor = f(camino[-1]) if np.all(np.isfinite(camino[-1])) else float("nan")
    print(f"paso {paso:<6}: {estado:<12} tras {k:5d} iteraciones, punto ({x:.4g}, {y:.4g}), f = {valor:.3g}")

res = minimize(f, inicio, jac=gradiente, method="BFGS")
print(f"\nscipy.optimize.minimize (BFGS): punto ({res.x[0]:.6f}, {res.x[1]:.6f}), "
      f"f = {res.fun:.2e}, {res.nit} iteraciones, {res.nfev} evaluaciones de f")

xs, ys = np.meshgrid(np.linspace(-2, 2, 400), np.linspace(-1, 3, 400))
plt.figure(figsize=(7, 6))
plt.contour(xs, ys, f((xs, ys)), levels=np.logspace(-1, 3.5, 18), cmap="viridis")
for paso in (0.001, 0.0025):
    c = caminos[paso][:400]
    plt.plot(c[:, 0], c[:, 1], ".-", ms=3, lw=0.8, label=f"descenso, paso {paso} (primeras 400)")
plt.plot(1, 1, "r*", ms=14, label="mínimo (1, 1)")
plt.legend()
plt.title("Rosenbrock: el descenso por gradiente zigzaguea en el valle curvo")
plt.savefig("rosenbrock.png", dpi=120)
plt.show()
```

2. Córrelo. Tarda unos segundos: hace 120.000 pasos.

```
# Windows
python descenso_rosenbrock.py

# macOS y Linux
python3 descenso_rosenbrock.py
```

En esta máquina, la salida fue:

```
Inicio (-1.2, 1.0), f = 24.20. El mínimo está en (1, 1), con f = 0.

paso 0.0002: sin terminar tras 30000 iteraciones, punto (0.9602, 0.9217), f = 0.00159
paso 0.001 : sin terminar tras 30000 iteraciones, punto (1, 1), f = 6.57e-12
paso 0.0019: converge     tras 16851 iteraciones, punto (1, 1), f = 1.25e-12
paso 0.0025: sin terminar tras 30000 iteraciones, punto (0.8478, 0.7583), f = 0.179

scipy.optimize.minimize (BFGS): punto (1.000000, 1.000000), f = 2.54e-15, 32 iteraciones, 39 evaluaciones de f
```

3. Abre `rosenbrock.png`: las curvas de nivel del valle con los primeros 400 pasos de dos de los caminos.

**Qué observar:** cómo depende todo del paso. Con $0{,}0002$, después de 30.000 pasos todavía no llega; con $0{,}0019$ llega en 16.851; con $0{,}0025$ se queda rebotando de una pared a otra del valle, en $(0{,}85;\ 0{,}76)$, sin bajar. En la figura, el camino con paso $0{,}0025$ zigzaguea entre las paredes del valle curvo, mientras el de $0{,}001$ apenas avanzó en esos 400 pasos. El umbral está cerca de $0{,}002$, porque cerca de $(1,1)$ la curvatura mayor de la función es de unos 1002 y el paso debe ser menor que $2/1002$, como en el valle cuadrático. `minimize` llega en 32 iteraciones: el método BFGS usa una estimación de la curvatura para elegir la dirección y el paso.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Calcula el gradiente de $f(x,y,z)=xy^2+z\,e^{x}$ y la derivada direccional en $(0,1,2)$ en la dirección de $(2,1,-2)$.

**Pista.** Normaliza primero el vector: su norma es 3.

**Solución.** $\nabla f=(y^2+ze^x,\ 2xy,\ e^x)$, que en $(0,1,2)$ vale $(3,0,1)$. Con $\mathbf u=(\tfrac23,\tfrac13,-\tfrac23)$: $D_{\mathbf u}f=2+0-\tfrac23=\tfrac43$.

**Ejercicio 4.2** ★☆☆. En el punto $(0{,}3;\ -1)$ de la sierra, ¿en qué dirección hay que caminar para subir lo más rápido, y con qué pendiente? ¿Y para no subir ni bajar?

**Pista.** $\nabla h=(-4x(x^2-1),-2y)$.

**Solución.** $\nabla h(0{,}3;-1)=(-1{,}2\cdot(-0{,}91);\ 2)=(1{,}092;\ 2)$, de norma $\approx2{,}279$ hm/km: subir hacia $(1{,}092;\ 2)/2{,}279\approx(0{,}48;\ 0{,}88)$, con pendiente de unos 228 m por km. Para ir a nivel, en las direcciones perpendiculares, $\pm(-0{,}88;\ 0{,}48)$.

**Ejercicio 4.3** ★☆☆. Escribe el plano tangente a $z=x^2y$ en $(1,2,2)$ y el plano tangente al elipsoide $x^2+2y^2+3z^2=6$ en $(1,1,1)$.

**Pista.** Para el segundo, $\nabla F=(2x,4y,6z)$.

**Solución.** $f_x=2xy=4$ y $f_y=x^2=1$: $z=2+4(x-1)+(y-2)$, o sea $z=4x+y-4$. Para el elipsoide, $\nabla F(1,1,1)=(2,4,6)$ y el plano es $2(x-1)+4(y-1)+6(z-1)=0$, o sea $x+2y+3z=6$.

**Ejercicio 4.4** ★★☆. Sea $z=f(x,y)$ con $x=s^2-t^2$, $y=2st$. Expresa $z_s$ y $z_t$ con $f_x$ y $f_y$, y comprueba el resultado con $f(x,y)=x$.

**Pista.** Usa el árbol: $x_s=2s$, $x_t=-2t$, $y_s=2t$, $y_t=2s$.

**Solución.** $z_s=2s\,f_x+2t\,f_y$ y $z_t=-2t\,f_x+2s\,f_y$. Con $f=x$: $z=s^2-t^2$, y en efecto $z_s=2s$ y $z_t=-2t$.

**Ejercicio 4.5** ★★☆. La caminante recorre el sendero del mirador. ¿En qué instantes la altura no cambia? ¿Qué tienen de especial esos puntos?

**Pista.** $\frac{d}{dt}h(\mathbf r(t))=-2\sin t\cos t\,(1+2\sin^2t)$.

**Solución.** La derivada se anula si $\sin t=0$ o $\cos t=0$ (el factor $1+2\sin^2t$ nunca se anula): $t=0,\tfrac\pi2,\pi,\tfrac{3\pi}2$. En $t=0$ y $\pi$ está en las cumbres, donde $\nabla h=\mathbf 0$; en $\tfrac\pi2$ y $\tfrac{3\pi}2$, en $(0,\pm1)$, a 2 hm, donde $\nabla h=(0,\mp2)$ es perpendicular a la velocidad $(\mp1,0)$: el sendero cruza tangente a una curva de nivel, en su punto más bajo.

**Ejercicio 4.6** ★★☆. Comprueba la fórmula de Euler para $f(x,y)=\dfrac{x^3+y^3}{x+y}$ en $x+y>0$, y di su grado.

**Pista.** Calcula $f(\lambda x,\lambda y)$ antes de derivar.

**Solución.** $f(\lambda x,\lambda y)=\lambda^2f(x,y)$: grado 2 (de hecho $f=x^2-xy+y^2$). Entonces $xf_x+yf_y=x(2x-y)+y(2y-x)=2x^2-2xy+2y^2=2f$.

**Ejercicio 4.7** ★★☆. Usa el corolario del valor medio para acotar $|h(\mathbf b)-h(\mathbf a)|$ cuando $\mathbf a$ y $\mathbf b$ están en el cuadrado $[-1,1]\times[-1,1]$.

**Pista.** Acota $|4x(x^2-1)|$ en $[-1,1]$: su máximo está en $x=\pm1/\sqrt3$.

**Solución.** En $[-1,1]$, $|4x(x^2-1)|\le\tfrac{8}{3\sqrt3}\approx1{,}54$ y $|2y|\le2$, así que $\|\nabla h\|\le\sqrt{1{,}54^2+4}\approx2{,}52$. Como el cuadrado es convexo, $|h(\mathbf b)-h(\mathbf a)|\le2{,}52\,\|\mathbf b-\mathbf a\|$: dos puntos del cuadrado a 1 km difieren a lo sumo 252 m.

**Ejercicio 4.8** ★★★. Para $f(x,y)=\tfrac12(x^2+\kappa y^2)$ con $\kappa\ge1$, halla el paso $\eta$ que hace más rápida la convergencia del descenso por gradiente en el peor caso, y el factor de reducción por paso. ¿Qué pasa cuando $\kappa$ es grande?

**Pista.** Los factores son $|1-\eta|$ y $|1-\kappa\eta|$; minimiza el mayor de los dos.

**Solución.** El mayor de $|1-\eta|$ y $|1-\kappa\eta|$ es mínimo cuando son iguales con signos opuestos: $1-\eta=\kappa\eta-1$, o sea $\eta=\tfrac{2}{1+\kappa}$. El factor es $\tfrac{\kappa-1}{\kappa+1}$. Con $\kappa=10$ vale $\tfrac9{11}\approx0{,}82$; con $\kappa=1000$, $0{,}998$: hacen falta miles de pasos. Por eso los valles alargados, como el de Rosenbrock, son difíciles para el descenso por gradiente.

## Con la IA

### Prompt para la IA: Practica la regla de la cadena con árboles

```
Dame cinco composiciones de funciones de varias variables, de menos a más difíciles, por ejemplo $z=f(x,y)$ con $x$ y $y$ que dependen de $s$ y $t$. Para cada una, pídeme primero el árbol de dependencias y después las derivadas. Si me equivoco, dime qué camino del árbol me faltó o sobró, sin darme la respuesta completa.
```

### Prompt para la IA: El tamaño del paso

```
Explícame con un ejemplo numérico por qué el descenso por gradiente converge lento cuando la función tiene curvaturas muy distintas en dos direcciones. Después pregúntame qué paso elegiría para una función cuadrática que me des, y revisa mi razonamiento.
```

## La idea clave

El gradiente reúne las parciales en un vector, y si la función es diferenciable cada derivada direccional es su producto escalar con la dirección. Por Cauchy-Schwarz, el gradiente señala la dirección de máxima subida, mide esa pendiente con su norma y es perpendicular a las curvas y superficies de nivel; con él se escriben los planos tangentes a $z=f(x,y)$ y a $F(x,y,z)=c$. La regla de la cadena dice que la derivada de una composición es el producto de las matrices jacobianas, y de ella salen el teorema del valor medio sobre segmentos, la fórmula de Euler de las funciones homogéneas y el descenso por gradiente, que baja contra el gradiente con un paso que la curvatura limita. El gradiente apunta hacia donde la función crece más rápido y es perpendicular a sus curvas de nivel.

## Pruébate

### Pruébate

- **¿Cuánto vale $\nabla h(\tfrac12,\tfrac12)$ y qué pendiente máxima indica?**
  Respuesta: $(\tfrac32,-1)$, de norma $\sqrt{13}/2\approx1{,}80$ hm/km: 180 m por km, un 18 %.
- **¿En qué dirección es nula la derivada direccional?**
  Respuesta: En las perpendiculares al gradiente, que son las tangentes a la curva de nivel.
- **¿Cuál es el plano tangente a la sierra en una cumbre?**
  Respuesta: El horizontal $z=4$, porque ahí $\nabla h=\mathbf 0$.
- **¿Cómo se obtiene la jacobiana de $f\circ g$?**
  Respuesta: Multiplicando $Df(g(\mathbf a))$ por $Dg(\mathbf a)$, en ese orden.
- **¿Vale el teorema del valor medio con igualdad para una curva en el plano?**
  Respuesta: No: el sendero vuelve al punto de partida con velocidad de norma 1; solo vale la desigualdad.
- **¿Qué pasa en el descenso por gradiente sobre $\tfrac12(x^2+10y^2)$ con paso $0{,}21$?**
  Respuesta: Diverge: el factor en $y$ es $1-2{,}1=-1{,}1$ y los rebotes crecen.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la orientación (*aspect*) de una ladera en un SIG y por qué se calcula con $-\nabla h$ y no con $\nabla h$?
   Pista: busca «slope and aspect from DEM».
2. ¿Qué es el método del momento en el descenso por gradiente y por qué ayuda en valles alargados?
   Pista: busca «heavy ball momentum Polyak».
3. ¿Cómo funciona el optimizador Adam y qué guardan sus dos «momentos»?
   Pista: busca «Adam optimizer Kingma Ba 2014».
4. ¿Qué es el gradiente térmico vertical (*lapse rate*) de la atmósfera estándar y de dónde sale el valor de 6,5 °C por kilómetro?
   Pista: busca «International Standard Atmosphere lapse rate».

## Para saber más

### Para saber más

- [Gradient vector, tangent planes and normal lines (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/GradientVectorTangentPlane.aspx) · el gradiente y los planos tangentes a superficies de nivel, en inglés
- [Chain rule (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/ChainRule.aspx) · la regla de la cadena con árboles de dependencias, en inglés
- [Gradient descent, how neural networks learn (3Blue1Brown)](https://www.3blue1brown.com/lessons/gradient-descent) · el descenso por gradiente en una red neuronal, con animaciones, en inglés
- [Why Momentum Really Works (Distill)](https://distill.pub/2017/momentum/) · el descenso por gradiente y el momento en valles alargados, interactivo, en inglés
- [scipy.optimize.minimize](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize.html) · el optimizador de la práctica y sus métodos, en inglés
- [torch.optim (PyTorch)](https://docs.pytorch.org/docs/stable/optim.html) · los optimizadores con que se entrenan los modelos, en inglés

---

# Fórmula de Taylor, extremos y multiplicadores de Lagrange

*En la sierra de los Dos Cerros hay tres lugares donde el suelo está perfectamente horizontal: las dos cumbres y el Paso entre ellas. Una caminante que llega a cualquiera de los tres no siente pendiente, y sin embargo son lugares muy distintos: en una cumbre todo camino baja; en el Paso, hacia el este y el oeste se sube y hacia el norte y el sur se baja. Lo que los distingue es la curvatura, y la curvatura la guarda la matriz hessiana. Este capítulo escribe la fórmula de Taylor de orden dos, clasifica puntos críticos con la hessiana y sus autovalores, busca máximos y mínimos absolutos en regiones cerradas y resuelve problemas con restricciones con los multiplicadores de Lagrange: el punto más alto y el más bajo del sendero del mirador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) dejó a la caminante en la sierra con una brújula, el gradiente: apunta cuesta arriba y es perpendicular a las curvas de nivel. Pero en los lugares más interesantes del mapa la brújula se queda quieta. En las cumbres y en el Paso el gradiente es cero, y la aproximación lineal (un plano horizontal) no dice si estamos arriba, abajo o en un collado. Para eso hace falta el término siguiente de la aproximación: el de orden dos.

El relieve es el del curso:

$$
h(x,y)=4-(x^2-1)^2-y^2,\tag{5.1}
$$

con $x$, $y$ en kilómetros y $h$ en hectómetros. Su gradiente es $\nabla h=\bigl(-4x(x^2-1),\,-2y\bigr)$.

## La fórmula de Taylor de orden dos y la matriz hessiana

> **Imagínalo así.** Un topógrafo describe el terreno alrededor de una estaca con tres datos: a qué altura está la estaca, hacia dónde y cuánto se inclina el suelo, y cómo se curva (si forma una loma, una hondonada o una montura). El primer dato es el valor, el segundo es el gradiente y el tercero es la hessiana. Con los tres dibuja una superficie sencilla, un paraboloide, que copia muy bien el terreno cerca de la estaca.

En una variable, la fórmula de Taylor del [capítulo 7 de Cálculo](https://aaramirez.github.io/mate-calculo/07-taylor.html) aproxima $f(a+k)$ por $f(a)+f'(a)k+\tfrac12f''(a)k^2$. En varias variables, la primera derivada es el gradiente y la segunda es una matriz.

**Definición 5.1** (matriz hessiana). Sea $f:U\subseteq\mathbb R^n\to\mathbb R$ con derivadas parciales de segundo orden en $\mathbf a$. La **matriz hessiana** (*Hessian matrix*) de $f$ en $\mathbf a$ es la matriz $n\times n$ de sus segundas derivadas,

$$
Hf(\mathbf a)=\Bigl(f_{x_ix_j}(\mathbf a)\Bigr)_{i,j=1}^n=\begin{pmatrix}f_{xx}&f_{xy}\\ f_{yx}&f_{yy}\end{pmatrix}\ \text{(en dos variables)}.
$$

Si $f$ es de **clase $C^2$** (*twice continuously differentiable*: todas sus segundas parciales existen y son continuas), el teorema de Schwarz del [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html) da $f_{xy}=f_{yx}$ y la hessiana es simétrica.

Para la sierra, $h_{xx}=4-12x^2$, $h_{yy}=-2$ y $h_{xy}=0$. En el punto $(1/2,1/2)$ del curso, $Hh=\begin{pmatrix}1&0\\0&-2\end{pmatrix}$. Una hessiana que no es simétrica sí existe: la función $xy(x^2-y^2)/(x^2+y^2)$ del [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html) tiene parciales cruzadas $1$ y $-1$ en el origen, porque no es de clase $C^2$ ahí.

La hessiana entra en la aproximación a través de la **forma cuadrática** (*quadratic form*) $Q(\mathbf k)=\mathbf k^{\mathsf T}Hf(\mathbf a)\,\mathbf k=\sum_{i,j}f_{x_ix_j}(\mathbf a)\,k_ik_j$, que en dos variables es $f_{xx}k_1^2+2f_{xy}k_1k_2+f_{yy}k_2^2$.

La idea de la demostración es reducir todo a una variable: recorrer el segmento de $\mathbf a$ a $\mathbf a+\mathbf k$ y aplicar la fórmula de Taylor de una variable a la altura a lo largo de ese segmento.

*Diagrama: **La demostración de Taylor camina en línea recta.** A la izquierda, el segmento de $\mathbf a$ a $\mathbf a+\mathbf k$ sobre el mapa, parametrizado por $t\in[0,1]$. A la derecha, la altura a lo largo del segmento, $g(t)=f(\mathbf a+t\mathbf k)$, una función de una variable. Su derivada es $\nabla f\cdot\mathbf k$ y su segunda derivada, $\mathbf k^{\mathsf T}Hf\,\mathbf k$, por la regla de la cadena. Taylor en una variable, en $t=1$, da Taylor en varias.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-1))

**Teorema 5.2** (Taylor de orden dos con resto de Lagrange). Sea $f$ de clase $C^2$ en un abierto $U\subseteq\mathbb R^n$ que contiene el segmento de $\mathbf a$ a $\mathbf a+\mathbf k$. Existe $c\in(0,1)$ tal que

$$
f(\mathbf a+\mathbf k)=f(\mathbf a)+\nabla f(\mathbf a)\cdot\mathbf k+\tfrac12\,\mathbf k^{\mathsf T}\,Hf(\mathbf a+c\mathbf k)\,\mathbf k .\tag{5.2}
$$

**Demostración · [Teorema 5.2](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-taylor).** Sea $g(t)=f(\mathbf a+t\mathbf k)$ para $t$ en un intervalo abierto que contiene a $[0,1]$. Por la regla de la cadena del [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html), $g'(t)=\sum_i f_{x_i}(\mathbf a+t\mathbf k)\,k_i=\nabla f(\mathbf a+t\mathbf k)\cdot\mathbf k$. Cada $f_{x_i}$ es de clase $C^1$, así que se puede derivar otra vez con la misma regla:

$$
g''(t)=\sum_i\sum_j f_{x_ix_j}(\mathbf a+t\mathbf k)\,k_jk_i=\mathbf k^{\mathsf T}Hf(\mathbf a+t\mathbf k)\,\mathbf k,
$$

que es continua en $t$. La fórmula de Taylor de una variable con resto de Lagrange da $c\in(0,1)$ con $g(1)=g(0)+g'(0)+\tfrac12g''(c)$. Sustituyendo $g(1)=f(\mathbf a+\mathbf k)$, $g(0)=f(\mathbf a)$, $g'(0)=\nabla f(\mathbf a)\cdot\mathbf k$ y $g''(c)$ se obtiene [(5.2)](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#eq:cv05-taylor-resto). $\blacksquare$

∎

El resto de Lagrange evalúa la hessiana en un punto intermedio que no se conoce. Lo que importa en la práctica es que, cerca de $\mathbf a$, la hessiana en ese punto se parece a la de $\mathbf a$.

**Corolario 5.3** (Taylor de orden dos con resto pequeño). Si $f$ es de clase $C^2$ cerca de $\mathbf a$, entonces

$$
f(\mathbf a+\mathbf k)=f(\mathbf a)+\nabla f(\mathbf a)\cdot\mathbf k+\tfrac12\,\mathbf k^{\mathsf T}Hf(\mathbf a)\,\mathbf k+R(\mathbf k),\qquad \lim_{\mathbf k\to\mathbf 0}\frac{R(\mathbf k)}{\|\mathbf k\|^2}=0 .\tag{5.3}
$$

**Demostración · [Corolario 5.3](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-taylor-o).** Por el [Teorema 5.2](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-taylor), $R(\mathbf k)=\tfrac12\,\mathbf k^{\mathsf T}\bigl(Hf(\mathbf a+c\mathbf k)-Hf(\mathbf a)\bigr)\mathbf k$. Si $M=(m_{ij})$ es cualquier matriz, $|\mathbf k^{\mathsf T}M\mathbf k|\le\sum_{i,j}|m_{ij}|\,|k_i|\,|k_j|\le\bigl(\sum_{i,j}|m_{ij}|\bigr)\|\mathbf k\|^2$. Así

$$
\frac{|R(\mathbf k)|}{\|\mathbf k\|^2}\le\frac12\sum_{i,j}\bigl|f_{x_ix_j}(\mathbf a+c\mathbf k)-f_{x_ix_j}(\mathbf a)\bigr|,
$$

y el lado derecho tiende a $0$ cuando $\mathbf k\to\mathbf0$, porque $\mathbf a+c\mathbf k\to\mathbf a$ y las segundas parciales son continuas. $\blacksquare$

∎

**Ejemplo 5.4** (la sierra cerca de (1/2, 1/2)). En $\mathbf a=(1/2,1/2)$: $h=51/16$, $\nabla h=(3/2,-1)$ y $Hh=\operatorname{diag}(1,-2)$. Con $\mathbf k=(k_1,k_2)$, el polinomio de Taylor de orden dos es

$$
T_2(\mathbf k)=\tfrac{51}{16}+\tfrac32k_1-k_2+\tfrac12\bigl(k_1^2-2k_2^2\bigr).
$$

Con $\mathbf k=(0{,}1;\,0{,}1)$ el valor real es $h(0{,}6;\,0{,}6)=3{,}2304$. El plano tangente da $3{,}2375$ (error $0{,}0071$) y $T_2$ da $3{,}2325$ (error $0{,}0021$). Con $\mathbf k=(0{,}01;\,0{,}01)$ los errores bajan a $0{,}000052$ y $0{,}0000020$: el del plano se divide entre unos 100, el de $T_2$ entre unos 1.000, porque el resto de $T_2$ es de orden $\|\mathbf k\|^3$ cuando $f$ tiene terceras derivadas continuas.

*Diagrama: **El paraboloide de Taylor abraza la sierra.** La malla gris es el relieve $h$ sobre $[-2,2]\times[-2,2]$, con los dos cerros y el Paso. La superficie azul es $T_2$ en $(1/2,1/2)$, un paraboloide hiperbólico (los signos de la hessiana son $+$ y $-$). Cerca del punto naranja las dos superficies casi coinciden; lejos, se separan.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-2))

> **Laboratorio interactivo: Mueve el punto y compara la superficie con su paraboloide de Taylor de orden dos**
>
> Mueve el punto base $(x_0,y_0)$ y el tamaño de la ventana. La malla es el relieve de la sierra; la superficie coloreada, el polinomio de Taylor de orden dos en ese punto (o el plano tangente, si eliges orden uno). Arrastra sobre la figura para girarla. La lectura da el gradiente, la hessiana, la forma del paraboloide y el error máximo en la ventana: al achicar la ventana a la mitad, el error de orden uno se divide entre unos 4 y el de orden dos entre unos 8.
>
> Mueve el punto y achica la ventana. Arrastra sobre la figura para girarla. La lectura compara el error máximo en la ventana con el de una ventana de la mitad de tamaño.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-lab-3

## Puntos críticos: máximos, mínimos y puntos de silla

**Definición 5.5** (extremos locales y puntos críticos). Sea $f:U\to\mathbb R$ con $U\subseteq\mathbb R^n$ abierto. Se dice que $f$ tiene un **máximo local** (*local maximum*) en $\mathbf a$ si existe $r>0$ con $f(\mathbf x)\le f(\mathbf a)$ para todo $\mathbf x\in B(\mathbf a,r)$, y un **mínimo local** (*local minimum*) si $f(\mathbf x)\ge f(\mathbf a)$ ahí; si la desigualdad es estricta para $\mathbf x\ne\mathbf a$, el extremo es **estricto**. Un **punto crítico** (*critical point*) es un $\mathbf a$ donde $f$ es diferenciable y $\nabla f(\mathbf a)=\mathbf 0$. Un punto crítico que no es extremo local es un **punto de silla** (*saddle point*).

**Teorema 5.6** (condición necesaria de primer orden). Si $f$ tiene un extremo local en $\mathbf a$ y es diferenciable ahí, entonces $\nabla f(\mathbf a)=\mathbf0$.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-fermat).** Para cada $i$, la función de una variable $g_i(t)=f(\mathbf a+t\mathbf e_i)$ está definida cerca de $t=0$ y tiene un extremo local en $0$. Por el teorema de Fermat de una variable ([capítulo 6 de Cálculo](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html)), $g_i'(0)=0$, y $g_i'(0)=f_{x_i}(\mathbf a)$. $\blacksquare$

∎

El recíproco es falso. La condición dice dónde buscar, no qué se encuentra. Y un extremo puede estar donde $f$ no es diferenciable: $\sqrt{x^2+y^2}$ tiene su mínimo en el vértice del cono, sin gradiente.

**Ejemplo 5.7** (los tres puntos horizontales de la sierra). $\nabla h=\mathbf0$ pide $-4x(x^2-1)=0$ y $-2y=0$: $x\in\{-1,0,1\}$ e $y=0$. Son el **Cerro Oeste** $(-1,0)$ y el **Cerro Este** $(1,0)$, de altura $4$ (400 m), y **el Paso** $(0,0)$, de altura $3$. En los cerros $h\le4$ en todo el plano, porque $h=4-(\text{dos cuadrados})$: son máximos absolutos. En el Paso, caminando por el eje $x$ la altura es $4-(x^2-1)^2=3+2x^2-x^4$, que sube; caminando por el eje $y$ es $3-y^2$, que baja. Es un punto de silla.

*Diagrama: **Los puntos críticos de la sierra en el mapa.** Curvas de nivel de $h$ cada $0{,}5$ hm sobre $[-2,2]\times[-2,2]$. Alrededor de cada cerro las curvas forman óvalos cerrados que se achican hacia la cumbre: así se ve un máximo en un mapa. En el Paso la curva de nivel $3$ se cruza a sí misma en forma de ocho, y entre sus lazos se cuelan las curvas de nivel más bajas: así se ve una silla. Flechas pequeñas: el gradiente, que se anula en los tres puntos marcados.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-3))

El nombre «silla» viene de la montura de un caballo: desde el lomo, hacia la cabeza y hacia la cola el cuero sube, y hacia los costados baja. En geografía es un **collado** o paso de montaña, por donde los caminos cruzan las cordilleras: es el punto más bajo de la cresta y a la vez el más alto del camino que va de un valle al otro.

## El criterio del hessiano en dos variables y su forma general con autovalores

En un punto crítico, el término lineal de Taylor desaparece y queda

$$
f(\mathbf a+\mathbf k)-f(\mathbf a)=\tfrac12\,Q(\mathbf k)+R(\mathbf k),\qquad Q(\mathbf k)=\mathbf k^{\mathsf T}Hf(\mathbf a)\,\mathbf k .
$$

Si la forma cuadrática $Q$ tiene signo fijo, para $\mathbf k$ pequeño manda ella y el resto $R$ no puede cambiar el signo.

**Definición 5.8** (formas definidas e indefinidas). Una forma cuadrática $Q(\mathbf k)=\mathbf k^{\mathsf T}A\mathbf k$, con $A$ simétrica, es **definida positiva** (*positive definite*) si $Q(\mathbf k)>0$ para todo $\mathbf k\ne\mathbf0$; **definida negativa** si $Q(\mathbf k)<0$ para todo $\mathbf k\ne\mathbf0$; e **indefinida** (*indefinite*) si toma valores positivos y negativos. Por el teorema espectral, $A$ es definida positiva si y solo si todos sus autovalores son positivos, definida negativa si todos son negativos, e indefinida si tiene autovalores de los dos signos.

Ejemplo: $k_1^2+k_2^2$ es definida positiva (un cuenco); $-k_1^2-3k_2^2$, definida negativa (una cúpula); $k_1^2-k_2^2$ es indefinida (una silla). Contraejemplo de que «autovalores no negativos» no basta: $k_1^2$ no es definida positiva, porque se anula en $(0,1)$; es **semidefinida**.

El teorema espectral y la clasificación de las formas cuadráticas por su signatura están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html). Lo que se usa aquí es la consecuencia geométrica: en la base de autovectores, $Q=\lambda_1u_1^2+\dots+\lambda_nu_n^2$, y los ejes de esa base son las direcciones de curvatura máxima y mínima.

*Diagrama: **Tres formas cuadráticas, tres superficies.** Cuenco, $Q=k_1^2+k_2^2$, autovalores $1$ y $1$: todo sube desde el centro. Cúpula, $Q=-k_1^2-k_2^2$, autovalores $-1$ y $-1$: todo baja. Silla, $Q=k_1^2-k_2^2$, autovalores $1$ y $-1$: sube a lo largo de un eje y baja a lo largo del otro. Debajo de cada superficie, sus curvas de nivel: óvalos para el cuenco y la cúpula, hipérbolas para la silla.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-4))

**Lema 5.9** (una forma definida positiva está lejos de cero). Si $Q$ es definida positiva, existe $m>0$ tal que $Q(\mathbf k)\ge m\|\mathbf k\|^2$ para todo $\mathbf k\in\mathbb R^n$.

**Demostración · [Lema 5.9](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-cota).** La esfera unidad $S=\{\mathbf u:\|\mathbf u\|=1\}$ es cerrada y acotada, y $Q$ es continua (es un polinomio). Por el teorema de los valores extremos ([Teorema 5.13](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-weierstrass), más abajo), $Q$ alcanza en $S$ un mínimo $m=Q(\mathbf u_0)$, y $m>0$ porque $\mathbf u_0\ne\mathbf0$. Para $\mathbf k\ne\mathbf0$, $Q(\mathbf k)=\|\mathbf k\|^2\,Q(\mathbf k/\|\mathbf k\|)\ge m\|\mathbf k\|^2$ porque $Q$ es homogénea de grado $2$; para $\mathbf k=\mathbf0$ es una igualdad. $\blacksquare$

∎

**Teorema 5.10** (criterio del hessiano). Sea $f$ de clase $C^2$ cerca de $\mathbf a$, con $\nabla f(\mathbf a)=\mathbf0$.

1. Si $Hf(\mathbf a)$ es definida positiva (todos sus autovalores son positivos), $f$ tiene un mínimo local estricto en $\mathbf a$.
2. Si $Hf(\mathbf a)$ es definida negativa (todos negativos), $f$ tiene un máximo local estricto en $\mathbf a$.
3. Si $Hf(\mathbf a)$ es indefinida (autovalores de los dos signos), $\mathbf a$ es un punto de silla.

La idea: el resto $R(\mathbf k)$ es mucho más chico que $\|\mathbf k\|^2$, y una forma definida es al menos $m\|\mathbf k\|^2$; la forma gana.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-hessiano).** (1) Sea $m$ el del [Lema 5.9](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-cota) para $Q(\mathbf k)=\mathbf k^{\mathsf T}Hf(\mathbf a)\mathbf k$. Por el [Corolario 5.3](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-taylor-o) hay $r>0$ tal que $|R(\mathbf k)|\le\frac m4\|\mathbf k\|^2$ si $0<\|\mathbf k\|<r$. Entonces

$$
f(\mathbf a+\mathbf k)-f(\mathbf a)=\tfrac12Q(\mathbf k)+R(\mathbf k)\ge\tfrac m2\|\mathbf k\|^2-\tfrac m4\|\mathbf k\|^2=\tfrac m4\|\mathbf k\|^2>0 .
$$

(2) Se aplica (1) a $-f$. (3) Sean $\mathbf u$ y $\mathbf w$ unitarios con $Q(\mathbf u)=\alpha>0$ y $Q(\mathbf w)=-\beta<0$. Para $t\ne0$ pequeño,

$$
\frac{f(\mathbf a+t\mathbf u)-f(\mathbf a)}{t^2}=\frac\alpha2+\frac{R(t\mathbf u)}{t^2}\ \longrightarrow\ \frac\alpha2>0,
$$

porque $\|t\mathbf u\|^2=t^2$. Así $f(\mathbf a+t\mathbf u)>f(\mathbf a)$ para $t$ pequeño, y del mismo modo $f(\mathbf a+t\mathbf w)<f(\mathbf a)$. En toda bola alrededor de $\mathbf a$ hay valores mayores y menores que $f(\mathbf a)$: no es extremo. $\blacksquare$

∎

En dos variables no hace falta calcular autovalores. Con $D=\det Hf(\mathbf a)=f_{xx}f_{yy}-f_{xy}^2$, el **discriminante** (*discriminant*), basta mirar dos signos.

**Corolario 5.11** (el criterio en dos variables). Sea $f$ de clase $C^2$ cerca de un punto crítico $\mathbf a\in\mathbb R^2$. Si $D>0$ y $f_{xx}(\mathbf a)>0$, hay un mínimo local; si $D>0$ y $f_{xx}(\mathbf a)<0$, un máximo local; si $D<0$, un punto de silla. Si $D=0$, el criterio no decide.

**Demostración · [Corolario 5.11](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-hessiano-2).** Los autovalores $\lambda_1,\lambda_2$ de la hessiana cumplen $\lambda_1\lambda_2=D$ y $\lambda_1+\lambda_2=f_{xx}+f_{yy}$. Si $D<0$ tienen signos opuestos: silla, por el [Teorema 5.10](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-hessiano). Si $D>0$ tienen el mismo signo, y además $f_{xx}f_{yy}>f_{xy}^2\ge0$, así que $f_{xx}$ y $f_{yy}$ tienen el mismo signo, el de su suma, que es el de los autovalores. $\blacksquare$

∎

En los cerros, $Hh=\begin{pmatrix}-8&0\\0&-2\end{pmatrix}$: $D=16>0$ y $h_{xx}=-8<0$, máximo. En el Paso, $Hh=\begin{pmatrix}4&0\\0&-2\end{pmatrix}$: $D=-8<0$, silla. Los autovalores $4$ y $-2$ dicen además cómo es la silla: sube hacia el este y el oeste con curvatura $4$, y baja hacia el norte y el sur con curvatura $-2$.

> **Laboratorio interactivo: Mueve los coeficientes de una forma cuadrática y mira la superficie pasar de cuenco a silla**
>
> Mueve $a$, $b$ y $c$ en $Q(x,y)=ax^2+2bxy+cy^2$, cuya matriz es $\begin{pmatrix}a&b\\b&c\end{pmatrix}$. La superficie se colorea en azul donde $Q>0$ y en rojo donde $Q<0$, y las flechas marcan los dos ejes propios. Prueba subir $b$ con $a=c=1$: la forma deja de ser un cuenco exactamente cuando $b$ pasa de $1$, que es cuando el discriminante $ac-b^2$ cruza el cero. Arrastra la figura o usa «Girar la vista».
>
> Mueve a, b y c. Arrastra sobre la figura para girarla. Las flechas del piso son los autovectores: a lo largo de cada una la superficie es una parábola de curvatura igual a su autovalor.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-lab-1

*Diagrama: **Cómo clasificar un punto crítico.** Primero se resuelve $\nabla f=\mathbf0$. En cada solución se calcula la hessiana y su discriminante $D$ (o sus autovalores). $D<0$: silla. $D>0$: el signo de $f_{xx}$ decide entre mínimo y máximo. $D=0$ (algún autovalor nulo): el criterio no decide y hay que estudiar $f$ directamente, por ejemplo sobre rectas o curvas que pasan por el punto.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-5))

**Observación 5.12** (cuando la hessiana no decide). Las cuatro funciones $x^4+y^4$, $-x^4-y^4$, $x^4-y^4$ y $x^3-3xy^2$ tienen un punto crítico en el origen con hessiana nula. La primera tiene un mínimo, la segunda un máximo y las dos últimas, una silla. La de $x^3-3xy^2$ es la **silla de mono** (*monkey saddle*): baja en tres direcciones y sube en otras tres, con lugar para las dos piernas y la cola. Con $D=0$, el término de orden dos no ve nada y la respuesta está en los términos de orden superior.

*Diagrama: **Cuatro puntos críticos con la misma hessiana nula.** Mapas de curvas de nivel alrededor del origen, con los valores positivos en azul y los negativos en rojo. $x^4+y^4$: óvalos azules, mínimo. $-x^4-y^4$: óvalos rojos, máximo. $x^4-y^4$: cuatro sectores alternados, silla. $x^3-3xy^2$: seis sectores alternados, la silla de mono. El criterio del hessiano no distingue ninguno de los cuatro.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-6))

> **Laboratorio interactivo: Clasificador de puntos críticos: escribe f y mira, paso a paso, los puntos críticos, la hessiana y sus autovalores**
>
> Escribe una función de $x$ e $y$ (con `+ - * / ^`, paréntesis, `sin`, `cos`, `exp`, `sqrt`, `log`) o elige un ejemplo, y pulsa «Clasificar». El laboratorio busca los puntos donde el gradiente se anula en la ventana (con el método de Newton desde una cuadrícula de puntos de partida), calcula la hessiana por diferencias finitas y sus autovalores, y marca cada punto en el mapa: triángulo hacia arriba para un máximo, hacia abajo para un mínimo, cruz para una silla y círculo vacío si el criterio no decide. Recorre los puntos con «Siguiente».
>
> Escribe f con `x`, `y`, números, `+ - * / ^`, paréntesis y `sin cos tan exp sqrt log abs` (la multiplicación siempre con `*`). Pulsa «Clasificar» y recorre los puntos con «Siguiente punto», o toca uno en el mapa.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-lab-4

### Práctica (en la terminal): Puntos críticos con SymPy: la silla de mono y tres funciones más

Vas a encontrar y clasificar los puntos críticos de cuatro funciones con `sympy.solve` y `sympy.hessian`, y a ver qué pasa cuando la hessiana es nula. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `puntos_criticos.py`:

```
"""Puntos críticos y su clasificación con la hessiana y sus autovalores (SymPy).

Uso: python puntos_criticos.py
"""
import sympy as sp

x, y = sp.symbols("x y", real=True)
funciones = {
    "silla de mono x^3 - 3xy^2": x**3 - 3*x*y**2,
    "la sierra h = 4 - (x^2-1)^2 - y^2": 4 - (x**2 - 1)**2 - y**2,
    "x^4 + y^4": x**4 + y**4,
    "x y e^(-(x^2+y^2)/2)": x*y*sp.exp(-(x**2 + y**2)/2),
}

def clasificar(autovalores):
    if any(l == 0 for l in autovalores):
        return "el criterio no decide (hessiana singular)"
    if all(l > 0 for l in autovalores):
        return "mínimo local"
    if all(l < 0 for l in autovalores):
        return "máximo local"
    return "punto de silla"

for nombre, f in funciones.items():
    print(f"\n{nombre}")
    grad = [sp.diff(f, v) for v in (x, y)]
    H = sp.hessian(f, (x, y))
    for p in sp.solve(grad, [x, y], dict=True):
        Hp = H.subs(p)
        ev = list(Hp.eigenvals().keys())
        print(f"  ({p[x]}, {p[y]}): f = {sp.simplify(f.subs(p))}, "
              f"H = {Hp.tolist()}, autovalores {ev} -> {clasificar(ev)}")
        if any(l == 0 for l in ev):
            t = sp.symbols("t")
            fx = sp.expand(f.subs({x: p[x] + t, y: p[y]}) - f.subs(p))
            fy = sp.expand(f.subs({x: p[x], y: p[y] + t}) - f.subs(p))
            print(f"     sobre los ejes: f - f(p) = {fx} (en x), {fy} (en y)")
```

2. Córrelo:

```
python puntos_criticos.py
```

En esta máquina, la salida fue:

```
silla de mono x^3 - 3xy^2
  (0, 0): f = 0, H = [[0, 0], [0, 0]], autovalores [0] -> el criterio no decide (hessiana singular)
     sobre los ejes: f - f(p) = t**3 (en x), 0 (en y)

la sierra h = 4 - (x^2-1)^2 - y^2
  (-1, 0): f = 4, H = [[-8, 0], [0, -2]], autovalores [-8, -2] -> máximo local
  (0, 0): f = 3, H = [[4, 0], [0, -2]], autovalores [4, -2] -> punto de silla
  (1, 0): f = 4, H = [[-8, 0], [0, -2]], autovalores [-8, -2] -> máximo local

x^4 + y^4
  (0, 0): f = 0, H = [[0, 0], [0, 0]], autovalores [0] -> el criterio no decide (hessiana singular)
     sobre los ejes: f - f(p) = t**4 (en x), t**4 (en y)

x y e^(-(x^2+y^2)/2)
  (-1, -1): f = exp(-1), H = [[-2*exp(-1), 0], [0, -2*exp(-1)]], autovalores [-2*exp(-1)] -> máximo local
  (-1, 1): f = -exp(-1), H = [[2*exp(-1), 0], [0, 2*exp(-1)]], autovalores [2*exp(-1)] -> mínimo local
  (0, 0): f = 0, H = [[0, 1], [1, 0]], autovalores [-1, 1] -> punto de silla
  (1, -1): f = -exp(-1), H = [[2*exp(-1), 0], [0, 2*exp(-1)]], autovalores [2*exp(-1)] -> mínimo local
  (1, 1): f = exp(-1), H = [[-2*exp(-1), 0], [0, -2*exp(-1)]], autovalores [-2*exp(-1)] -> máximo local
```

3. Agrega `-x**4 - y**4` y `x**4 - y**4` al diccionario y vuelve a correrlo.

**Qué observar:** en la silla de mono y en $x^4+y^4$ la hessiana es la matriz nula y el criterio no decide (SymPy lista un solo autovalor, $0$, porque `eigenvals` agrupa los repetidos). Las líneas «sobre los ejes» resuelven los dos casos: $t^3$ cambia de signo, así que el origen de la silla de mono no es extremo; $t^4$ no cambia, y en $x^4+y^4$ hay un mínimo (que $x^4+y^4\ge0$ confirma). En la última función, el origen es una silla con hessiana $\begin{pmatrix}0&1\\1&0\end{pmatrix}$: las diagonales $f_{xx}$ y $f_{yy}$ son cero y aun así la forma es indefinida.

## Extremos absolutos en regiones cerradas y acotadas

Un problema de verdad rara vez se plantea en todo el plano. Se busca el punto más alto **dentro de una parcela**, el costo mínimo con **recursos limitados**. La pregunta deja de ser local: ¿cuál es el valor más grande que toma $f$ en un conjunto $K$, y dónde lo toma?

**Teorema 5.13** (teorema de los valores extremos). Si $K\subseteq\mathbb R^n$ es cerrado y acotado (**compacto**, *compact*) y no vacío, y $f:K\to\mathbb R$ es continua, entonces $f$ alcanza en $K$ un máximo y un mínimo absolutos.

La demostración en la recta, con el teorema de Heine-Borel, está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html); en $\mathbb R^n$ es la misma, con sucesiones y el teorema de Bolzano-Weierstrass en cada coordenada. Las dos hipótesis importan. En el disco abierto $x^2+y^2<1$, la función $x$ no alcanza su máximo (se acerca a $1$ sin llegar). En el plano entero, que no es acotado, $x$ no tiene máximo.

Si el máximo está en un punto interior de $K$ donde $f$ es diferenciable, ahí el gradiente es cero ([Teorema 5.6](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-fermat)). Si no, está en la frontera. Eso da un método de tres pasos:

1. Encontrar los puntos críticos de $f$ en el interior de $K$ (y los puntos donde $f$ no es diferenciable).
2. Encontrar los candidatos en la frontera: parametrizándola y resolviendo un problema de una variable, o con los multiplicadores de la sección siguiente.
3. Evaluar $f$ en todos los candidatos. El mayor valor es el máximo absoluto y el menor, el mínimo.

No hace falta clasificar los puntos críticos: basta compararlos.

**Ejemplo 5.14** (la sierra dentro del sendero). Se buscan el punto más alto y el más bajo de la sierra en el disco cerrado $K=\{x^2+y^2\le1\}$, la zona que encierra el sendero del mirador. **Interior:** de los tres puntos críticos de $h$, solo el Paso $(0,0)$ está en el disco abierto, con $h=3$. **Frontera:** sobre la circunferencia $\mathbf r(t)=(\cos t,\sin t)$, $x^2-1=-\sin^2t$, así que

$$
h(\cos t,\sin t)=4-\sin^4t-\sin^2t .\tag{5.4}
$$

Con $s=\sin^2t\in[0,1]$, la altura es $4-s-s^2$, decreciente en $s$: vale $4$ en $s=0$ (los puntos $(\pm1,0)$, las cumbres) y $2$ en $s=1$ (los puntos $(0,\pm1)$). **Comparación:** candidatos $3$, $4$ y $2$. El máximo absoluto es $4$, en las dos cumbres, y el mínimo absoluto es $2$, en los puntos norte y sur del sendero. El Paso es candidato, pero no gana nada.

*Diagrama: **Candidatos en el disco del sendero.** El disco $x^2+y^2\le1$ sobre el mapa de la sierra. En el interior, un solo punto crítico: el Paso, con altura $3$. Sobre el borde, cuatro candidatos: las cumbres $(\pm1,0)$, con $4$, y los puntos $(0,\pm1)$, con $2$. La tabla de la derecha los compara: el máximo está en el borde, en las cumbres, y el mínimo también está en el borde.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-7))

> **Laboratorio interactivo: Recorre el interior y el borde de un disco y mira competir los candidatos hasta elegir el máximo y el mínimo absolutos**
>
> Elige el radio $R$ del disco centrado en el Paso y mueve el punto $t$ sobre la circunferencia (o pulsa «Recorrer»). A la izquierda, el disco sobre el mapa de la sierra con los puntos críticos que caen adentro; a la derecha, la altura a lo largo del borde, $h(R\cos t,R\sin t)$. La tabla junta los candidatos del interior y del borde y marca el ganador de cada lado. Con $R=1$ el máximo está en el borde; desde $R$ un poco mayor que $1$ las cumbres quedan adentro y el máximo pasa al interior.
>
> Mueve R y recorre el borde. La tabla de la lectura junta los candidatos del interior (los puntos críticos dentro del disco) y del borde (el máximo y el mínimo de la gráfica de la derecha), y elige al ganador.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-lab-5

## Optimizar con restricciones: el método de los multiplicadores de Lagrange

La caminante quiere saber cuál es el punto más alto del **sendero del mirador**, la circunferencia $x^2+y^2=1$. Ya no puede ir a cualquier parte: tiene que quedarse en el sendero. Es un problema de **optimización con restricciones** (*constrained optimization*): maximizar $f(\mathbf x)$ sujeto a $g(\mathbf x)=0$. En el ejemplo anterior se resolvió parametrizando la circunferencia; muchas restricciones no se dejan parametrizar con facilidad, y el método de Lagrange no lo necesita.

> **Imagínalo así.** Camina por el sendero con el mapa topográfico en la mano. Mientras el sendero corta las curvas de nivel, cada paso te lleva a una curva más alta o más baja. En el punto más alto del sendero no cortas ninguna curva: el sendero va **rozando** una curva de nivel, tangente a ella. Ahí las dos curvas tienen la misma recta tangente, y sus perpendiculares, los gradientes, son paralelos.

**Teorema 5.15** (multiplicadores de Lagrange). Sean $f,g$ de clase $C^1$ en un abierto $U\subseteq\mathbb R^n$, $S=\{\mathbf x\in U:g(\mathbf x)=0\}$ y $\mathbf a\in S$ con $\nabla g(\mathbf a)\ne\mathbf0$. Si la restricción de $f$ a $S$ tiene un extremo local en $\mathbf a$, existe un número $\lambda$, el **multiplicador de Lagrange** (*Lagrange multiplier*), tal que

$$
\nabla f(\mathbf a)=\lambda\,\nabla g(\mathbf a).\tag{5.5}
$$

Con $k<n$ restricciones $g_1=\dots=g_k=0$ cuyos gradientes en $\mathbf a$ son linealmente independientes, la condición es $\nabla f(\mathbf a)=\lambda_1\nabla g_1(\mathbf a)+\dots+\lambda_k\nabla g_k(\mathbf a)$.

En la práctica: se resuelve el sistema de $n+1$ ecuaciones $\nabla f=\lambda\nabla g$, $g=0$ con $n+1$ incógnitas, se evalúa $f$ en las soluciones y se comparan, como en la sección anterior. Si $S$ es compacto, el máximo y el mínimo existen y están entre las soluciones (o entre los puntos de $S$ con $\nabla g=\mathbf0$, si los hay).

**Ejemplo 5.16** (el punto más alto y el más bajo del sendero). Con $g(x,y)=x^2+y^2-1$, $\nabla g=(2x,2y)$, que no se anula en la circunferencia. El sistema es

$$
-4x(x^2-1)=2\lambda x,\qquad -2y=2\lambda y,\qquad x^2+y^2=1 .
$$

De la segunda: $y=0$ o $\lambda=-1$. **Si $y=0$**, $x=\pm1$ y la primera da $0=\pm2\lambda$, así que $\lambda=0$: son las cumbres, con $h=4$. **Si $\lambda=-1$**, la primera queda $-4x(x^2-1)=-2x$, es decir $x=0$ o $x^2=3/2$; pero $x^2=3/2$ daría $y^2=-1/2$, imposible. Queda $x=0$, $y=\pm1$, con $h=2$. El sendero tiene su punto más alto en las cumbres (4, 400 m) y el más bajo en $(0,\pm1)$ (2, 200 m), como dio [(5.4)](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#eq:cv05-sendero).

*Diagrama: **El sendero roza las curvas de nivel en los cuatro puntos de Lagrange.** La circunferencia del sendero sobre las curvas de nivel de la sierra. En las cumbres $(\pm1,0)$ el sendero toca la curva de nivel $4$, que es un solo punto, y $\nabla h=\mathbf0$: $\lambda=0$. En $(0,\pm1)$ el sendero es tangente a la curva de nivel $2$, y $\nabla h=(0,\mp2)$ apunta hacia adentro, paralelo a $\nabla g=(0,\pm2)$, que apunta hacia afuera: $\lambda=-1$. En un punto cualquiera, como $t=\pi/4$, el sendero cruza las curvas y los gradientes no son paralelos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-8))

*Diagrama: **La altura a lo largo del sendero.** La gráfica de $4-\sin^2t-\sin^4t$ para $t\in[0,2\pi]$: vale $4$ en $t=0$ y $t=\pi$ (las cumbres) y $2$ en $t=\pi/2$ y $3\pi/2$. Las líneas punteadas marcan los cuatro valores de $t$ que da el método de Lagrange: son exactamente los máximos y mínimos de la función de una variable.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-9))

**Observación 5.17** (qué mide el multiplicador). Si la restricción es $g(\mathbf x)=c$ y $M(c)$ es el valor óptimo, en condiciones razonables $M'(c)=\lambda$: el multiplicador mide cuánto mejora el óptimo si se afloja la restricción. En el sendero de radio $\sqrt c$, el punto más bajo es $(0,\sqrt c)$ con altura $3-c$, y $\frac{d}{dc}(3-c)=-1=\lambda$. En las cumbres $\lambda=0$: mover un poco el sendero casi no cambia su punto más alto, porque la cumbre es un máximo aunque no haya sendero. En economía, $\lambda$ es el **precio sombra** (*shadow price*) de un recurso.

> **Laboratorio interactivo: Lagrange en vivo: desliza la curva de nivel de f hasta que toque la restricción, con los dos gradientes dibujados**
>
> Elige la función $f$ (la sierra, $x+y$ o $xy$) y mueve el nivel $c$: la curva $f=c$ se dibuja en azul sobre el sendero, en naranja. Sube $c$ hasta que la curva apenas toque el sendero: ese $c$ es el máximo de $f$ en la restricción. Mueve también el punto $t$ sobre el sendero: las flechas son $\nabla f$ (azul) y $\nabla g$ (naranja). La lectura da el ángulo entre ellas y el cociente que haría de $\lambda$; en los puntos de Lagrange el ángulo es $0°$ o $180°$.
>
> Sube c hasta que la curva azul apenas toque el sendero: ese nivel es el máximo de f sobre el sendero. Luego mueve t hasta ese punto de contacto y mira las dos flechas alinearse.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-lab-2

## Por qué funciona: gradientes paralelos en el punto óptimo

La analogía del sendero tiene un contenido preciso. Si la caminante está en un punto $\mathbf a$ de la restricción y se mueve con velocidad $\mathbf v$ a lo largo de ella, la altura cambia a razón de $\nabla f(\mathbf a)\cdot\mathbf v$ (regla de la cadena). En un óptimo esa razón tiene que ser cero para **toda** dirección permitida. Las direcciones permitidas son las tangentes a $S$, que son las perpendiculares a $\nabla g(\mathbf a)$. Un vector perpendicular a todo lo que es perpendicular a $\nabla g(\mathbf a)$ es un múltiplo de $\nabla g(\mathbf a)$.

*Diagrama: **Si el gradiente tuviera una componente a lo largo de la restricción, se podría mejorar.** A la izquierda, un punto que no es óptimo: $\nabla f$ se descompone en una parte normal a la curva $g=0$ y una parte tangente; caminar en el sentido de la parte tangente sube. A la derecha, el óptimo: la parte tangente es cero, $\nabla f$ es normal a la curva y por eso paralelo a $\nabla g$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#05-diagrama-10))

**Demostración · [Teorema 5.15](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#cv05-lagrange).** Se hace con $n=2$ y una restricción; el caso general es igual, con el teorema de la función implícita en más variables. Como $\nabla g(\mathbf a)\ne\mathbf0$, alguna parcial no se anula; supón $g_y(\mathbf a)\ne0$. Por el teorema de la función implícita del [cap. 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html), cerca de $\mathbf a=(a_1,a_2)$ el conjunto $S$ es la gráfica $y=\varphi(x)$ de una función $C^1$ con $\varphi(a_1)=a_2$ y $\varphi'(a_1)=-g_x(\mathbf a)/g_y(\mathbf a)$. La curva $\mathbf r(x)=(x,\varphi(x))$ recorre $S$ cerca de $\mathbf a$, y $F(x)=f(\mathbf r(x))$ tiene un extremo local en $a_1$. Por Fermat y la regla de la cadena,

$$
0=F'(a_1)=\nabla f(\mathbf a)\cdot\mathbf r'(a_1)=f_x(\mathbf a)+f_y(\mathbf a)\,\varphi'(a_1)=f_x(\mathbf a)-f_y(\mathbf a)\frac{g_x(\mathbf a)}{g_y(\mathbf a)} .
$$

Con $\lambda=f_y(\mathbf a)/g_y(\mathbf a)$ esto dice $f_x(\mathbf a)=\lambda g_x(\mathbf a)$, y la definición de $\lambda$ da $f_y(\mathbf a)=\lambda g_y(\mathbf a)$. Es [(5.5)](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html#eq:cv05-lagrange). $\blacksquare$

∎

La hipótesis $\nabla g(\mathbf a)\ne\mathbf0$ no es un tecnicismo. Con $g(x,y)=y^3-x^2$, la curva $g=0$ tiene una cúspide en el origen, donde $\nabla g=\mathbf0$. La función $f(x,y)=y$ alcanza su mínimo sobre esa curva en el origen (porque $y^3=x^2\ge0$), pero $\nabla f=(0,1)$ no es múltiplo de $\nabla g(\mathbf0)=\mathbf0$. Las ecuaciones de Lagrange no encuentran ese punto: hay que agregar a mano los puntos donde $\nabla g=\mathbf 0$.

El mismo razonamiento, para extremos libres, es la condición $\nabla f=\mathbf0$: sin restricción, todas las direcciones están permitidas y el gradiente tiene que ser perpendicular a todas. Lagrange es Fermat con menos direcciones.

## La programación lineal y no lineal está en Investigación de operaciones

Este capítulo resolvió problemas con pocas variables, funciones suaves y restricciones de igualdad. Los problemas de la industria tienen miles de variables y restricciones de desigualdad ($g(\mathbf x)\le0$: no gastar más del presupuesto, no superar la capacidad de una planta). Para ellos el método de Lagrange se generaliza en las **condiciones de Karush-Kuhn-Tucker** (*KKT conditions*): en el óptimo, $\nabla f$ es combinación de los gradientes de las restricciones activas, con multiplicadores de signo fijo. Las formuló Karush en su tesis de maestría de 1939 y las publicaron Kuhn y Tucker en 1951.

Cuando $f$ y las restricciones son lineales, la región factible es un poliedro y el óptimo está en un vértice: es la **programación lineal** (*linear programming*), con el método símplex y los métodos de punto interior. Todo eso está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html), y los programas que lo resuelven, en su capítulo de [solucionadores](https://aaramirez.github.io/investigacion-de-operaciones/14-solucionadores-en-la-practica.html). Para encontrar un punto crítico numéricamente, el **método de Newton en varias variables** usa la hessiana: es el tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

> **En la práctica.** **La hessiana y los multiplicadores están dentro de los programas de optimización.** `scipy.optimize.minimize` resuelve problemas con restricciones con el método SLSQP (programación cuadrática secuencial), que en cada paso aproxima $f$ por un modelo de Taylor de orden dos y las restricciones por su parte lineal, y resuelve un problema de Lagrange pequeño. Los métodos cuasi-Newton como BFGS (por Broyden, Fletcher, Goldfarb y Shanno) construyen una aproximación de la hessiana con los gradientes de los pasos anteriores. En aprendizaje automático, la [regularización](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html) de una regresión es un problema con restricción escrito con su multiplicador: penalizar $\lambda\|\boldsymbol\beta\|^2$ equivale a limitar el tamaño de los coeficientes. Y en las redes neuronales grandes, los puntos críticos que encuentra el descenso por gradiente son casi siempre sillas o mínimos, porque la hessiana tiene millones de autovalores y es raro que todos tengan el mismo signo.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Escribe el polinomio de Taylor de orden dos de $f(x,y)=e^x\cos y$ en el origen y úsalo para estimar $f(0{,}1;\,0{,}2)$.

**Pista.** $f_x=e^x\cos y$, $f_y=-e^x\sin y$; en el origen las segundas son $f_{xx}=1$, $f_{xy}=0$, $f_{yy}=-1$.

**Solución.** $T_2=1+x+\tfrac12(x^2-y^2)$. En $(0{,}1;\,0{,}2)$: $1+0{,}1+\tfrac12(0{,}01-0{,}04)=1{,}085$. El valor real es $e^{0{,}1}\cos0{,}2\approx1{,}0832$.

**Ejercicio 5.2** ★☆☆. Encuentra y clasifica los puntos críticos de $f(x,y)=x^2+xy+y^2-3x$.

**Pista.** El gradiente es lineal; la hessiana es constante.

**Solución.** $2x+y=3$ y $x+2y=0$ dan $(2,-1)$. $Hf=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, $D=3>0$ y $f_{xx}=2>0$: mínimo local (y absoluto, porque $f$ es una cuadrática con hessiana definida positiva), con $f(2,-1)=-3$.

**Ejercicio 5.3** ★☆☆. Clasifica los puntos críticos de $f(x,y)=x^3-3x+y^2$.

**Pista.** $f_x=3x^2-3$, $f_y=2y$.

**Solución.** Puntos $(\pm1,0)$. $Hf=\operatorname{diag}(6x,2)$. En $(1,0)$: $D=12>0$, $f_{xx}=6>0$, mínimo local con $f=-2$. En $(-1,0)$: $D=-12<0$, silla.

**Ejercicio 5.4** ★★☆. Encuentra el máximo y el mínimo absolutos de $f(x,y)=x^2+y^2-2x$ en el triángulo cerrado de vértices $(0,0)$, $(2,0)$ y $(0,2)$.

**Pista.** El único punto crítico es $(1,0)$, que está en el borde. Estudia los tres lados por separado.

**Solución.** En el lado $y=0$: $x^2-2x$ en $[0,2]$, mínimo $-1$ en $x=1$, valores $0$ en los extremos. En $x=0$: $y^2$, entre $0$ y $4$. En $x+y=2$: $x^2+(2-x)^2-2x=2x^2-6x+4$, mínimo en $x=3/2$ con valor $-1/2$, y $4$ en $(0,2)$. El máximo absoluto es $4$ en $(0,2)$ y el mínimo absoluto, $-1$ en $(1,0)$.

**Ejercicio 5.5** ★★☆. Con multiplicadores de Lagrange, encuentra el rectángulo de mayor área con lados paralelos a los ejes inscrito en la elipse $\frac{x^2}{4}+y^2=1$.

**Pista.** Si $(x,y)$ es el vértice del primer cuadrante, el área es $4xy$.

**Solución.** $\nabla(4xy)=(4y,4x)=\lambda(x/2,\,2y)$. Multiplicando la primera por $x$ y la segunda por $y$: $4xy=\lambda x^2/2=2\lambda y^2$, así que $x^2=4y^2$. Con la restricción, $2y^2=1$: $y=1/\sqrt2$, $x=\sqrt2$, área $4$.

**Ejercicio 5.6** ★★☆. Encuentra el punto del plano $x+2y+2z=9$ más cercano al origen, minimizando el cuadrado de la distancia con un multiplicador.

**Pista.** $\nabla(x^2+y^2+z^2)=(2x,2y,2z)$ es paralelo a $(1,2,2)$.

**Solución.** $(x,y,z)=t(1,2,2)$ con $t+4t+4t=9$: $t=1$. El punto es $(1,2,2)$, a distancia $3$, que coincide con la fórmula de la distancia de un punto a un plano de [Geometría](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html).

**Ejercicio 5.7** ★★☆. ¿Qué dice el criterio del hessiano sobre $f(x,y)=x^2+y^4$ y $g(x,y)=x^2-y^4$ en el origen? Decide qué tiene cada una.

**Pista.** Las dos tienen hessiana $\operatorname{diag}(2,0)$.

**Solución.** En las dos, $D=0$: el criterio no decide. $f\ge0=f(0,0)$, mínimo. $g(0,y)=-y^4<0$ y $g(x,0)=x^2>0$: silla. Una hessiana semidefinida no basta para concluir.

**Ejercicio 5.8** ★★★. Demuestra que, para $\mathbf a$ crítico y $Hf(\mathbf a)$ semidefinida positiva pero no definida, puede haber mínimo o silla, dando un ejemplo de cada uno distinto de los del capítulo.

**Pista.** Juega con $x^2$ más un término de orden alto en $y$.

**Solución.** $x^2+y^6$ (mínimo) y $x^2+y^3$ (silla: en el eje $y$ vale $y^3$, que cambia de signo). Las dos tienen $Hf(\mathbf0)=\operatorname{diag}(2,0)$.

**Ejercicio 5.9** ★★★. Encuentra el máximo de $f(x,y,z)=xyz$ sobre la esfera $x^2+y^2+z^2=3$ y deduce la desigualdad entre la media geométrica y la cuadrática: $\sqrt[3]{|xyz|}\le\sqrt{(x^2+y^2+z^2)/3}$.

**Pista.** $yz=2\lambda x$, $xz=2\lambda y$, $xy=2\lambda z$: multiplica cada una por la variable que falta.

**Solución.** $xyz=2\lambda x^2=2\lambda y^2=2\lambda z^2$. Si $\lambda\ne0$, $x^2=y^2=z^2=1$ y $xyz\le1$, con máximo $1$ en $(1,1,1)$ y los puntos con dos signos menos. Si $\lambda=0$, $xyz=0$. Así $|xyz|\le1$ en la esfera de radio $\sqrt3$. Para un $\mathbf x\ne\mathbf0$ cualquiera, escala a esa esfera: con $s^2=3/\|\mathbf x\|^2$, $|xyz|s^3\le1$, es decir $|xyz|\le\bigl(\|\mathbf x\|^2/3\bigr)^{3/2}$.

## Con la IA

### Prompt para la IA: Clasifica conmigo

```
Dame cinco funciones de dos variables con varios puntos críticos, de menos a más difíciles, y al menos una donde la hessiana no decida. Para cada una espera mi lista de puntos críticos y mi clasificación; si me equivoco, dime en qué paso (gradiente, sistema, hessiana o criterio) y deja que lo corrija.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración del criterio del hessiano para un mínimo local. Revisa si uso bien la compacidad de la esfera unidad y la estimación del resto de Taylor, y señala cualquier paso que no esté justificado.
```

## La idea clave

La fórmula de Taylor de orden dos copia una función cerca de un punto con su valor, su gradiente y su hessiana, la matriz de segundas derivadas. En un punto crítico el gradiente se anula y la hessiana manda: si todos sus autovalores son positivos hay un mínimo, si todos son negativos un máximo, y si hay de los dos signos, una silla, como el Paso de la sierra. Los máximos y mínimos absolutos de una función continua en un compacto existen y se buscan entre los puntos críticos interiores y los candidatos del borde. Con una restricción $g=0$, el óptimo está donde la curva de nivel de $f$ roza la restricción. En un óptimo con restricción, el gradiente de la función es combinación de los gradientes de las restricciones.

## Pruébate

### Pruébate

- **¿Qué tres datos de $f$ en $\mathbf a$ usa el polinomio de Taylor de orden dos?**
  Respuesta: El valor $f(\mathbf a)$, el gradiente $\nabla f(\mathbf a)$ y la hessiana $Hf(\mathbf a)$.
- **¿Por qué la hessiana de una función $C^2$ es simétrica?**
  Respuesta: Por el teorema de Schwarz: $f_{xy}=f_{yx}$.
- **¿Qué es el Paso de la sierra y cómo lo confirma la hessiana?**
  Respuesta: Un punto de silla: $Hh(0,0)=\operatorname{diag}(4,-2)$ tiene autovalores de signos opuestos ($D=-8<0$).
- **Si $D=0$ en un punto crítico, ¿qué se concluye?**
  Respuesta: Nada con el criterio: puede haber máximo, mínimo o silla, como muestran $x^4+y^4$, $-x^4-y^4$ y $x^4-y^4$.
- **¿Dónde puede estar el máximo absoluto de una función continua en un compacto?**
  Respuesta: En un punto crítico interior, en un punto interior donde no es diferenciable, o en la frontera.
- **¿Cuánto vale $\lambda$ en el punto más bajo del sendero y qué significa?**
  Respuesta: $\lambda=-1$: si el sendero tuviera radio $\sqrt c$, la altura mínima $3-c$ cambiaría a razón $-1$ por unidad de $c$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el criterio de Sylvester de los menores principales y cómo decide si una matriz simétrica de $3\times3$ es definida positiva sin calcular autovalores?
   Pista: busca «Sylvester's criterion leading principal minors».
2. ¿Qué es la hessiana orlada (*bordered Hessian*) y cómo clasifica los puntos que da el método de Lagrange?
   Pista: busca «bordered Hessian second order conditions constrained optimization».
3. ¿Por qué en las redes neuronales con muchos parámetros los puntos de silla son mucho más frecuentes que los mínimos locales malos?
   Pista: busca «saddle point problem high-dimensional non-convex optimization».
4. ¿Qué es la teoría de Morse y qué relación hay entre los puntos críticos de una función y la forma de la superficie donde vive?
   Pista: busca «Morse theory critical points topology».
5. ¿Cómo aproxima la hessiana el método BFGS sin calcular segundas derivadas?
   Pista: busca «BFGS quasi-Newton update».

## Para saber más

### Para saber más

- [Relative Minimums and Maximums (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/RelativeExtrema.aspx) · el criterio del discriminante con muchos ejemplos resueltos, en inglés
- [Absolute Minimums and Maximums (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/AbsoluteExtrema.aspx) · el método de los candidatos en regiones cerradas, en inglés
- [Lagrange Multipliers (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/LagrangeMultipliers.aspx) · el método con una y dos restricciones, en inglés
- [scipy.optimize.minimize](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize.html) · los métodos BFGS, Newton y SLSQP con restricciones, en inglés
- [MIT 18.02SC Multivariable Calculus](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) · el curso completo del MIT, con la unidad de máximos, mínimos y Lagrange, en inglés

---

# Los teoremas de la función implícita y de la función inversa

*En el mapa de la sierra de los Dos Cerros, la curva de nivel 3 es un ocho que se cruza a sí mismo en el Paso. Casi en todas partes, un trocito de esa curva es la gráfica de una función: se puede despejar y en términos de x, o x en términos de y. Pero en el cruce no se puede despejar nada. ¿Cómo se sabe, sin dibujar, dónde una ecuación define una función y dónde no? La respuesta es el teorema de la función implícita, hermano del teorema de la función inversa: si la derivada es invertible en un punto, la función también lo es cerca de él. Este capítulo los enuncia, los demuestra con el teorema del punto fijo de las contracciones y los usa para describir superficies como la esfera, con una ecuación o con dos parámetros.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta ahora las funciones venían dadas por una fórmula: $z=h(x,y)$. Muchas veces lo que se tiene es una **ecuación** que liga las variables: la curva de nivel $h(x,y)=3$ en el mapa, la superficie $x^2+y^2+z^2=1$, el equilibrio de un circuito o de un mercado. Este capítulo responde dos preguntas parecidas. ¿Cuándo una ecuación $F(x,y)=0$ permite despejar $y$ como función de $x$? ¿Cuándo un cambio de variables $(u,v)\mapsto(x,y)$ se puede deshacer? En los dos casos la respuesta la da la derivada del [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html): si es invertible en un punto, todo funciona cerca de ese punto.

## x² + y² = 1: una ecuación que define funciones a trozos

> **Imagínalo así.** Imagina un tren de juguete que recorre una vía circular, visto desde arriba. Si miras solo un tramo corto de la vía, casi siempre es la gráfica de una función: a cada posición este-oeste le corresponde una sola posición norte-sur del tramo. Pero en los extremos este y oeste del círculo la vía da la vuelta: por más corto que sea el tramo, cada posición este-oeste cerca del extremo tiene dos posiciones norte-sur, y más allá del extremo no tiene ninguna.

La circunferencia unidad $x^2+y^2=1$ (el sendero del mirador de la sierra) no es la gráfica de ninguna función $y=y(x)$: a $x=0$ le corresponden $y=1$ e $y=-1$. Pero cerca de cada uno de sus puntos, salvo dos, sí lo es:

- Cerca de un punto con $y>0$, la circunferencia es la gráfica de $y=\sqrt{1-x^2}$, la rama de arriba.
- Cerca de un punto con $y<0$, es la gráfica de $y=-\sqrt{1-x^2}$, la rama de abajo.
- Cerca de $(1,0)$ y de $(-1,0)$ no es la gráfica de ninguna función de $x$: en cualquier rectángulo alrededor de $(1,0)$, cada $x$ un poco menor que $1$ tiene dos puntos de la curva y cada $x$ mayor que $1$ no tiene ninguno. Ahí sí se puede despejar al revés: $x=\pm\sqrt{1-y^2}$.

La ecuación define, además, muchísimas funciones si no se pide continuidad: para cada $x\in[-1,1]$ se puede elegir el signo de la raíz a capricho, y cada elección da una función que cumple $x^2+y(x)^2=1$. Las únicas continuas en todo $[-1,1]$ son las dos ramas. La pregunta útil es local: ¿hay un rectángulo alrededor del punto donde la curva es la gráfica de **una sola** función, y además diferenciable?

*Diagrama: **La circunferencia se despeja por trozos.** Alrededor de un punto de la rama de arriba, un rectángulo verde contiene un solo arco: ahí la curva es $y=\sqrt{1-x^2}$. Lo mismo abajo con $y=-\sqrt{1-x^2}$. Alrededor de $(1,0)$ el rectángulo rojo contiene dos arcos que se juntan: para $x<1$ hay dos valores de $y$ y para $x>1$ ninguno. Ahí la tangente es vertical, y lo que se despeja es $x=\sqrt{1-y^2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-1))

> **Laboratorio interactivo: Mueve un punto sobre una curva F(x, y) = 0 y mira dónde se puede despejar y en función de x y dónde no**
>
> Elige la curva (la circunferencia del sendero, el ocho de la sierra $h=3$ o una cúbica) y mueve el punto con el deslizador. El rectángulo verde encierra el trozo de la curva que es gráfica de una función de $x$; si $F_y=0$ en el punto, el rectángulo se vuelve rojo y la lectura dice si al menos se puede despejar $x$ en función de $y$. Las flechas son $\nabla F$ y la tangente, y la lectura da $F_x$, $F_y$ y la pendiente $-F_x/F_y$.
>
> Mueve el punto por la curva. Mira cómo el rectángulo verde se achica al acercarse a un punto de tangente vertical y se vuelve rojo justo ahí, o en un cruce.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-1

## Derivación implícita

Supón que, cerca de un punto, la ecuación $F(x,y)=0$ define una función diferenciable $y=\varphi(x)$, es decir, $F(x,\varphi(x))=0$ para todo $x$ cerca de $a$. Derivar esa identidad con la regla de la cadena del [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) da

$$
F_x\bigl(x,\varphi(x)\bigr)+F_y\bigl(x,\varphi(x)\bigr)\,\varphi'(x)=0,\qquad\text{así que}\qquad \varphi'(x)=-\frac{F_x}{F_y}\quad\text{donde }F_y\ne0 .\tag{6.1}
$$

Es la **derivación implícita** (*implicit differentiation*) del [capítulo 4 de Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html), ahora con su justificación: es la regla de la cadena aplicada a $F(x,\varphi(x))=0$. La fórmula se lee también en el mapa: la recta tangente a la curva de nivel es perpendicular a $\nabla F=(F_x,F_y)$, y su pendiente es $-F_x/F_y$.

**Ejemplo 6.1** (la curva de nivel que pasa por (1/2, 1/2)). En el punto $(1/2,1/2)$ la sierra tiene altura $51/16$ y gradiente $\nabla h=(3/2,-1)$. La curva de nivel $h(x,y)=51/16$ pasa por ahí, y como $h_y=-1\ne0$, cerca del punto es una gráfica $y=\varphi(x)$ con

$$
\varphi'(1/2)=-\frac{h_x}{h_y}=-\frac{3/2}{-1}=\frac32 .
$$

La caminante que sigue esa curva de nivel, sin subir ni bajar, avanza $1{,}5$ km hacia el norte por cada kilómetro hacia el este. Su dirección $(1,\,3/2)$ es perpendicular al gradiente: $(1,3/2)\cdot(3/2,-1)=0$.

*Diagrama: **La tangente a la curva de nivel, sin despejar.** Un tramo del mapa de la sierra alrededor de $(1/2,1/2)$. La curva de nivel $51/16$ pasa por el punto naranja; la flecha azul es $\nabla h=(3/2,-1)$ y la recta punteada, la tangente de pendiente $3/2$, perpendicular a la flecha. El triángulo marca el avance: $1$ al este, $1{,}5$ al norte.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-2))

Con tres variables, si $F(x,y,z)=0$ define $z=\varphi(x,y)$, derivar respecto de $x$ con $y$ fija y respecto de $y$ con $x$ fija da

$$
\frac{\partial z}{\partial x}=-\frac{F_x}{F_z},\qquad \frac{\partial z}{\partial y}=-\frac{F_y}{F_z}\qquad\text{donde }F_z\ne0 .
$$

En la esfera $x^2+y^2+z^2=1$, cerca de un punto con $z\ne0$: $z_x=-x/z$ y $z_y=-y/z$.

**Ejemplo 6.2** (el folio de Descartes). La curva $x^3+y^3=3xy$ se llama **folio de Descartes** (*folium of Descartes*): Descartes la propuso en 1638 como desafío a Fermat. Con $F=x^3+y^3-3xy$, $F_x=3x^2-3y$ y $F_y=3y^2-3x$, así que

$$
y'=\frac{y-x^2}{y^2-x}\quad\text{donde }y^2\ne x .
$$

En $(3/2,3/2)$, que está en la curva ($27/8+27/8=27/4=3\cdot9/4$), la pendiente es $\frac{3/2-9/4}{9/4-3/2}=-1$. La fórmula falla donde $F_y=0$, es decir, donde $x=y^2$. Junto con $F=0$ eso da $y^6+y^3=3y^3$, o sea $y=0$ o $y^3=2$: el origen y el punto $(2^{2/3},2^{1/3})\approx(1{,}587;\,1{,}260)$.

*Diagrama: **Los puntos especiales del folio.** La curva $x^3+y^3=3xy$, con su lazo en el primer cuadrante y sus dos ramas que se acercan a la asíntota $x+y=-1$, punteada. Rojo: el origen, donde la curva se cruza consigo misma con tangentes horizontal y vertical, y $F_x=F_y=0$. Morado: $(2^{2/3},2^{1/3})$, con tangente vertical ($F_y=0$). Verde: $(2^{1/3},2^{2/3})$, con tangente horizontal ($F_x=0$). Naranja: $(3/2,3/2)$, con pendiente $-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-3))

### Práctica (en la terminal): El folio de Descartes con SymPy y matplotlib

Vas a derivar implícitamente con `sympy.idiff`, a encontrar los puntos de la curva donde $F_y=0$ y a dibujar el folio con `matplotlib.contour`. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `folio.py`:

```
"""El folio de Descartes x^3 + y^3 = 3xy: derivación implícita con SymPy y dibujo con contour.

Uso: python folio.py
"""
import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

x, y = sp.symbols("x y", real=True)
F = x**3 + y**3 - 3*x*y

dydx = sp.idiff(F, y, x)
print("dy/dx =", sp.factor(dydx))
print("en (3/2, 3/2):", dydx.subs({x: sp.Rational(3, 2), y: sp.Rational(3, 2)}))

# Puntos de la curva donde dF/dy = 0: ahí el teorema de la función implícita no garantiza y = y(x)
Fy = sp.diff(F, y)
for p in sp.solve([F, Fy], [x, y], dict=True):
    if p[x].is_real and p[y].is_real:
        print(f"F = 0 y F_y = 0 en ({p[x]}, {p[y]}) ≈ ({float(p[x]):.4f}, {float(p[y]):.4f}),"
              f" F_x = {sp.diff(F, x).subs(p)}")

X, Y = np.meshgrid(np.linspace(-2.5, 2.5, 600), np.linspace(-2.5, 2.5, 600))
Z = X**3 + Y**3 - 3*X*Y
fig, ax = plt.subplots(figsize=(6, 6))
ax.contour(X, Y, Z, levels=[0], colors="tab:blue")
ax.plot([0, 2**(2/3)], [0, 2**(1/3)], "o", color="tab:red", label="F = 0 y F_y = 0")
ax.plot([2**(1/3)], [2**(2/3)], "s", color="tab:green", label="tangente horizontal")
ax.set_aspect("equal")
ax.grid(alpha=0.3)
ax.legend()
ax.set_title("x³ + y³ = 3xy")
plt.savefig("folio.png", dpi=120)
plt.show()
```

2. Córrelo:

```
python folio.py
```

En esta máquina, la salida de texto fue:

```
dy/dx = (x**2 - y)/(x - y**2)
en (3/2, 3/2): -1
F = 0 y F_y = 0 en (0, 0) ≈ (0.0000, 0.0000), F_x = 0
F = 0 y F_y = 0 en (2**(2/3), 2**(1/3)) ≈ (1.5874, 1.2599), F_x = 3*2**(1/3)
```

y se abrió la ventana con la curva (guardada también como `folio.png`).

**Qué observar:** SymPy escribe la misma pendiente con los signos cambiados arriba y abajo. Los dos puntos donde $F_y=0$ son de tipos distintos. En $(2^{2/3},2^{1/3})$, $F_x\ne0$: la curva tiene tangente vertical, no es gráfica de una función de $x$ cerca de ahí, pero sí de una de $y$. En el origen, $F_x=F_y=0$: es el punto donde la curva se cruza consigo misma, y no se puede despejar ni $y$ ni $x$. El cuadrado verde es el punto simétrico, $(2^{1/3},2^{2/3})$, donde $F_x=0$ y la tangente es horizontal.

## El teorema de la función implícita

La derivación implícita **supone** que $y=\varphi(x)$ existe. El teorema dice cuándo existe, y su condición es la misma que pide la fórmula [(6.1)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-implicita): que $F_y$ no se anule.

La idea, en dos variables: si $F_y(a,b)>0$, cerca de $(a,b)$ la función $F$ crece al subir por cada recta vertical. Como $F(a,b)=0$, en el segmento vertical por $a$ la función pasa de negativa (abajo) a positiva (arriba); por continuidad pasa lo mismo en los segmentos verticales cercanos, y en cada uno hay exactamente un cero. Ese cero, como función de $x$, es $\varphi$.

*Diagrama: **El rectángulo del teorema de la función implícita.** Alrededor de $(a,b)$ hay un rectángulo $A\times B$ donde $F_y>0$. En el borde de abajo $F<0$ (rojo) y en el de arriba $F>0$ (azul). Cada segmento vertical del rectángulo cruza la curva $F=0$ una sola vez, y el punto de cruce es $(x,\varphi(x))$. Fuera del rectángulo la curva puede hacer cualquier cosa.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-4))

**Teorema 6.3** (función implícita). Sea $F:U\to\mathbb R^m$ de clase $C^1$ en un abierto $U\subseteq\mathbb R^n\times\mathbb R^m$, con puntos $(\mathbf x,\mathbf y)$, y sea $(\mathbf a,\mathbf b)\in U$ con $F(\mathbf a,\mathbf b)=\mathbf0$. Si la matriz $m\times m$ de derivadas respecto de las $\mathbf y$, $D_{\mathbf y}F(\mathbf a,\mathbf b)=\bigl(\partial F_i/\partial y_j\bigr)$, es invertible, existen abiertos $A\ni\mathbf a$ y $B\ni\mathbf b$ y una única función $\varphi:A\to B$ de clase $C^1$ tales que

$$
\{(\mathbf x,\mathbf y)\in A\times B:\ F(\mathbf x,\mathbf y)=\mathbf0\}=\{(\mathbf x,\varphi(\mathbf x)):\ \mathbf x\in A\},
$$

y además $D\varphi(\mathbf x)=-\bigl(D_{\mathbf y}F\bigr)^{-1}D_{\mathbf x}F$, evaluadas en $(\mathbf x,\varphi(\mathbf x))$.

Con $n=m=1$ la hipótesis es $F_y(a,b)\ne0$ y la fórmula es [(6.1)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-implicita). Con $n=2$ y $m=1$ es la de $z_x$ y $z_y$. Con $m$ ecuaciones y $m$ incógnitas $\mathbf y$, el teorema dice que el sistema se puede resolver para $\mathbf y$ cerca de una solución conocida, siempre que su versión lineal se pueda resolver. La demostración llega en la sección de las contracciones, deducida del teorema de la función inversa. En Italia se lo llama teorema de Dini, por Ulisse Dini, que lo extendió a cualquier número de variables.

**Ejemplo 6.4** (el ocho de la sierra). La curva de nivel $3$ de la sierra es $(x^2-1)^2+y^2=1$, un **ocho**. Con $F=h-3$: $F_x=-4x(x^2-1)$ y $F_y=-2y$.

- En los puntos del ocho con $y\ne0$, $F_y\ne0$: la curva es localmente $y=\varphi(x)$.
- En $(\pm\sqrt2,0)$, los extremos este y oeste del ocho, $F_y=0$ pero $F_x=\mp4\sqrt2\ne0$: no se despeja $y$, sí $x$. La tangente es vertical.
- En $(\pm1,\pm1)$, $F_x=0$ y $F_y=\mp2\ne0$: la tangente es horizontal; se despeja $y$ pero no $x$.
- En el Paso $(0,0)$, $F_x=F_y=0$ porque $\nabla h=\mathbf0$: el teorema no aplica, y en efecto la curva se cruza consigo misma; ningún rectángulo alrededor del Paso contiene un solo arco.

*Diagrama: **El ocho de nivel 3 y sus puntos especiales.** La curva $h=3$ sobre el mapa de la sierra, con los dos cerros dentro de los lazos. Verde: puntos donde se despeja $y$ en función de $x$. Rojo, en $(\pm\sqrt2,0)$: tangente vertical, se despeja solo $x$. Morado, en $(\pm1,\pm1)$: tangente horizontal, se despeja solo $y$. Negro, en el Paso: $\nabla h=\mathbf0$, la curva se cruza y no se despeja nada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-5))

La condición del teorema es suficiente, no necesaria. La curva $y^3=x$ tiene $F_y=3y^2=0$ en el origen y aun así es la gráfica de $y=\sqrt[3]{x}$; lo que falla ahí es la diferenciabilidad de $\varphi$, que tiene tangente vertical.

> **Laboratorio interactivo: El folium de Descartes x³ + y³ = 3xy: mira el punto donde la curva se cruza consigo misma y el teorema de la función implícita no aplica**
>
> Recorre el folio con el deslizador del parámetro $t$ (la curva es $x=3t/(1+t^3)$, $y=3t^2/(1+t^3)$) y usa el zoom para acercarte al origen. La lectura da $F_x$, $F_y$, la pendiente y qué se puede despejar en ese punto. Los puntos especiales están marcados: la tangente vertical en $(2^{2/3},2^{1/3})$, la horizontal en $(2^{1/3},2^{2/3})$ y el cruce en el origen, por donde la curva pasa dos veces, una con $t$ cerca de $0$ y otra con $|t|$ muy grande, con dos tangentes distintas.
>
> Mueve t: para t entre 0 e infinito la curva recorre el lazo, de vuelta al origen; para t negativo recorre las ramas que se van al infinito (t = −1 es la asíntota). Con el zoom, mira las dos ramas que se cruzan en el origen.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-3

## El teorema de la función inversa y el determinante jacobiano

Un **cambio de variables** (*change of variables*) es una función $\mathbf f:\mathbb R^n\to\mathbb R^n$ que asigna a cada punto $(u,v)$ nuevas coordenadas $(x,y)$, como las polares $(r,\theta)\mapsto(r\cos\theta,r\sin\theta)$. Para que sirva hay que poder deshacerlo: recuperar $(u,v)$ a partir de $(x,y)$. En una variable, si $f'(a)\ne0$ la función es estrictamente monótona cerca de $a$ y tiene inversa derivable, con $(f^{-1})'=1/f'$ (el teorema de la derivada de la inversa del [capítulo 4 de Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html)). En varias variables, el papel de «$f'(a)\ne0$» lo hace que la matriz jacobiana sea invertible, es decir, que su determinante no se anule.

**Definición 6.5** (determinante jacobiano). Si $\mathbf f=(f_1,\dots,f_n):U\subseteq\mathbb R^n\to\mathbb R^n$ es diferenciable en $\mathbf a$, su **determinante jacobiano** (*Jacobian determinant*) es $\det D\mathbf f(\mathbf a)$. En dos variables, con $(x,y)=\mathbf f(u,v)$,

$$
\frac{\partial(x,y)}{\partial(u,v)}=\det\begin{pmatrix}x_u&x_v\\ y_u&y_v\end{pmatrix}=x_uy_v-x_vy_u .
$$

Por el [capítulo de determinantes de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html), el valor absoluto del determinante es el factor por el que la transformación lineal $D\mathbf f(\mathbf a)$ multiplica las áreas, y su signo dice si conserva la orientación. Ese papel del jacobiano como factor de área es el tema del [cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html). Aquí interesa otra cosa: si el determinante es cero, la aproximación lineal aplasta el plano sobre una recta o un punto, y no se puede deshacer.

**Teorema 6.6** (función inversa). Sea $\mathbf f:U\to\mathbb R^n$ de clase $C^1$ en un abierto $U\subseteq\mathbb R^n$ y $\mathbf a\in U$ con $D\mathbf f(\mathbf a)$ invertible ($\det D\mathbf f(\mathbf a)\ne0$). Existen abiertos $V\ni\mathbf a$ y $W\ni\mathbf f(\mathbf a)$ tales que $\mathbf f:V\to W$ es biyectiva, su inversa $\mathbf g=\mathbf f^{-1}:W\to V$ es de clase $C^1$, y

$$
D\mathbf g\bigl(\mathbf f(\mathbf x)\bigr)=\bigl(D\mathbf f(\mathbf x)\bigr)^{-1}\qquad\text{para }\mathbf x\in V .\tag{6.2}
$$

La fórmula [(6.2)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-inversa) sale de derivar $\mathbf g(\mathbf f(\mathbf x))=\mathbf x$ con la regla de la cadena: $D\mathbf g\cdot D\mathbf f=I$. Lo difícil es probar que $\mathbf g$ existe.

**Ejemplo 6.7** (las coordenadas polares). Con $\mathbf f(r,\theta)=(r\cos\theta,\,r\sin\theta)$,

$$
D\mathbf f=\begin{pmatrix}\cos\theta&-r\sin\theta\\ \sin\theta&r\cos\theta\end{pmatrix},\qquad \frac{\partial(x,y)}{\partial(r,\theta)}=r .
$$

Para $r>0$ el teorema da una inversa local: cerca de $(x,y)=(1,1)$, por ejemplo, $r=\sqrt{x^2+y^2}$ y $\theta=\arctan(y/x)$. Pero $\mathbf f$ no es inyectiva en el semiplano $r>0$, porque $\theta$ y $\theta+2\pi$ dan el mismo punto: el teorema es **local**, no global. En $r=0$ el jacobiano se anula y todo el segmento $\{0\}\times[0,2\pi]$ va a parar al origen.

*Diagrama: **Las polares llevan un rectángulo a un sector.** A la izquierda, una cuadrícula en el plano $(r,\theta)$ con $0\le r\le2$ y $0\le\theta\le\pi/2$. A la derecha, su imagen: un cuarto de disco con celdas que se ensanchan al alejarse del origen, porque el jacobiano $r$ crece. La columna $r=0$, en rojo, se aplasta en un solo punto: ahí el jacobiano es cero y no hay inversa.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-6))

**Ejemplo 6.8** (elevar al cuadrado en el plano). La función $\mathbf f(x,y)=(x^2-y^2,\,2xy)$, que en números complejos es $z\mapsto z^2$, tiene determinante jacobiano $\det\begin{pmatrix}2x&-2y\\2y&2x\end{pmatrix}=4(x^2+y^2)$, que solo se anula en el origen. Fuera del origen tiene inversa local; globalmente es dos a uno, porque $\mathbf f(-x,-y)=\mathbf f(x,y)$: dobla los ángulos y da dos vueltas al plano por cada vuelta del dominio.

*Diagrama: **El cuadrado complejo dobla los ángulos.** A la izquierda, un sector de ángulo $\pi/2$ en el primer cuadrante con su cuadrícula polar. A la derecha, su imagen por $\mathbf f(x,y)=(x^2-y^2,2xy)$: el semiplano superior, con el ángulo duplicado. El sector opuesto, en el tercer cuadrante, va a parar al mismo semiplano: cada punto de la imagen tiene dos preimágenes, y solo en el origen el jacobiano $4(x^2+y^2)$ es cero.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-7))

> **Laboratorio interactivo: Una transformación del plano deforma una cuadrícula: mira dónde el jacobiano se anula y la cuadrícula se pliega**
>
> Elige la transformación: polares, cuadrado complejo, un pliegue $(x,\,y^3-3y)$ o una deformación suave. A la izquierda, la cuadrícula del dominio con la curva donde el determinante jacobiano es cero; a la derecha, su imagen. Las celdas que conservan la orientación se pintan en azul y las que la invierten, en rojo; donde se tocan, la imagen se pliega. Arrastra el punto naranja: la lectura da la matriz jacobiana, su determinante y si hay inversa local.
>
> Arrastra el punto naranja en el dominio (izquierda). La línea negra es donde el determinante jacobiano vale cero: ahí las celdas se aplastan y la imagen se dobla sobre sí misma.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-2

## La demostración con el teorema del punto fijo de contracciones

Resolver $\mathbf f(\mathbf x)=\mathbf y$ es encontrar un punto fijo. Si $A=D\mathbf f(\mathbf a)$, la ecuación equivale a

$$
\mathbf x=T_{\mathbf y}(\mathbf x),\qquad T_{\mathbf y}(\mathbf x)=\mathbf x+A^{-1}\bigl(\mathbf y-\mathbf f(\mathbf x)\bigr),
$$

porque $A^{-1}$ es invertible. La idea es corregir $\mathbf x$ con la aproximación lineal: si $\mathbf f(\mathbf x)$ no llegó a $\mathbf y$, se avanza lo que haría falta si $\mathbf f$ fuera lineal. Cerca de $\mathbf a$, $T_{\mathbf y}$ acerca los puntos entre sí, y una función que acerca los puntos tiene un único punto fijo.

> **Imagínalo así.** Pon un mapa de tu ciudad en el suelo de tu ciudad. Hay exactamente un punto del mapa que queda encima del lugar que representa. Si pones un mapa más chico del mapa dentro del mapa, y así sucesivamente, las copias se encogen hacia ese único punto.

**Definición 6.9** (contracción). Sea $K\subseteq\mathbb R^n$. Una función $T:K\to K$ es una **contracción** (*contraction*) si existe $q<1$ con $\|T(\mathbf x)-T(\mathbf x')\|\le q\,\|\mathbf x-\mathbf x'\|$ para todos $\mathbf x,\mathbf x'\in K$.

**Lema 6.10** (punto fijo de las contracciones). Si $K\subseteq\mathbb R^n$ es cerrado y no vacío y $T:K\to K$ es una contracción de constante $q$, entonces $T$ tiene un único punto fijo $\mathbf x^*$, y para cualquier $\mathbf x_0\in K$ la sucesión $\mathbf x_{k+1}=T(\mathbf x_k)$ converge a $\mathbf x^*$ con

$$
\|\mathbf x_k-\mathbf x^*\|\le\frac{q^k}{1-q}\,\|\mathbf x_1-\mathbf x_0\| .\tag{6.3}
$$

**Demostración · [Lema 6.10](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-banach).** Por inducción, $\|\mathbf x_{j+1}-\mathbf x_j\|\le q^j\|\mathbf x_1-\mathbf x_0\|$. Para $k<l$, por la desigualdad triangular y la serie geométrica,

$$
\|\mathbf x_l-\mathbf x_k\|\le\sum_{j=k}^{l-1}q^j\,\|\mathbf x_1-\mathbf x_0\|\le\frac{q^k}{1-q}\,\|\mathbf x_1-\mathbf x_0\| ,
$$

que tiende a $0$: la sucesión es de Cauchy. Como $\mathbb R^n$ es completo, converge a algún $\mathbf x^*$, que está en $K$ porque $K$ es cerrado. $T$ es continua (es lipschitziana), así que $T(\mathbf x^*)=\lim T(\mathbf x_k)=\lim\mathbf x_{k+1}=\mathbf x^*$. Si hubiera otro punto fijo $\mathbf z$, $\|\mathbf x^*-\mathbf z\|=\|T\mathbf x^*-T\mathbf z\|\le q\|\mathbf x^*-\mathbf z\|$ obligaría a $\|\mathbf x^*-\mathbf z\|=0$. La cota [(6.3)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-error) sale de hacer $l\to\infty$. $\blacksquare$

∎

Stefan Banach lo publicó en 1922, en el artículo que recogía su tesis doctoral, en el marco más general de los espacios métricos completos. El ejemplo clásico es $T(x)=\cos x$ en $[0,1]$: apretar la tecla «cos» de una calculadora una y otra vez lleva siempre a $0{,}739085\ldots$, la solución de $\cos x=x$.

*Diagrama: **Una contracción encoge todo hacia su punto fijo.** A la izquierda, la escalera de $x_{k+1}=\cos x_k$ entre la gráfica del coseno y la diagonal, desde $x_0=0$, que se enrosca hacia $0{,}739$. A la derecha, la versión en el plano: un disco, su imagen (un disco más chico dentro de él), la imagen de la imagen, y así hacia el punto fijo; la distancia entre iterados consecutivos se multiplica por $q<1$ en cada paso.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-8))

Para la demostración hace falta medir matrices. Para $M=(m_{ij})$ se usa $\|M\|=\bigl(\sum_{i,j}m_{ij}^2\bigr)^{1/2}$, que por la desigualdad de Cauchy-Schwarz cumple $\|M\mathbf u\|\le\|M\|\,\|\mathbf u\|$. Y hace falta la **desigualdad del valor medio**: si $\mathbf T$ es $C^1$ en una bola convexa $K$ y $\|D\mathbf T\|\le q$ en $K$, entonces $\|\mathbf T(\mathbf x)-\mathbf T(\mathbf x')\|\le q\|\mathbf x-\mathbf x'\|$. Se prueba aplicando el valor medio del [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) a $\phi(t)=\mathbf w\cdot\mathbf T(\mathbf x'+t(\mathbf x-\mathbf x'))$, con $\mathbf w$ el vector unitario en la dirección de $\mathbf T(\mathbf x)-\mathbf T(\mathbf x')$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-inversa).** Sea $A=D\mathbf f(\mathbf a)$ y $\mu=\|A^{-1}\|$. Como $D\mathbf f$ es continua y el determinante también, hay $r>0$ tal que en la bola cerrada $K=\overline{B}(\mathbf a,r)\subseteq U$ se cumplen $\|I-A^{-1}D\mathbf f(\mathbf x)\|\le\tfrac12$ y $\det D\mathbf f(\mathbf x)\ne0$.

*Contracción.* Para cada $\mathbf y$, $D T_{\mathbf y}(\mathbf x)=I-A^{-1}D\mathbf f(\mathbf x)$, así que $T_{\mathbf y}$ es $\tfrac12$-lipschitziana en $K$ por la desigualdad del valor medio.

*Inyectiva en $K$.* Si $\mathbf f(\mathbf x)=\mathbf f(\mathbf x')=\mathbf y$ con $\mathbf x,\mathbf x'\in K$, los dos son puntos fijos de $T_{\mathbf y}$ y $\|\mathbf x-\mathbf x'\|\le\tfrac12\|\mathbf x-\mathbf x'\|$: son iguales.

*Sobre un entorno de $\mathbf f(\mathbf a)$.* Sea $W=B\bigl(\mathbf f(\mathbf a),\,r/(2\mu)\bigr)$. Para $\mathbf y\in W$ y $\mathbf x\in K$,

$$
\|T_{\mathbf y}(\mathbf x)-\mathbf a\|\le\|T_{\mathbf y}(\mathbf x)-T_{\mathbf y}(\mathbf a)\|+\|A^{-1}(\mathbf y-\mathbf f(\mathbf a))\|<\tfrac r2+\mu\tfrac{r}{2\mu}=r .
$$

Así $T_{\mathbf y}$ lleva $K$ dentro de la bola abierta $B(\mathbf a,r)$, y por el [Lema 6.10](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-banach) tiene un punto fijo, que está en esa bola abierta: hay un único $\mathbf x\in K$ con $\mathbf f(\mathbf x)=\mathbf y$. Con $V=B(\mathbf a,r)\cap\mathbf f^{-1}(W)$, que es abierto, $\mathbf f:V\to W$ es biyectiva. Sea $\mathbf g$ su inversa.

*$\mathbf g$ es continua.* Con $T_{\mathbf 0}(\mathbf x)=\mathbf x-A^{-1}\mathbf f(\mathbf x)$, que también es $\tfrac12$-lipschitziana, $\mathbf x-\mathbf x'=\bigl(T_{\mathbf0}(\mathbf x)-T_{\mathbf0}(\mathbf x')\bigr)+A^{-1}\bigl(\mathbf f(\mathbf x)-\mathbf f(\mathbf x')\bigr)$ da $\|\mathbf x-\mathbf x'\|\le\tfrac12\|\mathbf x-\mathbf x'\|+\mu\|\mathbf f(\mathbf x)-\mathbf f(\mathbf x')\|$, es decir, $\|\mathbf g(\mathbf y)-\mathbf g(\mathbf y')\|\le2\mu\|\mathbf y-\mathbf y'\|$.

*$\mathbf g$ es diferenciable.* Sean $\mathbf y\in W$, $\mathbf x=\mathbf g(\mathbf y)$, $B=D\mathbf f(\mathbf x)$ (invertible) y $\mathbf k=\mathbf g(\mathbf y+\mathbf l)-\mathbf x$, que cumple $\|\mathbf k\|\le2\mu\|\mathbf l\|$. Como $\mathbf f$ es diferenciable en $\mathbf x$, $\mathbf l=\mathbf f(\mathbf x+\mathbf k)-\mathbf f(\mathbf x)=B\mathbf k+\boldsymbol\epsilon(\mathbf k)$ con $\|\boldsymbol\epsilon(\mathbf k)\|/\|\mathbf k\|\to0$. Entonces

$$
\mathbf g(\mathbf y+\mathbf l)-\mathbf g(\mathbf y)-B^{-1}\mathbf l=\mathbf k-B^{-1}(B\mathbf k+\boldsymbol\epsilon)=-B^{-1}\boldsymbol\epsilon(\mathbf k),
$$

y $\dfrac{\|B^{-1}\boldsymbol\epsilon(\mathbf k)\|}{\|\mathbf l\|}\le\|B^{-1}\|\,\dfrac{\|\boldsymbol\epsilon(\mathbf k)\|}{\|\mathbf k\|}\cdot2\mu\to0$ cuando $\mathbf l\to\mathbf0$ (porque entonces $\mathbf k\to\mathbf0$). Así $D\mathbf g(\mathbf y)=B^{-1}$, que es [(6.2)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-inversa). Finalmente $D\mathbf g=(D\mathbf f\circ\mathbf g)^{-1}$ es continua: $\mathbf g$ es continua, $D\mathbf f$ también, y la inversa de una matriz es continua en sus entradas (fórmula de Cramer). $\blacksquare$

∎

El teorema de la función implícita sale de aplicar el de la inversa a una función auxiliar que deja quietas las $\mathbf x$.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-implicita).** Sea $\mathbf G(\mathbf x,\mathbf y)=\bigl(\mathbf x,\,F(\mathbf x,\mathbf y)\bigr)$, de $U\subseteq\mathbb R^{n+m}$ en $\mathbb R^{n+m}$. Su matriz jacobiana es triangular por bloques,

$$
D\mathbf G=\begin{pmatrix}I_n&0\\ D_{\mathbf x}F&D_{\mathbf y}F\end{pmatrix},\qquad \det D\mathbf G=\det D_{\mathbf y}F ,
$$

que no se anula en $(\mathbf a,\mathbf b)$. Por el [Teorema 6.6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-inversa), $\mathbf G$ tiene una inversa $C^1$ de un entorno de $\mathbf G(\mathbf a,\mathbf b)=(\mathbf a,\mathbf0)$ en un entorno de $(\mathbf a,\mathbf b)$, que se puede achicar a la forma $A'\times B$. Como $\mathbf G$ no cambia las $\mathbf x$, su inversa tampoco: $\mathbf G^{-1}(\mathbf x,\mathbf w)=(\mathbf x,\boldsymbol\psi(\mathbf x,\mathbf w))$ con $\boldsymbol\psi$ de clase $C^1$. Se define $\varphi(\mathbf x)=\boldsymbol\psi(\mathbf x,\mathbf0)$ en un abierto $A\ni\mathbf a$ donde $(\mathbf x,\mathbf0)$ está en el dominio de $\mathbf G^{-1}$. Para $(\mathbf x,\mathbf y)\in A\times B$: $F(\mathbf x,\mathbf y)=\mathbf0$ si y solo si $\mathbf G(\mathbf x,\mathbf y)=(\mathbf x,\mathbf0)$, si y solo si $\mathbf y=\boldsymbol\psi(\mathbf x,\mathbf0)=\varphi(\mathbf x)$. Derivar $F(\mathbf x,\varphi(\mathbf x))=\mathbf0$ con la regla de la cadena da $D_{\mathbf x}F+D_{\mathbf y}F\,D\varphi=0$, la fórmula del enunciado. $\blacksquare$

∎

*Diagrama: **De dónde sale cada teorema.** La completitud de $\mathbb R^n$ da el teorema del punto fijo de las contracciones. Con él y la desigualdad del valor medio se demuestra el teorema de la función inversa. La función auxiliar $\mathbf G(\mathbf x,\mathbf y)=(\mathbf x,F(\mathbf x,\mathbf y))$ lo convierte en el de la función implícita. De la implícita salen la derivación implícita, los multiplicadores de Lagrange del [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) y las superficies regulares de la última sección.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-9))

> **Laboratorio interactivo: Mira la iteración de punto fijo resolver f(x) = y paso a paso, en un entorno donde la jacobiana es invertible**
>
> La función es el cuadrado complejo $\mathbf f(x,y)=(x^2-y^2,2xy)$. Elige el punto base $\mathbf a$ con los botones y arrastra el objetivo $\mathbf y$ en el panel de la derecha. Cada paso aplica $T(\mathbf x)=\mathbf x+A^{-1}(\mathbf y-\mathbf f(\mathbf x))$ con $A=D\mathbf f(\mathbf a)$ fija: los iterados aparecen a la izquierda y sus imágenes a la derecha. Si el objetivo está cerca de $\mathbf f(\mathbf a)$, el error se divide en cada paso; si lo alejas, la iteración deja de converger. Marca «Newton» para recalcular la jacobiana en cada paso y comparar la velocidad.
>
> Arrastra el punto verde (el objetivo y) en el panel de la derecha. Cerca de f(a) la iteración converge rápido; lejos, se pierde. Marca «Newton» para comparar.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-4

## Superficies dadas en forma implícita y paramétrica

Una superficie en $\mathbb R^3$ se puede describir de dos maneras. En **forma implícita** (*implicit form*), como el conjunto de ceros de una función: $S=\{F(x,y,z)=0\}$. En **forma paramétrica** (*parametric form*), como la imagen de una función de dos parámetros: $\mathbf r(u,v)=\bigl(x(u,v),y(u,v),z(u,v)\bigr)$, con $(u,v)$ en una región $D$ del plano. La primera dice si un punto está o no en la superficie; la segunda dice cómo recorrerla y cómo dibujarla.

**Definición 6.11** (superficie regular). Un punto de $S=\{F=0\}$ es **regular** si $\nabla F\ne\mathbf0$ en él. Una parametrización $\mathbf r:D\to\mathbb R^3$ de clase $C^1$ es **regular** en $(u,v)$ si los vectores $\mathbf r_u$ y $\mathbf r_v$ son linealmente independientes, es decir, si la matriz jacobiana $D\mathbf r$, de $3\times2$, tiene rango $2$.

Los dos sentidos de «regular» coinciden en lo local, y el puente es el teorema de la función implícita. Si $\nabla F(\mathbf p)\ne\mathbf0$, alguna parcial no se anula, por ejemplo $F_z$, y cerca de $\mathbf p$ la superficie es una gráfica $z=\varphi(x,y)$; la parametrización $\mathbf r(x,y)=(x,y,\varphi(x,y))$ tiene $\mathbf r_x=(1,0,\varphi_x)$ y $\mathbf r_y=(0,1,\varphi_y)$, siempre independientes. Ejemplo: la sierra es la superficie $F(x,y,z)=z-h(x,y)=0$, con $F_z=1$, y la parametrización $(x,y,h(x,y))$ es regular en todas partes. Contraejemplo: el cono $x^2+y^2-z^2=0$ tiene $\nabla F=\mathbf0$ en el vértice, y ahí no es una superficie suave: no tiene plano tangente.

**Ejemplo 6.12** (la esfera, como ecuación y como parametrización). En forma implícita, la esfera unidad es $x^2+y^2+z^2=1$, con $\nabla F=2(x,y,z)\ne\mathbf0$ en todos sus puntos: es regular en todas partes. En forma paramétrica, con el ángulo $\theta$ alrededor del eje $z$ (la longitud) y el ángulo $\varphi$ medido desde el polo norte,

$$
\mathbf r(\theta,\varphi)=(\sin\varphi\cos\theta,\ \sin\varphi\sin\theta,\ \cos\varphi),\qquad 0\le\theta\le2\pi,\ 0\le\varphi\le\pi .\tag{6.4}
$$

Se comprueba que $x^2+y^2+z^2=\sin^2\varphi(\cos^2\theta+\sin^2\theta)+\cos^2\varphi=1$. Las derivadas son $\mathbf r_\theta=(-\sin\varphi\sin\theta,\ \sin\varphi\cos\theta,\ 0)$, de longitud $\sin\varphi$, y $\mathbf r_\varphi=(\cos\varphi\cos\theta,\ \cos\varphi\sin\theta,\ -\sin\varphi)$, de longitud $1$, perpendiculares entre sí. En los polos ($\varphi=0$ o $\pi$), $\mathbf r_\theta=\mathbf0$: la parametrización deja de ser regular, aunque la esfera no tenga nada especial ahí. Todo el borde $\varphi=0$ del rectángulo de parámetros se aplasta en el polo norte, como el segmento $r=0$ de las polares en el origen.

Las curvas $\varphi=$ constante son los **paralelos** y las $\theta=$ constante, los **meridianos**: es la cuadrícula de latitud y longitud de un globo terráqueo (la latitud geográfica es $90°-\varphi$). Con estos mismos ángulos se escriben las coordenadas esféricas del [cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html), y el [cap. 12](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) agrega a la parametrización el vector normal $\mathbf r_\theta\times\mathbf r_\varphi$ y el área.

*Diagrama: **La esfera como imagen de un rectángulo.** A la izquierda, el rectángulo de parámetros $[0,2\pi]\times[0,\pi]$ con una cuadrícula y una celda resaltada. A la derecha, la esfera con su cuadrícula de meridianos y paralelos, la misma celda deformada sobre ella y los vectores tangentes $\mathbf r_\theta$ y $\mathbf r_\varphi$ en una esquina. Los bordes de arriba y abajo del rectángulo, en rojo, se aplastan en los polos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-10))

> **Laboratorio interactivo: La esfera como ecuación y como parametrización: mueve θ y φ y mira la cuadrícula de parámetros cubrirla**
>
> Mueve $\theta$ y $\varphi$: el punto $\mathbf r(\theta,\varphi)$ recorre la esfera, con los vectores tangentes $\mathbf r_\theta$ y $\mathbf r_\varphi$. Con «Barrido» la cuadrícula de parámetros va cubriendo la esfera hasta el valor elegido. La lectura comprueba la ecuación $x^2+y^2+z^2=1$ en el punto y da las longitudes de los vectores tangentes; acerca $\varphi$ a $0$ y mira $\mathbf r_\theta$ achicarse hasta desaparecer en el polo. Arrastra la figura o usa «Girar la vista».
>
> Mueve θ y φ. Acerca φ a 0 o a 180°: la flecha azul r_θ se achica hasta desaparecer en el polo. Arrastra la esfera para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-5

> **En la práctica.** **El jacobiano decide qué puede hacer un brazo robótico.** Un brazo plano de dos tramos, de largos $\ell_1$ y $\ell_2$, lleva sus dos ángulos $(\theta_1,\theta_2)$ a la posición de la mano $(x,y)$. Su determinante jacobiano es $\ell_1\ell_2\sin\theta_2$: se anula cuando el brazo está estirado o plegado del todo. Esas son las **singularidades** (*singularities*) del robot: ahí el teorema de la función inversa no aplica, la mano no puede moverse en algunas direcciones y la **cinemática inversa** (*inverse kinematics*), que calcula los ángulos para llevar la mano a un punto, se vuelve inestable. Los programas de control de robots, como los de ROS (*Robot Operating System*), resuelven la cinemática inversa con la iteración de este capítulo, corregida con la jacobiana en cada paso, y vigilan el determinante para esquivar las singularidades. Las dos formas de las superficies también tienen dueño en la industria: los programas de diseño mecánico describen las piezas con superficies paramétricas, y los motores de videojuegos y de impresión 3D usan superficies implícitas (funciones de distancia con signo) para decidir si un punto está dentro o fuera de un objeto; los dos están en [Computación gráfica](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html).

## Ejercicios

**Ejercicio 6.1** ★☆☆. La curva $x^2y+y^3=2$ pasa por $(1,1)$. Calcula $dy/dx$ ahí por derivación implícita y escribe la recta tangente.

**Pista.** $F_x=2xy$ y $F_y=x^2+3y^2$.

**Solución.** $F_x(1,1)=2$, $F_y(1,1)=4$, así que $y'=-2/4=-1/2$. La tangente es $y=1-\tfrac12(x-1)$.

**Ejercicio 6.2** ★☆☆. La ecuación $xyz+z^3=2$ define $z=\varphi(x,y)$ cerca de $(1,1,1)$. Calcula $z_x$ y $z_y$ en $(1,1)$.

**Pista.** $F_z=xy+3z^2$.

**Solución.** $F_x=yz=1$, $F_y=xz=1$, $F_z=4$. Así $z_x=z_y=-1/4$.

**Ejercicio 6.3** ★☆☆. Calcula el determinante jacobiano de $\mathbf f(u,v)=(u+v,\,u-v)$ y su inversa.

**Pista.** Es lineal: la jacobiana es la propia matriz.

**Solución.** $\det\begin{pmatrix}1&1\\1&-1\end{pmatrix}=-2\ne0$: invertible en todo el plano (e invierte la orientación). La inversa es $u=(x+y)/2$, $v=(x-y)/2$.

**Ejercicio 6.4** ★★☆. Muestra que $x+y+z+\sin(xyz)=0$ define $z$ como función de $(x,y)$ cerca del origen y calcula $z_x(0,0)$.

**Pista.** Calcula $F_z$ en el origen.

**Solución.** $F_z=1+xy\cos(xyz)$ vale $1$ en el origen: el teorema aplica. $F_x=1+yz\cos(xyz)$ vale $1$, así que $z_x(0,0)=-1$.

**Ejercicio 6.5** ★★☆. La curva $y^2=x^3$ tiene una cúspide en el origen. Muestra que ahí $\nabla F=\mathbf0$ y que, cerca del origen, la curva no es la gráfica de ninguna función de $x$, pero sí de una función de $y$ que no es diferenciable en $0$.

**Pista.** Para cada $x>0$ hay dos valores de $y$; despeja $x$.

**Solución.** $F=y^2-x^3$, $\nabla F=(-3x^2,2y)$, nulo en el origen. Para $x>0$, $y=\pm x^{3/2}$: dos valores, no hay función de $x$. En cambio $x=y^{2/3}$ es función de $y$, continua pero con $\lim_{y\to0}\frac{y^{2/3}}{y}=\pm\infty$: no es diferenciable en $0$.

**Ejercicio 6.6** ★★☆. Sea $\mathbf f(x,y)=(e^x\cos y,\ e^x\sin y)$. Muestra que su determinante jacobiano nunca se anula y que, sin embargo, $\mathbf f$ no es inyectiva. ¿Contradice eso el teorema de la función inversa?

**Pista.** Compara $\mathbf f(x,y)$ con $\mathbf f(x,y+2\pi)$.

**Solución.** $\det D\mathbf f=e^{2x}(\cos^2y+\sin^2y)=e^{2x}>0$. Pero $\mathbf f(x,y+2\pi)=\mathbf f(x,y)$. No hay contradicción: el teorema da una inversa local alrededor de cada punto, no una global. (En números complejos, $\mathbf f$ es $e^z$.)

**Ejercicio 6.7** ★★☆. En el cono $x^2+y^2=z^2$, muestra que cerca de $(3,4,5)$ se puede despejar $z=\varphi(x,y)$ y calcula $\varphi_x$ y $\varphi_y$ ahí. ¿En qué punto del cono no se puede despejar ninguna variable?

**Pista.** $F=x^2+y^2-z^2$, $F_z=-2z$.

**Solución.** $F_z(3,4,5)=-10\ne0$. $\varphi_x=-F_x/F_z=x/z=3/5$ y $\varphi_y=y/z=4/5$. En el vértice $(0,0,0)$ las tres parciales son cero.

**Ejercicio 6.8** ★★★. Con las polares $\mathbf f(r,\theta)=(r\cos\theta,r\sin\theta)$, calcula $\partial r/\partial x$, $\partial r/\partial y$, $\partial\theta/\partial x$ y $\partial\theta/\partial y$ invirtiendo la matriz jacobiana, sin despejar $r$ ni $\theta$.

**Pista.** La inversa de $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ es $\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$.

**Solución.** $(D\mathbf f)^{-1}=\frac1r\begin{pmatrix}r\cos\theta&r\sin\theta\\-\sin\theta&\cos\theta\end{pmatrix}$. Así $r_x=\cos\theta=x/r$, $r_y=\sin\theta=y/r$, $\theta_x=-\sin\theta/r=-y/r^2$ y $\theta_y=\cos\theta/r=x/r^2$.

**Ejercicio 6.9** ★★★. Muestra que $T(x)=\cos x$ es una contracción de $[0,1]$ en $[0,1]$ con constante $q=\sin1$. Con $x_0=0$, ¿cuántas iteraciones garantiza la cota [(6.3)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-error) para un error menor que $10^{-6}$? Compáralo con las que hacen falta en realidad.

**Pista.** Usa el valor medio: $|\cos x-\cos x'|=|\sin\xi|\,|x-x'|$.

**Solución.** $\cos$ lleva $[0,1]$ a $[\cos1,1]\subseteq[0,1]$, y $|\sin\xi|\le\sin1\approx0{,}8415$ en $[0,1]$. Con $x_1=1$, la cota pide $q^k/(1-q)<10^{-6}$, es decir, $k>\ln(1{,}585\cdot10^{-7})/\ln(0{,}8415)\approx90{,}7$: $91$ iteraciones. En realidad bastan $33$, porque cerca del punto fijo la constante efectiva es $\sin(0{,}739)\approx0{,}67$.

## Con la IA

### Prompt para la IA: Despeja conmigo

```
Dame cinco ecuaciones $F(x,y)=0$ o $F(x,y,z)=0$ con un punto de cada una. Para cada punto, pregúntame qué variable se puede despejar según el teorema de la función implícita y cuánto valen sus derivadas. Incluye al menos un punto donde no se pueda despejar ninguna, y corrígeme paso a paso.
```

### Prompt para la IA: La demostración por contracciones

```
Explícame la demostración del teorema de la función inversa por contracciones con un ejemplo concreto en dos variables. Calcula conmigo, paso a paso, el radio de la bola donde la iteración es una contracción y qué tan grande puede ser el entorno de llegada.
```

## La idea clave

Una ecuación $F(\mathbf x,\mathbf y)=\mathbf0$ define $\mathbf y$ como función de $\mathbf x$ cerca de una solución siempre que la derivada respecto de $\mathbf y$ sea invertible, y la derivada de esa función sale de derivar la ecuación con la regla de la cadena. Un cambio de variables se puede deshacer cerca de un punto donde el determinante jacobiano no se anula. Los dos teoremas son locales y se demuestran con una iteración que corrige con la aproximación lineal y converge porque es una contracción. Donde fallan aparecen los cruces, las cúspides, los pliegues y los polos de una parametrización. Si la derivada es invertible en un punto, la función también lo es cerca de ese punto.

## Pruébate

### Pruébate

- **¿En qué puntos de $x^2+y^2=1$ no se puede despejar $y$ en función de $x$?**
  Respuesta: En $(\pm1,0)$, donde $F_y=2y=0$ y la tangente es vertical.
- **¿Cuál es la pendiente de la curva de nivel de la sierra que pasa por $(1/2,1/2)$?**
  Respuesta: $-h_x/h_y=-(3/2)/(-1)=3/2$.
- **¿Por qué el teorema de la función implícita no se aplica al ocho de nivel 3 en el Paso?**
  Respuesta: Porque ahí $\nabla h=\mathbf0$: $h_x=h_y=0$, y la curva se cruza consigo misma.
- **¿Cuánto vale el determinante jacobiano de las polares y dónde se anula?**
  Respuesta: Vale $r$ y se anula en $r=0$, el origen.
- **Si $\det D\mathbf f\ne0$ en todo el plano, ¿es $\mathbf f$ inyectiva?**
  Respuesta: No necesariamente: $(e^x\cos y,e^x\sin y)$ tiene jacobiano $e^{2x}>0$ y es periódica en $y$.
- **¿Dónde deja de ser regular la parametrización de la esfera por $\theta$ y $\varphi$?**
  Respuesta: En los polos, donde $\mathbf r_\theta=\mathbf0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un espacio métrico completo y por qué el teorema del punto fijo de Banach falla en los racionales?
   Pista: busca «Banach fixed point theorem complete metric space counterexample».
2. ¿Qué dice el teorema de Hadamard sobre cuándo una función con jacobiano invertible en todas partes es inyectiva en todo $\mathbb R^n$?
   Pista: busca «Hadamard global inverse function theorem proper map».
3. ¿Qué es una variedad diferenciable y cómo la define el teorema de la función implícita como conjunto de nivel regular?
   Pista: busca «regular value theorem submanifold».
4. ¿Qué son el pliegue y la cúspide de Whitney y por qué son las únicas singularidades estables de una función del plano en el plano?
   Pista: busca «Whitney fold cusp stable singularities».
5. ¿Cómo resuelven los programas de robótica la cinemática inversa cerca de una singularidad, por ejemplo con mínimos cuadrados amortiguados?
   Pista: busca «damped least squares inverse kinematics singularity».

## Para saber más

### Para saber más

- [Implicit function theorem (Wikipedia)](https://en.wikipedia.org/wiki/Implicit_function_theorem) · enunciado, ejemplos y la historia del teorema, en inglés
- [Inverse function theorem (Wikipedia)](https://en.wikipedia.org/wiki/Inverse_function_theorem) · el teorema con la demostración por contracciones, en inglés
- [Banach fixed-point theorem (Wikipedia)](https://en.wikipedia.org/wiki/Banach_fixed-point_theorem) · el teorema del punto fijo, sus aplicaciones y su historia, en inglés
- [Folium of Descartes (Wikipedia)](https://en.wikipedia.org/wiki/Folium_of_Descartes) · la curva del capítulo, su parametrización y su asíntota, en inglés
- [matplotlib.pyplot.contour](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contour.html) · la función que dibuja curvas implícitas en la práctica, en inglés

---

# Integrales dobles y triples

*¿Cuánta roca hay en la sierra de los Dos Cerros? Si el terreno fuera plano bastaría multiplicar el área por la altura. Como sube y baja, hay que levantar una maqueta de columnas cada vez más delgadas y mirar a qué número se acercan sus volúmenes. Ese número es la integral doble. Este capítulo la define con sumas de Riemann sobre rectángulos, dice qué funciones se dejan integrar, demuestra el teorema de Fubini, que la convierte en dos integrales de una variable, enseña a poner los límites en regiones curvas y a cambiar el orden, y la lleva al espacio con las integrales triples, las masas, los centros de masa y los momentos de inercia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Sumas de Riemann en un rectángulo

La sierra de los Dos Cerros tiene el relieve

$$
h(x,y)=4-(x^2-1)^2-y^2,
$$

con $x$ y $y$ en kilómetros y la altura en hectómetros ([cap. 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html)). Sobre el cuadrado $R=[-1,1]\times[-1,1]$, que va de una cumbre a la otra, ¿cuánta roca hay entre el nivel del mar y la superficie? Es el volumen del sólido que queda bajo la gráfica de $h$.

> **Imagínalo así.** Imagina que construyes una maqueta de la sierra con columnas de madera de base cuadrada, como un tablero de ajedrez con piezas de distintas alturas. Cada columna mide lo que mide el terreno en el centro de su base. Con columnas de un kilómetro de lado la maqueta es tosca; con columnas de cien metros ya se parece a la sierra. El volumen de la sierra es el número al que se acerca el volumen de la maqueta cuando las columnas se vuelven tan delgadas como se quiera.

Con cuatro columnas de $1\times1$ km, los centros son $(\pm\tfrac12,\pm\tfrac12)$, y en todos la altura es $h(\tfrac12,\tfrac12)=\tfrac{51}{16}$. La maqueta mide $4\cdot\tfrac{51}{16}=12{,}75$ km²·hm. Con 16 columnas da $12{,}609$; con 64, $12{,}554$; con 256, $12{,}539$. Las cuentas se estabilizan cerca de $188/15\approx12{,}533$, el valor que dará el teorema de Fubini. Como un hectómetro es una décima de kilómetro, son unos $1{,}25$ km³ de roca.

*Diagrama: **La maqueta de columnas.** La sierra sobre el cuadrado $[-1,1]^2$ en perspectiva (alambre azul) y, debajo, dieciséis columnas cuya altura es la del terreno en el centro de su base (naranja). A la derecha, el volumen de la maqueta para 4, 16, 64 y 256 columnas, que se acerca a $188/15$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-1))

Para cualquier función acotada sobre cualquier rectángulo hacen falta nombres para los cortes y los puntos donde se mide.

**Definición 7.1** (partición de un rectángulo y sumas de Riemann). Sea $R=[a,b]\times[c,d]$ y $f\colon R\to\mathbb R$ acotada.

- Una **partición** (*partition*) de $R$ es un producto $P=P_1\times P_2$ de una partición $a=x_0<\dots<x_m=b$ de $[a,b]$ y una $c=y_0<\dots<y_n=d$ de $[c,d]$. Corta $R$ en los **subrectángulos** $R_{ij}=[x_{i-1},x_i]\times[y_{j-1},y_j]$, de área $\Delta A_{ij}=\Delta x_i\,\Delta y_j$.
- La **norma** de $P$, $\|P\|$, es la mayor diagonal de los $R_{ij}$.
- Con un punto de muestra $\mathbf t_{ij}\in R_{ij}$ en cada uno, la **suma de Riemann** es $S(f,P,T)=\sum_{i,j}f(\mathbf t_{ij})\,\Delta A_{ij}$.
- Con $m_{ij}=\inf_{R_{ij}}f$ y $M_{ij}=\sup_{R_{ij}}f$, la **suma inferior** y la **superior** son

$$
L(f,P)=\sum_{i,j}m_{ij}\,\Delta A_{ij},\qquad U(f,P)=\sum_{i,j}M_{ij}\,\Delta A_{ij}.\tag{7.1}
$$

Todo funciona como en una variable ([capítulo 8 de Cálculo](https://aaramirez.github.io/mate-calculo/08-integral-definida.html)), cambiando longitudes por áreas. Si $P'$ **refina** a $P$ (tiene todos sus cortes y quizá más), $L$ sube y $U$ baja; y como $P\cup Q$ refina a las dos, toda suma inferior es menor que toda superior: $L(f,P)\le U(f,Q)$. Las demostraciones son las de una variable, palabra por palabra.

**Definición 7.2** (integral doble). Una función acotada $f$ es **integrable** (*integrable*) en $R$ si $\sup_PL(f,P)=\inf_PU(f,P)$. Ese número es su **integral doble** (*double integral*),

$$
\iint_Rf\,dA=\iint_Rf(x,y)\,dx\,dy .
$$

Si $f\ge0$, es por definición el **volumen** del sólido $\{(x,y,z):(x,y)\in R,\ 0\le z\le f(x,y)\}$.

*Diagrama: **Las piezas de la partición.** El rectángulo $[a,b]\times[c,d]$ cortado por los $x_i$ y los $y_j$. Un subrectángulo $R_{ij}$, resaltado, con sus lados $\Delta x_i$ y $\Delta y_j$, su punto de muestra $\mathbf t_{ij}$ y su diagonal, la que cuenta para la norma.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-2))

**Ejemplo 7.3** (las columnas de la sierra). Con la partición regular de $[-1,1]^2$ en $n\times n$ cuadrados y el centro de cada uno como punto de muestra, la suma de Riemann es la maqueta: $12{,}75$ con $n=2$, $12{,}609$ con $n=4$, $12{,}554$ con $n=8$ y $12{,}539$ con $n=16$. El error, frente a $188/15$, baja de $0{,}217$ a $0{,}076$, $0{,}020$ y $0{,}005$: a partir de $n=4$, cada vez que $n$ se duplica el error se divide por casi cuatro, como con el punto medio en una variable.

> **Laboratorio interactivo: Refina la cuadrícula del rectángulo y mira las columnas aproximar el volumen bajo la superficie**
>
> Elige la función, el número $n$ de cortes por lado y dónde se mide la altura de cada columna: en el centro, en una esquina, en el punto más bajo (suma inferior) o en el más alto (suma superior). La lectura da la suma, el volumen exacto y el error; con el más bajo y el más alto, también $U-L$. Arrastra la figura o usa «Girar la vista» para mirarla desde otro lado.
>
> Duplica n y mira cómo las columnas se pegan a la superficie. Con el valor más bajo y el más alto, la maqueta queda siempre por debajo o por encima del volumen.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-lab-3

## Condiciones de integrabilidad

Calcular un supremo de infinitas sumas no es práctico. El criterio de Riemann lo evita, con la misma demostración que en una variable: si $U(f,P)-L(f,P)<\varepsilon$, la integral superior y la inferior, que están entre las dos sumas, distan menos de $\varepsilon$.

**Teorema 7.4** (criterio de integrabilidad). Una función acotada $f$ es integrable en $R$ si y solo si para cada $\varepsilon>0$ hay una partición $P$ con $U(f,P)-L(f,P)<\varepsilon$.

**Teorema 7.5** (las continuas son integrables). Si $f$ es continua en el rectángulo cerrado $R$, es integrable.

La idea: en un rectángulo cerrado, $f$ varía poco en cualquier subrectángulo suficientemente chico, y entonces cada columna alta y cada columna baja casi coinciden.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-continuas).** $R$ es cerrado y acotado, o sea **compacto** (*compact*), así que $f$ es acotada y **uniformemente continua** (*uniformly continuous*): para cada $\eta>0$ hay $\delta>0$ tal que $\|\mathbf p-\mathbf q\|<\delta$ implica $|f(\mathbf p)-f(\mathbf q)|<\eta$ ([Análisis real](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html)). Dado $\varepsilon>0$, sea $\eta=\varepsilon/\text{área}(R)$ y $P$ una partición con $\|P\|<\delta$. Cada $R_{ij}$ es compacto y $f$ alcanza en él su mínimo y su máximo en puntos a distancia menor que $\delta$, así que $M_{ij}-m_{ij}<\eta$. Entonces

$$
U(f,P)-L(f,P)=\sum_{i,j}(M_{ij}-m_{ij})\,\Delta A_{ij}<\eta\sum_{i,j}\Delta A_{ij}=\varepsilon,
$$

y el [Teorema 7.4](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-criterio) concluye. $\blacksquare$

∎

Las funciones con saltos también se dejan integrar si los saltos ocupan «poco lugar». La medida de ese «poco» es esta.

**Definición 7.6** (contenido cero). Un conjunto acotado $Z\subset\mathbb R^2$ tiene **contenido cero** (*Jordan content zero*) si para cada $\varepsilon>0$ se puede cubrir con una cantidad finita de rectángulos cuya área total es menor que $\varepsilon$.

Un punto, un segmento y una unión finita de ellos tienen contenido cero; un disco no, porque cualquier cubrimiento suma al menos su área.

**Lema 7.7** (la gráfica de una continua tiene contenido cero). Si $g\colon[a,b]\to\mathbb R$ es continua, su gráfica $\{(x,g(x)):a\le x\le b\}$ tiene contenido cero.

**Demostración · [Lema 7.7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-grafica).** $g$ es uniformemente continua: dado $\varepsilon>0$, hay $\delta$ con $|g(x)-g(x')|<\varepsilon/(b-a)$ si $|x-x'|<\delta$. Corta $[a,b]$ en trozos $[x_{k-1},x_k]$ de largo menor que $\delta$. Sobre cada trozo la gráfica queda dentro del rectángulo $[x_{k-1},x_k]\times[g(x_k)-\varepsilon/(b-a),\,g(x_k)+\varepsilon/(b-a)]$, de área $2\varepsilon\,\Delta x_k/(b-a)$. La suma de esas áreas es $2\varepsilon$, tan chica como se quiera. $\blacksquare$

∎

**Teorema 7.8** (integrabilidad con discontinuidades). Si $f$ es acotada en $R$ y continua salvo en un conjunto de contenido cero, es integrable.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-saltos).** Idea de la prueba. Sea $|f|\le B$. Se cubren las discontinuidades con rectángulos de área total menor que $\varepsilon$ y se arma una partición que los use como celdas: en ellas, $M_{ij}-m_{ij}\le2B$, y aportan a $U-L$ menos de $2B\varepsilon$. El resto de $R$ es una unión finita de rectángulos cerrados donde $f$ es continua, y allí la demostración del [Teorema 7.5](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-continuas) hace su aporte menor que $\varepsilon$. Así $U-L<(2B+1)\varepsilon$. $\blacksquare$

∎

*Diagrama: **Donde salta la función, poca área.** Una función que vale una cosa dentro de una curva y otra afuera. La curva, donde la función salta, queda cubierta por una cadena de rectángulos pequeños (naranja) de área total tan chica como se quiera; en las demás celdas (azul) la función es continua y las sumas superior e inferior casi coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-3))

La respuesta completa es el **criterio de Lebesgue**: una función acotada es integrable si y solo si sus discontinuidades forman un conjunto de **medida cero**, uno que se cubre con una cantidad numerable de rectángulos de área total arbitrariamente chica. Está demostrado en una variable en [Análisis real](https://aaramirez.github.io/mate-analisis-real/08-integrabilidad.html), y la prueba en el plano es la misma. Sin esa condición, la integral no existe: si $f(x,y)=1$ cuando $x$ es racional y $0$ cuando no, en $[0,1]^2$ todo subrectángulo tiene $M_{ij}=1$ y $m_{ij}=0$, así que $U=1$ y $L=0$ en toda partición.

**Regiones que no son rectángulos.** Si $D$ es una región acotada, se elige un rectángulo $R\supseteq D$ y se extiende $f$ por cero:

$$
\iint_Df\,dA=\iint_Rf_D\,dA,\qquad f_D(\mathbf x)=\begin{cases}f(\mathbf x)&\mathbf x\in D,\\0&\mathbf x\notin D.\end{cases}\tag{7.2}
$$

El resultado no depende de $R$, porque fuera de $D$ solo se suman ceros. Si $f$ es continua en $D$ y la **frontera** de $D$ ([cap. 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html)) tiene contenido cero, $f_D$ solo puede saltar en la frontera y es integrable por el [Teorema 7.8](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-saltos). Con $f=1$ sale el **área** de $D$: $\text{área}(D)=\iint_D1\,dA$.

## El teorema de Fubini: integrales iteradas

Un pan de molde se mide rebanada por rebanada: el área de cada rebanada por su grosor, y se suma. Si se corta el sólido bajo $f$ con el plano vertical que pasa por $x$, la rebanada tiene área

$$
A(x)=\int_c^df(x,y)\,dy,
$$

y el volumen debería ser $\int_a^bA(x)\,dx$. Bonaventura Cavalieri usó esa idea en 1635 sin poder justificarla. Guido Fubini la demostró en 1907 en una forma muy general; en un rectángulo y para funciones continuas, la demostración cabe en un párrafo.

**Teorema 7.9** (Fubini en un rectángulo). Si $f$ es continua en $R=[a,b]\times[c,d]$, entonces

$$
\iint_Rf\,dA=\int_a^b\left(\int_c^df(x,y)\,dy\right)dx=\int_c^d\left(\int_a^bf(x,y)\,dx\right)dy .\tag{7.3}
$$

La idea: en cada franja vertical, la rebanada $A(x)$ queda atrapada entre la suma de las columnas bajas y la de las altas de esa franja. Sumando las franjas, las sumas de $A$ quedan atrapadas entre $L(f,P)$ y $U(f,P)$, que se aprietan sobre la integral doble.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-fubini).** Para cada $x$, la función $y\mapsto f(x,y)$ es continua, así que $A(x)=\int_c^df(x,y)\,dy$ existe. Sea $P=P_1\times P_2$ una partición. Si $x\in[x_{i-1},x_i]$ e $y\in[y_{j-1},y_j]$, entonces $m_{ij}\le f(x,y)\le M_{ij}$, y por la monotonía y la aditividad de la integral en $y$,

$$
\sum_jm_{ij}\,\Delta y_j\le A(x)\le\sum_jM_{ij}\,\Delta y_j\qquad\text{para todo }x\in[x_{i-1},x_i].
$$

Las cotas no dependen de $x$, así que también acotan el ínfimo y el supremo de $A$ en ese trozo. Multiplicando por $\Delta x_i$ y sumando en $i$:

$$
L(f,P)\le L(A,P_1)\le U(A,P_1)\le U(f,P).\tag{7.4}
$$

Como $f$ es integrable ([Teorema 7.5](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-continuas)), para cada $\varepsilon$ hay una $P$ con $U(f,P)-L(f,P)<\varepsilon$, y entonces $U(A,P_1)-L(A,P_1)<\varepsilon$: $A$ es integrable en $[a,b]$. Además $\int_a^bA$ y $\iint_Rf$ están los dos entre $L(f,P)$ y $U(f,P)$ para toda $P$, que se acercan tanto como se quiera: son iguales. El otro orden se prueba igual, con franjas horizontales. $\blacksquare$

∎

La demostración solo usó dos cosas: que $f$ es integrable en $R$ y que cada $A(x)$ existe. Esa versión servirá en las regiones generales.

**Ejemplo 7.10** (la roca de la sierra, rebanada en los dos sentidos). Con rebanadas en $x$: $A(x)=\int_{-1}^1\bigl(4-(x^2-1)^2-y^2\bigr)dy=\dfrac{22}{3}-2(x^2-1)^2$, y

$$
\int_{-1}^1A(x)\,dx=\frac{44}{3}-2\cdot\frac{16}{15}=\frac{188}{15}\approx12{,}533 .
$$

Con rebanadas en $y$: $B(y)=\int_{-1}^1h\,dx=\dfrac{104}{15}-2y^2$, y $\int_{-1}^1B(y)\,dy=\dfrac{208}{15}-\dfrac43=\dfrac{188}{15}$. Las rebanadas son distintas, el volumen es el mismo: unos $1{,}25$ km³.

*Diagrama: **Rebanar para medir.** El sólido bajo la sierra cortado por el plano $x=x_0$. La rebanada (rosa) tiene área $A(x_0)=\int_c^df(x_0,y)\,dy$; el volumen es la suma de las rebanadas, $\int_a^bA(x)\,dx$. A la derecha, la gráfica de $A(x)$: el área bajo ella es el volumen del sólido.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-4))

> **Laboratorio interactivo: Rebana un sólido en x o en y y mira que el volumen es el mismo**
>
> Elige el sólido y la dirección de corte y mueve la rebanada. Arriba, el sólido en 3D con la rebanada en rosa; abajo, la gráfica del área de la rebanada, con el área acumulada sombreada. La lectura da el área de la rebanada, el volumen acumulado hasta ella y el total en los dos órdenes. Arrastra la figura o usa «Girar la vista».
>
> Arrastra sobre la figura 3D para girarla. Cambia la dirección de corte: las rebanadas cambian de forma, pero el área total bajo la gráfica de abajo, el volumen, no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-lab-1

**Observación 7.11** (sin hipótesis, los órdenes no coinciden). Para $f(x,y)=\dfrac{x^2-y^2}{(x^2+y^2)^2}$ en $(0,1]^2$, primero en $y$ y después en $x$ da $\pi/4$; en el otro orden, $-\pi/4$ (ejercicio). No contradice a Fubini: $f$ no es acotada cerca del origen, así que no es integrable en el sentido de este capítulo. La versión general, para funciones integrables según Lebesgue, es el teorema de Fubini-Tonelli de [Teoría de la medida](https://aaramirez.github.io/medida/10-medida-producto.html).

## Regiones generales: tipo I y tipo II

Casi nunca se integra sobre un rectángulo. Las regiones con que se trabaja en la práctica están limitadas por curvas, y el truco es describirlas con franjas.

**Definición 7.12** (regiones de tipo I y de tipo II). Una región es de **tipo I** (*vertically simple*) si es de la forma

$$
D=\{(x,y):a\le x\le b,\ g_1(x)\le y\le g_2(x)\}
$$

con $g_1\le g_2$ continuas: cada recta vertical la corta en un segmento. Es de **tipo II** (*horizontally simple*) si es $\{(x,y):c\le y\le d,\ h_1(y)\le x\le h_2(y)\}$ con $h_1\le h_2$ continuas: cada recta horizontal la corta en un segmento.

*Diagrama: **Tipo I y tipo II.** A la izquierda, una región entre dos gráficas $y=g_1(x)$ y $y=g_2(x)$, recorrida con franjas verticales; los límites de $y$ dependen de $x$. A la derecha, una región entre $x=h_1(y)$ y $x=h_2(y)$, recorrida con franjas horizontales. El disco es de los dos tipos a la vez.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-5))

**Teorema 7.13** (Fubini en una región de tipo I). Si $f$ es continua en la región de tipo I $D$, entonces

$$
\iint_Df\,dA=\int_a^b\int_{g_1(x)}^{g_2(x)}f(x,y)\,dy\,dx .\tag{7.5}
$$

Con una región de tipo II, $\iint_Df\,dA=\int_c^d\int_{h_1(y)}^{h_2(y)}f(x,y)\,dx\,dy$.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-tipo-I).** Sea $R=[a,b]\times[c,d]$ un rectángulo que contiene a $D$ y $f_D$ la extensión por cero [(7.2)](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#eq:cv07-extension). La frontera de $D$ está formada por las gráficas de $g_1$ y $g_2$ y dos segmentos verticales, que tienen contenido cero por el [Lema 7.7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-grafica); como $f_D$ es continua fuera de ellos, es integrable por el [Teorema 7.8](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-saltos). Para cada $x$ fijo, $y\mapsto f_D(x,y)$ vale $f(x,y)$ en $[g_1(x),g_2(x)]$ y $0$ fuera, así que es integrable con integral $\int_{g_1(x)}^{g_2(x)}f(x,y)\,dy$. Esas son las dos hipótesis que usó la demostración del [Teorema 7.9](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-fubini), y la fórmula sale. $\blacksquare$

∎

**Ejemplo 7.14** (el área de la sierra por encima de los 300 m). La región $h\ge3$ es la que encierra el ocho $(x^2-1)^2+y^2=1$ ([cap. 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html)): $y^2\le1-(x^2-1)^2=x^2(2-x^2)$. Es de tipo I, con $-\sqrt2\le x\le\sqrt2$ y $|y|\le|x|\sqrt{2-x^2}$. Por la simetría, cuatro veces el cuarto con $x\ge0$, $y\ge0$:

$$
\text{área}=4\int_0^{\sqrt2}x\sqrt{2-x^2}\,dx=4\left[-\tfrac13(2-x^2)^{3/2}\right]_0^{\sqrt2}=\frac{4\cdot2\sqrt2}{3}=\frac{8\sqrt2}{3}\approx3{,}771\ \text{km}^2 .
$$

Como tipo II, en cambio, cada recta horizontal $y=y_0$ con $|y_0|<1$ corta el ocho en **dos** segmentos, uno por cerro: $1-\sqrt{1-y_0^2}\le x^2\le1+\sqrt{1-y_0^2}$. Hay que partirlo en sus dos lóbulos, y cada uno es de tipo II.

*Diagrama: **La región por encima de los 300 m.** El mapa de la sierra con el ocho $h=3$ y su interior sombreado. Una franja vertical (azul) lo corta en un solo segmento, de $-|x|\sqrt{2-x^2}$ a $|x|\sqrt{2-x^2}$; una franja horizontal (naranja) lo corta en dos, uno en cada cerro. El área es $8\sqrt2/3\approx3{,}771$ km².* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-6))

> **Laboratorio interactivo: Dibuja una región y mira los límites de integración en los dos órdenes**
>
> Elige una región y, si tiene, mueve su parámetro. Elige las franjas verticales (tipo I) o las horizontales (tipo II) y desliza la franja por la región. La lectura escribe los límites de integración en ese orden, los de la franja que estás mirando, en cuántos trozos hay que partir la región y el área calculada en los dos órdenes.
>
> Mueve la franja por toda la región. Si en algún lugar corta la región en dos pedazos, o si una de sus puntas cambia de curva, hay que partir la integral en trozos.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-lab-2

## Cambiar el orden de integración

Fubini dice que los dos órdenes dan lo mismo. No dice que cuesten lo mismo: a veces una integral interior no tiene primitiva elemental en un orden y es inmediata en el otro.

**Ejemplo 7.15** (e elevado a y² en el triángulo). Calcular $I=\displaystyle\int_0^1\int_x^1e^{y^2}\,dy\,dx$. La integral interior pide una primitiva de $e^{y^2}$, que no es una función elemental (SymPy la escribe con la función especial $\operatorname{erfi}$). Hay que leer la región de nuevo:

1. **Dibujar la región.** Los límites dicen $0\le x\le1$ y $x\le y\le1$: es el triángulo $T$ de vértices $(0,0)$, $(0,1)$ y $(1,1)$.
2. **Leerla con franjas horizontales.** Para cada $y\in[0,1]$, la franja va de $x=0$ a $x=y$.
3. **Escribir los nuevos límites e integrar.**

$$
I=\int_0^1\int_0^ye^{y^2}\,dx\,dy=\int_0^1ye^{y^2}\,dy=\left[\tfrac12e^{y^2}\right]_0^1=\frac{e-1}{2}\approx0{,}8591 .
$$

En el orden nuevo, la integral interior en $x$ multiplica por $y$, y ese factor es justo la derivada interna que faltaba.

*Diagrama: **Elegir el orden.** Un diagrama de decisión: dibujar la región; ver si es de tipo I, de tipo II o de los dos; si es de un solo tipo, usar ese o partir la región; si es de los dos, preferir el orden cuya integral interior tiene primitiva elemental y cuyos límites no obligan a partir la región; si ninguno sirve, cambiar de coordenadas ([cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)) o integrar numéricamente.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-7))

*Diagrama: **El mismo triángulo, leído dos veces.** A la izquierda, franjas verticales: $0\le x\le1$, $x\le y\le1$, y la integral interior de $e^{y^2}$ se traba. A la derecha, franjas horizontales: $0\le y\le1$, $0\le x\le y$, y la interior es $ye^{y^2}$, con primitiva $\tfrac12e^{y^2}$. El color de fondo es el valor de $e^{y^2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-8))

> **Laboratorio interactivo: Integra e^(y²) en el triángulo en los dos órdenes y mira que en uno se traba y en el otro sale**
>
> Elige el orden y desliza la franja. A la izquierda, el triángulo coloreado por $e^{y^2}$ con la franja; a la derecha, la integral interior como función de la variable de afuera, con el área acumulada. La lectura muestra cada paso: la integral interior, si tiene primitiva elemental, su valor en la franja y el resultado.
>
> En los dos órdenes el área total bajo la curva de la derecha es la misma, (e − 1)/2. Lo que cambia es si la curva tiene fórmula.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-lab-4

Cambiar el orden también sirve para **ahorrar trozos**. La región limitada por $y=x$, $y=2x$ y $x=1$ es de tipo I en un solo trozo ($0\le x\le1$, $x\le y\le2x$), pero como tipo II hay que partirla en $y=1$, porque a la derecha la limita la recta $x=1$ arriba y la recta $x=y$ abajo.

### Práctica (en la terminal): Los dos órdenes con SciPy y SymPy

Vas a calcular la integral del ejemplo en los dos órdenes, con SymPy (exacto) y con `scipy.integrate.dblquad` (numérico), y el volumen de la sierra en los dos órdenes. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `orden_de_integracion.py`.

```
"""La misma integral doble en los dos órdenes: e^(y^2) sobre el triángulo 0 <= x <= y <= 1.

Uso: python orden_de_integracion.py
"""
import numpy as np
import sympy as sp
from scipy.integrate import dblquad

x, y = sp.symbols("x y", real=True)
f = sp.exp(y**2)

# Orden 1: primero en y (de x a 1), después en x (de 0 a 1)
interior_y = sp.integrate(f, (y, x, 1))
print("Primero en y, integral interior:", interior_y)

# Orden 2: primero en x (de 0 a y), después en y (de 0 a 1)
interior_x = sp.integrate(f, (x, 0, y))
print("Primero en x, integral interior:", interior_x)
exacta = sp.integrate(interior_x, (y, 0, 1))
print("Primero en x, resultado:", exacta, "=", sp.N(exacta, 12))

# dblquad(func, a, b, g, h) integra func(interior, exterior): el primer argumento es la variable de adentro
v1, e1 = dblquad(lambda yy, xx: np.exp(yy**2), 0, 1, lambda xx: xx, lambda xx: 1)
v2, e2 = dblquad(lambda xx, yy: np.exp(yy**2), 0, 1, lambda yy: 0, lambda yy: yy)
print(f"dblquad, primero en y: {v1:.12f}  (error estimado {e1:.1e})")
print(f"dblquad, primero en x: {v2:.12f}  (error estimado {e2:.1e})")

# El volumen de la sierra sobre [-1, 1] x [-1, 1], en los dos órdenes
h = 4 - (x**2 - 1)**2 - y**2
print("Sierra, dy dx:", sp.integrate(h, (y, -1, 1), (x, -1, 1)))
print("Sierra, dx dy:", sp.integrate(h, (x, -1, 1), (y, -1, 1)))
```

2. Córrelo:

```
# Windows
python orden_de_integracion.py

# macOS y Linux
python3 orden_de_integracion.py
```

En esta máquina, la salida fue:

```
Primero en y, integral interior: -sqrt(pi)*erfi(x)/2 + sqrt(pi)*erfi(1)/2
Primero en x, integral interior: y*exp(y**2)
Primero en x, resultado: -1/2 + E/2 = 0.859140914230
dblquad, primero en y: 0.859140914230  (error estimado 1.6e-14)
dblquad, primero en x: 0.859140914230  (error estimado 3.0e-14)
Sierra, dy dx: 188/15
Sierra, dx dy: 188/15
```

**Qué observar:** en el primer orden SymPy no encuentra una primitiva elemental y responde con $\operatorname{erfi}$, una función especial definida por una integral; en el segundo, la interior es $ye^{y^2}$ y el resultado es $(e-1)/2$. A `dblquad` le da igual: integra números, no fórmulas, y en los dos órdenes llega a las mismas 12 cifras. Fíjate en el orden de los argumentos: la función recibe primero la variable de adentro.

## Integrales triples y volúmenes

Todo lo anterior sube una dimensión sin sorpresas. Una **caja** (*box*) $B=[a_1,b_1]\times[a_2,b_2]\times[a_3,b_3]$ se parte en cajitas $B_{ijk}$ de volumen $\Delta V_{ijk}=\Delta x_i\,\Delta y_j\,\Delta z_k$; con ínfimos y supremos en cada una salen las sumas inferior y superior y la **integral triple** (*triple integral*) $\iiint_Bf\,dV$. Las continuas son integrables, las discontinuidades sobre superficies no molestan, y Fubini vale con la misma demostración y una capa más: una función continua en $B$ se integra en cualquiera de los $3!=6$ órdenes,

$$
\iiint_Bf\,dV=\int_{a_1}^{b_1}\int_{a_2}^{b_2}\int_{a_3}^{b_3}f(x,y,z)\,dz\,dy\,dx=\dots
$$

Para un sólido $E$ que no es una caja, lo usual es mirarlo desde arriba. Si $E$ queda entre dos superficies sobre una región plana $D$, su **sombra** en el plano $xy$,

$$
E=\{(x,y,z):(x,y)\in D,\ u_1(x,y)\le z\le u_2(x,y)\},
$$

entonces, con $f$, $u_1$ y $u_2$ continuas,

$$
\iiint_Ef\,dV=\iint_D\left(\int_{u_1(x,y)}^{u_2(x,y)}f(x,y,z)\,dz\right)dA .\tag{7.6}
$$

Con $f=1$ se obtiene el **volumen**: $\text{vol}(E)=\iiint_E1\,dV=\iint_D(u_2-u_1)\,dA$. Por eso el volumen bajo una gráfica es una integral doble: la integral interior en $z$, de $0$ a $h(x,y)$, ya se hizo.

*Diagrama: **Un sólido y su sombra.** El tetraedro $x,y,z\ge0$, $x+y+z\le1$ en perspectiva. Una aguja vertical (azul) entra por el piso $z=0$ y sale por el techo $z=1-x-y$; su pie recorre la sombra $D$, el triángulo $x+y\le1$ del piso, que a su vez se recorre con franjas. Los tres pares de límites, de adentro hacia afuera.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-9))

**Ejemplo 7.16** (el tetraedro). Sea $E$ el tetraedro $x,y,z\ge0$, $x+y+z\le1$. Su sombra es el triángulo $D=\{0\le x\le1,\ 0\le y\le1-x\}$, y sobre cada punto de $D$ la aguja va de $z=0$ a $z=1-x-y$:

$$
\text{vol}(E)=\int_0^1\int_0^{1-x}\int_0^{1-x-y}dz\,dy\,dx=\int_0^1\int_0^{1-x}(1-x-y)\,dy\,dx=\int_0^1\frac{(1-x)^2}{2}\,dx=\frac16 .
$$

Es la sexta parte del cubo unidad: con un cubo se arman seis tetraedros así.

En **coordenadas** que se adapten mejor al sólido (una bola, un cilindro, un cono) las integrales triples se vuelven mucho más simples; eso es el [cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html).

## Áreas, masas, centros de masa y momentos de inercia

Una placa delgada, una **lámina** (*lamina*), ocupa una región $D$ del plano y tiene una **densidad superficial** $\rho(x,y)$, en kilogramos por metro cuadrado. Cada pedacito de área $\Delta A$ pesa unos $\rho\,\Delta A$; sumando y refinando salen las cantidades de la tabla.

**Definición 7.17** (masa, centro de masa y momentos de inercia). Para una lámina $D$ con densidad continua $\rho\ge0$:

- **masa** (*mass*): $m=\iint_D\rho\,dA$; con $\rho=1$, es el área;
- **momentos** respecto de los ejes: $M_y=\iint_Dx\rho\,dA$ y $M_x=\iint_Dy\rho\,dA$;
- **centro de masa** (*center of mass*): $(\bar x,\bar y)=\left(\dfrac{M_y}{m},\dfrac{M_x}{m}\right)$; si $\rho$ es constante se llama **centroide** (*centroid*);
- **momento de inercia** (*moment of inertia*) respecto de una recta $\ell$: $I_\ell=\iint_D\operatorname{dist}(\mathbf x,\ell)^2\rho\,dA$. En particular, $I_x=\iint_Dy^2\rho\,dA$, $I_y=\iint_Dx^2\rho\,dA$ y, respecto del eje perpendicular a la placa por el origen, $I_0=\iint_D(x^2+y^2)\rho\,dA=I_x+I_y$.

Para un sólido $E$ con densidad $\rho(x,y,z)$ las fórmulas son las mismas con $\iiint_E\cdots dV$.

El centro de masa es el punto donde la placa se equilibra sobre la punta de un lápiz. El momento de inercia mide cuánto le cuesta girar: la energía de una placa que gira con velocidad angular $\omega$ alrededor de $\ell$ es $\tfrac12I_\ell\,\omega^2$, y como la distancia entra al cuadrado, la masa lejos del eje cuenta mucho más que la cercana.

**Ejemplo 7.18** (el centroide del lóbulo del Cerro Este). El lóbulo derecho del ocho, $x\ge0$, tiene área $\tfrac{4\sqrt2}{3}$. Su momento respecto del eje $y$ es

$$
M_y=\int_0^{\sqrt2}x\cdot2x\sqrt{2-x^2}\,dx=\frac\pi2
$$

(con $x=\sqrt2\sin t$ queda $8\int_0^{\pi/2}\sin^2t\cos^2t\,dt$). El centroide es $\bar x=\dfrac{\pi/2}{4\sqrt2/3}=\dfrac{3\sqrt2\,\pi}{16}\approx0{,}833$, $\bar y=0$ por simetría. El centro de la zona alta del Cerro Este no es la cumbre, en $x=1$, sino un punto unos 167 m más cerca del Paso.

**Ejemplo 7.19** (una placa rectangular que gira). Sea la placa $[-\tfrac a2,\tfrac a2]\times[-\tfrac b2,\tfrac b2]$ con densidad constante $\rho$ y masa $m=\rho ab$. Respecto del eje $y$, que pasa por el centro,

$$
I_y=\int_{-b/2}^{b/2}\int_{-a/2}^{a/2}x^2\rho\,dx\,dy=\rho\,b\,\frac{a^3}{12}=\frac{ma^2}{12}.
$$

Respecto del borde $x=-\tfrac a2$, la distancia es $x+\tfrac a2$ y la cuenta da $\tfrac{ma^2}{3}$: cuatro veces más. Una puerta, que gira por el borde, cuesta más de mover que si girara por el medio.

La diferencia, $\tfrac{ma^2}{3}-\tfrac{ma^2}{12}=m\left(\tfrac a2\right)^2$, es la masa por la distancia entre los ejes al cuadrado. No es casualidad.

**Teorema 7.20** (ejes paralelos, o de Steiner). Si $\ell_c$ pasa por el centro de masa de la lámina y $\ell$ es paralela a $\ell_c$ a distancia $d$, entonces

$$
I_\ell=I_{\ell_c}+m\,d^2 .\tag{7.7}
$$

**Demostración · [Teorema 7.20](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-steiner).** Pon el origen en el centro de masa, de modo que $\iint_D\mathbf x\,\rho\,dA=m(\bar x,\bar y)=\mathbf 0$. Sea $\mathbf n$ un vector unitario perpendicular a $\ell_c$; la distancia de $\mathbf x$ a $\ell_c$ es $|\mathbf x\cdot\mathbf n|$, y a $\ell$ es $|\mathbf x\cdot\mathbf n-d|$ (eligiendo el sentido de $\mathbf n$). Entonces

$$
I_\ell=\iint_D(\mathbf x\cdot\mathbf n-d)^2\rho\,dA=\iint_D(\mathbf x\cdot\mathbf n)^2\rho\,dA-2d\,\mathbf n\cdot\iint_D\mathbf x\,\rho\,dA+d^2\iint_D\rho\,dA .
$$

El primer término es $I_{\ell_c}$, el segundo es cero y el tercero es $md^2$. $\blacksquare$

∎

Entre todos los ejes paralelos, el que pasa por el centro de masa es el que menos cuesta girar. Al cambiar la **dirección** del eje, el momento también cambia, y lo hace según una forma cuadrática: los ejes del mínimo y del máximo son los autovectores de una matriz simétrica, el **tensor de inercia** ([teorema espectral](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)).

*Diagrama: **Centro de masa y ejes paralelos.** Una placa rectangular con su centro de masa (punto verde), un eje $\ell_c$ que pasa por él y un eje paralelo $\ell$ a distancia $d$. A la derecha, las cuentas: $I_{\ell_c}=ma^2/12$, $I_\ell=I_{\ell_c}+md^2$, y por el borde $ma^2/3$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-diagrama-10))

> **Laboratorio interactivo: Gira una lámina alrededor de distintos ejes y compara su momento de inercia**
>
> Elige la lámina, la dirección del eje y su distancia al centro de masa, y aprieta «Girar» para verla dar vueltas en 3D. Los puntos de la placa se colorean por su distancia al eje al cuadrado. La lectura da la masa, el centro de masa, el momento por el eje paralelo que pasa por el centro, el término $md^2$ y su suma, y los ejes de menor y mayor momento.
>
> Aleja el eje del centro de masa y mira crecer el término m·d². Cambia la dirección: hay un eje de menor momento y otro, perpendicular, de mayor momento.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#07-lab-5

> **En la práctica.** **Volúmenes de tierra y propiedades de masa.** Un **modelo digital de elevación** (*digital elevation model*, DEM), como el **SRTM** (*Shuttle Radar Topography Mission*, misión topográfica del radar del transbordador) de la NASA, guarda la altura del terreno en una cuadrícula de celdas de unos 30 m. Calcular el volumen de un cerro, de un embalse o de la tierra que hay que mover para una carretera es sumar altura por área celda por celda: una suma de Riemann en un rectángulo. Los **sistemas de información geográfica** (*geographic information systems*, SIG) lo traen hecho, como la herramienta «Raster surface volume» de QGIS (*Quantum GIS*), un SIG libre. En ingeniería mecánica, los programas de diseño asistido como FreeCAD calculan la masa, el centro de masa y el tensor de inercia de una pieza integrando sobre su sólido, y en Python `scipy.integrate.dblquad`, `tplquad` y `nquad` hacen integrales iteradas con límites variables. Cuando la dimensión pasa de cuatro o cinco, las cuadrículas se vuelven imposibles y se usa Monte Carlo.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Calcula $\iint_R(x+2y)\,dA$ con $R=[0,2]\times[0,1]$ en los dos órdenes.

**Pista.** Primero en $y$: $\int_0^1(x+2y)\,dy=x+1$.

**Solución.** $\int_0^2(x+1)\,dx=4$. En el otro orden, $\int_0^2(x+2y)\,dx=2+4y$ y $\int_0^1(2+4y)\,dy=4$.

**Ejercicio 7.2** ★☆☆. Estima $\iint_{[-1,1]^2}(x^2+y^2)\,dA$ con cuatro cuadrados y el centro de cada uno. Compara con el valor exacto.

**Pista.** En los cuatro centros $(\pm\tfrac12,\pm\tfrac12)$ la función vale lo mismo. Para el exacto, usa Fubini.

**Solución.** $4\cdot\tfrac12\cdot1=2$. El exacto es $\int_{-1}^1\int_{-1}^1(x^2+y^2)\,dy\,dx=\tfrac43+\tfrac43=\tfrac83\approx2{,}667$. Como la función es convexa, el centro subestima.

**Ejercicio 7.3** ★☆☆. Escribe la región entre $y=x^2$ y $y=x$ como tipo I y como tipo II, y calcula su área.

**Pista.** Las curvas se cortan en $x=0$ y $x=1$; entre ellas, $x^2\le x$.

**Solución.** Tipo I: $0\le x\le1$, $x^2\le y\le x$. Tipo II: $0\le y\le1$, $y\le x\le\sqrt y$. El área es $\int_0^1(x-x^2)\,dx=\tfrac16$, y en el otro orden $\int_0^1(\sqrt y-y)\,dy=\tfrac23-\tfrac12=\tfrac16$.

**Ejercicio 7.4** ★★☆. Calcula $\displaystyle\int_0^1\int_y^1\frac{\sin x}{x}\,dx\,dy$.

**Pista.** $\sin x/x$ no tiene primitiva elemental. Dibuja la región y cambia el orden.

**Solución.** La región es $0\le y\le x\le1$; en el otro orden, $0\le x\le1$, $0\le y\le x$. Entonces $\int_0^1\frac{\sin x}{x}\cdot x\,dx=\int_0^1\sin x\,dx=1-\cos1\approx0{,}4597$.

**Ejercicio 7.5** ★★☆. ¿Cuánta roca de la sierra está por encima de los 300 m? Calcula $\iint_D(h-3)\,dA$, con $D$ la región $h\ge3$.

**Pista.** Con $s(x)=|x|\sqrt{2-x^2}$, la integral interior es $\int_{-s}^{s}(s^2-y^2)\,dy=\tfrac43s^3$. Después usa la simetría y la sustitución $u=2-x^2$.

**Solución.** $h-3=s(x)^2-y^2$. El volumen es $2\int_0^{\sqrt2}\tfrac43x^3(2-x^2)^{3/2}\,dx$. Con $u=2-x^2$, $x^3\,dx=-\tfrac12(2-u)\,du$, y $\int_0^{\sqrt2}x^3(2-x^2)^{3/2}dx=\tfrac12\int_0^2(2-u)u^{3/2}du=\tfrac{16\sqrt2}{35}$. El volumen es $\tfrac83\cdot\tfrac{16\sqrt2}{35}=\tfrac{128\sqrt2}{105}\approx1{,}724$ km²·hm, unos $0{,}17$ km³: menos de la séptima parte de la roca sobre el cuadrado.

**Ejercicio 7.6** ★★☆. Halla el centro de masa del tetraedro $x,y,z\ge0$, $x+y+z\le1$ con densidad constante.

**Pista.** Por la simetría, las tres coordenadas son iguales. Calcula $\iiint_Ez\,dV$ con los límites del ejemplo.

**Solución.** $\iiint_Ez\,dV=\int_0^1\int_0^{1-x}\tfrac12(1-x-y)^2\,dy\,dx=\int_0^1\tfrac16(1-x)^3\,dx=\tfrac1{24}$. Dividido por el volumen $\tfrac16$ da $\bar z=\tfrac14$. El centro de masa es $(\tfrac14,\tfrac14,\tfrac14)$.

**Ejercicio 7.7** ★★☆. Calcula el área de la región limitada por $y=x$, $y=2x$ y $x=1$ como tipo I y como tipo II.

**Pista.** Como tipo II, separa $0\le y\le1$ de $1\le y\le2$.

**Solución.** Tipo I: $\int_0^1(2x-x)\,dx=\tfrac12$. Tipo II: $\int_0^1\left(y-\tfrac y2\right)dy+\int_1^2\left(1-\tfrac y2\right)dy=\tfrac14+\tfrac14=\tfrac12$.

**Ejercicio 7.8** ★★★. Prueba que, para $f(x,y)=\dfrac{x^2-y^2}{(x^2+y^2)^2}$ en $(0,1]^2$, $\int_0^1\int_0^1f\,dy\,dx=\dfrac\pi4$ y $\int_0^1\int_0^1f\,dx\,dy=-\dfrac\pi4$. ¿Por qué no contradice al [Teorema 7.9](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html#cv07-fubini)?

**Pista.** $\dfrac{\partial}{\partial y}\dfrac{y}{x^2+y^2}=\dfrac{x^2-y^2}{(x^2+y^2)^2}$.

**Solución.** Para $x>0$ fijo, $\int_0^1f\,dy=\left[\tfrac{y}{x^2+y^2}\right]_0^1=\tfrac1{1+x^2}$, y $\int_0^1\tfrac{dx}{1+x^2}=\tfrac\pi4$. Como $f(y,x)=-f(x,y)$, el otro orden da $-\tfrac\pi4$. El teorema pide $f$ continua en el rectángulo cerrado; esta $f$ no es acotada cerca de $(0,0)$ (sobre el eje $x$ vale $1/x^2$), así que no es integrable y Fubini no se aplica.

**Ejercicio 7.9** ★★★. Prueba el teorema del valor medio para integrales dobles: si $f$ es continua en el rectángulo $R$, existe $\mathbf p\in R$ con $\iint_Rf\,dA=f(\mathbf p)\,\text{área}(R)$.

**Pista.** $f$ alcanza un mínimo $m$ y un máximo $M$ en $R$. Une los dos puntos con un segmento, que queda dentro de $R$, y usa el valor intermedio sobre él.

**Solución.** Por la monotonía, $m\,\text{área}(R)\le\iint_Rf\le M\,\text{área}(R)$, así que $\mu=\iint_Rf/\text{área}(R)$ está entre $m=f(\mathbf a)$ y $M=f(\mathbf b)$. La función $g(t)=f(\mathbf a+t(\mathbf b-\mathbf a))$ es continua en $[0,1]$ (el segmento está en $R$, que es convexo) con $g(0)=m$ y $g(1)=M$; por el valor intermedio hay $t_0$ con $g(t_0)=\mu$. Sirve $\mathbf p=\mathbf a+t_0(\mathbf b-\mathbf a)$.

**Ejercicio 7.10** ★★★. Calcula el momento de inercia del disco unidad con densidad $1$ respecto de un diámetro y respecto de una recta tangente.

**Pista.** Respecto del eje $x$, $I_x=\int_{-1}^1\int_{-\sqrt{1-x^2}}^{\sqrt{1-x^2}}y^2\,dy\,dx$; con $x=\sin t$, $\int_{-1}^1(1-x^2)^{3/2}dx=\tfrac{3\pi}8$. Para la tangente, Steiner.

**Solución.** $I_x=\int_{-1}^1\tfrac23(1-x^2)^{3/2}\,dx=\tfrac23\cdot\tfrac{3\pi}8=\tfrac\pi4$. La masa es $\pi$ y la tangente está a distancia $1$ del centro: $I=\tfrac\pi4+\pi=\tfrac{5\pi}4$.

## Con la IA

### Prompt para la IA: Revisar mis límites

```
Voy a poner los límites de integración de varias regiones del plano en los dos órdenes. No me des la respuesta: para cada región, pídeme primero el dibujo con sus curvas y sus puntos de corte, revisa si mis franjas verticales y horizontales son correctas y si me olvidé de partir la región. Empieza con la región entre $y=x^2-1$ y $y=1-x^2$, y después la limitada por $x=y^2$ y $x=2-y^2$.
```

### Prompt para la IA: Masas y centros de masa en la vida real

```
Dame tres objetos reales (una pieza mecánica, una presa, una placa con un agujero) y pídeme que los modele como una lámina o un sólido, que elija la densidad, que escriba la integral de la masa y la del centro de masa con sus límites, y que diga en qué orden conviene integrar. Corrígeme cada paso antes de seguir con el siguiente.
```

## La idea clave

Una integral múltiple se calcula como integrales simples anidadas, y elegir el orden puede ser todo el problema. Se define como en una variable: se parte el rectángulo o la caja, se toma la altura más baja y la más alta de cada celda, y si entre todas las sumas queda un único número, esa es la integral. Las continuas se dejan integrar, y también las que solo saltan sobre curvas. El teorema de Fubini la convierte en rebanadas: el área de cada rebanada es una integral simple, y el volumen es la integral de esas áreas. En regiones curvas, las franjas verticales u horizontales dan los límites, y cambiar de franjas puede destrabar una integral, como $e^{y^2}$ en el triángulo. La sierra de los Dos Cerros tiene $188/15\approx12{,}533$ km²·hm de roca sobre el cuadrado $[-1,1]^2$, y su zona por encima de los 300 m mide $8\sqrt2/3\approx3{,}771$ km².

## Pruébate

### Pruébate

- **¿Qué representa $\iint_Rf\,dA$ si $f\ge0$?**
  Respuesta: El volumen del sólido entre el rectángulo $R$ y la gráfica de $f$.
- **¿Por qué el error de la maqueta de columnas se divide por casi cuatro al duplicar $n$?**
  Respuesta: Porque, con el centro de cada celda como punto de muestra, el error baja como $1/n^2$, igual que el punto medio en una variable.
- **¿Qué dos cosas usa la demostración de Fubini?**
  Respuesta: Que $f$ es integrable en el rectángulo y que cada rebanada $A(x)=\int f(x,y)\,dy$ existe.
- **¿Por qué el ocho $h\ge3$ es de tipo I en un solo trozo pero no de tipo II?**
  Respuesta: Porque cada recta vertical lo corta en un segmento, y cada recta horizontal con $|y|<1$ lo corta en dos, uno por cerro.
- **¿Cómo se destraba $\int_0^1\int_x^1e^{y^2}dy\,dx$?**
  Respuesta: Cambiando el orden: en franjas horizontales la interior da $ye^{y^2}$ y el resultado es $(e-1)/2$.
- **¿Qué dice el teorema de ejes paralelos?**
  Respuesta: Que $I_\ell=I_{\ell_c}+md^2$: el momento por un eje es el del eje paralelo por el centro de masa más la masa por la distancia al cuadrado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la medida de Jordan y por qué hay conjuntos acotados del plano que no tienen área en ese sentido?
   Pista: busca «Jordan measure non-measurable set boundary».
2. ¿Por qué $e^{y^2}$ y $\sin x/x$ no tienen primitiva elemental, y cómo se demuestra?
   Pista: busca «Liouville theorem elementary antiderivative».
3. ¿Qué resolución tienen los modelos digitales de elevación SRTM y qué es un segundo de arco en el terreno?
   Pista: busca «SRTM 1 arc-second resolution meters».
4. ¿Qué es el tensor de inercia de un sólido y qué son sus ejes principales?
   Pista: busca «inertia tensor principal axes».
5. ¿Por qué las reglas de cuadratura en cuadrícula se vuelven impracticables en dimensión alta?
   Pista: busca «curse of dimensionality numerical integration».

## Para saber más

### Para saber más

- [Double Integrals over Rectangular Regions (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/5-1-double-integrals-over-rectangular-regions) · sumas de Riemann, Fubini y ejemplos, en inglés
- [Double Integrals over General Regions (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/5-2-double-integrals-over-general-regions) · regiones de tipo I y II y cambio de orden, en inglés
- [Double Integrals (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/DoubleIntegrals.aspx) · ejemplos resueltos de integrales dobles, en inglés
- [Fubini's theorem](https://en.wikipedia.org/wiki/Fubini%27s_theorem) · historia, versiones y contraejemplos, en inglés
- [scipy.integrate.dblquad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.dblquad.html) · la integral doble numérica que usa la práctica, en inglés

---

# Cambio de variables: polares, cilíndricas y esféricas

*El sendero del mirador da la vuelta a la sierra de los Dos Cerros por una circunferencia. Cuánta roca hay dentro de ese círculo es una integral doble, y en cartesianas sus límites llevan raíces cuadradas. En coordenadas polares el círculo se vuelve un rectángulo, pero las celdas de la cuadrícula ya no miden lo mismo: las de afuera son más grandes. El factor que corrige esa diferencia es el determinante jacobiano. Este capítulo lo presenta como el precio de cambio entre áreas, lo usa en polares, cilíndricas y esféricas, calcula con él la integral de Gauss, enuncia el cambio de variables general, extiende las integrales múltiples a regiones no acotadas y termina con la regla de Leibniz para derivar bajo el signo integral.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El determinante jacobiano mide cuánto se estira el área

En el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html) la sierra de los Dos Cerros, con relieve $h(x,y)=4-(x^2-1)^2-y^2$ ($x$, $y$ en km y $h$ en hectómetros), se integró sobre el cuadrado $[-1,1]\times[-1,1]$. Ahora la pregunta es otra: ¿cuánta roca hay sobre el disco que encierra el **sendero del mirador**, la circunferencia $x^2+y^2=1$ que pasa por las dos cumbres? Con Fubini hay que escribir

$$
\int_{-1}^{1}\int_{-\sqrt{1-x^2}}^{\sqrt{1-x^2}}h(x,y)\,dy\,dx,
$$

y las raíces cuadradas en los límites ensucian cada paso. Si se describe el disco con la distancia al centro $r$ y el ángulo $\theta$, el disco es simplemente $0\le r\le1$, $0\le\theta\le2\pi$: un rectángulo en el plano $(r,\theta)$. El precio es que el área no se transporta igual de un plano al otro.

> **Imagínalo así.** Piensa en una pizza cortada en anillos y en porciones. Todas las piezas tienen el mismo ancho en el radio y el mismo ángulo, pero las de la orilla son mucho más grandes que las del centro. Si alguien te dijera «cada pieza vale lo mismo» se equivocaría: una pieza de la orilla pesa más, en proporción a su distancia al centro. Al cambiar de coordenadas pasa lo mismo: un rectángulo chico del plano $(r,\theta)$ se convierte en una pieza cuyo tamaño depende de dónde está, y hay que multiplicar por un factor de conversión. Ese factor es el jacobiano.

Primero el caso lineal, que ya se conoce de Álgebra lineal: una transformación lineal $T(\mathbf u)=A\mathbf u$ del plano lleva el cuadrado unidad al paralelogramo generado por las columnas de $A$, cuya área es $|\det A|$ ([determinantes como área](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)).

**Proposición 8.1** (una transformación lineal multiplica áreas por |det A|). Si $A$ es una matriz $2\times2$ y $S$ es un rectángulo, el área de $A(S)$ es $|\det A|$ por el área de $S$. Lo mismo vale para toda región $S$ con área, y en $\mathbb R^3$ para volúmenes.

**Demostración · [Proposición 8.1](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-lineal).** Un rectángulo $S=[a,a+h]\times[b,b+k]$ es $\mathbf p+[0,h]\times[0,k]$, y $A(S)=A\mathbf p+$ el paralelogramo de lados $hA\mathbf e_1$ y $kA\mathbf e_2$. El área de ese paralelogramo es $|\det(hA\mathbf e_1,kA\mathbf e_2)|=hk\,|\det A|$. Para una región general, se encierra $S$ entre uniones de rectángulos de la cuadrícula cuyas áreas difieren en menos de $\varepsilon$ (eso significa que $S$ tenga área, [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)); sus imágenes son uniones de paralelogramos que no se solapan y encierran $A(S)$, con áreas que difieren en menos de $|\det A|\,\varepsilon$. $\blacksquare$

∎

Una transformación que no es lineal, $T(u,v)=(x(u,v),y(u,v))$, se parece de cerca a una lineal: eso es ser diferenciable ([capítulo 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html)). Cerca de $(u_0,v_0)$,

$$
T(u_0+\Delta u,v_0+\Delta v)\approx T(u_0,v_0)+DT(u_0,v_0)\begin{pmatrix}\Delta u\\\Delta v\end{pmatrix},
$$

con la matriz jacobiana $DT$. Un rectangulito de lados $\Delta u$ y $\Delta v$ se convierte, casi, en el paralelogramo de lados $T_u\,\Delta u$ y $T_v\,\Delta v$, y su área es casi $|\det DT|\,\Delta u\,\Delta v$.

**Definición 8.2** (determinante jacobiano). Si $T(u,v)=(x(u,v),y(u,v))$ es diferenciable, su **determinante jacobiano** (*Jacobian determinant*) es

$$
\frac{\partial(x,y)}{\partial(u,v)}=\det\begin{pmatrix}x_u&x_v\\y_u&y_v\end{pmatrix}=x_uy_v-x_vy_u .
$$

En tres variables, $\dfrac{\partial(x,y,z)}{\partial(u,v,w)}$ es el determinante de la matriz $3\times3$ de las derivadas parciales.

El valor absoluto del jacobiano es el **factor local de área**: cuánto se estira (si es mayor que 1) o se encoge (si es menor) un área muy chica alrededor de cada punto. Su signo dice si $T$ conserva la orientación (positivo) o la invierte, como un espejo (negativo). Donde se anula, $T$ aplasta los rectangulitos sobre segmentos, y el teorema de la función inversa del [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) deja de garantizar que $T$ se pueda deshacer.

*Diagrama: **El cuadradito y su paralelogramo.** A la izquierda, un rectangulito de lados $\Delta u$ y $\Delta v$ en el plano $(u,v)$. A la derecha, su imagen por $T$, una pieza curva, y el paralelogramo tangente de lados $T_u\,\Delta u$ (rosa) y $T_v\,\Delta v$ (verde), que la aproxima. Su área es $|\det DT|\,\Delta u\,\Delta v$: el jacobiano es la razón entre las dos áreas.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-1))

**Ejemplo 8.3** (el jacobiano de las polares). Con $x=r\cos\theta$, $y=r\sin\theta$:

$$
\frac{\partial(x,y)}{\partial(r,\theta)}=\det\begin{pmatrix}\cos\theta&-r\sin\theta\\\sin\theta&r\cos\theta\end{pmatrix}=r\cos^2\theta+r\sin^2\theta=r .
$$

El factor de área es $r$: la pizza en fórmula. En el origen ($r=0$) se anula, porque todo el segmento $r=0$ del plano $(r,\theta)$ va a parar a un solo punto.

Si $T$ tiene inversa diferenciable, la regla de la cadena del [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) da $DT^{-1}=(DT)^{-1}$, y por lo tanto

$$
\frac{\partial(u,v)}{\partial(x,y)}=\frac{1}{\dfrac{\partial(x,y)}{\partial(u,v)}} .\tag{8.1}
$$

Es útil cuando la sustitución viene dada al revés, con $u$ y $v$ en función de $x$ e $y$.

## Coordenadas polares

**Definición 8.4** (coordenadas polares). Las **coordenadas polares** (*polar coordinates*) de un punto $(x,y)$ son su distancia al origen $r\ge0$ y el ángulo $\theta$ que forma con el eje $x$ positivo:

$$
x=r\cos\theta,\qquad y=r\sin\theta,\qquad r^2=x^2+y^2 .
$$

Una **región polar** es $D=\{(r\cos\theta,r\sin\theta):\alpha\le\theta\le\beta,\ g_1(\theta)\le r\le g_2(\theta)\}$, con $0\le\beta-\alpha\le2\pi$.

El rectangulito $[r,r+\Delta r]\times[\theta,\theta+\Delta\theta]$ se convierte en una pieza de anillo. Su área exacta es la diferencia de dos sectores circulares:

$$
\frac{(r+\Delta r)^2-r^2}{2}\,\Delta\theta=\Bigl(r+\frac{\Delta r}{2}\Bigr)\Delta r\,\Delta\theta .\tag{8.2}
$$

Es exactamente el radio medio por $\Delta r\,\Delta\theta$, el jacobiano $r$ evaluado en el centro de la celda. Con eso, las sumas de Riemann sobre la cuadrícula polar convergen a la integral con el factor $r$.

**Teorema 8.5** (integral doble en polares). Si $f$ es continua en la región polar $D$, con $g_1$ y $g_2$ continuas,

$$
\iint_Df\,dA=\int_\alpha^\beta\int_{g_1(\theta)}^{g_2(\theta)}f(r\cos\theta,r\sin\theta)\,r\,dr\,d\theta .\tag{8.3}
$$

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-tpolar).** Se hace para el rectángulo polar $g_1=a$, $g_2=b$; el caso general es igual, con la región extendida por cero como en el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html). Se parte $[a,b]\times[\alpha,\beta]$ en celdas de lados $\Delta r_i$ y $\Delta\theta_j$; sus imágenes son piezas de anillo $D_{ij}$ que cubren $D$ sin solaparse (salvo bordes, de área cero). En cada pieza se toma el punto $(\bar r_i\cos\bar\theta_j,\bar r_i\sin\bar\theta_j)$, con $\bar r_i$ el radio medio. Por [(8.2)](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#eq:cv08-celda), el área de $D_{ij}$ es exactamente $\bar r_i\,\Delta r_i\,\Delta\theta_j$, así que

$$
\sum_{i,j}f(\bar r_i\cos\bar\theta_j,\bar r_i\sin\bar\theta_j)\,\text{área}(D_{ij})=\sum_{i,j}f(\bar r_i\cos\bar\theta_j,\bar r_i\sin\bar\theta_j)\,\bar r_i\,\Delta r_i\,\Delta\theta_j .
$$

El lado izquierdo es una suma de Riemann de $\iint_Df\,dA$ para una partición de $D$ en piezas de diámetro pequeño, y el derecho es una suma de Riemann de la función continua $f(r\cos\theta,r\sin\theta)\,r$ en el rectángulo. Al refinar, por la continuidad uniforme de $f$ en el compacto $D$, el izquierdo tiende a $\iint_Df\,dA$ y el derecho, por Fubini, a la integral iterada. $\blacksquare$

∎

*Diagrama: **La celda polar.** A la izquierda, la cuadrícula del plano $(r,\theta)$: todas las celdas iguales. A la derecha, su imagen en el plano $(x,y)$: anillos y porciones. La celda resaltada tiene lados $\Delta r$ (radial) y $r\,\Delta\theta$ (el arco), y su área es $r\,\Delta r\,\Delta\theta$, exacta si $r$ es el radio medio. Las celdas de afuera son más grandes en proporción a $r$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-2))

> **Laboratorio interactivo: Una cuadrícula polar se lleva a un rectángulo: mira cómo el área de cada celda crece con r**
>
> Elige cuántos anillos y cuántas porciones tiene la cuadrícula, y mueve los deslizadores del anillo y de la porción para elegir una celda. A la izquierda (arriba en el celular), el rectángulo del plano $(r,\theta)$, donde todas las celdas miden $\Delta r\,\Delta\theta$; a la derecha, su imagen en el plano $(x,y)$, con las celdas coloreadas según su área. La lectura compara el área exacta de la celda elegida con $r\,\Delta r\,\Delta\theta$, evaluado en el radio medio, en el de adentro y en el de afuera.
>
> Mueve la celda elegida del centro hacia la orilla: en el plano (r, θ) no cambia de tamaño, en el plano (x, y) crece en proporción a su radio medio.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-lab-1

**Ejemplo 8.6** (la roca dentro del sendero del mirador). Con $x=r\cos\theta$, $y=r\sin\theta$, el relieve es $h=3+2x^2-y^2-x^4=3+2r^2\cos^2\theta-r^2\sin^2\theta-r^4\cos^4\theta$. Como $\int_0^{2\pi}\cos^2\theta\,d\theta=\int_0^{2\pi}\sin^2\theta\,d\theta=\pi$ e $\int_0^{2\pi}\cos^4\theta\,d\theta=\frac{3\pi}{4}$,

$$
\iint_{x^2+y^2\le1}h\,dA=\int_0^1\Bigl(6\pi r+2\pi r^3-\pi r^3-\tfrac{3\pi}{4}r^5\Bigr)dr=3\pi+\frac{\pi}{2}-\frac{\pi}{4}-\frac{\pi}{8}=\frac{25\pi}{8}\approx9{,}817\ \text{km}^2\cdot\text{hm}.
$$

Como 1 km²·hm son $10^8$ m³, dentro del sendero hay unos $0{,}98$ km³ de sierra sobre el nivel cero. El disco (área $\pi\approx3{,}14$) es más chico que el cuadrado del capítulo 7 (área 4), y por eso le toca menos que los $188/15\approx12{,}533$ de allí. La altura media dentro del sendero es $\frac{25\pi/8}{\pi}=\frac{25}{8}=3{,}125$ hm.

Las polares convienen cuando la región tiene círculos, anillos o sectores en su borde, o cuando la función depende de $x^2+y^2$. No convienen para un rectángulo: sus lados en polares son $r=a/\cos\theta$, más feos que en cartesianas.

*Diagrama: **Qué coordenadas elegir.** Un diagrama de decisión. Si la región o la función tienen simetría alrededor de un punto en el plano ($x^2+y^2$, discos, sectores), polares. En el espacio, simetría alrededor de un eje (cilindros, paraboloides de revolución), cilíndricas; alrededor de un punto (bolas, conos con vértice en el centro), esféricas. Si el borde está formado por dos pares de rectas paralelas, una sustitución lineal que lleve el paralelogramo a un rectángulo. Si nada de eso, cartesianas y Fubini.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-3))

## La integral de Gauss: ∫ e^(−x²) dx = √π

La función $e^{-x^2}$, la **campana de Gauss** (*Gaussian*), no tiene primitiva elemental ([técnicas de integración](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)): no hay fórmula con funciones conocidas cuya derivada sea $e^{-x^2}$. Aun así, su integral sobre toda la recta se calcula exactamente, con un truco que pasa por dos dimensiones. Abraham de Moivre encontró integrales de este tipo en 1733 y Gauss publicó el valor en 1809; la idea de elevar al cuadrado y pasar a polares se remonta a Poisson.

La idea: el cuadrado de la integral es una integral doble de $e^{-x^2}e^{-y^2}=e^{-(x^2+y^2)}$, que en polares es una campana girada alrededor del eje $z$, y ahí el factor $r$ del jacobiano aporta justo la derivada de $-r^2/2$ que faltaba.

**Teorema 8.7** (integral de Gauss)

$$
\int_{-\infty}^{\infty}e^{-x^2}\,dx=\sqrt\pi .\tag{8.4}
$$

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-gauss).** La integral impropia converge, porque $0<e^{-x^2}\le e^{1-2|x|}$ (equivale a $(|x|-1)^2\ge0$). Sea $I(R)=\int_{-R}^Re^{-x^2}dx$, creciente en $R$ y con límite $I$. Sea $Q_R=[-R,R]^2$ y $D_R$ el disco de radio $R$. Por Fubini, como el integrando se separa,

$$
\iint_{Q_R}e^{-(x^2+y^2)}dA=\int_{-R}^Re^{-x^2}dx\int_{-R}^Re^{-y^2}dy=I(R)^2 .
$$

Por [(8.3)](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#eq:cv08-polar), para cualquier radio $\varrho$,

$$
\iint_{D_\varrho}e^{-(x^2+y^2)}dA=\int_0^{2\pi}\int_0^{\varrho}e^{-r^2}\,r\,dr\,d\theta=2\pi\Bigl[-\tfrac12e^{-r^2}\Bigr]_0^{\varrho}=\pi\bigl(1-e^{-\varrho^2}\bigr).
$$

El disco $D_R$ está dentro del cuadrado $Q_R$, que está dentro del disco $D_{R\sqrt2}$. Como el integrando es positivo,

$$
\pi\bigl(1-e^{-R^2}\bigr)\le I(R)^2\le\pi\bigl(1-e^{-2R^2}\bigr).
$$

Cuando $R\to\infty$, los dos extremos tienden a $\pi$, así que $I^2=\pi$, y como $I>0$, $I=\sqrt\pi$. $\blacksquare$

∎

*Diagrama: **El sándwich de Gauss.** El disco de radio $R$ (verde) cabe en el cuadrado $[-R,R]^2$ (azul), que cabe en el disco de radio $R\sqrt2$ (naranja). La integral de $e^{-(x^2+y^2)}$ en el cuadrado es el cuadrado de la integral de una variable; en los discos se calcula en polares. Las tres cantidades aparecen a la derecha para $R=1$: $1{,}986\le2{,}231\le2{,}716$, y para $R=2$ ya están las tres a menos de $0{,}06$ de $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-4))

> **Laboratorio interactivo: El truco de Gauss: eleva la integral al cuadrado y mira la campana girar en coordenadas polares**
>
> El perfil $z=e^{-x^2}$ está dibujado en el plano $xz$. Mueve «Barrido» (o pulsa «Girar el perfil») y mira el perfil dar la vuelta alrededor del eje $z$ hasta formar la campana $z=e^{-(x^2+y^2)}$. Con el deslizador $R$ cambias el disco y el cuadrado sobre los que se integra. La lectura da las tres integrales del sándwich, la integral de una variable en $[-R,R]$ y su cuadrado. Arrastra sobre la figura para girar la vista.
>
> Arrastra sobre la figura para girar la vista (o usa el deslizador «Girar la vista»). Con R = 2 los tres números del sándwich ya casi coinciden con π. La altura se dibuja ampliada 2 veces.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-lab-2

Dividiendo por $\sqrt{2\pi}$ y cambiando $x$ por $x/\sqrt2$ sale que $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$ integra 1: es la densidad de la **distribución normal** (*normal distribution*), que se estudia en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html). Sin el teorema de Gauss no se sabría con qué constante normalizarla.

## Coordenadas cilíndricas y esféricas

En el espacio hay dos generalizaciones de las polares, según la simetría del sólido.

**Definición 8.8** (coordenadas cilíndricas). Las **coordenadas cilíndricas** (*cylindrical coordinates*) $(r,\theta,z)$ son las polares en el plano $xy$ más la altura:

$$
x=r\cos\theta,\qquad y=r\sin\theta,\qquad z=z,\qquad \frac{\partial(x,y,z)}{\partial(r,\theta,z)}=r,\qquad dV=r\,dr\,d\theta\,dz .
$$

El jacobiano es el mismo $r$ de las polares, porque la matriz $3\times3$ tiene un 1 en la esquina de $z$ y ceros en el resto de su fila y su columna. El ladrillo cilíndrico tiene lados $\Delta r$, $r\,\Delta\theta$ y $\Delta z$.

*Diagrama: **Coordenadas cilíndricas.** El punto $P$ se ubica con la distancia $r$ al eje $z$, el ángulo $\theta$ de su sombra en el plano $xy$ y la altura $z$. A la derecha, el ladrillo cilíndrico, con lados $\Delta r$, $r\,\Delta\theta$ y $\Delta z$: volumen $r\,\Delta r\,\Delta\theta\,\Delta z$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-5))

**Ejemplo 8.9** (el vaso parabólico). El sólido entre el paraboloide $z=x^2+y^2$ y el plano $z=4$ es, en cilíndricas, $0\le\theta\le2\pi$, $0\le r\le2$, $r^2\le z\le4$. Su volumen es

$$
\int_0^{2\pi}\int_0^2\int_{r^2}^4r\,dz\,dr\,d\theta=2\pi\int_0^2(4r-r^3)\,dr=2\pi(8-4)=8\pi .
$$

Es la mitad del cilindro de radio 2 y altura 4, que mide $16\pi$; Arquímedes ya conocía esta relación para el paraboloide de revolución.

**Definición 8.10** (coordenadas esféricas). Las **coordenadas esféricas** (*spherical coordinates*) $(\rho,\theta,\varphi)$ de un punto son su distancia al origen $\rho\ge0$, el ángulo $\theta$ de su sombra en el plano $xy$ (el mismo de las cilíndricas) y el ángulo $\varphi\in[0,\pi]$ que forma con el eje $z$ positivo:

$$
x=\rho\sin\varphi\cos\theta,\qquad y=\rho\sin\varphi\sin\theta,\qquad z=\rho\cos\varphi .
$$

$\varphi=0$ es el polo norte, $\varphi=\pi/2$ el ecuador y $\varphi=\pi$ el polo sur. Es la parametrización de la esfera del [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html), con el radio $\rho$ como tercera variable. En geografía se usa la latitud, que es $\pi/2-\varphi$; muchos textos de física intercambian los nombres de $\theta$ y $\varphi$, así que conviene mirar siempre cuál es cuál.

**Proposición 8.11** (el jacobiano de las esféricas)

$$
\frac{\partial(x,y,z)}{\partial(\rho,\theta,\varphi)}=-\rho^2\sin\varphi,\qquad dV=\rho^2\sin\varphi\,d\rho\,d\theta\,d\varphi .
$$

**Demostración · [Proposición 8.11](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-jac-esf).** La matriz de derivadas, con columnas $\rho$, $\theta$, $\varphi$, es

$$
\begin{pmatrix}\sin\varphi\cos\theta&-\rho\sin\varphi\sin\theta&\rho\cos\varphi\cos\theta\\\sin\varphi\sin\theta&\rho\sin\varphi\cos\theta&\rho\cos\varphi\sin\theta\\\cos\varphi&0&-\rho\sin\varphi\end{pmatrix}.
$$

Desarrollando por la última fila: $\cos\varphi\,(-\rho^2\sin\varphi\cos\varphi)$ (el menor de la esquina da $-\rho^2\sin\varphi\cos\varphi\sin^2\theta-\rho^2\sin\varphi\cos\varphi\cos^2\theta$) más $(-\rho\sin\varphi)(\rho\sin^2\varphi)$ (el menor de las dos primeras columnas vale $\rho\sin^2\varphi$). La suma es $-\rho^2\sin\varphi(\cos^2\varphi+\sin^2\varphi)=-\rho^2\sin\varphi$. El signo menos solo dice que el orden $(\rho,\theta,\varphi)$ invierte la orientación; el factor de volumen es su valor absoluto, $\rho^2\sin\varphi$, porque $\sin\varphi\ge0$ en $[0,\pi]$. $\blacksquare$

∎

Se ve también sin determinantes: el ladrillo esférico tiene un lado $\Delta\rho$ en la dirección radial, un arco $\rho\,\Delta\varphi$ sobre un meridiano y un arco $\rho\sin\varphi\,\Delta\theta$ sobre un paralelo, cuyo radio es $\rho\sin\varphi$. Los tres lados son perpendiculares, y su producto es el volumen.

*Diagrama: **Coordenadas esféricas y su ladrillo.** El punto $P$ a distancia $\rho$ del origen, con el ángulo $\varphi$ medido desde el eje $z$ y el ángulo $\theta$ de su sombra en el plano $xy$. A la derecha, el ladrillo esférico con sus tres lados: $\Delta\rho$ (radial), $\rho\,\Delta\varphi$ (sobre el meridiano) y $\rho\sin\varphi\,\Delta\theta$ (sobre el paralelo, de radio $\rho\sin\varphi$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-6))

> **Laboratorio interactivo: Mueve ρ, θ y φ y mira el punto y el ladrillo esférico de volumen ρ² sen φ dρ dθ dφ**
>
> Mueve $\rho$, $\theta$ y $\varphi$ y mira el punto recorrer el espacio, con su sombra en el plano $xy$ y los dos ángulos marcados. Con los tamaños $\Delta\rho$, $\Delta\theta$ y $\Delta\varphi$ cambias el ladrillo esférico que sale del punto. La lectura compara su volumen exacto con la aproximación $\rho^2\sin\varphi\,\Delta\rho\,\Delta\theta\,\Delta\varphi$. Lleva $\varphi$ cerca de 0 o de $\pi$ y mira el ladrillo afinarse en los polos. Arrastra sobre la figura para girar la vista.
>
> Arrastra sobre la figura para girar la vista (o usa el deslizador «Girar la vista»). Lleva φ a 0 o a 175° y mira el ladrillo volverse una cuña delgada junto al eje: ahí sen φ es casi cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-lab-3

**Ejemplo 8.12** (volumen de la bola). La bola de radio $R$ es $0\le\rho\le R$, $0\le\theta\le2\pi$, $0\le\varphi\le\pi$:

$$
\int_0^{2\pi}\int_0^{\pi}\int_0^R\rho^2\sin\varphi\,d\rho\,d\varphi\,d\theta=2\pi\cdot2\cdot\frac{R^3}{3}=\frac43\pi R^3 .
$$

Con la misma cuenta, $\iiint_{\text{bola}}(x^2+y^2+z^2)\,dV=2\pi\cdot2\cdot\frac{R^5}{5}=\frac{4\pi R^5}{5}$. Por simetría, la integral de $x^2+y^2$ es dos tercios de eso, y el momento de inercia de una bola maciza homogénea de masa $m$ respecto de un diámetro resulta $\frac25mR^2$ ([momentos de inercia en el capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)).

**Ejemplo 8.13** (el cono de helado). El sólido dentro de la esfera $\rho=1$ y dentro del cono $\varphi\le\pi/4$ (el cono $z=\sqrt{x^2+y^2}$) tiene volumen

$$
\int_0^{2\pi}\int_0^{\pi/4}\int_0^1\rho^2\sin\varphi\,d\rho\,d\varphi\,d\theta=2\pi\cdot\Bigl(1-\frac{\sqrt2}{2}\Bigr)\cdot\frac13=\frac{2\pi}{3}\Bigl(1-\frac{\sqrt2}{2}\Bigr)\approx0{,}613 .
$$

En cartesianas, con la esfera arriba y el cono abajo, hacían falta raíces en dos niveles de límites.

## El cambio de variables general

Las polares, las cilíndricas y las esféricas son casos de un solo teorema.

**Teorema 8.14** (cambio de variables). Sean $D^*$ y $D$ regiones acotadas de $\mathbb R^n$ con frontera de contenido cero y $T:D^*\to D$ una función de clase $C^1$ en un abierto que contiene a $D^*$, biyectiva en el interior de $D^*$ y con $\det DT\ne0$ allí. Si $f$ es continua en $D$,

$$
\iint_Df(x,y)\,dx\,dy=\iint_{D^*}f\bigl(T(u,v)\bigr)\,\Bigl|\frac{\partial(x,y)}{\partial(u,v)}\Bigr|\,du\,dv ,\tag{8.5}
$$

y lo mismo en $\mathbb R^3$ con $\Bigl|\dfrac{\partial(x,y,z)}{\partial(u,v,w)}\Bigr|$.

Que la biyectividad y el jacobiano no nulo solo se pidan en el interior permite usar las polares, que en el borde $r=0$ y en $\theta=2\pi$ no cumplen ninguna de las dos cosas: lo que pasa en un conjunto de contenido cero no cambia la integral.

**La idea de la demostración.** Se parte $D^*$ en una cuadrícula de rectangulitos $R_{ij}$; sus imágenes $T(R_{ij})$ parten $D$ en piezas curvas. Por la diferenciabilidad, cada $T(R_{ij})$ es casi el paralelogramo $DT(\mathbf u_{ij})(R_{ij})$, cuya área es $|\det DT(\mathbf u_{ij})|\,\text{área}(R_{ij})$ por la [Proposición 8.1](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-lineal). Entonces

$$
\iint_Df\,dA\approx\sum_{i,j}f\bigl(T(\mathbf u_{ij})\bigr)\,\text{área}\bigl(T(R_{ij})\bigr)\approx\sum_{i,j}f\bigl(T(\mathbf u_{ij})\bigr)\,|\det DT(\mathbf u_{ij})|\,\text{área}(R_{ij}),
$$

y la última es una suma de Riemann de la integral de la derecha de [(8.5)](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#eq:cv08-cambio). La parte difícil, que se omite aquí, es probar que los errores de la segunda aproximación, uno por celda, suman algo que tiende a cero: hace falta que el error de la aproximación lineal sea pequeño **uniformemente** en todas las celdas, lo que usa la continuidad uniforme de $DT$ en un compacto, y controlar las celdas que tocan el borde. La demostración completa se suele hacer probando primero el caso lineal, después el de transformaciones que cambian una sola coordenada, y escribiendo $T$ localmente como composición de esas, o bien con la teoría de la medida ([Teoría de la medida](https://aaramirez.github.io/medida/)).

*Diagrama: **La idea de la demostración.** A la izquierda, $D^*$ partida en rectangulitos iguales. Al centro, sus imágenes por $T$: piezas curvas de tamaños distintos, que parten $D$. A la derecha, una pieza ampliada junto a su paralelogramo tangente, de área $|J|\,\Delta u\,\Delta v$. La integral sobre $D$ es la suma de $f$ por el área de cada pieza, y cada área se reemplaza por $|J|\,\Delta u\,\Delta v$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-7))

**Ejemplo 8.15** (un paralelogramo que se vuelve rectángulo). Sea $D$ el paralelogramo limitado por las rectas $x+y=0$, $x+y=2$, $x-2y=0$ y $x-2y=3$, y la integral $\iint_D(x+y)(x-2y)\,dA$. Los bordes piden la sustitución $u=x+y$, $v=x-2y$, que lleva $D$ al rectángulo $[0,2]\times[0,3]$. La sustitución viene dada al revés, así que se usa [(8.1)](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#eq:cv08-inverso):

$$
\frac{\partial(u,v)}{\partial(x,y)}=\det\begin{pmatrix}1&1\\1&-2\end{pmatrix}=-3,\qquad\Bigl|\frac{\partial(x,y)}{\partial(u,v)}\Bigr|=\frac13 .
$$

Entonces

$$
\iint_D(x+y)(x-2y)\,dA=\int_0^2\int_0^3uv\cdot\frac13\,dv\,du=\frac13\cdot2\cdot\frac92=3 .
$$

De paso, el área de $D$ es $\frac13\cdot2\cdot3=2$.

*Diagrama: **De paralelogramo a rectángulo.** A la izquierda, $D$ en el plano $(x,y)$, con sus dos pares de lados paralelos ($x+y=0$ y $2$ en azul, $x-2y=0$ y $3$ en naranja). A la derecha, su imagen por $u=x+y$, $v=x-2y$: el rectángulo $[0,2]\times[0,3]$, de área 6. Como el jacobiano de la sustitución vale $-3$, el área de $D$ es $6/3=2$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-8))

> **Laboratorio interactivo: Elige la sustitución que convierte un paralelogramo en un rectángulo y mira el jacobiano calcularse paso a paso**
>
> Elige un paralelogramo y una sustitución lineal $u=ax+by$, $v=cx+dy$ de la lista, o ajusta los coeficientes a mano. A la izquierda (arriba en el celular), el paralelogramo en el plano $(x,y)$; a la derecha, su imagen en el plano $(u,v)$. Si la imagen es un rectángulo con lados paralelos a los ejes, la sustitución sirve. La lectura calcula paso a paso la matriz, su determinante, el factor $|\partial(x,y)/\partial(u,v)|$ y el área del paralelogramo por los dos caminos.
>
> Busca, para cada paralelogramo, la sustitución que lo convierte en un rectángulo. Con «a mano» puedes probar coeficientes; si el determinante es 0, el plano se aplasta sobre una recta.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-lab-4

Para elegir la sustitución, se miran los bordes: si son las curvas $g(x,y)=c_1$, $g(x,y)=c_2$, $k(x,y)=c_3$ y $k(x,y)=c_4$, la sustitución $u=g$, $v=k$ convierte la región en el rectángulo $[c_1,c_2]\times[c_3,c_4]$. Funciona también con curvas: la región entre las hipérbolas $xy=1$, $xy=3$ y las rectas $y=x$, $y=2x$ en el primer cuadrante se vuelve un rectángulo con $u=xy$, $v=y/x$ (ejercicio).

## Integrales múltiples impropias

En una variable, $\int_1^\infty\frac{dx}{x^2}$ e $\int_0^1\frac{dx}{\sqrt x}$ son impropias: una por el intervalo infinito y otra por la función no acotada ([capítulo 12 de Cálculo](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html)). En varias variables la idea es la misma, con regiones que crecen o que se acercan al punto problemático; la teoría es limpia cuando la función no cambia de signo.

**Definición 8.16** (integral impropia de una función no negativa). Sea $f\ge0$ continua en una región $D$ (no acotada, o con $f$ no acotada cerca de algunos puntos). Una **sucesión exhaustiva** (*exhausting sequence*) de $D$ es una sucesión creciente $D_1\subseteq D_2\subseteq\dots$ de regiones acotadas, con área y sin los puntos problemáticos, tal que todo compacto contenido en $D$ (fuera de esos puntos) queda dentro de algún $D_k$. La integral impropia es

$$
\iint_Df\,dA=\lim_{k\to\infty}\iint_{D_k}f\,dA ,
$$

que existe en $[0,\infty]$ y **no depende** de la sucesión elegida. Si es finita, la integral **converge**.

Que no dependa de la sucesión es la razón de exigir $f\ge0$: las integrales sobre $D_k$ crecen, y dos sucesiones exhaustivas se encierran una a otra, así que los dos límites se acotan mutuamente. Gracias a eso, en la demostración de Gauss daba lo mismo crecer con cuadrados que con discos. Para funciones con signo se exige **convergencia absoluta**: que $\iint_D|f|\,dA$ sea finita. Sin ella pasa lo del [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html): la función $\frac{x^2-y^2}{(x^2+y^2)^2}$ en $[0,1]^2$ da $\frac\pi4$ o $-\frac\pi4$ según el orden, y su valor absoluto tiene integral infinita.

**Teorema 8.17** (potencias del radio en ℝ²). Sea $p>0$.

1. $\displaystyle\iint_{x^2+y^2\ge1}\frac{dA}{(x^2+y^2)^p}$ converge si y solo si $p>1$, y entonces vale $\dfrac{\pi}{p-1}$.
2. $\displaystyle\iint_{0<x^2+y^2\le1}\frac{dA}{(x^2+y^2)^p}$ converge si y solo si $p<1$, y entonces vale $\dfrac{\pi}{1-p}$.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-potencias).** Se usan los anillos $1\le r\le R$ como sucesión exhaustiva en el primer caso. En polares,

$$
\iint_{1\le r\le R}\frac{dA}{r^{2p}}=\int_0^{2\pi}\int_1^Rr^{1-2p}\,dr\,d\theta=2\pi\int_1^Rr^{1-2p}\,dr .
$$

La integral de una variable $\int_1^\infty r^{1-2p}dr$ converge si y solo si $1-2p<-1$, es decir $p>1$, y entonces vale $\frac1{2p-2}$; multiplicada por $2\pi$ da $\frac{\pi}{p-1}$. El segundo caso es igual con los anillos $\varepsilon\le r\le1$: $\int_0^1r^{1-2p}dr$ converge si y solo si $1-2p>-1$, o sea $p<1$. $\blacksquare$

∎

La frontera está en otro lugar que en una variable. Allí, $\int_1^\infty\frac{dx}{(x^2)^p}=\int_1^\infty x^{-2p}dx$ converge si y solo si $p>\frac12$. En el plano hace falta $p>1$, porque el anillo de radio $r$ tiene longitud $2\pi r$: hay cada vez más lugar lejos del origen, y la función tiene que decaer más rápido para compensarlo. En $\mathbb R^3$ la cáscara de radio $\rho$ tiene área $4\pi\rho^2$ y la condición es $p>\frac32$. En general, $\int_{\|\mathbf x\|\ge1}\|\mathbf x\|^{-q}$ en $\mathbb R^n$ converge si y solo si $q>n$, e $\int_{\|\mathbf x\|\le1}\|\mathbf x\|^{-q}$ si y solo si $q<n$.

*Diagrama: **La frontera depende de la dimensión.** Para $\int_{\|\mathbf x\|\ge1}\|\mathbf x\|^{-q}$, una franja por dimensión: en la recta converge si $q>1$; en el plano, si $q>2$; en el espacio, si $q>3$. Debajo, la razón: el «tamaño» de la cáscara de radio $r$ es $2$, $2\pi r$ y $4\pi r^2$, y el integrando tiene que ganarle. Cerca del origen pasa al revés: converge si $q<n$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-9))

> **Laboratorio interactivo: Mueve p en ∫∫ 1/(x² + y²)ᵖ fuera del disco unitario y mira la frontera entre convergencia y divergencia, distinta de la de una variable**
>
> Mueve $p$ y el radio $R$ hasta donde se integra. La gráfica muestra, contra $\log_{10}R$, la integral sobre $1\le r\le R$ en el plano (azul) y la de una variable $\int_1^Rx^{-2p}dx$ (naranja), con sus límites punteados cuando existen. La lectura da los dos valores, si convergen y a qué. Busca un $p$ entre $\frac12$ y $1$: la de una variable se aplana y la del plano sigue creciendo sin cota.
>
> Prueba p = 0,8: la curva naranja se aplana (converge a 1/(2p − 1)) y la azul sigue subiendo. Con p = 1 la azul crece como 2π·ln R, despacio pero sin cota.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-lab-5

**Ejemplo 8.18** (la campana en todo el plano y en todo el espacio). $\iint_{\mathbb R^2}e^{-(x^2+y^2)}dA=\pi$, con los discos como sucesión exhaustiva: es lo que dio la demostración de Gauss. En $\mathbb R^3$, con esféricas, $\iiint e^{-(x^2+y^2+z^2)}dV=4\pi\int_0^\infty\rho^2e^{-\rho^2}d\rho=\pi^{3/2}$, que coincide con $\bigl(\sqrt\pi\bigr)^3$ por Fubini: dos caminos al mismo número.

## Derivar bajo el signo integral: la regla de Leibniz

Muchas funciones se definen como integrales que dependen de un parámetro: $F(t)=\int_a^bf(x,t)\,dx$. La pregunta natural es si se puede derivar adentro, $F'(t)=\int_a^b\frac{\partial f}{\partial t}(x,t)\,dx$. La respuesta, con hipótesis razonables, es que sí, y la demostración sale de Fubini.

**Teorema 8.19** (regla de Leibniz). Si $f$ y $\dfrac{\partial f}{\partial t}$ son continuas en $[a,b]\times[c,d]$, la función $F(t)=\displaystyle\int_a^bf(x,t)\,dx$ es derivable en $(c,d)$ y

$$
F'(t)=\int_a^b\frac{\partial f}{\partial t}(x,t)\,dx .\tag{8.6}
$$

**Demostración · [Teorema 8.19](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-leibniz).** Sea $G(t)=\int_a^bf_t(x,t)\,dx$, continua en $[c,d]$ porque $f_t$ es uniformemente continua en el rectángulo compacto. Para $t\in(c,d)$, por Fubini ([capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)) y el teorema fundamental del cálculo en la variable $s$,

$$
\int_c^tG(s)\,ds=\int_a^b\int_c^tf_t(x,s)\,ds\,dx=\int_a^b\bigl(f(x,t)-f(x,c)\bigr)dx=F(t)-F(c).
$$

El lado izquierdo es derivable con derivada $G(t)$, por el [teorema fundamental](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) y la continuidad de $G$. Entonces $F'(t)=G(t)$. $\blacksquare$

∎

Si además los límites dependen de $t$, la regla de la cadena del [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html), aplicada a $\Phi(u,v,t)=\int_u^vf(x,t)\,dx$, da la **regla de Leibniz completa**:

$$
\frac{d}{dt}\int_{a(t)}^{b(t)}f(x,t)\,dx=f\bigl(b(t),t\bigr)\,b'(t)-f\bigl(a(t),t\bigr)\,a'(t)+\int_{a(t)}^{b(t)}\frac{\partial f}{\partial t}(x,t)\,dx .\tag{8.7}
$$

Los dos primeros términos son lo que gana o pierde el área porque se mueven los bordes; el tercero, lo que cambia porque se mueve la curva.

*Diagrama: **Los tres términos de Leibniz.** El área bajo $f(\cdot,t)$ entre $a(t)$ y $b(t)$ (azul) y la misma área un instante después. Lo que cambia se reparte en tres franjas: una vertical a la derecha, de alto $f(b,t)$ y ancho $b'\,\Delta t$ (verde, se gana); una a la izquierda, de alto $f(a,t)$ y ancho $a'\,\Delta t$ (rosa, se pierde), y la franja delgada entre las dos curvas, de grosor $f_t\,\Delta t$ (naranja).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#08-diagrama-10))

**Ejemplo 8.20** (la transformada de la campana). Sea $I(t)=\int_0^\infty e^{-x^2}\cos(tx)\,dx$, con $I(0)=\frac{\sqrt\pi}{2}$ por el [Teorema 8.7](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#cv08-gauss). Derivando bajo el signo integral (sobre $[0,\infty)$ la regla sigue valiendo porque $|x\,e^{-x^2}\sin(tx)|\le x\,e^{-x^2}$, que es integrable y no depende de $t$) y después integrando por partes con $u=\sin(tx)$, $dv=-x\,e^{-x^2}dx$:

$$
I'(t)=\int_0^\infty-x\,e^{-x^2}\sin(tx)\,dx=\Bigl[\tfrac12e^{-x^2}\sin(tx)\Bigr]_0^\infty-\frac t2\int_0^\infty e^{-x^2}\cos(tx)\,dx=-\frac t2\,I(t).
$$

La ecuación $I'=-\frac t2I$ con $I(0)=\frac{\sqrt\pi}2$ tiene la solución $I(t)=\frac{\sqrt\pi}{2}e^{-t^2/4}$: la transformada de Fourier de una campana es otra campana. Esta técnica de meter un parámetro y derivar se conoce como el truco de Feynman, que la popularizó.

Sobre intervalos infinitos, como en el ejemplo, hace falta una cota de $|f_t|$ por una función integrable que no dependa de $t$; la versión general es el teorema de la convergencia dominada de [Teoría de la medida](https://aaramirez.github.io/medida/).

### Práctica (en la terminal): Volumen de la bola, integral de Gauss y Monte Carlo

Vas a calcular con SymPy el volumen de la bola en esféricas y la integral de Gauss en polares, y a estimar el volumen de la bola con puntos al azar en NumPy. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `esfera_y_gauss.py` dentro de `varias-variables`.

```
"""Volumen de la esfera en esfericas, integral de Gauss en polares y Monte Carlo.

Uso: python esfera_y_gauss.py
"""
import numpy as np
import sympy as sp

rho, th, ph, r, R = sp.symbols("rho theta phi r R", positive=True)

# 1. Volumen de la bola de radio R en coordenadas esfericas
jac = rho**2 * sp.sin(ph)
vol = sp.integrate(jac, (rho, 0, R), (ph, 0, sp.pi), (th, 0, 2 * sp.pi))
print("Volumen de la bola:", vol)

# 2. Integral de Gauss: el cuadrado de la integral es una integral doble en polares
I2 = sp.integrate(sp.exp(-r**2) * r, (r, 0, sp.oo), (th, 0, 2 * sp.pi))
print("Integral doble de e^(-x^2-y^2) en el plano:", I2)
print("Integral de Gauss:", sp.sqrt(I2), "=", sp.N(sp.sqrt(I2), 12))

# 3. Monte Carlo: puntos al azar en el cubo [-1, 1]^3; la fraccion dentro de la bola por 8.
#    Se repite 40 veces con cada n y se mide el error tipico (raiz del error cuadratico medio).
rng = np.random.default_rng(2026)
exacto = 4 * np.pi / 3
print(f"{'n':>9} {'una corrida':>12} {'error tipico':>13} {'error*raiz(n)':>14}")
for n in (10**2, 10**3, 10**4, 10**5, 10**6):
    est = np.array([8 * ((rng.uniform(-1, 1, size=(n, 3))**2).sum(axis=1) <= 1).mean() for _ in range(40)])
    err = np.sqrt(((est - exacto)**2).mean())
    print(f"{n:>9} {est[0]:>12.5f} {err:>13.5f} {err * np.sqrt(n):>14.3f}")

# 4. La integral de Gauss con Monte Carlo: promedio de e^(-x^2) en [-5, 5] por 10
x = rng.uniform(-5, 5, size=10**6)
print("Gauss por Monte Carlo:", round(10 * np.exp(-x**2).mean(), 4), " raiz de pi:", round(np.sqrt(np.pi), 4))
```

2. Córrelo:

```
# Windows
python esfera_y_gauss.py

# macOS y Linux
python3 esfera_y_gauss.py
```

En esta máquina, la salida fue:

```
Volumen de la bola: 4*pi*R**3/3
Integral doble de e^(-x^2-y^2) en el plano: pi
Integral de Gauss: sqrt(pi) = 1.77245385091
        n  una corrida  error tipico  error*raiz(n)
      100      4.96000       0.40402          4.040
     1000      4.05600       0.11958          3.781
    10000      4.14480       0.04473          4.473
   100000      4.19344       0.01121          3.544
  1000000      4.18977       0.00428          4.275
Gauss por Monte Carlo: 1.7712  raiz de pi: 1.7725
```

**Qué observar:** SymPy da las fórmulas exactas, $\frac43\pi R^3$ y $\sqrt\pi$, porque en esféricas y en polares las integrales se separan. En Monte Carlo, una corrida suelta puede caer lejos o cerca por azar, pero el error típico se divide por unas 3 cada vez que $n$ se multiplica por 10, y la última columna, error por $\sqrt n$, se queda cerca de 4: el error baja como $1/\sqrt n$. Para ganar una cifra decimal hay que multiplicar los puntos por 100. Con otra semilla los números cambian, pero no ese ritmo.

> **En la práctica.** **El jacobiano en la tecnología.** En aprendizaje automático, los **flujos normalizantes** (*normalizing flows*) generan datos transformando una campana de Gauss con una función invertible $T$, y la densidad que resulta se calcula con el cambio de variables: se resta $\log|\det DT|$. Bibliotecas como PyTorch y **JAX** (biblioteca de Python para cálculo numérico con diferenciación automática, *autodiff*) calculan ese jacobiano con diferenciación automática (`torch.autograd.functional.jacobian`, `jax.jacfwd`). La transformación de **Box-Muller** (1958), con la que muchas bibliotecas producían números al azar con distribución normal, es la demostración de Gauss al revés: elige un ángulo uniforme y un radio $r=\sqrt{-2\ln U}$, y en polares sale una campana. En física e ingeniería, la potencia que radia una antena se integra sobre una esfera con el factor $\sin\varphi$, y los programas de dinámica de fluidos y de elementos finitos integran sobre cada celda de la malla llevándola a un cuadrado o un cubo de referencia, con el jacobiano de esa transformación.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Calcula el área del anillo $1\le x^2+y^2\le4$ y la integral $\iint(x^2+y^2)\,dA$ sobre él, en polares.

**Pista.** Los límites son $1\le r\le2$, $0\le\theta\le2\pi$; no olvides el factor $r$.

**Solución.** Área: $\int_0^{2\pi}\int_1^2r\,dr\,d\theta=2\pi\cdot\frac32=3\pi$. La integral: $\int_0^{2\pi}\int_1^2r^3\,dr\,d\theta=2\pi\cdot\frac{16-1}{4}=\frac{15\pi}{2}$.

**Ejercicio 8.2** ★☆☆. Calcula el jacobiano de la transformación $x=2u$, $y=3v$ y úsalo para hallar el área de la elipse $\frac{x^2}{4}+\frac{y^2}{9}\le1$.

**Pista.** La transformación lleva el disco $u^2+v^2\le1$ a la elipse.

**Solución.** $\dfrac{\partial(x,y)}{\partial(u,v)}=\det\begin{pmatrix}2&0\\0&3\end{pmatrix}=6$. El área es $\iint_{u^2+v^2\le1}6\,du\,dv=6\pi$. En general, la elipse de semiejes $a$ y $b$ tiene área $\pi ab$.

**Ejercicio 8.3** ★☆☆. Escribe en cilíndricas y calcula el volumen del cilindro $x^2+y^2\le4$, $0\le z\le3$, y la integral de $z$ sobre él.

**Pista.** $0\le r\le2$, $0\le\theta\le2\pi$, $0\le z\le3$, con $dV=r\,dr\,d\theta\,dz$.

**Solución.** Volumen: $2\pi\cdot2\cdot3=12\pi$. $\iiint z\,dV=2\pi\cdot2\cdot\frac92=18\pi$. La altura media es $\frac{18\pi}{12\pi}=\frac32$, la mitad de la altura, como se esperaba.

**Ejercicio 8.4** ★★☆. La región $E$ del primer cuadrante está limitada por las hipérbolas $xy=1$, $xy=3$ y las rectas $y=x$, $y=2x$. Con $u=xy$, $v=y/x$, calcula su área.

**Pista.** Calcula $\dfrac{\partial(u,v)}{\partial(x,y)}$ y escríbelo en función de $v$; después usa [(8.1)](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#eq:cv08-inverso).

**Solución.** $\dfrac{\partial(u,v)}{\partial(x,y)}=\det\begin{pmatrix}y&x\\-y/x^2&1/x\end{pmatrix}=\frac yx+\frac yx=2v$, así que $\Bigl|\dfrac{\partial(x,y)}{\partial(u,v)}\Bigr|=\dfrac1{2v}$. La región es $1\le u\le3$, $1\le v\le2$, y el área es $\int_1^3\int_1^2\frac{dv}{2v}\,du=2\cdot\frac{\ln2}{2}=\ln2\approx0{,}693$.

**Ejercicio 8.5** ★★☆. Calcula la masa de la semiesfera $x^2+y^2+z^2\le1$, $z\ge0$, con densidad $\delta=z$, y la altura de su centro de masa.

**Pista.** En esféricas, $z=\rho\cos\varphi$ y $0\le\varphi\le\pi/2$. Para el centro de masa necesitas $\iiint z\cdot z\,dV$.

**Solución.** $m=\int_0^{2\pi}\int_0^{\pi/2}\int_0^1\rho\cos\varphi\,\rho^2\sin\varphi\,d\rho\,d\varphi\,d\theta=2\pi\cdot\frac12\cdot\frac14=\frac\pi4$. $\iiint z^2\,dV=2\pi\int_0^{\pi/2}\cos^2\varphi\sin\varphi\,d\varphi\int_0^1\rho^4d\rho=2\pi\cdot\frac13\cdot\frac15=\frac{2\pi}{15}$. La altura del centro de masa es $\frac{2\pi/15}{\pi/4}=\frac{8}{15}\approx0{,}533$, más arriba que el $\frac38$ de la semiesfera homogénea, porque la densidad crece con la altura.

**Ejercicio 8.6** ★★☆. ¿Para qué valores de $q$ converge $\iiint_{\rho\ge1}\rho^{-q}\,dV$ en $\mathbb R^3$? Calcula su valor cuando converge.

**Pista.** En esféricas, la integral es $4\pi\int_1^\infty\rho^{2-q}\,d\rho$.

**Solución.** Converge si y solo si $2-q<-1$, es decir $q>3$, y vale $\dfrac{4\pi}{q-3}$. Es el caso $n=3$ de la regla general: converge si $q>n$.

**Ejercicio 8.7** ★★☆. Con la regla de Leibniz completa, calcula $\dfrac{d}{dt}\displaystyle\int_0^{t^2}\sin(tx)\,dx$ y compruébalo integrando primero.

**Pista.** Aquí $a(t)=0$, $b(t)=t^2$ y $f_t=x\cos(tx)$.

**Solución.** Por [(8.7)](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html#eq:cv08-leibniz-completa): $\sin(t^3)\cdot2t+\int_0^{t^2}x\cos(tx)\,dx$. Integrando primero, $\int_0^{t^2}\sin(tx)dx=\frac{1-\cos(t^3)}{t}$, cuya derivada es $\frac{3t^3\sin(t^3)-1+\cos(t^3)}{t^2}$. Calculando $\int_0^{t^2}x\cos(tx)dx=\frac{t^2\sin(t^3)}{t}+\frac{\cos(t^3)-1}{t^2}$ por partes, la suma da lo mismo.

**Ejercicio 8.8** ★★★. Usa la integral de Gauss y un cambio de variables para probar que $\displaystyle\int_{-\infty}^{\infty}e^{-ax^2}dx=\sqrt{\pi/a}$ para $a>0$, y deriva respecto de $a$ bajo el signo integral para obtener $\displaystyle\int_{-\infty}^{\infty}x^2e^{-x^2}dx$.

**Pista.** Sustituye $u=\sqrt a\,x$. Al derivar respecto de $a$ baja un factor $-x^2$; después pon $a=1$.

**Solución.** Con $u=\sqrt a\,x$, $du=\sqrt a\,dx$ y la integral es $\frac{1}{\sqrt a}\sqrt\pi$. Derivando los dos lados respecto de $a$: $\int-x^2e^{-ax^2}dx=-\frac12\sqrt\pi\,a^{-3/2}$. Con $a=1$, $\int_{-\infty}^\infty x^2e^{-x^2}dx=\frac{\sqrt\pi}{2}$. (Derivar bajo el signo es válido porque $x^2e^{-ax^2}\le x^2e^{-a_0x^2}$, integrable, para $a\ge a_0>0$.) Es la cuenta que da la varianza de la distribución normal.

**Ejercicio 8.9** ★★★. Demuestra que el volumen de la bola unidad de $\mathbb R^4$ es $\frac{\pi^2}{2}$, escribiendo $\mathbb R^4=\mathbb R^2\times\mathbb R^2$ y usando polares en cada plano.

**Pista.** Con $(x_1,x_2)$ en polares $(r,\alpha)$ y $(x_3,x_4)$ en polares $(s,\beta)$, el factor es $r\,s$ y la bola es $r^2+s^2\le1$.

**Solución.** El volumen es $\int_0^{2\pi}\int_0^{2\pi}\iint_{r^2+s^2\le1,\ r,s\ge0}r\,s\,dr\,ds\,d\alpha\,d\beta=4\pi^2\int_0^1r\int_0^{\sqrt{1-r^2}}s\,ds\,dr=4\pi^2\int_0^1\frac{r(1-r^2)}{2}dr=4\pi^2\cdot\frac18=\frac{\pi^2}{2}\approx4{,}935$.

## Con la IA

### Prompt para la IA: Elegir las coordenadas

```
Dame seis integrales dobles y triples sobre regiones distintas (discos, anillos, conos, cilindros, paralelogramos, sólidos entre paraboloides) sin decirme cómo resolverlas. Para cada una, pídeme que elija las coordenadas, escriba los límites y el jacobiano, y revisa mi elección antes de que calcule. Si elijo coordenadas que complican el problema, muéstrame por qué.
```

### Prompt para la IA: Revisar mi jacobiano

```
Voy a calcular el determinante jacobiano de las coordenadas esféricas y de la transformación $u=xy$, $v=y/x$. No me des el resultado: revisa cada derivada parcial y cada paso del determinante, y dime si debo usar el jacobiano o su inverso en cada caso.
```

## La idea clave

Al cambiar de coordenadas, el jacobiano es el precio de cambio entre áreas. Un rectangulito de lados $\Delta u$ y $\Delta v$ se transforma casi en un paralelogramo de área $|\partial(x,y)/\partial(u,v)|\,\Delta u\,\Delta v$, y ese factor entra en la integral: $r$ en polares y cilíndricas, $\rho^2\sin\varphi$ en esféricas, $|\det A|$ en una sustitución lineal. Con polares, el disco del sendero del mirador se vuelve un rectángulo y su roca mide $25\pi/8$; la integral de Gauss, que no tiene primitiva, sale elevándola al cuadrado. El mismo factor decide la convergencia de las integrales impropias, que depende de la dimensión, y Fubini permite derivar bajo el signo integral.

## Pruébate

### Pruébate

- **¿Cuánto vale el jacobiano de las coordenadas polares y qué significa?**
  Respuesta: $r$: una celda de lados $\Delta r$ y $\Delta\theta$ tiene área $r\,\Delta r\,\Delta\theta$, más grande cuanto más lejos del origen.
- **¿Cuál es el elemento de volumen en esféricas, con $\varphi$ medido desde el eje $z$?**
  Respuesta: $dV=\rho^2\sin\varphi\,d\rho\,d\theta\,d\varphi$.
- **¿Por qué el truco de Gauss necesita dos dimensiones?**
  Respuesta: Porque en polares el factor $r$ convierte $e^{-r^2}$ en $r\,e^{-r^2}$, que sí tiene primitiva, $-\frac12e^{-r^2}$.
- **Si la sustitución está dada como $u=u(x,y)$, $v=v(x,y)$, ¿qué factor va en la integral?**
  Respuesta: El inverso de $|\partial(u,v)/\partial(x,y)|$, que es $|\partial(x,y)/\partial(u,v)|$.
- **¿Para qué $p$ converge $\iint_{r\ge1}(x^2+y^2)^{-p}dA$, y por qué no es la misma frontera que en una variable?**
  Respuesta: Para $p>1$; el anillo de radio $r$ mide $2\pi r$, y la función tiene que decaer más rápido para compensar.
- **¿Cuánta roca hay sobre el disco del sendero del mirador?**
  Respuesta: $\frac{25\pi}{8}\approx9{,}817$ km²·hm.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función gamma y por qué $\Gamma(\frac12)=\sqrt\pi$ es la integral de Gauss disfrazada?
   Pista: busca «gamma function one half Gaussian integral».
2. ¿Cuál es el volumen de la bola unidad en $\mathbb R^n$ y por qué tiende a cero cuando $n$ crece?
   Pista: busca «volume of an n-ball».
3. ¿Qué es la transformación de Radon y cómo la usa la tomografía computarizada para reconstruir una imagen?
   Pista: busca «Radon transform computed tomography».
4. ¿Cómo se integra numéricamente sobre la esfera, por ejemplo con la cuadratura de Lebedev, en química cuántica?
   Pista: busca «Lebedev quadrature sphere».
5. ¿Qué es el método de Marsaglia (método polar) y por qué evita calcular senos y cosenos?
   Pista: busca «Marsaglia polar method».

## Para saber más

### Para saber más

- [Change of Variables in Multiple Integrals (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/5-7-change-of-variables-in-multiple-integrals) · el jacobiano y ejemplos resueltos, en inglés
- [Double Integrals in Polar Coordinates (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/5-3-double-integrals-in-polar-coordinates) · regiones polares y volúmenes, en inglés
- [Triple Integrals in Cylindrical and Spherical Coordinates (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/5-5-triple-integrals-in-cylindrical-and-spherical-coordinates) · los dos sistemas del espacio con ejercicios, en inglés
- [Gaussian integral](https://en.wikipedia.org/wiki/Gaussian_integral) · varias demostraciones y su historia, en inglés
- [Leibniz integral rule](https://en.wikipedia.org/wiki/Leibniz_integral_rule) · enunciados, demostraciones y el truco de Feynman, en inglés
- [scipy.integrate.tplquad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.tplquad.html) · integrales triples numéricas en Python, en inglés

---

# Campos vectoriales: divergencia, rotacional y laplaciano

*Sobre la sierra de los Dos Cerros sopla un viento: en cada punto del mapa hay una flecha que dice hacia dónde va el aire y con qué fuerza. Eso es un campo vectorial. Este capítulo lo dibuja, sigue a las partículas que el viento arrastra y mide con derivadas dos cosas que se ven a simple vista en un mapa meteorológico: cuánto aire sale de cada punto, la divergencia, y cuánto gira el aire alrededor de él, el rotacional. Termina con el laplaciano, que compara cada punto con sus vecinos, y con las dos identidades que unen todo: un gradiente no gira y un rotacional no tiene fuentes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Campos vectoriales en el plano y en el espacio

En el [capítulo 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html) la sierra de los Dos Cerros era un número en cada punto: la altura $h(x,y)=4-(x^2-1)^2-y^2$. Ahora sopla viento sobre ella. En cada punto del mapa el aire se mueve en una dirección y con una rapidez, y eso no cabe en un número: hace falta una flecha.

> **Imagínalo así.** Imagina el mapa del tiempo de un noticiero, con flechitas sobre el país que dicen de dónde sopla el viento. O una veleta y un anemómetro clavados en cada punto del terreno. Cada aparato da una flecha; el conjunto de todas las flechas es el campo. Una brizna de hierba que suelta el viento sigue esas flechas como un barquito sigue la corriente.

**Definición 9.1** (campo vectorial). Sea $D\subseteq\mathbb R^n$. Un **campo vectorial** (*vector field*) en $D$ es una función $\mathbf F:D\to\mathbb R^n$ que asigna a cada punto $\mathbf x$ un vector $\mathbf F(\mathbf x)$, dibujado con la cola en $\mathbf x$. En el plano se escribe $\mathbf F=(P,Q)$ y en el espacio $\mathbf F=(P,Q,R)$, con **componentes** (*components*) escalares $P$, $Q$ y $R$. El campo es continuo o de clase $C^1$ si lo son sus componentes.

El viento de la sierra es

$$
\mathbf W(x,y)=(x-y,\;x+y).\tag{9.1}
$$

En el punto $(1/2,1/2)$ vale $(0,1)$: sopla hacia el norte. En $(1,0)$, sobre el Cerro Este, vale $(1,1)$; en el origen, el Paso, vale $(0,0)$: calma. Las flechas giran en sentido antihorario y se alargan al alejarse del Paso.

Un contraejemplo de lo que no es un campo en todo el plano: la regla «en cada punto, la flecha de largo 1 que apunta lejos del origen», $\mathbf x/\|\mathbf x\|$. Está bien definida fuera del origen, pero en el origen no hay dirección «lejos de él», y ninguna elección la vuelve continua. Es un campo en $\mathbb R^2\setminus\{\mathbf 0\}$, no en $\mathbb R^2$.

*Diagrama: **Un campo vectorial pone una flecha en cada punto.** A la izquierda, el viento $\mathbf W$ en el cuadrado $[-2,2]^2$, con la flecha naranja $\mathbf W(1/2,1/2)=(0,1)$. A la derecha, el campo $\mathbf F(x,y,z)=(x,y,z)$ en el espacio, con flechas que salen del origen desde los vértices y los centros de las caras de un cubo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-1))

Ya hay un campo en el curso, aunque no se lo llamó así: el gradiente. A cada punto de la sierra, $\nabla h=(-4x(x^2-1),\,-2y)$ le asigna la flecha de máxima subida ([capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)).

**Definición 9.2** (campo gradiente). Si $f$ es diferenciable en un abierto $D$, el **campo gradiente** (*gradient field*) de $f$ es $\nabla f:D\to\mathbb R^n$. Un campo que es el gradiente de alguna función se llama **conservativo** y la función, su **potencial**; el [capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html) estudia cuándo existe.

*Diagrama: **El gradiente de la sierra es un campo.** Las curvas de nivel de $h$, con el ocho de nivel 3 en naranja, y las flechas de $\nabla h$, que cortan cada curva en ángulo recto y apuntan cuesta arriba. Se acortan cerca de los cerros y del Paso, donde $\nabla h=\mathbf 0$. En $(1/2,1/2)$, $\nabla h=(3/2,-1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-2))

En el espacio, el ejemplo más simple es $\mathbf F(x,y,z)=(x,y,z)$: cada punto empuja hacia afuera con una flecha igual a su vector posición. La física está llena de campos así. La gravedad de un planeta en el origen es $-GM\,\mathbf x/\|\mathbf x\|^3$; el campo eléctrico de una carga puntual tiene la misma forma; la velocidad del agua en una tubería es un campo en el tubo.

**Observación 9.3**. Un campo $\mathbf F:\mathbb R^n\to\mathbb R^n$ es una función de varias variables con valores vectoriales, así que tiene matriz jacobiana $D\mathbf F(\mathbf x)$ de $n\times n$ ([capítulo 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html)). Todo lo que sigue sale de esa matriz: la divergencia es su traza y el rotacional, su parte antisimétrica.

Hoy los campos de viento se publican como datos. El modelo meteorológico **GFS** (*Global Forecast System*, sistema global de pronóstico) de la **NOAA** (*National Oceanic and Atmospheric Administration*, la agencia de océanos y atmósfera de Estados Unidos) entrega, cuatro veces al día, las dos componentes del viento $u$ y $v$ sobre una cuadrícula del planeta, y visores como earth.nullschool.net las dibujan como partículas en movimiento. En Python, `matplotlib.pyplot.quiver` dibuja flechas a partir de dos matrices, una por componente.

## Líneas de flujo

Suelta una brizna de hierba en el viento. En cada instante se mueve con la velocidad que marca la flecha del lugar donde está. Su camino es una curva cuya velocidad es, punto a punto, el campo.

**Definición 9.4** (línea de flujo). Una **línea de flujo** o **curva integral** (*flow line*, *integral curve*) de $\mathbf F$ es una curva $\mathbf r(t)$ con

$$
\mathbf r'(t)=\mathbf F(\mathbf r(t))\quad\text{para todo }t.\tag{9.2}
$$

En componentes es un sistema de ecuaciones diferenciales: $x'=P(x,y)$, $y'=Q(x,y)$.

Por cada punto pasa una sola línea de flujo si el campo es razonable. El teorema de **Picard-Lindelöf** asegura que, si $\mathbf F$ es de clase $C^1$, por cada punto $\mathbf x_0$ pasa una única curva integral definida en un intervalo alrededor de $t=0$; en particular, dos líneas de flujo distintas nunca se cruzan. La demostración y el estudio de estas ecuaciones están en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

**Ejemplo 9.5** (las espirales del viento). Para $\mathbf W$ el sistema es $x'=x-y$, $y'=x+y$. El cuadrado de la distancia al Paso cumple

$$
(x^2+y^2)'=2x(x-y)+2y(x+y)=2(x^2+y^2),
$$

así que $x^2+y^2$ crece como $e^{2t}$ y la distancia como $e^t$. El ángulo polar $\theta$ cumple

$$
\theta'=\frac{xy'-yx'}{x^2+y^2}=\frac{x(x+y)-y(x-y)}{x^2+y^2}=1 .
$$

En polares, $r(t)=r_0e^t$ y $\theta(t)=\theta_0+t$: cada línea de flujo es una **espiral logarítmica** que se abre en sentido antihorario.

*Diagrama: **Líneas de flujo del viento.** Seis espirales logarítmicas salen del Paso girando en sentido antihorario. Una mancha de aire (verde) viaja con el viento un tiempo $0{,}6$: llega girada $0{,}6$ radianes (naranja), con el radio multiplicado por $e^{0{,}6}\approx1{,}82$ y el área por $e^{1{,}2}\approx3{,}32$. Ese crecimiento del área es la divergencia de la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-3))

Las líneas de flujo de $\nabla h$ son los caminos de **máxima subida**: una caminante que siempre va hacia donde la pendiente es más fuerte. Cortan las curvas de nivel en ángulo recto y terminan en un cerro, salvo las que corren por el eje $x$ hacia el Paso. Las de $-\nabla h$ son los caminos del agua que baja.

Casi nunca se resuelve la ecuación [(9.2)](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#eq:cv09-flujo) con fórmulas. Se avanza a pasos: desde $\mathbf x_k$ se da un paso corto en la dirección de la flecha,

$$
\mathbf x_{k+1}=\mathbf x_k+\Delta t\,\mathbf F(\mathbf x_k),
$$

que es el **método de Euler** (*Euler method*). Es la recta tangente del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html) usada como pronóstico.

*Diagrama: **Seguir una línea de flujo paso a paso.** A la izquierda, el ciclo del método de Euler: evaluar el campo, avanzar $\Delta t$ por la flecha y repetir. A la derecha, la espiral exacta del viento desde $(0{,}2;\,0)$ (azul), la poligonal de Euler con $\Delta t=0{,}4$ (naranja) y con $\Delta t=0{,}1$ (verde): Euler se atrasa en el giro y su error baja en proporción al paso.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-4))

`scipy.integrate.solve_ivp` usa por omisión un método de Runge-Kutta, que evalúa el campo varias veces por paso y es mucho más preciso. `matplotlib.pyplot.streamplot` traza líneas de flujo así; los visores de viento mueven miles de partículas con el mismo principio.

> **Laboratorio interactivo: Suelta partículas en un campo vectorial que tú defines y mira las líneas de flujo**
>
> Elige un campo de la lista o arma el tuyo, lineal, con los deslizadores $a$, $b$, $c$ y $d$. Toca el mapa para soltar partículas, o suelta una ronda de doce, y mueve el tiempo $t$ para ver dónde está cada una. La lectura da la divergencia y el rotacional, y el tipo de punto de equilibrio del origen: fuente, sumidero, silla, centro o espiral.
>
> Toca el mapa para soltar una partícula donde quieras. Mueve el tiempo t para ver dónde está cada una. Mover a, b, c o d cambia al campo lineal.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-lab-1

## La divergencia: fuentes y sumideros

Mira una celda chica del mapa. El viento entra por algunos lados y sale por otros. Si sale más de lo que entra, en esa celda hay una **fuente**: aire que aparece (en la atmósfera, aire que sube desde abajo o se expande). Si entra más de lo que sale, un **sumidero**.

**Definición 9.6** (divergencia). Si $\mathbf F=(P,Q,R)$ es diferenciable, su **divergencia** (*divergence*) es la función escalar

$$
\operatorname{div}\mathbf F=\nabla\cdot\mathbf F=\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z},\tag{9.3}
$$

y en el plano, $\operatorname{div}\mathbf F=P_x+Q_y$. Es la traza de la matriz jacobiana $D\mathbf F$.

Para el viento, $\operatorname{div}\mathbf W=\partial_x(x-y)+\partial_y(x+y)=1+1=2$ en todos los puntos. La fuente $(x,y)$ también tiene divergencia 2 y el sumidero $(-x,-y)$, $-2$. La silla $(x,-y)$ tiene divergencia $0$ aunque el campo no se anule: entra por arriba y por abajo lo mismo que sale por los costados. El gradiente de la sierra tiene $\operatorname{div}\nabla h=(4-12x^2)+(-2)=2-12x^2$, positiva cerca del Paso y negativa cerca de los cerros.

*Diagrama: **Fuentes, sumideros y divergencia cero.** Tres campos lineales con un cuadrado marcado en el centro: por el de la fuente todo sale ($\operatorname{div}=2$), por el del sumidero todo entra ($-2$) y por el de la silla entra arriba y abajo lo mismo que sale a los lados ($0$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-6))

Que «div» mida lo que sale no es una metáfora: es un teorema. El **flujo** (*flux*) de un campo hacia afuera a través de un lado es la integral de la componente normal del campo sobre ese lado; para el lado derecho de un cuadrado, donde la normal es $(1,0)$, es $\int P\,dy$.

**Proposición 9.7** (la divergencia es flujo por unidad de área). Sea $\mathbf F=(P,Q)$ de clase $C^1$ cerca de $\mathbf a=(a,b)$, y sea $C_\ell$ el cuadrado de lado $\ell$ centrado en $\mathbf a$. Si $\Phi(\ell)$ es el flujo de $\mathbf F$ hacia afuera por el borde de $C_\ell$, entonces

$$
\lim_{\ell\to0}\frac{\Phi(\ell)}{\ell^2}=\operatorname{div}\mathbf F(\mathbf a).
$$

En el espacio vale lo mismo con un cubo, su superficie y $\ell^3$.

La idea: el flujo neto por dos caras opuestas es una diferencia de valores de $P$, y una diferencia se escribe como integral de la derivada.

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#cv09-div-limite).** Sea $s=\ell/2$. Por los lados derecho e izquierdo las normales son $(1,0)$ y $(-1,0)$, y aportan

$$
\int_{b-s}^{b+s}\bigl[P(a+s,y)-P(a-s,y)\bigr]dy=\int_{b-s}^{b+s}\int_{a-s}^{a+s}P_x(x,y)\,dx\,dy,
$$

por el teorema fundamental del cálculo en $x$ ([Cálculo en una variable](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html)). Del mismo modo, arriba y abajo aportan la integral de $Q_y$. Por Fubini ([capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)),

$$
\Phi(\ell)=\iint_{C_\ell}\operatorname{div}\mathbf F\,dA .
$$

Como $\operatorname{div}\mathbf F$ es continua, dado $\varepsilon>0$ hay $\delta$ con $|\operatorname{div}\mathbf F(\mathbf x)-\operatorname{div}\mathbf F(\mathbf a)|<\varepsilon$ si $\|\mathbf x-\mathbf a\|<\delta$. Si $\ell<\delta$, todo $C_\ell$ está a menos de $\delta$ de $\mathbf a$ y

$$
\left|\frac{\Phi(\ell)}{\ell^2}-\operatorname{div}\mathbf F(\mathbf a)\right|=\frac1{\ell^2}\left|\iint_{C_\ell}\bigl(\operatorname{div}\mathbf F-\operatorname{div}\mathbf F(\mathbf a)\bigr)dA\right|\le\varepsilon .
$$

En el espacio la cuenta es la misma con tres pares de caras. $\blacksquare$

∎

*Diagrama: **La divergencia es flujo neto por unidad de área.** Un cuadradito de lado $h$ centrado en $(a,b)$: por la cara derecha sale $P(a+h/2,b)\,h$ y por la izquierda entra $P(a-h/2,b)\,h$; arriba y abajo, lo mismo con $Q$. La diferencia total es casi $(P_x+Q_y)\,h^2$; dividida por el área tiende a $\operatorname{div}\mathbf F(a,b)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-5))

La demostración probó algo más fuerte que el límite: para un cuadrado, el flujo por el borde es **exactamente** la integral de la divergencia adentro. Es el teorema de Gauss en su caso más simple, que el [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) extiende a regiones planas y el [capítulo 12](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) al espacio.

Hay una segunda lectura. Si $\mathbf F$ es la velocidad de un fluido, una mancha de fluido de área $A(t)$ cambia según $A'(t)=\iint\operatorname{div}\mathbf F\,dA$. Con el viento, $A'=2A$ y el área crece como $e^{2t}$: es lo que muestra la figura de las espirales. Un fluido con $\operatorname{div}\mathbf F=0$ conserva las áreas (o los volúmenes) y se llama **incompresible** (*incompressible*); el agua es casi así.

> **Laboratorio interactivo: Achica una cajita alrededor de un punto y mira el flujo neto dividido por su volumen tender a la divergencia**
>
> Elige un campo del espacio, el centro de la caja y su lado. Cada cara se pinta de verde si el campo sale por ella y de rosa si entra, y en su centro se dibuja la flecha del campo. La lectura da el flujo por cada par de caras, el total, el volumen y el cociente flujo / volumen al lado de la divergencia exacta. Con $(x^3,y^3,z^3)$ mira la diferencia bajar al achicar la caja; con los otros, el cociente es exacto desde el principio.
>
> Achica la caja y mira la última línea de la lectura: el cociente flujo / volumen se acerca a div F en el centro. Arrastra sobre la figura para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-lab-3

## El rotacional: cuánto gira el campo

Pon en el río una ruedita de paletas, sujeta por el eje pero libre de girar. El agua empuja cada paleta. Si de un lado empuja más fuerte que del otro, la ruedita gira. Eso mide el rotacional: no si el agua da vueltas, sino si hace girar algo chico que pongas en ella.

**Definición 9.8** (rotacional). Si $\mathbf F=(P,Q,R)$ es diferenciable, su **rotacional** (*curl*) es el campo

$$
\operatorname{rot}\mathbf F=\nabla\times\mathbf F=\left(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z},\;\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x},\;\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right),\tag{9.4}
$$

que se recuerda como el determinante formal de las filas $(\mathbf i,\mathbf j,\mathbf k)$, $(\partial_x,\partial_y,\partial_z)$ y $(P,Q,R)$ (el producto vectorial está en [Geometría](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)). Para un campo plano $\mathbf F=(P,Q)$ se usa el **rotacional escalar** $\operatorname{rot}\mathbf F=Q_x-P_y$, la tercera componente de $\nabla\times(P,Q,0)$.

El viento tiene $\operatorname{rot}\mathbf W=\partial_x(x+y)-\partial_y(x-y)=1-(-1)=2$ en todos los puntos. En el espacio, $\nabla\times(-y,x,0)=(0,0,2)$: un vector vertical, el eje del giro.

**Ejemplo 9.9** (girar no es curvarse). Tres campos ponen a prueba la intuición:

- La rotación rígida $(-y,x)$: las líneas de flujo son circunferencias y $\operatorname{rot}=1+1=2$.
- La **cizalla** (*shear*) $(y,0)$: las líneas son rectas horizontales, pero arriba el campo empuja más que abajo, y $\operatorname{rot}=0-1=-1$. La ruedita gira en sentido horario.
- El **remolino** $(-y,x)/(x^2+y^2)$ fuera del origen: las líneas son circunferencias, pero

$$
\operatorname{rot}=\frac{\partial}{\partial x}\frac{x}{x^2+y^2}+\frac{\partial}{\partial y}\frac{y}{x^2+y^2}=\frac{y^2-x^2}{(x^2+y^2)^2}+\frac{x^2-y^2}{(x^2+y^2)^2}=0 .
$$

La ruedita da vueltas alrededor del centro sin girar sobre sí misma: el empuje mayor del lado de adentro compensa la curvatura.

*Diagrama: **Girar no es lo mismo que curvarse.** La rotación rígida hace girar la ruedita (rotacional 2); la cizalla, de líneas rectas, también, pero al revés ($-1$); el remolino, de líneas circulares, no la hace girar fuera del origen ($0$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-7))

La **circulación** (*circulation*) de $\mathbf F$ por una curva cerrada es la integral de la componente tangente del campo a lo largo de ella, $\oint\mathbf F\cdot d\mathbf r$; el [capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html) la define con cuidado. Por el borde de un cuadrado recorrido en sentido antihorario es la suma de $\int P\,dx$ abajo, $\int Q\,dy$ a la derecha, $-\int P\,dx$ arriba y $-\int Q\,dy$ a la izquierda.

**Proposición 9.10** (el rotacional es circulación por unidad de área). Si $\mathbf F=(P,Q)$ es de clase $C^1$ cerca de $\mathbf a$ y $\Gamma(\ell)$ es la circulación antihoraria por el borde del cuadrado $C_\ell$ de lado $\ell$ centrado en $\mathbf a$, entonces

$$
\Gamma(\ell)=\iint_{C_\ell}(Q_x-P_y)\,dA\qquad\text{y}\qquad\lim_{\ell\to0}\frac{\Gamma(\ell)}{\ell^2}=\operatorname{rot}\mathbf F(\mathbf a).
$$

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#cv09-rot-limite).** Con $s=\ell/2$, los lados de abajo y de arriba aportan

$$
\int_{a-s}^{a+s}\bigl[P(x,b-s)-P(x,b+s)\bigr]dx=-\int_{a-s}^{a+s}\int_{b-s}^{b+s}P_y\,dy\,dx,
$$

y los de la derecha y la izquierda, $\int\!\!\int Q_x$, por el teorema fundamental del cálculo, igual que en el [Proposición 9.7](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#cv09-div-limite). Sumando y usando Fubini sale la primera igualdad. El límite se obtiene por la continuidad de $Q_x-P_y$, con la misma acotación por $\varepsilon$. $\blacksquare$

∎

¿Por qué la ruedita gira con velocidad angular $\operatorname{rot}/2$? En la rotación rígida $(-\omega y,\omega x)$ todo gira con velocidad angular $\omega$, y su rotacional es $2\omega$. Un campo cualquiera, cerca de un punto, se parece a su parte lineal ([capítulo 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html)), y la parte que gira es una rotación rígida con $\omega=\tfrac12(Q_x-P_y)$.

En el espacio, $\operatorname{rot}\mathbf F$ es un vector. Su dirección es el eje alrededor del cual el giro es mayor, según la **regla de la mano derecha** (*right-hand rule*): los dedos siguen el giro y el pulgar apunta como $\operatorname{rot}\mathbf F$. Su componente $\operatorname{rot}\mathbf F\cdot\mathbf n$ es la circulación por unidad de área en un disco chico de normal $\mathbf n$.

*Diagrama: **En el espacio, el rotacional es un vector.** El campo $(-y,x,0)$ gira en planos horizontales; su rotacional $(0,0,2)$ apunta hacia arriba, el eje del giro. Un disco horizontal mide circulación por unidad de área $2$; uno vertical, $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-8))

> **Laboratorio interactivo: Pon una ruedita de paletas en el campo y mira dónde gira: el rotacional a la vista**
>
> Elige el campo y arrastra la ruedita. En su borde, flechas verdes donde el campo empuja en sentido antihorario y rosas donde empuja en sentido horario. Con «Hacerla girar», gira con velocidad angular $\operatorname{rot}/2$. La lectura compara la circulación dividida por el área con el rotacional exacto: achica el radio y mira cómo se acercan. Con el remolino, prueba la ruedita lejos del origen y después rodeándolo.
>
> Arrastra la ruedita a cualquier punto. Achica el radio y compara la circulación dividida por el área con el rotacional exacto.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-lab-2

### Práctica (en la terminal): Flechas, líneas de flujo, divergencia y rotacional con Python

Vas a dibujar cinco campos del capítulo con `quiver` y `streamplot`, y a calcular su divergencia y su rotacional con `sympy.vector`. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `campos.py`:

```
"""Cinco campos del capítulo 9: flechas, líneas de flujo, divergencia y rotacional.

Uso: python campos.py
"""
import numpy as np
import matplotlib.pyplot as plt
from sympy.vector import CoordSys3D, divergence, curl

N = CoordSys3D("N")
x, y = N.x, N.y

# (nombre, campo de SymPy, campo de NumPy)
campos = [
    ("viento W", (x - y) * N.i + (x + y) * N.j, lambda X, Y: (X - Y, X + Y)),
    ("rotacion", -y * N.i + x * N.j, lambda X, Y: (-Y, X)),
    ("fuente", x * N.i + y * N.j, lambda X, Y: (X, Y)),
    ("cizalla", y * N.i, lambda X, Y: (Y, 0 * X)),
    ("gradiente de h", -4 * x * (x**2 - 1) * N.i - 2 * y * N.j,
     lambda X, Y: (-4 * X * (X**2 - 1), -2 * Y)),
]

print(f"{'campo':<16}{'divergencia':<22}{'rotacional (componente z)'}")
for nombre, F, _ in campos:
    d = divergence(F)
    r = curl(F).dot(N.k)
    print(f"{nombre:<16}{str(d):<22}{r}")

X, Y = np.meshgrid(np.linspace(-2, 2, 15), np.linspace(-2, 2, 15))
Xf, Yf = np.meshgrid(np.linspace(-2, 2, 200), np.linspace(-2, 2, 200))
fig, ejes = plt.subplots(2, 5, figsize=(17, 7))
for k, (nombre, _, f) in enumerate(campos):
    U, V = f(X, Y)
    ejes[0, k].quiver(X, Y, U, V, color="tab:blue")
    Uf, Vf = f(Xf, Yf)
    ejes[1, k].streamplot(Xf, Yf, Uf, Vf, density=1.1, color="tab:orange")
    for fila in (0, 1):
        ejes[fila, k].set_aspect("equal")
        ejes[fila, k].set_xlim(-2, 2)
        ejes[fila, k].set_ylim(-2, 2)
    ejes[0, k].set_title(nombre)
fig.tight_layout()
plt.savefig("campos.png", dpi=110)
plt.show()
```

2. Córrelo. Se abre una ventana con diez paneles (arriba las flechas, abajo las líneas de flujo) y se guarda como `campos.png`:

```
python campos.py
```

En esta máquina, la tabla fue:

```
campo           divergencia           rotacional (componente z)
viento W        2                     2
rotacion        0                     2
fuente          2                     0
cizalla         0                     -1
gradiente de h  2 - 12*N.x**2         0
```

**Qué observar:** en la fuente y en el viento, de divergencia positiva, las líneas de flujo nacen en el centro y se separan; en la rotación y en el viento, de rotacional 2, se enroscan. La cizalla tiene líneas rectas y rotacional $-1$, y el gradiente de $h$ tiene rotacional $0$ aunque sus líneas se curven hacia los cerros. `sympy.vector` escribe las variables como `N.x` y `N.y`, las coordenadas del sistema `N`.

## El laplaciano, y su forma en coordenadas esféricas

La divergencia del gradiente es un operador nuevo, de segundo orden, que aparece en casi todas las ecuaciones de la física.

**Definición 9.11** (laplaciano). Si $f$ es de clase $C^2$, su **laplaciano** (*Laplacian*) es

$$
\Delta f=\operatorname{div}(\nabla f)=\frac{\partial^2f}{\partial x^2}+\frac{\partial^2f}{\partial y^2}+\frac{\partial^2f}{\partial z^2},\tag{9.5}
$$

la traza de la hessiana $Hf$ ([capítulo 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html)). Una función con $\Delta f=0$ se llama **armónica** (*harmonic*).

Para la sierra, $\Delta h=(4-12x^2)+(-2)=2-12x^2$. En los cerros vale $-10$ y en el Paso $2$. Son armónicas $x^2-y^2$ (laplaciano $2-2=0$), $xy$ y, fuera del origen, $\ln\sqrt{x^2+y^2}$ en el plano y $1/\sqrt{x^2+y^2+z^2}$ en el espacio. No lo es $x^2+y^2$, con laplaciano 4.

¿Qué mide? Compara un punto con sus vecinos. Por Taylor de orden dos en $x$ y en $y$, con paso $k$,

$$
\Delta f(\mathbf a)\approx\frac{f(a+k,b)+f(a-k,b)+f(a,b+k)+f(a,b-k)-4f(a,b)}{k^2}=\frac{4}{k^2}\bigl(\text{promedio de los vecinos}-f(\mathbf a)\bigr).
$$

Si $\Delta f<0$, el punto está por encima del promedio de sus vecinos, como una cumbre; si $\Delta f>0$, por debajo. Una función armónica vale en cada punto exactamente el promedio de un círculo alrededor: no puede tener cumbres ni hoyos.

*Diagrama: **El laplaciano compara un punto con el promedio de sus vecinos.** La cruz de cinco puntos con paso $0{,}25$ en el Cerro Este: los cuatro vecinos suman $15{,}367$, menos $4\cdot4=16$, entre $0{,}0625$, dan $-10{,}13$, cerca de $\Delta h(1,0)=-10$. La cumbre está por encima del promedio.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-9))

Muchos problemas tienen simetría esférica: la gravedad de un planeta, la temperatura alrededor de una fuente de calor. Allí la función depende solo de $\rho=\|\mathbf x\|$, y el laplaciano se simplifica.

**Proposición 9.12** (laplaciano de una función radial). Sea $u(\mathbf x)=f(\rho)$ con $\rho=\sqrt{x^2+y^2+z^2}$ y $f$ de clase $C^2$ en $(0,\infty)$. Para $\rho>0$,

$$
\Delta u=f''(\rho)+\frac2\rho\,f'(\rho)=\frac1{\rho^2}\bigl(\rho^2f'(\rho)\bigr)'.\tag{9.6}
$$

En el plano, con $r=\sqrt{x^2+y^2}$, es $f''(r)+\frac1rf'(r)$.

**Demostración · [Proposición 9.12](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#cv09-radial).** Por la regla de la cadena ([capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)), como $\partial\rho/\partial x=x/\rho$,

$$
u_x=f'(\rho)\frac x\rho,\qquad u_{xx}=f''(\rho)\frac{x^2}{\rho^2}+f'(\rho)\left(\frac1\rho-\frac{x^2}{\rho^3}\right).
$$

Lo mismo para $y$ y $z$. Al sumar, $x^2+y^2+z^2=\rho^2$ da

$$
\Delta u=f''(\rho)\frac{\rho^2}{\rho^2}+f'(\rho)\left(\frac3\rho-\frac{\rho^2}{\rho^3}\right)=f''(\rho)+\frac2\rho f'(\rho).
$$

La segunda forma es la regla del producto: $(\rho^2f')'=2\rho f'+\rho^2f''$. En el plano hay dos términos y sale $2/r-1/r=1/r$. $\blacksquare$

∎

**Ejemplo 9.13** (el potencial de Newton es armónico). Con $f(\rho)=\rho^p$: $f'=p\rho^{p-1}$, $f''=p(p-1)\rho^{p-2}$ y

$$
\Delta\rho^p=p(p-1)\rho^{p-2}+2p\rho^{p-2}=p(p+1)\rho^{p-2}.
$$

Se anula para $p=0$ y $p=-1$. Así, $1/\rho$, el potencial gravitatorio de una masa puntual, es armónico fuera del origen. Con $p=2$, $\Delta\rho^2=6$, como da $2+2+2$ en cartesianas.

Para funciones que no son radiales, el laplaciano en esféricas tiene tres términos. Con $x=\rho\sin\varphi\cos\theta$, $y=\rho\sin\varphi\sin\theta$, $z=\rho\cos\varphi$ ([capítulo 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)),

$$
\Delta u=\frac1{\rho^2}\frac{\partial}{\partial\rho}\Bigl(\rho^2\frac{\partial u}{\partial\rho}\Bigr)+\frac1{\rho^2\sin\varphi}\frac{\partial}{\partial\varphi}\Bigl(\sin\varphi\,\frac{\partial u}{\partial\varphi}\Bigr)+\frac1{\rho^2\sin^2\varphi}\frac{\partial^2u}{\partial\theta^2},\tag{9.7}
$$

y en polares del plano, $\Delta u=u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}$. Se obtienen con la regla de la cadena, con más paciencia que ideas; si $u$ no depende de los ángulos, la fórmula se reduce a [(9.6)](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#eq:cv09-radial). Las ecuaciones que se resuelven con ellas, como $\Delta u=0$ en una esfera, están en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html).

> **Laboratorio interactivo: Lado a lado, el laplaciano de una función radial en cartesianas y en esféricas, término a término**
>
> Elige $f(\rho)$ (o $\rho^p$ con el exponente que quieras) y el punto $(x,y,z)$. A la izquierda, $f_{xx}$, $f_{yy}$ y $f_{zz}$, que cambian con la dirección del punto; a la derecha, $f''(\rho)$ y $\frac2\rho f'(\rho)$, que solo dependen de $\rho$. Las dos sumas coinciden. Abajo, la gráfica de $f$ y de $\Delta f$ contra $\rho$. Busca el $p$ que hace a $\rho^p$ armónica.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-lab-5

El laplaciano gobierna la difusión: la ecuación del calor $u_t=k\,\Delta u$ dice que la temperatura sube donde el punto está más frío que el promedio de sus vecinos. Los programas de **elementos finitos** (*finite element method*), como FEniCS, resuelven estas ecuaciones en piezas de motores y edificios. En procesamiento de imágenes, la cruz de cinco puntos es un filtro (`cv2.Laplacian` en OpenCV).

## Identidades: rot(grad f) = 0 y div(rot F) = 0

Dos composiciones de operadores dan siempre cero, y las dos por la misma razón: las derivadas cruzadas son iguales.

**Teorema 9.14** (un gradiente no gira y un rotacional no tiene fuentes). Sea $D\subseteq\mathbb R^3$ abierto.

1. Si $f:D\to\mathbb R$ es de clase $C^2$, entonces $\nabla\times(\nabla f)=\mathbf 0$.
2. Si $\mathbf F:D\to\mathbb R^3$ es de clase $C^2$, entonces $\nabla\cdot(\nabla\times\mathbf F)=0$.

En el plano, la primera dice que $\operatorname{rot}\nabla f=f_{yx}-f_{xy}=0$.

**Demostración · [Teorema 9.14](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#cv09-identidades).** Por el teorema de Schwarz ([capítulo 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html)), para funciones $C^2$ las derivadas cruzadas no dependen del orden.

1. Con $\nabla f=(f_x,f_y,f_z)$ en [(9.4)](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#eq:cv09-rot), la primera componente es $\partial_y f_z-\partial_z f_y=f_{zy}-f_{yz}=0$, y las otras dos se anulan igual.
2. $\nabla\cdot(\nabla\times\mathbf F)=\partial_x(R_y-Q_z)+\partial_y(P_z-R_x)+\partial_z(Q_x-P_y)=(R_{yx}-R_{xy})+(P_{zy}-P_{yz})+(Q_{xz}-Q_{zx})=0$. $\blacksquare$

∎

*Diagrama: **Gradiente, rotacional y divergencia: dos pasos seguidos dan cero.** Una función pasa por $\nabla$ y da un campo; un campo pasa por $\nabla\times$ y da otro; un campo pasa por $\nabla\cdot$ y da una función. Saltar dos flechas da $0$. En cambio $\operatorname{div}(\nabla f)=\Delta f$, que no es cero en general.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-diagrama-10))

La primera identidad da una prueba rápida para descartar gradientes: si $\operatorname{rot}\mathbf F\ne\mathbf 0$ en algún punto, $\mathbf F$ no es el gradiente de nadie. El viento, con rotacional 2, no tiene potencial. La recíproca es delicada: el remolino tiene rotacional cero y, sin embargo, no es el gradiente de ninguna función en todo el plano sin el origen. Es el tema del [capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html).

> **Laboratorio interactivo: Elige una f y suelta la ruedita en su campo gradiente: no gira en ningún punto, rot(grad f) = 0**
>
> Elige $f$: el mapa muestra sus curvas de nivel y su gradiente. Arrastra la ruedita por todo el mapa o suéltala al azar. Lo que el campo empuja a favor en un lado del borde lo empuja en contra en el otro: la circulación dividida por el área queda en 0. La lectura da las dos parciales cruzadas, iguales. Elige el viento para comparar con un campo que no es gradiente.
>
> Arrastra la ruedita por todo el mapa: con un gradiente, la circulación dividida por el área queda en 0 en todas partes. Elige el viento para comparar.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#09-lab-4

Las identidades se combinan con reglas del producto que salen de la regla del producto de una variable.

**Proposición 9.15** (reglas del producto). Si $f$ es una función y $\mathbf F$ un campo, ambos de clase $C^1$,

$$
\nabla\cdot(f\mathbf F)=\nabla f\cdot\mathbf F+f\,\nabla\cdot\mathbf F,\qquad\nabla\times(f\mathbf F)=\nabla f\times\mathbf F+f\,\nabla\times\mathbf F .
$$

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#cv09-producto).** Para la primera, $\partial_x(fP)=f_xP+fP_x$, y lo mismo con $Q$ y $R$; al sumar, los primeros términos forman $\nabla f\cdot\mathbf F$ y los segundos $f\operatorname{div}\mathbf F$. La segunda se prueba igual, componente por componente. $\blacksquare$

∎

> **En la práctica.** **Las ecuaciones de Maxwell y el pronóstico del tiempo.** Las cuatro ecuaciones de Maxwell, que gobiernan toda la electricidad, el magnetismo y la luz, se escriben con divergencias y rotacionales: $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ (las cargas son fuentes del campo eléctrico), $\nabla\cdot\mathbf B=0$ (no hay fuentes magnéticas, por eso $\mathbf B$ es un rotacional), $\nabla\times\mathbf E=-\partial_t\mathbf B$ y $\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\partial_t\mathbf E$. Los simuladores de antenas y circuitos de alta frecuencia las resuelven en una malla. Los modelos meteorológicos, como el GFS, calculan en cada punto la **vorticidad** (*vorticity*), el rotacional del viento, que marca dónde se forman ciclones, y la divergencia, que se relaciona con el aire que sube o baja. Y la **diferenciación automática** (*automatic differentiation*) de bibliotecas como PyTorch o JAX (la de Google para cálculo numérico) da la jacobiana completa de un campo: la divergencia es su traza.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Calcula la divergencia y el rotacional (escalar) de $\mathbf F=(x^2y,\;xy^2)$. ¿En qué puntos gira el campo en sentido antihorario?

**Pista.** $P_x=2xy$, $Q_y=2xy$; $Q_x=y^2$, $P_y=x^2$.

**Solución.** $\operatorname{div}\mathbf F=4xy$ y $\operatorname{rot}\mathbf F=y^2-x^2$. Gira en sentido antihorario donde $|y|>|x|$, en las regiones de arriba y de abajo entre las diagonales.

**Ejercicio 9.2** ★☆☆. Calcula $\nabla\times\mathbf F$ para $\mathbf F=(yz,\,xz,\,xy)$ y explica el resultado con el teorema de las identidades.

**Pista.** Busca una función cuyo gradiente sea $\mathbf F$.

**Solución.** $\nabla\times\mathbf F=(x-x,\;y-y,\;z-z)=\mathbf 0$. No es casualidad: $\mathbf F=\nabla(xyz)$, y un gradiente $C^2$ tiene rotacional nulo.

**Ejercicio 9.3** ★☆☆. Comprueba que $\mathbf r(t)=(\cos t,\sin t)$ es una línea de flujo de $(-y,x)$ y que $\mathbf r(t)=(e^t,e^{-t})$ lo es de la silla $(x,-y)$. ¿Sobre qué curvas viajan las partículas de la silla?

**Pista.** Deriva y compara con el campo evaluado en $\mathbf r(t)$. Para la silla, multiplica las dos coordenadas.

**Solución.** $(\cos t,\sin t)'=(-\sin t,\cos t)=(-y,x)$. $(e^t,e^{-t})'=(e^t,-e^{-t})=(x,-y)$. Como $(xy)'=x'y+xy'=xy-xy=0$, el producto $xy$ es constante: las partículas viajan sobre las hipérbolas $xy=c$ (y sobre los ejes, si $c=0$).

**Ejercicio 9.4** ★★☆. ¿Dónde se anula $\Delta h$ en la sierra? Describe las regiones donde $\Delta h>0$ y $\Delta h<0$ y relaciónalas con la forma del relieve.

**Pista.** $\Delta h=2-12x^2$ no depende de $y$.

**Solución.** $\Delta h=0$ en las rectas $x=\pm1/\sqrt6\approx\pm0{,}408$. Entre ellas, la franja que contiene al Paso, $\Delta h>0$: cada punto está por debajo del promedio de sus vecinos, como en el fondo de un valle. Afuera, donde están los cerros, $\Delta h<0$: el relieve se curva hacia abajo en promedio.

**Ejercicio 9.5** ★★☆. Usa la fórmula radial del plano para probar que $u=\ln\sqrt{x^2+y^2}$ es armónica fuera del origen.

**Pista.** $u=f(r)$ con $f(r)=\ln r$. En el plano, $\Delta u=f''+\frac1rf'$.

**Solución.** $f'(r)=1/r$ y $f''(r)=-1/r^2$, así que $\Delta u=-\frac1{r^2}+\frac1r\cdot\frac1r=0$ para $r>0$.

**Ejercicio 9.6** ★★☆. Verifica que $\nabla\cdot(\nabla\times\mathbf F)=0$ para $\mathbf F=(xy,\,yz,\,zx)$, calculando primero el rotacional.

**Pista.** Usa [(9.4)](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html#eq:cv09-rot) con $P=xy$, $Q=yz$, $R=zx$.

**Solución.** $\nabla\times\mathbf F=(0-y,\;0-z,\;0-x)=(-y,-z,-x)$, y su divergencia es $0+0+0=0$.

**Ejercicio 9.7** ★★★. Con la regla del producto, calcula $\nabla\cdot(\rho^p\,\mathbf x)$ donde $\mathbf x=(x,y,z)$ y $\rho=\|\mathbf x\|$. ¿Para qué $p$ es cero fuera del origen? Interpreta el resultado para la gravedad.

**Pista.** $\nabla\rho^p=p\rho^{p-2}\mathbf x$ y $\nabla\cdot\mathbf x=3$.

**Solución.** $\nabla\cdot(\rho^p\mathbf x)=p\rho^{p-2}\mathbf x\cdot\mathbf x+3\rho^p=(p+3)\rho^p$. Es cero para $p=-3$: el campo gravitatorio $-GM\,\mathbf x/\rho^3$ tiene divergencia nula fuera de la masa. Fuera del planeta no hay fuentes ni sumideros de gravedad; toda la «fuente» está en el origen, algo que el teorema de Gauss del [capítulo 12](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) convierte en la ley de Gauss.

**Ejercicio 9.8** ★★★. Escribe el viento como suma $\mathbf W=\nabla\varphi+\mathbf G$, donde $\nabla\varphi$ no gira y $\mathbf G$ no tiene fuentes. Calcula la divergencia y el rotacional de cada parte.

**Pista.** Separa $(x-y,\,x+y)=(x,y)+(-y,x)$.

**Solución.** $(x,y)=\nabla\varphi$ con $\varphi=\frac12(x^2+y^2)$: divergencia 2 y rotacional 0. $\mathbf G=(-y,x)$: divergencia 0 y rotacional 2. Las divergencias y los rotacionales se suman: $\mathbf W$ tiene divergencia 2, toda de la parte gradiente, y rotacional 2, todo de la parte que gira. El viento es una fuente más un remolino rígido, y por eso sus líneas son espirales.

## Con la IA

### Prompt para la IA: Revisar mis cálculos de divergencia y rotacional

```
Voy a calcular la divergencia y el rotacional de cinco campos del plano y del espacio que yo elija. No me des las respuestas: revisa cada derivada parcial que escriba, dime si confundí el orden en la fórmula del rotacional y pídeme que interprete cada resultado con una ruedita de paletas o con una cajita. Empieza pidiéndome el primer campo.
```

### Prompt para la IA: Campos en la física

```
Dame cuatro campos vectoriales de la física o la ingeniería (por ejemplo, el campo eléctrico de una carga, el flujo de agua en una tubería, el viento alrededor de un huracán y el campo magnético de un cable). Para cada uno, pídeme que adivine si su divergencia y su rotacional son cero o no, y luego corrígeme con la cuenta.
```

## La idea clave

Un campo vectorial pone una flecha en cada punto, y sus líneas de flujo son los caminos que siguen las partículas arrastradas. Dos derivadas resumen lo que pasa cerca de cada punto: la divergencia, $P_x+Q_y+R_z$, es el flujo que sale por unidad de volumen, y el rotacional, $Q_x-P_y$ en el plano, es la circulación por unidad de área, el doble de la velocidad con que gira una ruedita. El viento de la sierra tiene las dos iguales a 2: sale y gira, en espirales. El laplaciano, la divergencia del gradiente, compara cada punto con el promedio de sus vecinos. Y por Schwarz, dos pasos seguidos dan cero: un gradiente no gira y un rotacional no tiene fuentes. La divergencia mide cuánto sale de un punto y el rotacional cuánto gira alrededor de él.

## Pruébate

### Pruébate

- **¿Qué es una línea de flujo de un campo $\mathbf F$?**
  Respuesta: Una curva cuya velocidad en cada instante es el campo en el punto donde está: $\mathbf r'(t)=\mathbf F(\mathbf r(t))$.
- **¿Cuánto valen la divergencia y el rotacional del viento $\mathbf W=(x-y,x+y)$?**
  Respuesta: Los dos valen 2 en todos los puntos.
- **¿Por qué la cizalla $(y,0)$ tiene rotacional distinto de cero si sus líneas de flujo son rectas?**
  Respuesta: Porque el campo empuja más arriba que abajo: una ruedita gira. Girar no es curvarse.
- **¿Qué significa $\Delta f(\mathbf a)<0$?**
  Respuesta: Que $f(\mathbf a)$ está por encima del promedio de sus vecinos, como en una cumbre.
- **¿Cuánto vale $\Delta(1/\rho)$ fuera del origen?**
  Respuesta: $0$: con $p=-1$, $p(p+1)\rho^{p-2}=0$.
- **¿Por qué el viento no puede ser el gradiente de ninguna función?**
  Respuesta: Porque su rotacional es 2, y el rotacional de un gradiente $C^2$ es cero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de descomposición de Helmholtz y qué condiciones pide al campo?
   Pista: busca «Helmholtz decomposition theorem».
2. ¿Por qué el método de Runge-Kutta clásico tiene un error que baja como la cuarta potencia del paso?
   Pista: busca «Runge-Kutta order four local truncation error».
3. ¿Qué es el principio del máximo para funciones armónicas y qué dice de la temperatura de una placa en equilibrio?
   Pista: busca «maximum principle harmonic functions».
4. ¿Cómo se escriben la divergencia y el rotacional en coordenadas cilíndricas?
   Pista: busca «del in cylindrical and spherical coordinates».
5. ¿Qué es la vorticidad potencial y por qué la usan los meteorólogos para seguir masas de aire?
   Pista: busca «potential vorticity meteorology».
6. ¿Cómo detecta bordes el filtro laplaciano en una imagen y por qué se combina con un suavizado gaussiano?
   Pista: busca «Laplacian of Gaussian edge detection».

## Para saber más

### Para saber más

- [Divergence and Curl (OpenStax Calculus Volume 3)](https://openstax.org/books/calculus-volume-3/pages/6-5-divergence-and-curl) · definiciones, interpretación y ejemplos, en inglés
- [Vector Fields (OpenStax Calculus Volume 3)](https://openstax.org/books/calculus-volume-3/pages/6-1-vector-fields) · campos, gradientes y líneas de flujo, en inglés
- [Divergence and curl (3Blue1Brown)](https://www.youtube.com/watch?v=rB83DpBJQsE) · video con animaciones de fluidos y la conexión con Maxwell, en inglés
- [Del in cylindrical and spherical coordinates](https://en.wikipedia.org/wiki/Del_in_cylindrical_and_spherical_coordinates) · tabla con gradiente, divergencia, rotacional y laplaciano en cada sistema, en inglés
- [sympy.vector](https://docs.sympy.org/latest/modules/vector/index.html) · el módulo de SymPy que usa la práctica, en inglés
- [earth.nullschool.net](https://earth.nullschool.net/) · el viento del planeta en tiempo real, con datos del GFS

---

# Integrales de línea, potenciales e independencia del camino

*Una caminante recorre el sendero del mirador y anota la altura cada cien metros; un ciclista cruza la sierra con el viento a favor en un tramo y en contra en otro. Las dos cuentas son integrales a lo largo de una curva: la primera suma una cantidad por cada trozo de camino, la segunda suma la parte del viento que empuja a lo largo del avance. Este capítulo define las dos, prueba que no dependen de cómo se recorre la curva y responde la pregunta central: cuándo el trabajo de un campo depende solo del punto de partida y del de llegada. La respuesta son los potenciales, y el contraejemplo que lo complica todo es un campo que gira alrededor de un agujero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Integral de línea de un campo escalar respecto de la longitud de arco

El **sendero del mirador** es la circunferencia $\mathbf r(t)=(\cos t,\sin t)$, $0\le t\le2\pi$, que pasa por las dos cumbres de la sierra. ¿Cuál es su altura media? No basta promediar la altura en el tiempo: si la caminante se demora en las cumbres, ese promedio sale alto aunque el sendero no lo sea. Hay que promediar por **distancia recorrida**.

> **Imagínalo así.** Imagina que la caminante lleva un altímetro que anota la altura cada cien metros, no cada minuto. Si se detiene a mirar el paisaje, el aparato no anota nada; si corre, anota igual cada cien metros. Al final suma las anotaciones y divide por la cantidad: eso es un promedio por distancia. La integral de línea respecto de la longitud de arco es lo que daría ese altímetro con anotaciones infinitamente juntas.

Se corta la curva $C$ en arcos chicos de longitudes $\Delta s_i$, se elige un punto $P_i$ en cada uno y se suma $f(P_i)\,\Delta s_i$. Si la curva es $\mathbf r:[a,b]\to\mathbb R^n$ de clase $C^1$, cada arco mide aproximadamente $|\mathbf r'(t_i)|\,\Delta t_i$ (la longitud de arco del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html)), y la suma se vuelve una integral de una variable.

**Definición 10.1** (integral de línea respecto de la longitud de arco). Sea $C$ una curva dada por $\mathbf r:[a,b]\to\mathbb R^n$ de clase $C^1$ por trozos y $f$ continua sobre $C$. La **integral de línea de $f$ respecto de la longitud de arco** (*line integral with respect to arc length*) es

$$
\int_Cf\,ds=\int_a^bf(\mathbf r(t))\,|\mathbf r'(t)|\,dt .\tag{10.1}
$$

Con $f=1$ da la longitud de $C$. Si $C$ es la unión de curvas $C_1,\dots,C_k$ unidas por sus extremos, la integral es la suma de las integrales sobre cada una.

*Diagrama: **Cortar la curva en arcos, multiplicar y sumar.** La curva de $A$ a $B$ cortada en seis arcos $\Delta s_i$ con un punto de muestra $P_i$ en cada uno. La suma $\sum f(P_i)\Delta s_i$ tiende a $\int_Cf\,ds$; abajo, el intervalo $[a,b]$ cuyos cortes la parametrización lleva a la curva, con $\Delta s_i\approx|\mathbf r'(t_i)|\Delta t_i$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-2))

**Ejemplo 10.2** (la altura media del sendero). En el sendero, $|\mathbf r'(t)|=|(-\sin t,\cos t)|=1$ y la altura es $h(\cos t,\sin t)=4-(\cos^2t-1)^2-\sin^2t=4-\sin^2t-\sin^4t$. Con $\int_0^{2\pi}\sin^2t\,dt=\pi$ e $\int_0^{2\pi}\sin^4t\,dt=3\pi/4$ ([técnicas de integración](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)),

$$
\int_Ch\,ds=8\pi-\pi-\frac{3\pi}4=\frac{25\pi}4\approx19{,}63 .
$$

Dividida por la longitud $2\pi$, la altura media del sendero es $25/8=3{,}125$ hectómetros: 312,5 m. El sendero sube a 400 m en las cumbres y baja a 200 m en $(0,\pm1)$.

*Diagrama: **La integral ∫ h ds es el área de una cortina.** Sobre el sendero, una cortina que sube en cada punto hasta la altura de la sierra: 4 en las cumbres, 2 en $(0,\pm1)$. Su área es $25\pi/4\approx19{,}63$, y dividida por $2\pi$ da la altura media, $3{,}125$ hm.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-1))

Si $f\ge0$, la integral es el área de esa cortina vertical. Si $f$ es una **densidad lineal** (*linear density*), gramos por centímetro de un alambre, la integral es su masa.

**Ejemplo 10.3** (la masa de un resorte). Un alambre tiene forma de hélice, $\mathbf r(t)=(\cos t,\sin t,t)$ con $0\le t\le2\pi$, y es más pesado arriba: su densidad es $\delta(x,y,z)=z$. Como $|\mathbf r'(t)|=|(-\sin t,\cos t,1)|=\sqrt2$,

$$
m=\int_C\delta\,ds=\int_0^{2\pi}t\sqrt2\,dt=2\sqrt2\,\pi^2\approx27{,}92 .
$$

Su centro de masa tiene coordenadas $\bar x=\frac1m\int_Cx\,\delta\,ds$, y lo mismo para $y$ y $z$.

> **Laboratorio interactivo: Pinta la densidad de un alambre curvo y mira su masa como integral respecto de la longitud de arco**
>
> Elige el alambre (un resorte con forma de hélice o un anillo sobre el sendero), la densidad y la cantidad de vueltas. El alambre se pinta de azul donde es liviano y de naranja donde es pesado, y se dibujan los $n$ trozos de la suma de Riemann con su punto medio. La lectura da la masa, la suma con $n$ trozos, su error, la longitud y el centro de masa, marcado con una cruz verde. Gira la vista arrastrando.
>
> Sube n y mira la suma de trozos acercarse a la masa. Cambia la densidad y mira moverse el centro de masa.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-lab-3

## Integral de línea de un campo vectorial: el trabajo

Un ciclista cruza la sierra con viento. El viento que sopla de frente lo frena; el que sopla de atrás lo ayuda; el que sopla de costado lo despeina, pero no lo adelanta ni lo atrasa. Lo que cuenta es la **componente del viento a lo largo del camino**.

**Definición 10.4** (integral de línea de un campo vectorial). Sea $C$ una curva orientada dada por $\mathbf r:[a,b]\to\mathbb R^n$ de clase $C^1$ por trozos, y $\mathbf F$ un campo continuo sobre $C$. La **integral de línea** (*line integral*) de $\mathbf F$ a lo largo de $C$ es

$$
\int_C\mathbf F\cdot d\mathbf r=\int_a^b\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt .\tag{10.2}
$$

Si $\mathbf F$ es una fuerza, es el **trabajo** (*work*) que hace sobre una partícula que recorre $C$. Si la curva es cerrada se escribe $\oint_C$ y se llama **circulación**. En el plano, con $\mathbf F=(P,Q)$, se escribe también $\int_CP\,dx+Q\,dy$.

Donde $\mathbf r'\neq\mathbf 0$, el vector $\mathbf T=\mathbf r'/|\mathbf r'|$ es la tangente unitaria y $\mathbf F\cdot\mathbf r'\,dt=(\mathbf F\cdot\mathbf T)\,|\mathbf r'|\,dt$. Por eso

$$
\int_C\mathbf F\cdot d\mathbf r=\int_C\mathbf F\cdot\mathbf T\,ds:
$$

el trabajo es la integral, respecto de la longitud de arco, de la componente tangente del campo.

**Ejemplo 10.5** (el viento por la ruta norte). La **ruta norte** va del Paso $(0,0)$ a $(1/2,1/2)$ y de ahí al Cerro Este $(1,0)$. Con el viento $\mathbf W=(x-y,x+y)$:

- Primer tramo, $\mathbf r(s)=(s/2,s/2)$, $0\le s\le1$: $\mathbf W=(0,s)$, $\mathbf r'=(1/2,1/2)$ y $\mathbf W\cdot\mathbf r'=s/2$. Aporta $\int_0^1\frac s2\,ds=\frac14$.
- Segundo tramo, $\mathbf r(s)=(\frac12+\frac s2,\frac12-\frac s2)$: $\mathbf W=(s,1)$, $\mathbf r'=(1/2,-1/2)$ y $\mathbf W\cdot\mathbf r'=\frac s2-\frac12$. Aporta $\frac14-\frac12=-\frac14$.

El viento ayuda en el primer tramo y estorba en el segundo: el trabajo total es $0$. Por la ruta recta $\mathbf r(s)=(s,0)$, $\mathbf W\cdot\mathbf r'=s$ y el trabajo es $\frac12$.

*Diagrama: **El trabajo suma solo la parte del campo que va a lo largo del camino.** El viento (azul) en varios puntos de la ruta norte y su componente tangente: verde a favor en el primer tramo, rosa en contra en el segundo. Los aportes son $1/4$ y $-1/4$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-3))

Por el sendero del mirador, $\mathbf W(\cos t,\sin t)\cdot(-\sin t,\cos t)=(\cos t-\sin t)(-\sin t)+(\cos t+\sin t)\cos t=1$, y la circulación del viento es $\oint\mathbf W\cdot d\mathbf r=2\pi$. El viento empuja a favor en toda la vuelta.

> **Laboratorio interactivo: Parte el camino en segmentos y mira sumarse F·Δr en cada uno hasta dar el trabajo**
>
> Elige el camino (el sendero, la ruta recta, la norte o una parábola) y el campo. El camino se parte en $n$ segmentos $\Delta\mathbf r$: cada uno es verde si el campo en su punto medio empuja a favor y rosa si empuja en contra. La lectura da la suma de los $\mathbf F\cdot\Delta\mathbf r$, separada en aportes a favor y en contra, y el error contra el valor exacto. Con el gradiente de la sierra, mira qué pasa en el sendero, que vuelve al punto de partida.
>
> Sube n: los segmentos se pegan al camino y la suma se acerca al valor de la integral de línea.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-lab-4

## Curvas rectificables y la independencia de la parametrización

Todo lo anterior supuso curvas $C^1$, donde la longitud es $\int|\mathbf r'|$. ¿Toda curva continua tiene longitud? No.

**Definición 10.6** (curva rectificable). Sea $\mathbf r:[a,b]\to\mathbb R^n$ continua. Para cada partición $P=\{a=t_0<t_1<\dots<t_k=b\}$, la poligonal inscrita mide $\ell(P)=\sum_i|\mathbf r(t_i)-\mathbf r(t_{i-1})|$. La curva es **rectificable** (*rectifiable*) si $L=\sup_P\ell(P)$ es finito, y entonces $L$ es su **longitud**.

**Teorema 10.7** (las curvas C¹ son rectificables). Si $\mathbf r$ es de clase $C^1$ en $[a,b]$, la curva es rectificable y su longitud es $\int_a^b|\mathbf r'(t)|\,dt$.

La idea: cada lado de una poligonal inscrita es más corto que el arco que subtiende, y cuando la partición se afina, cada lado se parece a $|\mathbf r'|\Delta t$.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-c1-rectificable).** *Cota superior.* Por el teorema fundamental aplicado a cada componente, $\mathbf r(t_i)-\mathbf r(t_{i-1})=\int_{t_{i-1}}^{t_i}\mathbf r'(t)\,dt$, y la norma de una integral es menor o igual que la integral de la norma. Sumando, $\ell(P)\le\int_a^b|\mathbf r'|$ para toda $P$, así que $L\le\int_a^b|\mathbf r'|$.

*Cota inferior.* $\mathbf r'$ es uniformemente continua en $[a,b]$ ([Análisis real](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html)): dado $\varepsilon>0$ hay $\delta$ con $|\mathbf r'(t)-\mathbf r'(u)|<\varepsilon$ si $|t-u|<\delta$. Si $\|P\|<\delta$, en cada trozo

$$
|\mathbf r(t_i)-\mathbf r(t_{i-1})|\ge|\mathbf r'(t_i)|\Delta t_i-\Bigl|\int_{t_{i-1}}^{t_i}\bigl(\mathbf r'(t)-\mathbf r'(t_i)\bigr)dt\Bigr|\ge|\mathbf r'(t_i)|\Delta t_i-\varepsilon\Delta t_i .
$$

Sumando, $\ell(P)\ge\sum|\mathbf r'(t_i)|\Delta t_i-\varepsilon(b-a)$. La suma es de Riemann para $|\mathbf r'|$, que es continua; con particiones finas está tan cerca de la integral como se quiera. Así $L\ge\int_a^b|\mathbf r'|-2\varepsilon(b-a)$ para todo $\varepsilon$. $\blacksquare$

∎

**Ejemplo 10.8** (una curva continua sin longitud). La gráfica de $y=x\sin(1/x)$ en $(0,1/2]$, con $y(0)=0$, es continua. En $x_k=\frac1{(k+1/2)\pi}$ vale $\pm x_k$, con signos que se alternan. El lado de la poligonal entre dos de esos puntos mide al menos la diferencia de alturas, $x_k+x_{k+1}$, y $\sum x_k=\sum\frac1{(k+1/2)\pi}$ diverge como la serie armónica. La poligonal por los picos mide $2{,}05$ con 10 picos, $3{,}45$ con 100, $4{,}91$ con 1000 y $6{,}37$ con 10 000: no hay tope, la curva no es rectificable.

*Diagrama: **Una curva continua sin longitud.** La gráfica de $x\sin(1/x)$, que oscila cada vez más rápido entre las rectas $y=\pm x$, con la poligonal que pasa por sus picos. La tabla da su longitud con 10, 100, 1000 y 10 000 picos: crece como el logaritmo del número de picos, sin límite.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-5))

En una curva rectificable, $\int_Cf\,ds$ para $f$ continua se define con sumas $\sum f(P_i)\Delta s_i$, donde $\Delta s_i$ es la longitud de cada arco; para curvas $C^1$ por trozos coincide con [(10.1)](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#eq:cv10-ds). Una curva puede describirse con muchas parametrizaciones ([capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html)). Las integrales no se enteran de cuál se usa, salvo por el sentido.

**Teorema 10.9** (independencia de la parametrización). Sea $\mathbf r:[a,b]\to\mathbb R^n$ de clase $C^1$ y $\varphi:[c,d]\to[a,b]$ una biyección $C^1$ con $\varphi'\ne0$, y sea $\boldsymbol\rho=\mathbf r\circ\varphi$.

1. Las integrales respecto de la longitud de arco coinciden: $\int_c^df(\boldsymbol\rho(u))|\boldsymbol\rho'(u)|\,du=\int_a^bf(\mathbf r(t))|\mathbf r'(t)|\,dt$.
2. Si $\varphi'>0$ (se conserva el sentido), las integrales de $\mathbf F\cdot d\mathbf r$ coinciden; si $\varphi'<0$ (se invierte), cambian de signo: $\int_{-C}\mathbf F\cdot d\mathbf r=-\int_C\mathbf F\cdot d\mathbf r$.

**Demostración · [Teorema 10.9](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-reparam).** Por la regla de la cadena, $\boldsymbol\rho'(u)=\mathbf r'(\varphi(u))\,\varphi'(u)$. Si $\varphi'>0$, $\varphi(c)=a$ y $\varphi(d)=b$, y la sustitución $t=\varphi(u)$ da

$$
\int_c^d\mathbf F(\mathbf r(\varphi(u)))\cdot\mathbf r'(\varphi(u))\,\varphi'(u)\,du=\int_a^b\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt .
$$

Si $\varphi'<0$, $\varphi(c)=b$ y $\varphi(d)=a$: la misma sustitución deja los límites invertidos y aparece un signo menos. Para $ds$, el factor es $|\boldsymbol\rho'(u)|=|\mathbf r'(\varphi(u))|\,|\varphi'(u)|$: si $\varphi'<0$, el valor absoluto da $-\varphi'$, que compensa los límites invertidos, y no hay cambio de signo. $\blacksquare$

∎

*Diagrama: **La orientación: ∫ f ds no la ve, ∫ F · dr sí.** La mitad norte del sendero, recorrida del Cerro Este al Oeste y al revés. La integral de la altura da $25\pi/8$ en los dos sentidos; el trabajo del viento, $\pi$ y $-\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-4))

Recorrer el sendero dos veces más rápido, $\boldsymbol\rho(u)=(\cos2u,\sin2u)$ con $0\le u\le\pi$, da otra vez $25\pi/4$ y $2\pi$: el doble de rapidez se compensa con la mitad de tiempo.

## Campos conservativos y funciones potenciales

El gradiente de la sierra empuja siempre cuesta arriba. Su trabajo debería ser lo que se sube, sin importar por dónde. Los campos que son gradientes tienen nombre propio.

**Definición 10.10** (campo conservativo y potencial). Un campo continuo $\mathbf F$ en un abierto $D$ es **conservativo** (*conservative*) si existe $f:D\to\mathbb R$ de clase $C^1$ con $\nabla f=\mathbf F$ en $D$. La función $f$ es una **función potencial** (*potential function*) de $\mathbf F$; si $D$ es conexo, dos potenciales difieren en una constante.

En física se usa la energía potencial $U=-f$, con $\mathbf F=-\nabla U$: la gravedad cerca del suelo, $(0,0,-mg)$, es $-\nabla(mgz)$. Un ejemplo: $\nabla h$ es conservativo con potencial $h$. Un contraejemplo: el viento no lo es, por lo que sigue.

**Proposición 10.11** (condición necesaria). Si $\mathbf F=(P,Q)$ es de clase $C^1$ y conservativo en $D$, entonces $\dfrac{\partial P}{\partial y}=\dfrac{\partial Q}{\partial x}$ en $D$. En el espacio, $\nabla\times\mathbf F=\mathbf 0$.

**Demostración · [Proposición 10.11](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-necesaria).** Si $\nabla f=\mathbf F$ con $\mathbf F$ de clase $C^1$, entonces $f$ es $C^2$ y, por Schwarz, $P_y=f_{xy}=f_{yx}=Q_x$. En el espacio es la identidad $\nabla\times\nabla f=\mathbf 0$ del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html). $\blacksquare$

∎

El viento tiene $P_y=-1$ y $Q_x=1$: no es conservativo. El campo $\mathbf F=(2xy+1,\;x^2+3y^2)$ pasa la prueba, $P_y=2x=Q_x$. Para encontrar su potencial se integra $P$ en $x$ dejando una «constante» que puede depender de $y$:

$$
f=\int(2xy+1)\,dx=x^2y+x+g(y),\qquad f_y=x^2+g'(y)=x^2+3y^2\ \Rightarrow\ g'(y)=3y^2 .
$$

Con $g=y^3$, el potencial es $f(x,y)=x^2y+x+y^3$. Si $g'(y)$ hubiera salido con $x$, no habría potencial.

¿Basta la condición $P_y=Q_x$? En un rectángulo, sí.

**Teorema 10.12** (potencial en un rectángulo). Sea $D$ un rectángulo abierto, o un disco abierto, y $\mathbf F=(P,Q)$ de clase $C^1$ en $D$ con $P_y=Q_x$. Entonces $\mathbf F$ es conservativo en $D$.

La idea es caminar en escalera desde un punto fijo: primero en horizontal, después en vertical, y llamar potencial al trabajo de ese recorrido.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-rectangulo).** Sea $(x_0,y_0)$ el centro de $D$. Para $(x,y)\in D$, el punto $(x,y_0)$ y los segmentos de $(x_0,y_0)$ a $(x,y_0)$ y de $(x,y_0)$ a $(x,y)$ están en $D$ (en el disco, porque es convexo y $(x,y_0)$ está más cerca del centro que $(x,y)$). Se define

$$
f(x,y)=\int_{x_0}^xP(t,y_0)\,dt+\int_{y_0}^yQ(x,s)\,ds .
$$

Por el teorema fundamental, $f_y(x,y)=Q(x,y)$. Para derivar en $x$, el primer término da $P(x,y_0)$ y en el segundo se deriva bajo el signo integral (regla de Leibniz, [capítulo 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)), lo que se puede porque $Q_x$ es continua:

$$
f_x(x,y)=P(x,y_0)+\int_{y_0}^yQ_x(x,s)\,ds=P(x,y_0)+\int_{y_0}^yP_y(x,s)\,ds=P(x,y_0)+P(x,y)-P(x,y_0)=P(x,y).
$$

Así $\nabla f=\mathbf F$. $\blacksquare$

∎

*Diagrama: **Cómo se construye un potencial.** A la izquierda, si el trabajo no depende del camino, $f(x,y)$ es el trabajo desde un punto fijo $\mathbf a$; un último tramo horizontal hasta $(x+\Delta x,y)$ muestra que $\partial f/\partial x=P$. A la derecha, en un rectángulo con $P_y=Q_x$, el camino en escalera define $f$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-9))

> **Laboratorio interactivo: Busca el potencial paso a paso: integra P en x, deriva en y y ajusta, para un campo que tú das**
>
> Escribe $P$ y $Q$ como polinomios en $x$ e $y$, o elige un ejemplo. La lectura hace la prueba de las parciales cruzadas, integra $P$ en $x$, deriva en $y$, despeja $g'(y)$ y, si no depende de $x$, integra y da el potencial con su comprobación. El dibujo muestra el campo y, si hay potencial, sus curvas de nivel, que las flechas cortan en ángulo recto. Con el viento, mira en qué paso falla.
>
> Escribe polinomios en x e y: por ejemplo `3x^2y - y^3 + 1/2x`. Se aceptan +, −, ^, fracciones y el producto pegado o con *.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-lab-5

## Independencia del camino y el teorema fundamental para integrales de línea

El teorema fundamental del cálculo dice que integrar una derivada da la diferencia de los valores en los extremos. Para integrales de línea dice lo mismo, con el gradiente en el lugar de la derivada.

**Teorema 10.13** (teorema fundamental para integrales de línea). Sea $f$ de clase $C^1$ en un abierto $D$ y $C\subset D$ una curva de clase $C^1$ por trozos que va de $A$ a $B$. Entonces

$$
\int_C\nabla f\cdot d\mathbf r=f(B)-f(A).\tag{10.3}
$$

En particular, si $C$ es cerrada, $\oint_C\nabla f\cdot d\mathbf r=0$.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-tfc).** Sea $\mathbf r:[a,b]\to D$ una parametrización $C^1$ y $g(t)=f(\mathbf r(t))$. Por la regla de la cadena ([capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)), $g'(t)=\nabla f(\mathbf r(t))\cdot\mathbf r'(t)$, que es continua. Por el teorema fundamental del cálculo,

$$
\int_C\nabla f\cdot d\mathbf r=\int_a^bg'(t)\,dt=g(b)-g(a)=f(B)-f(A).
$$

Si la curva es $C^1$ por trozos, con puntos intermedios $A=Q_0,Q_1,\dots,Q_k=B$, cada trozo aporta $f(Q_j)-f(Q_{j-1})$ y la suma es telescópica. $\blacksquare$

∎

**Ejemplo 10.14** (lo que sube la caminante). El trabajo de $\nabla h$ del Paso al Cerro Este es $h(1,0)-h(0,0)=4-3=1$, por cualquier camino. Por la ruta norte la caminante sube $h(1/2,1/2)-h(0,0)=\frac{51}{16}-3=\frac3{16}$ en el primer tramo y $4-\frac{51}{16}=\frac{13}{16}$ en el segundo: $1$ en total, sin calcular ninguna integral.

*Diagrama: **El trabajo de ∇h es lo que sube el perfil de altura.** La ruta norte en el mapa y, a la derecha, el perfil $g(t)=h(\mathbf r(t))$: de 3 en el Paso a $51/16$ al cambiar de tramo y a 4 en el cerro. Su pendiente es $\nabla h\cdot\mathbf r'$, el integrando del trabajo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-8))

*Diagrama: **Tres rutas del Paso al Cerro Este.** Las rutas norte, recta y sur sobre el mapa. Para $\nabla h$ las tres dan trabajo 1; para el viento dan $0$, $1/2$ y $1$. Ir por el norte y volver por el sur es un camino cerrado con circulación $0-1=-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-6))

Un abierto $D$ es **conexo** (*connected*) si dos puntos cualesquiera se unen con una poligonal dentro de $D$ (la topología de $\mathbb R^n$ está en el [capítulo 2](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html)). El teorema que sigue es el centro del capítulo.

**Teorema 10.15** (independencia del camino). Sea $\mathbf F$ continuo en un abierto conexo $D$. Son equivalentes:

1. $\mathbf F$ es conservativo en $D$.
2. $\int_C\mathbf F\cdot d\mathbf r$ depende solo de los extremos de $C$, para toda curva $C\subset D$ de clase $C^1$ por trozos.
3. $\oint_C\mathbf F\cdot d\mathbf r=0$ para toda curva cerrada $C\subset D$ de clase $C^1$ por trozos.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-equivalencias).** ($1\Rightarrow2$) Es el [Teorema 10.13](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-tfc).

($2\Leftrightarrow3$) Dos curvas $C_1$ y $C_2$ de $A$ a $B$ forman la curva cerrada $C_1$ seguida de $-C_2$, y por el [Teorema 10.9](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-reparam) su circulación es $\int_{C_1}-\int_{C_2}$. Una es cero si y solo si las dos integrales coinciden. Toda curva cerrada se parte así eligiendo dos puntos sobre ella.

($2\Rightarrow1$) Se fija $\mathbf a\in D$ y se define $f(\mathbf x)=\int_C\mathbf F\cdot d\mathbf r$ con $C$ cualquier poligonal de $\mathbf a$ a $\mathbf x$ en $D$; por (2) no depende de cuál. Sea $B(\mathbf x,r)\subset D$. Para $|\Delta x|<r$, se llega a $(x+\Delta x,y)$ siguiendo el camino hasta $\mathbf x$ y después el segmento horizontal, donde $d\mathbf r=(dt,0)$:

$$
\frac{f(x+\Delta x,y)-f(x,y)}{\Delta x}=\frac1{\Delta x}\int_x^{x+\Delta x}P(t,y)\,dt\ \longrightarrow\ P(x,y),
$$

por la continuidad de $P$ (el valor medio de una función continua en un intervalo que se achica tiende a su valor en el punto). Igual con un segmento vertical, $f_y=Q$, y en el espacio con la tercera coordenada. Las parciales son continuas, así que $f$ es $C^1$ y $\nabla f=\mathbf F$. $\blacksquare$

∎

> **Laboratorio interactivo: Dibuja dos caminos entre los mismos puntos y compara el trabajo en un campo conservativo y en uno que no lo es**
>
> Elige el campo. El camino 1 va recto del Paso al Cerro Este; el camino 2 es una curva que doblas arrastrando su punto de control naranja. Abajo, la sierra en 3D con los dos caminos levantados sobre el relieve (gírala arrastrando). La lectura da el trabajo por cada camino y su diferencia, que es la circulación del camino cerrado que forman. Con $\nabla h$ los dos dan 1 aunque dobles el camino 2 como quieras.
>
> Arrastra el punto naranja para doblar el camino 2. En la vista 3D, arrastra para girar el relieve.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-lab-1

## El campo que gira alrededor del origen: rotacional nulo sin potencial

¿Basta siempre $P_y=Q_x$? El [Teorema 10.12](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-rectangulo) la pide en un rectángulo o un disco. Fuera de ellos puede fallar, y el contraejemplo es un clásico. En el plano sin el origen, $D=\mathbb R^2\setminus\{\mathbf 0\}$, sea

$$
\mathbf F(x,y)=\left(\frac{-y}{x^2+y^2},\;\frac{x}{x^2+y^2}\right).\tag{10.4}
$$

Es el remolino del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html): $Q_x-P_y=0$ en todo $D$. Pero por la circunferencia de radio $R$, $\mathbf r(t)=(R\cos t,R\sin t)$,

$$
\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)=\frac{-R\sin t}{R^2}(-R\sin t)+\frac{R\cos t}{R^2}(R\cos t)=1,\qquad\oint\mathbf F\cdot d\mathbf r=2\pi .
$$

Una circulación distinta de cero: por el [Teorema 10.15](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-equivalencias), $\mathbf F$ **no es conservativo** en $D$, aunque cumpla la condición necesaria en todos sus puntos. El radio no importa: cada vuelta suma $2\pi$.

**Ejemplo 10.16** (el ángulo es un potencial local). En el semiplano $x>0$, $\mathbf F=\nabla\arctan(y/x)$: el potencial es el ángulo polar $\theta$. Lo mismo vale en el plano sin el semieje negativo de las $x$, con $\theta\in(-\pi,\pi)$. Por la mitad de arriba del círculo unidad, de $(1,0)$ a $(-1,0)$, la integral es $\pi$; por la de abajo, también de $(1,0)$ a $(-1,0)$, es $-\pi$. Los dos caminos están en $D$, y no hay contradicción con el teorema fundamental: ningún potencial sirve en un abierto que contenga a los dos, porque $\theta$ no se puede definir continuo en una vuelta completa.

*Diagrama: **El «potencial» del campo que gira es una escalera de caracol.** La superficie $z=\theta$ sobre una corona alrededor del origen sube $2\pi$ por vuelta. La circunferencia unidad levantada a esa rampa es una hélice que no se cierra: por eso la circulación vale $2\pi$ por vuelta.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-10))

Lo que hace fallar la recíproca es el agujero en el origen. Una curva cerrada que no lo rodea sube por la rampa y vuelve a bajar: su circulación es 0. Una que lo rodea una vez en sentido antihorario da $2\pi$, y una que da $k$ vueltas, $2\pi k$; dividir por $2\pi$ cuenta las vueltas. El [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) lo demuestra con el teorema de Green y prueba que, en regiones sin agujeros, $P_y=Q_x$ sí basta.

> **Laboratorio interactivo: El campo que gira: da vueltas al origen y mira acumularse 2π en cada vuelta**
>
> Elige el camino cerrado (circunferencias de cualquier radio, una flor, una elipse que no rodea el origen, dos vueltas o una vuelta en sentido horario) y mueve «Parte recorrida». A la derecha, la integral acumulada, con líneas en los múltiplos de $2\pi$. Cambia el radio: la vuelta completa sigue dando $2\pi$. Compara con la rotación rígida $(-y,x)$, cuya circulación crece con el área encerrada.
>
> Mueve «Parte recorrida» para dar la vuelta paso a paso. Cambia el radio: con el campo que gira, la vuelta completa sigue dando 2π.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-lab-2

### Práctica (en la terminal): La circulación del campo que gira con SymPy

Vas a comprobar con SymPy que el rotacional del campo que gira es cero y que su circulación por cualquier circunferencia alrededor del origen es $2\pi$, y a comparar con el gradiente de la sierra. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `campo_que_gira.py`:

```
"""El campo que gira, (-y, x)/(x^2 + y^2): rotacional cero y circulación 2*pi.

Uso: python campo_que_gira.py
"""
import sympy as sp
from scipy.integrate import quad

x, y, t = sp.symbols("x y t", real=True)
r = sp.symbols("r", positive=True)
P = -y / (x**2 + y**2)
Q = x / (x**2 + y**2)

print("rotacional Q_x - P_y =", sp.simplify(sp.diff(Q, x) - sp.diff(P, y)))

def circulacion(cx, cy, R):
    """Integral de linea por la circunferencia de centro (cx, cy) y radio R, en sentido antihorario."""
    X, Y = cx + R * sp.cos(t), cy + R * sp.sin(t)
    integrando = (P * sp.diff(X, t) + Q * sp.diff(Y, t)).subs({x: X, y: Y})
    return sp.simplify(sp.integrate(sp.simplify(integrando), (t, 0, 2 * sp.pi)))

print("circunferencia de radio r alrededor del origen:", circulacion(0, 0, r))
for R in (sp.Rational(1, 10), 1, 5):
    print(f"  radio {R}:", circulacion(0, 0, R))

# Una circunferencia que no rodea el origen: centro (3, 0), radio 1
X, Y = 3 + sp.cos(t), sp.sin(t)
integrando = sp.lambdify(t, (P * sp.diff(X, t) + Q * sp.diff(Y, t)).subs({x: X, y: Y}))
print("circunferencia de centro (3, 0) y radio 1 (numerica):", round(quad(integrando, 0, 2 * float(sp.pi))[0], 10) + 0.0)

# Comparacion: el gradiente de la sierra, del Paso al Cerro Este por dos caminos
h = 4 - (x**2 - 1)**2 - y**2
hx, hy = sp.diff(h, x), sp.diff(h, y)
recto = sp.integrate(hx.subs({x: t, y: 0}), (t, 0, 1))
parabola = sp.integrate((hx * 1 + hy * (1 - 2 * t)).subs({x: t, y: t * (1 - t)}), (t, 0, 1))
print("trabajo de grad h, recto y por la parabola:", recto, parabola)
```

2. Córrelo:

```
python campo_que_gira.py
```

En esta máquina, la salida fue:

```
rotacional Q_x - P_y = 0
circunferencia de radio r alrededor del origen: 2*pi
  radio 1/10: 2*pi
  radio 1: 2*pi
  radio 5: 2*pi
circunferencia de centro (3, 0) y radio 1 (numerica): 0.0
trabajo de grad h, recto y por la parabola: 1 1
```

**Qué observar:** la circulación da $2\pi$ con radio simbólico $r$, con $1/10$ y con $5$, aunque el rotacional sea cero: no depende del tamaño, solo de que la curva rodee el origen. La circunferencia de centro $(3,0)$ no lo rodea y da 0. El gradiente de la sierra, en cambio, da 1 por la recta y por la parábola $y=x(1-x)$, como manda el teorema fundamental.

*Diagrama: **¿Es F = (P, Q) conservativo?** Primero se comparan $\partial P/\partial y$ y $\partial Q/\partial x$: si difieren en algún punto, no lo es. Si son iguales y el dominio no tiene agujeros (un rectángulo, un disco), lo es, y el potencial se busca integrando. Si tiene agujeros, se calcula la circulación alrededor de cada uno: todas cero, conservativo; alguna distinta, no, como el campo que gira.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#10-diagrama-7))

## Ecuaciones exactas: la aplicación está en Ecuaciones diferenciales ordinarias

Una ecuación diferencial de la forma $P(x,y)\,dx+Q(x,y)\,dy=0$ se llama **exacta** (*exact equation*) si $(P,Q)$ es un campo conservativo. Si $f$ es su potencial, las soluciones son las curvas de nivel $f(x,y)=c$: a lo largo de ellas $df=P\,dx+Q\,dy=0$. Por ejemplo, $(2xy+1)\,dx+(x^2+3y^2)\,dy=0$ es exacta, con soluciones $x^2y+x+y^3=c$. Cuando la ecuación no es exacta, a veces se la vuelve exacta multiplicándola por un factor. Ese método y sus aplicaciones están en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

La misma idea es la **conservación de la energía**: si la fuerza es $-\nabla U$, la energía cinética más $U$ no cambia a lo largo de la trayectoria, porque el trabajo de la fuerza es $U(A)-U(B)$. De ahí el nombre «conservativo».

> **En la práctica.** **Desnivel, voltaje y el campo de un cable.** Las aplicaciones de deporte calculan el cambio de altura de una ruta con un modelo digital de elevación, como el **SRTM** (*Shuttle Radar Topography Mission*) de la NASA: es $\int\nabla h\cdot d\mathbf r=h(B)-h(A)$ y no depende de la ruta. El **desnivel acumulado**, en cambio, suma solo las subidas, y sí depende de ella. En electricidad, el voltaje entre dos puntos es menos la integral de línea del campo eléctrico, que es conservativo en electrostática. Y el campo magnético de un cable recto con corriente $I$ es $\frac{\mu_0I}{2\pi}\cdot\frac{(-y,x)}{x^2+y^2}$: el campo que gira. Su circulación por cualquier curva que rodee el cable es $\mu_0I$, la ley de Ampère, y es con lo que funcionan las pinzas amperimétricas, que miden la corriente sin tocar el cable.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula $\int_C(x+y)\,ds$ sobre el segmento de $(0,0)$ a $(1,1)$.

**Pista.** $\mathbf r(t)=(t,t)$, $0\le t\le1$, y $|\mathbf r'(t)|=\sqrt2$.

**Solución.** $\int_0^12t\sqrt2\,dt=\sqrt2$.

**Ejercicio 10.2** ★☆☆. Calcula el trabajo de $\mathbf F=(y,x)$ a lo largo de la parábola $y=x^2$ de $(0,0)$ a $(1,1)$, primero con la definición y después con un potencial.

**Pista.** $\mathbf r(t)=(t,t^2)$. ¿De qué función es gradiente $(y,x)$?

**Solución.** $\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)=t^2\cdot1+t\cdot2t=3t^2$, y $\int_0^13t^2\,dt=1$. Con el potencial $f=xy$: $f(1,1)-f(0,0)=1$.

**Ejercicio 10.3** ★☆☆. Calcula la circulación del viento $\mathbf W$ por la circunferencia de radio $R$ centrada en el Paso, en sentido antihorario. ¿Cómo crece con $R$?

**Pista.** Con $\mathbf r(t)=(R\cos t,R\sin t)$, el integrando sale constante.

**Solución.** $\mathbf W\cdot\mathbf r'=(R\cos t-R\sin t)(-R\sin t)+(R\cos t+R\sin t)(R\cos t)=R^2$, y la circulación es $2\pi R^2$: el doble del área encerrada, porque el rotacional del viento es 2 ([capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html)).

**Ejercicio 10.4** ★★☆. Decide si $\mathbf F=(e^xy,\;e^x+2y)$ es conservativo en el plano; si lo es, halla un potencial y el trabajo de $(0,0)$ a $(1,1)$.

**Pista.** Compara $P_y$ con $Q_x$, integra $P$ en $x$ y ajusta con $Q$.

**Solución.** $P_y=e^x=Q_x$ en todo el plano, y la demostración del [Teorema 10.12](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-rectangulo) funciona igual en el plano entero (la escalera nunca sale de él): es conservativo. $\int e^xy\,dx=e^xy+g(y)$; derivando en $y$, $e^x+g'(y)=e^x+2y$ da $g=y^2$. Potencial $f=e^xy+y^2$ y trabajo $f(1,1)-f(0,0)=e+1$.

**Ejercicio 10.5** ★★☆. Calcula $\int_Ch\,ds$ sobre el sendero con la parametrización $\boldsymbol\rho(u)=(\cos2u,\sin2u)$, $0\le u\le\pi$, y comprueba que da $25\pi/4$.

**Pista.** $|\boldsymbol\rho'(u)|=2$. Sustituye $t=2u$.

**Solución.** $\int_0^\pi(4-\sin^22u-\sin^42u)\cdot2\,du$; con $t=2u$, $dt=2\,du$, queda $\int_0^{2\pi}(4-\sin^2t-\sin^4t)\,dt=25\pi/4$, como dice el [Teorema 10.9](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#cv10-reparam).

**Ejercicio 10.6** ★★☆. Calcula el trabajo del viento por la parábola $y=x(1-x)$ del Paso al Cerro Este. Con la ruta recta, deduce la circulación del camino cerrado «parábola de ida, recta de vuelta» y compárala con el doble del área entre las dos curvas.

**Pista.** $\mathbf r(t)=(t,t-t^2)$ da $\mathbf W\cdot\mathbf r'=2t(t-1)^2$. El área entre la parábola y el eje es $\int_0^1(t-t^2)\,dt$.

**Solución.** $\int_0^12t(t-1)^2\,dt=\frac16$. La recta da $\frac12$, así que el camino cerrado (parábola de ida, recta de vuelta) tiene circulación $\frac16-\frac12=-\frac13$. El área encerrada es $\frac16$ y la curva se recorre en sentido horario: $-2\cdot\frac16=-\frac13$. Es el rotacional 2 por el área, con el signo de la orientación: el teorema de Green del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html).

**Ejercicio 10.7** ★★☆. Un resorte $\mathbf r(t)=(\cos t,\sin t,t)$, $0\le t\le2\pi$, tiene densidad $\delta=1+x$. Calcula su masa y la coordenada $\bar x$ de su centro de masa.

**Pista.** $ds=\sqrt2\,dt$, $\int_0^{2\pi}\cos t\,dt=0$ e $\int_0^{2\pi}\cos^2t\,dt=\pi$.

**Solución.** $m=\sqrt2\int_0^{2\pi}(1+\cos t)\,dt=2\sqrt2\,\pi$. $\int_Cx\,\delta\,ds=\sqrt2\int_0^{2\pi}(\cos t+\cos^2t)\,dt=\sqrt2\,\pi$, así que $\bar x=\frac12$: el centro de masa se corre hacia el lado pesado.

**Ejercicio 10.8** ★★★. Prueba que la gráfica de $x\sin(1/x)$ en $[0,1/2]$ (con valor 0 en el origen) no es rectificable, usando los puntos $x_k=\frac1{(k+1/2)\pi}$.

**Pista.** En $x_k$ el seno vale $\pm1$ con signos alternados. La longitud de un segmento es al menos la diferencia de sus alturas.

**Solución.** En $x_k$, $\sin(1/x_k)=\sin((k+\tfrac12)\pi)=(-1)^k$, así que la altura es $(-1)^kx_k$. Entre $x_{k+1}$ y $x_k$ las alturas tienen signos opuestos y el segmento mide al menos $x_k+x_{k+1}\ge x_k$. La poligonal por $x_N,\dots,x_1$ mide al menos $\sum_{k=1}^{N-1}x_k=\frac1\pi\sum_{k=1}^{N-1}\frac1{k+1/2}$, que tiende a infinito como la serie armónica. El supremo de las poligonales inscritas es infinito.

**Ejercicio 10.9** ★★★. Sea $\mathbf F$ el campo que gira [(10.4)](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html#eq:cv10-gira). Prueba que en el semiplano $x>0$ es el gradiente de $\arctan(y/x)$, y explica por qué eso no contradice que $\oint\mathbf F\cdot d\mathbf r=2\pi$ por el círculo unidad.

**Pista.** Deriva $\arctan(y/x)$ con la regla de la cadena. ¿Está el círculo unidad dentro del semiplano?

**Solución.** $\partial_x\arctan(y/x)=\frac{-y/x^2}{1+y^2/x^2}=\frac{-y}{x^2+y^2}$ y $\partial_y\arctan(y/x)=\frac{1/x}{1+y^2/x^2}=\frac{x}{x^2+y^2}$. El potencial vale solo en $x>0$, y el círculo unidad sale de ese semiplano: el teorema fundamental no se aplica a él. Ningún potencial sirve en un dominio que contenga una curva que rodee el origen, porque su circulación sería 0.

## Con la IA

### Prompt para la IA: Revisar si un campo es conservativo

```
Voy a decidir si cinco campos del plano son conservativos y, cuando lo sean, a encontrar su potencial integrando P en x y ajustando con Q. No me des las respuestas: revisa cada paso, pregúntame por el dominio de cada campo y ponme al menos un campo con un agujero en el dominio para ver si me doy cuenta.
```

### Prompt para la IA: Trabajo en la vida real

```
Dame tres situaciones de física o ingeniería donde se calcule el trabajo de una fuerza a lo largo de un camino (por ejemplo, subir un objeto por una rampa, mover una carga en un campo eléctrico o arrastrar algo contra el viento). Para cada una, pídeme que diga si el campo es conservativo, que calcule el trabajo por dos caminos distintos y que explique si los resultados deben coincidir.
```

## La idea clave

Hay dos integrales a lo largo de una curva. La de un campo escalar respecto de la longitud de arco, $\int f\,ds=\int f(\mathbf r(t))|\mathbf r'(t)|\,dt$, suma por distancia recorrida: da la altura media del sendero, $25/8$ hm, o la masa de un alambre. La de un campo vectorial, $\int\mathbf F\cdot d\mathbf r=\int\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt$, suma la componente del campo a lo largo del camino: es el trabajo. Ninguna depende de la parametrización, y la segunda cambia de signo con el sentido. Si el campo es un gradiente, el teorema fundamental da $\int\nabla f\cdot d\mathbf r=f(B)-f(A)$: el trabajo de $\nabla h$ del Paso al Cerro Este es 1 por cualquier ruta, y el del viento no, porque gira. La condición $P_y=Q_x$ es necesaria y, en un rectángulo, suficiente; el campo que gira alrededor del origen la cumple y da $2\pi$ por vuelta. Un campo conservativo es un gradiente: su trabajo depende solo del punto de partida y del de llegada.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre $\int_Cf\,ds$ y $\int_C\mathbf F\cdot d\mathbf r$ al invertir el sentido de la curva?**
  Respuesta: La primera no cambia; la segunda cambia de signo.
- **¿Cuál es la altura media del sendero del mirador?**
  Respuesta: $25/8=3{,}125$ hm: la integral $25\pi/4$ dividida por la longitud $2\pi$.
- **¿Cuánto trabajo hace $\nabla h$ del Paso al Cerro Este y por qué no depende del camino?**
  Respuesta: 1, porque $\nabla h$ es un gradiente y su trabajo es $h(1,0)-h(0,0)=4-3$.
- **¿Por qué el viento no es conservativo?**
  Respuesta: Porque $P_y=-1\neq1=Q_x$; además, por rutas distintas del Paso al Cerro Este da trabajos distintos ($0$, $1/2$ y $1$).
- **¿Cumple el campo que gira la condición $P_y=Q_x$? ¿Es conservativo en el plano sin el origen?**
  Respuesta: Sí la cumple, pero no es conservativo: su circulación por una circunferencia alrededor del origen es $2\pi$.
- **¿Qué es una curva rectificable?**
  Respuesta: Una curva cuyas poligonales inscritas tienen longitudes acotadas; el supremo es su longitud.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la integral de Riemann-Stieltjes y cómo permite integrar sobre curvas que solo son rectificables?
   Pista: busca «Riemann–Stieltjes integral rectifiable curve».
2. ¿Qué es la curva de Koch y cómo puede encerrar un área finita con un borde de longitud infinita?
   Pista: busca «Koch snowflake perimeter area».
3. ¿Qué es un factor integrante y cómo vuelve exacta una ecuación diferencial que no lo es?
   Pista: busca «integrating factor exact differential equation».
4. ¿Qué relación hay entre la integral $\oint dz/z=2\pi i$ de la variable compleja y el campo que gira?
   Pista: busca «winding number contour integral 1/z».
5. ¿Qué dice la ley de Biot-Savart y cómo se obtiene con ella el campo magnético de un cable recto?
   Pista: busca «Biot–Savart law infinite straight wire».
6. ¿Por qué el desnivel acumulado que da un reloj con barómetro difiere del que da uno que solo usa la posición satelital?
   Pista: busca «barometric altimeter vs satellite elevation gain».

## Para saber más

### Para saber más

- [Line Integrals (OpenStax Calculus Volume 3)](https://openstax.org/books/calculus-volume-3/pages/6-2-line-integrals) · integrales respecto de la longitud de arco y de campos vectoriales, en inglés
- [Conservative Vector Fields (OpenStax Calculus Volume 3)](https://openstax.org/books/calculus-volume-3/pages/6-3-conservative-vector-fields) · independencia del camino, potenciales y regiones simplemente conexas, en inglés
- [Fundamental Theorem for Line Integrals (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/FundThmLineIntegrals.aspx) · el teorema con ejemplos resueltos, en inglés
- [Conservative vector field](https://en.wikipedia.org/wiki/Conservative_vector_field) · definiciones, el campo que gira y la relación con la topología del dominio, en inglés
- [Arc length](https://en.wikipedia.org/wiki/Arc_length) · longitud de curvas, curvas rectificables y ejemplos que no lo son, en inglés

---

# El teorema de Green

*Si en cada rincón de la sierra el viento hace girar un poco el aire, ¿cuánto empuja a quien da una vuelta completa por el sendero del mirador? Hay dos maneras de responder: caminar el sendero sumando el empuje paso a paso, o quedarse adentro y sumar los remolinos de cada metro cuadrado. El teorema de Green dice que las dos cuentas dan lo mismo. Este capítulo lo demuestra para regiones simples, lo extiende a regiones con agujeros, lo usa para medir áreas recorriendo solo el borde, como el planímetro y la fórmula del agrimensor, lo reescribe como balance de flujo con la divergencia y lo convierte en un criterio para saber cuándo un campo tiene potencial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Curvas cerradas simples y su orientación

El viento que sopla sobre la sierra de los Dos Cerros es el campo del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html),

$$
\mathbf W(x,y)=(x-y,\;x+y),
$$

que sale en espiral desde el Paso. Una caminante da una vuelta completa por el sendero del mirador, la circunferencia $\mathbf r(t)=(\cos t,\sin t)$, $0\le t\le2\pi$, que pasa por las dos cumbres. Con las herramientas del [capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html), el trabajo del viento sobre ella es

$$
\oint_C\mathbf W\cdot d\mathbf r=\int_0^{2\pi}\bigl[(\cos t-\sin t)(-\sin t)+(\cos t+\sin t)\cos t\bigr]\,dt=\int_0^{2\pi}1\,dt=2\pi .
$$

En cada punto del sendero, la componente del viento a lo largo del camino vale exactamente 1: el viento siempre empuja a favor. Pero el [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html) ya sabía algo de este viento: su rotacional escalar $Q_x-P_y=1-(-1)=2$ es el mismo en todo punto. El disco que encierra el sendero tiene área $\pi$, y $2\cdot\pi=2\pi$. ¿Casualidad?

> **Imagínalo así.** Imagina el disco lleno de rueditas de paletas, una por metro cuadrado, todas girando en sentido antihorario. Donde dos rueditas se tocan, una empuja el aire hacia arriba y la otra hacia abajo: por dentro, sus empujes se cancelan. Solo el aire del borde, que no tiene vecina del otro lado, queda empujado en una dirección. Sumar el giro de todas las rueditas es lo mismo que medir cuánto circula el aire por el borde.

Para que la cuenta tenga sentido hay que precisar qué curvas bordean una región y en qué sentido se recorren.

**Definición 11.1** (curva cerrada simple). Una curva $\mathbf r:[a,b]\to\mathbb R^2$ es **cerrada** (*closed*) si $\mathbf r(a)=\mathbf r(b)$, y **simple** (*simple*) si no pasa dos veces por el mismo punto, salvo el inicio y el final: $\mathbf r(s)\ne\mathbf r(t)$ para $a\le s<t<b$. Es **de clase $C^1$ a trozos** (*piecewise smooth*) si $[a,b]$ se parte en finitos intervalos donde $\mathbf r$ tiene derivada continua.

El sendero es una curva cerrada simple y suave. La curva de nivel 3 de la sierra, $(x^2-1)^2+y^2=1$, es cerrada pero **no** simple: es un ocho que se cruza a sí mismo en el Paso, donde $\nabla h=0$ ([capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html)). Un arco con extremos distintos no es cerrado. El borde de un cuadrado es simple y de clase $C^1$ a trozos, con cuatro esquinas.

El **teorema de la curva de Jordan** (*Jordan curve theorem*) dice que una curva cerrada simple del plano lo parte en dos pedazos: uno acotado, su interior, y uno no acotado. Suena evidente y su demostración no lo es; está en [Topología](https://aaramirez.github.io/mate-topologia/temario.html). Aquí se usa solo para curvas sencillas, donde el interior se ve.

**Definición 11.2** (orientación positiva del borde). Sea $D$ una región acotada del plano cuyo borde $\partial D$ está formado por finitas curvas cerradas simples de clase $C^1$ a trozos. El borde tiene **orientación positiva** (*positive orientation*) si quien lo recorre deja la región $D$ siempre a su izquierda. Para una región sin agujeros, eso es recorrer el borde en sentido antihorario; los bordes de los agujeros se recorren en sentido horario.

*Diagrama: **Cerradas, simples y orientadas.** El sendero del mirador es cerrado y simple, y recorrido en sentido antihorario deja el disco a su izquierda. El ocho de nivel 3 es cerrado pero se cruza en el Paso. Un arco de $A$ a $B$ no es cerrado. El borde de un anillo son dos curvas: la de afuera antihoraria y la de adentro horaria, para que la región quede siempre a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-1))

La notación $\oint_{\partial D}$ indica una integral de línea por el borde completo con orientación positiva. Cambiar el sentido cambia el signo de $\int_C\mathbf F\cdot d\mathbf r$ ([capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html)); por eso la orientación es parte del enunciado y no un detalle.

## El teorema de Green, con demostración para regiones simples

Del [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html): una región es **de tipo I** si se describe como $a\le x\le b$, $g_1(x)\le y\le g_2(x)$, y **de tipo II** si se describe como $c\le y\le d$, $h_1(y)\le x\le h_2(y)$, con funciones continuas. Un disco, un rectángulo y un triángulo son de los dos tipos.

**Teorema 11.3** (teorema de Green). Sea $D$ una región acotada del plano cuyo borde $\partial D$ está formado por finitas curvas cerradas simples de clase $C^1$ a trozos, con orientación positiva. Si $P$ y $Q$ tienen derivadas parciales continuas en un abierto que contiene a $D$ y a su borde, entonces

$$
\oint_{\partial D}P\,dx+Q\,dy=\iint_D\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)dA .\tag{11.1}
$$

A la izquierda está la **circulación** (*circulation*) del campo $\mathbf F=(P,Q)$ por el borde; a la derecha, la integral del rotacional escalar. George Green publicó en 1828 un resultado parecido en su ensayo sobre electricidad y magnetismo, que pasó casi inadvertido hasta que William Thomson (lord Kelvin) lo rescató en 1845. La forma de los libros de hoy apareció impresa por Cauchy en 1846, y la primera demostración la dio Riemann en su tesis de 1851.

La idea de la demostración: la fórmula se parte en dos, una para $P$ y otra para $Q$. Para $P$ se usa que $D$ es de tipo I: la integral doble de $P_y$, hecha primero en $y$, es $P$ arriba menos $P$ abajo, y eso es exactamente lo que da la integral de línea por los tramos de arriba y de abajo.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-green).** La prueba es para una región $D$ que es a la vez de tipo I y de tipo II; las demás se tratan después. Basta probar por separado

$$
\oint_{\partial D}P\,dx=-\iint_D\frac{\partial P}{\partial y}\,dA\qquad\text{y}\qquad\oint_{\partial D}Q\,dy=\iint_D\frac{\partial Q}{\partial x}\,dA,
$$

y sumar.

*El término de $P$.* Se describe $D$ como de tipo I, $a\le x\le b$, $g_1(x)\le y\le g_2(x)$. Por Fubini ([capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)) y el [teorema fundamental del cálculo](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) en la variable $y$,

$$
\iint_D\frac{\partial P}{\partial y}\,dA=\int_a^b\int_{g_1(x)}^{g_2(x)}\frac{\partial P}{\partial y}\,dy\,dx=\int_a^b\bigl[P(x,g_2(x))-P(x,g_1(x))\bigr]dx .
$$

El borde positivo tiene cuatro tramos: $C_1$, la gráfica de $g_1$ de $x=a$ a $x=b$; $C_2$, el segmento vertical en $x=b$, hacia arriba; $C_3$, la gráfica de $g_2$ de $x=b$ a $x=a$; y $C_4$, el segmento vertical en $x=a$, hacia abajo (si $g_1(a)=g_2(a)$, ese tramo es un punto). En $C_2$ y $C_4$, $x$ es constante: $dx=0$ y no aportan nada a $\int P\,dx$. Parametrizando $C_1$ por $x\mapsto(x,g_1(x))$ y $C_3$ por la misma fórmula con $g_2$, pero recorrida al revés,

$$
\oint_{\partial D}P\,dx=\int_a^bP(x,g_1(x))\,dx-\int_a^bP(x,g_2(x))\,dx=-\iint_D\frac{\partial P}{\partial y}\,dA .
$$

*El término de $Q$.* Se describe $D$ como de tipo II, $c\le y\le d$, $h_1(y)\le x\le h_2(y)$. Ahora los tramos horizontales tienen $dy=0$, el borde derecho $x=h_2(y)$ se recorre hacia arriba y el izquierdo hacia abajo, y la misma cuenta da

$$
\oint_{\partial D}Q\,dy=\int_c^dQ(h_2(y),y)\,dy-\int_c^dQ(h_1(y),y)\,dy=\int_c^d\int_{h_1(y)}^{h_2(y)}\frac{\partial Q}{\partial x}\,dx\,dy=\iint_D\frac{\partial Q}{\partial x}\,dA .
$$

El signo cambió respecto del caso de $P$ porque, con orientación positiva, el lado de valores grandes de $x$ se recorre en el sentido en que crece $y$, mientras que el lado de valores grandes de $y$ se recorre en el sentido en que decrece $x$. Sumando las dos igualdades sale [(11.1)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-green).

*Regiones que se parten en piezas simples.* Si $D$ se corta con finitos segmentos o arcos en piezas $D_1,\dots,D_m$, cada una de tipo I y II, la fórmula vale en cada pieza. Al sumar, las integrales dobles se suman a $\iint_D$; en las integrales de línea, cada corte pertenece al borde de dos piezas vecinas y se recorre una vez en cada sentido, así que se cancela. Queda solo $\oint_{\partial D}$. $\blacksquare$

∎

*Diagrama: **La demostración, término $P\,dx$.** Una región de tipo I con su borde en cuatro tramos. En los verticales $C_2$ y $C_4$, $dx=0$. Abajo, $C_1$ se recorre hacia la derecha; arriba, $C_3$ hacia la izquierda: la integral por el borde es $P$ abajo menos $P$ arriba. La franja vertical en $x$ es el paso de Fubini: $\int P_y\,dy$ da $P$ arriba menos $P$ abajo. Los signos son opuestos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-2))

La última parte de la demostración es la imagen de las rueditas, y el siguiente laboratorio la muestra con celdas cuadradas.

*Diagrama: **Las celdas se cancelan por dentro.** Una región partida en nueve celdas, cada una con su circulación antihoraria. Cada arista interior la comparten dos celdas y se recorre una vez en cada sentido: su aporte $+I$ de un lado y $-I$ del otro se anula. A la derecha, dos celdas vecinas: la suma de sus circulaciones es la circulación por el rectángulo que forman juntas.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-3))

> **Laboratorio interactivo: Dibuja una región y mira las circulaciones de las celdas interiores cancelarse hasta dejar solo el borde**
>
> Elige una región y un campo, o pinta tu propia región tocando la cuadrícula. Cada celda se colorea según su circulación; las aristas interiores llevan dos flechas opuestas y las del borde, una sola. La lectura compara la suma de las circulaciones de todas las celdas, la circulación solo por las aristas del borde y la integral del rotacional sobre las celdas: las tres coinciden. Prueba el anillo y mira aparecer solo el borde del agujero, recorrido al revés.
>
> Toca o arrastra sobre la cuadrícula para agregar o quitar celdas. Cambia el número de celdas y mira que la suma de las circulaciones es siempre la del borde.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-lab-1

**Ejemplo 11.4** (el viento por el sendero, sin parametrizar). Con $P=x-y$ y $Q=x+y$, $Q_x-P_y=1-(-1)=2$. Por Green, para el disco unidad $D$,

$$
\oint_{\partial D}\mathbf W\cdot d\mathbf r=\iint_D2\,dA=2\cdot\pi=2\pi,
$$

lo mismo que la cuenta directa de la primera sección. Para el cuadrado $[-1,1]\times[-1,1]$, la circulación es $2\cdot4=8$, sin calcular cuatro integrales de línea. Y para la circunferencia de radio $R$, $2\pi R^2$: crece con el área encerrada, no con la longitud del camino.

*Diagrama: **El viento y el sendero.** Las flechas de $\mathbf W$ sobre la ventana $[-2,2]\times[-2,2]$ de la sierra, con los dos cerros y el Paso. A lo largo del sendero, el viento forma 45° con el camino y su componente tangencial vale 1: la circulación es $2\pi$. A la derecha, la misma cifra por Green: rotacional 2 por área $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-4))

Green sirve en los dos sentidos. A veces la integral doble es la fácil.

**Ejemplo 11.5** (una integral de línea que no hace falta calcular). Sea $C$ el borde, con orientación positiva, de la región entre las parábolas $y=x^2$ y $x=y^2$, y

$$
I=\oint_C\bigl(y+e^{\sqrt x}\bigr)\,dx+\bigl(2x+\cos y^2\bigr)\,dy .
$$

Las primitivas de $e^{\sqrt x}$ a lo largo de una parábola y de $\cos y^2$ no ayudan. Pero $Q_x-P_y=2-1=1$, así que $I$ es el área de la región:

$$
I=\int_0^1\bigl(\sqrt x-x^2\bigr)\,dx=\frac23-\frac13=\frac13 .
$$

Green también le da al rotacional el significado que el [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html) le dio con la ruedita de paletas.

**Corolario 11.6** (el rotacional es circulación por unidad de área). Si $\mathbf F=(P,Q)$ es de clase $C^1$ cerca de $\mathbf a$ y $C_r$ es la circunferencia de centro $\mathbf a$ y radio $r$, recorrida en sentido antihorario,

$$
\bigl(Q_x-P_y\bigr)(\mathbf a)=\lim_{r\to0}\frac{1}{\pi r^2}\oint_{C_r}\mathbf F\cdot d\mathbf r .
$$

**Demostración · [Corolario 11.6](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-densidad).** Sea $g=Q_x-P_y$, continua. Por Green, $\frac{1}{\pi r^2}\oint_{C_r}\mathbf F\cdot d\mathbf r=\frac{1}{\pi r^2}\iint_{B(\mathbf a,r)}g\,dA$, el promedio de $g$ en el disco. Dado $\varepsilon>0$, la continuidad da un $r_0$ con $|g(\mathbf x)-g(\mathbf a)|<\varepsilon$ en $B(\mathbf a,r_0)$; para $r<r_0$, el promedio dista menos de $\varepsilon$ de $g(\mathbf a)$. $\blacksquare$

∎

Por eso el signo de la circulación por una curva chica se puede adivinar mirando el campo: si las flechas empujan a favor del recorrido, la circulación es positiva y el rotacional también.

> **Laboratorio interactivo: Predice si la circulación es positiva, negativa o cero mirando solo el campo, y compruébalo sumando el rotacional**
>
> Cada caso muestra un campo y una curva cerrada recorrida en sentido antihorario. Responde «positiva», «negativa» o «cero» mirando solo las flechas. Al responder, el fondo se pinta según el rotacional y la lectura da la circulación calculada por el borde, la integral del rotacional y una explicación. Hay casos tramposos: un campo que no es conservativo y aun así circula cero.
>
> Mira solo las flechas a lo largo de la curva: ¿empujan a favor del recorrido o en contra? Luego responde y compara con la suma del rotacional.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-lab-5

## Regiones con agujeros

Green se enunció para regiones cuyo borde puede tener varias curvas. Un anillo, la región entre dos circunferencias, es el ejemplo típico: su borde positivo recorre la circunferencia de afuera en sentido antihorario y la de adentro en sentido horario. La demostración cubre este caso con dos cortes que parten el anillo en dos piezas sin agujeros, cada una de tipo I y II; los cortes se recorren de ida y de vuelta y se cancelan.

*Diagrama: **Una región con agujero se corta en piezas sin agujero.** El anillo, con su borde positivo: afuera antihorario, adentro horario. Dos cortes horizontales lo parten en una pieza de arriba y una de abajo; cada pieza cumple Green, y los cortes, recorridos una vez por cada pieza en sentidos opuestos, desaparecen de la suma.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-5))

**Ejemplo 11.7** (el viento en un anillo). Sea $D$ el anillo $1\le x^2+y^2\le4$. La circunferencia de radio 2 aporta $2\pi\cdot2^2=8\pi$; la de radio 1, recorrida en sentido horario, $-2\pi$. La suma, $6\pi$, es $\iint_D2\,dA=2\,(4\pi-\pi)$: el agujero resta su área.

La consecuencia importante es para campos con rotacional nulo fuera de un punto.

**Teorema 11.8** (deformar una curva sin cruzar el agujero). Sea $\mathbf F=(P,Q)$ de clase $C^1$ en el plano menos un punto $\mathbf p$, con $Q_x=P_y$ en todo su dominio. Si $C_1$ y $C_2$ son curvas cerradas simples de clase $C^1$ a trozos, recorridas en sentido antihorario, cuyos interiores contienen a $\mathbf p$, entonces

$$
\oint_{C_1}\mathbf F\cdot d\mathbf r=\oint_{C_2}\mathbf F\cdot d\mathbf r .
$$

**Demostración · [Teorema 11.8](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-agujero).** Supón primero que $C_2$ está dentro del interior de $C_1$. La región $D$ entre las dos no contiene a $\mathbf p$, así que $\mathbf F$ es $C^1$ en un abierto que contiene a $D$. Su borde positivo es $C_1$ antihoraria y $C_2$ horaria. Por Green,

$$
\oint_{C_1}\mathbf F\cdot d\mathbf r-\oint_{C_2}\mathbf F\cdot d\mathbf r=\iint_D(Q_x-P_y)\,dA=0 .
$$

Si las curvas se cortan, se elige una circunferencia $C_\varepsilon$ alrededor de $\mathbf p$ tan chica que quede dentro de las dos, y se compara cada una con $C_\varepsilon$. $\blacksquare$

∎

El campo que gira del [capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html),

$$
\mathbf G(x,y)=\left(\frac{-y}{x^2+y^2},\;\frac{x}{x^2+y^2}\right),
$$

tiene rotacional 0 fuera del origen y circulación $2\pi$ por la circunferencia unidad. Por el teorema, da $2\pi$ por **cualquier** curva cerrada simple que rodee el origen en sentido antihorario: una elipse, un cuadrado, el borde de un país. Por una curva que no rodea el origen da 0, porque entonces Green se aplica en todo el interior. No hay contradicción con Green: el disco unidad contiene el origen, donde $\mathbf G$ no está definido, y la hipótesis de ser $C^1$ en toda la región falla en un solo punto, que basta.

> **Laboratorio interactivo: Región con agujero: recorre el borde exterior en un sentido y el interior en el otro y mira que suman la integral del rotacional**
>
> Ajusta el radio de afuera, el radio del agujero y su posición (también se arrastra). La lectura da la circulación por cada circunferencia, con la de adentro en sentido horario, su suma y la integral del rotacional sobre el anillo. Con el campo que gira, saca el origen del agujero: el campo deja de estar definido en un punto de la región y la suma ya no es la integral del rotacional.
>
> Arrastra el agujero (o usa el deslizador de su centro). Con el campo que gira, saca el origen del agujero y mira qué deja de cumplirse.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-lab-3

## Calcular áreas con una integral de línea: el planímetro

Si $Q_x-P_y=1$, Green convierte la integral de línea en un área. Tres elecciones sencillas son $(P,Q)=(0,x)$, $(-y,0)$ y $\bigl(-\tfrac y2,\tfrac x2\bigr)$.

**Corolario 11.9** (el área por el borde). Si $D$ cumple las hipótesis de Green,

$$
\operatorname{área}(D)=\oint_{\partial D}x\,dy=-\oint_{\partial D}y\,dx=\frac12\oint_{\partial D}(x\,dy-y\,dx).\tag{11.2}
$$

**Ejemplo 11.10** (la elipse). Con $x=a\cos t$, $y=b\sin t$, $0\le t\le2\pi$: $x\,dy-y\,dx=(ab\cos^2t+ab\sin^2t)\,dt=ab\,dt$, y el área es $\frac12\int_0^{2\pi}ab\,dt=\pi ab$. Sin integrar raíces cuadradas, que es lo que pide la cuenta con integrales dobles.

**Ejemplo 11.11** (dónde la sierra supera los 300 metros). La región $h\ge3$ son los dos lóbulos del ocho $(x^2-1)^2+y^2\le1$, que se tocan en el Paso. Como $\sqrt{1+\cos t}=\sqrt2\cos\frac t2$ para $-\pi\le t\le\pi$, el lóbulo derecho tiene el borde

$$
\mathbf r(t)=\Bigl(\sqrt2\cos\tfrac t2,\;\sin t\Bigr),\qquad-\pi\le t\le\pi,
$$

que sale del Paso, baja, da la vuelta por $(\sqrt2,0)$ y vuelve: sentido antihorario. La fórmula [(11.2)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-area) da

$$
\frac12\int_{-\pi}^{\pi}\Bigl(\sqrt2\cos\tfrac t2\cos t+\tfrac{\sqrt2}{2}\sin t\,\sin\tfrac t2\Bigr)dt=\frac{4\sqrt2}{3}\approx1{,}886 .
$$

Con el lóbulo izquierdo, su reflejo, el área de la región $h\ge3$ es $8\sqrt2/3\approx3{,}771$ km². Cada lóbulo se recorre por separado, con su propia orientación positiva: el ocho de un solo trazo recorre un lóbulo en cada sentido y daría 0.

*Diagrama: **El área de la región $h\ge3$ por Green.** Las curvas de nivel 0, 1, 2, 3 y 3,5 de la sierra; la región sombreada, donde la altura supera los 300 m, son los dos lóbulos del ocho. Cada borde se recorre en sentido antihorario. A la derecha, la parametrización del lóbulo derecho y la cuenta: $4\sqrt2/3$ por lóbulo, $8\sqrt2/3\approx3{,}771$ km² en total.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-10))

Un **planímetro** (*planimeter*) es un instrumento que mide el área de una figura dibujada en un mapa recorriendo su contorno con una punta: una rueda que rueda y patina acumula, sin saberlo, una integral de línea como las de [(11.2)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-area). El suizo Jakob Amsler construyó el planímetro polar moderno en 1854, y durante más de un siglo se usó para medir parcelas en mapas y planos.

Para un polígono, la integral se hace a mano: es la **fórmula del agrimensor** (*shoelace formula* o *surveyor's formula*), descrita por Meister en 1769.

**Proposición 11.12** (fórmula del agrimensor). Si un polígono simple tiene vértices $(x_1,y_1),\dots,(x_n,y_n)$ en sentido antihorario y se pone $(x_{n+1},y_{n+1})=(x_1,y_1)$,

$$
\operatorname{área}=\frac12\sum_{i=1}^{n}\bigl(x_iy_{i+1}-x_{i+1}y_i\bigr).
$$

**Demostración · [Proposición 11.12](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-agrimensor).** El borde es la unión de los segmentos de $\mathbf v_i$ a $\mathbf v_{i+1}$, parametrizados por $\mathbf v_i+t(\mathbf v_{i+1}-\mathbf v_i)$, $0\le t\le1$. En cada uno, $dx=(x_{i+1}-x_i)\,dt$, $dy=(y_{i+1}-y_i)\,dt$, y

$$
x\,dy-y\,dx=\bigl[x_i(y_{i+1}-y_i)-y_i(x_{i+1}-x_i)\bigr]dt=\bigl(x_iy_{i+1}-x_{i+1}y_i\bigr)\,dt,
$$

porque los términos en $t$ se cancelan. Integrando de 0 a 1 y sumando, [(11.2)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-area) da la fórmula. $\blacksquare$

∎

Cada término $\frac12(x_iy_{i+1}-x_{i+1}y_i)$ es el área con signo del triángulo con vértices en el origen, $\mathbf v_i$ y $\mathbf v_{i+1}$: positiva si se va de $\mathbf v_i$ a $\mathbf v_{i+1}$ girando en sentido antihorario alrededor del origen, negativa si no. Los triángulos que sobran se restan con los que faltan.

*Diagrama: **La fórmula del agrimensor como triángulos con signo.** Un lote de seis vértices y un polo $O$ fuera de él. Cada lado forma un triángulo con $O$: verde si suma, rojo si resta. La suma con signo es el área del lote, 4,56, y no depende de dónde esté $O$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-6))

> **Laboratorio interactivo: El planímetro: recorre el borde de una figura y mira medirse su área**
>
> Elige una figura y una de las tres fórmulas de [(11.2)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-area), y recorre el borde con el deslizador o con el botón. Cada tramo recorrido aporta un triángulo desde el polo $O$, o una franja hasta una recta por $O$: verde si suma, rojo si resta. Arrastra el polo: a mitad de camino lo acumulado cambia, y al completar la vuelta las tres fórmulas dan el área, esté donde esté. Prueba el ocho de un solo trazo.
>
> Arrastra el polo O (el punto negro) a cualquier lugar: lo acumulado a mitad de camino cambia, el total de la vuelta completa no.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-lab-2

### Práctica (en la terminal): La fórmula del agrimensor en NumPy

Vas a calcular el área de un lote con la fórmula del agrimensor y con una suma de triángulos, y a aproximar la región $h\ge3$ de la sierra con polígonos. Trabaja en la carpeta `varias-variables` del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `agrimensor.py` dentro de `varias-variables`.

```
"""Área de un polígono con la fórmula del agrimensor (Green aplicado a un polígono).

Uso: python agrimensor.py
"""
import numpy as np

def agrimensor(V):
    """Área con signo: positiva si los vértices van en sentido antihorario."""
    x, y = V[:, 0], V[:, 1]
    xs, ys = np.roll(x, -1), np.roll(y, -1)      # el vértice siguiente (el último se une al primero)
    return 0.5 * np.sum(x * ys - xs * y)

def triangulos(V):
    """Suma de las áreas con signo de los triángulos (v0, vi, vi+1): un abanico desde el primer vértice."""
    total = 0.0
    for i in range(1, len(V) - 1):
        a, b = V[i] - V[0], V[i + 1] - V[0]
        total += 0.5 * (a[0] * b[1] - a[1] * b[0])
    return total

# Un lote de seis vértices (km), en sentido antihorario; no es convexo
lote = np.array([[-0.6, -1.2], [1.2, -0.8], [1.6, 0.8], [0.2, 0.3], [-0.4, 1.4], [-1.6, 0.4]])
print(f"Lote, agrimensor:        {agrimensor(lote):.4f} km²")
print(f"Lote, triángulos:        {triangulos(lote):.4f} km²")
print(f"Lote, al revés:          {agrimensor(lote[::-1]):.4f} km²")

# La región h >= 3 de la sierra: dos lóbulos del ocho, aproximados por polígonos
exacta = 8 * np.sqrt(2) / 3
for n in (8, 32, 128, 512):
    t = np.linspace(-np.pi, np.pi, n, endpoint=False)
    derecho = np.column_stack([np.sqrt(2) * np.cos(t / 2), np.sin(t)])
    izquierdo = np.column_stack([-np.sqrt(2) * np.cos(t / 2), -np.sin(t)])
    A = agrimensor(derecho) + agrimensor(izquierdo)
    print(f"Ocho con {n:>3} vértices por lóbulo: {A:.6f}   error {A - exacta:.1e}")
print(f"Valor exacto 8*sqrt(2)/3:            {exacta:.6f}")
```

2. Córrelo:

```
# Windows
python agrimensor.py

# macOS y Linux
python3 agrimensor.py
```

En esta máquina, la salida fue:

```
Lote, agrimensor:        4.5600 km²
Lote, triángulos:        4.5600 km²
Lote, al revés:          -4.5600 km²
Ocho con   8 vértices por lóbulo: 3.530734   error -2.4e-01
Ocho con  32 vértices por lóbulo: 3.756098   error -1.5e-02
Ocho con 128 vértices por lóbulo: 3.770290   error -9.5e-04
Ocho con 512 vértices por lóbulo: 3.771177   error -5.9e-05
Valor exacto 8*sqrt(2)/3:            3.771236
```

**Qué observar:** que basta con las coordenadas de los vértices, en orden: la fórmula del agrimensor y el abanico de triángulos dan lo mismo aunque el lote no sea convexo, porque los triángulos que sobran se restan. Recorrer los vértices al revés cambia el signo. Con el ocho, cada vez que se cuadruplican los vértices el error se divide por unos 16: baja como $1/n^2$, y con 512 vértices por lóbulo el área de la región $h\ge3$ ya tiene cuatro cifras correctas.

## La forma de flujo: divergencia en el plano

La circulación mide cuánto empuja el campo **a lo largo** del borde. La otra pregunta natural es cuánto lo **atraviesa**: cuánto aire sale de la región por unidad de tiempo si $\mathbf F$ es la velocidad del viento. En cada punto del borde positivo, el vector tangente es $\mathbf T\,ds=(dx,dy)$, y girándolo un cuarto de vuelta en sentido horario se obtiene la **normal exterior** (*outward normal*), $\mathbf n\,ds=(dy,-dx)$, que apunta hacia afuera de $D$ porque la región queda a la izquierda. El **flujo** (*flux*) de $\mathbf F$ a través del borde es

$$
\oint_{\partial D}\mathbf F\cdot\mathbf n\,ds=\oint_{\partial D}P\,dy-Q\,dx .
$$

**Teorema 11.13** (Green en forma de flujo). Con las hipótesis del [Teorema 11.3](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-green),

$$
\oint_{\partial D}\mathbf F\cdot\mathbf n\,ds=\iint_D\left(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}\right)dA=\iint_D\operatorname{div}\mathbf F\,dA .\tag{11.3}
$$

**Demostración · [Teorema 11.13](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-flujo).** Se aplica [(11.1)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-green) al campo $(\tilde P,\tilde Q)=(-Q,P)$, que también es $C^1$: $\oint-Q\,dx+P\,dy=\iint\bigl(\tilde Q_x-\tilde P_y\bigr)dA=\iint(P_x+Q_y)\,dA$. $\blacksquare$

∎

Es el mismo teorema leído de otra manera: lo que sale por el borde es lo que se produce adentro. Y del mismo modo que el rotacional es circulación por unidad de área, la divergencia es flujo por unidad de área: $\operatorname{div}\mathbf F(\mathbf a)=\lim_{r\to0}\frac{1}{\pi r^2}\oint_{C_r}\mathbf F\cdot\mathbf n\,ds$, con la misma prueba que el [Corolario 11.6](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-densidad). Es la definición de la divergencia como «fuente» del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html), ahora demostrada.

*Diagrama: **Dos lecturas del mismo borde.** En un punto del borde, $\mathbf T\,ds=(dx,dy)$ va a lo largo del camino y $\mathbf n\,ds=(dy,-dx)$ apunta hacia afuera. A la izquierda, la circulación y el rotacional; a la derecha, el flujo y la divergencia. Para el viento de la sierra en el disco unidad, las dos dan $2\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-7))

**Ejemplo 11.14** (cuánto aire sale del sendero). Para el viento, $\operatorname{div}\mathbf W=1+1=2$, así que el flujo hacia afuera por el sendero es $2\cdot\pi=2\pi$. Directamente: $\mathbf n=(\cos t,\sin t)$ y $\mathbf W\cdot\mathbf n=(\cos t-\sin t)\cos t+(\cos t+\sin t)\sin t=1$. El viento cruza el sendero a 45°, con componente 1 a lo largo del camino y componente 1 hacia afuera: circula y sale en la misma medida.

**Ejemplo 11.15** (el flujo del gradiente de la sierra). Para $\nabla h$, la divergencia es el laplaciano $\Delta h=2-12x^2$. El flujo de $\nabla h$ hacia afuera por el sendero es

$$
\iint_{x^2+y^2\le1}(2-12x^2)\,dA=2\pi-12\cdot\frac{\pi}{4}=-\pi,
$$

porque $\iint x^2\,dA=\pi/4$ en el disco unidad. Es negativo: en conjunto, el gradiente entra al disco. En la mayor parte del disco, donde $|x|>1/\sqrt6$, $\Delta h<0$: el relieve es cóncavo y los gradientes, que apuntan cuesta arriba, convergen hacia las cumbres. Solo en la franja del Paso, $|x|<1/\sqrt6$, $\Delta h>0$ y el gradiente se abre hacia los dos cerros.

> **Laboratorio interactivo: Mira el campo atravesar el borde de una región y compara el flujo neto con la divergencia acumulada adentro**
>
> Mueve el disco (arrastrándolo o con los deslizadores) y cambia su radio. El fondo se pinta según la divergencia y, sobre el borde, flechas verdes muestran lo que sale y rojas lo que entra. La lectura compara el flujo hacia afuera con la integral de la divergencia. Con la fuente en el origen, mete el origen en el disco: el flujo salta a $2\pi$ aunque la divergencia sea 0 en todos los puntos donde está definida.
>
> Arrastra el disco. Con ∇h, ponlo sobre un cerro (x = ±1) y después sobre el Paso (x = 0) y mira cambiar el signo del flujo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-lab-4

## Green y la condición para tener potencial en regiones simplemente conexas

El [capítulo 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html) dejó una pregunta abierta. Todo campo conservativo $C^1$ cumple $Q_x=P_y$, porque $P=\varphi_x$ y $Q=\varphi_y$ y las parciales cruzadas de $\varphi$ coinciden. Pero el campo que gira cumple $Q_x=P_y$ y no es conservativo. ¿Cuándo basta la condición? Green responde: cuando la región no tiene agujeros.

**Definición 11.16** (región simplemente conexa). Un abierto conexo $U\subseteq\mathbb R^2$ es **simplemente conexo** (*simply connected*) si el interior de toda curva cerrada simple contenida en $U$ también está contenido en $U$. Dicho sin fórmulas: $U$ no tiene agujeros.

El plano, un disco, un rectángulo y un semiplano son simplemente conexos. El plano sin el origen no lo es: la circunferencia unidad está en él y su interior contiene el origen, que no está. Un anillo tampoco. En [Topología](https://aaramirez.github.io/mate-topologia/temario.html) la definición se da con lazos que se encogen hasta un punto, y vale en cualquier dimensión.

**Teorema 11.17** (rotacional nulo en una región sin agujeros). Sea $U$ un abierto simplemente conexo del plano y $\mathbf F=(P,Q)$ de clase $C^1$ en $U$ con $Q_x=P_y$ en todo $U$. Entonces $\mathbf F$ es conservativo: existe $\varphi$ con $\nabla\varphi=\mathbf F$ en $U$.

La idea de la demostración: el potencial se define como el trabajo desde un punto fijo, y Green garantiza que ese trabajo no depende del camino. Se escribe completa para un rectángulo, donde los caminos se eligen en escalera.

**Demostración · [Teorema 11.17](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-potencial).** Sea $U$ un rectángulo abierto y $(x_0,y_0)\in U$. Para $(x,y)\in U$ hay dos caminos en escalera dentro de $U$: el primero va en horizontal de $(x_0,y_0)$ a $(x,y_0)$ y luego en vertical a $(x,y)$; el segundo, primero en vertical y luego en horizontal. Juntos, el primero de ida y el segundo de vuelta, recorren el borde del rectángulo de esquinas $(x_0,y_0)$ y $(x,y)$, en un sentido u otro, o un segmento de ida y vuelta si el rectángulo es degenerado. Por Green, la circulación por ese borde es $\pm\iint(Q_x-P_y)\,dA=0$: los dos caminos dan el mismo trabajo. Se define $\varphi(x,y)$ como ese trabajo:

$$
\varphi(x,y)=\int_{x_0}^{x}P(t,y_0)\,dt+\int_{y_0}^{y}Q(x,t)\,dt=\int_{y_0}^{y}Q(x_0,t)\,dt+\int_{x_0}^{x}P(t,y)\,dt .
$$

Con la primera expresión, solo el último término depende de $y$, y el teorema fundamental del cálculo da $\varphi_y(x,y)=Q(x,y)$. Con la segunda, solo el último depende de $x$, y da $\varphi_x(x,y)=P(x,y)$. Entonces $\nabla\varphi=\mathbf F$.

Para un abierto simplemente conexo cualquiera, la misma idea funciona con caminos poligonales: Green, aplicado a las regiones que encierran dos de ellos, da independencia del camino. El detalle técnico, que dos poligonales pueden cortarse muchas veces, se resuelve en [Topología](https://aaramirez.github.io/mate-topologia/temario.html). $\blacksquare$

∎

*Diagrama: **El potencial por dos escaleras.** Del punto fijo $(x_0,y_0)$ a $(x,y)$, un camino va primero en horizontal (azul) y otro primero en vertical (rojo). Juntos bordean un rectángulo donde $\iint(Q_x-P_y)\,dA=0$, así que dan el mismo trabajo. Derivar el primero en $y$ da $Q$ y derivar el segundo en $x$ da $P$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-9))

Los dos campos de la sierra caen a lados opuestos. El gradiente $\nabla h$ tiene rotacional nulo en todo el plano, que es simplemente conexo, y por eso es conservativo, como ya se sabía: su trabajo del Paso al Cerro Este es $h(1,0)-h(0,0)=1$ por cualquier camino. El viento $\mathbf W$ tiene rotacional 2 y no tiene potencial. El campo que gira tiene rotacional 0 en un dominio con agujero, y la circulación $2\pi$ alrededor del agujero es la obstrucción.

*Diagrama: **¿Es conservativo un campo plano?** Primero, ¿$Q_x=P_y$ en todo el dominio? Si no, no lo es. Si sí y el dominio no tiene agujeros, lo es por Green. Si tiene agujeros, falta revisar la circulación alrededor de cada uno: si todas son 0, es conservativo; si alguna no, no lo es. Al pie, el viento, $\nabla h$ y el campo que gira.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#11-diagrama-8))

**Observación 11.18**. El criterio con agujeros del diagrama vale cuando el dominio tiene finitos agujeros: por el [Teorema 11.8](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-agujero), la circulación por cualquier curva cerrada es una combinación de las circulaciones alrededor de cada agujero, y si todas son 0, el trabajo no depende del camino. Ese número, la circulación alrededor de un agujero, es el primer contacto con la **cohomología de De Rham** (*de Rham cohomology*), que mide los agujeros de un espacio con campos que tienen rotacional nulo sin ser gradientes.

> **En la práctica.** **Green trabaja en muchos programas sin que nadie lo nombre.** El área plana de una parcela en un sistema de información geográfica sale de la fórmula del agrimensor: es lo que hace por dentro **GEOS** (*Geometry Engine, Open Source*, motor de geometría de código abierto), la biblioteca de geometría que usa `shapely` en Python para `Polygon.area`. OpenCV calcula el área de un contorno detectado en una imagen con `cv2.contourArea`, que según su documentación usa la fórmula de Green. En aerodinámica, el teorema de Kutta-Joukowski dice que la sustentación por unidad de envergadura de un perfil de ala es $\rho\,V\,\Gamma$, densidad del aire por velocidad por la circulación $\Gamma$ alrededor del perfil: los programas de dinámica de fluidos computacional calculan esa circulación como una integral de línea. Y la forma de flujo es la base del método de volúmenes finitos: el balance de cada celda es lo que entra y sale por sus bordes.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Usa Green para calcular $\oint_C3y\,dx+5x\,dy$, donde $C$ es la circunferencia de radio 2 centrada en el origen, en sentido antihorario.

**Pista.** $Q_x-P_y$ es constante.

**Solución.** $Q_x-P_y=5-3=2$, y el disco tiene área $4\pi$: la integral es $8\pi$.

**Ejercicio 11.2** ★☆☆. Calcula la circulación y el flujo hacia afuera del viento $\mathbf W=(x-y,x+y)$ por el borde del cuadrado $[0,1]\times[0,1]$, que no está centrado en el Paso.

**Pista.** El rotacional y la divergencia de $\mathbf W$ valen 2 en todo punto.

**Solución.** Circulación: $\iint2\,dA=2$. Flujo: $\iint\operatorname{div}\mathbf W\,dA=2$. No importa dónde esté el cuadrado: los dos dependen solo de su área.

**Ejercicio 11.3** ★☆☆. Calcula el área del pentágono de vértices $(0,0)$, $(4,0)$, $(4,3)$, $(2,5)$ y $(0,3)$ con la fórmula del agrimensor, y compruébala partiéndolo en un rectángulo y un triángulo.

**Pista.** Los vértices ya están en sentido antihorario. Los términos son $x_iy_{i+1}-x_{i+1}y_i$.

**Solución.** Los cinco términos son $0$, $12$, $20-6=14$, $6$ y $0$: el área es $\frac{32}{2}=16$. Por partes: el rectángulo $4\times3$ mide 12 y el triángulo de base 4 y altura 2 encima, 4.

**Ejercicio 11.4** ★★☆. Calcula $\oint_{\partial D}(x^4-y^3)\,dx+(x^3+\sin y)\,dy$, donde $D$ es el anillo $1\le x^2+y^2\le4$ con su borde positivo.

**Pista.** El rotacional es $3x^2+3y^2$; integra en polares.

**Solución.** $Q_x-P_y=3x^2+3y^2=3r^2$. Entonces $\iint_D3r^2\,dA=\int_0^{2\pi}\int_1^23r^3\,dr\,d\theta=2\pi\cdot\frac34(16-1)=\frac{45\pi}{2}$.

**Ejercicio 11.5** ★★☆. Sin parametrizar, calcula la circulación del campo que gira $\mathbf G=(-y,x)/(x^2+y^2)$ por la elipse $\frac{x^2}{4}+y^2=1$ en sentido antihorario, y por la circunferencia de centro $(3,0)$ y radio 1.

**Pista.** Usa el [Teorema 11.8](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#cv11-agujero) para la elipse y Green directamente para la circunferencia.

**Solución.** La elipse rodea el origen: da lo mismo que la circunferencia unidad, $2\pi$. La circunferencia de centro $(3,0)$ no lo rodea: $\mathbf G$ es $C^1$ en todo su disco, el rotacional es 0, y la circulación es 0.

**Ejercicio 11.6** ★★☆. Comprueba el flujo de $\nabla h$ por el sendero del mirador, $-\pi$, calculando $\oint\nabla h\cdot\mathbf n\,ds$ directamente con $\mathbf n=(\cos t,\sin t)$.

**Pista.** $\nabla h=(-4x(x^2-1),-2y)$. En la circunferencia, $x^2-1=-\sin^2t$.

**Solución.** $\nabla h\cdot\mathbf n=4\cos^2t\sin^2t-2\sin^2t$. Con $\int_0^{2\pi}\cos^2t\sin^2t\,dt=\frac{\pi}{4}$ e $\int_0^{2\pi}\sin^2t\,dt=\pi$, el flujo es $4\cdot\frac\pi4-2\pi=-\pi$.

**Ejercicio 11.7** ★★☆. Demuestra que el centroide de una región $D$ que cumple Green tiene $\bar x=\dfrac{1}{2A}\oint_{\partial D}x^2\,dy$, con $A$ su área, y úsalo para hallar $\bar x$ en el semidisco $x^2+y^2\le1$, $x\ge0$.

**Pista.** Elige $P=0$ y $Q=x^2/2$. En el semidisco, el diámetro sobre el eje $y$ tiene $x=0$.

**Solución.** Con $(P,Q)=(0,x^2/2)$, $Q_x-P_y=x$, así que $\oint\frac{x^2}{2}dy=\iint x\,dA=A\bar x$. En el semidisco solo aporta la semicircunferencia, $x=\cos t$, $y=\sin t$, $-\frac\pi2\le t\le\frac\pi2$: $\oint x^2\,dy=\int\cos^3t\,dt=\frac43$. Con $A=\frac\pi2$, $\bar x=\frac{4/3}{\pi}=\frac{4}{3\pi}\approx0{,}424$.

**Ejercicio 11.8** ★★★. Sea $u$ de clase $C^2$ en un abierto que contiene a $D$. Prueba que $\oint_{\partial D}\nabla u\cdot\mathbf n\,ds=\iint_D\Delta u\,dA$, y deduce que si $u$ es **armónica** (*harmonic*: $\Delta u=0$), el flujo de su gradiente por el borde de cualquier región así es 0.

**Pista.** Aplica la forma de flujo a $\mathbf F=\nabla u$.

**Solución.** $\operatorname{div}\nabla u=u_{xx}+u_{yy}=\Delta u$, y [(11.3)](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html#eq:cv11-flujo) da la igualdad. Si $\Delta u=0$, el lado derecho es 0. Es la primera de las identidades de Green; las funciones armónicas son las protagonistas de [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html).

**Ejercicio 11.9** ★★★. Un campo $\mathbf F$ de clase $C^1$ en el plano menos los puntos $(-1,0)$ y $(1,0)$ tiene rotacional nulo, circulación $3$ alrededor de $(-1,0)$ y $-1$ alrededor de $(1,0)$ (por circunferencias chicas antihorarias). ¿Cuánto vale su circulación por el sendero del mirador? ¿Y por la circunferencia de radio 2 centrada en el origen?

**Pista.** El sendero pasa justo por los dos puntos: ¿tiene sentido la integral? Para la de radio 2, recorta dos discos chicos y aplica Green a lo que queda.

**Solución.** El sendero pasa por $(\pm1,0)$, donde $\mathbf F$ no está definido: la integral no tiene sentido (en general ni siquiera converge). Para la circunferencia de radio 2, sea $D$ su disco sin dos discos chicos alrededor de los puntos. Green en $D$, con los bordes chicos en sentido horario, da $\oint_{C_2}-3-(-1)=0$: la circulación es $3+(-1)=2$.

## Con la IA

### Prompt para la IA: Revisar mi uso de Green

```
Voy a resolver integrales de línea con el teorema de Green. Antes de mirar mis cuentas, revisa si se cumplen las hipótesis: que la curva sea cerrada, simple y esté orientada en sentido positivo, y que el campo sea de clase C¹ en toda la región que encierra. Empieza con ∮ (−y dx + x dy)/(x² + y²) sobre el cuadrado de vértices (±2, ±2), y dime qué falla si aplico Green directamente.
```

### Prompt para la IA: Green en el mundo real

```
Dame tres situaciones, de geografía, de imágenes o de física, donde se calcule un área o una circulación con una integral sobre un borde en lugar de una integral sobre la región. Para cada una, pídeme que diga cuál es el campo, cuál es la curva y por qué es más barato recorrer el borde que llenar la región.
```

## La idea clave

Lo que gira dentro de una región se puede medir recorriendo solo su borde. Si $\partial D$ está formado por curvas cerradas simples orientadas con la región a la izquierda y el campo es $C^1$ en toda la región, la circulación $\oint P\,dx+Q\,dy$ es la integral del rotacional $Q_x-P_y$: dentro, los remolinos vecinos se cancelan y solo queda el borde. Con rotacional 1, la integral de línea mide el área, y de ahí salen el planímetro y la fórmula del agrimensor; girando la tangente a la normal, el flujo por el borde es la integral de la divergencia. En una región sin agujeros, rotacional nulo significa potencial; con agujeros, la circulación alrededor de cada uno es lo que falta revisar. El viento de la sierra circula $2\pi$ por el sendero del mirador y saca $2\pi$ a través de él, y la región donde la sierra supera los 300 m mide $8\sqrt2/3\approx3{,}771$ km².

## Pruébate

### Pruébate

- **¿Qué significa que el borde de una región tenga orientación positiva?**
  Respuesta: Que quien lo recorre deja la región a su izquierda: antihorario afuera y horario en los agujeros.
- **¿Por qué el ocho de nivel 3 no es una curva cerrada simple?**
  Respuesta: Porque pasa dos veces por el Paso, donde se cruza a sí mismo.
- **¿Por qué se cancelan los cortes al sumar Green en varias piezas?**
  Respuesta: Porque cada corte es borde de dos piezas y se recorre una vez en cada sentido.
- **¿Cuánto vale la circulación del viento W por cualquier curva cerrada simple antihoraria?**
  Respuesta: Dos veces el área que encierra, porque su rotacional es 2 en todo punto.
- **El campo que gira tiene rotacional 0 y circula 2π por la circunferencia unidad. ¿Por qué no contradice a Green?**
  Respuesta: Porque no está definido en el origen, que está dentro del disco: falla la hipótesis de ser C¹ en toda la región.
- **¿Qué fórmula da el área de una región con una integral de línea?**
  Respuesta: Área = ½ ∮ (x dy − y dx), o también ∮ x dy y −∮ y dx.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona mecánicamente el planímetro polar de Amsler y por qué el giro de su rueda mide una integral de línea?
   Pista: busca «polar planimeter Green's theorem wheel».
2. ¿Por qué la fórmula del agrimensor aplicada a latitudes y longitudes da mal el área de un país grande, y cómo la calculan bibliotecas como GeographicLib?
   Pista: busca «geodesic polygon area GeographicLib».
3. ¿Cómo se usa el teorema de Green para demostrar el teorema integral de Cauchy de la variable compleja, y qué hipótesis le quitó Goursat?
   Pista: busca «Cauchy integral theorem Green's theorem Goursat».
4. ¿Qué es la condición de Kutta y por qué fija la circulación alrededor de un ala?
   Pista: busca «Kutta condition circulation airfoil».
5. ¿Qué es el índice o número de vueltas de una curva alrededor de un punto y cómo se calcula con una integral?
   Pista: busca «winding number integral formula».

## Para saber más

### Para saber más

- [Green's Theorem (OpenStax Calculus Volume 3)](https://openstax.org/books/calculus-volume-3/pages/6-4-greens-theorem) · las dos formas del teorema, regiones con agujeros y ejemplos resueltos, en inglés
- [Green's Theorem (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/GreensTheorem.aspx) · ejemplos paso a paso de cálculo con Green, en inglés
- [Green's theorem](https://en.wikipedia.org/wiki/Green%27s_theorem) · enunciado, demostración e historia, en inglés
- [Shoelace formula](https://en.wikipedia.org/wiki/Shoelace_formula) · la fórmula del agrimensor con sus variantes y su relación con Green, en inglés
- [Planimeter](https://en.wikipedia.org/wiki/Planimeter) · los tipos de planímetro y por qué funcionan, en inglés

---

# Integrales de superficie y los teoremas de Stokes y de Gauss

*Una red tendida en un río deja pasar más o menos agua según la corriente, su tamaño y cuánto la inclines. Medir eso es integrar un campo sobre una superficie. Este capítulo parametriza superficies, calcula su vector normal y su área, define el flujo a través de ellas y demuestra los dos grandes teoremas del análisis vectorial: el de Stokes, que lleva el teorema de Green a superficies curvas del espacio, y el de Gauss, que mide lo que nace dentro de un sólido contando lo que sale por su piel. Al final, los tres teoremas y el teorema fundamental del cálculo resultan ser uno solo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Superficies paramétricas e implícitas, y su vector normal

Una curva del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html) era un intervalo doblado en el espacio. Una superficie es lo mismo con dos parámetros: un trozo del plano $(u,v)$ curvado y estirado.

> **Imagínalo así.** Estira una sábana de goma cuadriculada sobre un globo: las líneas de la cuadrícula se vuelven meridianos y paralelos. La sábana plana es el dominio de los parámetros, el globo cubierto es la superficie y la regla que dice a dónde va cada punto de la sábana es la parametrización.

**Definición 12.1** (superficie paramétrica y vector normal). Sea $D\subseteq\mathbb R^2$ una región y $\mathbf r:D\to\mathbb R^3$, $\mathbf r(u,v)=\bigl(x(u,v),y(u,v),z(u,v)\bigr)$, una función de clase $C^1$. Su imagen $S=\mathbf r(D)$ es una **superficie paramétrica** (*parametric surface*).

- Los **vectores tangentes** (*tangent vectors*) son $\mathbf r_u=\partial\mathbf r/\partial u$ y $\mathbf r_v=\partial\mathbf r/\partial v$: las velocidades de las curvas $v=\text{cte}$ y $u=\text{cte}$ de la cuadrícula.
- El **vector normal** (*normal vector*) es $\mathbf N=\mathbf r_u\times\mathbf r_v$.
- La parametrización es **regular** (*regular*) en $(u,v)$ si $\mathbf N(u,v)\ne\mathbf 0$. Ahí el **plano tangente** (*tangent plane*) es el que pasa por $\mathbf r(u,v)$ y es perpendicular a $\mathbf N$.

El producto vectorial de dos vectores es perpendicular a los dos y su longitud es el área del paralelogramo que forman ([Geometría, capítulo 6](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)). Por eso $\mathbf N$ es perpendicular a la superficie, y se anula cuando la cuadrícula se aplasta.

*Diagrama: **Parametrizar es acomodar una cuadrícula.** A la izquierda, el rectángulo de parámetros $(\varphi,\theta)$ con un cuadrito destacado. A la derecha, la esfera unidad con la imagen de la cuadrícula: meridianos ($\theta$ fijo) y paralelos ($\varphi$ fijo). En el punto imagen del cuadrito salen $\mathbf r_\varphi$ (a lo largo del meridiano), $\mathbf r_\theta$ (a lo largo del paralelo) y la normal $\mathbf N=\mathbf r_\varphi\times\mathbf r_\theta$, que apunta hacia afuera.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-1))

**Ejemplo 12.2** (la esfera y su normal). La esfera unidad se parametrizó en el [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) con las coordenadas esféricas del curso:

$$
\mathbf r(\varphi,\theta)=(\sin\varphi\cos\theta,\;\sin\varphi\sin\theta,\;\cos\varphi),\qquad 0\le\varphi\le\pi,\ 0\le\theta\le2\pi .
$$

Derivando, $\mathbf r_\varphi=(\cos\varphi\cos\theta,\cos\varphi\sin\theta,-\sin\varphi)$ y $\mathbf r_\theta=(-\sin\varphi\sin\theta,\sin\varphi\cos\theta,0)$, y la cuenta del producto vectorial da

$$
\mathbf r_\varphi\times\mathbf r_\theta=\sin\varphi\,(\sin\varphi\cos\theta,\ \sin\varphi\sin\theta,\ \cos\varphi)=\sin\varphi\;\mathbf r(\varphi,\theta).\tag{12.1}
$$

La normal es el propio punto multiplicado por $\sin\varphi\ge0$: apunta hacia **afuera**. En los polos ($\varphi=0$ y $\varphi=\pi$) se anula aunque la esfera sea lisa: la culpa es de las coordenadas, como el origen en polares.

**Ejemplo 12.3** (la gráfica de una función). Toda gráfica $z=f(x,y)$ se parametriza con $x$ e $y$ mismos: $\mathbf r(x,y)=(x,y,f(x,y))$. Entonces $\mathbf r_x=(1,0,f_x)$, $\mathbf r_y=(0,1,f_y)$ y

$$
\mathbf N=\mathbf r_x\times\mathbf r_y=(-f_x,\,-f_y,\,1),\tag{12.2}
$$

que nunca se anula (su tercera componente es 1) y apunta hacia arriba. Para la sierra de los Dos Cerros, $h(x,y)=4-(x^2-1)^2-y^2$, en el punto $(1/2,1/2)$ el gradiente es $\nabla h=(3/2,-1)$, y la normal a la gráfica (con las tres coordenadas en la misma unidad, como la dibuja un graficador) es $(-3/2,\,1,\,1)$: se inclina hacia el oeste, cuesta abajo, porque el terreno sube hacia el Cerro Este.

Una superficie también puede venir **implícita** (*implicit surface*), como conjunto de nivel $G(x,y,z)=c$. Allí la normal no hay que calcularla: por el [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html), $\nabla G$ es perpendicular a las superficies de nivel. Para la esfera, $G=x^2+y^2+z^2$ y $\nabla G=2(x,y,z)$, paralelo a [(12.1)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-esfera). Para integrar sirve la paramétrica, que dice cómo recorrerla.

**Ejemplo 12.4** (el cono y su vértice). El cono $z=\sqrt{x^2+y^2}$ se parametriza con polares: $\mathbf r(r,\theta)=(r\cos\theta,r\sin\theta,r)$. Su normal es $\mathbf r_r\times\mathbf r_\theta=(-r\cos\theta,-r\sin\theta,r)$, que se anula en $r=0$. Aquí el defecto es de la superficie: el vértice es un pico sin plano tangente.

En los gráficos por computadora, cada vértice de una malla guarda su normal, y el sombreado calcula el brillo con el producto escalar entre la normal y la dirección de la luz ([Computación gráfica, capítulo 6](https://aaramirez.github.io/computacion-grafica/06-sombreado.html)). GeoGebra 3D dibuja superficies paramétricas con `Surface` y Matplotlib con `plot_surface`.

## Área de una superficie e integrales de superficie

Para medir la sábana estirada, se mide cada cuadrito estirado. Un rectángulo $[u,u+\Delta u]\times[v,v+\Delta v]$ del dominio va a un parche curvo de la superficie; por la diferenciabilidad, de cerca, el parche es casi el paralelogramo de lados $\mathbf r_u\,\Delta u$ y $\mathbf r_v\,\Delta v$, cuya área es

$$
\bigl|\mathbf r_u\Delta u\times\mathbf r_v\Delta v\bigr|=|\mathbf r_u\times\mathbf r_v|\,\Delta u\,\Delta v .
$$

Sumar y refinar da una integral doble en el dominio, como en el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html).

**Definición 12.5** (área e integral de superficie). Sea $S=\mathbf r(D)$ una superficie paramétrica regular (salvo, quizá, en un conjunto de área cero, como los polos o un borde) e inyectiva en el interior de $D$. Su **área** (*surface area*) es

$$
A(S)=\iint_D|\mathbf r_u\times\mathbf r_v|\,du\,dv .\tag{12.3}
$$

Si $f$ es continua sobre $S$, su **integral de superficie** (*surface integral*) es

$$
\iint_S f\,dS=\iint_D f\bigl(\mathbf r(u,v)\bigr)\,|\mathbf r_u\times\mathbf r_v|\,du\,dv .
$$

El símbolo $dS=|\mathbf r_u\times\mathbf r_v|\,du\,dv$ es el **elemento de área** (*area element*).

El factor $|\mathbf r_u\times\mathbf r_v|$ hace aquí el papel que el determinante jacobiano hacía en el [capítulo 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html): mide cuánto estira la parametrización el área. Y como allá, el resultado no depende de la parametrización elegida.

**Proposición 12.6** (independencia de la parametrización). Si $\Phi:D'\to D$, $(s,t)\mapsto(u,v)$, es un cambio de variables $C^1$, biyectivo y con jacobiano que no se anula, y $\tilde{\mathbf r}=\mathbf r\circ\Phi$, entonces

$$
\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t=\frac{\partial(u,v)}{\partial(s,t)}\;\mathbf r_u\times\mathbf r_v ,
$$

y las dos parametrizaciones dan la misma área y la misma integral de superficie.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-reparam).** Por la regla de la cadena, $\tilde{\mathbf r}_s=u_s\mathbf r_u+v_s\mathbf r_v$ y $\tilde{\mathbf r}_t=u_t\mathbf r_u+v_t\mathbf r_v$. El producto vectorial es bilineal, $\mathbf r_u\times\mathbf r_u=\mathbf r_v\times\mathbf r_v=\mathbf 0$ y $\mathbf r_v\times\mathbf r_u=-\mathbf r_u\times\mathbf r_v$, así que

$$
\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t=(u_sv_t-v_su_t)\,\mathbf r_u\times\mathbf r_v .
$$

El paréntesis es el determinante jacobiano de $\Phi$. Tomando normas, $|\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t|=\bigl|\tfrac{\partial(u,v)}{\partial(s,t)}\bigr|\,|\mathbf r_u\times\mathbf r_v|$, y el teorema de cambio de variables del [capítulo 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html) convierte $\iint_{D'}f(\tilde{\mathbf r})\,|\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t|\,ds\,dt$ en $\iint_Df(\mathbf r)\,|\mathbf r_u\times\mathbf r_v|\,du\,dv$. $\blacksquare$

∎

**Ejemplo 12.7** (el área de la esfera). Por [(12.1)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-esfera), $|\mathbf r_\varphi\times\mathbf r_\theta|=\sin\varphi$ (porque $|\mathbf r|=1$). Entonces

$$
A=\int_0^{2\pi}\!\!\int_0^\pi\sin\varphi\,d\varphi\,d\theta=2\pi\cdot2=4\pi .
$$

Arquímedes lo sabía: es el área lateral del cilindro que la envuelve, $2\pi\cdot2$. El factor $\sin\varphi$ encoge los cuadritos cerca de los polos.

*Diagrama: **El área como suma de parches.** A la izquierda, un cuadrito $\Delta u\times\Delta v$ del dominio y su imagen: el parche curvo y el paralelogramo tangente de lados $\mathbf r_u\Delta u$ y $\mathbf r_v\Delta v$, de área $|\mathbf r_u\times\mathbf r_v|\Delta u\Delta v$. A la derecha, la esfera en franjas de igual $\Delta\varphi$: la franja del ecuador es la más ancha ($\sin\varphi=1$) y las de los polos casi no tienen área ($\sin\varphi\approx0$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-2))

> **Laboratorio interactivo: Aproxima una esfera con parches y mira la suma de áreas |r_u × r_v| Δu Δv acercarse a 4π**
>
> Elige cuántas divisiones tienen $\varphi$ y $\theta$. La esfera se cubre con paralelogramos tangentes, cada uno con el área $|\mathbf r_\varphi\times\mathbf r_\theta|\,\Delta\varphi\,\Delta\theta=\sin\varphi\,\Delta\varphi\,\Delta\theta$ en el centro de su cuadrito; el color dice qué tan grande es. En la lista, cambia a la vista del poliedro inscrito, que une los vértices de la cuadrícula con caras planas. La lectura da las dos sumas y su error frente a $4\pi\approx12{,}566$. Gira la vista arrastrando o con el deslizador.
>
> Con pocas divisiones los parches se ven como tejas sueltas; al refinar, se pegan a la esfera y su suma se acerca a 4π.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-5

Para una gráfica, [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica) da $|\mathbf N|=\sqrt{1+f_x^2+f_y^2}$, y la fórmula del área queda

$$
A=\iint_D\sqrt{1+f_x^2+f_y^2}\;dA .
$$

Donde la superficie es empinada, la misma sombra esconde más área.

**Ejemplo 12.8** (el área de un paraboloide). Para $z=x^2+y^2$ sobre el disco $x^2+y^2\le1$: $f_x=2x$, $f_y=2y$ y $\sqrt{1+4(x^2+y^2)}$. En polares,

$$
A=\int_0^{2\pi}\!\!\int_0^1\sqrt{1+4r^2}\;r\,dr\,d\theta=2\pi\cdot\frac{(1+4r^2)^{3/2}}{12}\Big|_0^1=\frac{\pi}{6}\bigl(5\sqrt5-1\bigr)\approx5{,}330,
$$

algo más que el doble del disco que hace de sombra ($\pi\approx3{,}142$).

**Ejemplo 12.9** (el centro de una cáscara semiesférica). La semiesfera superior es $0\le\varphi\le\pi/2$, con área $2\pi$. Por la simetría, su centro de masa (con densidad constante) está en el eje $z$, a la altura

$$
\bar z=\frac{1}{2\pi}\iint_S z\,dS=\frac1{2\pi}\int_0^{2\pi}\!\!\int_0^{\pi/2}\cos\varphi\,\sin\varphi\,d\varphi\,d\theta=\frac{1}{2\pi}\cdot2\pi\cdot\frac12=\frac12 .
$$

Justo a la mitad (el [Ejercicio 12.8](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-ejr-9) explica por qué); en la semiesfera **maciza** está más abajo, en $3/8$.

## El flujo de un campo a través de una superficie orientada

> **Imagínalo así.** Tiende una red en un río: de frente a la corriente pasa todo lo posible; de canto, nada. Y hay que decidir qué lado cuenta como «hacia adelante»: el agua que cruza al revés se resta.

Para decir «hacia adelante» hace falta elegir un lado de la superficie, y no todas lo permiten.

**Definición 12.10** (superficie orientable). Una superficie $S$ es **orientable** (*orientable*) si existe un campo $\mathbf n$ de vectores normales **unitarios**, definido en todo $S$ (salvo quizá en su borde) y continuo. Cada elección de ese campo es una **orientación** (*orientation*); una superficie conexa orientable tiene exactamente dos. Si $\mathbf r$ es regular y $\mathbf n=\mathbf N/|\mathbf N|$, se dice que la parametrización **respeta** la orientación.

Una superficie cerrada, como la esfera, se orienta casi siempre con la **normal exterior** (*outward normal*). Una gráfica se orienta con la normal hacia arriba de [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica), o con la contraria.

**Ejemplo 12.11** (la banda de Möbius no se deja orientar). Toma una tira de papel, dale media vuelta y pega los extremos. La **banda de Möbius** (*Möbius strip*), descrita por August Möbius y por Johann Listing en 1858, se parametriza así:

$$
\mathbf r(u,v)=\Bigl(\bigl(1+v\cos\tfrac u2\bigr)\cos u,\ \bigl(1+v\cos\tfrac u2\bigr)\sin u,\ v\sin\tfrac u2\Bigr),
$$

con $0\le u\le2\pi$ y $-\tfrac12\le v\le\tfrac12$. Sobre la circunferencia central ($v=0$) la normal es $\mathbf N(u,0)=\bigl(\sin\tfrac u2\cos u,\ \sin\tfrac u2\sin u,\ -\cos\tfrac u2\bigr)$. En $u=0$ vale $(0,0,-1)$; en $u=2\pi$, que es el mismo punto de la banda, vale $(0,0,1)$. Si una normal continua existiera, al dar la vuelta tendría que volver igual: la banda tiene un solo lado.

*Diagrama: **Dos lados o uno.** A la izquierda, la esfera con sus normales exteriores: se puede pintar un lado de rojo y el otro de azul sin cruzar el borde. A la derecha, la banda de Möbius con una normal que se transporta a lo largo de la circunferencia central (flechas numeradas de 1 a 7): después de una vuelta completa, la flecha 7 llega al punto de partida apuntando al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-3))

> **Laboratorio interactivo: Arrastra la parametrización y mira el vector normal r_u × r_v; luego recorre la banda de Möbius y mira que no se deja orientar**
>
> Elige la superficie (esfera, cilindro, toro o banda de Möbius) y mueve $u$ y $v$ con los deslizadores: en el punto $\mathbf r(u,v)$ aparecen $\mathbf r_u$ (naranja), $\mathbf r_v$ (verde) y la normal $\mathbf r_u\times\mathbf r_v$ (azul), y la lectura da sus coordenadas y su longitud. En la banda, el botón «Recorrer la banda» lleva la normal una vuelta completa a lo largo de la circunferencia central y deja el rastro. Gira la vista arrastrando o con el deslizador.
>
> Mueve u y v y mira la normal cambiar de dirección pero quedarse siempre del mismo lado de la esfera, el cilindro o el toro. En la banda de Möbius, pulsa «Recorrer la banda».
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-3

Con una orientación elegida, el flujo suma la componente normal del campo.

**Definición 12.12** (flujo a través de una superficie). Sea $S$ orientada por $\mathbf n$ y $\mathbf F$ un campo continuo sobre $S$. El **flujo** (*flux*) de $\mathbf F$ a través de $S$ es

$$
\iint_S\mathbf F\cdot d\mathbf S=\iint_S\mathbf F\cdot\mathbf n\,dS=\iint_D\mathbf F\bigl(\mathbf r(u,v)\bigr)\cdot(\mathbf r_u\times\mathbf r_v)\,du\,dv ,\tag{12.4}
$$

la última igualdad si la parametrización respeta la orientación (si la invierte, cambia el signo).

Si $\mathbf F$ es la velocidad de un fluido, en un tiempo $\Delta t$ el agua que cruza un parche $\Delta S$ llena un prisma inclinado de arista $\mathbf F\Delta t$ y altura $(\mathbf F\cdot\mathbf n)\Delta t$: su volumen es $(\mathbf F\cdot\mathbf n)\,\Delta S\,\Delta t$. El flujo es el volumen que cruza por unidad de tiempo.

*Diagrama: **El flujo por un parche.** Un parche de área $\Delta S$ con su normal $\mathbf n$ y el campo $\mathbf F$ que lo cruza formando un ángulo $\alpha$ con $\mathbf n$. En un tiempo $\Delta t$ pasa el prisma inclinado de arista $\mathbf F\Delta t$; su altura es $|\mathbf F|\cos\alpha\,\Delta t$ y su volumen, $(\mathbf F\cdot\mathbf n)\Delta S\,\Delta t$. Abajo, tres posiciones: de frente ($\cos\alpha=1$), inclinado y de canto ($\cos\alpha=0$, no pasa nada).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-4))

> **Laboratorio interactivo: Gira un plano dentro de un campo uniforme y mira el flujo variar como el coseno del ángulo**
>
> Un campo uniforme $\mathbf F$ (flechas) atraviesa una placa cuadrada de área $A$. Gira la placa con los ángulos de inclinación y de giro, y cambia la intensidad del campo y el lado de la placa. La placa se pinta según cuánto pasa; la lectura da el ángulo $\alpha$ entre la normal y el campo, $\cos\alpha$ y el flujo $|\mathbf F|\,A\cos\alpha$, que se vuelve negativo cuando el campo entra por el lado de atrás. Abajo, la curva del flujo contra $\alpha$ con tu punto. Gira la vista arrastrando o con el deslizador.
>
> Cambia β: la placa gira alrededor del campo y el flujo no cambia, porque solo importa el ángulo α entre la normal y el campo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-4

**Ejemplo 12.13** (el campo radial a través de la esfera). Sea $\mathbf F=(x,y,z)$ y la esfera unidad con normal exterior. En la esfera, $\mathbf F(\mathbf r)=\mathbf r$ y, por [(12.1)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-esfera), $\mathbf F\cdot(\mathbf r_\varphi\times\mathbf r_\theta)=\sin\varphi\,|\mathbf r|^2=\sin\varphi$. Entonces

$$
\iint_S\mathbf F\cdot d\mathbf S=\int_0^{2\pi}\!\!\int_0^\pi\sin\varphi\,d\varphi\,d\theta=4\pi .
$$

Sin cuentas: en la esfera $\mathbf F=\mathbf n$, así que $\mathbf F\cdot\mathbf n=1$ y el flujo es el área.

**Ejemplo 12.14** (la lluvia sobre la sierra). Llueve parejo sobre la sierra de los Dos Cerros: el agua cae con velocidad $\mathbf F=(0,0,-c)$. ¿Cuánta agua atraviesa la ladera, la gráfica de $h$ sobre el cuadrado $[-1,1]\times[-1,1]$, con la normal hacia arriba? Por [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica), $\mathbf F\cdot\mathbf N=(0,0,-c)\cdot(-h_x,-h_y,1)=-c$, y

$$
\iint_S\mathbf F\cdot d\mathbf S=\iint_{[-1,1]^2}(-c)\,dA=-4c .
$$

El relieve no importa: la lluvia que cruza la ladera es la que cae sobre su sombra de 4 km², con signo negativo porque entra por arriba. La ladera empinada tiene más área pero recibe la lluvia más de canto, y las dos cosas se compensan.

## El teorema de Stokes: circulación por el borde y rotacional en la superficie

El teorema de Green del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) dice que en una región plana $D$

$$
\oint_{\partial D}\mathbf F\cdot d\mathbf r=\iint_D(Q_x-P_y)\,dA .
$$

El rotacional escalar $Q_x-P_y$ es la tercera componente de $\operatorname{rot}\mathbf F$, es decir $(\operatorname{rot}\mathbf F)\cdot\mathbf k$, y $\mathbf k$ es la normal de una región del plano $xy$. El teorema de Stokes dice que lo mismo vale si la región se levanta y se curva en el espacio, con tal de usar su propia normal.

Primero hay que acordar el sentido del borde.

**Definición 12.15** (orientación inducida en el borde). Sea $S$ una superficie orientada por $\mathbf n$ cuyo borde $\partial S$ está formado por curvas cerradas simples. El borde tiene la **orientación inducida** (*induced orientation*) si, al recorrerlo de pie sobre la superficie, con la cabeza en la dirección de $\mathbf n$, la superficie queda a la **izquierda**. Es la **regla de la mano derecha** (*right-hand rule*): con el pulgar en la dirección de $\mathbf n$, los otros dedos se cierran en el sentido del borde.

**Teorema 12.16** (teorema de Stokes). Sea $S$ una superficie orientada, suave a trozos, cuyo borde $\partial S$ está formado por finitas curvas cerradas simples $C^1$ a trozos con la orientación inducida, y sea $\mathbf F$ un campo $C^1$ en un abierto que contiene a $S$. Entonces

$$
\oint_{\partial S}\mathbf F\cdot d\mathbf r=\iint_S(\operatorname{rot}\mathbf F)\cdot d\mathbf S .\tag{12.5}
$$

La idea de la demostración: si la superficie es una gráfica, su borde es el borde de su sombra levantado; la integral de línea arriba se baja a una integral de línea abajo, y ahí trabaja Green.

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-stokes).** Se demuestra cuando $S$ es la gráfica de una $f$ de clase $C^2$ sobre una región $D$ del plano donde vale Green, con la normal hacia arriba [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica). Sea $\mathbf F=(P,Q,R)$.

*El lado izquierdo.* Si $(x(t),y(t))$, $a\le t\le b$, recorre $\partial D$ en sentido positivo, entonces $\mathbf r(t)=\bigl(x(t),y(t),f(x(t),y(t))\bigr)$ recorre $\partial S$ con la orientación inducida. Por la regla de la cadena, $dz=f_x\,dx+f_y\,dy$ a lo largo de la curva, así que

$$
\oint_{\partial S}P\,dx+Q\,dy+R\,dz=\oint_{\partial D}\bigl(P+Rf_x\bigr)\,dx+\bigl(Q+Rf_y\bigr)\,dy ,
$$

con $P$, $Q$ y $R$ evaluadas en $(x,y,f(x,y))$. Llama $\tilde P=P+Rf_x$ y $\tilde Q=Q+Rf_y$: son funciones de $(x,y)$ de clase $C^1$.

*Green.* El lado derecho es $\iint_D(\tilde Q_x-\tilde P_y)\,dA$. Con la regla de la cadena (cada función de $(x,y,f(x,y))$ se deriva en $x$ como $\partial_x+f_x\,\partial_z$):

$$
\tilde Q_x=Q_x+Q_zf_x+\bigl(R_x+R_zf_x\bigr)f_y+Rf_{yx},\qquad
\tilde P_y=P_y+P_zf_y+\bigl(R_y+R_zf_y\bigr)f_x+Rf_{xy}.
$$

Al restar, los términos $R_zf_xf_y$ se cancelan, y $Rf_{yx}$ con $Rf_{xy}$ también, por el teorema de Schwarz ($f$ es $C^2$). Queda

$$
\tilde Q_x-\tilde P_y=(R_y-Q_z)(-f_x)+(P_z-R_x)(-f_y)+(Q_x-P_y)\cdot1=(\operatorname{rot}\mathbf F)\cdot(-f_x,-f_y,1).
$$

*El lado derecho.* Por [(12.4)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-flujo) con $\mathbf N=(-f_x,-f_y,1)$, eso es exactamente el integrando de $\iint_S(\operatorname{rot}\mathbf F)\cdot d\mathbf S$. Las dos integrales coinciden. $\blacksquare$

∎

*Diagrama: **La demostración de Stokes para una gráfica, en cuatro pasos.** Arriba, la superficie $z=f(x,y)$ con su borde $\partial S$; abajo, su sombra $D$ con el borde $\partial D$. Las flechas verticales punteadas bajan cada punto del borde. La cadena: ① la circulación por $\partial S$, ② se baja a una integral de línea en $\partial D$ con $\tilde P$ y $\tilde Q$, ③ Green la vuelve una integral doble en $D$, ④ que es el flujo de $\operatorname{rot}\mathbf F$ con $\mathbf N=(-f_x,-f_y,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-6))

**La idea general.** Una superficie cualquiera se corta en pedazos que son gráficas. Al sumar Stokes en cada pedazo, cada costura interior se recorre dos veces en sentidos opuestos y se cancela; solo sobrevive el borde, como en las celdas de Green.

*Diagrama: **Remolinos que se cancelan.** Una cúpula cuadriculada con su normal hacia afuera y una pequeña circulación en cada celda, todas en el mismo sentido por la regla de la mano derecha. En cada costura entre dos celdas las flechas van en sentidos contrarios y se anulan; solo quedan las del borde, que recorren la circunferencia de abajo en sentido antihorario visto desde arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-5))

El teorema tiene una consecuencia sorprendente: el lado derecho solo depende del borde.

**Corolario 12.17** (mismo borde, mismo flujo del rotacional). Si $S_1$ y $S_2$ son dos superficies orientadas con el mismo borde, recorrido en el mismo sentido, entonces $\iint_{S_1}\operatorname{rot}\mathbf F\cdot d\mathbf S=\iint_{S_2}\operatorname{rot}\mathbf F\cdot d\mathbf S$. Y si $S$ es una superficie cerrada (sin borde), $\iint_S\operatorname{rot}\mathbf F\cdot d\mathbf S=0$.

**Demostración · [Corolario 12.17](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-misma-frontera).** Por el [Teorema 12.16](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-stokes), las dos integrales valen la misma circulación $\oint_C\mathbf F\cdot d\mathbf r$. Una superficie cerrada se corta con una curva en dos pedazos $S_1$ y $S_2$ con ese borde común; con la normal exterior, los bordes inducidos de los dos pedazos recorren la curva en sentidos opuestos, y las dos circulaciones se cancelan. $\blacksquare$

∎

**Ejemplo 12.18** (el viento de la sierra, con altura). Sea $\mathbf F=(x-y+z,\ x+y,\ xy)$: en el plano $z=0$ sus dos primeras componentes son el viento $\mathbf W=(x-y,x+y)$ del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html). Su rotacional es

$$
\operatorname{rot}\mathbf F=\bigl(R_y-Q_z,\ P_z-R_x,\ Q_x-P_y\bigr)=(x,\ 1-y,\ 2).
$$

En la circunferencia unidad del plano $z=0$, $\mathbf r(t)=(\cos t,\sin t,0)$, se tiene $\mathbf F\cdot\mathbf r'=1$, y la circulación es $2\pi$, la misma del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html). Por Stokes, el flujo de $\operatorname{rot}\mathbf F$ vale $2\pi$ a través de **cualquier** superficie con ese borde y la normal hacia arriba: el disco plano ($\iint 2\,dA=2\pi$), la semiesfera superior o una cúpula $z=c(1-x^2-y^2)$ de cualquier altura $c$. SymPy confirma las tres integrales directas.

> **Laboratorio interactivo: Infla una superficie con el mismo borde y mira que el flujo del rotacional no cambia**
>
> La cúpula $z=c\,(1-x^2-y^2)$ sobre el disco unidad tiene siempre el mismo borde, la circunferencia del suelo. Infla o desinfla la cúpula con el deslizador $c$ (con $c<0$ cuelga hacia abajo) o cambia a la semiesfera. Sobre la superficie se dibujan las flechas de $\operatorname{rot}\mathbf F=(x,1-y,2)$, y cada celda se pinta según su aporte $\operatorname{rot}\mathbf F\cdot\mathbf N\,\Delta u\,\Delta v$. La lectura da el área de la superficie, que cambia, y el flujo del rotacional calculado con la suma de celdas, que se queda en $2\pi\approx6{,}283$, igual a la circulación por el borde. Gira la vista arrastrando o con el deslizador.
>
> Mueve c: la superficie se infla, se aplana o cuelga hacia abajo, pero su borde no cambia. Las celdas cambian de color y de tamaño; mira la suma en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-1

Stokes también le da al rotacional su sentido físico. Si se aplica a un disco chico $S_\varepsilon$ de radio $\varepsilon$ centrado en $\mathbf a$ y perpendicular a un vector unitario $\mathbf n$, el flujo es aproximadamente $(\operatorname{rot}\mathbf F)(\mathbf a)\cdot\mathbf n\;\pi\varepsilon^2$, de modo que

$$
(\operatorname{rot}\mathbf F)(\mathbf a)\cdot\mathbf n=\lim_{\varepsilon\to0}\frac{1}{\pi\varepsilon^2}\oint_{\partial S_\varepsilon}\mathbf F\cdot d\mathbf r .
$$

Una ruedita de paletas con el eje en $\mathbf n$ gira más rápido cuando el eje apunta como $\operatorname{rot}\mathbf F$.

## El teorema de Gauss o de la divergencia

El teorema de la divergencia conecta un sólido con la superficie cerrada que lo envuelve.

> **Imagínalo así.** En una sala cerrada aparece gente por una puerta secreta del piso. Para saber cuánta por minuto no hace falta encontrarla: basta contar en las puertas cuántos salen menos cuántos entran.

**Teorema 12.19** (teorema de la divergencia de Gauss). Sea $E\subset\mathbb R^3$ una región sólida acotada cuya frontera $\partial E$ es una superficie cerrada suave a trozos, orientada con la normal exterior $\mathbf n$, y sea $\mathbf F$ un campo $C^1$ en un abierto que contiene a $E$. Entonces

$$
\iint_{\partial E}\mathbf F\cdot\mathbf n\,dS=\iiint_E\operatorname{div}\mathbf F\,dV .\tag{12.6}
$$

La idea de la demostración: se separa $\mathbf F$ en sus tres componentes y, para cada una, se integra la derivada en la dirección de esa componente con el teorema fundamental; quedan los valores en las tapas.

**Demostración · [Teorema 12.19](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-gauss).** Se demuestra cuando $E$ es **simple** en las tres direcciones: por ejemplo, simple en $z$ significa $E=\{(x,y,z):(x,y)\in D,\ g_1(x,y)\le z\le g_2(x,y)\}$ con $g_1\le g_2$ continuas, y del mismo modo en $x$ y en $y$. Las cajas, las bolas y los elipsoides lo son.

Con $\mathbf F=(P,Q,R)$, los dos lados de [(12.6)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-gauss) son sumas de tres términos, uno por componente. Basta probar

$$
\iint_{\partial E}R\,n_z\,dS=\iiint_E R_z\,dV ,
$$

porque los términos de $P$ y $Q$ son iguales usando que $E$ es simple en $x$ y en $y$.

*El sólido.* Por Fubini ([capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)) y el teorema fundamental en la variable $z$,

$$
\iiint_ER_z\,dV=\iint_D\Bigl(\int_{g_1}^{g_2}R_z\,dz\Bigr)dA=\iint_D\Bigl(R\bigl(x,y,g_2(x,y)\bigr)-R\bigl(x,y,g_1(x,y)\bigr)\Bigr)dA .
$$

*La frontera.* $\partial E$ tiene tres partes: la tapa de arriba $z=g_2$, la de abajo $z=g_1$ y, quizá, una pared vertical sobre $\partial D$. En la pared la normal es horizontal, $n_z=0$, y no aporta. En la tapa de arriba la normal exterior apunta hacia arriba, $\mathbf N=(-g_{2,x},-g_{2,y},1)$, y por [(12.4)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-flujo) el aporte de $(0,0,R)$ es $\iint_DR(x,y,g_2)\,dA$. En la de abajo la normal exterior apunta hacia abajo, $-(-g_{1,x},-g_{1,y},1)$, y el aporte es $-\iint_DR(x,y,g_1)\,dA$. La suma es la misma expresión de arriba. $\blacksquare$

∎

*Diagrama: **La demostración de Gauss para un sólido simple en z, vista de costado.** El sólido entre la tapa de abajo $z=g_1$ y la de arriba $z=g_2$, sobre la sombra $D$. En la tapa de arriba la normal exterior sube, en la de abajo baja y en la pared es horizontal, así que $R\,n_z$ no aporta en la pared. Una columna vertical muestra el teorema fundamental: $\int_{g_1}^{g_2}R_z\,dz=R(\text{arriba})-R(\text{abajo})$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-7))

**La idea general.** Un sólido cualquiera se corta en piezas simples. En una cara compartida las normales exteriores son opuestas: lo que sale de una pieza entra en la vecina y se cancela; queda la frontera exterior. Si el sólido tiene un hueco, como la región entre dos esferas, su frontera tiene dos piezas, y en la interior la normal exterior apunta **hacia el hueco**.

**Ejemplo 12.20** (otra vez el campo radial). Para $\mathbf F=(x,y,z)$, $\operatorname{div}\mathbf F=1+1+1=3$, y en la bola unidad $B$

$$
\iiint_B3\,dV=3\cdot\frac43\pi=4\pi ,
$$

el mismo flujo del [Ejemplo 12.13](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-ej-flujo-esfera). La práctica de abajo hace las dos cuentas con SymPy.

**Ejemplo 12.21** (un cubo, cara por cara). Sea $\mathbf F=(x^2,y^2,z^2)$ y el cubo $[0,1]^3$. Con Gauss: $\operatorname{div}\mathbf F=2x+2y+2z$ y

$$
\iiint_{[0,1]^3}(2x+2y+2z)\,dV=3\cdot2\cdot\frac12=3 .
$$

Cara por cara: en la cara $x=1$ la normal es $(1,0,0)$ y $\mathbf F\cdot\mathbf n=1$, que da $1$; en la cara $x=0$ la normal es $(-1,0,0)$ y $\mathbf F\cdot\mathbf n=-x^2=0$. Lo mismo en $y$ y en $z$: el total es $1+1+1=3$.

Como Stokes hizo con el rotacional, Gauss le da a la divergencia su sentido físico. Para una bola chica $B_\varepsilon$ alrededor de $\mathbf a$,

$$
\operatorname{div}\mathbf F(\mathbf a)=\lim_{\varepsilon\to0}\frac{1}{\operatorname{vol}(B_\varepsilon)}\iint_{\partial B_\varepsilon}\mathbf F\cdot\mathbf n\,dS :
$$

la divergencia es el flujo que sale por unidad de volumen, medida sin derivar ([capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html)).

### Práctica (en la terminal): El teorema de la divergencia con SymPy

Vas a calcular el flujo de $\mathbf F=(x,y,z)$ por la esfera unidad como integral de superficie y como integral de la divergencia, y con una suma de parches en NumPy. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `gauss.py` dentro de `varias-variables`.

```
"""Verifica el teorema de la divergencia para F = (x, y, z) en la esfera unidad.

Uso: python gauss.py
"""
import numpy as np
import sympy as sp

x, y, z = sp.symbols("x y z", real=True)
fi, te, rho = sp.symbols("phi theta rho", nonnegative=True)
F = sp.Matrix([x, y, z])

# 1) El flujo por la esfera: r(phi, theta) y la normal r_phi x r_theta
r = sp.Matrix([sp.sin(fi) * sp.cos(te), sp.sin(fi) * sp.sin(te), sp.cos(fi)])
N = r.diff(fi).cross(r.diff(te))
print("normal r_phi x r_theta =", list(sp.simplify(N)))
integrando = sp.simplify(F.subs({x: r[0], y: r[1], z: r[2]}).dot(N))
print("F(r) . N =", integrando)
flujo = sp.integrate(integrando, (te, 0, 2 * sp.pi), (fi, 0, sp.pi))
print("flujo por la esfera =", flujo)

# 2) La divergencia integrada en la bola, en coordenadas esféricas
div = sum(sp.diff(F[i], v) for i, v in enumerate((x, y, z)))
print("div F =", div)
volumen = sp.integrate(div * rho**2 * sp.sin(fi), (rho, 0, 1), (te, 0, 2 * sp.pi), (fi, 0, sp.pi))
print("integral de div F en la bola =", volumen)
print("iguales:", sp.simplify(flujo - volumen) == 0)

# 3) La misma cuenta con NumPy: suma de parches con n x 2n celdas
for n in (10, 100, 1000):
    h = np.pi / n
    f = (np.arange(n) + 0.5) * h
    suma = 2 * n * np.sum(np.sin(f)) * h * h
    print(f"n = {n:>4}: suma de parches = {suma:.8f}   error = {suma - 4 * np.pi:.1e}")
```

2. Córrelo:

```
# Windows
python gauss.py

# macOS y Linux
python3 gauss.py
```

En esta máquina, la salida fue:

```
normal r_phi x r_theta = [sin(phi)**2*cos(theta), sin(phi)**2*sin(theta), sin(2*phi)/2]
F(r) . N = sin(phi)
flujo por la esfera = 4*pi
div F = 3
integral de div F en la bola = 4*pi
iguales: True
n =   10: suma de parches = 12.61819689   error = 5.2e-02
n =  100: suma de parches = 12.56688740   error = 5.2e-04
n = 1000: suma de parches = 12.56637578   error = 5.2e-06
```

**Qué observar:** las dos integrales dan $4\pi$. Para el flujo hubo que parametrizar, derivar, hacer un producto vectorial y simplificar ($\sin2\varphi/2$ es $\sin\varphi\cos\varphi$); para la divergencia bastó integrar la constante 3 en la bola. La suma de parches divide su error por 100 cada vez que $n$ se multiplica por 10: es la regla del punto medio, con error del orden de $1/n^2$.

## Interpretación física: carga, fluidos y la ley de Gauss

**La carga puntual.** Una carga $q$ en el origen produce el campo eléctrico

$$
\mathbf E=\frac{q}{4\pi\varepsilon_0}\,\frac{\mathbf x}{\|\mathbf x\|^3},
$$

donde $\varepsilon_0$ es la **permitividad del vacío** (*vacuum permittivity*), una constante de la naturaleza. Fuera del origen, $\operatorname{div}\mathbf E=0$ (una cuenta directa, ejercicio). En la esfera de radio $R$ centrada en la carga, $\mathbf E$ apunta como $\mathbf n$ y mide $q/(4\pi\varepsilon_0R^2)$; multiplicado por el área $4\pi R^2$, el flujo es $q/\varepsilon_0$, **sin importar el radio**.

¿Y si la superficie $S$ no es una esfera? Gauss no se aplica directo, porque $\mathbf E$ explota en el origen, pero sí en la región entre $S$ y una esferita $S_\varepsilon$ alrededor de la carga: ahí $\operatorname{div}\mathbf E=0$ y el flujo total es cero. Como en $S_\varepsilon$ la normal exterior de esa región apunta hacia la carga, el flujo por $S$ es igual al de $S_\varepsilon$ hacia afuera, $q/\varepsilon_0$. Si $S$ no rodea la carga, $\mathbf E$ es $C^1$ en todo el sólido y el flujo es $0$. Es el mismo argumento de las regiones con agujeros del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html).

*Diagrama: **La ley de Gauss en tres casos.** A la izquierda, una superficie irregular que rodea la carga: el flujo es $q/\varepsilon_0$. En el centro, la demostración: la región entre esa superficie y una esferita alrededor de la carga, con la normal de la esferita apuntando hacia la carga; ahí la divergencia es cero. A la derecha, una superficie que deja la carga afuera: lo que entra por un lado sale por el otro y el flujo es 0.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-8))

Por superposición, para varias cargas el flujo por $S$ es la carga encerrada sobre $\varepsilon_0$: la **ley de Gauss** (*Gauss's law*), $\iint_S\mathbf E\cdot d\mathbf S=Q_{\text{int}}/\varepsilon_0$. Con una distribución continua de carga de densidad $\rho$, el teorema de la divergencia convierte la ley integral en la ley local $\operatorname{div}\mathbf E=\rho/\varepsilon_0$, porque las dos integrales coinciden en toda bola, por chica que sea.

> **Laboratorio interactivo: Mueve una esfera dentro de un campo con una fuente y mira que el flujo solo cambia cuando la fuente entra o sale**
>
> Hay una fuente puntual en el origen, $\mathbf F=\mathbf x/\|\mathbf x\|^3$, y, si la activas, un sumidero de la misma intensidad en $(1{,}5;\,0;\,0)$. Mueve el centro de la esfera con los deslizadores $x_0$, $y_0$, $z_0$ y cambia su radio. Las flechas del campo se dibujan en la esfera, en azul las que salen y en naranja las que entran. La lectura da el flujo calculado con una suma de 25.000 parches, comparado con $4\pi$ por cada fuente encerrada, y dice qué fuentes quedan adentro. Gira la vista arrastrando o con el deslizador.
>
> Mueve la esfera de modo que la fuente quede adentro, afuera y casi en el borde. El flujo salta de 4π a 0 solo cuando la fuente cruza la superficie.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-2

**Las ecuaciones de Maxwell.** Las cuatro leyes del electromagnetismo se escriben de dos maneras, y Gauss y Stokes son el diccionario entre ellas:

| Ley | Forma integral | Forma local | Teorema que las une |
|---|---|---|---|
| Gauss (eléctrica) | $\iint_S\mathbf E\cdot d\mathbf S=Q_{\text{int}}/\varepsilon_0$ | $\operatorname{div}\mathbf E=\rho/\varepsilon_0$ | divergencia |
| Gauss (magnética) | $\iint_S\mathbf B\cdot d\mathbf S=0$ | $\operatorname{div}\mathbf B=0$ | divergencia |
| Faraday | $\oint_C\mathbf E\cdot d\mathbf r=-\frac{d}{dt}\iint_S\mathbf B\cdot d\mathbf S$ | $\operatorname{rot}\mathbf E=-\partial\mathbf B/\partial t$ | Stokes |
| Ampère-Maxwell | $\oint_C\mathbf B\cdot d\mathbf r=\mu_0I+\mu_0\varepsilon_0\frac{d}{dt}\iint_S\mathbf E\cdot d\mathbf S$ | $\operatorname{rot}\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\,\partial\mathbf E/\partial t$ | Stokes |

La forma integral es la que se mide; la local, la que se resuelve en una computadora. El diseño de capacitores y antenas parte de la ley de Gauss.

**Los fluidos.** Si $\rho$ es la densidad de un fluido y $\mathbf v$ su velocidad, la masa dentro de una región fija $E$ solo cambia por lo que cruza su frontera:

$$
\frac{d}{dt}\iiint_E\rho\,dV=-\iint_{\partial E}\rho\,\mathbf v\cdot d\mathbf S=-\iiint_E\operatorname{div}(\rho\mathbf v)\,dV .
$$

Como vale para toda región, $\partial\rho/\partial t+\operatorname{div}(\rho\mathbf v)=0$: la **ecuación de continuidad** (*continuity equation*). Si el fluido es incompresible, $\operatorname{div}\mathbf v=0$. En la atmósfera, donde el viento de superficie converge (divergencia negativa), el aire no puede acumularse y sube: ahí se forman nubes. El modelo **GFS** (*Global Forecast System*, sistema de pronóstico global) de la **NOAA** (*National Oceanic and Atmospheric Administration*, Administración Nacional Oceánica y Atmosférica de Estados Unidos) publica esos vientos, y [earth.nullschool.net](https://earth.nullschool.net/) los dibuja.

> **En la práctica.** **Gauss en cada celda.** La dinámica de fluidos computacional parte el dominio en millones de celdas y, en el **método de volúmenes finitos** (*finite volume method*), escribe para cada una la forma integral: lo que cambia adentro es lo que entra menos lo que sale por sus caras. Como el flujo por una cara compartida sale de una celda y entra exactamente en la vecina, la masa total del esquema se conserva exactamente, salvo el redondeo de la máquina: es la cancelación de la demostración de Gauss, hecha a propósito. [OpenFOAM](https://www.openfoam.com/), software libre de simulación de fluidos, funciona así. El **método de elementos finitos** (*finite element method*), usado en estructuras y en electromagnetismo, empieza por integrar por partes en varias variables, que es Gauss aplicado al producto de una función por un campo.

## Una sola idea detrás de todo: ∫ de dω sobre la región es ∫ de ω sobre el borde (las formas diferenciales están en Geometría diferencial)

Pon los teoremas del curso uno al lado del otro:

| Teorema | La derivada, en la región | La función, en el borde |
|---|---|---|
| Fundamental del cálculo | $\int_a^bf'(x)\,dx$ en el segmento $[a,b]$ | $f(b)-f(a)$ en sus dos extremos |
| Fundamental de las integrales de línea ([cap. 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html)) | $\int_C\nabla f\cdot d\mathbf r$ en la curva | $f(B)-f(A)$ en sus extremos |
| Green ([cap. 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html)) | $\iint_D(Q_x-P_y)\,dA$ en la región plana | $\oint_{\partial D}P\,dx+Q\,dy$ en su borde |
| Stokes | $\iint_S\operatorname{rot}\mathbf F\cdot d\mathbf S$ en la superficie | $\oint_{\partial S}\mathbf F\cdot d\mathbf r$ en su curva borde |
| Gauss | $\iiint_E\operatorname{div}\mathbf F\,dV$ en el sólido | $\iint_{\partial E}\mathbf F\cdot d\mathbf S$ en su superficie |

En cada fila, a la izquierda se integra una **derivada** sobre una región de dimensión $k$, y a la derecha se integra la **función** sobre el borde, de dimensión $k-1$, con el borde orientado según la región: el signo menos de $f(a)$ es la orientación «hacia adentro» de un extremo.

*Diagrama: **La escalera de los teoremas fundamentales.** Cinco peldaños, de dimensión 1 a 3: el segmento con sus dos extremos, la curva en un campo gradiente, la región plana con su borde, la superficie con su curva borde y el sólido con su piel. En cada peldaño, a la izquierda la derivada que se integra (derivada, gradiente, rotacional escalar, rotacional, divergencia) y a la derecha lo que queda en el borde. Arriba de todo, la fórmula que los resume: la integral de $d\omega$ sobre $M$ es la integral de $\omega$ sobre $\partial M$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-9))

La geometría diferencial unifica la tabla con las **formas diferenciales** (*differential forms*): objetos $\omega$ que se integran sobre curvas, superficies o sólidos, y una sola derivada, la **derivada exterior** $d\omega$ (*exterior derivative*), que en cada dimensión es el gradiente, el rotacional o la divergencia. Con ese lenguaje, desarrollado por Élie Cartan a comienzos del siglo XX, todos los teoremas de la tabla son uno, el **teorema de Stokes generalizado** (*generalized Stokes theorem*):

$$
\int_M d\omega=\int_{\partial M}\omega .
$$

Y las identidades del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html), $\operatorname{rot}(\nabla f)=\mathbf 0$ y $\operatorname{div}(\operatorname{rot}\mathbf F)=0$, son las dos caras de un mismo hecho, $d(d\omega)=0$, que se lee en las regiones como «el borde de un borde es vacío»: una superficie cerrada no tiene curva borde, y por eso el flujo de un rotacional a través de ella es cero ([Corolario 12.17](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-misma-frontera)). Las formas diferenciales y esta versión general están en [Geometría diferencial](https://aaramirez.github.io/mate-geometria-diferencial/temario.html).

La historia de los nombres no sigue el orden de la tabla. George Green publicó su teorema en 1828, en un ensayo sobre electricidad y magnetismo. Mijaíl Ostrogradski demostró el de la divergencia en general en 1826, estudiando el calor. El de Stokes apareció en una carta de William Thomson (lord Kelvin) a George Stokes en 1850, y Stokes lo puso como pregunta del examen del Premio Smith de Cambridge en 1854.

En la práctica, elegir el teorema es mirar la dimensión de la región y lo que se quiere calcular.

*Diagrama: **¿Green, Stokes o Gauss?** Un diagrama de flujo. Si lo que se integra es una circulación por una curva cerrada: si la curva está en un plano, Green; si está en el espacio, Stokes con cualquier superficie cómoda que tenga ese borde (casi siempre un disco plano). Si es un flujo a través de una superficie: si la superficie es cerrada, Gauss; si no lo es pero el campo es un rotacional, Stokes; si no, se cierra la superficie con una tapa, se aplica Gauss y se resta el flujo por la tapa. Si es un flujo de un campo con una singularidad adentro, se aísla con una esferita.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-10))

## Ejercicios

**Ejercicio 12.1** ★☆☆. Parametriza el cilindro $x^2+y^2=1$, $0\le z\le2$, calcula su normal y su área.

**Pista.** Usa $\mathbf r(\theta,z)=(\cos\theta,\sin\theta,z)$.

**Solución.** $\mathbf r_\theta=(-\sin\theta,\cos\theta,0)$, $\mathbf r_z=(0,0,1)$ y $\mathbf r_\theta\times\mathbf r_z=(\cos\theta,\sin\theta,0)$, la normal exterior, de norma 1. El área es $\int_0^2\int_0^{2\pi}1\,d\theta\,dz=4\pi$.

**Ejercicio 12.2** ★☆☆. Calcula el flujo de $\mathbf F=(0,0,1)$ a través de la semiesfera superior $x^2+y^2+z^2=1$, $z\ge0$, con la normal exterior. Explica el resultado con una sombra.

**Pista.** En la parametrización esférica, $\mathbf F\cdot(\mathbf r_\varphi\times\mathbf r_\theta)=\sin\varphi\cos\varphi$.

**Solución.** $\int_0^{2\pi}\int_0^{\pi/2}\sin\varphi\cos\varphi\,d\varphi\,d\theta=2\pi\cdot\frac12=\pi$. Es el área del disco unidad, la sombra de la semiesfera: como en la lluvia sobre la sierra, un campo vertical constante solo ve la sombra.

**Ejercicio 12.3** ★★☆. Calcula el área del cono $z=\sqrt{x^2+y^2}$ con $0\le z\le1$.

**Pista.** Con la parametrización del [Ejemplo 12.4](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-ej-cono), $|\mathbf r_r\times\mathbf r_\theta|=r\sqrt2$.

**Solución.** $\int_0^{2\pi}\int_0^1r\sqrt2\,dr\,d\theta=\sqrt2\,\pi\approx4{,}443$. Con la fórmula de la gráfica: $\sqrt{1+f_x^2+f_y^2}=\sqrt2$ y la sombra mide $\pi$.

**Ejercicio 12.4** ★★☆. Verifica el teorema de Stokes para $\mathbf F=(-y,x,0)$ en la semiesfera superior unidad con la normal exterior: calcula los dos lados.

**Pista.** $\operatorname{rot}\mathbf F=(0,0,2)$, y el borde es la circunferencia unidad del plano $z=0$ en sentido antihorario visto desde arriba.

**Solución.** Circulación: $\mathbf F\cdot\mathbf r'=\sin^2t+\cos^2t=1$, total $2\pi$. Flujo: $(0,0,2)\cdot(\mathbf r_\varphi\times\mathbf r_\theta)=2\sin\varphi\cos\varphi$, y $\int_0^{2\pi}\int_0^{\pi/2}2\sin\varphi\cos\varphi\,d\varphi\,d\theta=2\pi$.

**Ejercicio 12.5** ★★☆. Calcula el flujo de $\mathbf F=(x,y,z)$ hacia afuera del cilindro macizo $x^2+y^2\le1$, $0\le z\le1$, con Gauss y cara por cara.

**Pista.** En la pared, $\mathbf n=(x,y,0)$; en la tapa de arriba, $\mathbf n=(0,0,1)$; en la de abajo, $z=0$.

**Solución.** Gauss: $\operatorname{div}\mathbf F=3$ por el volumen $\pi$ da $3\pi$. Cara por cara: en la pared $\mathbf F\cdot\mathbf n=x^2+y^2=1$, que por el área $2\pi$ da $2\pi$; en la tapa de arriba $\mathbf F\cdot\mathbf n=z=1$ por el área $\pi$; en la de abajo $\mathbf F\cdot\mathbf n=-z=0$. Total $3\pi$.

**Ejercicio 12.6** ★★☆. Prueba que, fuera del origen, $\operatorname{div}\bigl(\mathbf x/\|\mathbf x\|^3\bigr)=0$.

**Pista.** Con $\rho=\|\mathbf x\|$, $\partial\rho/\partial x=x/\rho$, así que $\partial_x(x\rho^{-3})=\rho^{-3}-3x^2\rho^{-5}$.

**Solución.** Sumando las tres derivadas, $3\rho^{-3}-3(x^2+y^2+z^2)\rho^{-5}=3\rho^{-3}-3\rho^{-3}=0$.

**Ejercicio 12.7** ★★★. Calcula el flujo de $\mathbf F=\mathbf x/\|\mathbf x\|^3$ hacia afuera de la superficie del cubo $[-1,1]^3$ sin parametrizar ninguna cara.

**Pista.** Aísla el origen con una esferita y usa el ejercicio anterior.

**Solución.** En el cubo menos una bolita de radio $\varepsilon$ la divergencia es cero, así que el flujo por el cubo es el de la esferita: $\frac1{\varepsilon^2}\cdot4\pi\varepsilon^2=4\pi$.

**Ejercicio 12.8** ★★★. Arquímedes probó que la zona de la esfera unidad entre los planos $z=a$ y $z=b$ ($-1\le a<b\le1$) tiene área $2\pi(b-a)$, la misma que la franja del cilindro circunscrito a esas alturas. Demuéstralo.

**Pista.** En esféricas, $z=\cos\varphi$; la zona es $\varphi_2\le\varphi\le\varphi_1$ con $\cos\varphi_1=a$ y $\cos\varphi_2=b$.

**Solución.** El área es $\int_0^{2\pi}\int_{\varphi_2}^{\varphi_1}\sin\varphi\,d\varphi\,d\theta=2\pi(\cos\varphi_2-\cos\varphi_1)=2\pi(b-a)$. Solo depende del ancho de la zona, no de su altura: por eso el centro de la cáscara semiesférica está en $1/2$.

**Ejercicio 12.9** ★★★. Sea $\mathbf F$ un campo $C^2$ y $S$ una superficie cerrada que encierra un sólido $E$. Prueba de dos maneras que $\iint_S\operatorname{rot}\mathbf F\cdot d\mathbf S=0$: con Gauss y con Stokes.

**Pista.** Para Gauss usa la identidad del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html); para Stokes, corta $S$ en dos.

**Solución.** Con Gauss: $\iiint_E\operatorname{div}(\operatorname{rot}\mathbf F)\,dV=0$. Con Stokes: una curva $C$ corta $S$ en dos pedazos cuyos bordes inducidos recorren $C$ en sentidos opuestos, y las dos circulaciones se cancelan.

## Con la IA

### Prompt para la IA: Elegir el teorema

```
Dame seis integrales de superficie o de línea en el espacio en las que convenga Stokes, Gauss o ninguno. No me digas cuál: yo elijo y justifico (dimensión, superficie cerrada o no, singularidades) y tú me corriges.
```

### Prompt para la IA: Revisar mi orientación

```
Antes de integrar un flujo, revisa conmigo si mi $\mathbf r_u\times\mathbf r_v$ apunta hacia donde pide el enunciado y si el borde que uso en Stokes tiene la orientación inducida. No me des el resultado. Empieza con la semiesfera inferior y la normal hacia abajo.
```

## La idea clave

Green, Stokes y Gauss dicen lo mismo: integrar una derivada en una región es integrar la función en su borde. La normal de una superficie es $\mathbf r_u\times\mathbf r_v$, su área suma $|\mathbf r_u\times\mathbf r_v|\,du\,dv$ y el flujo suma la componente normal del campo. Stokes iguala la circulación por el borde con el flujo del rotacional, sea cual sea la superficie; Gauss iguala lo que sale por la piel de un sólido con la divergencia de adentro. Por eso el flujo de $(x,y,z)$ por la esfera unidad es $4\pi$ y el de una carga no depende de la superficie que la rodea.

## Pruébate

### Pruébate

- **¿Qué vector es normal a la superficie $\mathbf r(u,v)$ y qué mide su longitud?**
  Respuesta: $\mathbf r_u\times\mathbf r_v$; su longitud es el factor por el que se multiplica el área de un cuadrito $\Delta u\,\Delta v$.
- **¿Por qué la parametrización esférica no es regular en los polos?**
  Respuesta: Porque $\mathbf r_\varphi\times\mathbf r_\theta=\sin\varphi\,\mathbf r$ se anula en $\varphi=0$ y $\varphi=\pi$: todos los $\theta$ dan el mismo punto.
- **¿Cuánto vale el flujo de un campo paralelo a una superficie plana?**
  Respuesta: Cero: el campo la cruza de canto y $\mathbf F\cdot\mathbf n=0$.
- **¿Por qué el flujo de $\operatorname{rot}\mathbf F$ es el mismo por el disco y por la semiesfera con el mismo borde?**
  Respuesta: Por el teorema de Stokes, los dos valen la circulación de $\mathbf F$ por el borde común.
- **¿Cuánto vale el flujo de $\mathbf F=(x,y,z)$ hacia afuera de la esfera unidad?**
  Respuesta: $4\pi$: la divergencia 3 por el volumen $4\pi/3$.
- **¿Por qué el flujo de una carga puntual por una superficie que no la encierra es cero?**
  Respuesta: Porque la divergencia del campo es cero en todo el sólido encerrado, y Gauss da flujo cero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la linterna de Schwarz y por qué muestra que el área de una superficie no se puede definir como el límite de las áreas de poliedros inscritos cualesquiera?
   Pista: busca «Schwarz lantern surface area».
2. ¿Qué es la botella de Klein y por qué no se puede construir en el espacio de tres dimensiones sin que se corte a sí misma?
   Pista: busca «Klein bottle immersion non-orientable».
3. ¿Qué dice el teorema de la bola peluda y qué tiene que ver con que siempre haya un punto de la Tierra sin viento horizontal?
   Pista: busca «hairy ball theorem wind».
4. ¿Qué es un estereorradián y por qué el flujo de $\mathbf x/\|\mathbf x\|^3$ por un pedazo de superficie mide cuánto del cielo ocupa ese pedazo visto desde el origen?
   Pista: busca «solid angle steradian flux».
5. ¿Qué son las identidades de Green y por qué son la herramienta básica para resolver la ecuación de Laplace?
   Pista: busca «Green's identities Laplace equation»; el tema está en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html).

## Para saber más

### Para saber más

- [Surface Integrals (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/6-6-surface-integrals) · parametrizaciones, área, integrales de superficie y flujo, con ejemplos, en inglés
- [Stokes' Theorem (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/6-7-stokes-theorem) · enunciado, orientación del borde y aplicaciones, en inglés
- [The Divergence Theorem (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/6-8-the-divergence-theorem) · teorema de Gauss, ley de Gauss y regiones con huecos, en inglés
- [Surface Integrals (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/SurfaceIntegrals.aspx) · ejemplos resueltos paso a paso, en inglés
- [Generalized Stokes theorem](https://en.wikipedia.org/wiki/Generalized_Stokes_theorem) · la versión con formas diferenciales y su historia, en inglés
- [sympy.vector](https://docs.sympy.org/latest/modules/vector/index.html) · gradiente, divergencia y rotacional simbólicos en SymPy, en inglés
