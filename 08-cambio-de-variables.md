---
titulo: "Cambio de variables: polares, cilíndricas y esféricas"
curso: "Cálculo en varias variables"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
