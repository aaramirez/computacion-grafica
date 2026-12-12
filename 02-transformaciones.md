---
titulo: "Transformaciones y coordenadas homogéneas"
curso: "Computación gráfica"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/computacion-grafica/02-transformaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones y coordenadas homogéneas

*Para colocar la tetera en la escena hay que moverla, girarla y a veces agrandarla, y hacerlo millones de veces por segundo con una sola operación. Este capítulo muestra cómo: escala, rotación y cizalla son matrices; la traslación, que no lo es, se vuelve una matriz con un truco de una coordenada más; y una cadena de movimientos es un producto de matrices, cuyo orden decide el resultado. Después vienen tres consecuencias: las normales que necesitan otra matriz, los brazos articulados que heredan los movimientos del hombro, y las rotaciones en 3D con sus ángulos de Euler, su bloqueo del cardán y los cuaterniones que lo evitan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/02-transformaciones.html.

El material de Computación está en proceso de curado: puede tener errores.

## Transformaciones lineales en 2D y 3D: escala, rotación y cizalla

> **Imagínalo así.** Imagina un dibujo hecho con tinta sobre una lámina de goma transparente. Si estiras la lámina a lo ancho, el dibujo se ensancha; si la giras sobre un clavo, el dibujo gira; si empujas el borde superior hacia un lado, se inclina. Todas estas deformaciones tienen algo en común: el clavo, el origen, no se mueve, y las líneas rectas siguen siendo rectas.

Una **transformación lineal** (*linear transformation*) es una función $T$ que lleva puntos a puntos y respeta la suma y la multiplicación por un número: $T(a\,u + b\,v) = a\,T(u) + b\,T(v)$. En la práctica significa dos cosas: el **origen no se mueve**, $T(0) = 0$, y las rectas paralelas siguen paralelas. Toda transformación lineal de $n$ dimensiones se escribe como una **matriz** $n \times n$: el punto $p$ es un **vector columna** (*column vector*) y su imagen es el producto $p' = M\,p$. (El repaso de vectores y matrices está en [Mate para ML](https://aaramirez.github.io/mate/05-matrices.html), y la teoría completa en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).) Las tres básicas, en 2D, son:

- **Escala** (*scaling*): multiplica cada coordenada por un factor. Con factores $(s_x, s_y)$ la matriz es diagonal. Si $s_x = s_y$ es una escala **uniforme**; si no, estira el objeto.
- **Rotación** (*rotation*): gira alrededor del origen un ángulo $\theta$, en sentido antihorario cuando $y$ apunta hacia arriba.
- **Cizalla** (*shear*): desplaza cada punto en proporción a su otra coordenada: $x' = x + k\,y$. Inclina un rectángulo hasta volverlo paralelogramo, como una pila de cartas empujada por arriba.

$$
S = \begin{pmatrix} s_x & 0 \\ 0 & s_y \end{pmatrix}, \qquad R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}, \qquad H = \begin{pmatrix} 1 & k \\ 0 & 1 \end{pmatrix}.
$$

*Diagrama: **Transformaciones lineales en 2D.** Cuatro recuadros con una letra F: la original, y la misma F después de una escala de (1,5; 0,5), de una rotación de 30° y de una cizalla en x con factor 0,6. La F original aparece en gris detrás de las demás. Debajo de cada una, su matriz de 2 × 2. En todas, el origen queda en su lugar.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-1))

En **3D** la idea es igual con matrices de $3 \times 3$. La escala suma un factor para $z$. La rotación se hace **alrededor de un eje**: la rotación de $\theta$ alrededor del eje $y$ deja $y$ quieta y gira $x$ y $z$ entre sí:

$$
R_y(\theta) = \begin{pmatrix} \cos\theta & 0 & \sin\theta \\ 0 & 1 & 0 \\ -\sin\theta & 0 & \cos\theta \end{pmatrix}.
$$

Esta es la que posa a la tetera del curso: su **matriz de modelo** (*model matrix*) es $R_y(30^\circ)$, un giro de 30° sobre el eje vertical. Si $\theta = 30^\circ$, $\cos\theta = 0{,}866$ y $\sin\theta = 0{,}5$. Aplicada a la punta del pico, de coordenadas $(3{,}525;\ 2{,}494;\ 0{,}250)$, da $x' = 0{,}866 \cdot 3{,}525 + 0{,}5 \cdot 0{,}250 = 3{,}178$, la $y$ queda en $2{,}494$ y $z' = -0{,}5 \cdot 3{,}525 + 0{,}866 \cdot 0{,}250 = -1{,}546$: el punto (3,178; 2,494; −1,546) del viaje del capítulo anterior. Las convenciones del curso son las de WebGL: sistema de **mano derecha** (con el pulgar en $+x$ y el índice en $+y$, el dedo medio apunta hacia $+z$), $y$ hacia arriba, y rotaciones positivas **antihorarias** vistas desde el extremo positivo del eje.

## La traslación no es lineal: coordenadas homogéneas y matrices de 4×4

> **Imagínalo así.** Una lámina clavada por un punto, el origen, solo puede estirarse, girar o inclinarse alrededor del clavo; correrla de lugar exige sacar el clavo. Hay un truco: poner la lámina en un piso de arriba, a una altura fija, y inclinar ese piso. Visto desde arriba, el dibujo se desliza, y es una inclinación (una operación lineal) de un espacio con una dimensión más. Eso es la cuarta coordenada.

