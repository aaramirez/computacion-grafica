---
titulo: "Cámaras, espacios de coordenadas y proyecciones"
curso: "Computación gráfica"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cámaras, espacios de coordenadas y proyecciones

*Un vértice de la tetera nace en las coordenadas de su modelo y termina como un píxel de una imagen de 320 × 240. En medio hay cuatro matrices y una división. Este capítulo sigue el viaje de un solo punto, la punta del pico, de (3,525; 2,494; 0,250) hasta el píxel (247, 82), y en el camino construye la cámara con *lookAt*, las dos proyecciones (ortográfica y en perspectiva), la división por w que produce la perspectiva y el *viewport* que la lleva a píxeles. Al final, el renderizador dibuja su primera tetera: en alambre, con una línea simple.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html.

El material de Computación está en proceso de curado: puede tener errores.

## Los espacios de coordenadas: modelo, mundo, vista, recorte, normalizado y pantalla

> **Imagínalo así.** Una fotógrafa ubica a un modelo en un estudio. Para el escultor, la punta de la nariz está «a 3 cm del borde de la maqueta». Para quien arma el decorado, la maqueta está «a 2 metros de la esquina de la sala». Para la fotógrafa, esa nariz está «tres pasos al frente y un poco a la derecha». Y en la foto impresa, la nariz es «el punto a 8 cm del borde izquierdo y 5 del superior». Es el mismo punto con cuatro direcciones distintas, según desde dónde se mida. Cambiar de dirección es cambiar de **espacio de coordenadas**, y cada cambio lo hace una matriz.

Un **espacio de coordenadas** (*coordinate space*) es un sistema de referencia: un origen, unos ejes y una unidad. Un vértice de la tetera pasa por seis de ellos, y cada uno existe porque hay una tarea que se resuelve mejor allí:

- **Modelo** (*model space* o *local space*): las coordenadas del propio objeto, tal como las dibujó su autor. La tetera de Utah está apoyada en y = 0 y centrada en el origen; su caja va de (−3; 0; −2) a (3,43; 3,15; 2). Aquí un objeto no sabe dónde está en la escena.
- **Mundo** (*world space*): las coordenadas de la escena, compartidas por todos los objetos. La tetera se coloca con la **matriz de modelo** M (*model matrix*), que en la escena del curso es una rotación de 30° alrededor de y. Aquí viven la luz, el piso y la cámara.
- **Vista** (*view space* o *camera space*): el mundo visto desde la cámara, con el ojo en el origen y mirando hacia −z. La **matriz de vista** V (*view matrix*) lo produce, y el capítulo la construye en la siguiente sección.
- **Recorte** (*clip space*): lo que sale de la **matriz de proyección** P (*projection matrix*). Los puntos tienen cuatro componentes, (x, y, z, w), y están dentro del volumen de visión si −w ≤ x, y, z ≤ w. Aquí se recorta (*clipping*) lo que sobra.
- **Normalizado** (*normalized device coordinates*, NDC, coordenadas normalizadas de dispositivo): el resultado de dividir x, y, z entre w. Todo lo visible cabe en el cubo de −1 a 1 en cada eje, sea cual sea la pantalla.
- **Pantalla** (*screen space* o *window space*): píxeles. Origen arriba a la izquierda, y hacia abajo, y z conserva la profundidad para el ***z-buffer*** (*depth buffer*, búfer de profundidad), que el [capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html) usa para decidir qué tapa a qué.

Las convenciones del curso son las de WebGL (*Web Graphics Library*, la API gráfica del navegador, [capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html)): sistema de mano derecha, y hacia arriba, la cámara mira hacia −z, los vectores son columnas (*column vectors*) y las matrices 4 × 4 se guardan por columnas. Con vectores columna, una cadena se lee de derecha a izquierda: el vértice se multiplica primero por M, después por V y al final por P, o sea $\mathbf{p}_{recorte} = P \cdot V \cdot M \cdot \mathbf{p}$. Las matrices de traslación, rotación y escala y su composición vienen del [capítulo 2](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html) y están en el archivo `mat.js` del renderizador. (WebGPU usa z de 0 a 1 en vez de −1 a 1 en el NDC; se verá en el [capítulo 9](https://aaramirez.github.io/computacion-grafica/09-webgpu.html).)

*Diagrama: **El viaje de la punta del pico.** Seis cajas, de arriba hacia abajo, son los seis espacios; entre cada par hay una flecha con la operación que los une. Modelo (3,525; 2,494; 0,250), el punto de control 187 de la tetera. × M, una rotación de 30° en y, lo lleva al mundo: (3,178; 2,494; −1,546). × V, la matriz *lookAt*, a la vista: (3,178; 1,371; −10,564). × P, la perspectiva, al recorte: (5,754; 3,311; 9,768; 10,564), donde w = 10,564 es la distancia a la cámara. ÷ w da el NDC (0,5446; 0,3134; 0,9246). El *viewport* lo lleva a la pantalla: (247,14; 82,40), el píxel (247, 82).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-diagrama-1))

La cadena en código es corta. Esta función, de la que depende todo el capítulo, lleva un punto del modelo al espacio de recorte con la matriz que se le dé (la de modelo, la combinada o la que sea):

```
// Un punto del modelo pasa al espacio de recorte. m puede ser M, P·V·M o cualquier mat4. Devuelve [x, y, z, w].
function transformarVertice(m, p) { return aplicar(m, [p[0], p[1], p[2], 1]); }

var modelo = rotacionY(rad(30));                                   // M: coloca la tetera en la escena
var vista = lookAt([0, 4, 9], [0, 1.5, 0], [0, 1, 0]);             // V: la cámara de la escena
var proy = perspectiva(rad(45), 4 / 3, 0.5, 50);                   // P: perspectiva de 45°
var pvm = mul(proy, mul(vista, modelo));                           // P · V · M, una sola vez por objeto
var recorte = transformarVertice(pvm, [3.525, 2.49375, 0.25]);    // (5,754; 3,311; 9,768; 10,564)
```

