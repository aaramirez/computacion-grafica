---
titulo: "Rasterizado, visibilidad y antialiasing"
curso: "Computación gráfica"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/computacion-grafica/04-rasterizado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Rasterizado, visibilidad y antialiasing

*El capítulo anterior dejó cada vértice de la tetera convertido en un punto de una imagen de 320 × 240. Falta lo que hace una GPU millones de veces por cuadro: decidir qué píxeles cubre un triángulo, qué valor tiene cada dato en cada uno de ellos y cuál de los triángulos que caen en un mismo píxel es el que se ve. Este capítulo lo escribe en el renderizador: una línea con Bresenham, un triángulo con funciones de arista (los 53 píxeles que cubre el triángulo A, B, C del capítulo), coordenadas baricéntricas, corrección de perspectiva, recorte, *z-buffer* y los dos antialiasing que usan las GPU.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/04-rasterizado.html.

El material de Computación está en proceso de curado: puede tener errores.

## Líneas: el algoritmo de Bresenham

> **Imagínalo así.** En un papel cuadriculado quieres dibujar una diagonal suave pintando cuadritos enteros, sin lápiz de punta fina. Avanzas un cuadrito a la derecha cada vez. Y en cada paso te preguntas: ¿la recta ideal pasa más cerca del cuadrito de esta fila o del de la de arriba? Si te vas desviando de la recta, subes de fila y compensas. Es contabilidad: llevas la cuenta de cuánto te has desviado y la saldas cuando pasa de la mitad de un cuadrito.

**Rasterizar** (*rasterization*) es convertir una figura geométrica (una línea, un triángulo) en los píxeles que la representan. La figura más simple es la línea. El [capítulo 3](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html) usó una versión ingenua (DDA, *digital differential analyzer*, analizador diferencial digital) que calculaba la y con una proporción decimal en cada paso. El algoritmo de **Bresenham** (*Bresenham's line algorithm*) hace lo mismo con **aritmética de enteros**: sumas, restas y comparaciones. Lo desarrolló Jack Bresenham en IBM en 1962 para un trazador de gráficos (*plotter*).

La idea: de (x₀, y₀) a (x₁, y₁), sea dx = |x₁ − x₀| y dy = −|y₁ − y₀| (se guarda negativo por comodidad). Se lleva un **error acumulado** `err`, que parte de dx + dy y mide cuánto se aleja el píxel actual de la recta ideal. En cada paso se dibuja el píxel, y con `e2 = 2·err` (el doble evita las fracciones de medio píxel) se decide: si `e2 ≥ dy`, se avanza en x; si `e2 ≤ dx`, se avanza en y; si ambas, en diagonal. El mismo código sirve para los ocho octantes porque `sx` y `sy` guardan el sentido:

```
// Bresenham: solo aritmética de enteros. err acumula cuánto se desvía la recta ideal de la fila actual.
function dibujarLinea(img, x0, y0, x1, y1, color) {
  var dx = Math.abs(x1 - x0), dy = -Math.abs(y1 - y0);
  var sx = x0 < x1 ? 1 : -1, sy = y0 < y1 ? 1 : -1;
  var err = dx + dy;
  while (true) {
    if (x0 >= 0 && x0 < img.ancho && y0 >= 0 && y0 < img.alto) ponerPixel(img, x0, y0, color[0], color[1], color[2]);
    if (x0 === x1 && y0 === y1) break;
    var e2 = 2 * err;
    if (e2 >= dy) { err += dy; x0 += sx; }
    if (e2 <= dx) { err += dx; y0 += sy; }
  }
}
```

Con la firma del capítulo anterior (los extremos son enteros), esta función reemplaza a la DDA sin tocar `dibujarAlambre`. Para la línea de (1, 1) a (11, 5), dx = 10, dy = −4 y err = 6, y el algoritmo elige **11 píxeles**, uno por columna (porque |dx| > |dy|): (1,1) (2,1) (3,2) (4,2) (5,3) (6,3) (7,3) (8,4) (9,4) (10,5) (11,5). El primer paso, por ejemplo: err = 6, e2 = 12; como 12 ≥ −4, x avanza y err pasa a 2; como 12 no es ≤ 10, y se queda. En el segundo, err = 2 y e2 = 4: avanzan x y y a la vez.

*Diagrama: **Bresenham, píxel por píxel.** A la izquierda, una cuadrícula de píxeles con la recta ideal entre los centros de (1, 1) y (11, 5) como línea discontinua, y rosa los 11 píxeles que elige el algoritmo. A la derecha, la traza: para cada píxel, el valor de `err`, el de `e2` y qué coordenada avanza (x, o x e y a la vez). Debajo, las dos reglas: si e2 ≥ dy avanza x y se suma dy al error; si e2 ≤ dx avanza y y se suma dx.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-1))

Las GPU de hoy usan reglas propias para las líneas, pero Bresenham muestra una idea que reaparece en todo el capítulo: **decidir a cada paso con cuentas baratas, acumulando un error**.

## Triángulos con funciones de arista y la regla de arriba a la izquierda

> **Imagínalo así.** Una valla recta divide el campo en dos: de un lado, el pasto; del otro, el barro. Si te paras en un punto y te preguntas «¿de qué lado de la valla estoy?», la respuesta es un signo. Un triángulo son tres vallas: un punto está dentro del triángulo si está del lado «bueno» de las tres. Para decidir qué píxeles cubre un triángulo, basta ir preguntándole a cada píxel de la zona si está del lado correcto de cada valla.

Un triángulo se rasteriza respondiendo, para el **centro** de cada píxel, si cae dentro. La respuesta sale de las **funciones de arista** (*edge functions*), propuestas por Juan Pineda en 1988 para rasterizar en paralelo. Para la arista que va de `a` a `b` y un punto `p`:

$$
E(a, b, p) = (b_x - a_x)(p_y - a_y) - (b_y - a_y)(p_x - a_x)
$$

Es el producto cruz de los vectores a→b y a→p, es decir, **el doble del área con signo** del triángulo (a, b, p). El signo dice de qué lado de la recta a→b está p. Con y hacia abajo, como en la pantalla, E es positiva si a→b→p da vuelta en el sentido de las agujas del reloj en la imagen.

```
// Función de arista: el doble del área con signo del triángulo (a, b, p). Con y hacia abajo es positiva
// cuando a → b → p da vuelta en el sentido de las agujas del reloj en la pantalla.
function funcionArista(a, b, p) {
  return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0]);
}
```

