---
titulo: "Campos escalares: gráficas, curvas de nivel y continuidad"
curso: "Cálculo en varias variables"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Campos escalares: gráficas, curvas de nivel y continuidad

*La altura de la sierra de los Dos Cerros depende de dos números, cuánto al este y cuánto al norte. Esa función de dos variables se dibuja de dos maneras: como un relieve en el espacio o como un mapa con curvas de nivel, el mismo que usan los excursionistas. Este capítulo estudia las funciones de varias variables con valores reales: su dominio, su gráfica, sus curvas y superficies de nivel, y lo que significa que tengan límite en un punto. Ahí aparece la diferencia con una variable: a un punto del plano se llega por infinitos caminos, y una función puede acercarse a valores distintos por cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Funciones de varias variables: dominio y rango

En el [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), la caminante recorría el sendero del mirador y su altura dependía de un solo número, el tiempo. Ahora la pregunta es otra: ¿qué altura tiene la sierra en cada punto del mapa? La respuesta depende de dos números, $x$ (kilómetros al este de El Paso) e $y$ (kilómetros al norte), y es la función

$$
h(x,y)=4-(x^2-1)^2-y^2 ,\tag{2.1}
$$

con la altura en hectómetros. Funciones así aparecen en todas partes: la temperatura en cada punto de una habitación depende de tres coordenadas; el precio de una canasta, de las cantidades de cada producto; el error de un modelo de aprendizaje automático, de millones de parámetros.

> **Imagínalo así.** Un campo escalar es como un termómetro en cada punto de un lugar. No importa cuántas coordenadas haga falta para ubicar el punto, dos en un mapa o tres en una habitación: en cada punto hay un solo número. Un campo vectorial, que llega en el [capítulo 9](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html), tendría en cada punto una flecha, como una veleta.

**Definición 2.1** (campo escalar, dominio y rango). Un **campo escalar** (*scalar field*) es una función $f:D\to\mathbb R$ con $D\subseteq\mathbb R^n$; también se dice **función de $n$ variables**. Los puntos se escriben en negrita, $\mathbf x=(x_1,\dots,x_n)$, o con letras sueltas, $(x,y)$ o $(x,y,z)$. El **dominio** es $D$ y el **rango** (*range*) es el conjunto de valores $f(D)=\{f(\mathbf x):\mathbf x\in D\}$. Cuando se da solo una fórmula, se sobreentiende el **dominio natural**: todos los puntos donde la fórmula tiene sentido.

**Ejemplo 2.2** (tres dominios). **(a)** La sierra [(2.1)](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#eq:cv02-sierra) es un polinomio y está definida en todo $\mathbb R^2$. Su rango es $(-\infty,4]$: como $(x^2-1)^2\ge0$ e $y^2\ge0$, $h\le4$, con igualdad en las cumbres $(\pm1,0)$; sobre el eje $y$, $h(0,y)=3-y^2$ toma todos los valores de $(-\infty,3]$, y sobre el eje $x$, entre $x=0$ y $x=1$, $h(x,0)=4-(x^2-1)^2$ toma todos los de $[3,4]$. **(b)** $f(x,y)=\sqrt{1-x^2-y^2}$ pide $x^2+y^2\le1$: el dominio es el disco cerrado de radio 1, y el rango, $[0,1]$. **(c)** $g(x,y)=\sqrt{y-x^2}+\ln(4-x^2-y^2)$ pide $y\ge x^2$ por la raíz y $x^2+y^2<4$ por el logaritmo: la región sobre la parábola y dentro del círculo, con el borde de la parábola incluido y el arco del círculo excluido.

*Diagrama: **El dominio vive en el plano; el rango, en la recta.** A la izquierda, el disco cerrado, dominio de $\sqrt{1-x^2-y^2}$, que la función lleva al intervalo $[0,1]$. A la derecha, el dominio de $g$: el borde de la parábola, con línea continua, pertenece al dominio; el arco de la circunferencia, punteado, no.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-1))

La diferencia entre bordes incluidos y excluidos, que en una variable era la de $[a,b]$ y $(a,b)$, se vuelve importante en el plano: un borde puede ser una curva entera, y parte de él puede estar y parte no. La sección 4 le da nombre.

> **Laboratorio interactivo: Escribe una función y mira sombrearse su dominio en el plano, con los bordes incluidos o excluidos**
>
> Elige un ejemplo o escribe tu función con `x`, `y`, `+ - * / ^`, `sqrt`, `ln`, `exp`, `sin`, `cos`, `tan`, `asin` y `abs`. El laboratorio busca las condiciones que impone cada operación (raíz: $\ge0$; logaritmo: $>0$; denominador: $\ne0$), sombrea los puntos que las cumplen todas y dibuja cada borde continuo si está incluido o punteado si no. Toca un punto del plano para evaluar la función o ver qué condición falla.
>
> Elige un ejemplo o escribe tu propia función. Toca o haz clic en un punto del plano para evaluarla ahí. Línea continua: el borde está en el dominio; punteada: no está.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-3

## La gráfica como superficie y el mapa de curvas de nivel

Una función de una variable se dibuja con su gráfica en el plano. Con dos variables, la gráfica necesita tres dimensiones.

**Definición 2.3** (gráfica). La **gráfica** (*graph*) de $f:D\subseteq\mathbb R^n\to\mathbb R$ es el conjunto $\{(\mathbf x,f(\mathbf x)):\mathbf x\in D\}\subseteq\mathbb R^{n+1}$. Si $n=2$, es la superficie $z=f(x,y)$ en el espacio: sobre cada punto $(x,y)$ del dominio, a la altura $f(x,y)$.

La gráfica de la sierra es el relieve que se vería desde un avión: dos cumbres de 400 m, el Cerro Oeste sobre $(-1,0)$ y el Cerro Este sobre $(1,0)$, y entre ellas un collado de 300 m, El Paso, sobre el origen. Desde El Paso, el camino sube hacia el este y hacia el oeste y baja hacia el norte y hacia el sur, como una silla de montar.

*Diagrama: **La gráfica de $h$: la sierra en 3D.** La superficie $z=h(x,y)$ sobre el cuadrado $[-1{,}6;\,1{,}6]^2$, sombreada según su inclinación. Las alturas están en hectómetros y las distancias en kilómetros, así que la escala vertical está exagerada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-2))

Dibujar una superficie en el papel exige perspectiva, y lo que queda detrás se tapa. Los cartógrafos encontraron hace siglos otra manera: cortar el relieve con planos horizontales a alturas fijas y dibujar en el mapa las curvas de corte.

