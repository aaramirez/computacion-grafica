---
titulo: "Curvas, superficies y mallas"
curso: "Computación gráfica"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Curvas, superficies y mallas

*La tetera del curso tiene 2.256 triángulos y, sin embargo, nació de solo 290 puntos de control. No se dibujó triángulo por triángulo: se describió con 32 parches de Bézier y se teseló (se partió en triángulos) al tamaño que hiciera falta. Este capítulo explica cómo unos pocos puntos y una regla de interpolación describen una forma suave completa, cómo se evalúa una curva con tres mezclas seguidas, cómo se guarda una malla para poder recorrerla y subdividirla, y cómo una función que solo dice «a qué distancia está el objeto más cercano» alcanza para dibujar una escena sin un solo triángulo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html.

El material de Computación está en proceso de curado: puede tener errores.

## Curvas paramétricas y continuidad

Hasta aquí el renderizador solo ha dibujado **triángulos**. Pero un triángulo es una forma brusca: para aproximar el pico de la tetera con triángulos planos hacen falta cientos, y si el lector se acerca, las aristas se ven. Un artista o un ingeniero que diseña una carrocería no piensa en triángulos; piensa en **curvas**, y deja que la computadora las parta en triángulos solo en el último momento, al nivel de detalle que pida la cámara.

> **Imagínalo así.** Antes de las computadoras, los constructores de barcos dibujaban el casco con una tira larga y flexible de madera llamada *spline*, sujeta en unos pocos puntos con pesas. La tira se curvaba sola, de la forma más suave posible entre las pesas. Mover una pesa cambiaba la curva cerca de ella. En computación gráfica pasa lo mismo: unos pocos puntos de control, la «pesa», y una regla que dibuja la curva suave que pasa cerca.

Una **curva paramétrica** (*parametric curve*) no es una ecuación $y = f(x)$, sino una función que, para cada valor de un parámetro $t$ entre 0 y 1, entrega un punto: $C(t) = (x(t),\ y(t))$. Se puede imaginar a $t$ como el tiempo: un punto que recorre la curva. Así se describen curvas que se cierran sobre sí mismas, que vuelven atrás o que viven en 3D sin cambiar de fórmula (solo se agrega $z(t)$). La derivada $C'(t)$ es la **tangente** (*tangent*), la dirección y la rapidez con que se recorre la curva.

Cuando se unen dos tramos de curva, importa qué tan suave es la unión. Hay dos familias de medidas:

- **Continuidad paramétrica** $C^n$ (*parametric continuity*): los dos tramos tienen el mismo punto, y la misma derivada primera hasta la $n$-ésima en la unión. $C^0$ solo exige que se toquen; $C^1$, que tengan la misma tangente (dirección y rapidez); $C^2$, que además coincida la segunda derivada.
- **Continuidad geométrica** $G^n$ (*geometric continuity*): lo mismo pero salvo reparametrización. $G^1$ pide que la tangente tenga la misma dirección aunque la rapidez sea otra: la curva no tiene esquina, aunque el «tiempo» corra a distinta velocidad a cada lado.

*Diagrama: **Cuatro maneras de unir dos curvas de Bézier cúbicas.** El punto rosado es la unión; las flechas, la derivada a cada lado; los círculos punteados, el círculo que mejor se pega a la curva (el círculo osculador, *osculating circle*, de radio $1/\kappa$, con $\kappa$ la curvatura). $C^0$: hay una esquina. $G^1$: misma dirección, otra rapidez. $C^1$: misma tangente, pero los círculos tienen radio 1,7 y 6,6: la curvatura salta. $C^2$: misma curvatura, un solo círculo.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-1))

¿Por qué importa? Porque el ojo ve la continuidad. Una unión $C^0$ se ve como una esquina. Una $C^1$ se ve suave, pero si el tramo de la derecha es mucho más plano que el de la izquierda, un reflejo brillante en la superficie «salta» al cruzar la unión: la **curvatura** (*curvature*) cambia de golpe. Para el sombreado del capítulo 6, la normal depende de la tangente; para los reflejos de los capítulos 10 y 11, de la segunda derivada. En el diseño de automóviles se exige $C^2$ o más. En una trayectoria de cámara, $C^1$ evita tirones de velocidad ([capítulo 13](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html)).

Hay una pregunta práctica: ¿qué tipo de función $x(t)$ se usa? Los polinomios son baratos de evaluar y de derivar. Con grado 1 solo hay rectas; con grado 2 no se puede tener un punto de inflexión (donde la curva cambia de lado), y con grado 3 sí, y alcanza para igualar posición, tangente y curvatura entre tramos. Por eso casi todo lo que sigue es **cúbico**.

## Curvas de Bézier y el algoritmo de De Casteljau

Una **curva de Bézier** (*Bézier curve*) es una curva polinómica que se define con $n + 1$ puntos de control $P_0, \dots, P_n$. Se inventó dos veces, de forma independiente y casi al mismo tiempo, en dos fábricas de automóviles francesas: Paul de Casteljau, en Citroën, hacia 1959, y Pierre Bézier, en Renault, en los años sesenta. De Casteljau guardó su trabajo como secreto industrial durante años; Bézier lo publicó y el nombre quedó con él, pero el algoritmo que se usa para evaluar la curva lleva el de De Casteljau.

La forma más fácil de entender una curva de Bézier no es una fórmula: es una receta que se hace con la mano. Se toman los puntos de control y se recorre cada segmento a la misma fracción $t$ de su largo; los puntos que salen forman una poligonal con un punto menos; se repite hasta quedar con uno solo.

> **Imagínalo así.** Cuatro amigos caminan, cada uno desde su punto de control hacia el siguiente. Todos van a lo largo de su segmento al mismo ritmo: cuando han caminado la mitad, $t = 0{,}5$. Ahora tres nuevos amigos caminan entre los puntos donde están los anteriores, otra vez a la mitad. Y otros dos, entre estos. El último punto, el único que queda, está en la curva.