Tómese el **triángulo A, B, C** que usa el capítulo, en una cuadrícula de 16 × 12 píxeles: A (1,2; 1,4), B (13,6; 3,8) y C (5,4; 10,6). Su función E_AB evaluada en el vértice C vale 104: es el doble del área, así que el **área es 52 píxeles²**. Como es positiva, A→B→C va en sentido horario en la pantalla, y el interior es la región donde las tres funciones, E_BC, E_CA y E_AB, son positivas. Para el centro del píxel (6, 5), (6,5; 5,5), las tres valen 34,34, 31,54 y 38,12, y suman 104: está dentro. Para el centro del píxel (11, 8), (11,5; 8,5), E_BC vale −24,26: está fuera.

El rasterizador completo recorre solo la **caja envolvente** (*bounding box*) del triángulo, y no toda la imagen: aquí, de la columna 1 a la 14 y de la fila 1 a la 11, 154 píxeles de los que 53 resultan cubiertos. Con el triángulo A, B, C, los **53 centros** cubiertos son estos (`#` cubierto, `.` fuera):

```
................
.#..............
..#####.........
..##########....
...##########...
...#########....
....######......
....#####.......
....####........
.....##.........
.....#..........
................
```

*Diagrama: **Lo que hace el rasterizador con cada píxel.** Seis pasos numerados, de arriba abajo: ① recorrer la caja envolvente del triángulo; ② tomar el centro del píxel; ③ evaluar las tres funciones de arista; ④ si alguna es negativa, el píxel queda fuera y se pasa al siguiente; ⑤ si alguna vale 0, solo cuenta cuando esa arista es de arriba o de la izquierda; ⑥ si no, está dentro: se calculan los pesos y se pinta. La flecha discontinua vuelve al paso 1 con el píxel siguiente. Con el triángulo A, B, C son 154 centros revisados y 53 que llegan al paso 6.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-8))

*Diagrama: **El triángulo A, B, C en la cuadrícula.** La cuadrícula de 16 × 12 píxeles con los vértices A (1,2; 1,4), B (13,6; 3,8) y C (5,4; 10,6). Cada punto es el centro de un píxel; los 53 cuyo centro cae dentro del triángulo están sombreados. A la derecha, el cálculo para el píxel (6, 5), que da tres valores positivos (34,34; 31,54; 38,12) y está dentro, y para el píxel (11, 8), donde E_BC es negativa y queda fuera. Al pie, la regla del borde.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-2))

Esta forma de rasterizar tiene dos virtudes que explican por qué la usan las GPU: cada píxel se decide **sin mirar a los demás** (se puede hacer en paralelo, como pide el [capítulo 9 de Computación paralela](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html)), y E cambia en una constante al pasar de un píxel al siguiente, así que dentro de una fila se actualiza con una suma. Las GPU, además, calculan las funciones con enteros de **punto fijo** (*fixed point*: números con parte decimal guardados como enteros, con un número fijo de decimales), para que E = 0 sea exacto.

Queda un caso. ¿Qué pasa si el centro de un píxel cae **justo sobre una arista** (E = 0)? Si dos triángulos comparten esa arista (en una malla es lo normal), los dos lo reclamarían: el píxel se pintaría dos veces, y con transparencia se mezclaría dos veces. Y si ninguno lo reclama, queda un hueco. La **regla de arriba a la izquierda** (*top-left rule*) lo resuelve: un centro sobre una arista se cuenta solo si esa arista es de **arriba** (horizontal, con el triángulo debajo) o de la **izquierda** (con el triángulo a su derecha). Una arista compartida es de arriba o de la izquierda para uno de los dos triángulos y no para el otro, así que cada píxel de la frontera es de uno y de nadie más. Direct3D (la interfaz gráfica de Microsoft) la exige en sus reglas de rasterización. En el triángulo A, B, C ningún centro cae sobre una arista y la regla no cambia el conteo; el laboratorio de más abajo te deja provocarlo.

```
// Regla de arriba a la izquierda, con el triángulo ya orientado para que su interior sea E > 0:
// una arista es «de arriba» si es horizontal y va hacia la derecha, y «de la izquierda» si sube.
function esSupIzq(a, b) {
  return (b[1] === a[1] && b[0] > a[0]) || b[1] < a[1];
}
```

### Práctica (en la terminal): Dibuja un triángulo con funciones de arista y cuenta los centros cubiertos

Necesitas Node.js (nodejs.org, gratuito; comprueba con `node --version`). El programa recorre una cuadrícula de 16 × 12 píxeles y escribe un `#` en cada centro que cae dentro del triángulo.

1. Guarda este programa como `triangulo.js`:

```
// triangulo.js: qué centros de píxel caen dentro de un triángulo, con las funciones de arista.
// Uso: node triangulo.js [ax ay bx by cx cy]   (coordenadas de píxel, y hacia abajo; por omisión A, B, C del capítulo)
// Si A, B, C van en sentido contrario, el programa intercambia B y C, y λB y λC se intercambian con ellos.
var n = process.argv.slice(2).map(Number);
var A = n.length === 6 ? [n[0], n[1]] : [1.2, 1.4], B = n.length === 6 ? [n[2], n[3]] : [13.6, 3.8], C = n.length === 6 ? [n[4], n[5]] : [5.4, 10.6];
function funcionArista(a, b, p) { return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0]); }
var area2 = funcionArista(A, B, C);
if (area2 < 0) { var t = B; B = C; C = t; area2 = -area2; }      // ordenarlos para que el interior sea E > 0
var cuenta = 0, filas = [];
for (var j = 0; j < 12; j++) {
  var fila = "";
  for (var i = 0; i < 16; i++) {
    var p = [i + 0.5, j + 0.5];
    var dentro = funcionArista(B, C, p) >= 0 && funcionArista(C, A, p) >= 0 && funcionArista(A, B, p) >= 0;
    fila += dentro ? "#" : "."; if (dentro) cuenta++;
  }
  filas.push(fila);
}
console.log(filas.join("\n"));
console.log("área " + area2 / 2 + " píxeles², centros cubiertos: " + cuenta);
var p65 = [6.5, 5.5];
console.log("píxel (6, 5): λ = (" + [funcionArista(B, C, p65), funcionArista(C, A, p65), funcionArista(A, B, p65)].map(function (e) { return (e / area2).toFixed(4); }).join("; ") + ")");
```

2. Ejecútalo con el triángulo del capítulo y después con otro, de vértices enteros, cuyas aristas pasan por centros de píxel:

```
node triangulo.js
node triangulo.js 2 2 10 2 4 8
```

3. Cambia los dos `>= 0` de la línea de `dentro` por `> 0` y vuelve a correr el segundo ejemplo.

**Qué observar:** la primera ejecución dibuja la cuadrícula de la sección y escribe «área 52 píxeles², centros cubiertos: 53» y, para el píxel (6, 5), λ = (0,3302; 0,3033; 0,3665). El segundo triángulo cubre 28 centros con `>= 0` y solo 20 con `> 0`: los 8 de diferencia son centros que caen justo sobre una arista (E = 0). Con `>=` el borde se cuenta siempre y dos triángulos vecinos se lo disputarían; con `>` nunca, y quedarían huecos. La regla de arriba a la izquierda decide uno por uno.

