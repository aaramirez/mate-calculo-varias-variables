---
titulo: "Curvas en el plano y en el espacio"
curso: "Cálculo en varias variables"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
