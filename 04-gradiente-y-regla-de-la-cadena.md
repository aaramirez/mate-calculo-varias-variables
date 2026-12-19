---
titulo: "El gradiente, el plano tangente y la regla de la cadena"
curso: "Cálculo en varias variables"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