El truco de rendimiento es que la matriz combinada P·V·M se calcula una vez por objeto y por cuadro, y se aplica a los 1.568 vértices de la tetera: son 1.568 multiplicaciones de una matriz 4 × 4 por un vector, no 1.568 cadenas de tres matrices. Es lo mismo que hace un ***shader* de vértices** (*vertex shader*, el programa que la GPU, *Graphics Processing Unit*, procesador gráfico, ejecuta una vez por vértice), donde esa matriz llega como un `uniform` (un valor igual para todos los vértices de la llamada, capítulo 8).

¿Para qué tantos espacios? Cada uno resuelve algo: la luz se define en el mundo, el recorte necesita el espacio de recorte y la rasterización necesita píxeles.

## La cámara: posición, hacia dónde mira y la matriz *lookAt*

> **Imagínalo así.** Imagina una cámara de cine clavada al suelo. Para filmar la escena desde otro lado no se mueve la cámara: el equipo de arte gira y desplaza todo el decorado hasta dejarlo como se vería desde ese lado. En la pantalla el resultado es idéntico. La matriz de vista hace eso con el mundo entero: lo mueve de modo que la cámara quede en el origen, mirando hacia −z, y la imagen sale igual que si la cámara se hubiera movido.

Una cámara se describe con tres datos: el **ojo** (*eye*, dónde está), el **objetivo** (*target* o *center*, hacia qué punto mira) y el vector **arriba** (*up*, qué dirección es «hacia arriba» para ella; casi siempre (0; 1; 0)). Con ellos, la función `lookAt` arma una **base ortonormal** (*orthonormal basis*: tres ejes de largo 1 y perpendiculares entre sí) y la usa para cambiar de espacio:

1. **El eje z de la cámara** apunta hacia atrás, del objetivo al ojo: $\mathbf{z} = \mathrm{normalizar}(\text{ojo} - \text{objetivo})$. La cámara mira hacia −z, así que −z es la dirección de la mirada.
2. **El eje x** apunta a la derecha y es perpendicular a «arriba» y a z: $\mathbf{x} = \mathrm{normalizar}(\text{arriba} \times \mathbf{z})$, con el **producto cruz** (*cross product*) del capítulo 2.
3. **El eje y** apunta arriba de la cámara: $\mathbf{y} = \mathbf{z} \times \mathbf{x}$. No tiene que normalizarse: el producto cruz de dos vectores unitarios y perpendiculares ya es unitario.

Con la cámara de la escena, ojo (0; 4; 9) y objetivo (0; 1,5; 0), los ejes son z = (0; 0,268; 0,964), x = (1; 0; 0) e y = (0; 0,964; −0,268). La matriz de vista pone esos ejes en sus tres primeras filas y, en la última columna, lo que hace falta para que el ojo caiga en el origen:

$$
V = \begin{pmatrix} x_x & x_y & x_z & -\mathbf{x}\cdot\text{ojo} \\ y_x & y_y & y_z & -\mathbf{y}\cdot\text{ojo} \\ z_x & z_y & z_z & -\mathbf{z}\cdot\text{ojo} \\ 0 & 0 & 0 & 1 \end{pmatrix}
$$

Cada fila es un eje de la cámara, así que multiplicar un punto por V mide su proyección sobre cada eje: «cuánto a la derecha, cuánto arriba, cuánto hacia atrás» de la cámara. Es la inversa de la pose de la cámara, y como la parte de rotación es ortonormal, su inversa es su transpuesta, lo que evita invertir una matriz general. El código es el del renderizador:

```
function lookAt(ojo, objetivo, arriba) {
  var z = normalizar(restar(ojo, objetivo));  // la cámara mira hacia -z
  var x = normalizar(cruz(arriba, z));
  var y = cruz(z, x);
  var m = identidad();
  m[0] = x[0]; m[4] = x[1]; m[8]  = x[2];     // fila 0: el eje x
  m[1] = y[0]; m[5] = y[1]; m[9]  = y[2];     // fila 1: el eje y
  m[2] = z[0]; m[6] = z[1]; m[10] = z[2];     // fila 2: el eje z
  m[12] = -punto(x, ojo); m[13] = -punto(y, ojo); m[14] = -punto(z, ojo);
  return m;                                   // (por columnas: m[col * 4 + fila])
}
```

*Diagrama: **Cómo se arma *lookAt*.** Vista de lado de la cámara de la escena, con la cámara mirando de derecha a izquierda. A la izquierda de la figura, el piso, la tetera, el objetivo (0; 1,5; 0) y el ojo (0; 4; 9), con los tres ejes de la cámara dibujados desde el ojo: z hacia atrás, y hacia arriba de la cámara, y x saliendo de la hoja. A la derecha, los cuatro pasos numerados: 1, z a partir de ojo y objetivo; 2, x con el producto cruz de arriba y z; 3, y con el producto cruz de z y x; 4, los ejes en las filas de V y, en la última columna, lo que lleva el ojo al origen. Se lee de arriba abajo, en el orden del código.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-diagrama-2))

Las filas de V de la escena, que están también en `datos.txt` del curso, son `[1 0 0 0]`, `[0 0,964 −0,268 −1,445]`, `[0 0,268 0,964 −9,742]` y `[0 0 0 1]`. Dos comprobaciones sirven para fiarse de cualquier `lookAt`: V lleva el ojo al origen, y lleva el objetivo al eje −z, a una distancia igual a la que hay entre ojo y objetivo. Aquí, el objetivo (0; 1,5; 0) queda en (0; 0; −9,341), y 9,341 es la longitud del vector de (0; 4; 9) a (0; 1,5; 0).

Hay un caso que rompe la función: si «arriba» es paralelo a la mirada, el producto cruz da el vector cero y la base se degenera. Las cámaras de órbita lo evitan limitando la elevación.

## Proyección ortográfica

