---
titulo: "Píxeles, imágenes y el *pipeline* gráfico"
curso: "Computación gráfica"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Píxeles, imágenes y el *pipeline* gráfico

*Una imagen en la pantalla es una cuadrícula de números, y dibujar una escena en tres dimensiones es decidir cuál escribir en cada casilla. Este capítulo abre el curso con tres preguntas: qué es una imagen en memoria, de qué manera una computadora puede decidir qué se ve en cada píxel, y por qué etapas pasa un triángulo hasta convertirse en píxeles. Al final tendrás el primer pedazo del renderizador del curso, un lienzo de 320 × 240 píxeles donde tu código escribe cada color, y el mapa del viaje que seguirá la tetera de Utah durante los doce capítulos que faltan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html.

El material de Computación está en proceso de curado: puede tener errores.

## Historia: Sketchpad, la tetera de Utah, las películas y las GPU

> **Imagínalo así.** Imagina que una pantalla es un tablero de bombillas de colores, miles de filas por miles de columnas. Dibujar es decidir, sesenta veces por segundo, cuánto brilla cada una. Todo lo que verás en este curso, de una tetera iluminada a una película, es una receta para llenar ese tablero con los números correctos.

La **computación gráfica** (*computer graphics*) es la disciplina que fabrica imágenes con un computador. Sus ideas tienen pocas décadas, y conviene verlas en orden porque cada capítulo de este curso corresponde a un hito de la historia.

En **1963**, Ivan Sutherland presentó en el MIT (*Massachusetts Institute of Technology*) su tesis doctoral, **Sketchpad**, un programa para una computadora experimental, la TX-2, del Laboratorio Lincoln. Con una pluma óptica (*light pen*) el usuario dibujaba líneas y arcos directamente sobre la pantalla; podía definir un dibujo una vez y reutilizarlo muchas veces, y fijar restricciones, como «estos dos lados son paralelos». Se le considera el origen de los gráficos interactivos y de las interfaces gráficas, y Sutherland recibió el Premio Turing en 1988 por ese trabajo pionero. La pantalla de Sketchpad era **vectorial** (*vector display*): el haz del tubo de rayos catódicos (CRT, *cathode-ray tube*) recorría las líneas una por una, sin cuadrícula.

A comienzos de los años setenta la memoria se abarató lo bastante para guardar una imagen entera, casilla por casilla, y aparecieron las pantallas de **trama** (*raster display*) con su *framebuffer*, que es el tema de la segunda sección. Casi enseguida, la Universidad de Utah se volvió el centro de la disciplina. Allí Edwin Catmull propuso en 1974 el **z-buffer** (*depth buffer*, la memoria de profundidad que resuelve qué está delante, capítulo 4) y el mapeo de texturas (*texture mapping*, capítulo 7); Bui Tuong Phong describió en 1975 su modelo de sombreado (capítulo 6); y ese mismo año Martin Newell modeló la **tetera de Utah**: tomó una tetera Melitta de su casa, dibujó su perfil y escribió los puntos de control de 32 parches de Bézier (*Bézier patches*, superficies curvas definidas por puntos de control) que la describen. La tetera se volvió el «Hola, mundo» de los gráficos. Está en casi todas las bibliotecas, y es la protagonista de este curso: sus datos originales tienen 306 puntos de control, y el renderizador del curso usa la versión de 290 puntos únicos.

*Diagrama: **Línea de tiempo.** Una línea del tiempo de 1960 a 2025 con diez hitos, cada uno con su año. 1963: Sketchpad (Sutherland, MIT). 1974: z-buffer y texturas (Catmull). 1975: la tetera de Newell y el sombreado de Phong. 1992: OpenGL 1.0 (*Open Graphics Library*, una interfaz común para gráficos 3D). 1995: Toy Story. 1999: GeForce 256, la primera «GPU» (*Graphics Processing Unit*, procesador gráfico) comercial. 2001: sombreadores (*shaders*) programables (GeForce 3). 2011: WebGL (*Web Graphics Library*, gráficos 3D en el navegador). 2018: trazado de rayos en la GPU (la línea RTX de NVIDIA). 2023: WebGPU (la interfaz gráfica moderna de los navegadores) activado por omisión en Chrome.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-diagrama-1))

Después vinieron las películas y el hardware. En **1995**, Pixar estrenó *Toy Story*, el primer largometraje hecho por completo por computadora; Pixar nació de la división de gráficos de Lucasfilm, que dirigía el propio Catmull. En esos años el dibujo de triángulos pasó de la CPU (*Central Processing Unit*, procesador central) a tarjetas dedicadas, y OpenGL, nacida en **1992**, les puso un lenguaje compartido. En **1999**, NVIDIA vendió la GeForce 256 como la primera **GPU**, porque ya hacía en hardware la transformación y la iluminación de los vértices. En 2001, la GeForce 3 permitió que el programador escribiera sus propios **sombreadores**, y desde entonces la GPU dejó de ser una tarjeta de dibujo para ser un procesador paralelo programable, el tema de los capítulos 8 y 9. Los hitos recientes son WebGL (2011), que llevó la GPU al navegador; el trazado de rayos en hardware (2018) y WebGPU, activado por omisión en Chrome en 2023.