## Coordenadas baricéntricas e interpolación de atributos

> **Imagínalo así.** Una **bandeja triangular** está apoyada en tres dedos, uno en cada esquina, pones una bolita en un punto cualquiera. La bandeja se inclina y cada dedo siente una parte del peso. Un dedo siente más peso cuanto más cerca está la bolita de su esquina, y los tres pesos suman el total. Esos tres porcentajes son las coordenadas baricéntricas del punto: cuánto «pesa» cada vértice allí.

Las **coordenadas baricéntricas** (*barycentric coordinates*) de un punto p en un triángulo ABC son tres números (λA, λB, λC) que suman 1 y dicen cuánto pesa cada vértice en ese punto: $p = \lambda_A A + \lambda_B B + \lambda_C C$. Salen de las funciones de arista del apartado anterior, porque cada una es un doble área, y el peso de un vértice es la fracción del área que ocupa el subtriángulo **opuesto** a él:

$$
\lambda_A = \frac{E_{BC}(p)}{E_{AB}(C)}, \qquad \lambda_B = \frac{E_{CA}(p)}{E_{AB}(C)}, \qquad \lambda_C = \frac{E_{AB}(p)}{E_{AB}(C)}
$$

No hay que calcular nada nuevo: son las tres funciones que el rasterizador ya evaluó, divididas entre el doble del área, 104. Para el centro del píxel (6, 5): (λA; λB; λC) = (34,34 / 104; 31,54 / 104; 38,12 / 104) = **(0,3302; 0,3033; 0,3665)**, que suman 1. El punto está dentro del triángulo si y solo si los tres pesos están entre 0 y 1; si uno es negativo, el punto está fuera, del lado opuesto a ese vértice.

*Diagrama: **Los pesos son cocientes de áreas.** El triángulo A, B, C con el punto P = (6,5; 5,5) unido a los tres vértices, que lo parte en tres triángulos: PBC, frente a A, con área 17,17; PCA, frente a B, con 15,77; PAB, frente a C, con 19,06; el total es 52. Los pesos son 17,17/52 = 0,3302, 15,77/52 = 0,3033 y 19,06/52 = 0,3665. Con rojo en A, verde en B y azul en C, el color en P es (84; 77; 93).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-3))

Lo que da valor a las baricéntricas es que sirven para **interpolar cualquier dato** guardado en los vértices: el color, las coordenadas de textura u y v, la normal, la profundidad. Si cada vértice trae un atributo, su valor en p es la mezcla con los pesos: $a(p) = \lambda_A a_A + \lambda_B a_B + \lambda_C a_C$. Con rojo (255, 0, 0) en A, verde (0, 255, 0) en B y azul (0, 0, 255) en C, el píxel (6, 5) recibe (0,3302 · 255; 0,3033 · 255; 0,3665 · 255) = **(84; 77; 93)**: un gris morado, mezcla de los tres. Es el sombreado de Gouraud del [capítulo 6](https://aaramirez.github.io/computacion-grafica/06-sombreado.html), que interpola el color calculado en los vértices.

En el renderizador, un vértice de pantalla es un arreglo `[x, y, z, w, ...atributos]`: las cuatro primeras componentes son lo que devuelve `aPantalla` (píxel x e y, profundidad en coordenadas normalizadas del dispositivo, NDC por *normalized device coordinates*, y w), y detrás van los atributos que se interpolan. El rasterizador recibe una función **sombreador** que convierte los atributos de un píxel en un color; es el papel que en una GPU juega el *shader* de fragmentos (el programa que corre por cada píxel que cubre un triángulo). El centro de la función, hasta aquí, es:

```
var l0 = e0 / area, l1 = e1 / area, l2 = e2 / area;                    // baricéntricas
for (var a = 0; a < n; a++) atr[a] = l0 * v0[4 + a] + l1 * v1[4 + a] + l2 * v2[4 + a];
var color = sombreador(atr);
```

Con eso, el triángulo A, B, C de colores se dibuja con una sola llamada (más abajo está la función completa; con w = 1 en los tres vértices, no hay perspectiva):

```
var A = [1.2, 1.4, 0, 1, 255, 0, 0], B = [13.6, 3.8, 0, 1, 0, 255, 0], C = [5.4, 10.6, 0, 1, 0, 0, 255];
dibujarTriangulo(img, null, A, B, C, function (atr) { return atr; });    // el atributo ya es el color
```

> **Laboratorio interactivo: Un triángulo sobre una cuadrícula de píxeles grandes: arrastra sus vértices y mira qué píxeles se encienden y sus coordenadas baricéntricas**
>
> Al empezar ves el triángulo A, B, C de la sección: 53 píxeles encendidos, área 52 y, para el píxel (6, 5), las baricéntricas (0,3302; 0,3033; 0,3665) y el color (84; 77; 93). Arrastra un vértice y mira cuántos píxeles se encienden. Haz clic en otro píxel y lee sus pesos: en el borde de afuera uno se vuelve negativo. Marca «Ajustar los vértices a la cuadrícula», o pulsa «Ejemplo: el borde compartido pasa por centros»: el triángulo vecino B, D, C comparte con el primero una arista que pasa justo por seis centros de píxel. Cambia la regla del borde: con «Se cuenta siempre» seis píxeles se pintan dos veces (×2), con «Nunca se cuenta» quedan seis huecos (∅), y con la regla de arriba a la izquierda cada uno es de un solo triángulo.
>
> Arrastra los vértices A, B y C (y D, si agregas el vecino) o elígelos con las teclas A, B, C y D y muévelos con las flechas. Haz clic en un píxel para ver sus coordenadas baricéntricas. Un píxel se enciende si su *centro* (i + 0,5; j + 0,5) cae dentro: las tres funciones de arista son positivas. Con vértices en la cuadrícula, algunos centros caen justo sobre una arista (E = 0): ahí actúa la regla del borde.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-lab-1

## Interpolación con corrección de perspectiva

> **Imagínalo así.** Los durmientes de una vía de tren están a la misma distancia uno de otro. Pero en una foto, los más lejanos se apretujan: la distancia entre durmientes lejanos se ve mucho menor. Si pintaras la foto repartiendo los durmientes con igual separación en el papel, quedaría una vía imposible, con todos los durmientes parejos. Interpolar un atributo de forma lineal en la pantalla es hacer eso.

Hay un problema con lo que se acaba de hacer. Las baricéntricas se calculan **en la pantalla**, pero la perspectiva no es lineal en la pantalla: dos puntos que están a igual distancia en el mundo se ven más juntos cuanto más lejos estén. Si un triángulo tiene un vértice cerca (w = 1) y otro lejos (w = 4), el punto que está a mitad de camino **en la pantalla** no está a mitad de camino **en el mundo**: está mucho más cerca del vértice cercano. Interpolar u linealmente en la pantalla daría u = 0,5 en ese punto; pero la textura, que está pegada al mundo, ya está en u = 0,2 allí. El resultado de ignorarlo es una textura que se tuerce, y es muy visible en un piso con ajedrez.

La solución usa un hecho del capítulo 3: lo que sí es lineal en la pantalla es **1/w**. Y por lo tanto también lo es *a/w* para cualquier atributo *a* que sea lineal en el mundo. Entonces: se interpolan, con las baricéntricas de pantalla, *a/w* y 1/w, y se dividen:

$$
a(p) = \frac{\lambda_A\,a_A/w_A + \lambda_B\,a_B/w_B + \lambda_C\,a_C/w_C}{\lambda_A/w_A + \lambda_B/w_B + \lambda_C/w_C}
$$

Con el ejemplo del segmento de A (u = 0, w = 1) a B (u = 1, w = 4), a mitad de camino en pantalla (λ = ½ y ½): u = (0,5 · 0/1 + 0,5 · 1/4) / (0,5/1 + 0,5/4) = 0,125 / 0,625 = **0,2**, no 0,5. Es equivalente a reemplazar las baricéntricas de pantalla por **baricéntricas corregidas** (cada λᵢ/wᵢ entre la suma), que cuestan una división por píxel:

```
var c0 = l0, c1 = l1, c2 = l2;
if (corregir !== false) {                                              // corrección de perspectiva
  var d = l0 / v0[3] + l1 / v1[3] + l2 / v2[3];
  c0 = l0 / v0[3] / d; c1 = l1 / v1[3] / d; c2 = l2 / v2[3] / d;
}
for (var a = 0; a < n; a++) atr[a] = c0 * v0[4 + a] + c1 * v1[4 + a] + c2 * v2[4 + a];
```

*Diagrama: **Lineal frente a corregida.** Dos tiras de ajedrez entre un vértice A cercano (u = 0, w = 1) y uno B lejano (u = 1, w = 4). Arriba, con interpolación lineal en la pantalla: las casillas son iguales, lo que es incorrecto. Abajo, con corrección de perspectiva: las casillas se estrechan hacia el vértice lejano. La línea discontinua marca la mitad del camino en la pantalla: u = 0,5 arriba y u = 0,2 abajo. Debajo, u en cinco posiciones: lineal, 0; 0,25; 0,5; 0,75; 1. Correcta, 0; 0,0769; 0,2000; 0,4286; 1.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-4))