> **Imagínalo así.** Los planos de un arquitecto son «vistas»: la planta, la fachada. En ellas, una columna de 3 metros se dibuja con el mismo tamaño esté en el primer o en el último cuarto del edificio. No hay fuga de líneas: las paralelas siguen paralelas. Es como mirar la escena a través de un tubo cuadrado muy largo, donde cada punto se proyecta sobre el plano en línea recta, perpendicularmente.

La **proyección ortográfica** (*orthographic projection*) toma una caja del espacio de vista y la convierte en el cubo del NDC, de −1 a 1 en cada eje. La caja se describe con seis números: `izq`, `der`, `abajo`, `arriba`, `cerca` y `lejos`. La matriz es una escala y una traslación por eje: cada coordenada se centra y se divide por la mitad de la dimensión de la caja. Para x:

$$
x_{ndc} = \frac{2}{\text{der} - \text{izq}}\,x - \frac{\text{der} + \text{izq}}{\text{der} - \text{izq}}
$$

y lo mismo para y. Para z hay un signo menos, porque la cámara mira hacia −z: el plano cercano, a distancia `cerca`, está en z = −`cerca`, y debe quedar en el NDC −1. La matriz del renderizador es:

```
function ortografica(izq, der, abajo, arriba, cerca, lejos) {
  var m = identidad();
  m[0] = 2 / (der - izq); m[5] = 2 / (arriba - abajo); m[10] = -2 / (lejos - cerca);
  m[12] = -(der + izq) / (der - izq); m[13] = -(arriba + abajo) / (arriba - abajo); m[14] = -(lejos + cerca) / (lejos - cerca);
  return m;
}
```

La última fila de esta matriz es (0, 0, 0, 1): w vale 1, así que la división por w no cambia nada. Con una caja de 8 unidades de alto, 10,667 de ancho (la proporción 4/3), cerca 0,5 y lejos 50, la punta del pico, que en la vista está en (3,178; 1,371; −10,564), queda en el NDC (0,596; 0,343; −0,593). Cambia la x y la y respecto de la perspectiva, pero no por la distancia: si acercaras o alejaras el pico a lo largo del eje de la mirada, su x y su y no cambiarían.

La ortográfica aparece donde el tamaño en la imagen no debe depender de la distancia: los programas de diseño (CAD, *Computer-Aided Design*, diseño asistido por computadora) y de modelado, los juegos de vista isométrica (*isometric view*, una vista fija con los tres ejes a ángulos iguales) y de dos dimensiones, las interfaces dibujadas encima de una escena y las sombras de una luz direccional (como el sol, con rayos paralelos), que se calculan con un **mapa de sombras** (*shadow map*, una imagen de profundidad vista desde la luz) y una caja ortográfica. La luz de este curso es puntual, así que el mapa de sombras del [capítulo 6](https://aaramirez.github.io/computacion-grafica/06-sombreado.html) usa una perspectiva.

## Proyección en perspectiva y el volumen de visión (*frustum*)

> **Imagínalo así.** La cámara estenopeica (*pinhole camera*) es una caja oscura con un agujero del tamaño de un alfiler. Cada punto de la escena manda un solo rayo por el agujero y pinta un punto en la pared del fondo. Una vela a 2 metros y otra, idéntica, a 4 metros dejan imágenes en la pared de altura 2 a 1: lo que está al doble de distancia se ve de la mitad del tamaño. Esa regla, el tamaño aparente es inversamente proporcional a la distancia, es toda la perspectiva.

La **proyección en perspectiva** (*perspective projection*) usa esa regla. El ojo es el agujero. En el espacio de vista, un punto (x, y, z), con z negativa, se proyecta sobre un plano a una distancia $d$ del ojo por semejanza de triángulos:

$$
x_{plano} = \frac{d \cdot x}{-z}, \qquad y_{plano} = \frac{d \cdot y}{-z}
$$

El volumen que ve la cámara, el **volumen de visión** o ***frustum*** (una pirámide a la que se le corta la punta), queda definido por cuatro números: el ángulo de visión vertical `fovy` (*field of view*, campo de visión), el **aspecto** (*aspect ratio*, ancho entre alto de la imagen) y los planos **cercano** (*near plane*) y **lejano** (*far plane*). Con fovy 45°, aspecto 4/3, cerca 0,5 y lejos 50, a la distancia 9 la cámara ve 2 · 9 · tan(22,5°) = 7,456 unidades de alto y 9,941 de ancho. Tiene seis planos: los cuatro lados, el cercano y el lejano.

*Diagrama: **Dos maneras de proyectar.** Vista desde arriba de los volúmenes de visión. A la izquierda, la ortográfica: un prisma entre el plano cercano y el lejano, con rayos paralelos; dos barras del mismo tamaño, una cerca y otra lejos, dan imágenes de la misma altura. A la derecha, la perspectiva: una pirámide truncada con la punta en el ojo y el ángulo fovy; las mismas dos barras, a distancias 5 y 10, dan alturas de 0,483 y 0,241 (con 2,414 = 1/tan(22,5°)): la lejana mide la mitad.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-diagrama-3))

La matriz hace tres cosas a la vez: escala x e y para que el volumen de visión quepa en el cubo −1 a 1, ordena la profundidad (la sección siguiente) y deja en la cuarta componente la distancia, $w = -z$. Con $f = 1/\tan(\text{fovy}/2)$, que vale 2,414 para 45°:

$$
P = \begin{pmatrix} \dfrac{f}{\text{aspecto}} & 0 & 0 & 0 \\ 0 & f & 0 & 0 \\ 0 & 0 & \dfrac{\text{lejos}+\text{cerca}}{\text{cerca}-\text{lejos}} & \dfrac{2\,\text{lejos}\,\text{cerca}}{\text{cerca}-\text{lejos}} \\ 0 & 0 & -1 & 0 \end{pmatrix}
$$

