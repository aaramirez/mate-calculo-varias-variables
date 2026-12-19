---
titulo: "Integrales dobles y triples"
curso: "Cálculo en varias variables"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