Es lo que hace una GPU con todos los datos que pasan del *shader* de vértices al de fragmentos (los *varyings*): son perspectiva-correctos por omisión. GLSL (*OpenGL Shading Language*, el lenguaje de los *shaders* de OpenGL) de escritorio tiene un calificador, `noperspective`, para pedir lo contrario. La primera PlayStation (1994), en cambio, interpolaba las coordenadas de textura de forma lineal en la pantalla, sin corrección, y por eso las texturas de sus juegos se doblaban y «nadaban» cuando la cámara se acercaba a un muro. Si w es igual en los tres vértices (una proyección ortográfica, o un triángulo paralelo a la pantalla) las dos interpolaciones coinciden.

La profundidad, en cambio, **no** necesita corrección: z en el NDC ya es lineal en la pantalla, por lo que se interpola con las baricéntricas de pantalla tal cual, y es lo que usa el *z-buffer* de más abajo.

## Recorte de triángulos contra el volumen de visión: Sutherland-Hodgman

> **Imagínalo así.** Con unas tijeras y una regla recortas una figura de papel a lo largo de una línea: lo que queda del lado de afuera se tira. Si la figura es un triángulo y la línea cruza dos de sus lados, lo que queda ya no es un triángulo sino un cuadrilátero. Para recortar contra seis líneas, se hace una a la vez, con lo que sobró de la anterior.

Un triángulo que cruza el borde del **volumen de visión** (*view volume*, la pirámide truncada de lo que la cámara alcanza a ver) hay que **recortarlo** (*clipping*). El caso crítico es el plano cercano: un vértice detrás de la cámara tiene w ≤ 0, y el capítulo anterior mostró que dividir entre eso no tiene sentido. El piso de la escena lo muestra: tiene 20 unidades de lado y sus dos esquinas cercanas están en z = 10, casi a la altura del ojo (que está en z = 9). Su w es 0,107: están delante del ojo, pero más cerca que el plano cercano (0,5), así que hay que recortar el piso contra él. Con la cámara «Baja» del laboratorio, w de esas esquinas es negativa y el recorte ya no es opcional.

El algoritmo de **Sutherland-Hodgman** (publicado por Ivan Sutherland y Gary Hodgman en 1974) recorta un polígono contra un plano, arista por arista, y devuelve otro polígono. Para cada arista del polígono, de un vértice A al siguiente B, hay cuatro casos, según el lado del plano en que estén:

- **Dentro a dentro:** sale B.
- **Dentro a fuera:** sale el punto de corte I.
- **Fuera a fuera:** no sale nada.
- **Fuera a dentro:** salen el punto de corte I y B.

El punto de corte sale de una interpolación lineal: si dA y dB son las «distancias» con signo de A y B al plano (positivas dentro), el corte está en t = dA / (dA − dB) y vale I = A + t · (B − A). Se hace en el **espacio de recorte** (*clip space*: las coordenadas (x, y, z, w) que salen de la matriz de proyección, antes de dividir entre w), y con **todos** los datos del vértice, no solo la posición, para que el color o las coordenadas u y v del punto nuevo sean los correctos. En el espacio de recorte, los seis planos del volumen son −w ≤ x, y, z ≤ w, y la «distancia» de un vértice al plano −x ≤ w es w + x. Son los `PLANOS` del capítulo anterior. Un triángulo recortado contra un plano pierde una punta y gana un vértice: pasa de 3 a 4 vértices, un cuadrilátero, que se divide en dos triángulos «en abanico» (los vértices 0, 1, 2 y 0, 2, 3).

*Diagrama: **Sutherland-Hodgman.** Arriba, los cuatro casos de una arista de A a B contra un plano: dentro a dentro sale B; dentro a fuera sale el corte I; fuera a fuera no sale nada; fuera a dentro salen I y B. Abajo, un triángulo A, B, C cuyo vértice C pasa del plano cercano: tras el recorte queda un cuadrilátero con los vértices A, B y los dos cortes I₁ e I₂. Al pie, la fórmula del corte, con d = w + z para el plano cercano.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-5))