**Definición 2.4** (conjunto de nivel). Para $c\in\mathbb R$, el **conjunto de nivel** $c$ de $f$ es $L_c=\{\mathbf x\in D:f(\mathbf x)=c\}$. Si $n=2$ suele ser una curva, la **curva de nivel** (*level curve*, *contour line*); si $n=3$, una **superficie de nivel** (*level surface*). El conjunto de varias curvas de nivel dibujadas en el plano es el **mapa de curvas de nivel** (*contour map*).

La curva de nivel $c$ es la proyección sobre el piso del corte de la gráfica con el plano $z=c$. Un excursionista que camina por una curva de nivel no sube ni baja.

*Diagrama: **Cortar con planos horizontales y bajar los cortes al piso.** El relieve de la sierra en alambre, cortado a las alturas 2, 3 y 3,5. Los cortes, bajados al piso, forman el mapa de curvas de nivel: una curva grande para el nivel 2, el ocho para el 3 y dos óvalos para el 3,5.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-3))

En la sierra, la curva de nivel $c$ es $(x^2-1)^2+y^2=4-c$. Su forma se lee con un cambio de variable: con $u=x^2\ge0$, es la circunferencia $(u-1)^2+y^2=r^2$, de centro $(1,0)$ y radio $r=\sqrt{4-c}$, en el plano $(u,y)$, y cada punto con $u>0$ da dos puntos $x=\pm\sqrt u$ en el mapa.

- Si $c>4$, no hay puntos: nada sube más de 400 m.
- Si $c=4$, $r=0$ y quedan las dos cumbres, $(\pm1,0)$.
- Si $3<c<4$, $r<1$, la circunferencia queda entera en $u>0$, y cada cerro tiene su óvalo alrededor.
- Si $c=3$, $r=1$, la circunferencia toca $u=0$ y los dos óvalos se tocan en El Paso: la curva es un **ocho** que se cruza a sí mismo en el origen.
- Si $c<3$, $r>1$, solo un arco de la circunferencia tiene $u\ge0$, y en el mapa queda una sola curva cerrada que rodea a los dos cerros.

El ocho, $(x^2-1)^2+y^2=1$, es la frontera de la región donde la sierra supera los 300 m; el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html) calcula su área, $8\sqrt2/3\approx3{,}771$ km², y el [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html) explica por qué en el cruce no se puede despejar $y$ en función de $x$.

*Diagrama: **El mapa topográfico de la sierra.** Óvalos alrededor de cada cerro para los niveles 3,5 y 3,9, el ocho para el nivel 3 y curvas que rodean a los dos cerros por debajo. A la derecha, el perfil sobre el eje $x$: las líneas punteadas marcan dónde cruza cada nivel, y se juntan hacia los bordes, donde la ladera es más empinada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-4))

El mapa dice también qué tan empinado es el terreno. Sobre el eje $x$, del lado este, los niveles 3, 2, 1 y 0 se cruzan en $x=1{,}414$; $1{,}554$; $1{,}653$ y $1{,}732$. Entre niveles que difieren en 1 hm, la distancia horizontal se achica: 140 m, 99 m, 79 m. La pendiente media en cada tramo es el desnivel dividido entre esa distancia, y crece. **Donde las curvas de nivel se juntan, la superficie es empinada**; donde se separan, es suave. El [capítulo 4](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) convierte esa observación en un vector, el gradiente.

Otros dos relieves sirven de comparación. El cuenco $x^2+y^2$ tiene por curvas de nivel circunferencias de radio $\sqrt c$, que con niveles igualmente espaciados se juntan al alejarse del centro. La silla $x^2-y^2$ tiene hipérbolas, y su nivel 0 son las dos rectas $y=\pm x$ que se cruzan en el origen: el mismo dibujo de El Paso visto de cerca.

> **Laboratorio interactivo: Levanta el mapa de curvas de nivel hasta convertirlo en el relieve 3D, y al revés**
>
> Con «Levantar el mapa» en 0 ves el mapa desde arriba, con las curvas de colores (azul las bajas, naranja las altas). Al subirlo, cada curva sube a su altura, la vista se inclina y aparece la superficie. Elige el campo (la sierra, un cuenco, una silla o una campana) y el número de curvas, y gira la vista arrastrando con el ratón o con el dedo. La lectura da los niveles dibujados y qué forma tienen sus curvas.
>
> Con «Levantar el mapa» en 0 ves el mapa desde arriba; en 1, el relieve completo. Arrastra sobre la figura (o con el dedo) para girar. Fíjate dónde quedan juntas las curvas: ahí la superficie es empinada.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-1

### Práctica (en la terminal): Curvas de nivel y superficies con Matplotlib

Vas a dibujar con `contour` y `plot_surface` tres campos escalares del capítulo: la sierra, la silla y $xy/(x^2+y^2)$. Usa la carpeta `varias-variables` del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), con el entorno activado:

```
# Windows
cd $HOME\varias-variables
.venv\Scripts\activate

# macOS y Linux
cd ~/varias-variables
source .venv/bin/activate
```

1. Guarda este programa como `curvas_de_nivel.py` dentro de `varias-variables`.

```
"""Curvas de nivel (contour) y superficies (plot_surface) de tres campos escalares.

Uso: python curvas_de_nivel.py
"""
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(-2, 2, 401)
X, Y = np.meshgrid(x, x)

with np.errstate(invalid="ignore", divide="ignore"):
    campos = {
        "la sierra: 4 - (x^2 - 1)^2 - y^2": 4 - (X**2 - 1) ** 2 - Y**2,
        "la silla: x^2 - y^2": X**2 - Y**2,
        "xy / (x^2 + y^2)": X * Y / (X**2 + Y**2),
    }
niveles = {
    "la sierra: 4 - (x^2 - 1)^2 - y^2": [-4, -2, 0, 1, 2, 3, 3.5, 3.9],
    "la silla: x^2 - y^2": np.arange(-3.5, 4, 1),
    "xy / (x^2 + y^2)": np.linspace(-0.45, 0.45, 7),
}
alturas = {"la sierra: 4 - (x^2 - 1)^2 - y^2": (-4, 4), "la silla: x^2 - y^2": (-4, 4), "xy / (x^2 + y^2)": (-0.6, 0.6)}

fig = plt.figure(figsize=(13, 8))
for k, (nombre, Z) in enumerate(campos.items()):
    ax = fig.add_subplot(2, 3, k + 1)
    cs = ax.contour(X, Y, Z, levels=niveles[nombre], cmap="viridis")
    ax.clabel(cs, fontsize=8)
    ax.set_aspect("equal")
    ax.set_title(nombre)
    ax3 = fig.add_subplot(2, 3, k + 4, projection="3d")
    z0, z1 = alturas[nombre]
    ax3.plot_surface(X, Y, np.clip(Z, z0, z1), cmap="viridis", rstride=8, cstride=8, linewidth=0)
    ax3.set_zlim(z0, z1)

fig.tight_layout()
plt.savefig("curvas_de_nivel.png", dpi=110)

# Distancia entre curvas de nivel vecinas sobre el eje x, del lado este de la sierra
print("Sierra, eje x (y = 0), lado este:")
for c in [3.5, 3, 2, 1, 0, -2, -4]:
    xc = np.sqrt(1 + np.sqrt(4 - c))  # donde 4 - (x^2 - 1)^2 = c, con x > 1
    print(f"  nivel {c:5.1f}: x = {xc:.3f}")
plt.show()
```