Con los puntos del curso $P_0 = (0;\ 0)$, $P_1 = (1;\ 3)$, $P_2 = (4;\ 3)$, $P_3 = (5;\ 0)$ y $t = 0{,}5$ el cálculo es:

| Nivel | Puntos |
|---|---|
| 0 (de control) | (0; 0) (1; 3) (4; 3) (5; 0) |
| 1 | (0,5; 1,5) (2,5; 3) (4,5; 1,5) |
| 2 | (1,5; 2,25) (3,5; 2,25) |
| 3 | **(2,5; 2,25)** |

*Diagrama: **De Casteljau, paso a paso.** Los tres niveles de interpolación lineal para $t = 0{,}5$ y el punto resultante, $B(0{,}5) = (2{,}5;\ 2{,}25)$, sobre la curva verde. A la derecha, el mismo cálculo con $t = 0{,}25$, que da $(1{,}0625;\ 1{,}6875)$, y con $t = 0{,}75$, que da $(3{,}9375;\ 1{,}6875)$.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-2))

La operación de cada paso es la **interpolación lineal** (*lerp*, de *linear interpolation*): mezclar dos puntos $A$ y $B$ según $t$, es decir, $(1 - t)\,A + t\,B$. El algoritmo es un doble bucle de unas pocas líneas, y funciona para cualquier número de puntos:

```
// De Casteljau: P es una lista de puntos [x, y] (o [x, y, z]); devuelve el punto de la curva en t
function curvaBezier(P, t) {
  let puntos = P;
  while (puntos.length > 1) {
    const siguiente = [];
    for (let i = 0; i < puntos.length - 1; i++) {
      const a = puntos[i], b = puntos[i + 1];
      siguiente.push(a.map((v, k) => (1 - t) * v + t * b[k]));
    }
    puntos = siguiente;
  }
  return puntos[0];
}
```

Si se expande esa cascada de mezclas, queda una suma ponderada de los puntos de control, con pesos que son los **polinomios de Bernstein** (*Bernstein polynomials*):

$$
C(t) = \sum_{i=0}^{n} B_i^n(t)\,P_i, \qquad B_i^n(t) = \binom{n}{i}\,t^i\,(1 - t)^{n-i}
$$

Para la cúbica ($n = 3$) en $t = 0{,}5$ los cuatro pesos son $1/8,\ 3/8,\ 3/8,\ 1/8$: los puntos de control del medio pesan tres veces más que los de las puntas. Se puede comprobar con los datos de arriba: $\tfrac18(0;0) + \tfrac38(1;3) + \tfrac38(4;3) + \tfrac18(5;0) = (2{,}5;\ 2{,}25)$. De Casteljau es más estable numéricamente (solo suma mezclas con pesos entre 0 y 1) y Bernstein es más corta de programar para un grado fijo. Dan el mismo punto.

Las curvas de Bézier tienen propiedades que las hacen cómodas de diseñar:

- **Pasan por el primero y el último punto** de control, y **solo los atraen**: los intermedios no están sobre la curva.
- **Envolvente convexa** (*convex hull*): la curva siempre queda dentro del polígono convexo que forman sus puntos de control. Sirve para descartarla rápido en una prueba de visibilidad.
- **Tangentes en los extremos**: $C'(0) = 3\,(P_1 - P_0)$ y $C'(1) = 3\,(P_3 - P_2)$. Para unir dos cúbicas con $C^1$, $P_2$ del primer tramo, la unión y $P_1$ del siguiente deben estar alineados y a la misma distancia.
- **Subdivisión gratis**: los puntos que salen de De Casteljau son también los puntos de control de las dos mitades. Con $t = 0{,}5$, la mitad izquierda tiene puntos de control $(0;\ 0)$, $(0{,}5;\ 1{,}5)$, $(1{,}5;\ 2{,}25)$ y $(2{,}5;\ 2{,}25)$, y la derecha, $(2{,}5;\ 2{,}25)$, $(3{,}5;\ 2{,}25)$, $(4{,}5;\ 1{,}5)$ y $(5;\ 0)$. El laboratorio lo muestra.

Hoy las Bézier están en todas partes. Los trazos de SVG (*scalable vector graphics*, gráficos vectoriales escalables; `C` es una cúbica y `Q`, una cuadrática), los formatos de fuentes (TrueType usa cuadráticas; PostScript y los contornos cúbicos de OpenType, cúbicas), las curvas de animación de los editores de video y los suavizados de CSS (*cascading style sheets*, hojas de estilo en cascada; `cubic-bezier(...)`) son curvas de Bézier cúbicas.

> **Laboratorio interactivo: Arrastra los puntos de control de una curva de Bézier y mira la construcción de De Casteljau paso a paso**
>
> Con los valores iniciales ($t = 0{,}5$, cuatro puntos) el último punto cae en $(2{,}5;\ 2{,}25)$. Mueve $t$ de 0 a 1 y mira cómo los niveles de la construcción se deslizan. Arrastra $P_1$ y $P_2$ y comprueba que la curva solo los atrae. Activa «Partir la curva en t»: las dos mitades son curvas de Bézier completas, cada una con sus cuatro puntos de control. Cambia a 3 puntos (cuadrática) y a 5 (cuártica).
>
> Arrastra los círculos blancos (o enfócalos con la tecla Tab y muévelos con las flechas). Cada nivel de la construcción es una poligonal con un punto menos que el anterior; el último punto es B(t). La poligonal del penúltimo nivel es tangente a la curva en ese punto.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-lab-1