## La imagen como arreglo de píxeles: el *framebuffer*

> **Imagínalo así.** Una hoja de cuaderno cuadriculado, en la que cada casilla se rellena con un solo color, es una imagen. Para describirla por teléfono, bastaría leer las casillas de arriba abajo y de izquierda a derecha, una por una: «naranja, naranja, blanco…». Una imagen digital es exactamente esa lista.

Un **píxel** (*pixel*, de *picture element*, elemento de imagen) es una casilla de la cuadrícula con un color. Una imagen es un **arreglo** (*array*) de píxeles, y la memoria donde vive la imagen que se está dibujando para la pantalla se llama ***framebuffer*** (memoria de cuadro). La pantalla lo lee una y otra vez, unas 60 veces por segundo, y muestra lo que haya adentro: dibujar es escribir en esa memoria.

Cada píxel guarda cuatro números: **rojo, verde, azul y alfa** (RGBA, *red, green, blue, alpha*). Con 8 bits por canal cada uno va de 0 a 255, lo que da $256^3 = 16.777.216$ colores; el **alfa** es la opacidad (255, totalmente opaco; 0, transparente; capítulo 5). La imagen del renderizador del curso mide **320 × 240 píxeles** (una proporción de 4:3, la de las pantallas de antes) y tiene $320 \cdot 240 = 76.800$ píxeles de 4 bytes: **307.200 bytes, 300 KiB**.

Los píxeles se guardan **por filas**: primero toda la fila 0, luego la fila 1, y así. El píxel $(x, y)$ de una imagen de ancho $w$ empieza en el byte

$$
i = (y \cdot w + x) \cdot 4,
$$

y los cuatro bytes siguientes son su R, G, B y A. Para la punta del pico de la tetera, que más adelante cae en el píxel (247, 82), eso da $i = (82 \cdot 320 + 247) \cdot 4 = 105.948$. Fíjate en el sistema de coordenadas: en la pantalla el **origen está arriba a la izquierda** y la **y crece hacia abajo**, al revés del plano cartesiano que dibujas en el cuaderno. Y el **centro** del píxel $(i, j)$ está en $(i + 0{,}5;\ j + 0{,}5)$: las coordenadas enteras son las esquinas entre píxeles.

*Diagrama: **El *framebuffer*.** A la izquierda, la esquina superior izquierda de la imagen de 320 × 240 con el origen (0, 0) arriba a la izquierda, la x hacia la derecha y la y hacia abajo, y marcado un píxel. En el centro, la memoria: filas de 320 píxeles una tras otra, 1.280 bytes por fila; la fila 82 empieza en el byte 104.960, y el píxel (247, 82) en el 105.948 con sus cuatro bytes R, G, B y A. A la derecha, el tamaño de tres imágenes con área proporcional: 320 × 240, con 76.800 píxeles y 300 KiB; Full HD (1.920 × 1.080), con 7,91 MiB; y 4K (3.840 × 2.160), con 31,64 MiB.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-diagrama-2))

Las cuentas importan porque el trabajo crece con los píxeles. Una imagen **Full HD** (1.920 × 1.080) tiene 2.073.600 píxeles, 27 veces más que la del curso, y ocupa 7,91 MiB; una **4K** (3.840 × 2.160), 8.294.400 píxeles y 31,64 MiB. A 60 cuadros por segundo, Full HD exige decidir **124,4 millones de píxeles por segundo**. Una CPU con un solo hilo, haciendo esto en JavaScript, no llegaría; la GPU, con miles de unidades trabajando en paralelo, sí. Por eso el curso trabaja a 320 × 240: es lo bastante pequeño para que tu navegador dibuje cada imagen en una fracción de segundo con código simple, y es lo bastante grande para ver una tetera reconocible.

Dos detalles prácticos. El primero: el arreglo de bytes de un lienzo (*canvas*) en JavaScript es un `Uint8ClampedArray`, un arreglo de enteros de 8 bits que **satura**: si le escribes 300 guarda 255, y si escribes −5 guarda 0; los decimales se redondean. El segundo: los números 0 a 255 no son cantidades proporcionales de luz, sino una codificación pensada para la pantalla (sRGB, *standard RGB*, RGB estándar); el capítulo 5 explica por qué importa y cuándo se debe calcular en otra escala.

### Práctica (en el navegador): Mira los bytes de una imagen en la consola de tu navegador

No necesita instalar nada. Vas a crear una imagen de 320 × 240 con un degradado, leer cuántos bytes ocupa y ver los cuatro bytes del píxel (247, 82). Solo lee y escribe memoria de tu propia pestaña.

1. Abre una pestaña en blanco (escribe `about:blank` en la barra de direcciones) y abre la consola de las herramientas de desarrollo con la tecla F12 o con Ctrl+Mayús+J (en macOS, Cmd+Opción+J).
2. Pega este programa y pulsa Intro:

```
const img = new ImageData(320, 240);
for (let y = 0; y < 240; y++) {
  for (let x = 0; x < 320; x++) {
    const i = (y * 320 + x) * 4;
    img.data[i] = x * 255 / 319;
    img.data[i + 1] = y * 255 / 239;
    img.data[i + 2] = 128;
    img.data[i + 3] = 255;
  }
}
const k = (82 * 320 + 247) * 4;
console.log(img.data.length, k, Array.from(img.data.slice(k, k + 4)));
```