2. Córrelo. Se abre una ventana con las seis gráficas (también quedan en `curvas_de_nivel.png`); en la vista 3D, arrastra para girar.

```
# Windows
python curvas_de_nivel.py

# macOS y Linux
python3 curvas_de_nivel.py
```

En esta máquina, la terminal mostró:

```
Sierra, eje x (y = 0), lado este:
  nivel   3.5: x = 1.307
  nivel   3.0: x = 1.414
  nivel   2.0: x = 1.554
  nivel   1.0: x = 1.653
  nivel   0.0: x = 1.732
  nivel  -2.0: x = 1.857
  nivel  -4.0: x = 1.957
```

**Qué observar:** donde las curvas de nivel están juntas, la superficie es empinada. En la sierra, las curvas se aprietan hacia los bordes del cuadrado y la superficie cae en picada; la tabla lo dice con números (de 3 a 2 hay 140 m, de 1 a 0 solo 79 m). En la silla, las hipérbolas se juntan lejos del origen. En $xy/(x^2+y^2)$ todas las curvas de nivel son rectas que llegan al origen, y la superficie se ve como un abanico retorcido con un pliegue en el centro: es el límite que no existe de la sección 6.

> **En la práctica.** **Los mapas de relieve salen de cuadrículas de alturas.** La misión SRTM (*Shuttle Radar Topography Mission*) del transbordador Endeavour midió con radar, en febrero de 2000, la altura de casi toda la tierra firme entre los 56° S y los 60° N. El resultado es un **modelo digital de elevación** (*digital elevation model*, DEM): una tabla de alturas sobre una cuadrícula de un segundo de arco, unos 30 m, es decir, el campo escalar $h(x,y)$ muestreado. Los **sistemas de información geográfica** (*geographic information systems*, SIG), las aplicaciones de excursionismo y `matplotlib.contour` dibujan las curvas de nivel recorriendo esa cuadrícula celda por celda y buscando dónde la altura cruza cada nivel, como el algoritmo de los cuadrados marchantes (*marching squares*). Los mapas del tiempo hacen lo mismo con otros campos escalares: las isobaras son curvas de nivel de la presión, y las isotermas, de la temperatura.

## Superficies de nivel en ℝ³

La gráfica de un campo de tres variables, $w=F(x,y,z)$, vive en $\mathbb R^4$ y no se puede dibujar. Sus conjuntos de nivel, en cambio, son superficies en el espacio. La temperatura de una habitación tiene **superficies isotermas**; la densidad de un tejido en una tomografía tiene superficies que separan hueso de músculo.

El campo $F(x,y,z)=x^2+y^2+z^2$, el cuadrado de la distancia al origen, tiene por superficies de nivel las esferas de radio $\sqrt c$ (con $c>0$), el origen solo (con $c=0$) o nada (con $c<0$). Más interesante es $F(x,y,z)=x^2+y^2-z^2$, cuyas superficies de nivel son tres de las cuádricas del [capítulo 7 de Geometría](https://aaramirez.github.io/mate-geometria/07-cuadricas.html):

- Con $c>0$, $x^2+y^2=c+z^2$: en cada altura $z$, una circunferencia de radio $\sqrt{c+z^2}\ge\sqrt c$. Es un **hiperboloide de una hoja** (*one-sheeted hyperboloid*), una sola pieza con una cintura de radio $\sqrt c$.
- Con $c=0$, $x^2+y^2=z^2$: el **cono** doble, con vértice en el origen.
- Con $c<0$, $z^2=x^2+y^2+|c|\ge|c|$: no hay puntos con $|z|<\sqrt{|c|}$, y la superficie se parte en dos piezas, un **hiperboloide de dos hojas** (*two-sheeted hyperboloid*).

Al bajar $c$ de positivo a negativo, la cintura se estrecha hasta cerrarse en el vértice del cono y luego la superficie se separa: el nivel $c=0$ es la frontera entre los dos comportamientos.

*Diagrama: **Superficies de nivel de $x^2+y^2-z^2$.** Con $c=-1$, dos hojas separadas; con $c=0$, el cono doble; con $c=1$, una hoja con cintura de radio 1. El cono es la superficie de transición.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-5))

> **Laboratorio interactivo: Mueve el valor c de x² + y² − z² = c y mira la superficie de nivel pasar de una hoja a dos atravesando el cono**
>
> Mueve $c$ entre $-2$ y $2$, o pulsa «Barrer c». La superficie se dibuja sombreada, y el cono de referencia, en alambre gris. Con «plano de corte» ves la circunferencia de radio $\sqrt{c+k^2}$ en que la superficie corta al plano $z=k$, o el aviso de que no lo toca. Gira la vista arrastrando con el ratón o con el dedo.
>
> Baja c despacio desde 2: la cintura del hiperboloide se estrecha, se cierra en el cono cuando c = 0 y se separa en dos hojas cuando c es negativo. Arrastra sobre la figura (o con el dedo) para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-4

Una superficie dada como gráfica, $z=f(x,y)$, también es una superficie de nivel: el nivel 0 del campo de tres variables $F(x,y,z)=z-f(x,y)$. Al revés no siempre: la esfera $x^2+y^2+z^2=1$ no es la gráfica de ninguna función de $(x,y)$, porque sobre cada punto del disco hay dos alturas. Cuándo una superficie de nivel es, cerca de un punto, una gráfica, lo responde el teorema de la función implícita del [capítulo 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html).