### Práctica (en la terminal): Evalúa una curva de Bézier con De Casteljau y con Bernstein y comprueba que dan el mismo punto

Vas a guardar un programa de Node.js de unas 30 líneas que repite el cálculo del capítulo, nivel por nivel. No necesita instalar paquetes: solo Node.js (descárgalo de nodejs.org si no lo tienes). Guárdalo como `bezier.js`.

```
const P = [[0, 0], [1, 3], [4, 3], [5, 0]];
const t = Number(process.argv[2] ?? 0.5);

function mezclar(a, b, t) {
  return [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t];
}

function casteljau(puntos, t) {
  let nivel = 0;
  while (puntos.length > 1) {
    const sig = [];
    for (let i = 0; i < puntos.length - 1; i++) sig.push(mezclar(puntos[i], puntos[i + 1], t));
    puntos = sig;
    nivel++;
    console.log("nivel", nivel, JSON.stringify(puntos));
  }
  return puntos[0];
}

function bernstein(P, t) {
  const s = 1 - t;
  const B = [s * s * s, 3 * s * s * t, 3 * s * t * t, t * t * t];
  return [0, 1].map((k) => P.reduce((suma, p, i) => suma + B[i] * p[k], 0));
}

console.log("De Casteljau en t =", t);
const a = casteljau(P, t);
const b = bernstein(P, t);
console.log("punto por De Casteljau:", a);
console.log("punto por Bernstein:   ", b);
```

```
node bezier.js
node bezier.js 0.25
node bezier.js 1
```

**Qué observar:** con $t = 0{,}5$ el nivel 1 es `[[0.5,1.5],[2.5,3],[4.5,1.5]]`, el nivel 2 `[[1.5,2.25],[3.5,2.25]]` y el punto `[2.5, 2.25]`, igual por los dos caminos. Con $t = 0{,}25$ sale `[1.0625, 1.6875]`. Con $t = 1$ el punto es `[5, 0]`: la curva termina en $P_3$. Cambia un punto de control (por ejemplo, $P_1$ a `[1, 6]`) y comprueba que los dos métodos siguen coincidiendo. Node muestra los números con punto decimal; el capítulo los escribe con coma.

## B-splines y NURBS

Las curvas de Bézier tienen un problema: **cada punto de control afecta toda la curva**. Si se mueve $P_1$, cambia el punto de la curva en cualquier $t$ distinto de 0 y 1. Para formas largas, como el casco de un barco o una trayectoria de cámara, habría que usar un grado muy alto (que oscila y es caro) o unir muchas Bézier a mano cuidando la continuidad en cada unión.

Las **B-splines** (*B-splines*, de *basis splines*, nombre de Isaac Schoenberg) resuelven ambas cosas: una sola curva definida por muchos puntos de control, de grado fijo (en general cúbica), con continuidad $C^2$ **automática** y **control local**. Cada punto de control tiene una función de peso (la **función base**, *basis function*) que vale cero fuera de un intervalo corto: un punto de control de una B-spline cúbica solo influye sobre cuatro intervalos de la curva.

*Diagrama: **B-splines.** A la izquierda, la función base cúbica uniforme: cuatro trozos de polinomio (cada color es uno) sobre cuatro intervalos, con valores $1/6$, $2/3$ y $1/6$ en los nudos interiores, y cero fuera. A la derecha, una curva con ocho puntos de control y cinco tramos; al mover $P_4$ cambian cuatro tramos (punteados) y el primero queda igual.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-3))

La idea es la misma de Bézier, con otra base. En una B-spline de grado $k$ con puntos de control $P_i$:

$$
C(u) = \sum_{i} N_{i,k}(u)\,P_i
$$

donde las funciones base $N_{i,k}$ se definen con una **lista de nudos** (*knot vector*), una secuencia creciente de valores de $u$ que marcan dónde empalma un tramo con el siguiente. Si los nudos están equiespaciados, la B-spline es **uniforme** y todas las funciones base son copias desplazadas de una sola (la de la izquierda del diagrama). Si no lo están, es **no uniforme**: se puede repetir un nudo para bajar la continuidad en un punto y obtener una esquina a propósito. Con nudos repetidos al principio y al final, la curva empieza y termina en los puntos extremos, como una Bézier; de hecho, una B-spline sin nudos interiores es una Bézier. Las bases se calculan con la recursión de Cox y de Boor, y el análogo de De Casteljau para evaluar un punto se llama **algoritmo de De Boor**.

Las **NURBS** (*non-uniform rational B-splines*, B-splines racionales no uniformes) agregan un **peso** $w_i$ a cada punto de control y dividen:

$$
C(u) = \frac{\sum_i N_{i,k}(u)\,w_i\,P_i}{\sum_i N_{i,k}(u)\,w_i}
$$

Subir el peso de un punto atrae la curva hacia ese punto; con todos los pesos iguales, la NURBS es una B-spline normal. El motivo para dividir es que las curvas polinómicas **no pueden** representar exactamente un círculo o una elipse, y las racionales sí. Un cuarto de círculo es una cuadrática racional con puntos de control $(1;0)$, $(1;1)$, $(0;1)$ y pesos $1,\ \sqrt2/2,\ 1$: el punto en $t = 0{,}5$ está exactamente a distancia 1 del origen. Sin pesos, la misma poligonal da un punto a distancia 1,06 (un 6 % de error). Por eso los programas de **CAD** (*computer-aided design*, diseño asistido por computadora), como los que se usan para modelar piezas mecánicas o carrocerías, trabajan con NURBS: una rueda tiene que ser redonda y no «casi».

En gráficos en tiempo real las NURBS casi no se usan: el hardware quiere triángulos. Se usan para **diseñar**, y de allí se exporta una malla.

## Superficies de Bézier y de producto tensorial

