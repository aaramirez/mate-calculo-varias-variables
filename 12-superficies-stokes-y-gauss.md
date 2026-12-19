---
titulo: "Integrales de superficie y los teoremas de Stokes y de Gauss"
curso: "Cálculo en varias variables"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integrales de superficie y los teoremas de Stokes y de Gauss

*Una red tendida en un río deja pasar más o menos agua según la corriente, su tamaño y cuánto la inclines. Medir eso es integrar un campo sobre una superficie. Este capítulo parametriza superficies, calcula su vector normal y su área, define el flujo a través de ellas y demuestra los dos grandes teoremas del análisis vectorial: el de Stokes, que lleva el teorema de Green a superficies curvas del espacio, y el de Gauss, que mide lo que nace dentro de un sólido contando lo que sale por su piel. Al final, los tres teoremas y el teorema fundamental del cálculo resultan ser uno solo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Superficies paramétricas e implícitas, y su vector normal

Una curva del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html) era un intervalo doblado en el espacio. Una superficie es lo mismo con dos parámetros: un trozo del plano $(u,v)$ curvado y estirado.

> **Imagínalo así.** Estira una sábana de goma cuadriculada sobre un globo: las líneas de la cuadrícula se vuelven meridianos y paralelos. La sábana plana es el dominio de los parámetros, el globo cubierto es la superficie y la regla que dice a dónde va cada punto de la sábana es la parametrización.

**Definición 12.1** (superficie paramétrica y vector normal). Sea $D\subseteq\mathbb R^2$ una región y $\mathbf r:D\to\mathbb R^3$, $\mathbf r(u,v)=\bigl(x(u,v),y(u,v),z(u,v)\bigr)$, una función de clase $C^1$. Su imagen $S=\mathbf r(D)$ es una **superficie paramétrica** (*parametric surface*).

- Los **vectores tangentes** (*tangent vectors*) son $\mathbf r_u=\partial\mathbf r/\partial u$ y $\mathbf r_v=\partial\mathbf r/\partial v$: las velocidades de las curvas $v=\text{cte}$ y $u=\text{cte}$ de la cuadrícula.
- El **vector normal** (*normal vector*) es $\mathbf N=\mathbf r_u\times\mathbf r_v$.
- La parametrización es **regular** (*regular*) en $(u,v)$ si $\mathbf N(u,v)\ne\mathbf 0$. Ahí el **plano tangente** (*tangent plane*) es el que pasa por $\mathbf r(u,v)$ y es perpendicular a $\mathbf N$.

El producto vectorial de dos vectores es perpendicular a los dos y su longitud es el área del paralelogramo que forman ([Geometría, capítulo 6](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)). Por eso $\mathbf N$ es perpendicular a la superficie, y se anula cuando la cuadrícula se aplasta.

*Diagrama: **Parametrizar es acomodar una cuadrícula.** A la izquierda, el rectángulo de parámetros $(\varphi,\theta)$ con un cuadrito destacado. A la derecha, la esfera unidad con la imagen de la cuadrícula: meridianos ($\theta$ fijo) y paralelos ($\varphi$ fijo). En el punto imagen del cuadrito salen $\mathbf r_\varphi$ (a lo largo del meridiano), $\mathbf r_\theta$ (a lo largo del paralelo) y la normal $\mathbf N=\mathbf r_\varphi\times\mathbf r_\theta$, que apunta hacia afuera.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-1))

**Ejemplo 12.2** (la esfera y su normal). La esfera unidad se parametrizó en el [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) con las coordenadas esféricas del curso:

$$
\mathbf r(\varphi,\theta)=(\sin\varphi\cos\theta,\;\sin\varphi\sin\theta,\;\cos\varphi),\qquad 0\le\varphi\le\pi,\ 0\le\theta\le2\pi .
$$

Derivando, $\mathbf r_\varphi=(\cos\varphi\cos\theta,\cos\varphi\sin\theta,-\sin\varphi)$ y $\mathbf r_\theta=(-\sin\varphi\sin\theta,\sin\varphi\cos\theta,0)$, y la cuenta del producto vectorial da

$$
\mathbf r_\varphi\times\mathbf r_\theta=\sin\varphi\,(\sin\varphi\cos\theta,\ \sin\varphi\sin\theta,\ \cos\varphi)=\sin\varphi\;\mathbf r(\varphi,\theta).\tag{12.1}
$$

La normal es el propio punto multiplicado por $\sin\varphi\ge0$: apunta hacia **afuera**. En los polos ($\varphi=0$ y $\varphi=\pi$) se anula aunque la esfera sea lisa: la culpa es de las coordenadas, como el origen en polares.

**Ejemplo 12.3** (la gráfica de una función). Toda gráfica $z=f(x,y)$ se parametriza con $x$ e $y$ mismos: $\mathbf r(x,y)=(x,y,f(x,y))$. Entonces $\mathbf r_x=(1,0,f_x)$, $\mathbf r_y=(0,1,f_y)$ y

$$
\mathbf N=\mathbf r_x\times\mathbf r_y=(-f_x,\,-f_y,\,1),\tag{12.2}
$$

que nunca se anula (su tercera componente es 1) y apunta hacia arriba. Para la sierra de los Dos Cerros, $h(x,y)=4-(x^2-1)^2-y^2$, en el punto $(1/2,1/2)$ el gradiente es $\nabla h=(3/2,-1)$, y la normal a la gráfica (con las tres coordenadas en la misma unidad, como la dibuja un graficador) es $(-3/2,\,1,\,1)$: se inclina hacia el oeste, cuesta abajo, porque el terreno sube hacia el Cerro Este.

Una superficie también puede venir **implícita** (*implicit surface*), como conjunto de nivel $G(x,y,z)=c$. Allí la normal no hay que calcularla: por el [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html), $\nabla G$ es perpendicular a las superficies de nivel. Para la esfera, $G=x^2+y^2+z^2$ y $\nabla G=2(x,y,z)$, paralelo a [(12.1)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-esfera). Para integrar sirve la paramétrica, que dice cómo recorrerla.

**Ejemplo 12.4** (el cono y su vértice). El cono $z=\sqrt{x^2+y^2}$ se parametriza con polares: $\mathbf r(r,\theta)=(r\cos\theta,r\sin\theta,r)$. Su normal es $\mathbf r_r\times\mathbf r_\theta=(-r\cos\theta,-r\sin\theta,r)$, que se anula en $r=0$. Aquí el defecto es de la superficie: el vértice es un pico sin plano tangente.