```
// Sutherland-Hodgman: recorta un polígono (vértices en el espacio de recorte, con sus atributos detrás de x, y, z, w)
// contra un plano. dist(v) >= 0 significa «dentro». Devuelve el polígono recortado (puede tener un vértice más).
function recortarPlano(poligono, dist) {
  var salida = [];
  for (var i = 0; i < poligono.length; i++) {
    var a = poligono[i], b = poligono[(i + 1) % poligono.length];
    var da = dist(a), db = dist(b);
    if (da >= 0) salida.push(a);
    if ((da >= 0) !== (db >= 0)) {                       // la arista cruza el plano: agregar el punto de corte
      var t = da / (da - db), q = new Array(a.length);
      for (var k = 0; k < a.length; k++) q[k] = a[k] + t * (b[k] - a[k]);
      salida.push(q);
    }
  }
  return salida;
}

function recortarTriangulo(v0, v1, v2) {
  var poli = [v0, v1, v2];
  for (var p = 0; p < PLANOS.length && poli.length > 0; p++) poli = recortarPlano(poli, PLANOS[p]);
  return poli;                                            // 0 vértices (fuera), 3 (igual) o hasta 9
}
```

Cada plano puede agregar un vértice, así que un triángulo recortado contra los seis planos tiene como máximo 9 vértices. Las GPU no hacen esto con cada triángulo: casi todos están por completo dentro y siguen sin cambios. Recortan los que cruzan el plano cercano, que es donde w se vuelve cero, y para los lados dejan pasar los triángulos que sobresalen un poco, porque los recorta gratis la propia caja envolvente (una **banda de guarda**, *guard band*, un margen donde el rasterizador acepta coordenadas más grandes que la pantalla). En el renderizador, el recorte completo es todo lo que hace falta.

## Visibilidad: el algoritmo del pintor, el *z-buffer* y la eliminación de caras traseras

> **Imagínalo así.** Un pintor de paisajes empieza por el cielo y las montañas lejanas, sigue con el bosque y deja para el final la rama que cuelga en primer plano: lo último que pinta tapa lo que había debajo. Funciona mientras se pueda decidir quién está más lejos. Pero dos láminas que se cruzan, una atravesada por la otra, no tienen un «más lejos»: una parte de cada una está delante. Un vigilante de un museo, en cambio, anota en cada punto de la pared la distancia del cuadro que lo cubre, y solo cambia lo pintado cuando llega uno más cercano.

Hay muchos triángulos que caen en un mismo píxel. Resolver cuál es el que se ve es el problema de la **visibilidad** (*visibility*). El **algoritmo del pintor** (*painter's algorithm*, descrito por Martin Newell, Richard Newell y Tom Sancha en 1972) ordena los triángulos de lejos a cerca y los dibuja en ese orden. Es simple, pero tiene tres defectos: hay que ordenar todos los triángulos en cada cuadro; el orden a veces no existe (triángulos que se cruzan o forman un ciclo); y gasta trabajo en pintar lo que otro tapará. (El mismo Martin Newell es quien creó la tetera de Utah, en 1975.)

El **z-buffer** (*depth buffer*, búfer de profundidad), propuesto por Edwin Catmull en 1974, es la solución que adoptaron las GPU. Se guarda, para cada píxel, además del color, la **profundidad** del objeto más cercano dibujado hasta ahora, empezando en infinito. Al llegar un píxel nuevo de un triángulo, se compara su profundidad con la guardada: si es menor (más cercano), se escribe el color y se actualiza la profundidad; si no, se descarta. Así **el orden de dibujo no importa**, no hay que ordenar nada y los triángulos que se cruzan salen bien, píxel por píxel. El costo es memoria: un número por píxel; a 320 × 240 con `Float32Array` son 76.800 × 4 bytes = 300 KiB, tanto como la propia imagen. La profundidad de cada píxel sale de las baricéntricas, z = λ₀z₀ + λ₁z₁ + λ₂z₂, sin corrección de perspectiva.

*Diagrama: **El z-buffer, en una fila de 8 píxeles.** Arriba, el flujo: se limpia el búfer a infinito y, para cada triángulo y cada píxel que cubre, se compara z con lo guardado: si es menor, se guarda y se pinta; si no, se descarta. Abajo, dos triángulos que se cruzan. El rojo tiene z de 0,30 a 0,55 en los píxeles 0 a 5; el azul, de 0,60 a 0,20 en los 3 a 7. Se dibuja primero el rojo y después el azul: el rojo gana en los píxeles 0 a 4 y el azul en los 5 a 7. En el píxel 4 hay un empate (0,50) y se queda el que llegó primero, el rojo.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-6))

Una segunda técnica ahorra trabajo sin cambiar la imagen. Una superficie cerrada, como la tetera, tiene triángulos que miran hacia la cámara y otros que miran hacia el lado contrario; los segundos quedan siempre tapados por los primeros. La **eliminación de caras traseras** (*back-face culling*) los descarta antes de rasterizar, y elimina más o menos la mitad de los triángulos de un objeto cerrado. Se sabe cuáles son por su orientación en la pantalla: la cara frontal es la que da vuelta en sentido **antihorario** (convención del curso, la de WebGL), y con la función de arista, en la pantalla con y hacia abajo, eso es un área con signo **negativa**. La tetera es un caso especial: tiene superficies abiertas (el borde de la tapa y el interior del pico se ven por dentro), y por eso el curso la dibuja con las dos caras.

```
// Cara trasera: el triángulo da vuelta en el sentido de las agujas del reloj en la pantalla (el frente es antihorario).
function esCaraTrasera(v0, v1, v2) { return funcionArista(v0, v1, v2) > 0; }
```

Con todo junto, la función `dibujarTriangulo` del renderizador es esta. Recibe un triángulo ya en pantalla, la imagen, el *z-buffer* (o `null` para no usarlo), el sombreador y, de forma opcional, si hay que corregir la perspectiva:

```
// Rasteriza un triángulo en pantalla. zbuf es un Float32Array del tamaño de la imagen lleno de Infinity (o null para
// no usar profundidad). sombreador recibe los atributos interpolados y devuelve [r, g, b] o null (descartar).
// Devuelve cuántos píxeles escribió. corregir = false interpola linealmente en la pantalla (el error del apartado 4).
function dibujarTriangulo(img, zbuf, v0, v1, v2, sombreador, corregir) {
  var area = funcionArista(v0, v1, v2);
  if (area === 0) return 0;
  if (area < 0) { var t = v1; v1 = v2; v2 = t; area = -area; }
  var n = v0.length - 4;
  var xmin = Math.max(0, Math.floor(Math.min(v0[0], v1[0], v2[0])));
  var xmax = Math.min(img.ancho - 1, Math.ceil(Math.max(v0[0], v1[0], v2[0])));
  var ymin = Math.max(0, Math.floor(Math.min(v0[1], v1[1], v2[1])));
  var ymax = Math.min(img.alto - 1, Math.ceil(Math.max(v0[1], v1[1], v2[1])));
  var sup0 = esSupIzq(v1, v2), sup1 = esSupIzq(v2, v0), sup2 = esSupIzq(v0, v1);
  var atr = new Array(n), escritos = 0;
  for (var j = ymin; j <= ymax; j++) {
    for (var i = xmin; i <= xmax; i++) {
      var p = [i + 0.5, j + 0.5];
      var e0 = funcionArista(v1, v2, p), e1 = funcionArista(v2, v0, p), e2 = funcionArista(v0, v1, p);
      if (e0 < 0 || e1 < 0 || e2 < 0) continue;                              // fuera de alguna arista
      if ((e0 === 0 && !sup0) || (e1 === 0 && !sup1) || (e2 === 0 && !sup2)) continue; // justo en una arista
      var l0 = e0 / area, l1 = e1 / area, l2 = e2 / area;                    // baricéntricas
      var z = l0 * v0[2] + l1 * v1[2] + l2 * v2[2];
      if (z < -1 || z > 1) continue;                                         // fuera de cerca y lejos
      var k = j * img.ancho + i;
      if (zbuf && z >= zbuf[k]) continue;                                    // hay algo más cerca
      var c0 = l0, c1 = l1, c2 = l2;
      if (corregir !== false) {                                              // corrección de perspectiva
        var d = l0 / v0[3] + l1 / v1[3] + l2 / v2[3];
        c0 = l0 / v0[3] / d; c1 = l1 / v1[3] / d; c2 = l2 / v2[3] / d;
      }
      for (var a = 0; a < n; a++) atr[a] = c0 * v0[4 + a] + c1 * v1[4 + a] + c2 * v2[4 + a];
      var color = sombreador(atr);
      if (!color) continue;
      if (zbuf) zbuf[k] = z;
      ponerPixel(img, i, j, color[0], color[1], color[2]);
      escritos++;
    }
  }
  return escritos;
}
```

Lo que queda es un ciclo por triángulo: recortar, pasar a pantalla, descartar las caras traseras y rasterizar. Los triángulos que salen de recortar un polígono de más de tres vértices se dibujan en abanico:

```
function dibujarTrianguloClip(img, zbuf, c0, c1, c2, sombreador) { // c0..c2: [x, y, z, w, ...atributos] en el espacio de recorte
  var poli = recortarTriangulo(c0, c1, c2);
  for (var i = 1; i + 1 < poli.length; i++) {
    var s = [poli[0], poli[i], poli[i + 1]].map(function (v) { return aPantalla(v, img.ancho, img.alto).concat(v.slice(4)); });
    if (esCaraTrasera(s[0], s[1], s[2])) continue;                      // omitir esta línea para dibujar las dos caras
    dibujarTriangulo(img, zbuf, s[0], s[1], s[2], sombreador);
  }
}
```

La prueba de profundidad, además, no tiene por qué esperar al color: las GPU suelen probar la profundidad **antes** de correr el *shader* de fragmentos (*early-Z*), para no calcular la luz de un píxel que otro va a tapar. El z-buffer, sin embargo, no resuelve la transparencia: un vidrio hay que dibujarlo después de lo opaco, ordenado de lejos a cerca, y mezclado con lo que tiene detrás ([capítulo 5](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html)).

> **Laboratorio interactivo: Apaga y prende el *z-buffer* y la corrección de perspectiva y mira los errores que aparecen**
>
> La escena del curso (la tetera y el piso de ajedrez) se rasteriza completa (2.256 triángulos de la tetera y 2 del piso) en la página. Con todo prendido, mira los contadores de triángulos y de escrituras de píxel. Apaga el *z-buffer*: gana el último que se dibuja, no el más cercano, y la tetera se ve con el interior y la espalda por delante. Pasa el orden a «De lejos a cerca»: el algoritmo del pintor casi lo arregla, pero no del todo. Con «De cerca a lejos» el error es el más grande. Apaga la corrección de perspectiva: las casillas del piso se tuercen. Apaga el recorte y cambia la cámara a «Baja»: el piso desaparece, porque sus esquinas cercanas quedan detrás del ojo (con la cámara del curso su w es positiva y no se descarta nada). Elimina las caras traseras y mira qué parte de la tetera pierde su interior.
>
> Cada cambio vuelve a rasterizar la escena completa: 2.256 triángulos de la tetera y 2 del piso, a 320 × 240. El piso tiene coordenadas de textura u, v de 0 a 10 y una casilla de ajedrez cada media unidad de u y v (1 unidad en el mundo). El sombreado de la tetera es un difuso simple por vértice, interpolado; el capítulo 6 lo hace bien.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-lab-2

## *Aliasing* y antialiasing: supermuestreo y MSAA

> **Imagínalo así.** Quieres copiar una foto fina con una cuadrícula de cuadros grandes, mirando solo el color del centro de cada cuadro. En una diagonal clara contra un fondo oscuro, cada cuadro sale todo claro o todo oscuro, y la línea se vuelve una escalera. Si en cada cuadro miras cuatro puntos y promedias, los cuadros del borde salen gris, y la escalera se suaviza.

Hasta ahora, cada píxel es todo o nada: su centro cae dentro del triángulo o no. Eso es **muestrear** (*sampling*) la escena una vez por píxel, y cuando algo cambia más rápido que esa frecuencia (un borde diagonal, una casilla lejana más chica que un píxel) el resultado es el **aliasing**: escalones en los bordes (*jaggies*), parpadeos en lo que se mueve, patrones falsos en las texturas finas. La solución es **tomar más muestras por píxel** y promediarlas, que es el **antialiasing** (*anti-aliasing*, antidentado).

- **Supermuestreo** (*supersampling*, SSAA): se rasteriza la escena a una resolución mayor y se promedian bloques. Con 4×, a 640 × 480 y bloques de 2 × 2. Resuelve todo (bordes y texturas), pero cuesta 4 veces más: se calcula la luz 4 veces por píxel.
- **MSAA** (*Multisample Anti-Aliasing*, antidentado por multimuestreo): cada píxel tiene varias muestras (4, por ejemplo) de **cobertura y de profundidad**, en un patrón rotado (en Direct3D, el estándar de 4 muestras es (0,375; 0,125), (0,875; 0,375), (0,125; 0,625) y (0,625; 0,875) del cuadrado del píxel), pero el color se calcula **una sola vez** por píxel y por triángulo, en el centro. Si el triángulo cubre las 4 muestras, el píxel tiene su color; si cubre 2, el color vale la mitad en el promedio final. Es un costo mucho menor que SSAA, y suaviza los **bordes de los triángulos**.

Una advertencia sobre el laboratorio: su SSAA promedia los **bytes** de sRGB de las cuatro muestras, no la luz en lineal, que es lo que pide la regla del [capítulo 5](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html). Es una simplificación de la demostración: los píxeles de borde salen algo más oscuros de lo debido, y el contraste entre SSAA y MSAA que se mide allí no cambia.