Pasar de curvas a superficies es repetir la idea en dos direcciones. Una **superficie de producto tensorial** (*tensor-product surface*) toma una cuadrícula de puntos de control y mezcla primero a lo largo de una fila de puntos con $u$, y luego entre las filas resultantes con $v$. Con curvas cúbicas en las dos direcciones se obtiene el **parche de Bézier bicúbico** (*bicubic Bézier patch*): una red de $4 \times 4 = 16$ puntos $P_{ij}$ y una superficie

$$
S(u, v) = \sum_{i=0}^{3}\sum_{j=0}^{3} B_i(u)\,B_j(v)\,P_{ij}, \qquad u, v \in [0, 1]
$$

La superficie pasa por las cuatro esquinas y es atraída, no atravesada, por los otros doce puntos. Los cuatro lados del parche son curvas de Bézier cúbicas: las que definen las cuatro filas y columnas del borde.

*Diagrama: **Un parche bicúbico.** A la izquierda, la red de control de $4 \times 4$ puntos y la superficie que define; en rosado, las cuatro esquinas, que sí están sobre la superficie. A la derecha, el teselado con $n = 6$: una cuadrícula de $7 \times 7$ vértices y $6 \times 6 \times 2 = 72$ triángulos por parche.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-4))

La tetera del curso es exactamente esto. Sus datos son 32 parches bicúbicos de 16 puntos cada uno (512 referencias) que comparten 290 puntos de control únicos, porque los parches vecinos usan los mismos puntos en su borde. Según el orden de los datos del curso, son 4 parches del borde de la boca, 8 del cuerpo, 4 del asa, 4 del pico, 8 de la tapa y 4 del fondo. Martin Newell los digitalizó a mano en 1975 en la Universidad de Utah, a partir de una tetera real. Como eran pocos puntos y una forma muy curva, se volvió el objeto de prueba de la computación gráfica.

Para dibujar un parche se **tesela** (*tessellate*): se evalúa $S(u, v)$ en una cuadrícula regular de $(n + 1) \times (n + 1)$ valores y se unen los puntos con triángulos. La función `teselarTetera(n)` del renderizador hace exactamente eso, y es corta:

```
// Evalúa un parche bicúbico (16 puntos [x, y, z], fila por fila) en (u, v)
function evaluarParche(P, u, v) {
  const B = (t) => { const s = 1 - t; return [s * s * s, 3 * s * s * t, 3 * s * t * t, t * t * t]; };
  const bu = B(u), bv = B(v), q = [0, 0, 0];
  for (let r = 0; r < 4; r++)
    for (let c = 0; c < 4; c++)
      for (let e = 0; e < 3; e++) q[e] += bu[r] * bv[c] * P[r * 4 + c][e];
  return q;
}
```

Con $n = 6$ cada parche da 49 vértices y 72 triángulos; los 32 parches, **1.568 vértices** y 2.304 triángulos, de los que se descartan 48 degenerados (de área cero, porque el centro de la tapa y el fondo son parches colapsados a un punto): quedan **2.256 triángulos**. Con $n = 12$ son 5.408 vértices y 9.120 triángulos, y la silueta se ve más redonda, a costa de 4 veces el trabajo. La ventaja es que **el nivel de detalle es una elección**: una tetera lejana usa $n = 2$ (288 vértices, 240 triángulos) y una cercana, $n = 12$, con los mismos 290 puntos.

La normal se calcula de las derivadas: $\partial S/\partial u$ y $\partial S/\partial v$ son dos tangentes a la superficie, y su producto cruz es la normal (la de `teselarTetera` apunta hacia afuera). Donde un parche se colapsa a un punto las dos derivadas son paralelas y el producto cruz se anula: allí el código fija la normal a mano, arriba o abajo.