## Bolas, puntos interiores y frontera: lo necesario de la topología de ℝⁿ (el resto está en Topología)

Para hablar de límites hace falta decir qué significa «cerca». En $\mathbb R^n$ se usan la norma euclídea $\|\mathbf x\|$ y la distancia $\|\mathbf x-\mathbf y\|$ del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), que cumple la **desigualdad triangular** $\|\mathbf x-\mathbf z\|\le\|\mathbf x-\mathbf y\|+\|\mathbf y-\mathbf z\|$ (consecuencia de la desigualdad de Cauchy-Schwarz).

**Definición 2.5** (bola abierta). La **bola abierta** (*open ball*) de centro $\mathbf a\in\mathbb R^n$ y radio $r>0$ es $B(\mathbf a,r)=\{\mathbf x\in\mathbb R^n:\|\mathbf x-\mathbf a\|<r\}$. En $\mathbb R$ es el intervalo $(a-r,a+r)$; en $\mathbb R^2$, el disco sin su circunferencia; en $\mathbb R^3$, la esfera maciza sin su superficie. Con $\le$ en lugar de $<$ se obtiene la **bola cerrada**.

**Definición 2.6** (interior, frontera, abierto y cerrado). Sea $A\subseteq\mathbb R^n$. Un punto $\mathbf a$ es **interior** a $A$ si existe $r>0$ con $B(\mathbf a,r)\subseteq A$; es **exterior** si existe $r>0$ con $B(\mathbf a,r)$ fuera de $A$; y es de la **frontera** (*boundary*) de $A$ si toda bola $B(\mathbf a,r)$ contiene puntos de $A$ y puntos fuera de $A$. El conjunto $A$ es **abierto** (*open*) si todos sus puntos son interiores, y **cerrado** (*closed*) si contiene a todos los puntos de su frontera. Es **acotado** si cabe en alguna bola. Un punto $\mathbf a$ es **de acumulación** de $A$ si toda bola $B(\mathbf a,r)$ contiene puntos de $A$ distintos de $\mathbf a$.

*Diagrama: **Interior, frontera y exterior: mirar con una bola pequeña.** Alrededor del punto interior cabe una bola dentro de $D$; la de un punto de la frontera, por pequeña que sea, tiene puntos de $D$ y de fuera; la del punto exterior no toca a $D$. El conjunto tiene parte del borde (línea continua) y parte no (punteada): no es abierto ni cerrado. A la derecha, la bola abierta $B(\mathbf a,r)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-6))

**Proposición 2.7** (la bola abierta es un conjunto abierto). Toda bola abierta $B(\mathbf a,r)$ es un conjunto abierto.

La idea: un punto de la bola tiene un margen hasta el borde, $r-\|\mathbf x-\mathbf a\|$, y una bola de ese radio cabe dentro.

**Demostración · [Proposición 2.7](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-bola-abierta).** Sea $\mathbf x\in B(\mathbf a,r)$ y $\rho=r-\|\mathbf x-\mathbf a\|>0$. Si $\mathbf y\in B(\mathbf x,\rho)$, por la desigualdad triangular $\|\mathbf y-\mathbf a\|\le\|\mathbf y-\mathbf x\|+\|\mathbf x-\mathbf a\|<\rho+\|\mathbf x-\mathbf a\|=r$, así que $\mathbf y\in B(\mathbf a,r)$. Luego $B(\mathbf x,\rho)\subseteq B(\mathbf a,r)$ y $\mathbf x$ es interior. $\blacksquare$

∎

Con estas definiciones, el disco cerrado del ejemplo (b) es cerrado y acotado; el semiplano $\{y>0\}$ es abierto y no acotado; y el dominio de $g$ del ejemplo (c) no es abierto (los puntos de la parábola no son interiores) ni cerrado (los del arco son de su frontera y no le pertenecen). Hay conjuntos abiertos y cerrados a la vez: $\mathbb R^n$ entero y el vacío.

Por las desigualdades del [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html), $|x_k|\le\|\mathbf x\|\le|x_1|+\dots+|x_n|$, toda bola contiene un cuadrado con el mismo centro y todo cuadrado contiene una bola. Por eso da lo mismo definir «abierto» con bolas o con cuadrados: las nociones de límite y continuidad no dependen de esa elección. Los conjuntos cerrados y acotados de $\mathbb R^n$ son los **compactos** del teorema de Heine-Borel, que está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html). La teoría general de abiertos, cerrados y continuidad, sin norma, es de [Topología](https://aaramirez.github.io/mate-topologia/temario.html).

## Límite a lo largo de una curva y límite en un punto

En una variable, a un punto de la recta se llega por dos lados, y el límite existe si los dos límites laterales coinciden. En el plano hay infinitos caminos: rectas en todas las direcciones, parábolas, espirales. Para que el límite exista, todos tienen que llevar al mismo valor.

**Definición 2.8** (límite de un campo escalar). Sea $f:D\subseteq\mathbb R^n\to\mathbb R$ y $\mathbf a$ un punto de acumulación de $D$. Se dice que $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=L$ si para todo $\varepsilon>0$ existe $\delta>0$ tal que

$$
\begin{gathered}\mathbf x\in D,\ 0<\|\mathbf x-\mathbf a\|<\delta\\\Longrightarrow\ |f(\mathbf x)-L|<\varepsilon .\end{gathered}\tag{2.2}
$$

La condición $0<\|\mathbf x-\mathbf a\|$ dice que el valor en $\mathbf a$ no cuenta, y $\delta$ es el radio de una bola agujereada alrededor de $\mathbf a$. Como en una variable, el límite, si existe, es único, y valen el álgebra de límites (suma, producto, cociente con límite del denominador distinto de cero) y el teorema del sándwich, con las mismas demostraciones del [curso de Cálculo](https://aaramirez.github.io/mate-calculo/02-limites.html) cambiando $|x-a|$ por $\|\mathbf x-\mathbf a\|$.

**Definición 2.9** (límite a lo largo de una curva). Sea $\mathbf r:I\to D$ una curva con $\mathbf r(t)\to\mathbf a$ cuando $t\to t_0$ y $\mathbf r(t)\ne\mathbf a$ para $t\ne t_0$. El **límite de $f$ a lo largo de $\mathbf r$** es $\lim_{t\to t_0}f(\mathbf r(t))$, un límite de una función de una variable.

**Teorema 2.10** (el límite se hereda a todos los caminos). Si $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=L$, entonces $\lim_{t\to t_0}f(\mathbf r(t))=L$ para toda curva $\mathbf r$ como en [Definición 2.9](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-limite-curva).

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-caminos).** Dado $\varepsilon>0$, sea $\delta$ el de [(2.2)](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#eq:cv02-limite). Como $\mathbf r(t)\to\mathbf a$, existe $\eta>0$ tal que $0<|t-t_0|<\eta$ implica $\|\mathbf r(t)-\mathbf a\|<\delta$, y además $\mathbf r(t)\ne\mathbf a$ y $\mathbf r(t)\in D$. Entonces $0<\|\mathbf r(t)-\mathbf a\|<\delta$ y, por [(2.2)](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#eq:cv02-limite), $|f(\mathbf r(t))-L|<\varepsilon$. $\blacksquare$

∎

**Corolario 2.11** (criterio de los dos caminos). Si hay dos curvas que llegan a $\mathbf a$ a lo largo de las cuales $f$ tiene límites distintos, o una a lo largo de la cual $f$ no tiene límite, entonces $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)$ no existe.

*Diagrama: **En el plano hay infinitos caminos para llegar a un punto.** Rectas en varias direcciones, parábolas tangentes a un eje, una parábola de eje horizontal y una espiral, todas hacia el origen. A la derecha, la lógica del teorema: dos caminos con límites distintos prueban que no hay límite; muchos caminos con el mismo valor no prueban que lo haya.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-7))