Hay un problema: **trasladar no es una transformación lineal**. Sumar un desplazamiento $t$ a todos los puntos manda el origen a $t$, y ya no cumple $T(0) = 0$; por eso ninguna matriz de $3 \times 3$ puede trasladar. Sería incómodo: escalar y rotar serían multiplicaciones, pero trasladar sería una suma, y componer varias cosas mezclaría las dos operaciones.

La salida estándar es agregar una **cuarta coordenada**, $w$. Un punto $(x, y, z)$ se escribe como $(x, y, z, 1)$ y se llama su representación en **coordenadas homogéneas** (*homogeneous coordinates*). Con ellas, la traslación sí es una multiplicación, ahora con matrices de $4 \times 4$:

$$
\begin{pmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \\ 1 \end{pmatrix} = \begin{pmatrix} x + t_x \\ y + t_y \\ z + t_z \\ 1 \end{pmatrix}.
$$

La última columna, multiplicada por el $1$ de $w$, suma el desplazamiento. Y las rotaciones y escalas caben en el mismo molde: su matriz de $3 \times 3$ va en la esquina superior izquierda, la última columna queda en ceros, y la última fila es $(0, 0, 0, 1)$. Así **todas** las transformaciones afines (*affine transformations*; las que conservan rectas y paralelismo) son matrices de $4 \times 4$ de la misma forma.

*Diagrama: **Anatomía de una matriz de 4 × 4.** A la izquierda, la matriz con sus tres zonas: el bloque de 3 × 3 de arriba a la izquierda (escala, rotación y cizalla), la última columna con la traslación (tx, ty, tz) y la última fila 0, 0, 0, 1. A la derecha, el ejemplo de la traslación (3; 0; 0): un punto (1; 0; 0; 1) pasa a (4; 0; 0; 1), pero un vector (1; 0; 0; 0), con w = 0, no cambia.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-2))

La cuarta coordenada tiene otro uso. Con $w = 1$ el objeto es un **punto**: tiene posición, y la traslación lo mueve. Con $w = 0$ es un **vector** o una dirección: una flecha sin posición, a la que trasladar no le hace nada, porque la última columna se multiplica por cero. Es la distinción correcta: la diferencia de dos puntos es un vector ($1 - 1 = 0$) y un punto más un vector es un punto ($1 + 0 = 1$). En el capítulo 3 aparece un tercer valor: la proyección en perspectiva produce $w \neq 1$ y hay que **dividir entre $w$** para volver a tres coordenadas; esa división es la que hace que lo lejano se vea más chico.

### Las matrices en código

El renderizador del curso guarda cada matriz $4 \times 4$ como un `Float32Array` de 16 números **por columnas**, como pide WebGL: el elemento de la fila `f` y la columna `c` es `m[c * 4 + f]`. Por eso la traslación está en las posiciones 12, 13 y 14, la cuarta columna. Estas son las funciones de `mat.js`, el archivo de matrices que usa todo el curso:

```
function identidad() { var m = new Float32Array(16); m[0] = m[5] = m[10] = m[15] = 1; return m; }
function traslacion(tx, ty, tz) { var m = identidad(); m[12] = tx; m[13] = ty; m[14] = tz; return m; }
function escala(sx, sy, sz) { var m = identidad(); m[0] = sx; m[5] = sy; m[10] = sz; return m; }
function rotacionY(a) { // a en radianes
  var m = identidad(), c = Math.cos(a), s = Math.sin(a);
  m[0] = c; m[2] = -s; m[8] = s; m[10] = c;
  return m;
}
function mul(a, b) { // a · b
  var r = new Float32Array(16);
  for (var c = 0; c < 4; c++) for (var f = 0; f < 4; f++) {
    var s = 0;
    for (var k = 0; k < 4; k++) s += a[k * 4 + f] * b[c * 4 + k];
    r[c * 4 + f] = s;
  }
  return r;
}
function aplicar(m, p) { // m · (x, y, z, w); p de 4 componentes
  var r = [0, 0, 0, 0];
  for (var f = 0; f < 4; f++) r[f] = m[f] * p[0] + m[4 + f] * p[1] + m[8 + f] * p[2] + m[12 + f] * p[3];
  return r;
}
```

(`mat.js` incluye también `rotacionX`, `rotacionZ`, la transpuesta y la inversa.) Con ellas se escribe la primera pieza del *pipeline* del capítulo 1, la función que aplica una matriz a un vértice. Se queda con cuatro componentes porque, a partir del capítulo 3, la cuarta ya no será siempre 1:

```
function transformarVertice(m, p) { // p = [x, y, z] es un punto, así que w = 1
  return aplicar(m, [p[0], p[1], p[2], 1]); // devuelve [x', y', z', w']
}
var modelo = rotacionY(30 * Math.PI / 180);                 // la pose de la tetera
transformarVertice(modelo, [3.525, 2.49375, 0.25]);         // ≈ [3,178; 2,494; −1,546; 1]
```

## Componer transformaciones: el orden importa

> **Imagínalo así.** Para ir de casa a una tienda a dos cuadras al norte, «caminar dos cuadras al norte y girar a la derecha» y «girar a la derecha y caminar dos cuadras al norte» te dejan en lugares distintos. Cada instrucción actúa sobre el resultado de la anterior, y por eso el orden es parte de lo que se dice.

