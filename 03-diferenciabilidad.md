---
titulo: "Derivadas parciales, direccionales y diferenciabilidad"
curso: "Cálculo en varias variables"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
