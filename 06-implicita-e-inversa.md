---
titulo: "Los teoremas de la función implícita y de la función inversa"
curso: "Cálculo en varias variables"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los teoremas de la función implícita y de la función inversa

*En el mapa de la sierra de los Dos Cerros, la curva de nivel 3 es un ocho que se cruza a sí mismo en el Paso. Casi en todas partes, un trocito de esa curva es la gráfica de una función: se puede despejar y en términos de x, o x en términos de y. Pero en el cruce no se puede despejar nada. ¿Cómo se sabe, sin dibujar, dónde una ecuación define una función y dónde no? La respuesta es el teorema de la función implícita, hermano del teorema de la función inversa: si la derivada es invertible en un punto, la función también lo es cerca de él. Este capítulo los enuncia, los demuestra con el teorema del punto fijo de las contracciones y los usa para describir superficies como la esfera, con una ecuación o con dos parámetros.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta ahora las funciones venían dadas por una fórmula: $z=h(x,y)$. Muchas veces lo que se tiene es una **ecuación** que liga las variables: la curva de nivel $h(x,y)=3$ en el mapa, la superficie $x^2+y^2+z^2=1$, el equilibrio de un circuito o de un mercado. Este capítulo responde dos preguntas parecidas. ¿Cuándo una ecuación $F(x,y)=0$ permite despejar $y$ como función de $x$? ¿Cuándo un cambio de variables $(u,v)\mapsto(x,y)$ se puede deshacer? En los dos casos la respuesta la da la derivada del [cap. 3](https://aaramirez.github.io/mate-calculo-varias-variables/03-diferenciabilidad.html): si es invertible en un punto, todo funciona cerca de ese punto.

## x² + y² = 1: una ecuación que define funciones a trozos

> **Imagínalo así.** Imagina un tren de juguete que recorre una vía circular, visto desde arriba. Si miras solo un tramo corto de la vía, casi siempre es la gráfica de una función: a cada posición este-oeste le corresponde una sola posición norte-sur del tramo. Pero en los extremos este y oeste del círculo la vía da la vuelta: por más corto que sea el tramo, cada posición este-oeste cerca del extremo tiene dos posiciones norte-sur, y más allá del extremo no tiene ninguna.

La circunferencia unidad $x^2+y^2=1$ (el sendero del mirador de la sierra) no es la gráfica de ninguna función $y=y(x)$: a $x=0$ le corresponden $y=1$ e $y=-1$. Pero cerca de cada uno de sus puntos, salvo dos, sí lo es:

- Cerca de un punto con $y>0$, la circunferencia es la gráfica de $y=\sqrt{1-x^2}$, la rama de arriba.
- Cerca de un punto con $y<0$, es la gráfica de $y=-\sqrt{1-x^2}$, la rama de abajo.
- Cerca de $(1,0)$ y de $(-1,0)$ no es la gráfica de ninguna función de $x$: en cualquier rectángulo alrededor de $(1,0)$, cada $x$ un poco menor que $1$ tiene dos puntos de la curva y cada $x$ mayor que $1$ no tiene ninguno. Ahí sí se puede despejar al revés: $x=\pm\sqrt{1-y^2}$.

La ecuación define, además, muchísimas funciones si no se pide continuidad: para cada $x\in[-1,1]$ se puede elegir el signo de la raíz a capricho, y cada elección da una función que cumple $x^2+y(x)^2=1$. Las únicas continuas en todo $[-1,1]$ son las dos ramas. La pregunta útil es local: ¿hay un rectángulo alrededor del punto donde la curva es la gráfica de **una sola** función, y además diferenciable?

*Diagrama: **La circunferencia se despeja por trozos.** Alrededor de un punto de la rama de arriba, un rectángulo verde contiene un solo arco: ahí la curva es $y=\sqrt{1-x^2}$. Lo mismo abajo con $y=-\sqrt{1-x^2}$. Alrededor de $(1,0)$ el rectángulo rojo contiene dos arcos que se juntan: para $x<1$ hay dos valores de $y$ y para $x>1$ ninguno. Ahí la tangente es vertical, y lo que se despeja es $x=\sqrt{1-y^2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-1))

> **Laboratorio interactivo: Mueve un punto sobre una curva F(x, y) = 0 y mira dónde se puede despejar y en función de x y dónde no**
>
> Elige la curva (la circunferencia del sendero, el ocho de la sierra $h=3$ o una cúbica) y mueve el punto con el deslizador. El rectángulo verde encierra el trozo de la curva que es gráfica de una función de $x$; si $F_y=0$ en el punto, el rectángulo se vuelve rojo y la lectura dice si al menos se puede despejar $x$ en función de $y$. Las flechas son $\nabla F$ y la tangente, y la lectura da $F_x$, $F_y$ y la pendiente $-F_x/F_y$.
>
> Mueve el punto por la curva. Mira cómo el rectángulo verde se achica al acercarse a un punto de tangente vertical y se vuelve rojo justo ahí, o en un cruce.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-1

## Derivación implícita

Supón que, cerca de un punto, la ecuación $F(x,y)=0$ define una función diferenciable $y=\varphi(x)$, es decir, $F(x,\varphi(x))=0$ para todo $x$ cerca de $a$. Derivar esa identidad con la regla de la cadena del [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) da

$$
F_x\bigl(x,\varphi(x)\bigr)+F_y\bigl(x,\varphi(x)\bigr)\,\varphi'(x)=0,\qquad\text{así que}\qquad \varphi'(x)=-\frac{F_x}{F_y}\quad\text{donde }F_y\ne0 .\tag{6.1}
$$

Es la **derivación implícita** (*implicit differentiation*) del [capítulo 4 de Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html), ahora con su justificación: es la regla de la cadena aplicada a $F(x,\varphi(x))=0$. La fórmula se lee también en el mapa: la recta tangente a la curva de nivel es perpendicular a $\nabla F=(F_x,F_y)$, y su pendiente es $-F_x/F_y$.

**Ejemplo 6.1** (la curva de nivel que pasa por (1/2, 1/2)). En el punto $(1/2,1/2)$ la sierra tiene altura $51/16$ y gradiente $\nabla h=(3/2,-1)$. La curva de nivel $h(x,y)=51/16$ pasa por ahí, y como $h_y=-1\ne0$, cerca del punto es una gráfica $y=\varphi(x)$ con

$$
\varphi'(1/2)=-\frac{h_x}{h_y}=-\frac{3/2}{-1}=\frac32 .
$$

La caminante que sigue esa curva de nivel, sin subir ni bajar, avanza $1{,}5$ km hacia el norte por cada kilómetro hacia el este. Su dirección $(1,\,3/2)$ es perpendicular al gradiente: $(1,3/2)\cdot(3/2,-1)=0$.

*Diagrama: **La tangente a la curva de nivel, sin despejar.** Un tramo del mapa de la sierra alrededor de $(1/2,1/2)$. La curva de nivel $51/16$ pasa por el punto naranja; la flecha azul es $\nabla h=(3/2,-1)$ y la recta punteada, la tangente de pendiente $3/2$, perpendicular a la flecha. El triángulo marca el avance: $1$ al este, $1{,}5$ al norte.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-2))