Los números de la escena son 1,811 y 2,414 en la diagonal, −1,020 y −1,010 en la fila de z, y el −1 de la última fila, que es el que copia la distancia a w. Ese −1 es la diferencia entre una proyección ortográfica y una en perspectiva: una matriz de 4 × 4, con el truco de las coordenadas homogéneas del capítulo 2, no puede dividir entre z, pero sí puede guardar $-z$ en w, y que la división entre w ocurra después, como una etapa aparte del ***pipeline*** (la cadena de etapas del [capítulo 1](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html)). El código es una copia directa de la fórmula:

```
function perspectiva(fovy, aspecto, cerca, lejos) { // fovy en radianes; z de NDC en [-1, 1] (WebGL)
  var f = 1 / Math.tan(fovy / 2), m = new Float32Array(16);
  m[0] = f / aspecto; m[5] = f;
  m[10] = (lejos + cerca) / (cerca - lejos); m[11] = -1;
  m[14] = 2 * lejos * cerca / (cerca - lejos);
  return m;
}
```

Para la punta del pico, la vista (3,178; 1,371; −10,564) se vuelve (5,754; 3,311; 9,768; 10,564): x e y salen de multiplicar por 1,811 y 2,414, z por la fila de la profundidad, y w es 10,564, la distancia a la cámara. El campo de visión vertical se elige; el horizontal sale del aspecto: con 45° y 4/3, es de 57,8°.

> **Laboratorio interactivo: Mueve la cámara alrededor de la tetera y mira las matrices de vista y de proyección cambiar en vivo**
>
> Con los valores iniciales ves la cámara de la escena, las matrices de las páginas anteriores y el viaje de la punta del pico: modelo, mundo, vista, recorte, NDC y el píxel (247, 82). Mueve «Órbita»: la cámara da la vuelta a la tetera alrededor del objetivo, los ejes x y z de V (sus filas) giran y la última columna se reajusta para que el ojo siga cayendo en el origen. Sube la altura del ojo hasta 12: el eje z se inclina y la vista es mucho más desde arriba. Sube o baja el objetivo y mira que siempre cae en (160; 120), el centro. Cambia a «Ortográfica» y mira cómo la última fila de P pasa a (0, 0, 0, 1) y el piso deja de converger. Arrastra sobre la imagen para orbitar.
>
> Arrastra sobre la imagen para orbitar (horizontal) y subir o bajar el ojo (vertical). La imagen es de 320 × 240 píxeles, ampliada. Las matrices se muestran por filas; con los valores iniciales son las de la escena del curso. La punta del pico se sigue con la cadena completa M, V, P, división por w y viewport.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-lab-1

## La división de perspectiva y la profundidad no lineal

> **Imagínalo así.** Las vías de un tren parecen juntarse en el horizonte. En el mundo siguen a la misma distancia una de otra; en la foto, se acercan porque cada punto se dibuja a una escala que depende de su distancia. Dividir entre w es aplicar esa escala. Y una regla del sastre con las marcas más apretadas cerca del cero y más separadas lejos mide con mucha precisión lo que está cerca y con poca lo que está lejos: así se reparte la profundidad.

Después de la matriz de proyección, la GPU (y el renderizador) hace una **división de perspectiva** (*perspective divide*): x, y, z se dividen entre w. El resultado son las coordenadas normalizadas, y entre ellas y las de recorte hay una regla: un punto es visible si −w ≤ x ≤ w, −w ≤ y ≤ w y −w ≤ z ≤ w. Es la misma prueba que −1 ≤ x/w ≤ 1, pero sin dividir. Y se hace **antes** de la división, en el espacio de recorte, por una razón práctica: un punto detrás de la cámara tiene w negativa o cero, y dividir entre eso da basura o infinito. Por eso el recorte ([capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html)) ocurre antes y la división, después.

La punta del pico: (5,754; 3,311; 9,768; 10,564) entre w = 10,564 da (0,5446; 0,3134; 0,9246). Las dos primeras componentes dicen dónde cae en la imagen; la tercera es la profundidad. Y la profundidad **no es lineal** con la distancia. Para un punto a distancia $d$ de la cámara, con cerca $n$ y lejos $l$:

$$
z_{ndc} = \frac{l+n}{l-n} - \frac{2\,l\,n}{(l-n)\,d}, \qquad \text{profundidad en }[0,1] = \frac{z_{ndc}+1}{2}
$$

El término $1/d$ hace que casi todo el rango se gaste cerca de la cámara. Con n = 0,5 y l = 50:

| Distancia $d$ | $z_{ndc}$ | Profundidad en [0, 1] |
|---|---|---|
| 0,5 | −1,0000 | 0,0000 |
| 1 | 0,0101 | 0,5051 |
| 2 | 0,5152 | 0,7576 |
| 5 | 0,8182 | 0,9091 |
| 10 | 0,9192 | 0,9596 |
| 20 | 0,9697 | 0,9848 |
| 50 | 1,0000 | 1,0000 |

La mitad del rango de profundidad se gasta antes de la distancia 0,99, el 90 % antes de 4,59 y el 99 % antes de 25,13: a partir de 4,59 unidades hasta el infinito sobra el último 10 %. La punta del pico, a 10,564, tiene 0,9246 en NDC, que en [0, 1] es 0,9623. ¿Por qué hacerlo así? Porque 1/w y la profundidad en NDC son funciones lineales de x e y **en la pantalla**, dentro de un triángulo proyectado, y por eso se pueden interpolar de un píxel al siguiente con sumas (el [capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html) lo usa). Pero el costo es la precisión.

*Diagrama: **La profundidad no es lineal.** Gráfica de la profundidad guardada (de 0 a 1) contra la distancia a la cámara (de 0 a 50), con cerca 0,5 y lejos 50. La curva rosa sube casi vertical y se aplana: 0,50 a la distancia 0,99, 0,90 a 4,59. La diagonal de puntos sería la profundidad lineal. A la derecha, la tabla de distancias de la sección.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-diagrama-4))