La gran ventaja de que todas sean matrices es que **una cadena de transformaciones es una sola matriz**: el producto. Si primero se aplica $S$ y luego $R$ y luego $T$ a un punto, el resultado es $T\,(R\,(S\,p)) = (T\,R\,S)\,p$. Así, el producto $M = T\,R\,S$ se calcula **una vez** y se aplica a los 1.568 vértices de la tetera, en lugar de tres transformaciones por vértice.

Hay que fijarse en cómo se lee: **de derecha a izquierda**. En $T\,R\,S\,p$, lo más cercano al punto es la escala, que se aplica primero; la traslación, la más lejana, se aplica al final. El producto de matrices **no es conmutativo**: $T\,R\,S \neq S\,R\,T$, y es la fuente más frecuente de errores en gráficos («mi objeto sale volando»).

Un ejemplo con números. Sea $p = (1; 0; 0)$, $T$ la traslación de $(3; 0; 0)$, $R$ la rotación de 90° alrededor de $z$ y $S$ la escala 2:

- $T\,R\,S\,p$: la escala lleva $p$ a $(2; 0; 0)$, la rotación a $(0; 2; 0)$ y la traslación a **$(3; 2; 0)$**.
- $S\,R\,T\,p$: la traslación lleva $p$ a $(4; 0; 0)$, la rotación a $(0; 4; 0)$ y la escala a **$(0; 8; 0)$**.

*Diagrama: **El orden importa.** Dos planos con los mismos tres pasos aplicados en orden distinto al punto p = (1; 0). A la izquierda, T·R·S·p: de (1; 0) a (2; 0) por la escala, a (0; 2) por la rotación y a (3; 2) por la traslación. A la derecha, S·R·T·p: de (1; 0) a (4; 0) por la traslación, a (0; 4) por la rotación y a (0; 8) por la escala. Con los mismos tres ingredientes, el punto termina en lugares muy distintos.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-3))

En código, con las funciones de arriba, queda así (los resultados salen con un pequeño error de redondeo de 32 bits):

```
var T = traslacion(3, 0, 0), R = rotacionZ(Math.PI / 2), S = escala(2, 2, 2);
var TRS = mul(T, mul(R, S));               // se aplica primero S
var SRT = mul(S, mul(R, T));               // se aplica primero T
transformarVertice(TRS, [1, 0, 0]);       // [3, 2, 0, 1]
transformarVertice(SRT, [1, 0, 0]);       // [0, 8, 0, 1]
```

La regla práctica de casi todo programa gráfico es la que usa la tetera del curso: el orden «**escalar, rotar, trasladar**», $M = T\,R\,S$. Primero se da forma al objeto alrededor de su propio origen, luego se orienta, y al final se coloca en el mundo. Si se traslada antes de rotar, la rotación gira el objeto alrededor del origen del mundo y lo lleva por un arco, no sobre sí mismo.

> **Laboratorio interactivo: Compón traslación, rotación y escala en distinto orden y mira el resultado y la matriz producto**
>
> Elige uno de los seis órdenes y mueve los controles. La F gris es la original; en azul está el resultado del orden elegido, con las posiciones intermedias punteadas; en naranja, el del orden inverso. Con los valores iniciales, T · R · S · p = (3; 2; 0) y S · R · T · p = (0; 8; 0). Mira cómo cambia la matriz producto, y qué columnas toca cada transformación. Pon la traslación en 0: rotar y escalar de forma uniforme sí conmutan, y el orden deja de importar. O pon la rotación en 0° y la escala en 1 a la vez, con lo que solo queda la traslación.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-lab-1

### Práctica (en el navegador): Mira en el navegador las mismas matrices de la sección con CSS

Los navegadores usan matrices de 4 × 4 por columnas, igual que el renderizador del curso: la propiedad `transform` de CSS (*Cascading Style Sheets*, hojas de estilo en cascada) es una cadena de transformaciones. No instala nada.

1. Abre una pestaña en blanco (`about:blank`) y la consola de las herramientas de desarrollo (F12 o Ctrl+Mayús+J; en macOS, Cmd+Opción+J).
2. Pega este código y pulsa Intro. Crea un elemento, le pone la cadena de CSS en el orden de la sección (CSS lee de derecha a izquierda, como las matrices) y pide la matriz resultante:

```
const e = document.createElement("div");
document.body.append(e);
e.style.transform = "translate(3px, 0) rotate(90deg) scale(2)";
console.log("T·R·S:", getComputedStyle(e).transform);
e.style.transform = "scale(2) rotate(90deg) translate(3px, 0)";
console.log("S·R·T:", getComputedStyle(e).transform);
e.style.transform = "rotateY(30deg)";
console.log("Ry 30°:", getComputedStyle(e).transform);
```

3. Compara con las matrices del capítulo.

**Qué observar:** `T·R·S` da `matrix(0, 2, -2, 0, 3, 0)`: son las columnas de la matriz del capítulo, la primera `(0; 2)`, la segunda `(-2; 0)` y la traslación `(3; 0)` al final; y `S·R·T` da `matrix(0, 2, -2, 0, 0, 6)`, con la traslación en otro lugar, aunque la parte de rotación y escala es la misma (en CSS el eje y apunta hacia abajo y las unidades son píxeles, así que la figura se ve girada, pero la aritmética es la del capítulo). Para `rotateY(30deg)` el navegador escribe `matrix3d(0.866025, 0, -0.5, 0, 0, 1, 0, 0, 0.5, 0, 0.866025, 0, 0, 0, 0, 1)`: los 16 números en el **mismo orden por columnas** de `mat.js`, y reconoces el coseno y el seno de 30° en las posiciones 0, 2, 8 y 10.