3. Cambia `128` por `300` en la línea del azul (`img.data[i + 2]`), vuelve a ejecutar y mira el valor del píxel. Después prueba con `-5`.

**Qué observar:** el primer número es 307.200, los bytes de la imagen (320 × 240 × 4); el segundo, 105.948, el índice de la fórmula de la sección; y el arreglo es `[197, 87, 128, 255]`, el color del píxel (247, 82) del degradado. Con 300 el azul queda en 255 y con −5 en 0: el arreglo satura en vez de dar la vuelta, que es lo que se espera de un lienzo.

## Gráficos vectoriales y de trama

> **Imagínalo así.** Para pasarle un dibujo a un amigo hay dos maneras. Puedes darle **instrucciones** («un círculo de 80 de radio en el centro, naranja») o enviarle una **fotografía del cuaderno cuadriculado**, casilla por casilla. Con las instrucciones, él puede dibujar el círculo del tamaño que quiera; con la foto, si la amplía, verá los cuadritos.

Los **gráficos vectoriales** (*vector graphics*) guardan **instrucciones**: figuras definidas por números, como un círculo con su centro y su radio, un trazo con sus puntos de control, un relleno. Los **gráficos de trama** (*raster graphics*, o de mapa de bits) guardan **píxeles**. El círculo del laboratorio se escribiría en SVG (*Scalable Vector Graphics*, gráficos vectoriales escalables) con una línea:

```
<svg width="320" height="240"><circle cx="160" cy="120" r="80" fill="#D9773B"/></svg>
```

Esa línea pesa menos de 100 bytes, y se ve igual de nítida en una pantalla de teléfono que en un cartel. La versión de trama del mismo círculo, de 320 × 240, ocupa 300 KiB sin comprimir y al ampliarla muestra escalones.

*Diagrama: **Vectorial frente a trama.** Dos recuadros con el mismo círculo. A la izquierda, el círculo vectorial a tamaño 1× y a 3×, nítido en ambos. A la derecha, el círculo de trama como casillas de color a 1× y a 2,4×, donde se ven los escalones. Debajo, una tabla de cuatro filas: lo que se guarda (instrucciones frente a color de cada píxel), qué pasa al ampliar (sigue nítido frente a se ven los píxeles), de qué depende el tamaño (de la complejidad frente a la resolución) y ejemplos (SVG, PDF y tipografías frente a PNG, JPEG y la pantalla).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-diagrama-3))

Cada formato sirve para lo suyo. Lo vectorial gana en logotipos, mapas, diagramas, planos y tipografías, donde importan las formas limpias a cualquier tamaño. Lo de trama gana en fotografías y en cualquier cosa con detalle continuo, que sería absurdo describir con figuras. Un formato como PNG (*Portable Network Graphics*) o JPEG (*Joint Photographic Experts Group*) comprime la trama; SVG y PDF (*Portable Document Format*, formato de documento portátil) guardan instrucciones.

Pero hay un punto central para este curso: **la pantalla es de trama**. Aun lo vectorial, para verse, tiene que convertirse en píxeles: cuando tu navegador muestra el SVG de arriba, calcula cuáles píxeles quedan dentro del círculo y los pinta. Esa conversión se llama **rasterizado** (*rasterization*). El curso trata de cómo se hace con triángulos, que son «figuras vectoriales» de tres vértices: la tetera, el piso y casi todo lo que verás son triángulos que alguien tiene que convertir en píxeles.

## Escenas, mallas de triángulos y por qué triángulos

> **Imagínalo así.** Una escultura hecha de piezas planas de cartulina, pegadas por las aristas, parece curva si las piezas son pequeñas. La computadora no tiene arcilla ni pinceles: modela el mundo con un puzzle de piezas planas, y cuantas más piezas, más lisa se ve la superficie.

Una **escena** (*scene*) es la descripción de lo que se va a fotografiar: los **objetos** con su forma, sus **materiales**, las **luces** y la **cámara**. La escena de este curso, que usarán los capítulos 1 a 9, es corta: una tetera apoyada en un piso de ajedrez de 20 × 20 unidades, una luz puntual blanca en (5; 8; 6) y una cámara en (0; 4; 9) que mira hacia (0; 1,5; 0).

La forma de cada objeto se describe con una **malla** (*mesh*) de triángulos: una lista de **vértices** (*vertices*), los puntos con sus datos, y una lista de **índices** que agrupa los vértices de tres en tres. Cada vértice guarda, como mínimo, su posición $(x, y, z)$ y, según el capítulo, su normal, sus coordenadas de textura y su color. Compartir vértices ahorra memoria: la tetera del curso, con la resolución que usaremos (6 subdivisiones por lado de cada parche), tiene **1.568 vértices y 2.256 triángulos**, o sea 6.768 índices. Con tres `float` de 4 bytes por posición y otros tres por normal, y un `Uint32` por índice, son unos 64.704 bytes, alrededor de 63 KiB. Y la resolución es una decisión: con 1 subdivisión salen 128 vértices y 52 triángulos (una tetera «de cartón»), y con 12, 5.408 vértices y 9.120 triángulos.