Con tres variables, si $F(x,y,z)=0$ define $z=\varphi(x,y)$, derivar respecto de $x$ con $y$ fija y respecto de $y$ con $x$ fija da

$$
\frac{\partial z}{\partial x}=-\frac{F_x}{F_z},\qquad \frac{\partial z}{\partial y}=-\frac{F_y}{F_z}\qquad\text{donde }F_z\ne0 .
$$

En la esfera $x^2+y^2+z^2=1$, cerca de un punto con $z\ne0$: $z_x=-x/z$ y $z_y=-y/z$.

**Ejemplo 6.2** (el folio de Descartes). La curva $x^3+y^3=3xy$ se llama **folio de Descartes** (*folium of Descartes*): Descartes la propuso en 1638 como desafío a Fermat. Con $F=x^3+y^3-3xy$, $F_x=3x^2-3y$ y $F_y=3y^2-3x$, así que

$$
y'=\frac{y-x^2}{y^2-x}\quad\text{donde }y^2\ne x .
$$

En $(3/2,3/2)$, que está en la curva ($27/8+27/8=27/4=3\cdot9/4$), la pendiente es $\frac{3/2-9/4}{9/4-3/2}=-1$. La fórmula falla donde $F_y=0$, es decir, donde $x=y^2$. Junto con $F=0$ eso da $y^6+y^3=3y^3$, o sea $y=0$ o $y^3=2$: el origen y el punto $(2^{2/3},2^{1/3})\approx(1{,}587;\,1{,}260)$.

*Diagrama: **Los puntos especiales del folio.** La curva $x^3+y^3=3xy$, con su lazo en el primer cuadrante y sus dos ramas que se acercan a la asíntota $x+y=-1$, punteada. Rojo: el origen, donde la curva se cruza consigo misma con tangentes horizontal y vertical, y $F_x=F_y=0$. Morado: $(2^{2/3},2^{1/3})$, con tangente vertical ($F_y=0$). Verde: $(2^{1/3},2^{2/3})$, con tangente horizontal ($F_x=0$). Naranja: $(3/2,3/2)$, con pendiente $-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-3))

### Práctica (en la terminal): El folio de Descartes con SymPy y matplotlib

Vas a derivar implícitamente con `sympy.idiff`, a encontrar los puntos de la curva donde $F_y=0$ y a dibujar el folio con `matplotlib.contour`. Trabaja en la carpeta `varias-variables` del [cap. 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `folio.py`:

```
"""El folio de Descartes x^3 + y^3 = 3xy: derivación implícita con SymPy y dibujo con contour.

Uso: python folio.py
"""
import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

x, y = sp.symbols("x y", real=True)
F = x**3 + y**3 - 3*x*y

dydx = sp.idiff(F, y, x)
print("dy/dx =", sp.factor(dydx))
print("en (3/2, 3/2):", dydx.subs({x: sp.Rational(3, 2), y: sp.Rational(3, 2)}))

# Puntos de la curva donde dF/dy = 0: ahí el teorema de la función implícita no garantiza y = y(x)
Fy = sp.diff(F, y)
for p in sp.solve([F, Fy], [x, y], dict=True):
    if p[x].is_real and p[y].is_real:
        print(f"F = 0 y F_y = 0 en ({p[x]}, {p[y]}) ≈ ({float(p[x]):.4f}, {float(p[y]):.4f}),"
              f" F_x = {sp.diff(F, x).subs(p)}")

X, Y = np.meshgrid(np.linspace(-2.5, 2.5, 600), np.linspace(-2.5, 2.5, 600))
Z = X**3 + Y**3 - 3*X*Y
fig, ax = plt.subplots(figsize=(6, 6))
ax.contour(X, Y, Z, levels=[0], colors="tab:blue")
ax.plot([0, 2**(2/3)], [0, 2**(1/3)], "o", color="tab:red", label="F = 0 y F_y = 0")
ax.plot([2**(1/3)], [2**(2/3)], "s", color="tab:green", label="tangente horizontal")
ax.set_aspect("equal")
ax.grid(alpha=0.3)
ax.legend()
ax.set_title("x³ + y³ = 3xy")
plt.savefig("folio.png", dpi=120)
plt.show()
```

2. Córrelo:

```
python folio.py
```

En esta máquina, la salida de texto fue:

```
dy/dx = (x**2 - y)/(x - y**2)
en (3/2, 3/2): -1
F = 0 y F_y = 0 en (0, 0) ≈ (0.0000, 0.0000), F_x = 0
F = 0 y F_y = 0 en (2**(2/3), 2**(1/3)) ≈ (1.5874, 1.2599), F_x = 3*2**(1/3)
```

y se abrió la ventana con la curva (guardada también como `folio.png`).

**Qué observar:** SymPy escribe la misma pendiente con los signos cambiados arriba y abajo. Los dos puntos donde $F_y=0$ son de tipos distintos. En $(2^{2/3},2^{1/3})$, $F_x\ne0$: la curva tiene tangente vertical, no es gráfica de una función de $x$ cerca de ahí, pero sí de una de $y$. En el origen, $F_x=F_y=0$: es el punto donde la curva se cruza consigo misma, y no se puede despejar ni $y$ ni $x$. El cuadrado verde es el punto simétrico, $(2^{1/3},2^{2/3})$, donde $F_x=0$ y la tangente es horizontal.

## El teorema de la función implícita

La derivación implícita **supone** que $y=\varphi(x)$ existe. El teorema dice cuándo existe, y su condición es la misma que pide la fórmula [(6.1)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-implicita): que $F_y$ no se anule.

La idea, en dos variables: si $F_y(a,b)>0$, cerca de $(a,b)$ la función $F$ crece al subir por cada recta vertical. Como $F(a,b)=0$, en el segmento vertical por $a$ la función pasa de negativa (abajo) a positiva (arriba); por continuidad pasa lo mismo en los segmentos verticales cercanos, y en cada uno hay exactamente un cero. Ese cero, como función de $x$, es $\varphi$.

*Diagrama: **El rectángulo del teorema de la función implícita.** Alrededor de $(a,b)$ hay un rectángulo $A\times B$ donde $F_y>0$. En el borde de abajo $F<0$ (rojo) y en el de arriba $F>0$ (azul). Cada segmento vertical del rectángulo cruza la curva $F=0$ una sola vez, y el punto de cruce es $(x,\varphi(x))$. Fuera del rectángulo la curva puede hacer cualquier cosa.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-4))