## Puntos, vectores y normales: por qué las normales se transforman con la inversa transpuesta

> **Imagínalo así.** Un globo con un dibujo de flechas perpendiculares a la superficie, las «agujas» de un erizo, se aplasta: la superficie se achata, y si las agujas se achataran con ella, quedarían inclinadas y dejarían de ser perpendiculares. Para que sigan perpendiculares tienen que hacer lo contrario de lo que hace la superficie: estirarse donde ella se achata.

Los vértices se transforman con $M$. Pero cada vértice de la tetera guarda también una **normal** (*normal*), la flecha de largo 1 que sale perpendicular a la superficie, y de ella dependerá toda la luz del capítulo 6. Una normal es una **dirección**, así que su $w$ es 0, y se ignora la traslación. La pregunta es qué matriz le toca.

La respuesta intuitiva, usar la misma $M$, es **incorrecta** cuando la matriz incluye una escala que no es uniforme (o una cizalla). Un caso con números: una superficie con tangente $t = (1; -1; 0)$ y normal $n = (1; 1; 0)$, que cumplen $t \cdot n = 0$. Se aplica una escala $(2; 1; 1)$. La tangente, un vector sobre la superficie, se transforma bien con $M$: da $(2; -1; 0)$. Pero la normal con $M$ da $(2; 1; 0)$, y su producto punto (*dot product*) con la tangente es $2 \cdot 2 + 1 \cdot (-1) = 3$: **ya no son perpendiculares**.

*Diagrama: **Normales y escala no uniforme.** A la izquierda, una superficie con su tangente t = (1; −1) y su normal n = (1; 1), perpendiculares. A la derecha, después de una escala (2; 1; 1): la tangente pasa a M·t = (2; −1); la normal transformada con la misma matriz da M·n = (2; 1), en naranja, que ya no es perpendicular a la tangente (producto punto 3); y con la inversa transpuesta da (0,5; 1), en verde, que sí lo es (producto punto 0).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-4))

Se busca una matriz $N$ tal que la normal transformada $N\,n$ siga perpendicular a la tangente transformada $M\,t$. La condición de perpendicularidad es que el producto punto sea cero, y se escribe $n^{\top} t = 0$. Entonces:

$$
(N\,n)^{\top}(M\,t) = n^{\top} N^{\top} M\,t = 0 \quad\text{si}\quad N^{\top} M = I \;\Longrightarrow\; N = (M^{-1})^{\top}.
$$

La matriz correcta para las normales es la **inversa transpuesta** (*inverse transpose*) de $M$, y en `mat.js` se llama `matrizNormal`. Con la escala $(2; 1; 1)$, la inversa es la escala $(0{,}5; 1; 1)$, que es su propia transpuesta, y la normal $(1; 1; 0)$ pasa a $(0{,}5; 1; 0)$: producto punto con la tangente $0{,}5 \cdot 2 + 1 \cdot (-1) = 0$. La intuición es la del globo: donde la superficie se estira, la normal se achata. Si la matriz es solo rotación y traslación, o una escala uniforme, el bloque de 3 × 3 de la inversa transpuesta es el propio bloque de 3 × 3 de $M$ (salvo un factor; la traslación no cuenta, porque la normal lleva $w = 0$), y el error no aparece; en cualquier otro caso, sí.

```
function transpuesta(m) { var r = new Float32Array(16); for (var c = 0; c < 4; c++) for (var f = 0; f < 4; f++) r[f * 4 + c] = m[c * 4 + f]; return r; }
function matrizNormal(m) { return transpuesta(inversa(m)); }   // inversa: Gauss-Jordan en mat.js

var Mesc = escala(2, 1, 1);
aplicar(Mesc, [1, 1, 0, 0]);                 // [2, 1, 0, 0]: la normal con M, mal
aplicar(matrizNormal(Mesc), [1, 1, 0, 0]);   // [0,5; 1; 0; 0]: con la inversa transpuesta, bien
```

Dos detalles prácticos. Primero, después de transformar la normal hay que **volver a normalizarla**, porque la inversa transpuesta no conserva el largo. Segundo, la `matrizNormal` se calcula **una vez por objeto**, en la CPU (*Central Processing Unit*, procesador central), y no por vértice; en los sombreadores (*shaders*) de los capítulos 8 y 9 se pasa como una matriz aparte (`normalMatrix`, o `mat3(transpose(inverse(model)))` en GLSL, *OpenGL Shading Language*, el lenguaje de los *shaders* de WebGL).

## Jerarquías y grafos de escena: el brazo que mueve la mano

> **Imagínalo así.** Cuando levantas el hombro, el codo, la muñeca y la mano suben contigo, sin que tengas que decírselo a cada uno. Cada parte del brazo se define respecto de la anterior: el antebrazo, «a tanta distancia del codo y girado tanto». El movimiento del hombro lo heredan todos los demás.

Una escena rara vez es una colección de objetos sueltos. Las ruedas de un auto giran con la rueda, pero también viajan con el auto; la taza va sobre la mesa; la mano está al final de un brazo. Se modela con una **jerarquía** (*hierarchy*): un árbol llamado **grafo de escena** (*scene graph*), donde cada nodo guarda una **matriz local**, su posición y orientación respecto de su padre. La matriz **global** de un nodo es el producto de las matrices locales de todos sus antepasados:

$$
M_{\text{nodo}} = M_{\text{raíz}} \cdot M_{\text{hijo}_1} \cdots M_{\text{padre}} \cdot M_{\text{local}}.
$$