Hay varias razones para que el triángulo sea la pieza universal:

- **Siempre es plano.** Tres puntos definen un único plano. Con cuatro, no: un cuadrilátero con sus vértices fuera de un plano es una superficie torcida y ambigua.
- **Siempre es convexo.** Todo punto del interior se alcanza en línea recta desde cualquier otro; no hay entrantes ni agujeros que tratar aparte.
- **Es la pieza mínima.** Cualquier polígono se parte en triángulos, y ninguna figura de menos lados es una superficie.
- **Se interpola con facilidad.** Dentro de un triángulo, cualquier dato de sus tres vértices (color, normal, coordenada de textura) se reparte con una fórmula sencilla, las coordenadas baricéntricas (*barycentric coordinates*) del capítulo 4.
- **El hardware está hecho para ellos.** Las GPU rasterizan triángulos; todo lo demás se les convierte antes.

Los artistas modelan a menudo con cuadriláteros, y los ingenieros con superficies curvas, como los parches de Bézier de la tetera (capítulo 12), pero antes de dibujar todo se **tesela** (*tessellate*, se parte en triángulos). Existen otras maneras de representar una forma: nubes de puntos (*point clouds*), volúmenes de vóxeles (*voxels*, píxeles en 3D), funciones de distancia con signo (*signed distance functions*) o los campos neuronales de radiancia (*neural radiance fields*, NeRF), pero este curso se queda con triángulos, y vuelve a lo demás cuando haga falta.

## Rasterizar o trazar rayos: dos maneras de responder qué se ve en cada píxel

> **Imagínalo así.** Para pintar un mosaico de una ciudad hay dos maneras de organizar el trabajo. Puedes ir **edificio por edificio**, y para cada uno marcar los azulejos que cubre. O puedes ir **azulejo por azulejo**, y para cada uno preguntar qué edificio se ve ahí. Obtienes el mismo mosaico, pero con otro orden y con otro costo.

Dibujar una escena es responder, para cada píxel, a una pregunta: **¿qué se ve ahí?** Hay dos grandes familias de respuestas.

**Rasterizar** (*rasterization*) recorre los **objetos**. Para cada triángulo, calcula en qué píxeles de la imagen cae y los pinta, y se queda con el más cercano al ojo cuando varios triángulos caen en el mismo píxel. Es el orden «objeto por objeto» de los gráficos de tiempo real: videojuegos, aplicaciones 3D, el navegador, y la vía de los capítulos 4 a 9.

**Trazar rayos** (*ray tracing*) recorre los **píxeles**. Para cada píxel lanza un rayo desde el ojo, a través de ese píxel, hacia la escena; averigua con qué triángulo choca primero, y de ahí puede seguir: un rayo hacia la luz para saber si hay sombra, otro en la dirección del reflejo, otro a través del vidrio. Es el orden «píxel por píxel», que modela la luz de manera física y es la vía de los capítulos 10 y 11.

*Diagrama: **Dos órdenes de los mismos dos bucles.** A la izquierda, rasterizar: una cuadrícula de 16 × 12 píxeles con un triángulo, donde 53 píxeles tienen el centro dentro; debajo, el bucle «para cada triángulo, para cada píxel que cubre, guarda el color más cercano». A la derecha, trazar rayos: un ojo, una columna de píxeles, rayos que salen por el centro de cada uno y los que golpean un triángulo resaltados; debajo, el bucle «para cada píxel, para cada triángulo, ¿lo toca el rayo?». Al pie, la fuerza bruta del trazado: 2.256 triángulos por 76.800 píxeles son 173.260.800 pruebas.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-diagrama-4))

La diferencia de costo explica por qué la mayoría de los gráficos interactivos siguen rasterizando. Rasterizar solo toca los píxeles que cada triángulo cubre. Trazar rayos, sin ayuda, prueba cada rayo contra cada triángulo: en la imagen del curso serían $76.800 \times 2.256 = 173.260.800$ pruebas solo para los rayos primarios. Se resuelve con **estructuras de aceleración** (*acceleration structures*) que descartan grupos enteros de triángulos (capítulo 10), y con GPU modernas que las traen en hardware.

La separación no es rígida. Los videojuegos actuales rasterizan la imagen principal y trazan rayos solo para reflejos, sombras y luz indirecta; y los estudios de cine usan el trazado de caminos (*path tracing*, capítulo 11) para toda la imagen, con minutos u horas por cuadro. En este curso verás las dos, y entenderás qué hace cada una bien. Rasterizado y trazado de rayos tampoco se reparten el curso a mitades por casualidad: son las dos preguntas que cualquier renderizador, en cualquier época, ha tenido que responder.

## Las etapas del *pipeline*: vértices, ensamblado, rasterizado, fragmentos y salida

> **Imagínalo así.** Una línea de ensamblaje de una fábrica: cada estación hace una tarea sencilla y pasa la pieza a la siguiente. Mientras una estación trabaja en la pieza 5, la anterior ya trabaja en la 6. Se produce mucho más que si una sola persona hiciera el producto entero.