**Teorema 6.3** (función implícita). Sea $F:U\to\mathbb R^m$ de clase $C^1$ en un abierto $U\subseteq\mathbb R^n\times\mathbb R^m$, con puntos $(\mathbf x,\mathbf y)$, y sea $(\mathbf a,\mathbf b)\in U$ con $F(\mathbf a,\mathbf b)=\mathbf0$. Si la matriz $m\times m$ de derivadas respecto de las $\mathbf y$, $D_{\mathbf y}F(\mathbf a,\mathbf b)=\bigl(\partial F_i/\partial y_j\bigr)$, es invertible, existen abiertos $A\ni\mathbf a$ y $B\ni\mathbf b$ y una única función $\varphi:A\to B$ de clase $C^1$ tales que

$$
\{(\mathbf x,\mathbf y)\in A\times B:\ F(\mathbf x,\mathbf y)=\mathbf0\}=\{(\mathbf x,\varphi(\mathbf x)):\ \mathbf x\in A\},
$$

y además $D\varphi(\mathbf x)=-\bigl(D_{\mathbf y}F\bigr)^{-1}D_{\mathbf x}F$, evaluadas en $(\mathbf x,\varphi(\mathbf x))$.

Con $n=m=1$ la hipótesis es $F_y(a,b)\ne0$ y la fórmula es [(6.1)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-implicita). Con $n=2$ y $m=1$ es la de $z_x$ y $z_y$. Con $m$ ecuaciones y $m$ incógnitas $\mathbf y$, el teorema dice que el sistema se puede resolver para $\mathbf y$ cerca de una solución conocida, siempre que su versión lineal se pueda resolver. La demostración llega en la sección de las contracciones, deducida del teorema de la función inversa. En Italia se lo llama teorema de Dini, por Ulisse Dini, que lo extendió a cualquier número de variables.

**Ejemplo 6.4** (el ocho de la sierra). La curva de nivel $3$ de la sierra es $(x^2-1)^2+y^2=1$, un **ocho**. Con $F=h-3$: $F_x=-4x(x^2-1)$ y $F_y=-2y$.

- En los puntos del ocho con $y\ne0$, $F_y\ne0$: la curva es localmente $y=\varphi(x)$.
- En $(\pm\sqrt2,0)$, los extremos este y oeste del ocho, $F_y=0$ pero $F_x=\mp4\sqrt2\ne0$: no se despeja $y$, sí $x$. La tangente es vertical.
- En $(\pm1,\pm1)$, $F_x=0$ y $F_y=\mp2\ne0$: la tangente es horizontal; se despeja $y$ pero no $x$.
- En el Paso $(0,0)$, $F_x=F_y=0$ porque $\nabla h=\mathbf0$: el teorema no aplica, y en efecto la curva se cruza consigo misma; ningún rectángulo alrededor del Paso contiene un solo arco.

*Diagrama: **El ocho de nivel 3 y sus puntos especiales.** La curva $h=3$ sobre el mapa de la sierra, con los dos cerros dentro de los lazos. Verde: puntos donde se despeja $y$ en función de $x$. Rojo, en $(\pm\sqrt2,0)$: tangente vertical, se despeja solo $x$. Morado, en $(\pm1,\pm1)$: tangente horizontal, se despeja solo $y$. Negro, en el Paso: $\nabla h=\mathbf0$, la curva se cruza y no se despeja nada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-5))

La condición del teorema es suficiente, no necesaria. La curva $y^3=x$ tiene $F_y=3y^2=0$ en el origen y aun así es la gráfica de $y=\sqrt[3]{x}$; lo que falla ahí es la diferenciabilidad de $\varphi$, que tiene tangente vertical.

> **Laboratorio interactivo: El folium de Descartes x³ + y³ = 3xy: mira el punto donde la curva se cruza consigo misma y el teorema de la función implícita no aplica**
>
> Recorre el folio con el deslizador del parámetro $t$ (la curva es $x=3t/(1+t^3)$, $y=3t^2/(1+t^3)$) y usa el zoom para acercarte al origen. La lectura da $F_x$, $F_y$, la pendiente y qué se puede despejar en ese punto. Los puntos especiales están marcados: la tangente vertical en $(2^{2/3},2^{1/3})$, la horizontal en $(2^{1/3},2^{2/3})$ y el cruce en el origen, por donde la curva pasa dos veces, una con $t$ cerca de $0$ y otra con $|t|$ muy grande, con dos tangentes distintas.
>
> Mueve t: para t entre 0 e infinito la curva recorre el lazo, de vuelta al origen; para t negativo recorre las ramas que se van al infinito (t = −1 es la asíntota). Con el zoom, mira las dos ramas que se cruzan en el origen.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-3

## El teorema de la función inversa y el determinante jacobiano

Un **cambio de variables** (*change of variables*) es una función $\mathbf f:\mathbb R^n\to\mathbb R^n$ que asigna a cada punto $(u,v)$ nuevas coordenadas $(x,y)$, como las polares $(r,\theta)\mapsto(r\cos\theta,r\sin\theta)$. Para que sirva hay que poder deshacerlo: recuperar $(u,v)$ a partir de $(x,y)$. En una variable, si $f'(a)\ne0$ la función es estrictamente monótona cerca de $a$ y tiene inversa derivable, con $(f^{-1})'=1/f'$ (el teorema de la derivada de la inversa del [capítulo 4 de Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html)). En varias variables, el papel de «$f'(a)\ne0$» lo hace que la matriz jacobiana sea invertible, es decir, que su determinante no se anule.

**Definición 6.5** (determinante jacobiano). Si $\mathbf f=(f_1,\dots,f_n):U\subseteq\mathbb R^n\to\mathbb R^n$ es diferenciable en $\mathbf a$, su **determinante jacobiano** (*Jacobian determinant*) es $\det D\mathbf f(\mathbf a)$. En dos variables, con $(x,y)=\mathbf f(u,v)$,

$$
\frac{\partial(x,y)}{\partial(u,v)}=\det\begin{pmatrix}x_u&x_v\\ y_u&y_v\end{pmatrix}=x_uy_v-x_vy_u .
$$

Por el [capítulo de determinantes de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html), el valor absoluto del determinante es el factor por el que la transformación lineal $D\mathbf f(\mathbf a)$ multiplica las áreas, y su signo dice si conserva la orientación. Ese papel del jacobiano como factor de área es el tema del [cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html). Aquí interesa otra cosa: si el determinante es cero, la aproximación lineal aplasta el plano sobre una recta o un punto, y no se puede deshacer.

**Teorema 6.6** (función inversa). Sea $\mathbf f:U\to\mathbb R^n$ de clase $C^1$ en un abierto $U\subseteq\mathbb R^n$ y $\mathbf a\in U$ con $D\mathbf f(\mathbf a)$ invertible ($\det D\mathbf f(\mathbf a)\ne0$). Existen abiertos $V\ni\mathbf a$ y $W\ni\mathbf f(\mathbf a)$ tales que $\mathbf f:V\to W$ es biyectiva, su inversa $\mathbf g=\mathbf f^{-1}:W\to V$ es de clase $C^1$, y

$$
D\mathbf g\bigl(\mathbf f(\mathbf x)\bigr)=\bigl(D\mathbf f(\mathbf x)\bigr)^{-1}\qquad\text{para }\mathbf x\in V .\tag{6.2}
$$