El ejemplo de siempre es el **brazo articulado** (*articulated arm*): tres segmentos en un plano, de largos 2; 1,5 y 1, con ángulos de 30°, 45° y −60°, cada uno **relativo al anterior**. Cada segmento es «gira el ángulo $a_i$ y luego avanza su largo $L_i$ a lo largo de su propio eje x», o sea $R_z(a_i)\,T(L_i; 0; 0)$. Esa lectura de izquierda a derecha es la del sistema local del segmento; aplicada a un punto del segmento, la matriz actúa de derecha a izquierda: primero $T$ lo lleva al extremo y después $R_z$ lo gira. La matriz acumulada es el producto de esas piezas:

```
var L = [2, 1.5, 1], A = [30, 45, -60];       // largos y ángulos relativos, en grados
var acum = identidad(), juntas = [];
for (var i = 0; i < 3; i++) {
  acum = mul(acum, mul(rotacionZ(A[i] * Math.PI / 180), traslacion(L[i], 0, 0)));
  juntas.push(aplicar(acum, [0, 0, 0, 1]));   // el origen del sistema acumulado es la articulación
}
// codo (1,732; 1), muñeca (2,120; 2,449), punta de la mano (3,086; 2,708)
```

El codo queda en $(2\cos 30^\circ;\ 2\sin 30^\circ) = (1{,}732; 1)$. El segundo segmento apunta a $30^\circ + 45^\circ = 75^\circ$ y lo lleva a la muñeca, en $(2{,}120; 2{,}449)$. El tercero apunta a $75^\circ - 60^\circ = 15^\circ$ y termina en la punta de la mano, $(3{,}086; 2{,}708)$. Si giras solo el hombro, $M_1$ cambia, y como $M_2$ y $M_3$ la contienen, la muñeca y la mano **se mueven con él**: ese es el objetivo de la jerarquía. En robótica se llama **cinemática directa** (*forward kinematics*): dados los ángulos, dónde queda la mano. El problema inverso, dada la posición de la mano, qué ángulos poner, es la **cinemática inversa** (*inverse kinematics*), que se estudia en [Robótica, cap. 4 «Cinemática inversa y el jacobiano»](https://aaramirez.github.io/robotica/04-cinematica-inversa.html).

*Diagrama: **Un brazo de tres segmentos.** El brazo en el plano, con la base en (0; 0), el codo en (1,732; 1), la muñeca en (2,120; 2,449) y la mano en (3,086; 2,708). A la derecha, una tabla con los largos (2; 1,5; 1), los ángulos relativos (30°, 45° y −60°) y los absolutos (30°, 75° y 15°), y la cadena de matrices: M₁ = Rz(30°)·T(2), M₂ = M₁·Rz(45°)·T(1,5) y M₃ = M₂·Rz(−60°)·T(1).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-5))

Para recorrer un grafo de escena hace falta una cuenta: al visitar un nodo, se multiplica la matriz del padre por la local; al volver, se recupera la matriz del padre para el siguiente hermano. En código, la recursión lo hace sola; en el hardware antiguo y en OpenGL de antes, se hacía con una **pila de matrices** (*matrix stack*; `glPushMatrix` y `glPopMatrix`).

```
function dibujarNodo(nodo, matrizPadre) {
  var m = mul(matrizPadre, nodo.local);              // matriz acumulada = padre · local
  if (nodo.malla) dibujar(nodo.malla, m);            // aquí se usaría la matriz de modelo del nodo
  for (var i = 0; i < nodo.hijos.length; i++) dibujarNodo(nodo.hijos[i], m);
}
```

*Diagrama: **Recorrido de un grafo de escena.** A la izquierda, el árbol Base, Brazo, Antebrazo y Mano, y de la Mano cuelgan Dedo 1 y Dedo 2. A la derecha, la pila de matrices en siete pasos. En los pasos 1 a 4 se entra a cada nodo y se apila el producto con su matriz local, hasta tener cuatro matrices. En los pasos 5 y 6, cada dedo se apila, se dibuja y se desapila, y el otro dedo reutiliza la matriz de la Mano sin recalcularla. En el paso 7 se desapila todo.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-6))

Lo mismo ocurre en los motores de juegos y en las herramientas de animación: un personaje es un **esqueleto**, un árbol de huesos con matrices locales, y la animación mueve los ángulos de las articulaciones; el formato glTF (*GL Transmission Format*), de Khronos, que usan los modelos 3D de la web, lleva el grafo de escena y las animaciones así.

> **Laboratorio interactivo: Un brazo robótico de tres articulaciones: mueve cada una y mira cómo se propaga por la jerarquía**
>
> Mueve los tres controles y mira qué filas de la tabla se marcan: al girar el hombro se mueven el codo, la muñeca y la mano; al girar la muñeca, solo la mano. Con los valores iniciales la punta de la mano está en (3,086; 2,708) y su ángulo absoluto es 15°. Cambia al modo «sin jerarquía», donde cada ángulo es absoluto, y compara qué pasa al mover el hombro: el resto del brazo se traslada, pero no gira con él.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-lab-2

## Rotaciones en 3D: ángulos de Euler, bloqueo del cardán y cuaterniones