El z-buffer guarda un número por píxel, de 16, 24 o 32 bits. Con 24 bits hay unos 16,8 millones de escalones, pero no están repartidos parejos: con cerca 0,5 y lejos 50, a 20 unidades de la cámara un escalón mide unos 5·10⁻⁵ unidades, y a 50, unos 3·10⁻⁴. Cuando dos superficies están a menos de un escalón una de otra, el z-buffer no puede decidir cuál está delante y las pinta a manchas: se llama ***z-fighting*** (pelea de profundidad), y es el parpadeo de las texturas de dos planos casi pegados. Se reduce de dos maneras: separando las superficies y, sobre todo, **alejando el plano cercano todo lo que se pueda**. Con cerca 5 en vez de 0,5, los escalones lejanos son 11 veces menores.

### Práctica (en la terminal): Mide cuánto mide un escalón del *z-buffer* a cada distancia

Necesitas Node.js (nodejs.org, gratuito). Comprueba la instalación con `node --version`. El programa calcula, con la derivada de la fórmula de profundidad, el menor cambio de distancia que un z-buffer de 16 o de 24 bits puede distinguir.

```
node --version
```

1. Guarda este programa como `profundidad.js`:

```
// profundidad.js: cuánto mide un escalón del z-buffer a cada distancia.
function escalon(d, bits, cerca, lejos) {
  var dz = Math.pow(2, -bits);                           // el menor cambio de profundidad que se puede guardar
  return dz * (lejos - cerca) * d * d / (lejos * cerca); // d(profundidad)/d(distancia) = lejos·cerca / ((lejos − cerca)·d²)
}
var cerca = Number(process.argv[2] || 0.5), lejos = Number(process.argv[3] || 50);
console.log("cerca " + cerca + ", lejos " + lejos);
console.log("distancia   16 bits (unidades)   24 bits (unidades)");
[1, 2, 5, 10, 20, 50].forEach(function (d) {
  if (d < cerca || d > lejos) return;
  console.log(String(d).padStart(9) + "   " + escalon(d, 16, cerca, lejos).toExponential(2).padStart(18) + "   " + escalon(d, 24, cerca, lejos).toExponential(2).padStart(18));
});
```

2. Ejecútalo con los planos de la escena y después con el plano cercano en 5:

```
node profundidad.js
node profundidad.js 5 50
```

**Qué observar:** con cerca 0,5 y lejos 50, un z-buffer de 24 bits distingue a la distancia 1 cambios de unos 1,2·10⁻⁷ unidades y a la distancia 50 solo de unos 3·10⁻⁴: el escalón crece con el cuadrado de la distancia. Con 16 bits todo es 256 veces peor: a 50 unidades, dos superficies a menos de 7,6·10⁻² unidades (si la unidad es el metro, 7,6 cm) se pintan a manchas. Con cerca 5, los escalones lejanos bajan unas 11 veces (a 50 unidades, de 3·10⁻⁴ a 2,7·10⁻⁵ en 24 bits). Elegir un plano cercano generoso es la corrección más barata del *z-fighting*.

> **Laboratorio interactivo: Cambia el campo de visión y los planos cercano y lejano, y mira el volumen de visión desde afuera**
>
> A la izquierda ves el volumen de visión desde arriba (o de lado) con los vértices de la tetera: en azul los que están dentro, en rojo los que se recortarían. A la derecha, lo que ve la cámara. Sube el plano cercano a 9: el volumen empieza más lejos, y la parte de la tetera que está más cerca de la cámara desaparece de la imagen. Baja el lejano a 10: la tetera está entre 7,5 y 11,5 unidades del ojo, así que se corta su parte de atrás (casi un tercio de los vértices pasa a rojo); con 14 no se corta nada de ella. Con cerca 0,5 y lejos 50, el 50 % de la profundidad se gasta antes de 0,990; con cerca 5, antes de 9,1: lee el cambio en el texto de abajo. Sube el campo de visión a 100° y mira la distorsión de la perspectiva en los bordes de la imagen.
>
> La cámara es la de la escena (ojo (0; 4; 9), objetivo (0; 1,5; 0)). Los ocho vértices del volumen se obtienen aplicando la inversa de P·V a las esquinas del cubo de −1 a 1. Un vértice está dentro si −w ≤ x, y, z ≤ w; las aristas que cruzan un plano se recortan. Con el plano cercano muy lejos, o el lejano muy cerca, la tetera se corta; con un campo de visión grande, la perspectiva exagera la distancia.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-lab-2

## De coordenadas normalizadas a píxeles: el *viewport*

> **Imagínalo así.** El NDC es un cuadrito mágico de lado 2 con el origen al centro. Para ponerlo en una foto de 320 × 240 hay que estirarlo hasta el ancho y alto de la foto y correr su origen a la esquina de arriba a la izquierda. Pero la foto se numera de arriba hacia abajo, así que además hay que dar vuelta el eje vertical, como cuando se voltea una diapositiva.

El **viewport** (*viewport transform*, transformación de la ventana de visión) convierte el NDC en píxeles con una escala y una traslación por eje, y un cambio de sentido en y:

$$
x_{pantalla} = \frac{x_{ndc}+1}{2}\cdot \text{ancho}, \qquad y_{pantalla} = \frac{1-y_{ndc}}{2}\cdot \text{alto}
$$

El x_ndc = −1 queda en el píxel 0 y el x_ndc = 1 en el píxel `ancho`; con y es al revés, porque en el NDC el eje y sube y en la imagen baja. La función del renderizador hace la división por w y el viewport en un solo paso, y devuelve también la profundidad y w, que las etapas siguientes necesitan:

```
// De recorte a píxeles: división por w y viewport. Devuelve [x_px, y_px, z_ndc, w].
function aPantalla(clip, ancho, alto) {
  var w = clip[3], x = clip[0] / w, y = clip[1] / w, z = clip[2] / w;
  return [(x + 1) / 2 * ancho, (1 - y) / 2 * alto, z, w];
}
```