La fórmula [(6.2)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-inversa) sale de derivar $\mathbf g(\mathbf f(\mathbf x))=\mathbf x$ con la regla de la cadena: $D\mathbf g\cdot D\mathbf f=I$. Lo difícil es probar que $\mathbf g$ existe.

**Ejemplo 6.7** (las coordenadas polares). Con $\mathbf f(r,\theta)=(r\cos\theta,\,r\sin\theta)$,

$$
D\mathbf f=\begin{pmatrix}\cos\theta&-r\sin\theta\\ \sin\theta&r\cos\theta\end{pmatrix},\qquad \frac{\partial(x,y)}{\partial(r,\theta)}=r .
$$

Para $r>0$ el teorema da una inversa local: cerca de $(x,y)=(1,1)$, por ejemplo, $r=\sqrt{x^2+y^2}$ y $\theta=\arctan(y/x)$. Pero $\mathbf f$ no es inyectiva en el semiplano $r>0$, porque $\theta$ y $\theta+2\pi$ dan el mismo punto: el teorema es **local**, no global. En $r=0$ el jacobiano se anula y todo el segmento $\{0\}\times[0,2\pi]$ va a parar al origen.

*Diagrama: **Las polares llevan un rectángulo a un sector.** A la izquierda, una cuadrícula en el plano $(r,\theta)$ con $0\le r\le2$ y $0\le\theta\le\pi/2$. A la derecha, su imagen: un cuarto de disco con celdas que se ensanchan al alejarse del origen, porque el jacobiano $r$ crece. La columna $r=0$, en rojo, se aplasta en un solo punto: ahí el jacobiano es cero y no hay inversa.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-6))

**Ejemplo 6.8** (elevar al cuadrado en el plano). La función $\mathbf f(x,y)=(x^2-y^2,\,2xy)$, que en números complejos es $z\mapsto z^2$, tiene determinante jacobiano $\det\begin{pmatrix}2x&-2y\\2y&2x\end{pmatrix}=4(x^2+y^2)$, que solo se anula en el origen. Fuera del origen tiene inversa local; globalmente es dos a uno, porque $\mathbf f(-x,-y)=\mathbf f(x,y)$: dobla los ángulos y da dos vueltas al plano por cada vuelta del dominio.

*Diagrama: **El cuadrado complejo dobla los ángulos.** A la izquierda, un sector de ángulo $\pi/2$ en el primer cuadrante con su cuadrícula polar. A la derecha, su imagen por $\mathbf f(x,y)=(x^2-y^2,2xy)$: el semiplano superior, con el ángulo duplicado. El sector opuesto, en el tercer cuadrante, va a parar al mismo semiplano: cada punto de la imagen tiene dos preimágenes, y solo en el origen el jacobiano $4(x^2+y^2)$ es cero.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-7))

> **Laboratorio interactivo: Una transformación del plano deforma una cuadrícula: mira dónde el jacobiano se anula y la cuadrícula se pliega**
>
> Elige la transformación: polares, cuadrado complejo, un pliegue $(x,\,y^3-3y)$ o una deformación suave. A la izquierda, la cuadrícula del dominio con la curva donde el determinante jacobiano es cero; a la derecha, su imagen. Las celdas que conservan la orientación se pintan en azul y las que la invierten, en rojo; donde se tocan, la imagen se pliega. Arrastra el punto naranja: la lectura da la matriz jacobiana, su determinante y si hay inversa local.
>
> Arrastra el punto naranja en el dominio (izquierda). La línea negra es donde el determinante jacobiano vale cero: ahí las celdas se aplastan y la imagen se dobla sobre sí misma.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-2

## La demostración con el teorema del punto fijo de contracciones

Resolver $\mathbf f(\mathbf x)=\mathbf y$ es encontrar un punto fijo. Si $A=D\mathbf f(\mathbf a)$, la ecuación equivale a

$$
\mathbf x=T_{\mathbf y}(\mathbf x),\qquad T_{\mathbf y}(\mathbf x)=\mathbf x+A^{-1}\bigl(\mathbf y-\mathbf f(\mathbf x)\bigr),
$$

porque $A^{-1}$ es invertible. La idea es corregir $\mathbf x$ con la aproximación lineal: si $\mathbf f(\mathbf x)$ no llegó a $\mathbf y$, se avanza lo que haría falta si $\mathbf f$ fuera lineal. Cerca de $\mathbf a$, $T_{\mathbf y}$ acerca los puntos entre sí, y una función que acerca los puntos tiene un único punto fijo.

> **Imagínalo así.** Pon un mapa de tu ciudad en el suelo de tu ciudad. Hay exactamente un punto del mapa que queda encima del lugar que representa. Si pones un mapa más chico del mapa dentro del mapa, y así sucesivamente, las copias se encogen hacia ese único punto.

**Definición 6.9** (contracción). Sea $K\subseteq\mathbb R^n$. Una función $T:K\to K$ es una **contracción** (*contraction*) si existe $q<1$ con $\|T(\mathbf x)-T(\mathbf x')\|\le q\,\|\mathbf x-\mathbf x'\|$ para todos $\mathbf x,\mathbf x'\in K$.

**Lema 6.10** (punto fijo de las contracciones). Si $K\subseteq\mathbb R^n$ es cerrado y no vacío y $T:K\to K$ es una contracción de constante $q$, entonces $T$ tiene un único punto fijo $\mathbf x^*$, y para cualquier $\mathbf x_0\in K$ la sucesión $\mathbf x_{k+1}=T(\mathbf x_k)$ converge a $\mathbf x^*$ con

$$
\|\mathbf x_k-\mathbf x^*\|\le\frac{q^k}{1-q}\,\|\mathbf x_1-\mathbf x_0\| .\tag{6.3}
$$

**Demostración · [Lema 6.10](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-banach).** Por inducción, $\|\mathbf x_{j+1}-\mathbf x_j\|\le q^j\|\mathbf x_1-\mathbf x_0\|$. Para $k<l$, por la desigualdad triangular y la serie geométrica,

$$
\|\mathbf x_l-\mathbf x_k\|\le\sum_{j=k}^{l-1}q^j\,\|\mathbf x_1-\mathbf x_0\|\le\frac{q^k}{1-q}\,\|\mathbf x_1-\mathbf x_0\| ,
$$

que tiende a $0$: la sucesión es de Cauchy. Como $\mathbb R^n$ es completo, converge a algún $\mathbf x^*$, que está en $K$ porque $K$ es cerrado. $T$ es continua (es lipschitziana), así que $T(\mathbf x^*)=\lim T(\mathbf x_k)=\lim\mathbf x_{k+1}=\mathbf x^*$. Si hubiera otro punto fijo $\mathbf z$, $\|\mathbf x^*-\mathbf z\|=\|T\mathbf x^*-T\mathbf z\|\le q\|\mathbf x^*-\mathbf z\|$ obligaría a $\|\mathbf x^*-\mathbf z\|=0$. La cota [(6.3)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-error) sale de hacer $l\to\infty$. $\blacksquare$

∎

Stefan Banach lo publicó en 1922, en el artículo que recogía su tesis doctoral, en el marco más general de los espacios métricos completos. El ejemplo clásico es $T(x)=\cos x$ en $[0,1]$: apretar la tecla «cos» de una calculadora una y otra vez lleva siempre a $0{,}739085\ldots$, la solución de $\cos x=x$.

*Diagrama: **Una contracción encoge todo hacia su punto fijo.** A la izquierda, la escalera de $x_{k+1}=\cos x_k$ entre la gráfica del coseno y la diagonal, desde $x_0=0$, que se enrosca hacia $0{,}739$. A la derecha, la versión en el plano: un disco, su imagen (un disco más chico dentro de él), la imagen de la imagen, y así hacia el punto fijo; la distancia entre iterados consecutivos se multiplica por $q<1$ en cada paso.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-8))