El camino de un triángulo desde la malla hasta la imagen se llama ***pipeline* gráfico** (*graphics pipeline*, tubería o línea de producción de gráficos), y tiene cinco etapas, las mismas en OpenGL, WebGL, Direct3D, Vulkan o Metal.

1. **Vértices** (*vertex processing*). Cada vértice de la malla pasa por una función que lo coloca: lo mueve a su lugar en la escena, lo ve desde la cámara y lo proyecta sobre la imagen. Son multiplicaciones por matrices (capítulos 2 y 3).
2. **Ensamblado** (*primitive assembly*). Los índices agrupan los vértices ya transformados de tres en tres y forman **triángulos**. Aquí también se descarta lo que cae fuera de la vista (recorte, *clipping*, capítulo 4).
3. **Rasterizado** (*rasterization*). Cada triángulo se convierte en el conjunto de píxeles que cubre. Cada píxel cubierto es un **fragmento** (*fragment*): un candidato a pintar, con sus datos interpolados desde los vértices (capítulo 4).
4. **Fragmentos** (*fragment processing*). Se calcula el color de cada fragmento: la luz, el material, la textura (capítulos 5 a 7).
5. **Salida** (*output merging*). Se decide si el fragmento gana: la **prueba de profundidad** (*depth test*) lo compara con lo que ya hay en el píxel, y si está más cerca, se escribe su color en el *framebuffer* (capítulo 4). Aquí también se mezclan transparencias.

*Diagrama: **El *pipeline* de cinco etapas.** De izquierda a derecha: 1 · Vértices (entran 1.568 vértices y pasan por las matrices), 2 · Ensamblado (6.768 índices forman 2.256 triángulos), 3 · Rasterizado (cada triángulo se convierte en fragmentos), 4 · Fragmentos (se calcula color y profundidad de cada uno) y 5 · Salida (prueba de profundidad y escritura en el *framebuffer* de 320 × 240). Debajo de cada caja, el mismo triángulo en su forma en esa etapa: tres puntos, un triángulo, píxeles cubiertos, píxeles con color y la imagen final. Al pie, una nota: en una GPU, las etapas 1 y 4 son programas del usuario.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-diagrama-5))

Los cuerpos de las etapas 1 y 4 son funciones escritas por el programador: en la GPU se llaman **sombreadores** (*shaders*: de vértices y de fragmentos) y son los programas de los capítulos 8 y 9. Las demás etapas son hardware fijo, que se configura pero no se programa. En el renderizador del curso, escrito en JavaScript, las cinco son código tuyo, y cabe en pocas líneas. Este es el esqueleto que irá llenándose, con cada capítulo escribiendo una pieza:

```
// esquema del renderizador: cada capítulo aporta una de estas piezas
var pos = malla.posiciones, c = [];                       // x, y, z de cada vértice, seguidos
for (var i = 0; i < pos.length; i += 3)                   // 1. vértices (caps. 2 y 3)
  c.push(transformarVertice(pvm, [pos[i], pos[i + 1], pos[i + 2]]));   // [x, y, z, w] en el espacio de recorte
for (var t = 0; t < malla.indices.length; t += 3) {       // 2. ensamblado
  var i0 = malla.indices[t], i1 = malla.indices[t + 1], i2 = malla.indices[t + 2];
  dibujarTrianguloClip(img, zbuf, c[i0], c[i1], c[i2], sombreador);    // recorte, 3, 4 y 5 (cap. 4)
}
```

Para ver el viaje completo, sigue **un solo vértice**: la punta del pico de la tetera. En la malla tiene las coordenadas (3,525; 2,494; 0,250), en el sistema de la propia tetera. La matriz de modelo, que gira la tetera 30° y la deja en su pose, lo lleva a (3,178; 2,494; −1,546) en la escena. La matriz de vista lo expresa desde el punto de vista de la cámara: (3,178; 1,371; −10,564), unas 10,6 unidades delante del ojo. La de proyección lo envía al espacio de recorte, (5,754; 3,311; 9,768; 10,564), donde aparece un cuarto número, $w$. Al dividir entre $w = 10{,}564$ salen las coordenadas normalizadas (0,5446; 0,3134; 0,9246), dentro de un cubo de −1 a 1. Y un último ajuste de escala las convierte en **píxeles** de la imagen de 320 × 240: x = 247,14 e y = 82,40, es decir, el **píxel (247, 82)**. Como comprobación, el punto al que mira la cámara, (0; 1,5; 0), cae en el centro, (160; 120).

*Diagrama: **El viaje de la punta del pico.** Seis cajas de arriba abajo, una por espacio de coordenadas, con las coordenadas del vértice: modelo (3,525; 2,494; 0,250), mundo (3,178; 2,494; −1,546), vista (3,178; 1,371; −10,564), recorte (5,754; 3,311; 9,768; 10,564), normalizado (0,5446; 0,3134; 0,9246) y pantalla, el píxel (247, 82). Entre cada par, la operación: matriz de modelo, matriz de vista, matriz de proyección, división entre w y ajuste a 320 × 240. A la derecha, la imagen con el píxel (247, 82) y el centro (160, 120) marcados.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-diagrama-6))