En los gráficos por computadora, cada vértice de una malla guarda su normal, y el sombreado calcula el brillo con el producto escalar entre la normal y la dirección de la luz ([Computación gráfica, capítulo 6](https://aaramirez.github.io/computacion-grafica/06-sombreado.html)). GeoGebra 3D dibuja superficies paramétricas con `Surface` y Matplotlib con `plot_surface`.

## Área de una superficie e integrales de superficie

Para medir la sábana estirada, se mide cada cuadrito estirado. Un rectángulo $[u,u+\Delta u]\times[v,v+\Delta v]$ del dominio va a un parche curvo de la superficie; por la diferenciabilidad, de cerca, el parche es casi el paralelogramo de lados $\mathbf r_u\,\Delta u$ y $\mathbf r_v\,\Delta v$, cuya área es

$$
\bigl|\mathbf r_u\Delta u\times\mathbf r_v\Delta v\bigr|=|\mathbf r_u\times\mathbf r_v|\,\Delta u\,\Delta v .
$$

Sumar y refinar da una integral doble en el dominio, como en el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html).

**Definición 12.5** (área e integral de superficie). Sea $S=\mathbf r(D)$ una superficie paramétrica regular (salvo, quizá, en un conjunto de área cero, como los polos o un borde) e inyectiva en el interior de $D$. Su **área** (*surface area*) es

$$
A(S)=\iint_D|\mathbf r_u\times\mathbf r_v|\,du\,dv .\tag{12.3}
$$

Si $f$ es continua sobre $S$, su **integral de superficie** (*surface integral*) es

$$
\iint_S f\,dS=\iint_D f\bigl(\mathbf r(u,v)\bigr)\,|\mathbf r_u\times\mathbf r_v|\,du\,dv .
$$

El símbolo $dS=|\mathbf r_u\times\mathbf r_v|\,du\,dv$ es el **elemento de área** (*area element*).

El factor $|\mathbf r_u\times\mathbf r_v|$ hace aquí el papel que el determinante jacobiano hacía en el [capítulo 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html): mide cuánto estira la parametrización el área. Y como allá, el resultado no depende de la parametrización elegida.

**Proposición 12.6** (independencia de la parametrización). Si $\Phi:D'\to D$, $(s,t)\mapsto(u,v)$, es un cambio de variables $C^1$, biyectivo y con jacobiano que no se anula, y $\tilde{\mathbf r}=\mathbf r\circ\Phi$, entonces

$$
\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t=\frac{\partial(u,v)}{\partial(s,t)}\;\mathbf r_u\times\mathbf r_v ,
$$

y las dos parametrizaciones dan la misma área y la misma integral de superficie.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-reparam).** Por la regla de la cadena, $\tilde{\mathbf r}_s=u_s\mathbf r_u+v_s\mathbf r_v$ y $\tilde{\mathbf r}_t=u_t\mathbf r_u+v_t\mathbf r_v$. El producto vectorial es bilineal, $\mathbf r_u\times\mathbf r_u=\mathbf r_v\times\mathbf r_v=\mathbf 0$ y $\mathbf r_v\times\mathbf r_u=-\mathbf r_u\times\mathbf r_v$, así que

$$
\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t=(u_sv_t-v_su_t)\,\mathbf r_u\times\mathbf r_v .
$$

El paréntesis es el determinante jacobiano de $\Phi$. Tomando normas, $|\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t|=\bigl|\tfrac{\partial(u,v)}{\partial(s,t)}\bigr|\,|\mathbf r_u\times\mathbf r_v|$, y el teorema de cambio de variables del [capítulo 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html) convierte $\iint_{D'}f(\tilde{\mathbf r})\,|\tilde{\mathbf r}_s\times\tilde{\mathbf r}_t|\,ds\,dt$ en $\iint_Df(\mathbf r)\,|\mathbf r_u\times\mathbf r_v|\,du\,dv$. $\blacksquare$

∎

**Ejemplo 12.7** (el área de la esfera). Por [(12.1)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-esfera), $|\mathbf r_\varphi\times\mathbf r_\theta|=\sin\varphi$ (porque $|\mathbf r|=1$). Entonces

$$
A=\int_0^{2\pi}\!\!\int_0^\pi\sin\varphi\,d\varphi\,d\theta=2\pi\cdot2=4\pi .
$$

Arquímedes lo sabía: es el área lateral del cilindro que la envuelve, $2\pi\cdot2$. El factor $\sin\varphi$ encoge los cuadritos cerca de los polos.

*Diagrama: **El área como suma de parches.** A la izquierda, un cuadrito $\Delta u\times\Delta v$ del dominio y su imagen: el parche curvo y el paralelogramo tangente de lados $\mathbf r_u\Delta u$ y $\mathbf r_v\Delta v$, de área $|\mathbf r_u\times\mathbf r_v|\Delta u\Delta v$. A la derecha, la esfera en franjas de igual $\Delta\varphi$: la franja del ecuador es la más ancha ($\sin\varphi=1$) y las de los polos casi no tienen área ($\sin\varphi\approx0$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-2))

> **Laboratorio interactivo: Aproxima una esfera con parches y mira la suma de áreas |r_u × r_v| Δu Δv acercarse a 4π**
>
> Elige cuántas divisiones tienen $\varphi$ y $\theta$. La esfera se cubre con paralelogramos tangentes, cada uno con el área $|\mathbf r_\varphi\times\mathbf r_\theta|\,\Delta\varphi\,\Delta\theta=\sin\varphi\,\Delta\varphi\,\Delta\theta$ en el centro de su cuadrito; el color dice qué tan grande es. En la lista, cambia a la vista del poliedro inscrito, que une los vértices de la cuadrícula con caras planas. La lectura da las dos sumas y su error frente a $4\pi\approx12{,}566$. Gira la vista arrastrando o con el deslizador.
>
> Con pocas divisiones los parches se ven como tejas sueltas; al refinar, se pegan a la esfera y su suma se acerca a 4π.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-5

Para una gráfica, [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica) da $|\mathbf N|=\sqrt{1+f_x^2+f_y^2}$, y la fórmula del área queda

$$
A=\iint_D\sqrt{1+f_x^2+f_y^2}\;dA .
$$

Donde la superficie es empinada, la misma sombra esconde más área.

**Ejemplo 12.8** (el área de un paraboloide). Para $z=x^2+y^2$ sobre el disco $x^2+y^2\le1$: $f_x=2x$, $f_y=2y$ y $\sqrt{1+4(x^2+y^2)}$. En polares,

$$
A=\int_0^{2\pi}\!\!\int_0^1\sqrt{1+4r^2}\;r\,dr\,d\theta=2\pi\cdot\frac{(1+4r^2)^{3/2}}{12}\Big|_0^1=\frac{\pi}{6}\bigl(5\sqrt5-1\bigr)\approx5{,}330,
$$

algo más que el doble del disco que hace de sombra ($\pi\approx3{,}142$).

**Ejemplo 12.9** (el centro de una cáscara semiesférica). La semiesfera superior es $0\le\varphi\le\pi/2$, con área $2\pi$. Por la simetría, su centro de masa (con densidad constante) está en el eje $z$, a la altura

$$
\bar z=\frac{1}{2\pi}\iint_S z\,dS=\frac1{2\pi}\int_0^{2\pi}\!\!\int_0^{\pi/2}\cos\varphi\,\sin\varphi\,d\varphi\,d\theta=\frac{1}{2\pi}\cdot2\pi\cdot\frac12=\frac12 .
$$

Justo a la mitad (el [Ejercicio 12.8](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-ejr-9) explica por qué); en la semiesfera **maciza** está más abajo, en $3/8$.

## El flujo de un campo a través de una superficie orientada

> **Imagínalo así.** Tiende una red en un río: de frente a la corriente pasa todo lo posible; de canto, nada. Y hay que decidir qué lado cuenta como «hacia adelante»: el agua que cruza al revés se resta.

Para decir «hacia adelante» hace falta elegir un lado de la superficie, y no todas lo permiten.

**Definición 12.10** (superficie orientable). Una superficie $S$ es **orientable** (*orientable*) si existe un campo $\mathbf n$ de vectores normales **unitarios**, definido en todo $S$ (salvo quizá en su borde) y continuo. Cada elección de ese campo es una **orientación** (*orientation*); una superficie conexa orientable tiene exactamente dos. Si $\mathbf r$ es regular y $\mathbf n=\mathbf N/|\mathbf N|$, se dice que la parametrización **respeta** la orientación.

Una superficie cerrada, como la esfera, se orienta casi siempre con la **normal exterior** (*outward normal*). Una gráfica se orienta con la normal hacia arriba de [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica), o con la contraria.

**Ejemplo 12.11** (la banda de Möbius no se deja orientar). Toma una tira de papel, dale media vuelta y pega los extremos. La **banda de Möbius** (*Möbius strip*), descrita por August Möbius y por Johann Listing en 1858, se parametriza así:

$$
\mathbf r(u,v)=\Bigl(\bigl(1+v\cos\tfrac u2\bigr)\cos u,\ \bigl(1+v\cos\tfrac u2\bigr)\sin u,\ v\sin\tfrac u2\Bigr),
$$