> **Imagínalo así.** Los aviones giran de tres maneras, y un piloto las ve como tres palancas: la **guiñada** (*yaw*) gira la nariz a la izquierda o a la derecha, el **cabeceo** (*pitch*) la sube o la baja, y el **alabeo** (*roll*) inclina las alas. Tres números, tres perillas: parece que bastan. Pero si las tres están anidadas, como los aros de una brújula de barco, hay una postura en que dos de los aros quedan alineados y una de las perillas deja de hacer lo que debería.

Una orientación en 3D tiene tres grados de libertad, y la forma más intuitiva de describirla es con **tres ángulos**, los **ángulos de Euler** (*Euler angles*): un giro alrededor de cada eje, uno detrás de otro. Hay un orden por convención; el del curso es $R = R_y(\text{guiñada})\,R_x(\text{cabeceo})\,R_z(\text{alabeo})$ (cuentan las 12 maneras de ordenar los ejes, y cada biblioteca elige la suya, por lo que conviene leer qué orden usa). Es compacto, fácil de editar a mano y es lo que muestran los editores como Blender o Unity en sus paneles. Pero tiene un defecto de fondo.

El defecto se llama **bloqueo del cardán** (*gimbal lock*), por los aros anidados (cardanes) que sostenían los giroscopios de los aviones y de las naves espaciales: cuando el aro del medio gira 90°, los otros dos quedan en el mismo eje. Con nuestro orden, ocurre cuando el cabeceo es $\pm 90^\circ$. Entonces la guiñada y el alabeo giran alrededor de **la misma recta**, y solo importa su diferencia: con cabeceo de 90°, las orientaciones $(30^\circ; 90^\circ; 0^\circ)$ y $(0^\circ; 90^\circ; -30^\circ)$ dan **exactamente la misma matriz**, igual que $(50^\circ; 90^\circ; 20^\circ)$. Se perdió un grado de libertad: no hay ningún par de ángulos que incline al avión «de lado» desde ahí sin mover algo más. Cerca del bloqueo, además, un movimiento pequeño pide cambios enormes de los ángulos, y por eso las animaciones se «sacuden».

*Diagrama: **Bloqueo del cardán.** Dos recuadros con los ejes de rotación. A la izquierda, con cabeceo de 0°, los tres ejes (guiñada hacia arriba, cabeceo hacia la derecha, alabeo hacia adelante) apuntan a direcciones distintas. A la derecha, con cabeceo de 90°, el eje de alabeo, que era el eje z y después de girar 90° con el cabeceo es (0; −1; 0), queda sobre el eje de guiñada, (0; 1; 0): dos de los tres ejes coinciden, y solo importa la diferencia entre guiñada y alabeo.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-diagrama-7))

La solución de la industria es dejar de usar tres ángulos para **componer** rotaciones, y usar los **cuaterniones** (*quaternions*), números de cuatro componentes que inventó William Rowan Hamilton en 1843. Una rotación de un ángulo $\theta$ alrededor de un eje unitario $u$ se guarda como

$$
q = \bigl(\cos\tfrac{\theta}{2};\ \sin\tfrac{\theta}{2}\,u\bigr) = (w;\ x, y, z),
$$

y un giro de 90° alrededor de $y$ es $q = (0{,}7071;\ 0;\ 0{,}7071;\ 0)$. Para componer dos rotaciones se multiplican sus cuaterniones (con una fórmula fija de 16 productos, la multiplicación de Hamilton), y para llevarlos a la matriz del *pipeline* se usa una fórmula de nueve términos con $w, x, y, z$. Los cuaterniones tienen varias ventajas:

- **No tienen bloqueo.** Cualquier rotación es un punto de una esfera de cuatro dimensiones, sin direcciones prohibidas.
- **Se interpolan bien.** Si quieres pasar de una orientación a otra, interpolar tres ángulos produce un camino con tirones y rodeos; la **interpolación esférica** (*slerp*, *spherical linear interpolation*) da el camino más corto a velocidad constante. Con $\cos\Omega = q_0 \cdot q_1$:

$$
\operatorname{slerp}(q_0, q_1, t) = \frac{\sin((1-t)\,\Omega)}{\sin\Omega}\,q_0 + \frac{\sin(t\,\Omega)}{\sin\Omega}\,q_1.
$$

Entre la rotación nula y un giro de 90° alrededor de $y$, a mitad de camino ($t = 0{,}5$), el resultado es el giro de 45°, $q = (0{,}9239;\ 0;\ 0{,}3827;\ 0)$. Si se interpolara cada componente sin más (*lerp*, interpolación lineal), el resultado tendría largo 0,9239 y no sería una rotación válida, y habría que normalizarlo. - **Son compactos y estables.** Cuatro números en vez de nueve; y acumular errores de redondeo se arregla renormalizando un vector, en vez de reortogonalizar una matriz.

Por eso las bibliotecas y los formatos guardan las rotaciones como cuaterniones, de glTF a Unity, Unreal o three.js (`Quaternion`), y dejan los ángulos de Euler para los controles que ve una persona. La regla práctica: **edita con ángulos, almacena y compón con cuaterniones**.

> **Laboratorio interactivo: Ángulos de Euler frente a cuaterniones: provoca el bloqueo del cardán y mira cómo lo evita el cuaternión**
>
> Mueve la guiñada, el cabeceo y el alabeo, o usa los botones. Lleva el cabeceo a 90° y mira cómo (30°; 90°; 0°) y (0°; 90°; −30°) dan la misma matriz, y cómo subir guiñada y alabeo a la vez no cambia nada. Con el control t, mira los dos caminos desde la orientación neutra: en el centro, interpolando los tres ángulos; a la derecha, con slerp. Prueba (90°; 90°; 90°): el camino de Euler da un rodeo mayor que el del cuaternión.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/02-transformaciones.html#02-lab-3