Para la demostración hace falta medir matrices. Para $M=(m_{ij})$ se usa $\|M\|=\bigl(\sum_{i,j}m_{ij}^2\bigr)^{1/2}$, que por la desigualdad de Cauchy-Schwarz cumple $\|M\mathbf u\|\le\|M\|\,\|\mathbf u\|$. Y hace falta la **desigualdad del valor medio**: si $\mathbf T$ es $C^1$ en una bola convexa $K$ y $\|D\mathbf T\|\le q$ en $K$, entonces $\|\mathbf T(\mathbf x)-\mathbf T(\mathbf x')\|\le q\|\mathbf x-\mathbf x'\|$. Se prueba aplicando el valor medio del [cap. 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) a $\phi(t)=\mathbf w\cdot\mathbf T(\mathbf x'+t(\mathbf x-\mathbf x'))$, con $\mathbf w$ el vector unitario en la dirección de $\mathbf T(\mathbf x)-\mathbf T(\mathbf x')$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-inversa).** Sea $A=D\mathbf f(\mathbf a)$ y $\mu=\|A^{-1}\|$. Como $D\mathbf f$ es continua y el determinante también, hay $r>0$ tal que en la bola cerrada $K=\overline{B}(\mathbf a,r)\subseteq U$ se cumplen $\|I-A^{-1}D\mathbf f(\mathbf x)\|\le\tfrac12$ y $\det D\mathbf f(\mathbf x)\ne0$.

*Contracción.* Para cada $\mathbf y$, $D T_{\mathbf y}(\mathbf x)=I-A^{-1}D\mathbf f(\mathbf x)$, así que $T_{\mathbf y}$ es $\tfrac12$-lipschitziana en $K$ por la desigualdad del valor medio.

*Inyectiva en $K$.* Si $\mathbf f(\mathbf x)=\mathbf f(\mathbf x')=\mathbf y$ con $\mathbf x,\mathbf x'\in K$, los dos son puntos fijos de $T_{\mathbf y}$ y $\|\mathbf x-\mathbf x'\|\le\tfrac12\|\mathbf x-\mathbf x'\|$: son iguales.

*Sobre un entorno de $\mathbf f(\mathbf a)$.* Sea $W=B\bigl(\mathbf f(\mathbf a),\,r/(2\mu)\bigr)$. Para $\mathbf y\in W$ y $\mathbf x\in K$,

$$
\|T_{\mathbf y}(\mathbf x)-\mathbf a\|\le\|T_{\mathbf y}(\mathbf x)-T_{\mathbf y}(\mathbf a)\|+\|A^{-1}(\mathbf y-\mathbf f(\mathbf a))\|<\tfrac r2+\mu\tfrac{r}{2\mu}=r .
$$

Así $T_{\mathbf y}$ lleva $K$ dentro de la bola abierta $B(\mathbf a,r)$, y por el [Lema 6.10](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-banach) tiene un punto fijo, que está en esa bola abierta: hay un único $\mathbf x\in K$ con $\mathbf f(\mathbf x)=\mathbf y$. Con $V=B(\mathbf a,r)\cap\mathbf f^{-1}(W)$, que es abierto, $\mathbf f:V\to W$ es biyectiva. Sea $\mathbf g$ su inversa.

*$\mathbf g$ es continua.* Con $T_{\mathbf 0}(\mathbf x)=\mathbf x-A^{-1}\mathbf f(\mathbf x)$, que también es $\tfrac12$-lipschitziana, $\mathbf x-\mathbf x'=\bigl(T_{\mathbf0}(\mathbf x)-T_{\mathbf0}(\mathbf x')\bigr)+A^{-1}\bigl(\mathbf f(\mathbf x)-\mathbf f(\mathbf x')\bigr)$ da $\|\mathbf x-\mathbf x'\|\le\tfrac12\|\mathbf x-\mathbf x'\|+\mu\|\mathbf f(\mathbf x)-\mathbf f(\mathbf x')\|$, es decir, $\|\mathbf g(\mathbf y)-\mathbf g(\mathbf y')\|\le2\mu\|\mathbf y-\mathbf y'\|$.

*$\mathbf g$ es diferenciable.* Sean $\mathbf y\in W$, $\mathbf x=\mathbf g(\mathbf y)$, $B=D\mathbf f(\mathbf x)$ (invertible) y $\mathbf k=\mathbf g(\mathbf y+\mathbf l)-\mathbf x$, que cumple $\|\mathbf k\|\le2\mu\|\mathbf l\|$. Como $\mathbf f$ es diferenciable en $\mathbf x$, $\mathbf l=\mathbf f(\mathbf x+\mathbf k)-\mathbf f(\mathbf x)=B\mathbf k+\boldsymbol\epsilon(\mathbf k)$ con $\|\boldsymbol\epsilon(\mathbf k)\|/\|\mathbf k\|\to0$. Entonces

$$
\mathbf g(\mathbf y+\mathbf l)-\mathbf g(\mathbf y)-B^{-1}\mathbf l=\mathbf k-B^{-1}(B\mathbf k+\boldsymbol\epsilon)=-B^{-1}\boldsymbol\epsilon(\mathbf k),
$$

y $\dfrac{\|B^{-1}\boldsymbol\epsilon(\mathbf k)\|}{\|\mathbf l\|}\le\|B^{-1}\|\,\dfrac{\|\boldsymbol\epsilon(\mathbf k)\|}{\|\mathbf k\|}\cdot2\mu\to0$ cuando $\mathbf l\to\mathbf0$ (porque entonces $\mathbf k\to\mathbf0$). Así $D\mathbf g(\mathbf y)=B^{-1}$, que es [(6.2)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-inversa). Finalmente $D\mathbf g=(D\mathbf f\circ\mathbf g)^{-1}$ es continua: $\mathbf g$ es continua, $D\mathbf f$ también, y la inversa de una matriz es continua en sus entradas (fórmula de Cramer). $\blacksquare$

∎

El teorema de la función implícita sale de aplicar el de la inversa a una función auxiliar que deja quietas las $\mathbf x$.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-implicita).** Sea $\mathbf G(\mathbf x,\mathbf y)=\bigl(\mathbf x,\,F(\mathbf x,\mathbf y)\bigr)$, de $U\subseteq\mathbb R^{n+m}$ en $\mathbb R^{n+m}$. Su matriz jacobiana es triangular por bloques,

$$
D\mathbf G=\begin{pmatrix}I_n&0\\ D_{\mathbf x}F&D_{\mathbf y}F\end{pmatrix},\qquad \det D\mathbf G=\det D_{\mathbf y}F ,
$$

que no se anula en $(\mathbf a,\mathbf b)$. Por el [Teorema 6.6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#cv06-inversa), $\mathbf G$ tiene una inversa $C^1$ de un entorno de $\mathbf G(\mathbf a,\mathbf b)=(\mathbf a,\mathbf0)$ en un entorno de $(\mathbf a,\mathbf b)$, que se puede achicar a la forma $A'\times B$. Como $\mathbf G$ no cambia las $\mathbf x$, su inversa tampoco: $\mathbf G^{-1}(\mathbf x,\mathbf w)=(\mathbf x,\boldsymbol\psi(\mathbf x,\mathbf w))$ con $\boldsymbol\psi$ de clase $C^1$. Se define $\varphi(\mathbf x)=\boldsymbol\psi(\mathbf x,\mathbf0)$ en un abierto $A\ni\mathbf a$ donde $(\mathbf x,\mathbf0)$ está en el dominio de $\mathbf G^{-1}$. Para $(\mathbf x,\mathbf y)\in A\times B$: $F(\mathbf x,\mathbf y)=\mathbf0$ si y solo si $\mathbf G(\mathbf x,\mathbf y)=(\mathbf x,\mathbf0)$, si y solo si $\mathbf y=\boldsymbol\psi(\mathbf x,\mathbf0)=\varphi(\mathbf x)$. Derivar $F(\mathbf x,\varphi(\mathbf x))=\mathbf0$ con la regla de la cadena da $D_{\mathbf x}F+D_{\mathbf y}F\,D\varphi=0$, la fórmula del enunciado. $\blacksquare$

∎

*Diagrama: **De dónde sale cada teorema.** La completitud de $\mathbb R^n$ da el teorema del punto fijo de las contracciones. Con él y la desigualdad del valor medio se demuestra el teorema de la función inversa. La función auxiliar $\mathbf G(\mathbf x,\mathbf y)=(\mathbf x,F(\mathbf x,\mathbf y))$ lo convierte en el de la función implícita. De la implícita salen la derivación implícita, los multiplicadores de Lagrange del [cap. 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) y las superficies regulares de la última sección.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-9))