Las tarjetas gráficas modernas pueden hacer este teselado en hardware con **shaders de teselación** (*tessellation shaders*), que agregan triángulos sobre la marcha según la distancia a la cámara. WebGL 2, el de los capítulos 8 y siguientes, no los trae; se teselan en la **CPU** (*central processing unit*, procesador central) o en un *shader* de cómputo ([capítulo 9](https://aaramirez.github.io/computacion-grafica/09-webgpu.html)).

## Mallas: estructuras de datos, normales y la media arista

Las curvas y los parches se evalúan; lo que realmente se dibuja y se modifica es una **malla** (*mesh*): vértices, y caras que los unen. La malla de triángulos del capítulo 1 es una lista de posiciones y una lista de **índices**, de tres en tres: así cada vértice compartido se guarda una vez. Esa estructura es ideal para enviar a la **GPU** (*graphics processing unit*, unidad de procesamiento gráfico), pero mala para **preguntar**: ¿cuáles son los vecinos de este vértice? ¿qué caras comparten esta arista? Para contestar hay que recorrer toda la lista.

Una malla útil para la geometría suele ser una **variedad** (*manifold*): cada arista pertenece a exactamente dos caras (o a una, en el borde de la malla). Una malla así cumple la **fórmula de Euler** (*Euler's formula*):

$$
V - A + C = 2 - 2g
$$

con $V$ vértices, $A$ aristas, $C$ caras y $g$ el **género** (*genus*: el número de asas, o «agujeros», de la superficie). Un cubo tiene $8 - 12 + 6 = 2$ ($g = 0$); un toro (una dona), $0$. Los conteos de la subdivisión, más abajo, se pueden verificar con esta fórmula en cada nivel.

La estructura más usada para recorrer una malla es la **media arista** (*half-edge*, también llamada DCEL, *doubly connected edge list*, lista de aristas doblemente conectada). Cada arista se parte en dos **medias aristas** con sentidos opuestos, una por cada cara que la toca. Cada media arista guarda cuatro referencias:

- su vértice de **origen**,
- la **siguiente** media arista de su misma cara (en sentido antihorario),
- su **gemela**, la media arista de la cara vecina,
- su **cara**.

*Diagrama: **Media arista.** Dos cuadriláteros que comparten la arista $BC$. La media arista $h = C \to B$ pertenece a la cara 1; su gemela, $B \to C$, a la cara 2. Con las cuatro referencias de la derecha se recorre un vértice, una cara o un borde sin buscar en listas. Un cubo tiene 12 aristas y, por eso, 24 medias aristas.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-5))

Con eso, «dar la vuelta» a un vértice es un bucle de cuatro líneas:

```
// Vecinos de un vértice: gira alrededor de v pasando de una media arista a su gemela
function vecinos(v) {
  const vecinosDeV = [];
  let h = v.salida;                    // una media arista que sale de v
  do {
    vecinosDeV.push(h.siguiente.origen);
    h = h.gemela.siguiente;            // pasa a la cara de al lado
  } while (h !== v.salida);
  return vecinosDeV;
}
```

Con esa estructura el **grado** o **valencia** (*valence*) de un vértice, que es el número de aristas que llegan, sale de contar las vueltas del bucle. Las reglas de subdivisión de la sección siguiente lo necesitan.

**Normales.** Cada cara tiene una **normal de cara** (*face normal*), el producto cruz de dos de sus aristas, normalizado. Para sombrear una superficie suave, el renderizador necesita una normal por vértice: el promedio de las normales de las caras que lo tocan, a veces ponderado por el ángulo de cada cara en el vértice, para que no dependa de cómo se partió la malla. El capítulo 6 muestra qué pasa con una o con otra: normales de cara dan el sombreado plano; normales de vértice interpoladas, el de Gouraud o el de Phong. En las mallas de parches, como la tetera, la normal sale directamente de las derivadas y no hay que promediar.

## Subdivisión de Catmull-Clark

Una malla de pocos polígonos es fácil de modelar (un artista mueve unos cuantos vértices) pero se ve facetada. La **subdivisión** (*subdivision surface*) resuelve el dilema al revés de la teselación: parte de una malla gruesa y aplica varias veces una regla que **parte cada cara en caras más chicas y acomoda los vértices** para que la malla se vaya alisando. En el límite, la malla converge a una superficie suave.

El esquema más usado se publicó en 1978 por Edwin Catmull (que luego cofundó Pixar) y Jim Clark. Los dos tenían el mismo problema: describir una superficie suave con una malla de forma arbitraria, no solo con una cuadrícula como los parches. El resultado, la **subdivisión de Catmull-Clark** (*Catmull-Clark subdivision*), generaliza la B-spline bicúbica a mallas de cualquier topología. Cada nivel hace cuatro cosas:

1. **Punto de cara** $F$: el promedio de los vértices de la cara.
2. **Punto de arista** $E$: el promedio de los dos extremos de la arista y de los puntos de cara de las dos caras que comparte.
3. **Vértice viejo** $V$: se mueve a $V' = \dfrac{Q + 2R + (n - 3)\,V}{n}$, donde $n$ es su valencia, $Q$ el promedio de los puntos de cara vecinos y $R$ el promedio de los puntos medios de las aristas que llegan.
4. **Conectar**: cada cara de $k$ lados se parte en $k$ cuadriláteros, que unen el punto de cara con los puntos de arista y el vértice nuevo.

*Diagrama: **Un nivel de Catmull-Clark.** Los cuatro movimientos y, debajo, cómo crece el cubo. Tras el primer nivel, todas las caras son cuadriláteros, aunque la malla original tuviera triángulos o pentágonos.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-6))

Y esta es la parte del algoritmo que mueve los vértices viejos, la menos obvia:

```
// V' = (Q + 2R + (n - 3) V) / n   para un vértice interior de valencia n
function moverVertice(v, carasVecinas, aristasVecinas) {
  const n = aristasVecinas.length;
  const Q = promedio(carasVecinas.map(puntoDeCara));
  const R = promedio(aristasVecinas.map(puntoMedio));
  return escalar(sumar(sumar(Q, escalar(R, 2)), escalar(v, n - 3)), 1 / n);
}
```

El conteo de elementos es regular. En una malla de cuadriláteros, como el cubo, con $V$, $A$, $C$ al nivel actual, el siguiente nivel tiene $V + A + C$ vértices (uno por cada vértice, arista y cara), $2A + 4C$ aristas y $4C$ caras. En general, con caras de $k$ lados, las aristas nuevas son $2A + \sum k$ y las caras, $\sum k$, sumando los lados de todas las caras. El cubo del curso crece así:

| Nivel | Vértices | Aristas | Caras | $V - A + C$ |
|---|---|---|---|---|
| 0 | 8 | 12 | 6 | 2 |
| 1 | 26 | 48 | 24 | 2 |
| 2 | 98 | 192 | 96 | 2 |
| 3 | 386 | 768 | 384 | 2 |
| 4 | 1.538 | 3.072 | 1.536 | 2 |

Los cuatro niveles bastan para ver el cubo convertido en algo casi esférico, pero no es una esfera exacta: el cubo del curso tiene semilado 1 y sus esquinas están a 1,73 del centro, mientras que en el nivel 4 los vértices están entre 0,84 y 0,87 del centro. La superficie límite es una B-spline bicúbica en todos lados, salvo en los **vértices extraordinarios** (*extraordinary vertices*), los de valencia distinta de 4. Las ocho esquinas del cubo tienen valencia 3, así que son extraordinarias, y en ellas la superficie es $C^1$ y no $C^2$: suave a la vista, pero con una curvatura que no es continua.