con $0\le u\le2\pi$ y $-\tfrac12\le v\le\tfrac12$. Sobre la circunferencia central ($v=0$) la normal es $\mathbf N(u,0)=\bigl(\sin\tfrac u2\cos u,\ \sin\tfrac u2\sin u,\ -\cos\tfrac u2\bigr)$. En $u=0$ vale $(0,0,-1)$; en $u=2\pi$, que es el mismo punto de la banda, vale $(0,0,1)$. Si una normal continua existiera, al dar la vuelta tendría que volver igual: la banda tiene un solo lado.

*Diagrama: **Dos lados o uno.** A la izquierda, la esfera con sus normales exteriores: se puede pintar un lado de rojo y el otro de azul sin cruzar el borde. A la derecha, la banda de Möbius con una normal que se transporta a lo largo de la circunferencia central (flechas numeradas de 1 a 7): después de una vuelta completa, la flecha 7 llega al punto de partida apuntando al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-3))

> **Laboratorio interactivo: Arrastra la parametrización y mira el vector normal r_u × r_v; luego recorre la banda de Möbius y mira que no se deja orientar**
>
> Elige la superficie (esfera, cilindro, toro o banda de Möbius) y mueve $u$ y $v$ con los deslizadores: en el punto $\mathbf r(u,v)$ aparecen $\mathbf r_u$ (naranja), $\mathbf r_v$ (verde) y la normal $\mathbf r_u\times\mathbf r_v$ (azul), y la lectura da sus coordenadas y su longitud. En la banda, el botón «Recorrer la banda» lleva la normal una vuelta completa a lo largo de la circunferencia central y deja el rastro. Gira la vista arrastrando o con el deslizador.
>
> Mueve u y v y mira la normal cambiar de dirección pero quedarse siempre del mismo lado de la esfera, el cilindro o el toro. En la banda de Möbius, pulsa «Recorrer la banda».
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-3

Con una orientación elegida, el flujo suma la componente normal del campo.

**Definición 12.12** (flujo a través de una superficie). Sea $S$ orientada por $\mathbf n$ y $\mathbf F$ un campo continuo sobre $S$. El **flujo** (*flux*) de $\mathbf F$ a través de $S$ es

$$
\iint_S\mathbf F\cdot d\mathbf S=\iint_S\mathbf F\cdot\mathbf n\,dS=\iint_D\mathbf F\bigl(\mathbf r(u,v)\bigr)\cdot(\mathbf r_u\times\mathbf r_v)\,du\,dv ,\tag{12.4}
$$

la última igualdad si la parametrización respeta la orientación (si la invierte, cambia el signo).

Si $\mathbf F$ es la velocidad de un fluido, en un tiempo $\Delta t$ el agua que cruza un parche $\Delta S$ llena un prisma inclinado de arista $\mathbf F\Delta t$ y altura $(\mathbf F\cdot\mathbf n)\Delta t$: su volumen es $(\mathbf F\cdot\mathbf n)\,\Delta S\,\Delta t$. El flujo es el volumen que cruza por unidad de tiempo.

*Diagrama: **El flujo por un parche.** Un parche de área $\Delta S$ con su normal $\mathbf n$ y el campo $\mathbf F$ que lo cruza formando un ángulo $\alpha$ con $\mathbf n$. En un tiempo $\Delta t$ pasa el prisma inclinado de arista $\mathbf F\Delta t$; su altura es $|\mathbf F|\cos\alpha\,\Delta t$ y su volumen, $(\mathbf F\cdot\mathbf n)\Delta S\,\Delta t$. Abajo, tres posiciones: de frente ($\cos\alpha=1$), inclinado y de canto ($\cos\alpha=0$, no pasa nada).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-4))

> **Laboratorio interactivo: Gira un plano dentro de un campo uniforme y mira el flujo variar como el coseno del ángulo**
>
> Un campo uniforme $\mathbf F$ (flechas) atraviesa una placa cuadrada de área $A$. Gira la placa con los ángulos de inclinación y de giro, y cambia la intensidad del campo y el lado de la placa. La placa se pinta según cuánto pasa; la lectura da el ángulo $\alpha$ entre la normal y el campo, $\cos\alpha$ y el flujo $|\mathbf F|\,A\cos\alpha$, que se vuelve negativo cuando el campo entra por el lado de atrás. Abajo, la curva del flujo contra $\alpha$ con tu punto. Gira la vista arrastrando o con el deslizador.
>
> Cambia β: la placa gira alrededor del campo y el flujo no cambia, porque solo importa el ángulo α entre la normal y el campo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-4

**Ejemplo 12.13** (el campo radial a través de la esfera). Sea $\mathbf F=(x,y,z)$ y la esfera unidad con normal exterior. En la esfera, $\mathbf F(\mathbf r)=\mathbf r$ y, por [(12.1)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-esfera), $\mathbf F\cdot(\mathbf r_\varphi\times\mathbf r_\theta)=\sin\varphi\,|\mathbf r|^2=\sin\varphi$. Entonces

$$
\iint_S\mathbf F\cdot d\mathbf S=\int_0^{2\pi}\!\!\int_0^\pi\sin\varphi\,d\varphi\,d\theta=4\pi .
$$

Sin cuentas: en la esfera $\mathbf F=\mathbf n$, así que $\mathbf F\cdot\mathbf n=1$ y el flujo es el área.

**Ejemplo 12.14** (la lluvia sobre la sierra). Llueve parejo sobre la sierra de los Dos Cerros: el agua cae con velocidad $\mathbf F=(0,0,-c)$. ¿Cuánta agua atraviesa la ladera, la gráfica de $h$ sobre el cuadrado $[-1,1]\times[-1,1]$, con la normal hacia arriba? Por [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica), $\mathbf F\cdot\mathbf N=(0,0,-c)\cdot(-h_x,-h_y,1)=-c$, y

$$
\iint_S\mathbf F\cdot d\mathbf S=\iint_{[-1,1]^2}(-c)\,dA=-4c .
$$

El relieve no importa: la lluvia que cruza la ladera es la que cae sobre su sombra de 4 km², con signo negativo porque entra por arriba. La ladera empinada tiene más área pero recibe la lluvia más de canto, y las dos cosas se compensan.

## El teorema de Stokes: circulación por el borde y rotacional en la superficie

El teorema de Green del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) dice que en una región plana $D$

$$
\oint_{\partial D}\mathbf F\cdot d\mathbf r=\iint_D(Q_x-P_y)\,dA .
$$

El rotacional escalar $Q_x-P_y$ es la tercera componente de $\operatorname{rot}\mathbf F$, es decir $(\operatorname{rot}\mathbf F)\cdot\mathbf k$, y $\mathbf k$ es la normal de una región del plano $xy$. El teorema de Stokes dice que lo mismo vale si la región se levanta y se curva en el espacio, con tal de usar su propia normal.

Primero hay que acordar el sentido del borde.

**Definición 12.15** (orientación inducida en el borde). Sea $S$ una superficie orientada por $\mathbf n$ cuyo borde $\partial S$ está formado por curvas cerradas simples. El borde tiene la **orientación inducida** (*induced orientation*) si, al recorrerlo de pie sobre la superficie, con la cabeza en la dirección de $\mathbf n$, la superficie queda a la **izquierda**. Es la **regla de la mano derecha** (*right-hand rule*): con el pulgar en la dirección de $\mathbf n$, los otros dedos se cierran en el sentido del borde.

**Teorema 12.16** (teorema de Stokes). Sea $S$ una superficie orientada, suave a trozos, cuyo borde $\partial S$ está formado por finitas curvas cerradas simples $C^1$ a trozos con la orientación inducida, y sea $\mathbf F$ un campo $C^1$ en un abierto que contiene a $S$. Entonces