La punta del pico, con NDC (0,5446; 0,3134), queda en x = (0,5446 + 1)/2 · 320 = 247,14 e y = (1 − 0,3134)/2 · 240 = 82,40. En el renderizador, el píxel (i, j) cubre el cuadrado de i a i + 1 y de j a j + 1, y su **centro** es (i + 0,5; j + 0,5). El punto (247,14; 82,40) está dentro del cuadrado del **píxel (247, 82)**: la parte entera. Como control, el objetivo de la cámara está en el eje de la mirada, así que cae en el NDC (0; 0) y en la pantalla en (160; 120), el centro de la imagen.

*Diagrama: **El viewport.** A la izquierda, el cuadrado del NDC con la punta del pico en (0,5446; 0,3134) y el objetivo en el centro. A la derecha, la imagen de 320 × 240 con el origen arriba a la izquierda y el eje y hacia abajo: la punta cae en (247,14; 82,40), es decir, el píxel (247, 82), y el objetivo en (160; 120). Debajo, las dos fórmulas con los números.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-diagrama-5))

Hay un detalle que se paga en imágenes feas: el NDC es un cuadrado, pero la imagen no. Por eso el **aspecto** de la proyección debe ser ancho/alto de la imagen (4/3 aquí): la matriz comprime la x por ese factor y el viewport la vuelve a estirar. Con un aspecto de 1 en una imagen de 4/3, todo se vería ensanchado un tercio. En WebGL esta transformación es `gl.viewport` ([capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html)).

### Práctica (en la terminal): Repite el viaje de la punta del pico, paso a paso

Necesitas Node.js. El programa trae las matrices mínimas de `mat.js` (por columnas, como el renderizador) y escribe cada espacio del viaje, para que puedas cambiar la cámara y ver cómo se mueve el píxel.

1. Guarda este programa como `viaje.js`:

```
// viaje.js: la punta del pico de la tetera, del modelo al píxel. Las matrices se guardan por columnas: m[col * 4 + fila].
function identidad() { var m = new Array(16).fill(0); m[0] = m[5] = m[10] = m[15] = 1; return m; }
function mul(a, b) { // a · b
  var r = new Array(16).fill(0);
  for (var c = 0; c < 4; c++) for (var f = 0; f < 4; f++) for (var k = 0; k < 4; k++) r[c * 4 + f] += a[k * 4 + f] * b[c * 4 + k];
  return r;
}
function aplicar(m, p) { return [0, 1, 2, 3].map(function (f) { return m[f] * p[0] + m[4 + f] * p[1] + m[8 + f] * p[2] + m[12 + f] * p[3]; }); }
function rotacionY(a) { var m = identidad(); m[0] = Math.cos(a); m[2] = -Math.sin(a); m[8] = Math.sin(a); m[10] = Math.cos(a); return m; }
function restar(a, b) { return [a[0] - b[0], a[1] - b[1], a[2] - b[2]]; }
function punto(a, b) { return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]; }
function cruz(a, b) { return [a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0]]; }
function normalizar(a) { var l = Math.hypot(a[0], a[1], a[2]); return [a[0] / l, a[1] / l, a[2] / l]; }
function lookAt(ojo, objetivo, arriba) {
  var z = normalizar(restar(ojo, objetivo)), x = normalizar(cruz(arriba, z)), y = cruz(z, x), m = identidad();
  m[0] = x[0]; m[4] = x[1]; m[8] = x[2]; m[1] = y[0]; m[5] = y[1]; m[9] = y[2]; m[2] = z[0]; m[6] = z[1]; m[10] = z[2];
  m[12] = -punto(x, ojo); m[13] = -punto(y, ojo); m[14] = -punto(z, ojo);
  return m;
}
function perspectiva(fovy, aspecto, cerca, lejos) {
  var f = 1 / Math.tan(fovy / 2), m = new Array(16).fill(0);
  m[0] = f / aspecto; m[5] = f; m[10] = (lejos + cerca) / (cerca - lejos); m[11] = -1; m[14] = 2 * lejos * cerca / (cerca - lejos);
  return m;
}
function fmt(a) { return "(" + a.map(function (x) { return x.toFixed(4); }).join("; ") + ")"; }

var M = rotacionY(30 * Math.PI / 180);
var V = lookAt([0, 4, 9], [0, 1.5, 0], [0, 1, 0]);
var P = perspectiva(45 * Math.PI / 180, 4 / 3, 0.5, 50);
var modelo = [3.525, 2.49375, 0.25, 1];           // punta del pico, en el espacio del modelo
var mundo = aplicar(M, modelo), vista = aplicar(V, mundo), recorte = aplicar(P, vista);
var w = recorte[3], ndc = [recorte[0] / w, recorte[1] / w, recorte[2] / w];
var pantalla = [(ndc[0] + 1) / 2 * 320, (1 - ndc[1]) / 2 * 240];
console.log("modelo ", fmt(modelo));
console.log("mundo  ", fmt(mundo));
console.log("vista  ", fmt(vista));
console.log("recorte", fmt(recorte));
console.log("NDC    ", fmt(ndc));
console.log("pantalla", fmt(pantalla), "-> píxel", Math.floor(pantalla[0]), Math.floor(pantalla[1]));
var junto = aplicar(mul(P, mul(V, M)), modelo);     // la cadena P·V·M de una sola vez
console.log("P·V·M·p ", fmt(junto));
```

2. Ejecútalo:

```
node viaje.js
```

3. Cambia el ojo de `lookAt` a `[0, 4, 12]` y a `[6, 4, 9]` y vuelve a ejecutarlo. Cambia `45` por `90` en la perspectiva y repite.

**Qué observar:** la salida original coincide con la figura del capítulo: mundo (3,1777; 2,4937; −1,5460), vista (3,1777; 1,3713; −10,5644), recorte (5,7538; 3,3105; 9,7677; 10,5644) y el píxel (247, 82). La última línea, con la cadena P·V·M aplicada de una vez, da lo mismo que el viaje por pasos: es la razón por la que el renderizador multiplica las tres matrices una sola vez. Con el ojo en (0; 4; 12), w sube a 13,57 (es la distancia) y el píxel pasa a (227, 92), más cerca del centro (160; 120). Con el ojo en (6; 4; 9) la cámara sigue mirando al objetivo y la punta se corre a (257, 96). Con 90° de campo de visión, el píxel pasa a (196, 104): el mismo punto ocupa menos de la imagen.