> **Laboratorio interactivo: Subdivide un cubo con Catmull-Clark nivel por nivel hasta que parece una esfera**
>
> Sube el nivel de 0 a 4 y mira la tabla: en el nivel 1 hay 26 vértices, 48 aristas y 24 caras, y $V - A + C$ siempre vale 2. Activa y desactiva la jaula (el cubo original) y las aristas. Cambia el sombreado de plano a suave y mira cuándo deja de verse la diferencia. En la lectura, la distancia de los vértices al centro se va cerrando, pero no llega a ser un solo valor.
>
> Arrastra el dibujo para girar la malla. Cada nivel parte cada cara en cuadriláteros y mueve todos los puntos con las reglas del capítulo. El cubo original (la jaula de control) queda en gris: la superficie límite siempre vive dentro de ella y no la toca salvo en el contorno. Con el nivel 4 hay 1.536 caras, y la forma es un cubo muy redondeado, casi una esfera pero no exactamente.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-lab-2

Los dos esquemas de subdivisión más conocidos son este (para mallas de cuadriláteros) y el de **Loop** (1987, para mallas de triángulos). Pixar usó subdivisión por primera vez en un cortometraje con *Geri's Game* (1997), para que las manos y la cara de un personaje se pudieran doblar sin facetas, y publicó el código de su implementación con licencia abierta en 2012 como OpenSubdiv. Hoy el modificador «Subdivision Surface» de Blender es Catmull-Clark.

## Funciones de distancia con signo y *ray marching*

Hasta aquí una forma se describía con puntos o con una malla. Hay otra manera, totalmente distinta: una **función de distancia con signo** (*signed distance function*, SDF) es una función $d(p)$ que, para cualquier punto $p$ del espacio, devuelve la distancia al objeto más cercano, con signo negativo si $p$ está adentro. La superficie del objeto es el conjunto donde $d = 0$.

> **Imagínalo así.** Imagina caminar de noche por un campo con un detector que solo te dice a qué distancia está el árbol más cercano, sin decirte en qué dirección. No sabes por dónde ir, pero sí sabes cuánto puedes avanzar en línea recta sin chocar: justo esa distancia. Das ese paso, vuelves a preguntar, y repites. Cuando el detector marca casi cero, llegaste.

Esa caminata es el **ray marching** (marcha de rayos), en su variante de **trazado de esferas** (*sphere tracing*, John C. Hart, 1996): un rayo sale de la cámara y, en cada paso, avanza exactamente la distancia $d$ al objeto más cercano. Esa distancia es el radio de una esfera «segura» donde no hay nada; avanzar menos sería desperdicio y avanzar más, arriesgado. Si $d$ cae por debajo de un umbral pequeño, hubo impacto. Si el rayo ha viajado demasiado lejos, no golpeó nada.

*Diagrama: **Ray marching.** Vista lateral: el rayo sale del ojo y cada círculo punteado es la esfera segura de ese paso. Al pasar cerca de la esfera roja los pasos se acortan; luego se alargan y el rayo termina en un impacto sobre la caja. A la derecha, las distancias de las primitivas y las operaciones para combinarlas.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-diagrama-7))

Las distancias de las primitivas tienen fórmulas de una línea:

- **Esfera** de centro $c$ y radio $r$: $d = |p - c| - r$.
- **Caja** de semilados $b$ centrada en el origen: con $q = |p| - b$ (componente a componente), $d = |\max(q, 0)| + \min(\max(q_x, q_y, q_z), 0)$.

Lo que hace especial a las SDF es que **combinar formas es combinar números**:

| Operación | Fórmula |  |  |
|---|---|---|---|
| Unión de $a$ y $b$ | $\min(a, b)$ |  |  |
| Intersección | $\max(a, b)$ |  |  |
| Resta ($a$ menos $b$) | $\max(a, -b)$ |  |  |
| Unión suave | $\min(a, b) - h^2 k/4$, con $h = \max(k - | a - b | , 0)/k$ |

La unión suave (la versión polinómica de Íñigo Quílez) funde las dos formas con un empalme redondeado de tamaño $k$: es la manera más barata de hacer «gotas» que se unen. Y el código del *ray marching*, con una escena cualquiera, cabe en un puñado de líneas:

```
// escena(p) devuelve la distancia con signo al objeto más cercano
function marchar(origen, dir, escena) {
  let t = 0;                                   // distancia recorrida por el rayo
  for (let paso = 0; paso < 80; paso++) {
    const p = [origen[0] + dir[0] * t, origen[1] + dir[1] * t, origen[2] + dir[2] * t];
    const d = escena(p);
    if (d < 0.002) return { t: t, pasos: paso + 1, golpe: true };
    t += d;
    if (t > 40) break;
  }
  return { t: t, pasos: 80, golpe: false };
}
```

La normal en el punto de impacto sale del **gradiente** (*gradient*) de la SDF, que apunta en la dirección en que la distancia crece más rápido, hacia afuera. Se estima con unas pocas evaluaciones cercanas. Eso reemplaza todo lo que, en el trazador de rayos del [capítulo 10](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html), hacían las fórmulas de intersección rayo-esfera o rayo-triángulo: aquí no hay intersección analítica, solo una función y un bucle.

Cada técnica tiene su precio. Las SDF son flexibles (se animan, se funden, se repiten el espacio entero con un módulo) pero hacen **más trabajo por rayo** que una intersección directa: en la escena del laboratorio, el rayo del centro de la imagen necesita 8 pasos y el promedio es de unos 18 por píxel, y un rayo que roza una superficie sin tocarla puede gastar muchos más. A cambio, no necesitan una malla, ni una jerarquía de cajas envolventes (**BVH**, *bounding volume hierarchy*), ni memoria de geometría: toda la escena es código. Por eso son el lenguaje de los *demos* de Shadertoy y de muchos efectos en tiempo real.