> **Laboratorio interactivo: Mira la iteración de punto fijo resolver f(x) = y paso a paso, en un entorno donde la jacobiana es invertible**
>
> La función es el cuadrado complejo $\mathbf f(x,y)=(x^2-y^2,2xy)$. Elige el punto base $\mathbf a$ con los botones y arrastra el objetivo $\mathbf y$ en el panel de la derecha. Cada paso aplica $T(\mathbf x)=\mathbf x+A^{-1}(\mathbf y-\mathbf f(\mathbf x))$ con $A=D\mathbf f(\mathbf a)$ fija: los iterados aparecen a la izquierda y sus imágenes a la derecha. Si el objetivo está cerca de $\mathbf f(\mathbf a)$, el error se divide en cada paso; si lo alejas, la iteración deja de converger. Marca «Newton» para recalcular la jacobiana en cada paso y comparar la velocidad.
>
> Arrastra el punto verde (el objetivo y) en el panel de la derecha. Cerca de f(a) la iteración converge rápido; lejos, se pierde. Marca «Newton» para comparar.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-4

## Superficies dadas en forma implícita y paramétrica

Una superficie en $\mathbb R^3$ se puede describir de dos maneras. En **forma implícita** (*implicit form*), como el conjunto de ceros de una función: $S=\{F(x,y,z)=0\}$. En **forma paramétrica** (*parametric form*), como la imagen de una función de dos parámetros: $\mathbf r(u,v)=\bigl(x(u,v),y(u,v),z(u,v)\bigr)$, con $(u,v)$ en una región $D$ del plano. La primera dice si un punto está o no en la superficie; la segunda dice cómo recorrerla y cómo dibujarla.

**Definición 6.11** (superficie regular). Un punto de $S=\{F=0\}$ es **regular** si $\nabla F\ne\mathbf0$ en él. Una parametrización $\mathbf r:D\to\mathbb R^3$ de clase $C^1$ es **regular** en $(u,v)$ si los vectores $\mathbf r_u$ y $\mathbf r_v$ son linealmente independientes, es decir, si la matriz jacobiana $D\mathbf r$, de $3\times2$, tiene rango $2$.

Los dos sentidos de «regular» coinciden en lo local, y el puente es el teorema de la función implícita. Si $\nabla F(\mathbf p)\ne\mathbf0$, alguna parcial no se anula, por ejemplo $F_z$, y cerca de $\mathbf p$ la superficie es una gráfica $z=\varphi(x,y)$; la parametrización $\mathbf r(x,y)=(x,y,\varphi(x,y))$ tiene $\mathbf r_x=(1,0,\varphi_x)$ y $\mathbf r_y=(0,1,\varphi_y)$, siempre independientes. Ejemplo: la sierra es la superficie $F(x,y,z)=z-h(x,y)=0$, con $F_z=1$, y la parametrización $(x,y,h(x,y))$ es regular en todas partes. Contraejemplo: el cono $x^2+y^2-z^2=0$ tiene $\nabla F=\mathbf0$ en el vértice, y ahí no es una superficie suave: no tiene plano tangente.

**Ejemplo 6.12** (la esfera, como ecuación y como parametrización). En forma implícita, la esfera unidad es $x^2+y^2+z^2=1$, con $\nabla F=2(x,y,z)\ne\mathbf0$ en todos sus puntos: es regular en todas partes. En forma paramétrica, con el ángulo $\theta$ alrededor del eje $z$ (la longitud) y el ángulo $\varphi$ medido desde el polo norte,

$$
\mathbf r(\theta,\varphi)=(\sin\varphi\cos\theta,\ \sin\varphi\sin\theta,\ \cos\varphi),\qquad 0\le\theta\le2\pi,\ 0\le\varphi\le\pi .\tag{6.4}
$$

Se comprueba que $x^2+y^2+z^2=\sin^2\varphi(\cos^2\theta+\sin^2\theta)+\cos^2\varphi=1$. Las derivadas son $\mathbf r_\theta=(-\sin\varphi\sin\theta,\ \sin\varphi\cos\theta,\ 0)$, de longitud $\sin\varphi$, y $\mathbf r_\varphi=(\cos\varphi\cos\theta,\ \cos\varphi\sin\theta,\ -\sin\varphi)$, de longitud $1$, perpendiculares entre sí. En los polos ($\varphi=0$ o $\pi$), $\mathbf r_\theta=\mathbf0$: la parametrización deja de ser regular, aunque la esfera no tenga nada especial ahí. Todo el borde $\varphi=0$ del rectángulo de parámetros se aplasta en el polo norte, como el segmento $r=0$ de las polares en el origen.