```
var MUESTRAS = [[0.375, 0.125], [0.875, 0.375], [0.125, 0.625], [0.625, 0.875]];   // dentro del píxel (i, j)
// por cada píxel del triángulo: cuántas de las 4 muestras (i + mx, j + my) caen dentro
var cubiertas = 0;
for (var m = 0; m < 4; m++) {
  var p = [i + MUESTRAS[m][0], j + MUESTRAS[m][1]];
  if (funcionArista(v1, v2, p) >= 0 && funcionArista(v2, v0, p) >= 0 && funcionArista(v0, v1, p) >= 0) cubiertas++;
}
// el color se calcula una vez (en el centro) y se escribe en las muestras cubiertas; al final, cada píxel promedia sus 4 muestras
```

*Diagrama: **Tres maneras de muestrear el mismo borde.** Tres cuadrículas de 8 × 6 píxeles con el mismo borde diagonal. Sin antialiasing: una muestra en el centro de cada píxel, y todo o nada, escalones. Con supermuestreo 4×: cuatro muestras en una cuadrícula de 2 × 2, el color se calcula cuatro veces y se promedia; los píxeles del borde toman cinco niveles de gris (0, ¼, ½, ¾, 1). Con MSAA 4×: las cuatro muestras de cobertura están en un patrón rotado, pero el color se calcula una sola vez por píxel.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-diagrama-7))