> **Laboratorio interactivo: Combina esferas y cajas con funciones de distancia y míralas con *ray marching***
>
> Con los valores iniciales ves la unión de una esfera y una caja. Cambia la operación a intersección, resta y unión suave y mueve la esfera con el control $x$: en la resta, la esfera pierde el pedazo que coincide con la caja; en la unión suave, sube $k$ y mira cómo se funden. Pasa la vista a «Pasos de ray marching» y mira qué rayos gastan más: los que rozan los bordes y el horizonte del piso.
>
> Imagen de 160 × 120 píxeles con la cámara del curso (ojo en (0; 4; 9), objetivo en (0; 1,5; 0), 45°). Cada píxel lanza un rayo que avanza en cada paso la distancia al objeto más cercano; la normal sale del gradiente de la función de distancia. En «Pasos de ray marching» los bordes de los objetos y las zonas rasantes del piso se ponen rojos: ahí el rayo pasa cerca de una superficie sin tocarla y gasta muchos pasos.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html#12-lab-3

### Práctica (en la terminal): Haz *ray marching* con caracteres de texto sobre una escena de funciones de distancia

Primero lee, en el artículo de Íñigo Quílez sobre *ray marching* con campos de distancia, cómo se escribe la función `map` y cómo se estima la normal. No hace falta registrarse en ningún sitio.

```
https://iquilezles.org/articles/raymarchingdf/
```

Después vas a guardar un programa de Node.js de unas 50 líneas que hace lo mismo con una esfera unida a una caja y dibuja el resultado en ASCII (*American standard code for information interchange*, los caracteres básicos de texto): cuanto más claro el carácter, más luz. Solo necesita Node.js. Guárdalo como `marcha.js`.

```
// Escena: unión de una esfera y una caja, vista desde z = -4 mirando hacia +z
const R = Number(process.argv[2] ?? 1);          // radio de la esfera
const largo = (v) => Math.hypot(...v);

function escena(p) {
  const esfera = largo([p[0] - 0.8, p[1], p[2]]) - R;
  const q = [Math.abs(p[0] + 0.8) - 0.9, Math.abs(p[1]) - 0.9, Math.abs(p[2]) - 0.9];
  const caja = largo(q.map((c) => Math.max(c, 0))) + Math.min(Math.max(...q), 0);
  return Math.min(esfera, caja);                  // unión: el mínimo
}

function marchar(origen, dir) {
  let t = 0, paso = 0;
  while (paso < 80) {
    paso++;
    const p = origen.map((c, i) => c + dir[i] * t);
    const d = escena(p);
    if (d < 0.002) return { golpe: true, p, paso };
    t += d;
    if (t > 40) break;
  }
  return { golpe: false, paso };
}

function normal(p) {                              // gradiente por diferencias
  const h = 0.001, e = (i, s) => escena(p.map((c, k) => (k === i ? c + s * h : c)));
  const n = [0, 1, 2].map((i) => e(i, 1) - e(i, -1));
  return n.map((c) => c / largo(n));
}

const rampa = " .:-=+*#%@";
const luz = [-0.5, 0.7, -0.5].map((c) => c / Math.hypot(-0.5, 0.7, -0.5));
let total = 0;
for (let fila = 0; fila < 24; fila++) {
  let texto = "";
  for (let col = 0; col < 64; col++) {
    const x = (col / 63 - 0.5) * 5, y = (0.5 - fila / 23) * 3.6;
    const dir = [x, y, 4].map((c) => c / Math.hypot(x, y, 4));
    const r = marchar([0, 0, -4], dir);
    total += r.paso;
    const brillo = r.golpe ? Math.max(0, normal(r.p).reduce((s, c, i) => s + c * luz[i], 0)) : -1;
    texto += brillo < 0 ? " " : rampa[1 + Math.round(brillo * 8)];
  }
  console.log(texto);
}
console.log("pasos promedio por rayo:", (total / (24 * 64)).toFixed(1));
```

```
node marcha.js
node marcha.js 1.4
```

1. Ejecuta el programa y busca en el dibujo la caja (a la izquierda, plana, con un solo tono) y la esfera (a la derecha, con un degradado).
2. Pasa el radio a 1,4 con el argumento: la esfera crece y se come parte de la caja.
3. Cambia `Math.min(esfera, caja)` por `Math.max(esfera, caja)` y vuelve a ejecutar.

**Qué observar:** con radio 1, el programa dibuja la escena y termina con `pasos promedio por rayo: 10.0`; con 1,4 da 11.0. Los rayos que golpean gastan en promedio unos 5 a 6 pasos, y los que fallan, más: 13,7 con radio 1 y 17,2 con 1,4, con máximos de 62 y 80, porque pasan rozando una superficie sin tocarla. Con `Math.max` (intersección) queda solo el pedazo donde las dos formas se superponen, y el promedio baja a 9.2. Toda la escena es la función `escena`: no hay mallas ni índices, y el bucle de `marchar` es el del capítulo. Node muestra los números con punto decimal.

> **En la práctica.** **Dónde vive la idea.** Las curvas de Bézier cúbicas son el estándar de los trazados vectoriales (SVG, PDF, el *portable document format* o formato de documento portátil, fuentes OpenType, herramientas como Figma o Illustrator). Los programas de CAD de ingeniería (SolidWorks, Rhino, Fusion) usan NURBS para modelar piezas, y las exportan como mallas para renderizar. Las películas y los videojuegos modelan personajes con mallas de cuadriláteros y las suavizan con Catmull-Clark: OpenSubdiv, de Pixar, es la implementación de referencia y Blender la usa en su modificador de subdivisión. En tiempo real, Unreal Engine 5 usa campos de distancia (SDF de cada malla) para sombras, oclusión y luz global aproximada, y Shadertoy y las escenas de demostración (*demoscene*) construyen imágenes completas con *ray marching*.

## La idea clave