Las curvas $\varphi=$ constante son los **paralelos** y las $\theta=$ constante, los **meridianos**: es la cuadrícula de latitud y longitud de un globo terráqueo (la latitud geográfica es $90°-\varphi$). Con estos mismos ángulos se escriben las coordenadas esféricas del [cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html), y el [cap. 12](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) agrega a la parametrización el vector normal $\mathbf r_\theta\times\mathbf r_\varphi$ y el área.

*Diagrama: **La esfera como imagen de un rectángulo.** A la izquierda, el rectángulo de parámetros $[0,2\pi]\times[0,\pi]$ con una cuadrícula y una celda resaltada. A la derecha, la esfera con su cuadrícula de meridianos y paralelos, la misma celda deformada sobre ella y los vectores tangentes $\mathbf r_\theta$ y $\mathbf r_\varphi$ en una esquina. Los bordes de arriba y abajo del rectángulo, en rojo, se aplastan en los polos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-diagrama-10))

> **Laboratorio interactivo: La esfera como ecuación y como parametrización: mueve θ y φ y mira la cuadrícula de parámetros cubrirla**
>
> Mueve $\theta$ y $\varphi$: el punto $\mathbf r(\theta,\varphi)$ recorre la esfera, con los vectores tangentes $\mathbf r_\theta$ y $\mathbf r_\varphi$. Con «Barrido» la cuadrícula de parámetros va cubriendo la esfera hasta el valor elegido. La lectura comprueba la ecuación $x^2+y^2+z^2=1$ en el punto y da las longitudes de los vectores tangentes; acerca $\varphi$ a $0$ y mira $\mathbf r_\theta$ achicarse hasta desaparecer en el polo. Arrastra la figura o usa «Girar la vista».
>
> Mueve θ y φ. Acerca φ a 0 o a 180°: la flecha azul r_θ se achica hasta desaparecer en el polo. Arrastra la esfera para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#06-lab-5

> **En la práctica.** **El jacobiano decide qué puede hacer un brazo robótico.** Un brazo plano de dos tramos, de largos $\ell_1$ y $\ell_2$, lleva sus dos ángulos $(\theta_1,\theta_2)$ a la posición de la mano $(x,y)$. Su determinante jacobiano es $\ell_1\ell_2\sin\theta_2$: se anula cuando el brazo está estirado o plegado del todo. Esas son las **singularidades** (*singularities*) del robot: ahí el teorema de la función inversa no aplica, la mano no puede moverse en algunas direcciones y la **cinemática inversa** (*inverse kinematics*), que calcula los ángulos para llevar la mano a un punto, se vuelve inestable. Los programas de control de robots, como los de ROS (*Robot Operating System*), resuelven la cinemática inversa con la iteración de este capítulo, corregida con la jacobiana en cada paso, y vigilan el determinante para esquivar las singularidades. Las dos formas de las superficies también tienen dueño en la industria: los programas de diseño mecánico describen las piezas con superficies paramétricas, y los motores de videojuegos y de impresión 3D usan superficies implícitas (funciones de distancia con signo) para decidir si un punto está dentro o fuera de un objeto; los dos están en [Computación gráfica](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html).

## Ejercicios

**Ejercicio 6.1** ★☆☆. La curva $x^2y+y^3=2$ pasa por $(1,1)$. Calcula $dy/dx$ ahí por derivación implícita y escribe la recta tangente.

**Pista.** $F_x=2xy$ y $F_y=x^2+3y^2$.

**Solución.** $F_x(1,1)=2$, $F_y(1,1)=4$, así que $y'=-2/4=-1/2$. La tangente es $y=1-\tfrac12(x-1)$.

**Ejercicio 6.2** ★☆☆. La ecuación $xyz+z^3=2$ define $z=\varphi(x,y)$ cerca de $(1,1,1)$. Calcula $z_x$ y $z_y$ en $(1,1)$.

**Pista.** $F_z=xy+3z^2$.

**Solución.** $F_x=yz=1$, $F_y=xz=1$, $F_z=4$. Así $z_x=z_y=-1/4$.

**Ejercicio 6.3** ★☆☆. Calcula el determinante jacobiano de $\mathbf f(u,v)=(u+v,\,u-v)$ y su inversa.

**Pista.** Es lineal: la jacobiana es la propia matriz.

**Solución.** $\det\begin{pmatrix}1&1\\1&-1\end{pmatrix}=-2\ne0$: invertible en todo el plano (e invierte la orientación). La inversa es $u=(x+y)/2$, $v=(x-y)/2$.

**Ejercicio 6.4** ★★☆. Muestra que $x+y+z+\sin(xyz)=0$ define $z$ como función de $(x,y)$ cerca del origen y calcula $z_x(0,0)$.

**Pista.** Calcula $F_z$ en el origen.

**Solución.** $F_z=1+xy\cos(xyz)$ vale $1$ en el origen: el teorema aplica. $F_x=1+yz\cos(xyz)$ vale $1$, así que $z_x(0,0)=-1$.

**Ejercicio 6.5** ★★☆. La curva $y^2=x^3$ tiene una cúspide en el origen. Muestra que ahí $\nabla F=\mathbf0$ y que, cerca del origen, la curva no es la gráfica de ninguna función de $x$, pero sí de una función de $y$ que no es diferenciable en $0$.

**Pista.** Para cada $x>0$ hay dos valores de $y$; despeja $x$.

**Solución.** $F=y^2-x^3$, $\nabla F=(-3x^2,2y)$, nulo en el origen. Para $x>0$, $y=\pm x^{3/2}$: dos valores, no hay función de $x$. En cambio $x=y^{2/3}$ es función de $y$, continua pero con $\lim_{y\to0}\frac{y^{2/3}}{y}=\pm\infty$: no es diferenciable en $0$.

**Ejercicio 6.6** ★★☆. Sea $\mathbf f(x,y)=(e^x\cos y,\ e^x\sin y)$. Muestra que su determinante jacobiano nunca se anula y que, sin embargo, $\mathbf f$ no es inyectiva. ¿Contradice eso el teorema de la función inversa?

**Pista.** Compara $\mathbf f(x,y)$ con $\mathbf f(x,y+2\pi)$.

**Solución.** $\det D\mathbf f=e^{2x}(\cos^2y+\sin^2y)=e^{2x}>0$. Pero $\mathbf f(x,y+2\pi)=\mathbf f(x,y)$. No hay contradicción: el teorema da una inversa local alrededor de cada punto, no una global. (En números complejos, $\mathbf f$ es $e^z$.)