El detalle de cómo se arma cada matriz es del capítulo 2 (modelo) y del [capítulo 3](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html) (vista, proyección y la división). Por ahora basta quedarse con la forma: un punto entra en un extremo con tres números y sale en el otro con dos coordenadas de píxel y un número de profundidad, y en el medio solo hay multiplicaciones.

> **Laboratorio interactivo: El *pipeline* animado: sigue un triángulo de etapa en etapa hasta que se convierte en píxeles**
>
> Pulsa «Siguiente» (o «Reproducir») y mira el mismo triángulo en las cinco etapas: tres puntos, un triángulo, 53 píxeles con el centro dentro, los mismos píxeles con color y la imagen final. Elige un píxel con los números o tocándolo para ver sus coordenadas baricéntricas y su color. Arrastra los controles del vértice C y mira cómo cambia la cantidad de fragmentos.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-lab-2

## El renderizador del curso: un lienzo de JavaScript donde escribimos cada píxel

> **Imagínalo así.** Para aprender a cocinar conviene empezar con una sartén, no con una cocina industrial. El renderizador del curso es esa sartén: pequeño, hecho a mano, y cada pieza se entiende porque la escribiste tú. Los motores profesionales hacen lo mismo con más potencia y menos transparencia.

El **renderizador del curso** es un programa en JavaScript, sin bibliotecas, que parte de dos funciones y crece capítulo a capítulo. Las dos primeras son la imagen y el píxel:

```
function crearImagen(ancho, alto) {
  return { ancho: ancho, alto: alto, datos: new Uint8ClampedArray(ancho * alto * 4) };
}

function ponerPixel(img, x, y, r, g, b) {
  x = Math.floor(x); y = Math.floor(y);
  if (x < 0 || y < 0 || x >= img.ancho || y >= img.alto) return;   // fuera de la imagen: se ignora
  var i = (y * img.ancho + x) * 4;                                 // la fórmula de la sección 2
  img.datos[i] = r; img.datos[i + 1] = g; img.datos[i + 2] = b; img.datos[i + 3] = 255;
}
```

`crearImagen` reserva los 307.200 bytes, todos en cero (negro transparente), y `ponerPixel` escribe un color opaco donde se le pide. Con eso ya se puede dibujar cualquier cosa. Un degradado es un doble bucle:

```
var img = crearImagen(320, 240);
for (var y = 0; y < img.alto; y++) {
  for (var x = 0; x < img.ancho; x++) {
    ponerPixel(img, x, y, x * 255 / 319, y * 255 / 239, 128);
  }
}
```

Para mostrar el resultado en la página, se le entregan los bytes a un lienzo de HTML:

```
var lienzo = document.getElementById("lienzo");            // <canvas width="320" height="240">
lienzo.getContext("2d").putImageData(new ImageData(img.datos, img.ancho, img.alto), 0, 0);
```

El lienzo (`canvas`) no hace nada más: no dibuja líneas ni rellena figuras. Solo recibe los píxeles. El resto, todo lo que hace una GPU, se escribe en el curso. Y el estilo `image-rendering: pixelated` le dice al navegador que, al ampliar la imagen, no suavice: así los laboratorios muestran los píxeles como cuadrados.

Cada capítulo agrega a este núcleo una pieza, con nombres que se mantienen de principio a fin:

| Capítulo | Pieza nueva |
|---|---|
| 1 | `crearImagen`, `ponerPixel` |
| 2 | `transformarVertice(m, p)` y las matrices de `mat.js`: `traslacion`, `rotacionY` |
| 3 | `lookAt`, `perspectiva`, `aPantalla`, `dibujarLinea` (versión simple, de pasos de un píxel) y `dibujarAlambre` |
| 4 | `dibujarLinea` (versión de Bresenham, que reemplaza a la simple), `funcionArista`, `dibujarTriangulo` y `dibujarTrianguloClip`, con *z-buffer* |
| 5 y 6 | el color en espacio lineal y `sombrearBlinnPhong` |
| 7 | `muestrear` (texturas y *mipmaps*) |
| 8 y 9 | el mismo *pipeline* en WebGL 2 y WebGPU |
| 10 y 11 | `trazar`, `intersecarEsfera`, `intersecarTriangulo` |

> **Laboratorio interactivo: Escribe píxeles en un lienzo con código: un degradado, un círculo y un patrón de ajedrez, con el resultado en vivo**
>
> Elige un ejemplo y pulsa «Ejecutar». Edita el código y vuelve a ejecutar: cambia el radio del círculo, el tamaño de las casillas del ajedrez o la fórmula del degradado. Pasa el mouse por la imagen, o escribe x e y, para leer los cuatro bytes de cualquier píxel en la lupa. Con el degradado, el píxel (247, 82) vale (197, 87, 128, 255). Si el código tiene un error, el laboratorio lo muestra en vez de romperse.
>
> El código recibe `img` (la imagen de 320 × 240) y `ponerPixel(img, x, y, r, g, b)`. Los colores van de 0 a 255. Tu código corre en tu navegador; si tiene un error, se muestra abajo y no se rompe la página. Cuidado: un bucle que nunca termina, como `for (;;) {}`, congela la pestaña y hay que cerrarla.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/01-pixeles-y-pipeline.html#01-lab-1