Hay una diferencia que se ve en el laboratorio: **MSAA no arregla el aliasing que está dentro de un triángulo.** El ajedrez del piso se calcula una sola vez por píxel, así que cuando las casillas lejanas son más chicas que un píxel, MSAA las muestrea una vez, igual que sin antialiasing. SSAA, que calcula el color en cada muestra, sí lo promedia. La solución barata para las texturas son los *mipmaps* del [capítulo 7](https://aaramirez.github.io/computacion-grafica/07-texturas.html).

> **Laboratorio interactivo: Bordes dentados: compara sin antialiasing, con supermuestreo de 4× y con MSAA, con lupa**
>
> La misma escena, rasterizada tres veces: una muestra por píxel, SSAA 4× y MSAA 4×. Mueve el cursor sobre cualquiera de las imágenes y mira, debajo, la lupa de 16 × 12 píxeles, ampliada 10 veces, en los tres resultados. En el borde de la tetera, sin antialiasing el escalón es de un píxel entero; con SSAA y con MSAA aparecen píxeles intermedios. Lleva la lupa al piso lejano, donde las casillas se vuelven finas: SSAA las promedia, MSAA no. Lee los contadores: SSAA calcula el color unas 4 veces más, y MSAA, solo un 13 % más, pero deja el piso casi igual que sin antialiasing. Quita el piso con la casilla y compara solo los bordes de los triángulos.
>
> Mueve el cursor (o usa las flechas con una imagen enfocada) para llevar la lupa. SSAA dibuja la escena a 640 × 480 y promedia bloques de 2 × 2: calcula la luz 4 veces por píxel. MSAA 4× comprueba la cobertura en 4 muestras por píxel (patrón rotado) pero calcula el color una sola vez, en el centro. Fíjate en el borde de la tetera, donde los dos suavizan, y en las casillas lejanas del piso, donde solo SSAA ayuda: el ajedrez se calcula una vez por píxel, y MSAA no lo promedia.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/04-rasterizado.html#04-lab-3

### Práctica (en el navegador): Mira el MSAA de tu GPU: un triángulo con y sin `antialias`

Esta práctica corre en la consola de las herramientas de desarrollo de tu navegador, no instala nada y no usa datos tuyos. Dibuja el mismo triángulo en dos lienzos de WebGL 2 (la API gráfica del navegador, [capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html)): uno pidiendo `antialias: false` y otro `antialias: true`. No hace falta entender todo el código; lo explica el capítulo 8.

1. Abre una pestaña nueva en blanco (escribe `about:blank` en la barra de direcciones) en Chrome, Edge o Firefox.
2. Abre la consola: tecla F12 (Windows y Linux) o Cmd + Opción + I (macOS), y la pestaña «Consola». Si el navegador pide confirmación para pegar código, escribe `allow pasting` y pulsa Intro.
3. Pega este código y pulsa Intro:

```
document.body.innerHTML = "";
document.body.style.cssText = "margin:0;background:#222;color:#eee;font:14px sans-serif";
[false, true].forEach(function (antialias) {
  var c = document.createElement("canvas");
  c.width = 120; c.height = 90;
  c.style.cssText = "width:480px;height:360px;image-rendering:pixelated;margin:8px;display:block";
  document.body.append(c);
  var gl = c.getContext("webgl2", { antialias: antialias });
  if (!gl) { document.body.append("Este navegador no tiene WebGL 2."); return; }
  function sh(tipo, fuente) { var s = gl.createShader(tipo); gl.shaderSource(s, fuente); gl.compileShader(s); return s; }
  var p = gl.createProgram();
  gl.attachShader(p, sh(gl.VERTEX_SHADER, "#version 300 es\nin vec2 a; void main(){ gl_Position = vec4(a, 0, 1); }"));
  gl.attachShader(p, sh(gl.FRAGMENT_SHADER, "#version 300 es\nprecision mediump float; out vec4 c; void main(){ c = vec4(1.0, 0.6, 0.2, 1.0); }"));
  gl.bindAttribLocation(p, 0, "a");
  gl.linkProgram(p); gl.useProgram(p);
  gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-0.9, -0.7, 0.9, -0.3, -0.2, 0.9]), gl.STATIC_DRAW);
  gl.enableVertexAttribArray(0); gl.vertexAttribPointer(0, 2, gl.FLOAT, false, 0, 0);
  gl.clearColor(0.12, 0.13, 0.2, 1); gl.clear(gl.COLOR_BUFFER_BIT);
  gl.drawArrays(gl.TRIANGLES, 0, 3);
  document.body.append("antialias: " + antialias + ", muestras por píxel: " + gl.getParameter(gl.SAMPLES));
});
```

4. Para volver a la página en blanco, recarga la pestaña.

**Qué observar:** los lienzos son de 120 × 90 píxeles, ampliados 4 veces con `image-rendering: pixelated` para que se vea cada píxel. En el de arriba, con `antialias: false`, los bordes del triángulo son una escalera de píxeles enteros y el texto dice 0 muestras por píxel. En el de abajo, con `antialias: true`, aparecen píxeles intermedios y el texto suele decir 4 muestras (el número depende de tu GPU y del navegador: es el MSAA de la sección anterior, hecho en hardware). Si tu navegador no tiene WebGL 2, la página lo avisa en vez de dibujar.

> **En la práctica.** **Dónde vive esto hoy.** Lo que este capítulo escribe en JavaScript lo hacen circuitos fijos en la GPU: un rasterizador con funciones de arista (la propuesta de Pineda), que evalúa bloques enteros de píxeles a la vez y reparte los fragmentos en grupos de 2 × 2 (los *quads*, necesarios para calcular las derivadas de las texturas, [capítulo 7](https://aaramirez.github.io/computacion-grafica/07-texturas.html)). Las GPU de teléfonos suelen ser de **mosaicos** (*tile-based*): dividen la imagen en bloques pequeños y rasterizan un bloque a la vez con su *z-buffer* en memoria rápida. Los rasterizadores de software también se usan: Chrome usa SwiftShader cuando no hay GPU, Mesa (la biblioteca de gráficos libre de Linux) tiene llvmpipe y Windows tiene WARP (*Windows Advanced Rasterization Platform*). Y Nanite, la geometría de Unreal Engine 5, rasteriza en software, con *shaders* de cómputo, los triángulos que son más chicos que un píxel, porque ahí el hardware de funciones fijas no rinde. Para el cómputo en la GPU, véase [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html).

## La idea clave

Las **coordenadas baricéntricas** permiten interpolar cualquier dato del vértice dentro del triángulo. Se calculan con las **funciones de arista**, que además dicen qué centros de píxel están dentro (las tres positivas) y, con la regla de arriba a la izquierda, a quién pertenece un centro sobre una arista compartida. Para los datos que están pegados al mundo, como las coordenadas de textura, hay que interpolar a/w y 1/w y dividir: la **corrección de perspectiva**. Antes se recorta contra el volumen de visión (Sutherland-Hodgman, en el espacio de recorte) y, después, el ***z-buffer*** guarda la profundidad más cercana por píxel y deja que los triángulos se dibujen en cualquier orden. Los bordes se suavizan con más muestras por píxel: SSAA las calcula todas, MSAA solo la cobertura. El triángulo A, B, C hace el recorrido completo: 53 píxeles cubiertos, pesos (0,3302; 0,3033; 0,3665) en el píxel (6, 5) y color (84; 77; 93).

## Pruébate

### Pruébate

- **¿Cuántos píxeles dibuja Bresenham de (1, 1) a (11, 5) y por qué?**
  Respuesta: 11: uno por columna, de x = 1 a x = 11, porque |dx| = 10 es mayor que |dy| = 4. En cada columna el algoritmo decide si la y sube o no.
- **Para el triángulo A, B, C, E_AB(C) = 104. ¿Qué área tiene el triángulo y qué significa que E_BC sea −24,26 en un píxel?**
  Respuesta: El área es 52, la mitad de E_AB(C). Una función de arista negativa significa que el centro del píxel está del lado de afuera de esa arista, así que el píxel no está cubierto.
- **¿Por qué las coordenadas baricéntricas de un punto suman 1, y cuándo una es negativa?**
  Respuesta: Cada una es una fracción del área total y las tres partes forman el triángulo completo, así que suman 1. Una es negativa cuando el punto cae del lado contrario de la arista opuesta a ese vértice, es decir, fuera del triángulo.
- **En un segmento entre un vértice con w = 1 y otro con w = 4, ¿qué valor tiene u a mitad de camino en la pantalla, si u va de 0 a 1?**
  Respuesta: 0,2 con la corrección de perspectiva: (0,5·0/1 + 0,5·1/4) / (0,5/1 + 0,5/4). La interpolación lineal en la pantalla daría 0,5, que es incorrecto.
- **Al recortar un triángulo contra un único plano, ¿cuántos vértices puede tener el resultado?**
  Respuesta: 0 (todo fuera), 3 (todo dentro, o un solo vértice dentro) o 4 (dos vértices dentro y uno fuera). Un cuadrilátero se divide en dos triángulos.
- **En el *z-buffer*, dos triángulos tienen la misma profundidad en un píxel. ¿Cuál se ve?**
  Respuesta: El que se dibujó primero: la prueba es «z menor que lo guardado», estrictamente, y un empate no la pasa.
- **¿Qué es la banda de guarda (*guard band*) y qué recorte evita?**
  Respuesta: Un margen en que el rasterizador acepta coordenadas más grandes que la pantalla. Evita recortar los triángulos que solo sobresalen un poco por los lados: los recorta gratis la caja envolvente.
- **¿Qué es el *early-Z* y qué ahorra?**
  Respuesta: Hacer la prueba de profundidad antes de correr el *shader* de fragmentos, para no calcular la luz de un píxel que otro triángulo va a tapar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué puede hacer un *shader* de fragmentos (por ejemplo `discard` o escribir la profundidad) para que la GPU no pueda aplicar el *early-Z*, y qué es un *z-prepass*?
   Pista: busca «early z depth test fragment shader discard z-prepass».
2. ¿Por qué una GPU por mosaicos (*tile-based rendering*) gasta menos ancho de banda de memoria que una que dibuja la imagen entera?
   Pista: busca «tile-based deferred rendering mobile GPU bandwidth».
3. ¿Cómo funcionan FXAA (*fast approximate anti-aliasing*) y TAA (*temporal anti-aliasing*, antidentado temporal), y por qué se ve borroso un TAA mal ajustado?
   Pista: busca «FXAA TAA temporal anti-aliasing ghosting».
4. ¿Qué es la rasterización conservadora y para qué sirve, por ejemplo en la voxelización o en las pruebas de oclusión?
   Pista: busca «conservative rasterization GPU».
5. ¿Qué es el *hierarchical-Z* (Hi-Z) y cómo descarta bloques enteros de píxeles de una vez?
   Pista: busca «hierarchical z buffer Hi-Z occlusion culling».
6. ¿Cómo se dibuja un círculo con una idea parecida a la de Bresenham (el algoritmo del punto medio)?
   Pista: busca «midpoint circle algorithm».

## Para saber más

### Para saber más

- [Fabian Giesen, The barycentric conspiracy](https://fgiesen.wordpress.com/2013/02/06/the-barycentric-conspirac/) · las coordenadas baricéntricas y las funciones de arista desde el punto de vista del hardware, en inglés
- [Fabian Giesen, Triangle rasterization in practice](https://fgiesen.wordpress.com/2013/02/08/triangle-rasterization-in-practice/) · punto fijo, la regla de arriba a la izquierda y la rasterización por bloques, en inglés
- [Scratchapixel: Rasterization, a practical implementation](https://www.scratchapixel.com/lessons/3d-basic-rendering/rasterization-practical-implementation/overview-rasterization-algorithm.html) · el algoritmo completo con funciones de arista y corrección de perspectiva, en inglés
- [Multisample anti-aliasing](https://en.wikipedia.org/wiki/Multisample_anti-aliasing) · MSAA frente a supermuestreo, en inglés
- [Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm) · el algoritmo y sus variantes, en inglés