**Ejercicio 6.7** ★★☆. En el cono $x^2+y^2=z^2$, muestra que cerca de $(3,4,5)$ se puede despejar $z=\varphi(x,y)$ y calcula $\varphi_x$ y $\varphi_y$ ahí. ¿En qué punto del cono no se puede despejar ninguna variable?

**Pista.** $F=x^2+y^2-z^2$, $F_z=-2z$.

**Solución.** $F_z(3,4,5)=-10\ne0$. $\varphi_x=-F_x/F_z=x/z=3/5$ y $\varphi_y=y/z=4/5$. En el vértice $(0,0,0)$ las tres parciales son cero.

**Ejercicio 6.8** ★★★. Con las polares $\mathbf f(r,\theta)=(r\cos\theta,r\sin\theta)$, calcula $\partial r/\partial x$, $\partial r/\partial y$, $\partial\theta/\partial x$ y $\partial\theta/\partial y$ invirtiendo la matriz jacobiana, sin despejar $r$ ni $\theta$.

**Pista.** La inversa de $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ es $\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$.

**Solución.** $(D\mathbf f)^{-1}=\frac1r\begin{pmatrix}r\cos\theta&r\sin\theta\\-\sin\theta&\cos\theta\end{pmatrix}$. Así $r_x=\cos\theta=x/r$, $r_y=\sin\theta=y/r$, $\theta_x=-\sin\theta/r=-y/r^2$ y $\theta_y=\cos\theta/r=x/r^2$.

**Ejercicio 6.9** ★★★. Muestra que $T(x)=\cos x$ es una contracción de $[0,1]$ en $[0,1]$ con constante $q=\sin1$. Con $x_0=0$, ¿cuántas iteraciones garantiza la cota [(6.3)](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html#eq:cv06-error) para un error menor que $10^{-6}$? Compáralo con las que hacen falta en realidad.

**Pista.** Usa el valor medio: $|\cos x-\cos x'|=|\sin\xi|\,|x-x'|$.

**Solución.** $\cos$ lleva $[0,1]$ a $[\cos1,1]\subseteq[0,1]$, y $|\sin\xi|\le\sin1\approx0{,}8415$ en $[0,1]$. Con $x_1=1$, la cota pide $q^k/(1-q)<10^{-6}$, es decir, $k>\ln(1{,}585\cdot10^{-7})/\ln(0{,}8415)\approx90{,}7$: $91$ iteraciones. En realidad bastan $33$, porque cerca del punto fijo la constante efectiva es $\sin(0{,}739)\approx0{,}67$.

## Con la IA

### Prompt para la IA: Despeja conmigo

```
Dame cinco ecuaciones $F(x,y)=0$ o $F(x,y,z)=0$ con un punto de cada una. Para cada punto, pregúntame qué variable se puede despejar según el teorema de la función implícita y cuánto valen sus derivadas. Incluye al menos un punto donde no se pueda despejar ninguna, y corrígeme paso a paso.
```

### Prompt para la IA: La demostración por contracciones

```
Explícame la demostración del teorema de la función inversa por contracciones con un ejemplo concreto en dos variables. Calcula conmigo, paso a paso, el radio de la bola donde la iteración es una contracción y qué tan grande puede ser el entorno de llegada.
```

## La idea clave

Una ecuación $F(\mathbf x,\mathbf y)=\mathbf0$ define $\mathbf y$ como función de $\mathbf x$ cerca de una solución siempre que la derivada respecto de $\mathbf y$ sea invertible, y la derivada de esa función sale de derivar la ecuación con la regla de la cadena. Un cambio de variables se puede deshacer cerca de un punto donde el determinante jacobiano no se anula. Los dos teoremas son locales y se demuestran con una iteración que corrige con la aproximación lineal y converge porque es una contracción. Donde fallan aparecen los cruces, las cúspides, los pliegues y los polos de una parametrización. Si la derivada es invertible en un punto, la función también lo es cerca de ese punto.

## Pruébate

### Pruébate

- **¿En qué puntos de $x^2+y^2=1$ no se puede despejar $y$ en función de $x$?**
  Respuesta: En $(\pm1,0)$, donde $F_y=2y=0$ y la tangente es vertical.
- **¿Cuál es la pendiente de la curva de nivel de la sierra que pasa por $(1/2,1/2)$?**
  Respuesta: $-h_x/h_y=-(3/2)/(-1)=3/2$.
- **¿Por qué el teorema de la función implícita no se aplica al ocho de nivel 3 en el Paso?**
  Respuesta: Porque ahí $\nabla h=\mathbf0$: $h_x=h_y=0$, y la curva se cruza consigo misma.
- **¿Cuánto vale el determinante jacobiano de las polares y dónde se anula?**
  Respuesta: Vale $r$ y se anula en $r=0$, el origen.
- **Si $\det D\mathbf f\ne0$ en todo el plano, ¿es $\mathbf f$ inyectiva?**
  Respuesta: No necesariamente: $(e^x\cos y,e^x\sin y)$ tiene jacobiano $e^{2x}>0$ y es periódica en $y$.
- **¿Dónde deja de ser regular la parametrización de la esfera por $\theta$ y $\varphi$?**
  Respuesta: En los polos, donde $\mathbf r_\theta=\mathbf0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un espacio métrico completo y por qué el teorema del punto fijo de Banach falla en los racionales?
   Pista: busca «Banach fixed point theorem complete metric space counterexample».
2. ¿Qué dice el teorema de Hadamard sobre cuándo una función con jacobiano invertible en todas partes es inyectiva en todo $\mathbb R^n$?
   Pista: busca «Hadamard global inverse function theorem proper map».
3. ¿Qué es una variedad diferenciable y cómo la define el teorema de la función implícita como conjunto de nivel regular?
   Pista: busca «regular value theorem submanifold».
4. ¿Qué son el pliegue y la cúspide de Whitney y por qué son las únicas singularidades estables de una función del plano en el plano?
   Pista: busca «Whitney fold cusp stable singularities».
5. ¿Cómo resuelven los programas de robótica la cinemática inversa cerca de una singularidad, por ejemplo con mínimos cuadrados amortiguados?
   Pista: busca «damped least squares inverse kinematics singularity».

## Para saber más

### Para saber más

- [Implicit function theorem (Wikipedia)](https://en.wikipedia.org/wiki/Implicit_function_theorem) · enunciado, ejemplos y la historia del teorema, en inglés
- [Inverse function theorem (Wikipedia)](https://en.wikipedia.org/wiki/Inverse_function_theorem) · el teorema con la demostración por contracciones, en inglés
- [Banach fixed-point theorem (Wikipedia)](https://en.wikipedia.org/wiki/Banach_fixed-point_theorem) · el teorema del punto fijo, sus aplicaciones y su historia, en inglés
- [Folium of Descartes (Wikipedia)](https://en.wikipedia.org/wiki/Folium_of_Descartes) · la curva del capítulo, su parametrización y su asíntota, en inglés
- [matplotlib.pyplot.contour](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contour.html) · la función que dibuja curvas implícitas en la práctica, en inglés