El corolario sirve para **negar** un límite. Para **probarlo** hace falta controlar todos los puntos cercanos a la vez, y la herramienta más común son las coordenadas polares alrededor de $\mathbf a$: si $|f(\mathbf a+r(\cos\theta,\sin\theta))-L|\le g(r)$ para todo ángulo $\theta$, con $g(r)\to0$ cuando $r\to0^+$, el límite es $L$, porque la cota no depende de la dirección.

**Ejemplo 2.12** (un límite que sí existe). Sea $f(x,y)=\dfrac{x^2y}{x^2+y^2}$. En polares, $f=\dfrac{r^3\cos^2\theta\sin\theta}{r^2}=r\cos^2\theta\sin\theta$, y $|f|\le r$. Dado $\varepsilon$, basta $\delta=\varepsilon$: si $0<\sqrt{x^2+y^2}<\varepsilon$, entonces $|f(x,y)|<\varepsilon$. El límite en el origen es 0. La cota también se obtiene sin polares: $x^2\le x^2+y^2$, así que $|f|\le|y|\le\|(x,y)\|$.

## Un límite que cambia con la dirección: xy/(x² + y²)

Sea $f(x,y)=\dfrac{xy}{x^2+y^2}$ para $(x,y)\ne(0,0)$. Sobre los ejes vale 0: $f(x,0)=0$ y $f(0,y)=0$. Sobre la recta $y=mx$, con $x\ne0$,

$$
f(x,mx)=\frac{mx^2}{x^2+m^2x^2}=\frac{m}{1+m^2},\tag{2.3}
$$

un valor que depende de la pendiente: $1/2$ sobre $y=x$, $-1/2$ sobre $y=-x$, $2/5$ sobre $y=2x$. Por el criterio de los dos caminos, el límite en el origen no existe. En polares se ve mejor: $f=\cos\theta\sin\theta=\tfrac12\sin2\theta$, que no depende de $r$. La función es constante sobre cada recta que sale del origen, y sus curvas de nivel son esas rectas.

*Diagrama: **$xy/(x^2+y^2)$: cada recta llega al origen con su propio valor.** A la izquierda, las curvas de nivel, que son rectas por el origen, en naranja donde la función es positiva y en azul donde es negativa. A la derecha, el valor sobre la recta de ángulo $\theta$, $\tfrac12\sin2\theta$, entre $-\tfrac12$ y $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-8))

Esta función también enseña que la continuidad en cada variable por separado no basta. Si se define $f(0,0)=0$, la función $x\mapsto f(x,0)=0$ es continua, y lo mismo $y\mapsto f(0,y)=0$, pero $f$ no es continua en el origen, porque ni siquiera tiene límite ahí. Mirar solo en las direcciones de los ejes es mirar dos de los infinitos caminos.

Un ejemplo más sutil muestra que tampoco bastan todas las rectas. Sea, fuera del origen,

$$
f(x,y)=\frac{xy^2}{x^2+y^4}.\tag{2.4}
$$

Sobre el eje $y$ vale 0, y sobre la recta $y=mx$, $f(x,mx)=\dfrac{m^2x}{1+m^4x^2}\to0$ cuando $x\to0$: todas las rectas dan 0. Pero sobre la parábola $x=y^2$,

$$
f(y^2,y)=\frac{y^4}{y^4+y^4}=\frac12
$$

para todo $y\ne0$. El límite no existe. Más en general, sobre $x=ky^2$ la función vale $k/(1+k^2)$: las curvas de nivel son parábolas tangentes al eje $y$ en el origen, que se cuelan entre todas las rectas.

*Diagrama: **$xy^2/(x^2+y^4)$: todas las rectas dan 0, la parábola da $\tfrac12$.** A la izquierda, en gris, rectas por el origen, y en color, curvas de nivel $x=ky^2$; sobre $x=y^2$ la función vale $\tfrac12$ en todos los puntos. A la derecha, el valor contra la distancia al origen: por la recta $y=x$ baja a 0; por la parábola se queda en $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-9))

> **Laboratorio interactivo: Acércate al origen por rectas y parábolas en xy²/(x² + y⁴) y mira el límite cambiar según el camino**
>
> Elige el camino (una recta $y=mx$, el eje $y$ o una parábola $x=ky^2$) y mueve «Acercarse al origen» o pulsa «Acercarse». A la izquierda, el mapa de colores de la función con el camino encima; a la derecha, el valor a lo largo del camino y, punteado en verde, su límite. Todas las rectas terminan en 0; la parábola $x=ky^2$ se queda en $k/(1+k^2)$.
>
> Prueba varias rectas: todas terminan en 0. Luego elige la parábola x = y² (o mueve k): el valor se queda en k/(1 + k²) hasta el final. Fíjate en el mapa: las franjas de color tienen forma de parábola, no de recta.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-2

La moraleja es la del teorema de la sección anterior: ninguna familia de caminos, por grande que sea, prueba que un límite existe. Las rectas son infinitas, y aun así una parábola las burla. Probar exige una cota que valga para todos los puntos cercanos a la vez.