$$
\oint_{\partial S}\mathbf F\cdot d\mathbf r=\iint_S(\operatorname{rot}\mathbf F)\cdot d\mathbf S .\tag{12.5}
$$

La idea de la demostración: si la superficie es una gráfica, su borde es el borde de su sombra levantado; la integral de línea arriba se baja a una integral de línea abajo, y ahí trabaja Green.

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-stokes).** Se demuestra cuando $S$ es la gráfica de una $f$ de clase $C^2$ sobre una región $D$ del plano donde vale Green, con la normal hacia arriba [(12.2)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-normal-grafica). Sea $\mathbf F=(P,Q,R)$.

*El lado izquierdo.* Si $(x(t),y(t))$, $a\le t\le b$, recorre $\partial D$ en sentido positivo, entonces $\mathbf r(t)=\bigl(x(t),y(t),f(x(t),y(t))\bigr)$ recorre $\partial S$ con la orientación inducida. Por la regla de la cadena, $dz=f_x\,dx+f_y\,dy$ a lo largo de la curva, así que

$$
\oint_{\partial S}P\,dx+Q\,dy+R\,dz=\oint_{\partial D}\bigl(P+Rf_x\bigr)\,dx+\bigl(Q+Rf_y\bigr)\,dy ,
$$

con $P$, $Q$ y $R$ evaluadas en $(x,y,f(x,y))$. Llama $\tilde P=P+Rf_x$ y $\tilde Q=Q+Rf_y$: son funciones de $(x,y)$ de clase $C^1$.

*Green.* El lado derecho es $\iint_D(\tilde Q_x-\tilde P_y)\,dA$. Con la regla de la cadena (cada función de $(x,y,f(x,y))$ se deriva en $x$ como $\partial_x+f_x\,\partial_z$):

$$
\tilde Q_x=Q_x+Q_zf_x+\bigl(R_x+R_zf_x\bigr)f_y+Rf_{yx},\qquad
\tilde P_y=P_y+P_zf_y+\bigl(R_y+R_zf_y\bigr)f_x+Rf_{xy}.
$$

Al restar, los términos $R_zf_xf_y$ se cancelan, y $Rf_{yx}$ con $Rf_{xy}$ también, por el teorema de Schwarz ($f$ es $C^2$). Queda

$$
\tilde Q_x-\tilde P_y=(R_y-Q_z)(-f_x)+(P_z-R_x)(-f_y)+(Q_x-P_y)\cdot1=(\operatorname{rot}\mathbf F)\cdot(-f_x,-f_y,1).
$$

*El lado derecho.* Por [(12.4)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-flujo) con $\mathbf N=(-f_x,-f_y,1)$, eso es exactamente el integrando de $\iint_S(\operatorname{rot}\mathbf F)\cdot d\mathbf S$. Las dos integrales coinciden. $\blacksquare$

∎

*Diagrama: **La demostración de Stokes para una gráfica, en cuatro pasos.** Arriba, la superficie $z=f(x,y)$ con su borde $\partial S$; abajo, su sombra $D$ con el borde $\partial D$. Las flechas verticales punteadas bajan cada punto del borde. La cadena: ① la circulación por $\partial S$, ② se baja a una integral de línea en $\partial D$ con $\tilde P$ y $\tilde Q$, ③ Green la vuelve una integral doble en $D$, ④ que es el flujo de $\operatorname{rot}\mathbf F$ con $\mathbf N=(-f_x,-f_y,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-6))

**La idea general.** Una superficie cualquiera se corta en pedazos que son gráficas. Al sumar Stokes en cada pedazo, cada costura interior se recorre dos veces en sentidos opuestos y se cancela; solo sobrevive el borde, como en las celdas de Green.

*Diagrama: **Remolinos que se cancelan.** Una cúpula cuadriculada con su normal hacia afuera y una pequeña circulación en cada celda, todas en el mismo sentido por la regla de la mano derecha. En cada costura entre dos celdas las flechas van en sentidos contrarios y se anulan; solo quedan las del borde, que recorren la circunferencia de abajo en sentido antihorario visto desde arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-5))

El teorema tiene una consecuencia sorprendente: el lado derecho solo depende del borde.

**Corolario 12.17** (mismo borde, mismo flujo del rotacional). Si $S_1$ y $S_2$ son dos superficies orientadas con el mismo borde, recorrido en el mismo sentido, entonces $\iint_{S_1}\operatorname{rot}\mathbf F\cdot d\mathbf S=\iint_{S_2}\operatorname{rot}\mathbf F\cdot d\mathbf S$. Y si $S$ es una superficie cerrada (sin borde), $\iint_S\operatorname{rot}\mathbf F\cdot d\mathbf S=0$.

**Demostración · [Corolario 12.17](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-misma-frontera).** Por el [Teorema 12.16](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-stokes), las dos integrales valen la misma circulación $\oint_C\mathbf F\cdot d\mathbf r$. Una superficie cerrada se corta con una curva en dos pedazos $S_1$ y $S_2$ con ese borde común; con la normal exterior, los bordes inducidos de los dos pedazos recorren la curva en sentidos opuestos, y las dos circulaciones se cancelan. $\blacksquare$

∎

**Ejemplo 12.18** (el viento de la sierra, con altura). Sea $\mathbf F=(x-y+z,\ x+y,\ xy)$: en el plano $z=0$ sus dos primeras componentes son el viento $\mathbf W=(x-y,x+y)$ del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html). Su rotacional es

$$
\operatorname{rot}\mathbf F=\bigl(R_y-Q_z,\ P_z-R_x,\ Q_x-P_y\bigr)=(x,\ 1-y,\ 2).
$$

En la circunferencia unidad del plano $z=0$, $\mathbf r(t)=(\cos t,\sin t,0)$, se tiene $\mathbf F\cdot\mathbf r'=1$, y la circulación es $2\pi$, la misma del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html). Por Stokes, el flujo de $\operatorname{rot}\mathbf F$ vale $2\pi$ a través de **cualquier** superficie con ese borde y la normal hacia arriba: el disco plano ($\iint 2\,dA=2\pi$), la semiesfera superior o una cúpula $z=c(1-x^2-y^2)$ de cualquier altura $c$. SymPy confirma las tres integrales directas.

> **Laboratorio interactivo: Infla una superficie con el mismo borde y mira que el flujo del rotacional no cambia**
>
> La cúpula $z=c\,(1-x^2-y^2)$ sobre el disco unidad tiene siempre el mismo borde, la circunferencia del suelo. Infla o desinfla la cúpula con el deslizador $c$ (con $c<0$ cuelga hacia abajo) o cambia a la semiesfera. Sobre la superficie se dibujan las flechas de $\operatorname{rot}\mathbf F=(x,1-y,2)$, y cada celda se pinta según su aporte $\operatorname{rot}\mathbf F\cdot\mathbf N\,\Delta u\,\Delta v$. La lectura da el área de la superficie, que cambia, y el flujo del rotacional calculado con la suma de celdas, que se queda en $2\pi\approx6{,}283$, igual a la circulación por el borde. Gira la vista arrastrando o con el deslizador.
>
> Mueve c: la superficie se infla, se aplana o cuelga hacia abajo, pero su borde no cambia. Las celdas cambian de color y de tamaño; mira la suma en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-1

Stokes también le da al rotacional su sentido físico. Si se aplica a un disco chico $S_\varepsilon$ de radio $\varepsilon$ centrado en $\mathbf a$ y perpendicular a un vector unitario $\mathbf n$, el flujo es aproximadamente $(\operatorname{rot}\mathbf F)(\mathbf a)\cdot\mathbf n\;\pi\varepsilon^2$, de modo que

$$
(\operatorname{rot}\mathbf F)(\mathbf a)\cdot\mathbf n=\lim_{\varepsilon\to0}\frac{1}{\pi\varepsilon^2}\oint_{\partial S_\varepsilon}\mathbf F\cdot d\mathbf r .
$$

