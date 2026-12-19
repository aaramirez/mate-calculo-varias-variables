---
titulo: "Integrales de línea, potenciales e independencia del camino"
curso: "Cálculo en varias variables"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