## La tetera en alambre: el primer dibujo 3D del renderizador

> **Imagínalo así.** Un farol de papel de China se arma con un esqueleto de alambre antes de pegarle el papel. Si miras solo el esqueleto, ves la forma completa: cada arista, de frente y de atrás, a través de todo. Una malla de triángulos en alambre es ese esqueleto: no sabe qué tapa a qué, solo dónde están las aristas.

Ya hay todo lo necesario para el primer dibujo 3D del renderizador: una malla de triángulos, una cadena de matrices y píxeles. El dibujo en alambre (*wireframe*) toma los tres lados de cada triángulo y traza cada uno como una línea. Hay dos piezas por escribir. La primera es una **línea simple**: se avanza de a un píxel a lo largo del eje en que la línea es más larga y se calcula el otro con una proporción. Se llama DDA (*Digital Differential Analyzer*, analizador diferencial digital). El [capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html) la reemplaza por el algoritmo de Bresenham, que no usa números decimales, con la misma firma, así que no habrá que tocar nada de lo demás:

```
// Una línea simple (DDA): da pasos de un píxel a lo largo del eje más largo. El capítulo 4 la reemplaza por Bresenham.
function dibujarLinea(img, x0, y0, x1, y1, color) {
  var n = Math.max(Math.abs(x1 - x0), Math.abs(y1 - y0), 1);
  for (var i = 0; i <= n; i++) {
    var x = Math.round(x0 + (x1 - x0) * i / n), y = Math.round(y0 + (y1 - y0) * i / n);
    if (x >= 0 && x < img.ancho && y >= 0 && y < img.alto) ponerPixel(img, x, y, color[0], color[1], color[2]);
  }
}
```

La segunda pieza es el **recorte** de los segmentos. Una arista puede tener un extremo dentro del volumen de visión y otro fuera, y, en el caso peor, uno delante de la cámara y otro detrás (w ≤ 0), donde la división no tiene sentido. Antes de dividir, cada segmento se recorta contra los seis planos del volumen, −w ≤ x, y, z ≤ w: si los dos extremos están del lado de afuera de un plano, el segmento se descarta, y si cruza el plano, se acorta hasta el punto de corte. En el [capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html) se hace lo mismo con triángulos (Sutherland-Hodgman); con segmentos es más corto:

```
// Los seis planos del volumen de visión en el espacio de recorte: -w <= x, y, z <= w. «Dentro» es dist >= 0.
var PLANOS = [
  function (v) { return v[3] + v[0]; }, function (v) { return v[3] - v[0]; },
  function (v) { return v[3] + v[1]; }, function (v) { return v[3] - v[1]; },
  function (v) { return v[3] + v[2]; }, function (v) { return v[3] - v[2]; }
];

// Recorta un segmento (dos puntos de recorte) contra los seis planos. Devuelve null si queda fuera.
function recortarSegmento(a, b) {
  for (var i = 0; i < PLANOS.length; i++) {
    var da = PLANOS[i](a), db = PLANOS[i](b);
    if (da < 0 && db < 0) return null;                    // los dos extremos del mismo lado de afuera
    if (da < 0 || db < 0) {                               // cruza el plano: acortarlo hasta el corte
      var t = da / (da - db), q = [0, 1, 2, 3].map(function (k) { return a[k] + t * (b[k] - a[k]); });
      if (da < 0) a = q; else b = q;
    }
  }
  return [a, b];
}
```

Con eso, el dibujo de un segmento y de una malla en alambre son pocas líneas: se transforma cada vértice una vez, se recorta cada arista, se divide por w y se pasa al viewport, y se traza la línea.

```
// Dos puntos en el espacio de recorte -> un segmento en la imagen.
function dibujarSegmento(img, a, b, color) {
  var s = recortarSegmento(a, b);
  if (!s) return;
  var p = aPantalla(s[0], img.ancho, img.alto), q = aPantalla(s[1], img.ancho, img.alto);
  dibujarLinea(img, Math.floor(p[0]), Math.floor(p[1]), Math.floor(q[0]), Math.floor(q[1]), color);
}

// La malla en alambre: todos los vértices por P·V·M una sola vez y las tres aristas de cada triángulo.
// (Una arista compartida se dibuja dos veces; no se nota.)
function dibujarAlambre(img, malla, pvm, color) {
  var pos = malla.posiciones, ind = malla.indices, clip = [];
  for (var i = 0; i < pos.length / 3; i++) clip.push(transformarVertice(pvm, [pos[i * 3], pos[i * 3 + 1], pos[i * 3 + 2]]));
  for (var t = 0; t < ind.length; t += 3)
    for (var e = 0; e < 3; e++) dibujarSegmento(img, clip[ind[t + e]], clip[ind[t + (e + 1) % 3]], color);
}
```

El programa de la tetera completa, con las matrices de la sección 1, es este:

```
var img = crearImagen(320, 240);
var pvm = mul(perspectiva(rad(45), 4 / 3, 0.5, 50), mul(lookAt([0, 4, 9], [0, 1.5, 0], [0, 1, 0]), rotacionY(rad(30))));
dibujarAlambre(img, teselarTetera(6), pvm, [217, 119, 59]);   // la tetera de 2.256 triángulos
```

La malla de n = 6 tiene 1.568 vértices y 2.256 triángulos, de modo que se hacen 6.768 aristas (cada triángulo aporta tres); como las aristas interiores se comparten, hay 3.784 distintas, y cada una se dibuja dos veces. En 320 × 240 píxeles es un dibujo denso. La figura muestra la misma escena con un teselado de n = 4 (992 triángulos), que se lee mejor.