### Práctica (en la terminal): Comprueba con un programa las cifras del capítulo: orden, normales y bloqueo

Necesitas Node.js (`node --version` debe responder; la descarga está en [nodejs.org](https://nodejs.org/en/download)). El programa trae solo las funciones de matrices que usa y escribe en pantalla las cifras de las secciones anteriores. Trabaja en una carpeta nueva.

1. Guarda este archivo como `transformaciones.js`:

```
function identidad() { const m = new Float64Array(16); m[0] = m[5] = m[10] = m[15] = 1; return m; }
function mul(a, b) { const r = new Float64Array(16); for (let c = 0; c < 4; c++) for (let f = 0; f < 4; f++) { let s = 0; for (let k = 0; k < 4; k++) s += a[k * 4 + f] * b[c * 4 + k]; r[c * 4 + f] = s; } return r; }
function aplicar(m, p) { const r = [0, 0, 0, 0]; for (let f = 0; f < 4; f++) r[f] = m[f] * p[0] + m[4 + f] * p[1] + m[8 + f] * p[2] + m[12 + f] * p[3]; return r; }
function traslacion(x, y, z) { const m = identidad(); m[12] = x; m[13] = y; m[14] = z; return m; }
function escala(x, y, z) { const m = identidad(); m[0] = x; m[5] = y; m[10] = z; return m; }
function rotX(a) { const m = identidad(), c = Math.cos(a), s = Math.sin(a); m[5] = c; m[6] = s; m[9] = -s; m[10] = c; return m; }
function rotY(a) { const m = identidad(), c = Math.cos(a), s = Math.sin(a); m[0] = c; m[2] = -s; m[8] = s; m[10] = c; return m; }
function rotZ(a) { const m = identidad(), c = Math.cos(a), s = Math.sin(a); m[0] = c; m[1] = s; m[4] = -s; m[5] = c; return m; }
const rad = (g) => g * Math.PI / 180;
const r2 = (v) => v.map((x) => Math.round(x * 1000) / 1000);

// 1. El orden importa
const T = traslacion(3, 0, 0), R = rotZ(rad(90)), S = escala(2, 2, 2);
console.log("T·R·S·p =", r2(aplicar(mul(T, mul(R, S)), [1, 0, 0, 1])));
console.log("S·R·T·p =", r2(aplicar(mul(S, mul(R, T)), [1, 0, 0, 1])));

// 2. Las normales con una escala (2; 1; 1): con M y con la inversa transpuesta (aquí, la escala 0,5; 1; 1)
console.log("normal con M:", r2(aplicar(escala(2, 1, 1), [1, 1, 0, 0])));
console.log("normal con (M^-1)^T:", r2(aplicar(escala(0.5, 1, 1), [1, 1, 0, 0])));

// 3. El brazo de tres segmentos
let acum = identidad();
[[2, 30], [1.5, 45], [1, -60]].forEach(([largo, ang]) => {
  acum = mul(acum, mul(rotZ(rad(ang)), traslacion(largo, 0, 0)));
  console.log("articulación:", r2(aplicar(acum, [0, 0, 0, 1])).slice(0, 2));
});

// 4. Bloqueo del cardán con el orden Ry · Rx · Rz
const euler = (y, x, z) => mul(rotY(rad(y)), mul(rotX(rad(x)), rotZ(rad(z))));
const dif = (a, b) => Math.max(...a.map((v, i) => Math.abs(v - b[i])));
console.log("(30;90;0) frente a (0;90;-30):", dif(euler(30, 90, 0), euler(0, 90, -30)).toExponential(1));
const cab = 80; // prueba también 89 y 70
console.log(`(30;${cab};0) frente a (0;${cab};-30):`, dif(euler(30, cab, 0), euler(0, cab, -30)).toFixed(3));
```

2. Ejecútalo:

```
node transformaciones.js
```

3. Cambia `cab` de 80 a 89 y a 70 y vuelve a ejecutar.

**Qué observar:** las dos primeras líneas dan `[3, 2, 0, 1]` y `[0, 8, 0, 1]`; las normales dan `[2, 1, 0, 0]` con $M$ y `[0.5, 1, 0, 0]` con la inversa transpuesta; el brazo imprime `[1.732, 1]`, `[2.12, 2.449]` y `[3.086, 2.708]`. En el bloqueo, con cabeceo de 90° la diferencia es de un orden de 1e-17, o sea cero salvo el redondeo: las dos orientaciones son la misma matriz. Con 80° la diferencia es de 0,087; con 70°, de 0,171, y con 89°, de 0,009: la diferencia se va a cero a medida que el cabeceo se acerca a 90°. El bloqueo no aparece de golpe, sino que los dos ejes se acercan hasta confundirse.

> **En la práctica.** **Dónde vive esto hoy.** Cada objeto de cada cuadro de un juego o de un programa 3D lleva una matriz de modelo de 4 × 4, y la GPU (*Graphics Processing Unit*, procesador gráfico) recibe el producto de las matrices ya hecho, como veremos en los capítulos 8 y 9. Las bibliotecas (three.js, Babylon.js, `glm` en C++, `gl-matrix` en JavaScript) traen exactamente las funciones de este capítulo, con el mismo orden por columnas. Los editores de modelos 3D y los motores de juego guardan los árboles de objetos como grafos de escena, y los personajes como esqueletos de huesos con cuaterniones. En robótica y en realidad aumentada, la misma cadena de matrices dice dónde está la pinza de un brazo o la cámara de un teléfono. Y CSS 3D, el `transform` de las páginas web, es el mismo álgebra aplicada a elementos de una página.

## La idea clave

Con **coordenadas homogéneas** toda transformación afín (escala, rotación, cizalla y traslación) es una **matriz de 4 × 4**, y una cadena de transformaciones es su **producto**, que se lee **de derecha a izquierda** y no conmuta: $T\,R\,S\,p = (3; 2; 0)$, pero $S\,R\,T\,p = (0; 8; 0)$. Los puntos llevan $w = 1$ y las direcciones, $w = 0$. Las normales se transforman con la **inversa transpuesta**, porque con una escala no uniforme la misma matriz las deja de volver perpendiculares. Una jerarquía acumula matrices de padre a hijo, y una rotación se compone y se interpola mejor con un **cuaternión** que con tres ángulos de Euler, que sufren el bloqueo del cardán.

## Pruébate

### Pruébate

- **¿Por qué la traslación no se puede escribir como una matriz de 3 × 3, y qué se hace para que sea una multiplicación?**
  Respuesta: Una matriz de 3 × 3 es lineal y deja el origen fijo, y trasladar lo mueve. Se agrega una cuarta coordenada, $w = 1$, y la traslación pasa a la última columna de una matriz de 4 × 4.
- **Con $p = (1; 0; 0)$, la traslación de $(3; 0; 0)$, la rotación de 90° en $z$ y la escala 2, ¿cuánto valen $T\,R\,S\,p$ y $S\,R\,T\,p$, y por qué difieren?**
  Respuesta: $T\,R\,S\,p = (3; 2; 0)$ (primero escala, luego rota, al final traslada) y $S\,R\,T\,p = (0; 8; 0)$ (la escala final también agranda la traslación). La multiplicación de matrices no conmuta.
- **¿Qué valor de $w$ tiene un punto y cuál una dirección, y qué le hace a cada una la traslación?**
  Respuesta: Un punto lleva $w = 1$ y la traslación lo mueve; una dirección lleva $w = 0$ y la traslación no la cambia, porque la última columna se multiplica por 0.
- **Una superficie se escala $(2; 1; 1)$. ¿En qué se convierte la normal $(1; 1; 0)$ con la matriz del objeto y con la inversa transpuesta, y cuál sigue perpendicular a la tangente $(2; -1; 0)$?**
  Respuesta: Con $M$ da $(2; 1; 0)$, con producto punto 3 con la tangente; con la inversa transpuesta da $(0{,}5; 1; 0)$, con producto punto 0. Solo la segunda sigue perpendicular.
- **En el brazo de largos 2; 1,5 y 1 y ángulos relativos 30°, 45° y −60°, ¿cuál es el ángulo absoluto de la mano y dónde queda el codo?**
  Respuesta: El ángulo absoluto es $30° + 45° - 60° = 15°$. El codo queda en $(2\cos 30°;\ 2\sin 30°) = (1{,}732; 1)$.
- **¿Qué ocurre con los ángulos de Euler cuando el cabeceo es 90°, y cómo se llama?**
  Respuesta: Se produce el bloqueo del cardán: la guiñada y el alabeo giran alrededor del mismo eje y solo importa su diferencia, por lo que se pierde un grado de libertad. Por ejemplo, $(30°; 90°; 0°)$ y $(0°; 90°; -30°)$ dan la misma matriz.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se extraen la traslación, la rotación y la escala de una matriz de 4 × 4 ya compuesta (descomposición de una matriz)?
   Pista: busca «decompose transformation matrix translation rotation scale».
2. ¿Cómo se resuelve la cinemática inversa para un brazo de tres segmentos, por ejemplo con el algoritmo FABRIK?
   Pista: busca «inverse kinematics FABRIK».
3. ¿Por qué $q$ y $-q$ representan la misma rotación, y cómo afecta a la interpolación con slerp?
   Pista: busca «quaternion double cover slerp shortest path».
4. ¿Qué diferencia hay entre los ángulos de Euler «propios» y los de Tait-Bryan?
   Pista: busca «Tait-Bryan angles Euler angles conventions».
5. ¿Qué son los cuaterniones duales y para qué se usan en la animación de personajes (*skinning*)?
   Pista: busca «dual quaternion skinning».

## Para saber más

### Para saber más

- [Quaternions and 3D rotation, explained interactively](https://www.3blue1brown.com/lessons/quaternions-and-3d-rotation) · la lección interactiva de 3Blue1Brown y Ben Eater sobre cuaterniones, en inglés
- [Visualizing quaternions](https://eater.net/quaternions) · la herramienta interactiva de Ben Eater para jugar con cuaterniones, en inglés
- [OpenGL Transformation](https://www.songho.ca/opengl/gl_transform.html) · explicación de las matrices de modelo, vista y proyección y de sus convenciones, en inglés
- [OpenGL Quaternions](https://www.songho.ca/opengl/gl_quaternion.html) · cuaterniones y su relación con las matrices de rotación, en inglés
- [Transforming Normals](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/geometry/transforming-normals.html) · por qué las normales usan la inversa transpuesta, con ejemplos, en inglés
- [Gimbal lock](https://en.wikipedia.org/wiki/Gimbal_lock) · el artículo de Wikipedia, con la historia y las animaciones, en inglés
