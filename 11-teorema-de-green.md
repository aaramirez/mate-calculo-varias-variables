---
titulo: "El teorema de Green"
curso: "Cálculo en varias variables"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