Una forma suave no se guarda como triángulos: se guarda como **pocos puntos de control y una regla de interpolación**, y se convierte en triángulos solo al dibujarla. La curva de Bézier es la regla más simple: tres mezclas lineales seguidas (De Casteljau) o los pesos de Bernstein dan el punto en $t$ (con los puntos del curso, $(2{,}5;\ 2{,}25)$ en $t = 0{,}5$). Las B-splines agregan control local y continuidad $C^2$ automática, y las NURBS, pesos para representar círculos exactos. Un parche bicúbico usa $4 \times 4$ puntos, y los 32 parches de la tetera, con 290 puntos, se **tesela** en 1.568 vértices y 2.256 triángulos con $n = 6$. Para modificar una malla se necesita una estructura que conteste «quién es mi vecino», como la **media arista**, y la subdivisión de **Catmull-Clark** la usa para convertir un cubo de 8 vértices en una superficie casi esférica: 26, 98, 386, 1.538 vértices. Y la **función de distancia con signo** describe una forma con un número por punto del espacio: con el *ray marching* alcanza para dibujarla sin una sola malla.

## Pruébate

### Pruébate

- **Dos curvas se unen con la misma posición y la misma dirección de tangente, pero la segunda se recorre al doble de rapidez. ¿Qué continuidad tienen, paramétrica y geométrica?**
  Respuesta: Paramétrica $C^0$ (la derivada no coincide) y geométrica $G^1$ (la dirección es la misma, solo cambia la rapidez).
- **Calcula con De Casteljau el punto de la cúbica $(0;0)$, $(1;3)$, $(4;3)$, $(5;0)$ en $t = 0{,}5$. ¿Y con los pesos de Bernstein?**
  Respuesta: En los dos casos, $(2{,}5;\ 2{,}25)$. Por Bernstein: $\tfrac18(0;0) + \tfrac38(1;3) + \tfrac38(4;3) + \tfrac18(5;0)$.
- **¿Por qué un punto de control de una Bézier cambia toda la curva y uno de una B-spline cúbica cambia solo cuatro intervalos?**
  Respuesta: Los polinomios de Bernstein son distintos de cero en todo el intervalo $(0, 1)$; las funciones base de la B-spline valen cero fuera de un intervalo corto (cuatro intervalos para una cúbica).
- **¿Por qué hacen falta NURBS y no basta una B-spline para modelar una rueda?**
  Respuesta: Un polinomio no puede representar un círculo exacto; una curva racional sí. Un cuarto de círculo es una cuadrática racional con pesos $1,\ \sqrt2/2,\ 1$.
- **Con $n = 6$ cada parche da 49 vértices y 72 triángulos, y la tetera de 32 parches tiene 2.256 triángulos y no 2.304. ¿Por qué?**
  Respuesta: Porque 48 triángulos degenerados, de área cero (en los parches colapsados a un punto de la tapa y del fondo), se descartan.
- **El cubo con 8 vértices, 12 aristas y 6 caras pasa a 26, 48 y 24. Comprueba con la fórmula de Euler que sigue siendo una esfera topológica.**
  Respuesta: $26 - 48 + 24 = 2 = 2 - 2g$, con género $g = 0$.
- **Un rayo está a una distancia $d = 0{,}4$ del objeto más cercano. ¿Cuánto puede avanzar con seguridad?**
  Respuesta: Exactamente 0,4: es el radio de la esfera vacía alrededor del punto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de De Boor y cómo se parece a De Casteljau?
   Pista: busca «de Boor algorithm B-spline evaluation».
2. ¿Qué son las curvas de Catmull-Rom y por qué se usan para trayectorias de cámara que pasan por todos los puntos?
   Pista: busca «Catmull-Rom spline interpolating cubic Hermite».
3. ¿Cuáles son las reglas de Loop para el vértice nuevo de cada arista y para mover un vértice viejo, y qué es el peso $\beta$?
   Pista: busca «Loop subdivision rules beta weight».
4. ¿Por qué la superficie límite de Catmull-Clark es solo $C^1$ en un vértice extraordinario?
   Pista: busca «Catmull-Clark extraordinary vertex subdivision matrix eigenvalues».
5. ¿Cómo se hace una sombra suave barata con una función de distancia con signo?
   Pista: busca «soft shadows raymarching distance field Quilez».
6. ¿Qué es el algoritmo de marching cubes y cómo convierte una SDF en una malla de triángulos?
   Pista: busca «marching cubes Lorensen Cline 1987».

## Para saber más

### Para saber más

- [Íñigo Quílez, «Distance functions»](https://iquilezles.org/articles/distfunctions/) · el catálogo de distancias de primitivas y de operaciones, en inglés
- [Íñigo Quílez, «Raymarching distance functions»](https://iquilezles.org/articles/raymarchingdf/) · cómo se escribe el bucle de marcha y la normal con una SDF, en inglés
- [Íñigo Quílez, «Smooth minimum»](https://iquilezles.org/articles/smin/) · las uniones suaves y sus variantes, en inglés
- [Pomax, «A Primer on Bézier Curves»](https://pomax.github.io/bezierinfo/) · un libro en línea con figuras interactivas sobre curvas de Bézier, De Casteljau, B-splines y NURBS, en inglés
- [Wikipedia, «Catmull-Clark subdivision surface»](https://en.wikipedia.org/wiki/Catmull%E2%80%93Clark_subdivision_surface) · las reglas y la superficie límite, en inglés
- [Pixar, OpenSubdiv](https://github.com/PixarAnimationStudios/OpenSubdiv) · el código de la biblioteca de subdivisión de Pixar, en inglés
- [Wikipedia, «Utah teapot»](https://en.wikipedia.org/wiki/Utah_teapot) · la historia de la tetera, en inglés