Una ruedita de paletas con el eje en $\mathbf n$ gira más rápido cuando el eje apunta como $\operatorname{rot}\mathbf F$.

## El teorema de Gauss o de la divergencia

El teorema de la divergencia conecta un sólido con la superficie cerrada que lo envuelve.

> **Imagínalo así.** En una sala cerrada aparece gente por una puerta secreta del piso. Para saber cuánta por minuto no hace falta encontrarla: basta contar en las puertas cuántos salen menos cuántos entran.

**Teorema 12.19** (teorema de la divergencia de Gauss). Sea $E\subset\mathbb R^3$ una región sólida acotada cuya frontera $\partial E$ es una superficie cerrada suave a trozos, orientada con la normal exterior $\mathbf n$, y sea $\mathbf F$ un campo $C^1$ en un abierto que contiene a $E$. Entonces

$$
\iint_{\partial E}\mathbf F\cdot\mathbf n\,dS=\iiint_E\operatorname{div}\mathbf F\,dV .\tag{12.6}
$$

La idea de la demostración: se separa $\mathbf F$ en sus tres componentes y, para cada una, se integra la derivada en la dirección de esa componente con el teorema fundamental; quedan los valores en las tapas.

**Demostración · [Teorema 12.19](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-gauss).** Se demuestra cuando $E$ es **simple** en las tres direcciones: por ejemplo, simple en $z$ significa $E=\{(x,y,z):(x,y)\in D,\ g_1(x,y)\le z\le g_2(x,y)\}$ con $g_1\le g_2$ continuas, y del mismo modo en $x$ y en $y$. Las cajas, las bolas y los elipsoides lo son.

Con $\mathbf F=(P,Q,R)$, los dos lados de [(12.6)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-gauss) son sumas de tres términos, uno por componente. Basta probar

$$
\iint_{\partial E}R\,n_z\,dS=\iiint_E R_z\,dV ,
$$

porque los términos de $P$ y $Q$ son iguales usando que $E$ es simple en $x$ y en $y$.

*El sólido.* Por Fubini ([capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)) y el teorema fundamental en la variable $z$,

$$
\iiint_ER_z\,dV=\iint_D\Bigl(\int_{g_1}^{g_2}R_z\,dz\Bigr)dA=\iint_D\Bigl(R\bigl(x,y,g_2(x,y)\bigr)-R\bigl(x,y,g_1(x,y)\bigr)\Bigr)dA .
$$

*La frontera.* $\partial E$ tiene tres partes: la tapa de arriba $z=g_2$, la de abajo $z=g_1$ y, quizá, una pared vertical sobre $\partial D$. En la pared la normal es horizontal, $n_z=0$, y no aporta. En la tapa de arriba la normal exterior apunta hacia arriba, $\mathbf N=(-g_{2,x},-g_{2,y},1)$, y por [(12.4)](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#eq:cv12-flujo) el aporte de $(0,0,R)$ es $\iint_DR(x,y,g_2)\,dA$. En la de abajo la normal exterior apunta hacia abajo, $-(-g_{1,x},-g_{1,y},1)$, y el aporte es $-\iint_DR(x,y,g_1)\,dA$. La suma es la misma expresión de arriba. $\blacksquare$

∎

*Diagrama: **La demostración de Gauss para un sólido simple en z, vista de costado.** El sólido entre la tapa de abajo $z=g_1$ y la de arriba $z=g_2$, sobre la sombra $D$. En la tapa de arriba la normal exterior sube, en la de abajo baja y en la pared es horizontal, así que $R\,n_z$ no aporta en la pared. Una columna vertical muestra el teorema fundamental: $\int_{g_1}^{g_2}R_z\,dz=R(\text{arriba})-R(\text{abajo})$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-7))

**La idea general.** Un sólido cualquiera se corta en piezas simples. En una cara compartida las normales exteriores son opuestas: lo que sale de una pieza entra en la vecina y se cancela; queda la frontera exterior. Si el sólido tiene un hueco, como la región entre dos esferas, su frontera tiene dos piezas, y en la interior la normal exterior apunta **hacia el hueco**.

**Ejemplo 12.20** (otra vez el campo radial). Para $\mathbf F=(x,y,z)$, $\operatorname{div}\mathbf F=1+1+1=3$, y en la bola unidad $B$

$$
\iiint_B3\,dV=3\cdot\frac43\pi=4\pi ,
$$

el mismo flujo del [Ejemplo 12.13](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-ej-flujo-esfera). La práctica de abajo hace las dos cuentas con SymPy.

**Ejemplo 12.21** (un cubo, cara por cara). Sea $\mathbf F=(x^2,y^2,z^2)$ y el cubo $[0,1]^3$. Con Gauss: $\operatorname{div}\mathbf F=2x+2y+2z$ y

$$
\iiint_{[0,1]^3}(2x+2y+2z)\,dV=3\cdot2\cdot\frac12=3 .
$$

Cara por cara: en la cara $x=1$ la normal es $(1,0,0)$ y $\mathbf F\cdot\mathbf n=1$, que da $1$; en la cara $x=0$ la normal es $(-1,0,0)$ y $\mathbf F\cdot\mathbf n=-x^2=0$. Lo mismo en $y$ y en $z$: el total es $1+1+1=3$.

Como Stokes hizo con el rotacional, Gauss le da a la divergencia su sentido físico. Para una bola chica $B_\varepsilon$ alrededor de $\mathbf a$,

$$
\operatorname{div}\mathbf F(\mathbf a)=\lim_{\varepsilon\to0}\frac{1}{\operatorname{vol}(B_\varepsilon)}\iint_{\partial B_\varepsilon}\mathbf F\cdot\mathbf n\,dS :
$$

la divergencia es el flujo que sale por unidad de volumen, medida sin derivar ([capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html)).

### Práctica (en la terminal): El teorema de la divergencia con SymPy

Vas a calcular el flujo de $\mathbf F=(x,y,z)$ por la esfera unidad como integral de superficie y como integral de la divergencia, y con una suma de parches en NumPy. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `gauss.py` dentro de `varias-variables`.

```
"""Verifica el teorema de la divergencia para F = (x, y, z) en la esfera unidad.

Uso: python gauss.py
"""
import numpy as np
import sympy as sp

x, y, z = sp.symbols("x y z", real=True)
fi, te, rho = sp.symbols("phi theta rho", nonnegative=True)
F = sp.Matrix([x, y, z])

# 1) El flujo por la esfera: r(phi, theta) y la normal r_phi x r_theta
r = sp.Matrix([sp.sin(fi) * sp.cos(te), sp.sin(fi) * sp.sin(te), sp.cos(fi)])
N = r.diff(fi).cross(r.diff(te))
print("normal r_phi x r_theta =", list(sp.simplify(N)))
integrando = sp.simplify(F.subs({x: r[0], y: r[1], z: r[2]}).dot(N))
print("F(r) . N =", integrando)
flujo = sp.integrate(integrando, (te, 0, 2 * sp.pi), (fi, 0, sp.pi))
print("flujo por la esfera =", flujo)

# 2) La divergencia integrada en la bola, en coordenadas esféricas
div = sum(sp.diff(F[i], v) for i, v in enumerate((x, y, z)))
print("div F =", div)
volumen = sp.integrate(div * rho**2 * sp.sin(fi), (rho, 0, 1), (te, 0, 2 * sp.pi), (fi, 0, sp.pi))
print("integral de div F en la bola =", volumen)
print("iguales:", sp.simplify(flujo - volumen) == 0)

# 3) La misma cuenta con NumPy: suma de parches con n x 2n celdas
for n in (10, 100, 1000):
    h = np.pi / n
    f = (np.arange(n) + 0.5) * h
    suma = 2 * n * np.sum(np.sin(f)) * h * h
    print(f"n = {n:>4}: suma de parches = {suma:.8f}   error = {suma - 4 * np.pi:.1e}")
```