*Diagrama: **¿Existe el límite? Un procedimiento.** Si $f$ es continua en el punto, el límite es el valor. Si no, se prueban caminos: dos valores distintos bastan para negar el límite. Si todos dan lo mismo, hay que buscar una cota que dependa solo de la distancia al punto. A la derecha, los tres ejemplos del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-diagrama-10))

## Continuidad, límites iterados y continuidad uniforme

**Definición 2.13** (continuidad). Un campo $f:D\to\mathbb R$ es **continuo** en $\mathbf a\in D$ si para todo $\varepsilon>0$ existe $\delta>0$ con $|f(\mathbf x)-f(\mathbf a)|<\varepsilon$ para todo $\mathbf x\in D$ con $\|\mathbf x-\mathbf a\|<\delta$. Si $\mathbf a$ es de acumulación de $D$, equivale a $\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=f(\mathbf a)$. Es continuo en $D$ si lo es en cada punto.

Las proyecciones $\mathbf x\mapsto x_k$ son continuas, porque $|x_k-a_k|\le\|\mathbf x-\mathbf a\|$ (basta $\delta=\varepsilon$). Por el álgebra de límites, sumas, productos y cocientes de continuas son continuos (los cocientes, donde el denominador no se anula). Así, todo polinomio en $x_1,\dots,x_n$ es continuo en $\mathbb R^n$, en particular la sierra, y toda función racional lo es en su dominio. La composición de un campo continuo con una función continua de una variable ($e^{-x^2-y^2}$, $\sqrt{1-x^2-y^2}$) es continua, y también la composición con una curva continua, $t\mapsto f(\mathbf r(t))$, como la altura a lo largo del sendero del capítulo 1.

**Proposición 2.14** (desigualdades estrictas dan abiertos). Si $g:\mathbb R^n\to\mathbb R$ es continua, el conjunto $\{\mathbf x:g(\mathbf x)>0\}$ es abierto y el conjunto $\{\mathbf x:g(\mathbf x)\ge0\}$ es cerrado.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-abiertos).** Si $g(\mathbf a)>0$, se toma $\varepsilon=g(\mathbf a)$ en la definición de continuidad: existe $\delta$ con $|g(\mathbf x)-g(\mathbf a)|<g(\mathbf a)$ si $\|\mathbf x-\mathbf a\|<\delta$, y entonces $g(\mathbf x)>0$. Así $B(\mathbf a,\delta)$ queda dentro del conjunto, y $\mathbf a$ es interior. Para el segundo: el mismo argumento muestra que $\{g<0\}$ es abierto, así que ningún punto con $g<0$ es de la frontera de $\{g\ge0\}$ (tiene una bola entera fuera). Todo punto de esa frontera cumple $g\ge0$ y pertenece al conjunto. $\blacksquare$

∎

Eso justifica lo que hace el laboratorio del dominio: las condiciones estrictas ($\ln$, denominadores) dan bordes excluidos, y las condiciones con igual (raíces) dan bordes incluidos. La continuidad en conjuntos cerrados y acotados tiene una consecuencia que el [capítulo 5](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) usa para buscar extremos.

**Teorema 2.15** (Weierstrass: máximo y mínimo en un compacto). Si $K\subseteq\mathbb R^n$ es cerrado y acotado y $f:K\to\mathbb R$ es continua, $f$ alcanza en $K$ un valor máximo y un valor mínimo.

La demostración usa la compacidad de $K$ y está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html). En la ventana del mapa, $[-2,2]^2$, la sierra alcanza su máximo 4 en las cumbres y su mínimo $h(\pm2,\pm2)=-9$ en las esquinas. En el plano entero, en cambio, $h$ no tiene mínimo: $\mathbb R^2$ no es acotado.

**Límites iterados.** Otra tentación es calcular el límite doble en dos pasos de una variable: primero $x\to0$ con $y$ fijo y después $y\to0$. Eso da un **límite iterado** (*iterated limit*), $\lim_{y\to0}\bigl(\lim_{x\to0}f(x,y)\bigr)$, que en general es otra cosa.

**Ejemplo 2.16** (dos órdenes, dos resultados). Sea $f(x,y)=\dfrac{x^2-y^2}{x^2+y^2}$. Con $y\ne0$ fijo, $\lim_{x\to0}f(x,y)=\dfrac{-y^2}{y^2}=-1$, y luego $\lim_{y\to0}(-1)=-1$. En el otro orden, con $x\ne0$ fijo, $\lim_{y\to0}f(x,y)=\dfrac{x^2}{x^2}=1$, y luego $\lim_{x\to0}1=1$. Los dos límites iterados existen y son distintos, y el límite doble no existe: sobre la recta $y=mx$, $f=\dfrac{1-m^2}{1+m^2}$, que vale 1 en el eje $x$, $-1$ en el eje $y$ y 0 en la diagonal.

> **Laboratorio interactivo: Límites iterados paso a paso en (x² − y²)/(x² + y²): primero en x y luego en y, y al revés, y mira dar 1 y −1**
>
> Elige el orden. Con «Valor fijo» eliges la recta horizontal (o vertical) por la que se hace el primer límite, y con «La variable que se mueve» acercas el punto al eje. A la derecha, la gráfica de la función sobre esa recta: siempre termina en $-1$ en el primer orden y en $1$ en el segundo. «Paso a paso» recorre los dos órdenes con varios valores fijos; «Ir por la diagonal» muestra un tercer valor, 0.
>
> Fija y y acerca x a 0: la gráfica de la derecha termina en −1 para cualquier y fijo. Cambia el orden: ahora termina en 1. «Paso a paso» recorre los dos límites con varios valores fijos.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#02-lab-5

**Teorema 2.17** (si existe el límite doble, los iterados que existen coinciden con él). Si $\lim_{(x,y)\to(0,0)}f(x,y)=L$ y, para cada $y\ne0$ cercano a 0, existe $g(y)=\lim_{x\to0}f(x,y)$, entonces $\lim_{y\to0}g(y)=L$.

**Demostración · [Teorema 2.17](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-iterado).** Dado $\varepsilon>0$, sea $\delta$ tal que $|f(x,y)-L|<\varepsilon$ si $0<\|(x,y)\|<\delta$. Fijo $y$ con $0<|y|<\delta/2$, para todo $x$ con $|x|<\delta/2$ se tiene $0<\|(x,y)\|<\delta$ y $|f(x,y)-L|<\varepsilon$. Haciendo $x\to0$, la desigualdad no estricta se conserva en el límite: $|g(y)-L|\le\varepsilon$. Como vale para todo $y$ con $0<|y|<\delta/2$, $g(y)\to L$. $\blacksquare$