### Práctica (en la terminal): Escribe una imagen a un archivo PNG con Node

Necesitas Node.js (la versión 18 o posterior; `node --version` te lo dice y la descarga está en [nodejs.org](https://nodejs.org/en/download)). El programa usa las dos funciones del renderizador y un escritor de PNG de unas 20 líneas, sin instalar nada. Crea una carpeta nueva y trabaja ahí.

1. Crea la carpeta y entra en ella:

```
mkdir grafica
cd grafica
```

2. Guarda este programa con el nombre `imagen.js`:

```
const fs = require("fs");
const zlib = require("zlib");

function crearImagen(ancho, alto) {
  return { ancho: ancho, alto: alto, datos: new Uint8ClampedArray(ancho * alto * 4) };
}
function ponerPixel(img, x, y, r, g, b) {
  x = Math.floor(x); y = Math.floor(y);
  if (x < 0 || y < 0 || x >= img.ancho || y >= img.alto) return;
  const i = (y * img.ancho + x) * 4;
  img.datos[i] = r; img.datos[i + 1] = g; img.datos[i + 2] = b; img.datos[i + 3] = 255;
}

// Guarda la imagen como PNG (un formato de trama comprimido).
function crc32(buf) {
  let c, crc = 0xffffffff;
  for (let n = 0; n < buf.length; n++) {
    c = (crc ^ buf[n]) & 0xff;
    for (let k = 0; k < 8; k++) c = c & 1 ? 0xedb88320 ^ (c >>> 1) : c >>> 1;
    crc = (crc >>> 8) ^ c;
  }
  return (crc ^ 0xffffffff) >>> 0;
}
function trozo(tipo, datos) {
  const largo = Buffer.alloc(4); largo.writeUInt32BE(datos.length);
  const cuerpo = Buffer.concat([Buffer.from(tipo), datos]);
  const crc = Buffer.alloc(4); crc.writeUInt32BE(crc32(cuerpo));
  return Buffer.concat([largo, cuerpo, crc]);
}
function guardarPNG(img, ruta) {
  const cab = Buffer.alloc(13);
  cab.writeUInt32BE(img.ancho, 0); cab.writeUInt32BE(img.alto, 4);
  cab[8] = 8; cab[9] = 6; // 8 bits por canal, RGBA
  const filas = Buffer.alloc((img.ancho * 4 + 1) * img.alto);
  for (let y = 0; y < img.alto; y++) {
    filas[y * (img.ancho * 4 + 1)] = 0; // sin filtro
    Buffer.from(img.datos.buffer, y * img.ancho * 4, img.ancho * 4).copy(filas, y * (img.ancho * 4 + 1) + 1);
  }
  const png = Buffer.concat([Buffer.from([137, 80, 78, 71, 13, 10, 26, 10]), trozo("IHDR", cab), trozo("IDAT", zlib.deflateSync(filas)), trozo("IEND", Buffer.alloc(0))]);
  fs.writeFileSync(ruta, png);
  return png.length;
}

const img = crearImagen(320, 240);
for (let y = 0; y < img.alto; y++) {
  for (let x = 0; x < img.ancho; x++) ponerPixel(img, x, y, x * 255 / 319, y * 255 / 239, 128);
}
console.log("bytes en memoria:", img.datos.length);
const i = (82 * 320 + 247) * 4;
console.log("pixel (247, 82):", Array.from(img.datos.slice(i, i + 4)));
console.log("bytes del PNG:", guardarPNG(img, "imagen.png"));
```

3. Ejecútalo y abre la imagen:

```
# Windows (PowerShell)
node imagen.js
start imagen.png

# macOS
node imagen.js
open imagen.png

# Linux
node imagen.js
xdg-open imagen.png
```

4. Cambia el degradado por un círculo o un ajedrez (puedes copiar el código del laboratorio anterior) y vuelve a ejecutarlo.

**Qué observar:** el programa imprime 307.200 bytes en memoria y el píxel (247, 82) como `[ 197, 87, 128, 255 ]`; el archivo PNG pesa menos (unos 150.000 bytes con este degradado, porque el PNG comprime), pero la imagen en memoria es la misma. Lo que acabas de hacer es lo que hacen todos los capítulos del curso: escribir bytes en un arreglo; llevarlos a la pantalla es solo un último paso.

> **En la práctica.** **Dónde vive esto hoy.** Cada vez que tu navegador, un videojuego o una película muestra algo, termina en un *framebuffer*. Los motores de juegos (Unreal, Unity, Godot) y las bibliotecas 3D de la web (three.js, Babylon.js) rasterizan triángulos por GPU con el *pipeline* de este capítulo; las API (*Application Programming Interfaces*, interfaces de programación) de bajo nivel son Vulkan, Direct3D 12, Metal y WebGPU, y por debajo de cada navegador moderno corre WebGL o WebGPU. Los programas de animación y de efectos visuales renderizan con trazado de caminos en la CPU o la GPU. Y el trazado de rayos acelerado por hardware, desde 2018, mezcla las dos familias en un mismo juego. El mismo conjunto de ideas que construyes aquí, a una escala menor, mueve todo eso.

## La idea clave

Una imagen es un **arreglo de números**, un *framebuffer* de píxeles RGBA donde el píxel $(x, y)$ empieza en el byte $(y \cdot w + x) \cdot 4$, y **renderizar es decidir el color de cada uno**. Hay dos maneras de decidirlo: **rasterizar**, que recorre los triángulos y pinta los píxeles que cubren, y **trazar rayos**, que recorre los píxeles y averigua qué triángulo ve cada uno. El *pipeline* de rasterizado tiene cinco etapas: **vértices, ensamblado, rasterizado, fragmentos y salida**, y por ellas pasa, por ejemplo, la punta del pico de la tetera, que sale de (3,525; 2,494; 0,250) y termina en el píxel (247, 82) de una imagen de 320 × 240. El renderizador del curso empieza con `crearImagen` y `ponerPixel`, y cada capítulo le agrega una pieza.

## Pruébate

### Pruébate

- **¿Cuántos bytes ocupa la imagen de 320 × 240 con RGBA de 8 bits, y en qué byte empieza el píxel (247, 82)?**
  Respuesta: 320 · 240 · 4 = 307.200 bytes (300 KiB). El píxel empieza en (82 · 320 + 247) · 4 = 105.948; los bytes 105.948 a 105.951 son R, G, B y A.
- **¿Cuántas veces más píxeles tiene una imagen Full HD que la del curso, y cuántos píxeles por segundo hay que decidir a 60 cuadros por segundo?**
  Respuesta: 2.073.600 / 76.800 = 27 veces. Y 2.073.600 · 60 = 124.416.000, unos 124,4 millones de píxeles por segundo.
- **¿Qué diferencia hay entre una imagen vectorial y una de trama, y qué le pasa a cada una al ampliarla?**
  Respuesta: La vectorial guarda instrucciones (un círculo con centro y radio) y se vuelve a dibujar nítida a cualquier tamaño; la de trama guarda el color de cada píxel y, al ampliarla, se ven los píxeles.
- **¿Por qué se usan triángulos y no cuadriláteros para describir superficies?**
  Respuesta: Tres puntos siempre son coplanares, el triángulo siempre es convexo, es el polígono mínimo (cualquier otro se parte en triángulos) y sus datos se interpolan con una fórmula simple. Con cuatro vértices no hay garantía de que sean coplanares.
- **Rasterizar y trazar rayos usan los mismos dos bucles, ¿qué cambia?**
  Respuesta: El orden. Rasterizar va por cada triángulo y busca los píxeles que cubre; trazar rayos va por cada píxel y busca el triángulo que ve. Por eso, sin aceleración, el trazado prueba 76.800 · 2.256 = 173.260.800 pares rayo-triángulo.
- **Nombra las cinco etapas del *pipeline* y di cuál produce los fragmentos.**
  Respuesta: Vértices, ensamblado, rasterizado, fragmentos y salida. El rasterizado produce los fragmentos: un fragmento por cada píxel cuyo centro cae dentro de un triángulo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los primeros gráficos por computadora eran de líneas y no de áreas rellenas, y qué limitaba cuántas líneas podía dibujar una pantalla vectorial sin parpadear?
   Pista: busca «vector display» y «calligraphic display».
2. ¿Qué hace un formato como PNG para comprimir una imagen sin perder ningún píxel, y por qué el PNG del degradado pesa alrededor de la mitad de la imagen en memoria?
   Pista: busca «PNG filtering DEFLATE».
3. ¿Qué es la doble memoria (*double buffering*) y qué problema visible evita al dibujar un cuadro nuevo?
   Pista: busca «double buffering tearing».
4. ¿Cómo convierte el navegador un SVG o una letra de una tipografía en píxeles, y qué es el antialiasing de texto con subpíxeles?
   Pista: busca «font rasterization subpixel rendering».
5. ¿Qué diferencia hay entre una GPU de escritorio y una GPU móvil que dibuja por mosaicos (*tile-based rendering*)?
   Pista: busca «tile-based deferred rendering».

## Para saber más

### Para saber más

- [Sketchpad: A Man-Machine Graphical Communication System](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-574.pdf) · la tesis de Ivan Sutherland de 1963, reeditada por la Universidad de Cambridge, en inglés
- [Computer Graphics, Music and Art](https://www.computerhistory.org/revolution/computer-graphics-music-and-art/15/206) · una parte de la historia de los gráficos por computadora, del Museo de Historia de la Computación, en inglés
- [Scratchapixel](https://www.scratchapixel.com/) · lecciones de gráficos desde cero, con el rasterizado y el trazado de rayos explicados en C++, en inglés
- [Physically Based Rendering: From Theory to Implementation](https://www.pbr-book.org/) · el libro de Pharr, Jakob y Humphreys sobre renderizado, completo y gratis en línea, en inglés
- [Graphics pipeline](https://en.wikipedia.org/wiki/Graphics_pipeline) · una visión general de las etapas del pipeline, en inglés
- [ImageData](https://developer.mozilla.org/en-US/docs/Web/API/ImageData) · la documentación de Mozilla del arreglo de píxeles que usa el lienzo del navegador