2. Córrelo:

```
# Windows
python gauss.py

# macOS y Linux
python3 gauss.py
```

En esta máquina, la salida fue:

```
normal r_phi x r_theta = [sin(phi)**2*cos(theta), sin(phi)**2*sin(theta), sin(2*phi)/2]
F(r) . N = sin(phi)
flujo por la esfera = 4*pi
div F = 3
integral de div F en la bola = 4*pi
iguales: True
n =   10: suma de parches = 12.61819689   error = 5.2e-02
n =  100: suma de parches = 12.56688740   error = 5.2e-04
n = 1000: suma de parches = 12.56637578   error = 5.2e-06
```

**Qué observar:** las dos integrales dan $4\pi$. Para el flujo hubo que parametrizar, derivar, hacer un producto vectorial y simplificar ($\sin2\varphi/2$ es $\sin\varphi\cos\varphi$); para la divergencia bastó integrar la constante 3 en la bola. La suma de parches divide su error por 100 cada vez que $n$ se multiplica por 10: es la regla del punto medio, con error del orden de $1/n^2$.

## Interpretación física: carga, fluidos y la ley de Gauss

**La carga puntual.** Una carga $q$ en el origen produce el campo eléctrico

$$
\mathbf E=\frac{q}{4\pi\varepsilon_0}\,\frac{\mathbf x}{\|\mathbf x\|^3},
$$

donde $\varepsilon_0$ es la **permitividad del vacío** (*vacuum permittivity*), una constante de la naturaleza. Fuera del origen, $\operatorname{div}\mathbf E=0$ (una cuenta directa, ejercicio). En la esfera de radio $R$ centrada en la carga, $\mathbf E$ apunta como $\mathbf n$ y mide $q/(4\pi\varepsilon_0R^2)$; multiplicado por el área $4\pi R^2$, el flujo es $q/\varepsilon_0$, **sin importar el radio**.

¿Y si la superficie $S$ no es una esfera? Gauss no se aplica directo, porque $\mathbf E$ explota en el origen, pero sí en la región entre $S$ y una esferita $S_\varepsilon$ alrededor de la carga: ahí $\operatorname{div}\mathbf E=0$ y el flujo total es cero. Como en $S_\varepsilon$ la normal exterior de esa región apunta hacia la carga, el flujo por $S$ es igual al de $S_\varepsilon$ hacia afuera, $q/\varepsilon_0$. Si $S$ no rodea la carga, $\mathbf E$ es $C^1$ en todo el sólido y el flujo es $0$. Es el mismo argumento de las regiones con agujeros del [capítulo 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html).

*Diagrama: **La ley de Gauss en tres casos.** A la izquierda, una superficie irregular que rodea la carga: el flujo es $q/\varepsilon_0$. En el centro, la demostración: la región entre esa superficie y una esferita alrededor de la carga, con la normal de la esferita apuntando hacia la carga; ahí la divergencia es cero. A la derecha, una superficie que deja la carga afuera: lo que entra por un lado sale por el otro y el flujo es 0.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-8))

