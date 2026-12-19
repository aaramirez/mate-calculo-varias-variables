---
titulo: "Campos vectoriales: divergencia, rotacional y laplaciano"
curso: "Cálculo en varias variables"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
