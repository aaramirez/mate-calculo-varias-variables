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
