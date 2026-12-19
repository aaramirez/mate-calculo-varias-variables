---
titulo: "Fórmula de Taylor, extremos y multiplicadores de Lagrange"
curso: "Cálculo en varias variables"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