∎

El teorema explica el ejemplo: si hubiera límite doble, los dos iterados tendrían que valer lo mismo. Los recíprocos fallan. En $xy/(x^2+y^2)$ los dos iterados valen 0 y no hay límite doble. Y en $f(x,y)=x\sin(1/y)$ (con $f(x,0)=0$) hay límite doble, porque $|f|\le|x|\to0$, pero para $x\ne0$ fijo, $\lim_{y\to0}x\sin(1/y)$ no existe, así que uno de los iterados ni siquiera está definido.

**Continuidad uniforme.** En la definición de continuidad, el $\delta$ puede depender del punto $\mathbf a$. Si un mismo $\delta$ sirve para todos los puntos, la continuidad es **uniforme** (*uniform continuity*): para todo $\varepsilon>0$ existe $\delta>0$ tal que $\|\mathbf x-\mathbf y\|<\delta$ implica $|f(\mathbf x)-f(\mathbf y)|<\varepsilon$, para todo par de puntos $\mathbf x,\mathbf y\in D$. El campo $f(x,y)=1/(x^2+y^2)$ es continuo en el disco agujereado $0<x^2+y^2<1$ pero no uniformemente: los puntos $(t,0)$ y $(t/2,0)$ están a distancia $t/2$, que tiende a 0, y sus valores difieren en $3/t^2$, que crece sin cota.

El **teorema de Heine-Cantor** dice que una función continua en un conjunto cerrado y acotado es uniformemente continua; su demostración, para cualquier espacio métrico, está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html). Ya se usó en el [capítulo 1](https://aaramirez.github.io/mate-calculo-varias-variables/01-curvas-parametricas.html) para la fórmula de la longitud, y vuelve en el [capítulo 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html), al integrar funciones continuas en un rectángulo.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Encuentra el dominio y el rango de **(a)** $f(x,y)=\ln(x^2+y^2-1)$ y **(b)** $g(x,y)=\sqrt{x-y}$. Di si cada dominio es abierto, cerrado o ninguno de los dos.

**Pista.** Logaritmo: argumento $>0$. Raíz: argumento $\ge0$. Usa [Proposición 2.14](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-abiertos).

**Solución.** (a) $x^2+y^2>1$, el exterior del círculo unidad, abierto; el rango es $\mathbb R$, porque $x^2+y^2-1$ toma todos los valores positivos. (b) $x\ge y$, el semiplano bajo la recta $y=x$ con la recta incluida, cerrado; el rango es $[0,\infty)$.

**Ejercicio 2.2** ★☆☆. Describe las curvas de nivel de $f(x,y)=y-x^2$ y de $g(x,y)=x^2+4y^2$, y dibuja tres de cada una.

**Pista.** Despeja: $y=x^2+c$; $x^2+4y^2=c$.

**Solución.** Las de $f$ son las parábolas $y=x^2+c$, todas trasladadas verticalmente de la misma. Las de $g$ son elipses $\dfrac{x^2}{c}+\dfrac{y^2}{c/4}=1$ con semiejes $\sqrt c$ y $\sqrt c/2$ si $c>0$, el origen si $c=0$ y nada si $c<0$.

**Ejercicio 2.3** ★☆☆. Calcula $\displaystyle\lim_{(x,y)\to(1,2)}\frac{x^2y+3}{x+y}$ y justifica cada paso.

**Pista.** Es un cociente de polinomios con denominador distinto de cero en $(1,2)$.

**Solución.** El numerador y el denominador son polinomios, continuos en $\mathbb R^2$, y el denominador vale $3\ne0$ en $(1,2)$. El cociente es continuo ahí y el límite es el valor: $\dfrac{1\cdot2+3}{3}=\dfrac53$.

**Ejercicio 2.4** ★★☆. Demuestra que $\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^2y^2}{x^2+y^2}=0$ y que $\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^2-y^2}{x^2+y^2}$ no existe.

**Pista.** Para el primero, polares o $y^2\le x^2+y^2$. Para el segundo, rectas $y=mx$.

**Solución.** En polares, $\dfrac{x^2y^2}{x^2+y^2}=r^2\cos^2\theta\sin^2\theta\le r^2\to0$. En el segundo, sobre $y=mx$ vale $\dfrac{1-m^2}{1+m^2}$: 1 con $m=0$ y 0 con $m=1$. Dos caminos, dos valores: no hay límite.

**Ejercicio 2.5** ★★☆. Sea $A=\{(x,y):0<x\le1\}$. Encuentra su frontera y decide si es abierto o cerrado.

**Pista.** Mira los puntos con $x=0$ y con $x=1$.

**Solución.** La frontera son las dos rectas $x=0$ y $x=1$: toda bola centrada en ellas tiene puntos de $A$ y de fuera. $A$ no es abierto, porque los puntos con $x=1$ están en $A$ y no son interiores; no es cerrado, porque los puntos con $x=0$ son de la frontera y no están en $A$.

**Ejercicio 2.6** ★★☆. Sea $f(x,y)=x\sin(1/y)$ si $y\ne0$ y $f(x,0)=0$. Calcula el límite doble en el origen y los dos límites iterados, si existen.

**Pista.** $|\sin|\le1$. Para $x\ne0$ fijo, ¿qué hace $\sin(1/y)$ cuando $y\to0$?