*Diagrama: **La tetera en alambre.** La malla de n = 4 (992 triángulos) con las matrices del curso: ojo (0; 4; 9), objetivo (0; 1,5; 0), 45°. La imagen es de 320 × 240 píxeles y está ampliada al doble. El pico apunta a la derecha y su punta, marcada, cae en el píxel (247, 82); el objetivo (+), en el centro, (160; 120).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html#03-diagrama-6))

Esto es una imagen, pero todavía no un dibujo: en alambre se ve a través de la tetera, y las caras de atrás se superponen con las de adelante. Resolver qué tapa a qué es el trabajo del *z-buffer* del siguiente capítulo.

> **En la práctica.** **Dónde vive esto hoy.** Todos los motores y bibliotecas gráficas tienen estas mismas tres piezas. En three.js, `new THREE.PerspectiveCamera(fov, aspecto, cerca, lejos)` construye la matriz de proyección (con el `fov` vertical en grados), `camera.lookAt(x, y, z)` orienta la cámara y la biblioteca calcula V por ti. En C++, GLM ofrece `glm::lookAt` y `glm::perspective`, con la misma convención de este curso, y los motores de juegos (Unity, Unreal, Godot) tienen un objeto «cámara» con exactamente estos parámetros: campo de visión, planos cercano y lejano. Un *shader* de vértices de WebGL escribe `gl_Position = proyeccion * vista * modelo * vec4(posicion, 1.0)`, que es la cadena P·V·M. En realidad virtual se usan dos cámaras, una por ojo, con volúmenes de visión asimétricos (*off-axis*).

## La idea clave

Un vértice pasa por una cadena de matrices, **modelo, vista y proyección**, y por una división por w. La matriz de modelo M lo coloca en el mundo; la de vista V (*lookAt*) mueve el mundo para que la cámara quede en el origen mirando hacia −z; la de proyección P comprime el volumen de visión en el cubo de −1 a 1 y deja la distancia en w, y la **división de perspectiva** entre w produce el achicamiento de lo lejano. La profundidad resultante no es lineal: casi todo el rango se gasta cerca de la cámara, por lo que conviene alejar el plano cercano. El *viewport* convierte el NDC en píxeles, con la y invertida. La punta del pico hace el recorrido completo, de (3,525; 2,494; 0,250) en el modelo al píxel (247, 82), y con eso el renderizador ya dibuja una tetera, en alambre.

## Pruébate

### Pruébate

- **Con la convención del curso (vectores columna), ¿en qué orden se multiplican las matrices para llevar un punto del modelo al recorte?**
  Respuesta: $P \cdot V \cdot M \cdot p$: la matriz que se aplica primero es la más cercana al vector, M. Se lee de derecha a izquierda; la combinada P·V·M se calcula una vez por objeto.
- **La punta del pico en el espacio de vista tiene z = −10,564. ¿Qué distancia a la cámara tiene y qué vale w en el recorte?**
  Respuesta: La distancia es 10,564 (la cámara mira hacia −z, así que la distancia es −z). La matriz de proyección copia −z en w, así que w = 10,564.
- **La punta del pico cae en (247,14; 82,40) en la pantalla. ¿Qué píxel es y dónde está su centro?**
  Respuesta: El píxel (247, 82), la parte entera de cada coordenada. Su centro está en (247,5; 82,5).
- **Con cerca 0,5 y lejos 50, ¿qué fracción de la profundidad se usa antes de la distancia 4,59?**
  Respuesta: El 90 %: la profundidad guardada vale 0,90 a esa distancia, así que solo queda el 10 % para todo lo que está de 4,59 a 50.
- **¿Por qué el recorte se hace en el espacio de recorte y no después de dividir entre w?**
  Respuesta: Porque un punto detrás de la cámara tiene w ≤ 0, y dividir daría un valor inválido o un punto que parece estar delante. En el espacio de recorte la prueba es −w ≤ x, y, z ≤ w, sin división.
- **¿Qué tiene la última fila de la matriz ortográfica que no tenga la de perspectiva?**
  Respuesta: La ortográfica tiene (0, 0, 0, 1): w vale 1 y la división no cambia nada. La de perspectiva tiene (0, 0, −1, 0): w = −z, y la división produce el achicamiento con la distancia.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se relacionan la distancia focal, el tamaño del sensor y el campo de visión vertical de una cámara real, y cómo se convierten en el `fovy` de una matriz de proyección?
   Pista: busca «focal length sensor size field of view formula».
2. Dado el valor de profundidad del z-buffer, ¿cómo se recupera la distancia a la cámara en un *shader*?
   Pista: busca «linearize depth OpenGL».
3. ¿Por qué muchos juegos fijan el campo de visión horizontal en vez del vertical, y qué pasa con la imagen en una pantalla panorámica de 21:9?
   Pista: busca «Hor+ field of view ultrawide».
4. ¿Qué es la profundidad invertida (*reversed-Z*) y por qué reparte mejor la precisión con números de punto flotante?
   Pista: busca «reversed-Z depth buffer floating point».
5. ¿Qué es un plano de recorte oblicuo (*oblique near plane clipping*) y para qué sirve con los espejos y el agua?

## Para saber más

### Para saber más

- [WebGL Fundamentals: Cámara 3D](https://webglfundamentals.org/webgl/lessons/webgl-3d-camera.html) · la cámara y la matriz de vista con WebGL, en inglés
- [Song Ho Ahn: OpenGL Projection Matrix](https://www.songho.ca/opengl/gl_projectionmatrix.html) · la deducción paso a paso de las matrices de perspectiva y ortográfica, en inglés
- [Scratchapixel: The Perspective and Orthographic Projection Matrix](https://www.scratchapixel.com/lessons/3d-basic-rendering/perspective-and-orthographic-projection-matrix/building-basic-perspective-projection-matrix.html) · la proyección construida desde la semejanza de triángulos, en inglés
- [Nathan Reed, Depth Precision Visualized](https://developer.nvidia.com/content/depth-precision-visualized) · cómo se reparte la precisión del z-buffer, con profundidad invertida, en inglés
- [Documentación de three.js: PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera) · los parámetros de una cámara de perspectiva en una biblioteca real, en inglés