Por superposición, para varias cargas el flujo por $S$ es la carga encerrada sobre $\varepsilon_0$: la **ley de Gauss** (*Gauss's law*), $\iint_S\mathbf E\cdot d\mathbf S=Q_{\text{int}}/\varepsilon_0$. Con una distribución continua de carga de densidad $\rho$, el teorema de la divergencia convierte la ley integral en la ley local $\operatorname{div}\mathbf E=\rho/\varepsilon_0$, porque las dos integrales coinciden en toda bola, por chica que sea.

> **Laboratorio interactivo: Mueve una esfera dentro de un campo con una fuente y mira que el flujo solo cambia cuando la fuente entra o sale**
>
> Hay una fuente puntual en el origen, $\mathbf F=\mathbf x/\|\mathbf x\|^3$, y, si la activas, un sumidero de la misma intensidad en $(1{,}5;\,0;\,0)$. Mueve el centro de la esfera con los deslizadores $x_0$, $y_0$, $z_0$ y cambia su radio. Las flechas del campo se dibujan en la esfera, en azul las que salen y en naranja las que entran. La lectura da el flujo calculado con una suma de 25.000 parches, comparado con $4\pi$ por cada fuente encerrada, y dice qué fuentes quedan adentro. Gira la vista arrastrando o con el deslizador.
>
> Mueve la esfera de modo que la fuente quede adentro, afuera y casi en el borde. El flujo salta de 4π a 0 solo cuando la fuente cruza la superficie.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-lab-2

**Las ecuaciones de Maxwell.** Las cuatro leyes del electromagnetismo se escriben de dos maneras, y Gauss y Stokes son el diccionario entre ellas:

| Ley | Forma integral | Forma local | Teorema que las une |
|---|---|---|---|
| Gauss (eléctrica) | $\iint_S\mathbf E\cdot d\mathbf S=Q_{\text{int}}/\varepsilon_0$ | $\operatorname{div}\mathbf E=\rho/\varepsilon_0$ | divergencia |
| Gauss (magnética) | $\iint_S\mathbf B\cdot d\mathbf S=0$ | $\operatorname{div}\mathbf B=0$ | divergencia |
| Faraday | $\oint_C\mathbf E\cdot d\mathbf r=-\frac{d}{dt}\iint_S\mathbf B\cdot d\mathbf S$ | $\operatorname{rot}\mathbf E=-\partial\mathbf B/\partial t$ | Stokes |
| Ampère-Maxwell | $\oint_C\mathbf B\cdot d\mathbf r=\mu_0I+\mu_0\varepsilon_0\frac{d}{dt}\iint_S\mathbf E\cdot d\mathbf S$ | $\operatorname{rot}\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\,\partial\mathbf E/\partial t$ | Stokes |

La forma integral es la que se mide; la local, la que se resuelve en una computadora. El diseño de capacitores y antenas parte de la ley de Gauss.

**Los fluidos.** Si $\rho$ es la densidad de un fluido y $\mathbf v$ su velocidad, la masa dentro de una región fija $E$ solo cambia por lo que cruza su frontera:

$$
\frac{d}{dt}\iiint_E\rho\,dV=-\iint_{\partial E}\rho\,\mathbf v\cdot d\mathbf S=-\iiint_E\operatorname{div}(\rho\mathbf v)\,dV .
$$

Como vale para toda región, $\partial\rho/\partial t+\operatorname{div}(\rho\mathbf v)=0$: la **ecuación de continuidad** (*continuity equation*). Si el fluido es incompresible, $\operatorname{div}\mathbf v=0$. En la atmósfera, donde el viento de superficie converge (divergencia negativa), el aire no puede acumularse y sube: ahí se forman nubes. El modelo **GFS** (*Global Forecast System*, sistema de pronóstico global) de la **NOAA** (*National Oceanic and Atmospheric Administration*, Administración Nacional Oceánica y Atmosférica de Estados Unidos) publica esos vientos, y [earth.nullschool.net](https://earth.nullschool.net/) los dibuja.

> **En la práctica.** **Gauss en cada celda.** La dinámica de fluidos computacional parte el dominio en millones de celdas y, en el **método de volúmenes finitos** (*finite volume method*), escribe para cada una la forma integral: lo que cambia adentro es lo que entra menos lo que sale por sus caras. Como el flujo por una cara compartida sale de una celda y entra exactamente en la vecina, la masa total del esquema se conserva exactamente, salvo el redondeo de la máquina: es la cancelación de la demostración de Gauss, hecha a propósito. [OpenFOAM](https://www.openfoam.com/), software libre de simulación de fluidos, funciona así. El **método de elementos finitos** (*finite element method*), usado en estructuras y en electromagnetismo, empieza por integrar por partes en varias variables, que es Gauss aplicado al producto de una función por un campo.

## Una sola idea detrás de todo: ∫ de dω sobre la región es ∫ de ω sobre el borde (las formas diferenciales están en Geometría diferencial)

Pon los teoremas del curso uno al lado del otro:

| Teorema | La derivada, en la región | La función, en el borde |
|---|---|---|
| Fundamental del cálculo | $\int_a^bf'(x)\,dx$ en el segmento $[a,b]$ | $f(b)-f(a)$ en sus dos extremos |
| Fundamental de las integrales de línea ([cap. 10](https://aaramirez.github.io/mate-calculo-varias-variables/10-integrales-de-linea.html)) | $\int_C\nabla f\cdot d\mathbf r$ en la curva | $f(B)-f(A)$ en sus extremos |
| Green ([cap. 11](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html)) | $\iint_D(Q_x-P_y)\,dA$ en la región plana | $\oint_{\partial D}P\,dx+Q\,dy$ en su borde |
| Stokes | $\iint_S\operatorname{rot}\mathbf F\cdot d\mathbf S$ en la superficie | $\oint_{\partial S}\mathbf F\cdot d\mathbf r$ en su curva borde |
| Gauss | $\iiint_E\operatorname{div}\mathbf F\,dV$ en el sólido | $\iint_{\partial E}\mathbf F\cdot d\mathbf S$ en su superficie |

En cada fila, a la izquierda se integra una **derivada** sobre una región de dimensión $k$, y a la derecha se integra la **función** sobre el borde, de dimensión $k-1$, con el borde orientado según la región: el signo menos de $f(a)$ es la orientación «hacia adentro» de un extremo.

*Diagrama: **La escalera de los teoremas fundamentales.** Cinco peldaños, de dimensión 1 a 3: el segmento con sus dos extremos, la curva en un campo gradiente, la región plana con su borde, la superficie con su curva borde y el sólido con su piel. En cada peldaño, a la izquierda la derivada que se integra (derivada, gradiente, rotacional escalar, rotacional, divergencia) y a la derecha lo que queda en el borde. Arriba de todo, la fórmula que los resume: la integral de $d\omega$ sobre $M$ es la integral de $\omega$ sobre $\partial M$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-9))

La geometría diferencial unifica la tabla con las **formas diferenciales** (*differential forms*): objetos $\omega$ que se integran sobre curvas, superficies o sólidos, y una sola derivada, la **derivada exterior** $d\omega$ (*exterior derivative*), que en cada dimensión es el gradiente, el rotacional o la divergencia. Con ese lenguaje, desarrollado por Élie Cartan a comienzos del siglo XX, todos los teoremas de la tabla son uno, el **teorema de Stokes generalizado** (*generalized Stokes theorem*):

$$
\int_M d\omega=\int_{\partial M}\omega .
$$

Y las identidades del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html), $\operatorname{rot}(\nabla f)=\mathbf 0$ y $\operatorname{div}(\operatorname{rot}\mathbf F)=0$, son las dos caras de un mismo hecho, $d(d\omega)=0$, que se lee en las regiones como «el borde de un borde es vacío»: una superficie cerrada no tiene curva borde, y por eso el flujo de un rotacional a través de ella es cero ([Corolario 12.17](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-misma-frontera)). Las formas diferenciales y esta versión general están en [Geometría diferencial](https://aaramirez.github.io/mate-geometria-diferencial/temario.html).

La historia de los nombres no sigue el orden de la tabla. George Green publicó su teorema en 1828, en un ensayo sobre electricidad y magnetismo. Mijaíl Ostrogradski demostró el de la divergencia en general en 1826, estudiando el calor. El de Stokes apareció en una carta de William Thomson (lord Kelvin) a George Stokes en 1850, y Stokes lo puso como pregunta del examen del Premio Smith de Cambridge en 1854.

En la práctica, elegir el teorema es mirar la dimensión de la región y lo que se quiere calcular.

*Diagrama: **¿Green, Stokes o Gauss?** Un diagrama de flujo. Si lo que se integra es una circulación por una curva cerrada: si la curva está en un plano, Green; si está en el espacio, Stokes con cualquier superficie cómoda que tenga ese borde (casi siempre un disco plano). Si es un flujo a través de una superficie: si la superficie es cerrada, Gauss; si no lo es pero el campo es un rotacional, Stokes; si no, se cierra la superficie con una tapa, se aplica Gauss y se resta el flujo por la tapa. Si es un flujo de un campo con una singularidad adentro, se aísla con una esferita.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#12-diagrama-10))

## Ejercicios

**Ejercicio 12.1** ★☆☆. Parametriza el cilindro $x^2+y^2=1$, $0\le z\le2$, calcula su normal y su área.

**Pista.** Usa $\mathbf r(\theta,z)=(\cos\theta,\sin\theta,z)$.

**Solución.** $\mathbf r_\theta=(-\sin\theta,\cos\theta,0)$, $\mathbf r_z=(0,0,1)$ y $\mathbf r_\theta\times\mathbf r_z=(\cos\theta,\sin\theta,0)$, la normal exterior, de norma 1. El área es $\int_0^2\int_0^{2\pi}1\,d\theta\,dz=4\pi$.

**Ejercicio 12.2** ★☆☆. Calcula el flujo de $\mathbf F=(0,0,1)$ a través de la semiesfera superior $x^2+y^2+z^2=1$, $z\ge0$, con la normal exterior. Explica el resultado con una sombra.

**Pista.** En la parametrización esférica, $\mathbf F\cdot(\mathbf r_\varphi\times\mathbf r_\theta)=\sin\varphi\cos\varphi$.

**Solución.** $\int_0^{2\pi}\int_0^{\pi/2}\sin\varphi\cos\varphi\,d\varphi\,d\theta=2\pi\cdot\frac12=\pi$. Es el área del disco unidad, la sombra de la semiesfera: como en la lluvia sobre la sierra, un campo vertical constante solo ve la sombra.

**Ejercicio 12.3** ★★☆. Calcula el área del cono $z=\sqrt{x^2+y^2}$ con $0\le z\le1$.

**Pista.** Con la parametrización del [Ejemplo 12.4](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html#cv12-ej-cono), $|\mathbf r_r\times\mathbf r_\theta|=r\sqrt2$.

**Solución.** $\int_0^{2\pi}\int_0^1r\sqrt2\,dr\,d\theta=\sqrt2\,\pi\approx4{,}443$. Con la fórmula de la gráfica: $\sqrt{1+f_x^2+f_y^2}=\sqrt2$ y la sombra mide $\pi$.

**Ejercicio 12.4** ★★☆. Verifica el teorema de Stokes para $\mathbf F=(-y,x,0)$ en la semiesfera superior unidad con la normal exterior: calcula los dos lados.

**Pista.** $\operatorname{rot}\mathbf F=(0,0,2)$, y el borde es la circunferencia unidad del plano $z=0$ en sentido antihorario visto desde arriba.

**Solución.** Circulación: $\mathbf F\cdot\mathbf r'=\sin^2t+\cos^2t=1$, total $2\pi$. Flujo: $(0,0,2)\cdot(\mathbf r_\varphi\times\mathbf r_\theta)=2\sin\varphi\cos\varphi$, y $\int_0^{2\pi}\int_0^{\pi/2}2\sin\varphi\cos\varphi\,d\varphi\,d\theta=2\pi$.

**Ejercicio 12.5** ★★☆. Calcula el flujo de $\mathbf F=(x,y,z)$ hacia afuera del cilindro macizo $x^2+y^2\le1$, $0\le z\le1$, con Gauss y cara por cara.

**Pista.** En la pared, $\mathbf n=(x,y,0)$; en la tapa de arriba, $\mathbf n=(0,0,1)$; en la de abajo, $z=0$.

**Solución.** Gauss: $\operatorname{div}\mathbf F=3$ por el volumen $\pi$ da $3\pi$. Cara por cara: en la pared $\mathbf F\cdot\mathbf n=x^2+y^2=1$, que por el área $2\pi$ da $2\pi$; en la tapa de arriba $\mathbf F\cdot\mathbf n=z=1$ por el área $\pi$; en la de abajo $\mathbf F\cdot\mathbf n=-z=0$. Total $3\pi$.

**Ejercicio 12.6** ★★☆. Prueba que, fuera del origen, $\operatorname{div}\bigl(\mathbf x/\|\mathbf x\|^3\bigr)=0$.

**Pista.** Con $\rho=\|\mathbf x\|$, $\partial\rho/\partial x=x/\rho$, así que $\partial_x(x\rho^{-3})=\rho^{-3}-3x^2\rho^{-5}$.

**Solución.** Sumando las tres derivadas, $3\rho^{-3}-3(x^2+y^2+z^2)\rho^{-5}=3\rho^{-3}-3\rho^{-3}=0$.

**Ejercicio 12.7** ★★★. Calcula el flujo de $\mathbf F=\mathbf x/\|\mathbf x\|^3$ hacia afuera de la superficie del cubo $[-1,1]^3$ sin parametrizar ninguna cara.

**Pista.** Aísla el origen con una esferita y usa el ejercicio anterior.

**Solución.** En el cubo menos una bolita de radio $\varepsilon$ la divergencia es cero, así que el flujo por el cubo es el de la esferita: $\frac1{\varepsilon^2}\cdot4\pi\varepsilon^2=4\pi$.

**Ejercicio 12.8** ★★★. Arquímedes probó que la zona de la esfera unidad entre los planos $z=a$ y $z=b$ ($-1\le a<b\le1$) tiene área $2\pi(b-a)$, la misma que la franja del cilindro circunscrito a esas alturas. Demuéstralo.

**Pista.** En esféricas, $z=\cos\varphi$; la zona es $\varphi_2\le\varphi\le\varphi_1$ con $\cos\varphi_1=a$ y $\cos\varphi_2=b$.

**Solución.** El área es $\int_0^{2\pi}\int_{\varphi_2}^{\varphi_1}\sin\varphi\,d\varphi\,d\theta=2\pi(\cos\varphi_2-\cos\varphi_1)=2\pi(b-a)$. Solo depende del ancho de la zona, no de su altura: por eso el centro de la cáscara semiesférica está en $1/2$.

**Ejercicio 12.9** ★★★. Sea $\mathbf F$ un campo $C^2$ y $S$ una superficie cerrada que encierra un sólido $E$. Prueba de dos maneras que $\iint_S\operatorname{rot}\mathbf F\cdot d\mathbf S=0$: con Gauss y con Stokes.

**Pista.** Para Gauss usa la identidad del [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html); para Stokes, corta $S$ en dos.

**Solución.** Con Gauss: $\iiint_E\operatorname{div}(\operatorname{rot}\mathbf F)\,dV=0$. Con Stokes: una curva $C$ corta $S$ en dos pedazos cuyos bordes inducidos recorren $C$ en sentidos opuestos, y las dos circulaciones se cancelan.

## Con la IA

### Prompt para la IA: Elegir el teorema

```
Dame seis integrales de superficie o de línea en el espacio en las que convenga Stokes, Gauss o ninguno. No me digas cuál: yo elijo y justifico (dimensión, superficie cerrada o no, singularidades) y tú me corriges.
```

### Prompt para la IA: Revisar mi orientación

```
Antes de integrar un flujo, revisa conmigo si mi $\mathbf r_u\times\mathbf r_v$ apunta hacia donde pide el enunciado y si el borde que uso en Stokes tiene la orientación inducida. No me des el resultado. Empieza con la semiesfera inferior y la normal hacia abajo.
```

## La idea clave

Green, Stokes y Gauss dicen lo mismo: integrar una derivada en una región es integrar la función en su borde. La normal de una superficie es $\mathbf r_u\times\mathbf r_v$, su área suma $|\mathbf r_u\times\mathbf r_v|\,du\,dv$ y el flujo suma la componente normal del campo. Stokes iguala la circulación por el borde con el flujo del rotacional, sea cual sea la superficie; Gauss iguala lo que sale por la piel de un sólido con la divergencia de adentro. Por eso el flujo de $(x,y,z)$ por la esfera unidad es $4\pi$ y el de una carga no depende de la superficie que la rodea.

## Pruébate

### Pruébate

- **¿Qué vector es normal a la superficie $\mathbf r(u,v)$ y qué mide su longitud?**
  Respuesta: $\mathbf r_u\times\mathbf r_v$; su longitud es el factor por el que se multiplica el área de un cuadrito $\Delta u\,\Delta v$.
- **¿Por qué la parametrización esférica no es regular en los polos?**
  Respuesta: Porque $\mathbf r_\varphi\times\mathbf r_\theta=\sin\varphi\,\mathbf r$ se anula en $\varphi=0$ y $\varphi=\pi$: todos los $\theta$ dan el mismo punto.
- **¿Cuánto vale el flujo de un campo paralelo a una superficie plana?**
  Respuesta: Cero: el campo la cruza de canto y $\mathbf F\cdot\mathbf n=0$.
- **¿Por qué el flujo de $\operatorname{rot}\mathbf F$ es el mismo por el disco y por la semiesfera con el mismo borde?**
  Respuesta: Por el teorema de Stokes, los dos valen la circulación de $\mathbf F$ por el borde común.
- **¿Cuánto vale el flujo de $\mathbf F=(x,y,z)$ hacia afuera de la esfera unidad?**
  Respuesta: $4\pi$: la divergencia 3 por el volumen $4\pi/3$.
- **¿Por qué el flujo de una carga puntual por una superficie que no la encierra es cero?**
  Respuesta: Porque la divergencia del campo es cero en todo el sólido encerrado, y Gauss da flujo cero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la linterna de Schwarz y por qué muestra que el área de una superficie no se puede definir como el límite de las áreas de poliedros inscritos cualesquiera?
   Pista: busca «Schwarz lantern surface area».
2. ¿Qué es la botella de Klein y por qué no se puede construir en el espacio de tres dimensiones sin que se corte a sí misma?
   Pista: busca «Klein bottle immersion non-orientable».
3. ¿Qué dice el teorema de la bola peluda y qué tiene que ver con que siempre haya un punto de la Tierra sin viento horizontal?
   Pista: busca «hairy ball theorem wind».
4. ¿Qué es un estereorradián y por qué el flujo de $\mathbf x/\|\mathbf x\|^3$ por un pedazo de superficie mide cuánto del cielo ocupa ese pedazo visto desde el origen?
   Pista: busca «solid angle steradian flux».
5. ¿Qué son las identidades de Green y por qué son la herramienta básica para resolver la ecuación de Laplace?
   Pista: busca «Green's identities Laplace equation»; el tema está en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html).

## Para saber más

### Para saber más

- [Surface Integrals (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/6-6-surface-integrals) · parametrizaciones, área, integrales de superficie y flujo, con ejemplos, en inglés
- [Stokes' Theorem (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/6-7-stokes-theorem) · enunciado, orientación del borde y aplicaciones, en inglés
- [The Divergence Theorem (OpenStax Calculus 3)](https://openstax.org/books/calculus-volume-3/pages/6-8-the-divergence-theorem) · teorema de Gauss, ley de Gauss y regiones con huecos, en inglés
- [Surface Integrals (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/SurfaceIntegrals.aspx) · ejemplos resueltos paso a paso, en inglés
- [Generalized Stokes theorem](https://en.wikipedia.org/wiki/Generalized_Stokes_theorem) · la versión con formas diferenciales y su historia, en inglés
- [sympy.vector](https://docs.sympy.org/latest/modules/vector/index.html) · gradiente, divergencia y rotacional simbólicos en SymPy, en inglés