**Solución.** $|f(x,y)|\le|x|\le\|(x,y)\|$, así que el límite doble es 0. Primero $x\to0$ con $y\ne0$ fijo: $x\sin(1/y)\to0$, y luego $y\to0$ da 0, que coincide con el límite doble, como dice [Teorema 2.17](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html#cv02-iterado). Primero $y\to0$ con $x\ne0$ fijo: $x\sin(1/y)$ oscila entre $-|x|$ y $|x|$ y no tiene límite; ese iterado no existe.

**Ejercicio 2.7** ★★☆. ¿Para qué valores de $c$ es vacía la superficie de nivel $x^2+y^2-z^2=c$ cortada con el plano $z=1$? ¿Y con el plano $z=0$?

**Pista.** El corte con $z=k$ es $x^2+y^2=c+k^2$.

**Solución.** Con $z=1$ el corte es $x^2+y^2=c+1$, vacío si $c<-1$. Con $z=0$ es $x^2+y^2=c$, vacío si $c<0$: es el hueco entre las dos hojas del hiperboloide.

**Ejercicio 2.8** ★★★. ¿Para qué valores de $\alpha>0$ existe $\displaystyle\lim_{(x,y)\to(0,0)}\frac{|x|^\alpha\,|y|}{x^2+y^2}$?

**Pista.** En polares, la expresión es $r^{\alpha-1}|\cos\theta|^\alpha|\sin\theta|$. Separa los casos $\alpha>1$, $\alpha=1$ y $\alpha<1$.

**Solución.** Si $\alpha>1$, la expresión está acotada por $r^{\alpha-1}\to0$, y el límite es 0. Si $\alpha=1$, vale $|\cos\theta\sin\theta|$, que depende de la dirección (0 en los ejes, $\tfrac12$ en la diagonal): no hay límite. Si $\alpha<1$, sobre la diagonal $y=x$ vale $\tfrac12|x|^{\alpha-1}$, que crece sin cota: no hay límite. Existe solo para $\alpha>1$.

**Ejercicio 2.9** ★★★. Demuestra que $f(x,y)=\sqrt{|xy|}$ es uniformemente continua en el cuadrado $[-2,2]^2$ pero no en $\mathbb R^2$.

**Pista.** En el cuadrado, Heine-Cantor. En el plano, compara $(n,0)$ con $(n,1/n)$.

**Solución.** $f$ es continua (composición de continuas) y el cuadrado es cerrado y acotado, así que por el teorema de Heine-Cantor es uniformemente continua ahí. En $\mathbb R^2$, los puntos $(n,0)$ y $(n,1/n)$ están a distancia $1/n$, que tiende a 0, y $f(n,1/n)-f(n,0)=1$. Con $\varepsilon=1/2$ ningún $\delta$ sirve: siempre hay un par de puntos más cercanos que $\delta$ con valores que difieren en 1.

## Con la IA

### Prompt para la IA: Busca el camino que rompe el límite

```
Dame cinco funciones de dos variables definidas fuera del origen, unas con límite en el origen y otras sin él, sin decirme cuáles. Para cada una, yo propondré un camino o una cota. Si digo que el límite no existe, pídeme los dos caminos; si digo que existe, pídeme la cota y revisa que no dependa de la dirección.
```

### Prompt para la IA: Lee un mapa topográfico conmigo

```
Describe con palabras un mapa de curvas de nivel inventado, con dos cumbres, un collado y un valle, dando los niveles y por dónde pasan las curvas. Hazme preguntas: dónde está el punto más alto, por dónde subiría con menos pendiente, dónde hay un punto de silla. Corrígeme usando solo lo que dice el mapa.
```

## La idea clave

Un campo escalar asigna un número a cada punto de una región de $\mathbb R^n$. Con dos variables se ve como una superficie o como un mapa de curvas de nivel, que se juntan donde el relieve es empinado; con tres, sus superficies de nivel dibujan cuádricas y otras superficies. Las bolas abiertas dan sentido a «cerca», y con ellas se definen los puntos interiores y de frontera, los conjuntos abiertos y cerrados y el límite. El límite exige el mismo valor por todos los caminos: dos caminos distintos bastan para negarlo, y para probarlo hace falta una cota que no dependa de la dirección. En varias variables hay infinitos caminos para acercarse a un punto, y el límite tiene que dar lo mismo por todos.

## Pruébate

### Pruébate

- **¿Qué forma tiene la curva de nivel 3 de la sierra y dónde se cruza?**
  Respuesta: Es un ocho, $(x^2-1)^2+y^2=1$, que se cruza en El Paso, el origen.
- **Si dos curvas de nivel vecinas están muy juntas en el mapa, ¿qué dice eso del terreno?**
  Respuesta: Que es empinado: el mismo desnivel ocurre en poca distancia horizontal.
- **¿Por qué el dominio de $\sqrt{y-x^2}+\ln(4-x^2-y^2)$ no es abierto ni cerrado?**
  Respuesta: Contiene el borde de la parábola (no todos sus puntos son interiores) y no contiene el arco de la circunferencia (no contiene toda su frontera).
- **¿Qué valor tiene $xy/(x^2+y^2)$ sobre la recta $y=2x$?**
  Respuesta: $2/5$, que es $m/(1+m^2)$ con $m=2$.
- **¿Basta que todas las rectas por el origen den el mismo límite?**
  Respuesta: No: en $xy^2/(x^2+y^4)$ todas dan 0 y la parábola $x=y^2$ da $\tfrac12$.
- **¿Qué superficie es $x^2+y^2-z^2=-1$?**
  Respuesta: Un hiperboloide de dos hojas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un segundo de arco y por qué la resolución de los modelos de elevación como el SRTM se da en segundos de arco y no en metros?
   Pista: busca «arc-second DEM resolution latitude».
2. ¿Por qué en $\mathbb R^n$ todas las normas definen los mismos conjuntos abiertos, y qué falla en dimensión infinita?
   Pista: busca «equivalence of norms finite dimensional proof».
3. ¿Qué es un espacio métrico y cuáles de las definiciones de este capítulo (bola, abierto, límite) se pueden copiar tal cual?
   Pista: busca «metric space open ball topology».
4. ¿Cómo funciona el algoritmo *marching cubes* para dibujar superficies de nivel en imágenes médicas, y por qué estuvo patentado?
   Pista: busca «marching cubes Lorensen Cline 1987 patent».
5. ¿Por qué en los mapas del tiempo el viento sopla casi paralelo a las isobaras y no de la alta a la baja presión?
   Pista: busca «geostrophic wind isobars Coriolis».

## Para saber más

### Para saber más

- [Functions of several variables (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/MultiVrbleFcns.aspx) · dominios, curvas y superficies de nivel con ejemplos, en inglés
- [Limits (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcIII/Limits.aspx) · límites en varias variables y el método de los caminos, en inglés
- [matplotlib.pyplot.contour](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contour.html) · la función de la práctica, con sus opciones, en inglés
- [3D surface (Matplotlib)](https://matplotlib.org/stable/gallery/mplot3d/surface3d.html) · el ejemplo oficial de plot_surface, en inglés
- [Shuttle Radar Topography Mission (Wikipedia)](https://en.wikipedia.org/wiki/Shuttle_Radar_Topography_Mission) · la misión que midió el relieve de casi toda la Tierra, en inglés
- [OpenTopography](https://www.opentopography.org/) · modelos digitales de elevación públicos para descargar y visualizar, en inglés
