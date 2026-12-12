# Computación gráfica

> Cómo una computadora convierte triángulos en imágenes: transformaciones, cámaras, rasterizado, color, sombreado, texturas, shaders en WebGL y WebGPU, trazado de rayos, curvas y animación, con un renderizador que se escribe desde cero en la página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/computacion-grafica/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · De la escena a la pantalla

Qué es una imagen digital, por qué etapas pasa un triángulo y cómo se mueven y proyectan los objetos.

### 01. Píxeles, imágenes y el *pipeline* gráfico

Qué es una imagen en memoria, las dos grandes formas de dibujar una escena y el renderizador que crece en el curso.

- Historia: Sketchpad de Sutherland (1963), la tetera de Utah, las películas por computadora y las GPU
- La imagen como arreglo de píxeles: el *framebuffer*
- Gráficos vectoriales y de trama
- Escenas, mallas de triángulos y por qué triángulos
- Rasterizar o trazar rayos: dos maneras de responder qué se ve en cada píxel
- Las etapas del *pipeline*: vértices, ensamblado, rasterizado, fragmentos y salida
- El renderizador del curso: un lienzo de JavaScript donde escribimos cada píxel

**Laboratorios**

- Escribe píxeles en un lienzo con código: un degradado, un círculo y un patrón de ajedrez, con el resultado en vivo
- El *pipeline* animado: sigue un triángulo de etapa en etapa hasta que se convierte en píxeles

**La idea clave:** Una imagen es un arreglo de números, y renderizar es decidir el color de cada uno.

### 02. Transformaciones y coordenadas homogéneas

Trasladar, rotar y escalar con matrices, y el truco que convierte todo en multiplicaciones.

- Transformaciones lineales en 2D y 3D: escala, rotación y cizalla
- La traslación no es lineal: coordenadas homogéneas y matrices de 4×4
- Componer transformaciones: el orden importa
- Puntos, vectores y normales: por qué las normales se transforman con la inversa transpuesta
- Jerarquías y grafos de escena: el brazo que mueve la mano
- Rotaciones en 3D: ángulos de Euler, bloqueo del cardán y cuaterniones

**Laboratorios**

- Compón traslación, rotación y escala en distinto orden y mira el resultado y la matriz producto
- Un brazo robótico de tres articulaciones: mueve cada una y mira cómo se propaga por la jerarquía
- Ángulos de Euler frente a cuaterniones: provoca el bloqueo del cardán y mira cómo lo evita el cuaternión

**La idea clave:** Con coordenadas homogéneas toda transformación es una matriz, y una cadena de transformaciones es su producto.

### 03. Cámaras, espacios de coordenadas y proyecciones

El viaje de un vértice por los espacios de modelo, mundo, vista, recorte y pantalla.

- Los espacios de coordenadas: modelo, mundo, vista, recorte, normalizado y pantalla
- La cámara: posición, hacia dónde mira y la matriz *lookAt*
- Proyección ortográfica
- Proyección en perspectiva y el volumen de visión (*frustum*)
- La división de perspectiva y la profundidad no lineal
- De coordenadas normalizadas a píxeles: el *viewport*
- La tetera en alambre: el primer dibujo 3D del renderizador

**Laboratorios**

- Mueve la cámara alrededor de la tetera y mira las matrices de vista y proyección cambiar en vivo
- Cambia el campo de visión y los planos cercano y lejano, y mira el volumen de visión desde afuera

**La idea clave:** Un vértice pasa por una cadena de matrices, modelo, vista y proyección, y una división por w.

## Parte 2 · Rasterizar e iluminar

Llenar triángulos, decidir cuál tapa a cuál y calcular su color con luz y texturas, todo en el renderizador propio.

### 04. Rasterizado, visibilidad y antialiasing

Convertir triángulos en píxeles, interpolar dentro de ellos y resolver qué está delante.

- Líneas: el algoritmo de Bresenham
- Triángulos con funciones de arista y la regla de arriba a la izquierda
- Coordenadas baricéntricas e interpolación de atributos
- Interpolación con corrección de perspectiva
- Recorte de triángulos contra el volumen de visión: Sutherland-Hodgman
- Visibilidad: el algoritmo del pintor, el *z-buffer* y la eliminación de caras traseras
- *Aliasing* y antialiasing: supermuestreo y MSAA

**Laboratorios**

- Un triángulo sobre una cuadrícula de píxeles grandes: arrastra sus vértices y mira qué píxeles se encienden y sus coordenadas baricéntricas
- Apaga y prende el *z-buffer* y la corrección de perspectiva y mira los errores que aparecen
- Bordes dentados: compara sin antialiasing, con supermuestreo de 4× y con MSAA, con lupa

**La idea clave:** Las coordenadas baricéntricas permiten interpolar cualquier dato del vértice dentro del triángulo.

### 05. Color y luz: del espectro al píxel

Qué es el color, cómo se mide la luz y por qué un píxel no guarda la luz tal cual.

- La luz como espectro y el ojo con tres tipos de conos; la percepción a fondo está en Interacción humano-computador
- Espacios de color: RGB, CIE XYZ, HSV y los de percepción uniforme
- Gamma y sRGB: por qué hay que calcular en lineal
- Radiometría mínima: flujo, irradiancia y radiancia
- Alto rango dinámico y mapeo de tonos
- Mezclar colores: transparencia, canal alfa y composición de Porter-Duff

**Laboratorios**

- Mezcla dos colores en sRGB y en lineal y compara el degradado
- Una escena con luz muy intensa: cambia la exposición y el operador de mapeo de tonos y mira qué se recupera

**La idea clave:** La luz se suma en espacio lineal y solo al final se codifica para la pantalla.

### 06. Sombreado e iluminación local

Lambert, Phong y Blinn-Phong: cómo se calcula el color de una superficie según la luz y el punto de vista.

- Luces puntuales, direccionales y focales
- Reflexión difusa: la ley del coseno de Lambert
- Reflexión especular: Phong (1975) y Blinn-Phong
- Luz ambiente y sus límites
- Sombreado plano, de Gouraud y de Phong: dónde se calcula la luz
- Sombras con mapas de sombra

**Laboratorios**

- Mueve la luz alrededor de la tetera y cambia el brillo especular: difuso, especular y ambiente por separado y sumados
- Plano, Gouraud y Phong sobre una esfera de pocos triángulos: compara los reflejos
- Un mapa de sombras visto desde la luz, y el acné de sombra al cambiar el sesgo

**La idea clave:** El color de una superficie es la suma de lo que refleja de cada luz según el ángulo con la normal.

### 07. Texturas y muestreo

Pegar imágenes sobre superficies sin que se vean pixeladas ni ruidosas.

- Coordenadas de textura (UV) y cómo se despliegan sobre una malla
- Muestreo: vecino más cercano y bilineal
- Minificación, *aliasing* y *mipmaps*
- Filtrado trilineal y anisotrópico
- Texturas que no son color: normales, rugosidad y desplazamiento
- Mapas de entorno y reflejos baratos

**Laboratorios**

- Un piso de ajedrez que se aleja: cambia el filtrado y mira aparecer y desaparecer el muaré
- Activa el mapa de normales en una pared plana y mueve la luz: el relieve aparece sin agregar triángulos

**La idea clave:** Muestrear bien es filtrar antes: los *mipmaps* guardan la textura ya promediada para cada distancia.

## Parte 3 · La GPU

El mismo pipeline, ahora en hardware: programas pequeños que corren millones de veces en paralelo.

### 08. *Shaders* en WebGL

Del renderizador en JavaScript a la GPU: buffers, programas de vértice y de fragmento en GLSL.

- Del *pipeline* fijo al programable: por qué existen los *shaders*
- WebGL 2: contexto, *buffers*, atributos y *uniforms*
- El *shader* de vértices: las matrices del capítulo 3 en GLSL
- El *shader* de fragmentos: Blinn-Phong y texturas en la GPU
- Estado, llamadas de dibujo y por qué agruparlas
- Depurar en la GPU: pintar valores como colores

**Laboratorios**

- Un editor de *shaders* de fragmentos con el resultado en vivo: ondas, ruido y patrones a partir de las coordenadas del píxel
- La tetera del curso en WebGL: edita el *shader* de vértices y el de fragmentos y compara con el renderizador propio

**Prácticas**

- Abre la herramienta de desarrollo de tu navegador y captura un cuadro de una página WebGL pública con la extensión gratuita Spector.js. Qué observar: la lista de llamadas de dibujo, los *shaders* de cada una y el estado de la GPU en cada paso.

**La idea clave:** Un *shader* es una función pura que la GPU ejecuta en paralelo para cada vértice o cada fragmento.

### 09. WebGPU y el *pipeline* moderno

La API gráfica nueva de la web: *pipelines*, grupos de enlace, WGSL y pasadas de render.

- Por qué una API nueva: de OpenGL a Vulkan, Metal y Direct3D 12
- Dispositivo, cola, *pipelines* y grupos de enlace
- WGSL: el lenguaje de *shaders* de WebGPU
- Pasadas de render, *render targets* y posprocesamiento
- Sombreado diferido: separar la geometría de la luz
- *Shaders* de cómputo para gráficos (partículas y desenfoque); la GPU de propósito general está en Computación paralela y GPU

**Laboratorios**

- La escena del curso en WebGPU con un efecto de posprocesamiento que activas y combinas: desenfoque, *bloom* y corrección de color
- Sombreado diferido: mira cada búfer intermedio (posición, normal, color) y agrega luces hasta que el rendimiento cae

**Prácticas**

- Revisa en `chrome://gpu` o en la página de WebGPU de tu navegador si tu equipo soporta WebGPU y qué adaptador usa. Qué observar: el nombre de la GPU, los límites del dispositivo y si la aceleración por hardware está activa.

**La idea clave:** Describir todo el estado por adelantado en un *pipeline* deja que la GPU trabaje sin preguntar.

## Parte 4 · Luz realista

Seguir la luz como en la física: rayos que rebotan, la ecuación de renderizado y materiales basados en física.

### 10. Trazado de rayos

Lanzar un rayo por cada píxel y seguirlo: intersecciones, sombras, reflejos y refracción.

- Un rayo por píxel desde la cámara
- Intersecciones: rayo con esfera, plano y triángulo (Möller-Trumbore)
- Sombras con rayos de sombra
- Trazado recursivo de Whitted (1980): reflexión y refracción con la ley de Snell
- Fresnel: por qué el agua refleja más al mirarla de lado
- Acelerar: cajas envolventes y jerarquías BVH

**Laboratorios**

- Un trazador de rayos en la página: cambia la profundidad de recursión y mira aparecer los reflejos dentro de los reflejos
- Una esfera de vidrio: mueve el índice de refracción y mira cómo se deforma lo que está detrás
- Construye la BVH de una escena y cuenta cuántas pruebas de intersección ahorra

**La idea clave:** Trazar rayos es preguntar, para cada píxel, qué objeto ve y de dónde le llega la luz.

### 11. Iluminación global y materiales físicos

La ecuación de renderizado de Kajiya, el trazado de caminos con Monte Carlo y los materiales PBR.

- La ecuación de renderizado (Kajiya, 1986)
- La BRDF y sus propiedades: reciprocidad y conservación de energía
- Integrar con Monte Carlo: trazado de caminos
- Ruido, muestreo por importancia y ruleta rusa
- Materiales basados en física: microfacetas y el modelo de Cook-Torrance
- Trazado de rayos en tiempo real y eliminación de ruido, como ejemplos del mercado

**Laboratorios**

- Una caja de Cornell con trazado de caminos que se refina en vivo: mira el color sangrar de las paredes rojas y verdes
- Mueve la rugosidad y el metalizado de un material PBR y compara con Blinn-Phong
- Muestreo uniforme frente a muestreo por importancia con el mismo número de muestras

**La idea clave:** La luz que ve un punto es la integral de la que le llega de todas direcciones, y Monte Carlo la estima con muestras.

## Parte 5 · Forma y movimiento

Describir formas suaves con pocos puntos y darles vida en el tiempo.

### 12. Curvas, superficies y mallas

Bézier, B-splines y NURBS: formas suaves controladas por unos pocos puntos.

- Curvas paramétricas y continuidad
- Curvas de Bézier y el algoritmo de De Casteljau
- B-splines y NURBS
- Superficies de Bézier y de producto tensorial
- Mallas: estructuras de datos, normales y la media arista
- Subdivisión de Catmull-Clark
- Funciones de distancia con signo y *ray marching*

**Laboratorios**

- Arrastra los puntos de control de una curva de Bézier y mira la construcción de De Casteljau paso a paso
- Subdivide un cubo con Catmull-Clark nivel por nivel hasta que parece una esfera
- Combina esferas y cajas con funciones de distancia y míralas con *ray marching*

**La idea clave:** Pocos puntos de control y una regla de interpolación describen una forma suave completa.

### 13. Animación y física básica

Cuadros clave, esqueletos e integración numérica para que las cosas se muevan de forma creíble.

- Cuadros clave e interpolación; curvas de suavizado
- Interpolar rotaciones: *slerp* con cuaterniones
- Esqueletos y *skinning*
- Integración numérica: Euler explícito, Euler semiimplícito y Verlet
- Partículas, resortes y telas
- Colisiones: detección y respuesta
- El renderizador completo: la escena del curso animada

**Laboratorios**

- Una pelota que rebota con Euler explícito, semiimplícito y Verlet: cambia el paso de tiempo y mira cuál explota
- Una tela de resortes que cae sobre una esfera: mueve la rigidez y el amortiguamiento
- Un personaje de palitos con *skinning*: mueve los huesos y mira deformarse la malla

**La idea clave:** Animar es integrar en el tiempo, y el integrador decide si la simulación es estable.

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

---

# Color y luz: del espectro al píxel

*Mezcla rojo puro y verde puro a partes iguales y un programa ingenuo te da (128, 128, 0), un verde oliva oscuro; la luz de verdad, mezclada a partes iguales, es (188, 188, 0), un amarillo claro. La diferencia no es un error de redondeo: un píxel de 8 bits no guarda la luz tal cual, la guarda *codificada*, y sumar números codificados no es sumar luz. Este capítulo recorre el camino entero del color en el renderizador: qué mide el ojo, en qué espacios se escribe un color, por qué hay que calcular en lineal, cuánta luz cabe en una escena y cómo se aprieta en 256 niveles para la pantalla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html.

El material de Computación está en proceso de curado: puede tener errores.

## La luz como espectro y el ojo con tres tipos de conos; la percepción a fondo está en Interacción humano-computador

Hasta aquí el renderizador del curso trató el color como tres números que alguien puso en un triángulo. Pero el color no existe en la física: existe la **luz**, una mezcla de ondas electromagnéticas de distintas **longitudes de onda** (*wavelength*), que el ojo recibe y el cerebro convierte en una sensación. Lo que una escena emite o refleja es un **espectro** (*spectrum*): cuánta energía hay en cada longitud de onda, más o menos entre 400 nanómetros (violeta) y 700 nanómetros (rojo).

> **Imagínalo así.** Un piano toca un acorde: muchas notas a la vez, cada una con su volumen. El espectro es el acorde completo de una luz, con un volumen para cada «nota» (longitud de onda). El ojo, en cambio, no es un oído con cientos de cuerdas: es un instrumento con solo tres teclas anchas. Oye el acorde a través de tres filtros y le entrega al cerebro tres números. Dos acordes distintos que aprietan las tres teclas igual suenan, para ese ojo, como la misma nota.

Esas tres teclas son los **conos** (*cones*), las células de la retina que funcionan con luz de día. Hay tres clases, y cada una responde a casi todo el espectro pero con un pico distinto: los **S** (*short*, ondas cortas, pico cerca de 445 nm), los **M** (*medium*, cerca de 540 nm) y los **L** (*long*, cerca de 568 nm). Los **bastones** (*rods*), mucho más numerosos (unos 120 millones frente a unos 6 millones de conos), sirven con poca luz y no distinguen colores. Todo lo que el ojo sabe de una luz es el trío de respuestas (L, M, S): cada cono suma, longitud de onda por longitud de onda, el espectro multiplicado por su curva de sensibilidad.

*Diagrama: **Tres sensores anchos, no un espectrómetro.** A la izquierda, las curvas (esquemáticas, con forma de campana y normalizadas a 1) de los conos S, M y L sobre los colores del espectro de 400 a 700 nm. A la derecha, la consecuencia: una luz A de un solo color amarillo (580 nm) y una luz B que mezcla verde (540 nm) y rojo (610 nm) con las amplitudes justas producen en los tres conos la misma respuesta, (0,96; 0,57; 0,00), y se ven del mismo amarillo.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-diagrama-1))

Esa coincidencia se llama **metamería** (*metamerism*), y es la razón por la que existe una pantalla de tres colores. Un monitor no reproduce el espectro del amarillo: enciende un poco de rojo y un poco de verde, el ojo recibe el mismo trío (L, M, S) y la ilusión funciona. Un color, para el ojo, es un punto en un espacio de **tres dimensiones**, y eso es lo que permite que una imagen se guarde con tres números por píxel. También explica por qué dos objetos que combinan bajo una lámpara dejan de combinar bajo el Sol: sus espectros distintos coincidían en los tres conos solo bajo la primera luz.

Hay dos consecuencias que el renderizador hereda. La primera: el ojo suma la luz que le llega, así que **la luz se combina sumando**: dos linternas encendidas sobre la misma pared dan el doble. Eso es una propiedad física, no del ojo, y la usaremos todo el capítulo. La segunda: los tres números del ojo no son los tres números del monitor, y pasar de unos a otros exige un espacio de color. La percepción a fondo (adaptación, contraste simultáneo, daltonismo, cómo juzga el cerebro un gris) es el tema de [Interacción humano-computador](https://aaramirez.github.io/interaccion-humano-computador/temario.html); aquí solo se necesita lo que mide el sensor.

## Espacios de color: RGB, CIE XYZ, HSV y los de percepción uniforme

Un **espacio de color** (*color space*) es una receta para convertir un color en tres números y viceversa. Hay que distinguir dos cosas que se confunden con facilidad: el **modelo** (cuántos números y qué significan) y el **espacio** propiamente dicho (qué **primarios** (*primaries*: los tres colores puros con que se mezclan los demás) y qué blanco, es decir, qué luz exacta es «rojo 1, verde 0, azul 0»). Cuando un archivo dice «RGB» (*red, green, blue*, rojo, verde y azul) sin más, falta la mitad de la información.

**RGB.** Es el espacio del hardware: tres primarios (rojo, verde y azul) que se mezclan sumando. Su rango de colores posibles (el **gamut**, la «gama») es un triángulo dentro del conjunto de colores visibles, y cada espacio RGB tiene el suyo. El estándar de la web y de casi todas las pantallas de escritorio es **sRGB** (*standard RGB*, RGB estándar, propuesto por HP y Microsoft en 1996 y estandarizado por la Comisión Electrotécnica Internacional, IEC, *International Electrotechnical Commission*, como 61966-2-1), que usa los primarios de la norma de televisión Rec. 709 (*Recommendation* BT.709 de la UIT, la recomendación para televisión de alta definición) y un blanco llamado D65 (una luz de día de 6.504 K). Pantallas más modernas usan gamas más anchas, como Display P3 (la gama del cine digital adaptada a pantallas, en teléfonos, tabletas y portátiles de Apple) o Rec. 2020 (la recomendación BT.2020 de la UIT, para televisión de ultra alta definición). El renderizador del curso trabaja con los primarios de sRGB.

**CIE XYZ.** Es el espacio de referencia, definido por la Comisión Internacional de la Iluminación (CIE, *Commission Internationale de l'Éclairage*) en 1931 a partir de experimentos en que personas igualaban colores con tres luces. No es de primarios reales: sus tres curvas, llamadas X, Y y Z, están elegidas para que todos los colores visibles tengan valores positivos y para que la segunda, $Y$, sea la **luminancia** (*luminance*), la sensación de claridad. Sirve de puente entre espacios: pasar de RGB lineal de sRGB a XYZ es una multiplicación de matrices,

$$
\begin{pmatrix} X \\ Y \\ Z \end{pmatrix} = \begin{pmatrix} 0{,}4124 & 0{,}3576 & 0{,}1805 \\ 0{,}2126 & 0{,}7152 & 0{,}0722 \\ 0{,}0193 & 0{,}1192 & 0{,}9505 \end{pmatrix} \begin{pmatrix} R \\ G \\ B \end{pmatrix},
$$

y la fila del medio es la fórmula de la luminancia que ya se usa en todo el curso: $Y = 0{,}2126\,R + 0{,}7152\,G + 0{,}0722\,B$. El verde pesa más de tres veces que el rojo y diez veces que el azul porque el ojo es mucho más sensible a él. El color naranja de la tetera, en lineal $(0{,}6939;\ 0{,}1845;\ 0{,}0437)$, tiene luminancia $Y = 0{,}2826$. Dividiendo $X$ y $Y$ entre la suma $X+Y+Z$ se obtiene la **cromaticidad** (*chromaticity*) $(x, y)$, el «tono y saturación» sin el brillo, y la herradura que se ve en los libros es el conjunto de todas las cromaticidades visibles.

**HSV** (*hue, saturation, value*: tono, saturación y valor), propuesto por Alvy Ray Smith en 1978, reordena el cubo RGB en un cono pensando en el selector de colores de un programa de dibujo: un ángulo para el tono, y dos números para «cuán pálido» y «cuán claro». Es cómodo para elegir colores y malo para calcular: sus ejes no corresponden a una magnitud física ni a una percepción uniforme (el amarillo y el azul con el mismo valor se ven de claridad muy distinta). Por eso en un renderizador no se hacen cuentas en HSV.

**Espacios de percepción uniforme.** Quien edita imágenes querría que un paso numérico igual fuera un cambio visual igual. **CIELAB** (*CIE 1976 Lab*, de la CIE, 1976) lo intenta con tres ejes, $L^*$ (claridad), $a^*$ y $b^*$ (los ejes verde-rojo y azul-amarillo), y una distancia $\Delta E$ entre colores. **Oklab** (Björn Ottosson, 2020) es una versión más reciente y simple, con mejor comportamiento del tono, y ya está en CSS (*Cascading Style Sheets*, hojas de estilo en cascada, el lenguaje de estilos de la web). Se usan para lo que sí debe parecer parejo: degradados, paletas y comparar colores. Con el mismo par de colores, mezclar a la mitad en tres espacios da tres resultados:

| Rojo (255, 0, 0) y verde (0, 255, 0), a la mitad | Resultado (sRGB, 8 bits) |
|---|---|
| Promediando los bytes de sRGB | (128, 128, 0) |
| Promediando la luz (RGB lineal) | (188, 188, 0) |
| En Oklab | (208, 168, 0) |

Ninguno es «el» correcto en abstracto: depende de qué se quiere conservar. Para sumar luz, el segundo. Para un degradado agradable en una interfaz, quizá el tercero. Lo que no tiene defensa es el primero cuando lo que se mezcla es luz, y es el que sale cuando uno no piensa en el espacio. La siguiente sección explica por qué.

## Gamma y sRGB: por qué hay que calcular en lineal

Un byte guarda 256 niveles. Si el nivel 128 guardara «la mitad de la luz», el byte sería **lineal** (*linear*): el valor es proporcional a la cantidad de luz. Pero el byte de una imagen no es lineal. Los monitores de tubo de rayos catódicos (CRT, *cathode-ray tube*) de los años ochenta convertían voltaje en luz con una curva aproximadamente $\text{luz} \propto \text{voltaje}^{2{,}2}$; para compensarla, las cámaras y los programas guardaban el valor ya elevado a $1/2{,}2$, y así la imagen salía derecha. Esa elevación se llama **gamma** (*gamma*). Cuando desaparecieron los tubos la convención se quedó, porque resultó una coincidencia afortunada: el ojo distingue mucho mejor las diferencias en las sombras que en las luces, y una curva de este tipo reparte los 256 códigos donde más se notan.

**sRGB** formaliza una curva de este tipo, con un tramo recto cerca del negro para no explotar en cero. Para pasar de un código sRGB $c \in [0, 1]$ (el byte dividido entre 255) a luz lineal $x$:

$$
x = \begin{cases} c / 12{,}92 & c \le 0{,}04045 \\ \left(\dfrac{c + 0{,}055}{1{,}055}\right)^{2{,}4} & c > 0{,}04045 \end{cases}
$$

y la inversa, de luz lineal a código, es $c = 12{,}92\,x$ si $x \le 0{,}0031308$ y $c = 1{,}055\,x^{1/2{,}4} - 0{,}055$ en el resto. Son las dos funciones que `mat.js` ya trae, y que el renderizador usará en todo lo que sigue:

```
function srgbALineal(c) { return c <= 0.04045 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4); }
function linealASrgb(c) { c = Math.min(Math.max(c, 0), 1); return c <= 0.0031308 ? c * 12.92 : 1.055 * Math.pow(c, 1 / 2.4) - 0.055; }
```

El exponente real es 2,4 pero, por el tramo recto, la curva completa se parece a un 2,2. La consecuencia, que conviene grabarse con números, es que **un código no es una cantidad de luz**: el código 128 (la mitad del rango) es solo 0,2159 de luz lineal, y la mitad de la luz, 0,5, se guarda como 188. Un gris del 18 %, el que usan los fotógrafos como «gris medio», se guarda como 118. La mitad de los códigos de un byte (0 a 127) sirve para describir apenas el 21,6 % más oscuro de la luz; con un byte lineal serían el 50 %.

*Diagrama: **Un código no es una cantidad de luz.** A la izquierda, la curva de codificación sRGB (azul) frente a la recta que daría un byte lineal (punteada): con 0,18 de luz el código es 118, con 0,5 es 188, y el código 128 corresponde a solo 0,2159. A la derecha, la misma idea en dos barras: la mitad de los 256 códigos (0 a 127) guarda el 21,6 % más oscuro de la luz, y el 78,4 % restante se reparte entre los otros 128.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-diagrama-2))

¿Y por qué importa en un renderizador? Porque **toda la física de la luz es lineal**. Si dos lámparas iguales encienden la misma pared, la luz es el doble; si una superficie refleja la mitad, la luz que sale es la mitad; si se promedian dos colores para suavizar una arista, hay que promediar la luz. Cada una de esas operaciones, aplicada sobre bytes de sRGB, da un resultado equivocado: más oscuro de lo debido, con bordes oscuros en los degradados y halos negros alrededor de objetos claros. La regla del capítulo es una sola, y es la del patrón del final:

1. Todo color que **entra** (un color de material, una textura de color) viene en sRGB: se decodifica con `srgbALineal` *antes* de usarlo.
2. Todo **cálculo** de luz (productos, sumas, mezclas, promedios de antialiasing, filtrado de texturas) se hace en lineal.
3. Lo que **sale** a la pantalla se codifica con `linealASrgb` *al final*, una sola vez.

El renderizador ya lo hace en el capítulo siguiente: el naranja de la tetera, `#D9773B` o (217, 119, 59), se decodifica a $(0{,}6939;\ 0{,}1845;\ 0{,}0437)$ y se ilumina en lineal. Dos precisiones sobre las que se tropieza todo el mundo. Una: no todo lo que se guarda en una imagen es un color; un mapa de normales o de rugosidad ([capítulo 7](https://aaramirez.github.io/computacion-grafica/07-texturas.html)) son datos y se leen *sin* decodificar. Otra: las GPU (*graphics processing units*, unidades de procesamiento gráfico) ayudan, pero no en todo. En WebGL 2 ([capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html)), una textura con formato `SRGB8_ALPHA8` se decodifica sola al leerla, pero el lienzo por omisión **no** convierte a sRGB por su cuenta: el *shader* tiene que codificar al final. En WebGPU ([capítulo 9](https://aaramirez.github.io/computacion-grafica/09-webgpu.html)), los formatos con sufijo `-srgb` (por ejemplo `rgba8unorm-srgb`) hacen las dos cosas: decodifican al leer una textura y codifican al escribir en un destino de ese formato, incluido el lienzo si se configura con él. Así el *shader* trabaja en lineal sin pensarlo.

> **Laboratorio interactivo: Mezcla dos colores en sRGB y en lineal y compara el degradado**
>
> Con el rojo y el verde por omisión y t = 0,50 aparecen (128, 128, 0) y (188, 188, 0). Cambia a negro y blanco: el medio de la mezcla ingenua es 128 y el de la física, 188. Mueve t con el deslizador y mira cuánta luz pierde el sRGB a mitad de camino (57 % con rojo y verde), y prueba tus colores con los selectores.
>
> Mezclar «en sRGB» es lo que hace una suma ponderada de los bytes tal como están guardados; mezclar «en lineal» decodifica cada canal con `srgbALineal`, mezcla y vuelve con `linealASrgb`. El brillo (la luminancia relativa Y = 0,2126 R + 0,7152 G + 0,0722 B, en lineal) es lo que mide cuánta luz llega al ojo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-lab-1

### Práctica (en el navegador): Mezcla colores en el navegador, en sRGB y en lineal

CSS Color 4 trae la función `color-mix()`, que mezcla en el espacio que se le pida; no necesita instalar nada ni abrir cuentas (hace falta un navegador reciente: Chrome, Edge, Firefox o Safari). Abre cualquier pestaña en blanco, las herramientas de desarrollo (tecla F12, o Cmd+Opción+I en macOS) y la pestaña «Consola». Escribe las líneas una por una; solo dibujan un píxel en un lienzo invisible y leen su color.

```
const c = document.createElement('canvas').getContext('2d', { willReadFrequently: true })
const px = (color) => { c.fillStyle = '#000'; c.fillStyle = color; c.clearRect(0, 0, 1, 1); c.fillRect(0, 0, 1, 1); return Array.from(c.getImageData(0, 0, 1, 1).data).slice(0, 3) }
px('color-mix(in srgb, red, lime)')
px('color-mix(in srgb-linear, red, lime)')
px('color-mix(in oklab, red, lime)')
px('color-mix(in srgb, black, white)')
px('color-mix(in srgb-linear, black, white)')
```

1. Anota los tres resultados del rojo con el verde y compáralos con los del laboratorio.
2. Repite con `blue` y `yellow` y con otros pares que se te ocurran.

**Qué observar:** `in srgb` da (128, 128, 0) y (128, 128, 128): es el promedio de los bytes. `in srgb-linear` da (188, 188, 0) y (188, 188, 188): es el promedio de la luz. `in oklab` da (208, 168, 0) para el rojo y el verde. Son las mismas cifras del laboratorio. Los valores exactos de Oklab pueden variar un poco de un navegador a otro.

## Radiometría mínima: flujo, irradiancia y radiancia

Hasta aquí «luz» fue una palabra vaga. Para que un renderizador calcule cuánta llega a un píxel hace falta nombrar con precisión **qué se mide**. La **radiometría** (*radiometry*) es la parte de la física que mide la energía de la radiación electromagnética; su gemela, la **fotometría** (*photometry*), mide lo mismo pesado por la sensibilidad del ojo (lúmenes, lux, candelas). En gráficos se usa la primera y se pesa al final con la luminancia $Y$ de arriba. Bastan tres magnitudes, de la más gruesa a la más fina.

> **Imagínalo así.** Una regadera de jardín. El **flujo** es cuánta agua sale por segundo de la regadera entera, sin decir adónde va. La **irradiancia** es cuánta agua cae por segundo sobre cada metro cuadrado de césped: depende de la distancia a la regadera y de qué tan inclinado esté el terreno. La **radiancia** es lo más fino: cuánta agua, por segundo, por metro cuadrado de césped y por cada «rayito» de dirección, viaja hacia el sitio desde donde mira una persona. Es lo único que una cámara, o un ojo, puede medir.

El **flujo radiante** (*radiant flux*) $\Phi$ es la energía por segundo que atraviesa una superficie imaginaria: se mide en **vatios** (W). Es la cantidad «total» de una fuente.

La **irradiancia** (*irradiance*) $E$ es el flujo que llega a una superficie *por unidad de área*: vatios por metro cuadrado (W/m²). Dos cosas la controlan, y las dos ya aparecieron como números en el curso. La primera es la distancia: una fuente puntual de intensidad $I$ reparte su flujo sobre una esfera cuya superficie crece como $d^2$, así que a distancia doble llega la cuarta parte (**ley del inverso del cuadrado**, *inverse-square law*). La segunda es la inclinación: un haz que cae con un ángulo $\theta$ respecto de la normal se reparte sobre una superficie $1/\cos\theta$ veces mayor, así que cada parte recibe $\cos\theta$ veces menos (el capítulo [6](https://aaramirez.github.io/computacion-grafica/06-sombreado.html) lo usa con el nombre de ley de Lambert):

$$
E = \frac{I}{d^2}\cos\theta
$$

La **radiancia** (*radiance*) $L$ añade la dirección: es el flujo por unidad de área *proyectada* y por unidad de **ángulo sólido** (*solid angle*, el equivalente tridimensional del ángulo, que se mide en estereorradianes, sr; la esfera completa tiene $4\pi$ sr):

$$
L = \frac{\mathrm{d}^2\Phi}{\mathrm{d}A\,\cos\theta\ \mathrm{d}\omega}\qquad [\mathrm{W/(m^2\cdot sr)}]
$$

*Diagrama: **Tres medidas de la luz.** A la izquierda, el flujo $\Phi$: toda la energía por segundo que sale de la fuente, en vatios. En el centro, la irradiancia $E$: ese flujo repartido sobre una superficie, que cae con el coseno del ángulo $\theta$ de incidencia y con el cuadrado de la distancia. A la derecha, la radiancia $L$: lo que viaja por un área $\mathrm{d}A$ dentro de un cono diminuto $\mathrm{d}\omega$ en una dirección, la magnitud que mide un píxel.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-diagrama-3))

Por qué importa la radiancia por encima de las otras: **es lo que mide un píxel**. Una cámara (o el ojo) mira en una dirección y responde a la radiancia que llega por ese rayo. Y tiene una propiedad que da todo el sentido al trazado de rayos del [capítulo 10](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html): *en el vacío, la radiancia no cambia a lo largo de un rayo*. Un objeto visto de cerca o de lejos tiene el mismo brillo por unidad de superficie aparente; lo que cambia con la distancia es cuántos píxeles ocupa. Por eso para calcular el color de un píxel basta preguntar qué radiancia viene por su rayo, y todo lo que hace un renderizador, de principio a fin, es estimar esa pregunta. La relación completa entre la luz que llega a un punto y la que sale es la ecuación de renderizado ([capítulo 11](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html)), que integra radiancia sobre todas las direcciones.

El renderizador del curso trabaja con **radiancias relativas** en lineal: una superficie blanca difusa iluminada de frente vale 1 y el resto son múltiplos. No se usan vatios reales porque no cambia ningún resultado; sí importa que los valores *puedan pasar de 1*, como se ve a continuación.

## Alto rango dinámico y mapeo de tonos

Una escena real tiene un rango de luz enorme. Dentro de una habitación, la pared iluminada puede valer 0,5, la sombra bajo una mesa 0,02 y el cielo visto por la ventana 16, es decir, una razón de 800 a 1 entre la ventana y la sombra, y los exteriores a pleno sol llegan a razones mucho mayores. Un byte de sRGB solo puede guardar números entre 0 y 1, y el monitor solo puede emitir una luz máxima. Este desajuste se resuelve en dos tiempos.

**Alto rango dinámico** (*high dynamic range*, HDR). Dentro del renderizador, la radiancia se guarda y se calcula en números de punto flotante *sin tope*: 16 es 16. Una imagen intermedia así se llama imagen HDR, y se guarda en formatos como OpenEXR (*extended range*, rango extendido; de Industrial Light & Magic, abierto en 2003) con 16 o 32 bits por canal. Todo el cálculo de luz del capítulo siguiente ocurre en este mundo. Un valor como el centro del brillo de la tetera, $(1{,}2092;\ 0{,}6885;\ 0{,}5447)$, pasa de 1 sin problema.

**Mapeo de tonos** (*tone mapping*). Al final hay que apretar el rango en $[0, 1]$ para el byte. La **exposición** (*exposure*) decide qué parte de la escena queda en el centro del rango: se mide en **paradas** (*stops*) y cada parada multiplica la luz por 2, igual que la abertura de una cámara: $+1$ parada es $\times 2$, $-2$ paradas es $\times 0{,}25$. El **operador de mapeo de tonos** (*tone mapping operator*) es la curva que comprime lo que queda por encima. Tres que conviene conocer:

- **Recorte** (*clamp*): $\min(x, 1)$. Lo que pasa de 1 se pierde: todo lo que es más brillante que la pared del ejemplo se vuelve blanco puro y se pierde su detalle.
- **Reinhard** (Erik Reinhard y otros, 2002): $x / (1 + x)$. Nunca llega a 1: lleva el infinito a 1 y comprime suavemente los valores altos, a costa de dejar la imagen algo apagada.
- **ACES** (*Academy Color Encoding System*, de la Academia de Artes y Ciencias Cinematográficas de Hollywood), en el ajuste de curva de Krzysztof Narkowicz (2016): $\dfrac{x(2{,}51x + 0{,}03)}{x(2{,}43x + 0{,}59) + 0{,}14}$. Una curva en «S»: más contraste, sombras algo más profundas y los altos comprimidos con suavidad, que es el aspecto del cine.

```
function reinhard(x) { return x / (1 + x); }
function aces(x) { return Math.min(1, Math.max(0, (x * (2.51 * x + 0.03)) / (x * (2.43 * x + 0.59) + 0.14))); }
function exponer(x, paradas) { return x * Math.pow(2, paradas); }
// de radiancia lineal a byte: exposición, operador, codificación sRGB
function aByte(x, paradas, operador) { return Math.round(linealASrgb(operador(exponer(x, paradas))) * 255); }
```

Sobre las cifras de la escena, con exposición 0 y ya codificado en sRGB:

| Radiancia | Recorte | Reinhard | ACES |
|---|---|---|---|
| 0,18 (gris medio) | 118 | 109 | 141 |
| 0,5 (la pared) | 188 | 156 | 206 |
| 1 | 255 | 188 | 232 |
| 4 | 255 | 231 | 252 |
| 16 (la ventana) | 255 | 248 | 255 |

*Diagrama: **Cuatro operadores, una escena.** Los tres operadores sobre la radiancia lineal de 0,01 a 16 (escala logarítmica), ya con la codificación sRGB: el recorte (naranja) se corta en 255 al llegar a 1; Reinhard (azul) sube lento y no llega ni con 16 (248); ACES (rosa) tiene más contraste y llega a 255. La tabla de la derecha da los valores de las seis radiancias de referencia.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-diagrama-4))

Ninguno es «el» correcto. El recorte es honesto pero feroz; Reinhard conserva detalle y pierde contraste; ACES se ve cinematográfico a costa de desplazar los colores. Hay más opciones (Blender ofrece los operadores Filmic y AgX; Unreal Engine usa por omisión una curva filmica de la familia de ACES), y los estudios eligen el que mejor cuadra con su imagen. Lo importante es que la elección ocurre *al final* y no cambia la luz que se calculó.

> **Laboratorio interactivo: Una escena con luz muy intensa: cambia la exposición y el operador de mapeo de tonos y mira qué se recupera**
>
> Con el recorte y exposición 0, la ventana (16) sale blanca pura (255), la pared (0,5) en 188 y la sombra (0,02) en 39. Baja la exposición cuatro paradas con el recorte: el cielo de la ventana aparece, pero la pared se oscurece. Después cambia a Reinhard y a ACES y mira cuántos niveles distintos tiene el cielo y qué pasa con los objetos de la alcoba. Apaga la codificación sRGB para ver por qué existe.
>
> Las radiancias son lineales: el cielo de la ventana va de 16 (arriba) a 4 (abajo), con los travesaños iluminados como la pared, la pared vale 0,5, el gris de referencia 0,18 y la alcoba en sombra 0,02, con dos objetos de 0,06 y 0,10. Una parada de exposición multiplica la luz por 2; −2 paradas la multiplican por 0,25.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-lab-2

### Práctica (en la terminal): Calcula la tabla de gamma y de mapeo de tonos con Node

Vas a guardar un programa de JavaScript de unas veinte líneas en un archivo `gamma.js` y a ejecutarlo con Node.js (se descarga gratis de nodejs.org; con `node --version` compruebas que está). Solo hace cuentas y escribe en la pantalla: no toca archivos ni red.

```
const aLineal = (c) => (c <= 0.04045 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4);
const aSrgb = (c) => (c <= 0.0031308 ? 12.92 * c : 1.055 * c ** (1 / 2.4) - 0.055);
const byte = (c) => Math.round(Math.min(Math.max(c, 0), 1) * 255);

console.log("codigo sRGB -> luz lineal");
for (const b of [0, 32, 64, 128, 188, 255]) console.log(b, aLineal(b / 255).toFixed(4));

console.log("mezcla 50 % de rojo (255, 0, 0) y verde (0, 255, 0)");
console.log("en sRGB :", byte(0.5), byte(0.5), 0);
console.log("en lineal:", byte(aSrgb(0.5)), byte(aSrgb(0.5)), 0);

const aces = (x) => Math.min(1, Math.max(0, (x * (2.51 * x + 0.03)) / (x * (2.43 * x + 0.59) + 0.14)));
console.log("radiancia  recorte  Reinhard  ACES");
for (const x of [0.18, 0.5, 1, 2, 4, 16]) {
  console.log(String(x).padEnd(10), String(byte(aSrgb(Math.min(x, 1)))).padEnd(8), String(byte(aSrgb(x / (1 + x)))).padEnd(9), byte(aSrgb(aces(x))));
}
```

```
node --version
node gamma.js
```

1. Compara la primera tabla con la curva de la figura: el código 128 da 0,2159 y el 188 da 0,5029.
2. Cambia en el programa 0.5 por 0.25 en la mezcla de colores y razona qué debería pasar con el resultado «en lineal».
3. Agrega la radiancia 0.02 a la lista de la última tabla y compara el valor de ACES con el de Reinhard.

**Qué observar:** el programa reproduce los números de este capítulo: 188 para la mitad de la luz, (128, 128, 0) frente a (188, 188, 0), y las seis filas de la tabla de mapeo de tonos. Con 0.02 (la sombra del laboratorio) salen 39 con recorte, 38 con Reinhard y 26 con ACES: ACES oscurece las sombras. Las cifras son de la aritmética de punto flotante de JavaScript y salen iguales en cualquier sistema operativo.

Falta atar el recorrido completo. En el renderizador, cada píxel recorre estas estaciones, y el orden importa: el color sale de la entrada en sRGB, se decodifica, se ilumina y se mezcla en lineal, se expone, se comprime con el operador y recién entonces se codifica para el byte.

*Diagrama: **El camino del color, con el ejemplo del centro del brillo de la tetera.** ① El color del material es (217; 119; 59) en sRGB de 8 bits. ② `srgbALineal` lo convierte a (0,6939; 0,1845; 0,0437). ③ La iluminación y las mezclas se calculan en lineal: Blinn-Phong da (1,2092; 0,6885; 0,5447), que pasa de 1. ④ La exposición multiplica por $2^e$ (con $e = 0$ no cambia nada). ⑤ El operador de tonos, aquí un recorte, deja (1,0; 0,6885; 0,5447). ⑥ `linealASrgb` codifica y da los bytes (255; 216; 195).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-diagrama-5))

Fíjate en que el recorte del paso ⑤ es lo que hace el renderizador del curso en el capítulo siguiente: no hay operador más sofisticado porque la escena no tiene tanto rango, y los laboratorios de ese capítulo lo muestran con el recorte. Las escenas con luz intensa de los capítulos de trazado de rayos sí lo necesitan, y los motores de juegos lo aplican siempre, como último paso del cuadro.

> **En la práctica.** **Dónde vive esto hoy.** En un motor de juegos o de cine el flujo de la figura es el estándar: texturas de color en sRGB que se decodifican al leerlas, iluminación en lineal en búferes de punto flotante, exposición automática, un operador de tonos y la codificación final para la pantalla; las pantallas HDR (con estándares como HDR10 (el estándar abierto de HDR para video de 10 bits), que codifica con la curva PQ, *perceptual quantizer*, «cuantización perceptual») añaden luz de mucho más de 1 «blanco de papel». El formato glTF (*GL Transmission Format*, formato de transmisión de GL, el estándar abierto del grupo Khronos para modelos 3D) define así sus materiales: las texturas de color base y de emisión en sRGB, las demás en lineal. En el diseño gráfico, Photoshop mezcla por omisión los bytes tal cual (con una opción en los ajustes de color para mezclar con gamma 1,00), y es una de las razones por las que los degradados de un programa y los de un renderizador no coinciden. En la web, CSS permite elegir el espacio de la mezcla con `color-mix()` y de los degradados (`in oklab`, `in srgb-linear`).

## Mezclar colores: transparencia, canal alfa y composición de Porter-Duff

Un píxel con transparencia necesita un número más: el **alfa** (*alpha*), $\alpha \in [0, 1]$, la fracción del píxel que está cubierta. Un vidrio ahumado cubre un poco (α pequeño); una hoja de papel, todo (α = 1); el borde de un triángulo suavizado con antialiasing cubre una fracción del píxel, que es el mismo concepto. Las imágenes RGBA (RGB más alfa) del renderizador (`crearImagen` en el capítulo 1) llevan ese cuarto canal.

Thomas Porter y Tom Duff (entonces en Lucasfilm) publicaron en 1984 el vocabulario con el que se compone hasta hoy, *Compositing Digital Images*. Su operador más usado es **sobre** (*over*): poner una fuente $S$ (con su alfa $\alpha_s$) encima de un destino $D$. Con los colores **premultiplicados** (*premultiplied*: cada canal ya multiplicado por su alfa, para que las cuentas sean sumas y productos simples):

$$
C_o = C_s + C_d\,(1 - \alpha_s) \qquad \alpha_o = \alpha_s + \alpha_d\,(1 - \alpha_s)
$$

En palabras: la fuente aporta toda su luz, y el destino aporta la suya solo en la fracción que la fuente no tapa. Con rojo puro y $\alpha_s = 0{,}6$ sobre azul opaco, el resultado en lineal es $(0{,}60;\ 0{,}00;\ 0{,}40)$.

```
// fuente y destino con color premultiplicado, en lineal: {r, g, b, a}
function sobre(s, d) {
  var k = 1 - s.a;
  return { r: s.r + d.r * k, g: s.g + d.g * k, b: s.b + d.b * k, a: s.a + d.a * k };
}
```

*Diagrama: **Sobre (*over*).** Una fuente roja con α = 0,6 sobre un destino azul opaco. Calculado en lineal (0,60; 0,00; 0,40), el resultado codificado es el byte (203, 0, 170). Si se mezclan en cambio los números de sRGB, sale (153, 0, 102), más oscuro. A la derecha, la fórmula con color premultiplicado y los otros operadores de Porter y Duff: *in* (S donde hay D), *out* (S donde no hay D), *atop* y *xor*.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html#05-diagrama-6))

Es el mismo problema de la sección de gamma con otro nombre: **la mezcla por alfa es una suma de luz y se hace en lineal**. Un compositor que mezcla bytes de sRGB oscurece los bordes de todo lo que es semitransparente: sale (153, 0, 102) en vez de (203, 0, 170). Es el origen de los halos oscuros alrededor de un recorte con borde suave, de las sombras demasiado negras y de las partículas de humo que parecen manchas. Dos detalles más sobre el color premultiplicado. El primero: el *over* es asociativo con color recto (*straight*, sin premultiplicar) y con color premultiplicado, así que una pila de capas se puede componer en cualquier agrupación; lo que cambia es que con color premultiplicado la fórmula es lineal, solo sumas y productos, mientras que con color recto hay que dividir entre el alfa resultante, $C_o = (C_s\,\alpha_s + C_d\,\alpha_d\,(1 - \alpha_s)) / \alpha_o$. El segundo: el filtrado de una imagen con alfa (reducirla, desenfocarla) da resultados correctos con color premultiplicado, mientras que con color recto el color de los píxeles transparentes (que no importa) contamina a sus vecinos. Un detalle práctico: los navegadores y las API (*application programming interfaces*) gráficas piden a veces un modo y a veces el otro; la causa más frecuente del borde claro u oscuro en una imagen con transparencia es una confusión entre los dos.

El orden de dibujo importa porque el *over* no es conmutativo: un vidrio rojo delante de uno azul no es lo mismo que al revés. Por eso los objetos transparentes de un renderizador de rasterizado se dibujan *después* de los opacos y de atrás hacia adelante (lo que complica el *z-buffer* del [capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html)), y es una de las ventajas del trazado de rayos, que sigue el rayo en el orden correcto sin pedir nada.

## La idea clave

La luz es un espectro, el ojo la mide con tres conos, y por eso un color se guarda con tres números; pero esos tres números no son luz. Un byte de sRGB está **codificado** con una curva parecida a la potencia 2,2: el 128 es solo el 21,6 % de la luz, y la mitad de la luz es el 188. Como la luz **se suma**, todo lo que es física (iluminar, mezclar, promediar, filtrar, componer con alfa) se hace en espacio **lineal**, con la radiancia como magnitud, que puede pasar de 1 sin límite; al final, un operador de mapeo de tonos aprieta ese rango en $[0, 1]$ y `linealASrgb` lo codifica una sola vez para la pantalla. La luz se suma en espacio lineal y solo al final se codifica para la pantalla.

## Pruébate

### Pruébate

- **¿Qué byte de sRGB guarda la mitad de la luz de un blanco, y cuánta luz guarda el byte 128?**
  Respuesta: La mitad de la luz (0,5 lineal) se guarda como 188. El byte 128 guarda solo 0,2159 de la luz.
- **Mezclas a partes iguales negro (0, 0, 0) y blanco (255, 255, 255). ¿Qué gris da la mezcla de bytes y cuál da la mezcla de luz?**
  Respuesta: La mezcla de bytes da 128; la de luz da 188. El segundo es el gris que verías al promediar físicamente la luz de las dos.
- **La tetera tiene el color lineal (0,6939; 0,1845; 0,0437). ¿Cuál es su luminancia $Y$?**
  Respuesta: $Y = 0{,}2126 \times 0{,}6939 + 0{,}7152 \times 0{,}1845 + 0{,}0722 \times 0{,}0437 = 0{,}2826$.
- **Una lámpara ilumina una pared a 2 m con irradiancia $E$. ¿Cuánta irradiancia llega si se aleja a 4 m, y cuánta si, a 2 m, se inclina la pared 60° respecto de la lámpara?**
  Respuesta: A 4 m, la cuarta parte ($E/4$, por el inverso del cuadrado). Con la pared inclinada 60°, la mitad ($E \cos 60° = E/2$).
- **En la escena del laboratorio, el cielo de la ventana va de 16 a 4. ¿Cuántas paradas hay que bajar la exposición con el recorte para que se vea su degradado, y qué le pasa a la alcoba?**
  Respuesta: Cuatro paradas, porque $16 = 2^4$ y cada parada divide entre 2: el cielo queda entre 1 y 0,25 y el recorte ya no lo corta. A cambio, la pared (0,5) baja a 0,03 y la sombra (0,02) a 0,001: la alcoba casi desaparece, y por eso conviene un operador que comprima.
- **Un píxel rojo con α = 0,4 se compone *sobre* un fondo verde opaco. ¿Cuál es el resultado en lineal, con color premultiplicado?**
  Respuesta: El rojo premultiplicado es (0,4; 0; 0), y el fondo aporta $(0; 1; 0) \times (1 - 0{,}4) = (0; 0{,}6; 0)$. El resultado es (0,4; 0,6; 0), con alfa 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se obtuvieron las funciones de igualación de color de la CIE en 1931 y qué hicieron Wright y Guild?
   Pista: busca «CIE 1931 color matching functions Wright Guild experiments».
2. ¿Qué diferencia hay entre luminancia, brillo percibido y claridad $L^*$, y cómo se pasa de una a otra?
   Pista: busca «luminance vs lightness CIELAB L* cube root».
3. ¿Qué es la curva PQ de HDR10 y por qué no es una gamma?
   Pista: busca «SMPTE ST 2084 perceptual quantizer HDR10».
4. ¿Qué es el espacio de trabajo ACEScg y por qué los estudios de cine renderizan con primarios más anchos que sRGB?
   Pista: busca «ACEScg working space AP1 primaries rendering».
5. Si una imagen con alfa premultiplicado se trata como recta (o al revés), ¿qué se ve en los bordes semitransparentes en cada caso, y cómo lo corrigen las API que piden un modo u otro?
   Pista: busca «premultiplied alpha vs straight alpha dark fringes premultiplyAlpha WebGL».

## Para saber más

### Para saber más

- [Wikipedia, «sRGB»](https://en.wikipedia.org/wiki/SRGB) · la historia del estándar, sus primarios y las fórmulas de la curva, en inglés
- [Björn Ottosson, «A perceptual color space for image processing» (Oklab)](https://bottosson.github.io/posts/oklab/) · la propuesta original de Oklab, con comparaciones, en inglés
- [Krzysztof Narkowicz, «ACES Filmic Tone Mapping Curve»](https://knarkowicz.wordpress.com/2016/01/06/aces-filmic-tone-mapping-curve/) · la curva de ajuste que se usa en este capítulo, con su código, en inglés
- [Reinhard, Stark, Shirley y Ferwerda, «Photographic Tone Reproduction for Digital Images» (2002)](https://www.cs.utah.edu/docs/techreports/2002/pdf/UUCS-02-001.pdf) · el artículo de Reinhard, en inglés
- [Pharr, Jakob y Humphreys, «Physically Based Rendering: Radiometry»](https://www.pbr-book.org/4ed/Radiometry,_Spectra,_and_Color/Radiometry) · la radiometría y la radiancia con todo el rigor, en inglés
- [Porter y Duff, «Compositing Digital Images» (1984)](https://keithp.com/~keithp/porterduff/p253-porter.pdf) · el artículo original del over y los demás operadores, en inglés
- [W3C (World Wide Web Consortium), «CSS Color Module Level 4»](https://www.w3.org/TR/css-color-4/) · los espacios de color, color-mix() y Oklab en la web, en inglés

---

# Sombreado e iluminación local

*Con las matrices del capítulo 3 y el rasterizador del capítulo 4, la tetera ya se dibuja, pero es una silueta plana de un solo color. Lo que le da volumen es una cuenta que cabe en una línea: el producto punto entre la normal de la superficie y la dirección de la luz. Este capítulo la completa con un brillo (Phong, 1975, y su variante Blinn-Phong), una luz ambiente, la decisión de dónde evaluarla (por cara, por vértice o por píxel) y, para terminar, las sombras. Al final, la tetera naranja está iluminada con el material y la luz de la escena del curso, píxel por píxel, y proyecta su sombra sobre el piso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/06-sombreado.html.

El material de Computación está en proceso de curado: puede tener errores.

## Luces puntuales, direccionales y focales

El **sombreado** (*shading*) es el cálculo del color de un punto de una superficie a partir de su material, de las luces y de desde dónde se mira. Se llama **iluminación local** (*local illumination*) cuando el cálculo mira solo ese punto, la luz y el ojo, sin preguntar qué hay entre medio ni qué luz rebota desde otros objetos. Es una aproximación brutalmente simple, y es la que usó la computación gráfica durante décadas y la que sigue en el corazón de casi todo *shader* de tiempo real (un *shader* es un programa pequeño que corre en la GPU, por vértice o por píxel). Lo que falta, las sombras y la luz indirecta, se agrega por separado: las sombras al final de este capítulo, la luz indirecta en el [capítulo 11](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html).

Todo cálculo de iluminación necesita saber de cada luz dos cosas en el punto $p$: **hacia dónde está** (un vector unitario $\mathbf{L}$, que va del punto hacia la luz) y **cuánta luz llega**. Según cómo se obtengan, hay tres tipos de luz.

> **Imagínalo así.** Piensa en tres maneras de iluminar un cuarto. Una **bombilla** colgada del techo es una luz puntual: está en un lugar, ilumina en todas direcciones, y la pared cercana recibe más que la lejana. El **Sol** es una luz direccional: está tan lejos que sus rayos llegan paralelos y casi no importa en qué punto del cuarto estés. Una **linterna** es una luz focal: es una bombilla con un cono, y solo lo que cae dentro del cono recibe luz.

La **luz puntual** (*point light*) tiene una posición $P_\text{luz}$. El vector hacia la luz cambia en cada punto, $\mathbf{L} = \text{normalizar}(P_\text{luz} - p)$, y la intensidad cae con el cuadrado de la distancia, como se vio en el capítulo anterior: $I/d^2$. La **luz direccional** (*directional light*) no tiene posición, solo una dirección: $\mathbf{L}$ es el mismo en toda la escena y no hay atenuación; es el modelo del Sol, y barato porque $\mathbf{L}$ se calcula una sola vez. La **luz focal** (*spot light*) es una puntual con una dirección $\mathbf{D}$ y un ángulo de cono $\theta_\text{cono}$: ilumina el punto si $\mathbf{L}\cdot(-\mathbf{D}) > \cos\theta_\text{cono}$, y para que el borde no sea un corte seco, se suaviza entre dos ángulos, uno interior y otro exterior.

*Diagrama: **Tres formas de emitir luz.** A la izquierda, la luz puntual: sale de una posición en todas las direcciones, el vector hacia la luz cambia en cada punto del piso y la intensidad cae como $1/d^2$ (los arcos punteados marcan $d$ y $2d$). En el centro, la direccional: rayos paralelos y el mismo $\mathbf{L}$ en toda la escena. A la derecha, la focal: una puntual limitada por un cono de ángulo $\theta$.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-1))

La luz de la escena del curso es una **luz puntual blanca en (5; 8; 6) con intensidad 1**. Una simplificación consciente: **no se atenúa con la distancia**. A la tetera la separan unas 11 unidades de la luz, y con $1/d^2$ la intensidad se dividiría entre 125, lo que obligaría a elegir intensidades de cientos para obtener una imagen normal. Los motores de juegos tienen una atenuación con alcance finito, para que cada luz toque pocos objetos y el costo no crezca con el número de luces.

```
var LUZ = { posicion: [5, 8, 6], intensidad: 1 };   // puntual, blanca, sin atenuación
// hacia la luz desde un punto p de la superficie (para una direccional sería -luz.direccion)
function haciaLaLuz(p, luz) { return normalizar(restar(luz.posicion, p)); }
```

## Reflexión difusa: la ley del coseno de Lambert

Una pared de yeso, un papel, la arcilla: superficies **mates**. Lo que tienen en común es que dispersan la luz que reciben en todas direcciones por igual, de modo que se ven igual desde cualquier lugar. A ese comportamiento ideal se le llama **reflexión difusa** (*diffuse reflection*) o lambertiana, por Johann Heinrich Lambert, quien enunció en 1760 la ley que la gobierna.

La **ley del coseno de Lambert** (*Lambert's cosine law*) dice que la luz que recibe una superficie depende del ángulo $\theta$ entre su normal $\mathbf{N}$ y la dirección hacia la luz $\mathbf{L}$: la misma luz que cae de frente se reparte sobre una superficie $1/\cos\theta$ veces más grande cuando cae inclinada, así que cada parte recibe $\cos\theta$ veces menos. Como $\cos\theta = \mathbf{N}\cdot\mathbf{L}$ para vectores unitarios, la contribución difusa es

$$
C_\text{difuso} = k_d \cdot I \cdot \max(0,\ \mathbf{N}\cdot\mathbf{L})
$$

donde $k_d$ es el **color difuso** del material (la fracción de cada canal que refleja, en lineal), $I$ la intensidad de la luz y el $\max(0, \cdot)$ recorta las caras que miran en sentido contrario a la luz, que no reciben nada. El vector hacia el ojo no aparece: lo difuso **no depende de dónde esté la cámara**.

*Diagrama: **La ley del coseno.** A la izquierda, un haz de ancho $w$ que cae de frente ilumina un ancho $w$; el mismo haz, inclinado 60° respecto de la normal, ilumina un ancho $w/\cos 60° = 2w$ y cada parte recibe la mitad. A la derecha, la curva $\cos\theta$ de 0° a 90° con los dos puntos de la esfera del curso: 22,8° (el centro del brillo, $\mathbf{N}\cdot\mathbf{L}$ = 0,9221) y 52,5° (la cima, 0,6092).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-2))

Con números concretos, la esfera de radio 1 y centro (0; 1; 0) apoyada en el piso, con la luz y el ojo de la escena: en la **cima**, $\mathbf{N} = (0; 1; 0)$ y $\mathbf{L} = (0{,}5077;\ 0{,}6092;\ 0{,}6092)$, así que $\mathbf{N}\cdot\mathbf{L} = 0{,}6092$ (un ángulo de 52,5°). El color difuso de la tetera en lineal es $k_d = (0{,}6939;\ 0{,}1845;\ 0{,}0437)$, de modo que la contribución difusa es $(0{,}4227;\ 0{,}1124;\ 0{,}0266)$. En el punto en que la normal apunta justo a medio camino entre la luz y el ojo (centro del brillo), el ángulo es de 22,8° y $\mathbf{N}\cdot\mathbf{L}$ sube a 0,9221.

El factor $\pi$ que aparece en las fórmulas de los libros ($k_d/\pi$) es parte de la BRDF (*bidirectional reflectance distribution function*, función de distribución de reflectancia bidireccional) de un material lambertiano y se discute en el [capítulo 11](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html); aquí se absorbe en $k_d$ (se toma $k_d$ como la fracción reflejada y se multiplica por $I$ sin más).

## Reflexión especular: Phong (1975) y Blinn-Phong

El difuso solo no basta: una tetera de cerámica brilla. En una superficie pulida, parte de la luz rebota como en un espejo, y se ve como una mancha brillante, el **reflejo especular** (*specular highlight*), que se mueve cuando se mueve el ojo. A diferencia de lo difuso, **depende de dónde está el ojo**.

> **Imagínalo así.** Una pelota de goma lanzada contra el piso rebota con el mismo ángulo con que llegó. La luz sobre un espejo hace lo mismo: sale en la dirección reflejada $\mathbf{R}$. Para ver el brillo de una lámpara en un espejo hay que mirar justo hacia esa dirección; si la cabeza se mueve un poco, el brillo se esfuma. En una superficie no del todo pulida, los rebotes se abren un poco en abanico, y el brillo se ve en una zona alrededor de la dirección perfecta, más ancha cuanto más rugosa es la superficie.

**Bui Tuong Phong** propuso un modelo empírico sencillo: lo presentó en su tesis de 1973 en la Universidad de Utah y lo publicó en 1975 en el artículo *Illumination for computer generated pictures*, en *Communications of the ACM* (la revista de la *Association for Computing Machinery*). Se calcula el reflejo $\mathbf{R}$ de la luz respecto de la normal, $\mathbf{R} = 2(\mathbf{N}\cdot\mathbf{L})\mathbf{N} - \mathbf{L}$, y se mide cuánto apunta hacia el ojo $\mathbf{V}$ (el vector unitario del punto hacia el ojo). El brillo es el coseno de ese ángulo elevado a una potencia $n$, el **exponente de brillo** (*shininess*):

$$
C_\text{especular} = k_s \cdot I \cdot \max(0,\ \mathbf{R}\cdot\mathbf{V})^{\,n}
$$

Con $n$ pequeño el reflejo es una mancha grande y suave; con $n$ grande, un punto pequeño y fuerte. $k_s$ es el color del reflejo, que para los materiales no metálicos es casi blanco, el de la luz (el de la tetera: $k_s = 0{,}5$ blanco).

**James Blinn** propuso en 1977 un cambio pequeño y barato: en lugar de reflejar, usar el **vector medio** (*half vector*) $\mathbf{H} = \text{normalizar}(\mathbf{L} + \mathbf{V})$, el que está a mitad de camino entre la luz y el ojo, y medir cuánto se parece a la normal:

$$
C_\text{especular} = k_s \cdot I \cdot \max(0,\ \mathbf{N}\cdot\mathbf{H})^{\,n}
$$

El brillo es máximo cuando la normal coincide con $\mathbf{H}$, es decir, justo cuando el espejo ideal mandaría la luz al ojo. Es más barato (no hace falta calcular $\mathbf{R}$) y se porta mejor cuando la luz rasa la superficie. Se usa en casi todos los motores desde entonces.

*Diagrama: **Cinco vectores en un punto.** De perfil: la normal $\mathbf{N}$; $\mathbf{L}$ hacia la luz; $\mathbf{V}$ hacia el ojo; $\mathbf{R}$, el reflejo de $\mathbf{L}$ respecto de $\mathbf{N}$; y $\mathbf{H}$, el vector medio de $\mathbf{L}$ y $\mathbf{V}$. En este ejemplo $\mathbf{L}$ está a 35° a la izquierda de $\mathbf{N}$ y $\mathbf{V}$ a 25° a la derecha: $\mathbf{R}$ queda a 35° a la derecha, $\mathbf{H}$ a 5° a la izquierda, y el ángulo entre $\mathbf{R}$ y $\mathbf{V}$ (10°) es el doble que el ángulo entre $\mathbf{N}$ y $\mathbf{H}$ (5°).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-3))

Esa relación de **uno a dos** entre los ángulos explica por qué los exponentes no son iguales. El ángulo entre $\mathbf{N}$ y $\mathbf{H}$ es la mitad del ángulo entre $\mathbf{R}$ y $\mathbf{V}$, así que para obtener un reflejo del mismo tamaño, el exponente de Blinn-Phong tiene que ser unas **cuatro veces** el de Phong: $\cos(\beta)^{4n} \approx \cos(2\beta)^n$ cerca del centro (ambos valen $e^{-2n\beta^2}$). El material de la tetera usa Phong con $n = 32$ o, lo que es casi lo mismo, Blinn-Phong con $n = 128$. En la esfera del curso, a unos grados del centro del brillo, hacia arriba, $\mathbf{R}\cdot\mathbf{V} = 0{,}9571$ da $(\mathbf{R}\cdot\mathbf{V})^{32} = 0{,}2457$ y $\mathbf{N}\cdot\mathbf{H} = 0{,}9880$ da $(\mathbf{N}\cdot\mathbf{H})^{128} = 0{,}2139$: casi lo mismo.

*Diagrama: **El brillo en función del ángulo.** Tres curvas del término especular según el ángulo entre $\mathbf{R}$ y $\mathbf{V}$ (en Blinn-Phong, el doble del ángulo entre $\mathbf{N}$ y $\mathbf{H}$): Phong con $n = 32$ y Blinn-Phong con $n = 128$ casi se superponen y bajan a la mitad cerca de 11,9°; Blinn-Phong con $n = 32$ es el doble de ancho (23,8°). A la derecha, los dos valores del punto cercano al brillo de la esfera: 0,2457 y 0,2139.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-4))

Ya con las dos piezas, la **tetera con el material del curso** se calcula con una función: la pieza nueva del renderizador de este capítulo, `sombrearBlinnPhong(p, n, v, luz, material)`. Recibe el punto $p$ y la normal $n$ en el espacio del mundo, el vector $v$ hacia el ojo, la luz y el material (más un sexto argumento opcional, la visibilidad de la luz, que vale 1 si se omite y se usa en las sombras), y devuelve el color en **lineal** (la conversión a sRGB es el último paso, como en el capítulo anterior). Es la ecuación completa de este capítulo, con el término de luz ambiente de la sección que sigue:

```
var TETERA = { kd: [0.6939, 0.1845, 0.0437], ks: 0.5, brillo: 128, ka: 0.1 };   // kd = srgbALineal de #D9773B

function sombrearBlinnPhong(p, n, v, luz, material, visibilidad) {   // visibilidad: 0 a 1, opcional (sombras, más abajo)
  var vis = visibilidad === undefined ? 1 : visibilidad;
  var l = normalizar(restar(luz.posicion, p));            // hacia la luz
  var nl = Math.max(0, punto(n, l));                      // difuso (Lambert)
  var h = normalizar(sumar(l, v));                        // vector medio
  var esp = nl > 0 ? Math.pow(Math.max(0, punto(n, h)), material.brillo) : 0;   // Blinn-Phong
  var c = [0, 0, 0];
  for (var k = 0; k < 3; k++)
    c[k] = material.ka * material.kd[k]                                          // ambiente
         + vis * luz.intensidad * (material.kd[k] * nl + material.ks * esp);     // difuso + especular, si la luz llega
  return c;                                               // lineal; falta linealASrgb
}
```

Para Phong, solo cambian dos líneas: `var r = reflejar(escalar(l, -1), n);` y `Math.pow(Math.max(0, punto(r, v)), material.brillo)`, con `brillo: 32`. Dos cuidados que evitan fallos silenciosos: el especular solo se evalúa si el difuso es positivo (una cara que no mira a la luz no debe tener brillo, aunque $\mathbf{H}$ coincida con la normal), y los vectores $\mathbf{N}$, $\mathbf{L}$, $\mathbf{V}$ y $\mathbf{H}$ deben estar **normalizados**. Con el material de la tetera, en el centro del brillo de la esfera, el color es $0{,}1\,k_d + k_d \cdot 0{,}9221 + 0{,}5 \cdot 1 = (1{,}2092;\ 0{,}6885;\ 0{,}5447)$, que pasa de 1 y, tras el recorte y la codificación, es el byte (255, 216, 195): el brillo es casi blanco, con un tinte del naranja.

### Práctica (en la terminal): Calcula a mano el difuso y el especular de la esfera del curso

Vas a guardar un programa de JavaScript en un archivo `phong.js` y a ejecutarlo con Node.js (se descarga gratis de nodejs.org). Calcula los vectores $\mathbf{N}$, $\mathbf{L}$, $\mathbf{V}$, $\mathbf{R}$ y $\mathbf{H}$ de tres puntos de la esfera de radio 1 con centro (0; 1; 0), con la luz y el ojo de la escena. Solo hace cuentas y escribe en la pantalla.

```
const resta = (a, b) => a.map((v, i) => v - b[i]);
const suma = (a, b) => a.map((v, i) => v + b[i]);
const punto = (a, b) => a.reduce((s, v, i) => s + v * b[i], 0);
const norm = (a) => { const l = Math.hypot(...a); return a.map((v) => v / l); };
const luz = [5, 8, 6], ojo = [0, 4, 9], centro = [0, 1, 0];

function terminos(P) {
  const N = norm(resta(P, centro)), L = norm(resta(luz, P)), V = norm(resta(ojo, P));
  const H = norm(suma(L, V));
  const R = N.map((v, i) => 2 * punto(N, L) * v - L[i]);
  const nl = punto(N, L), rv = punto(R, V), nh = punto(N, H);
  return { nl, angulo: (Math.acos(nl) * 180) / Math.PI, rv, phong: Math.max(rv, 0) ** 32, nh, blinn: Math.max(nh, 0) ** 128 };
}

// El centro del brillo es el punto donde la normal coincide con H: se encuentra por iteración
let P = [0, 2, 0];
for (let i = 0; i < 50; i++) {
  const H = norm(suma(norm(resta(luz, P)), norm(resta(ojo, P))));
  P = suma(centro, H);
}
const puntos = { "cima": [0, 2, 0], "centro del brillo": P, "unos grados arriba": [0.2292, 1.6373, 0.7358] };
for (const [nombre, Q] of Object.entries(puntos)) {
  const t = terminos(Q);
  console.log(nombre.padEnd(20), "N.L", t.nl.toFixed(4), "(" + t.angulo.toFixed(1) + " grados)", " R.V", t.rv.toFixed(4), "Phong", t.phong.toFixed(4), " N.H", t.nh.toFixed(4), "Blinn", t.blinn.toFixed(4));
}
```

```
node --version
node phong.js
```

1. Mira la fila de la cima: el difuso vale 0,6092 y los dos brillos valen 0.
2. En la segunda fila $\mathbf{N}\cdot\mathbf{H}$ y $\mathbf{R}\cdot\mathbf{V}$ valen 1: es el centro del brillo.
3. Cambia el 32 de Phong por 128 y el 128 de Blinn-Phong por 32 y mira qué pasa con la tercera fila.

**Qué observar:** el difuso baja de 0,9221 (22,8°) en el centro del brillo a 0,6092 (52,5°) en la cima, y el especular solo existe cerca del centro. A unos grados del centro, Phong con 32 da 0,2458 y Blinn-Phong con 128, 0,2140 (las cifras del texto, 0,2457 y 0,2139, usan el punto exacto; aquí se redondeó a cuatro decimales). Con los exponentes cambiados, ninguno de los dos se parece al otro: el cuatro de la relación importa.

## Luz ambiente y sus límites

En el modelo de arriba, lo que no mira a la luz es negro puro: el difuso vale 0 y el especular también. En una habitación real no es así: la luz rebota en paredes, techo y piso y llega a todos lados, aunque sea débil. Calcular ese rebote de verdad es el tema del [capítulo 11](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html); el truco más antiguo es agregar una constante, la **luz ambiente** (*ambient light*):

$$
C_\text{ambiente} = k_a \cdot k_d
$$

En la escena del curso, $k_a = 0{,}1$: un décimo del color difuso del material, que en la tetera es $(0{,}0694;\ 0{,}0184;\ 0{,}0044)$ en lineal, el byte (74, 37, 14). Sin él, el lado de la tetera que no mira a la luz sería el negro (0, 0, 0) y se perdería su forma.

El ambiente tiene los límites obvios de una constante. No depende de la forma, así que una cavidad, un rincón o el interior del pico reciben tanta luz como la tapa: por eso el ambiente aplana, y una imagen con mucho ambiente se ve «de plástico». No tiene dirección, así que no da ninguna pista de dónde está el piso o el cielo. Y no es energéticamente consistente: la luz ambiente se inventa, no se calcula. Las técnicas que mejoran esto, en orden de costo, son la **oclusión ambiental** (*ambient occlusion*, oscurecer los rincones, precalculada en las texturas o estimada en pantalla), los **hemisferios de color** (un color de cielo arriba y uno de suelo abajo) y las **sondas de luz** (*light probes*) que guardan la luz de un entorno real o simulado; la solución completa es la iluminación global (*global illumination*).

> **Laboratorio interactivo: Mueve la luz alrededor de la tetera y cambia el brillo especular: difuso, especular y ambiente por separado y sumados**
>
> Con la escena por omisión (luz en (5; 8; 6), Blinn-Phong con n = 128, ks = 0,5), de la luz que refleja la tetera el ambiente es el 15 %, el difuso el 80 % y el especular el 4,9 %, y el brillo cubre 529 píxeles de los 11.698 que ocupa. Elige «Solo el difuso» y mueve la luz; después «Solo el especular» y baja el exponente de 128 a 8: el brillo se ensancha. Cambia a Phong (n = 32) y compara. Haz clic en la imagen para ver N·L, N·H y R·V de un píxel.
>
> Haz clic en la imagen para leer los vectores de un píxel. La luz es puntual y no se atenúa con la distancia, como en la escena del curso; si su posición cae dentro de la imagen, un círculo blanco la marca. Con los valores por omisión: luz en (5; 8; 6), ojo en (0; 4; 9), ka = 0,1, ks = 0,5 y Blinn-Phong con n = 128.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-lab-1

## Sombreado plano, de Gouraud y de Phong: dónde se calcula la luz

La ecuación de arriba es la misma siempre. Lo que cambia entre métodos de sombreado es **cuántas veces** se evalúa y **dónde**. Una malla de triángulos solo tiene la normal en sus vértices; entre ellos, el rasterizador del capítulo 4 interpola atributos con coordenadas baricéntricas. Hay tres decisiones clásicas:

- **Sombreado plano** (*flat shading*): se calcula la luz una vez por triángulo, con la normal de la cara, y todos sus píxeles reciben ese color. Es el más barato y se ve como un diamante tallado: se ven las caras.
- **Sombreado de Gouraud** (*Gouraud shading*, Henri Gouraud, 1971): se calcula la luz en los **tres vértices**, con las normales de vértice, y se **interpola el color** dentro del triángulo. Cuesta tres evaluaciones por triángulo, y es suave, pero el reflejo especular solo existe si algún vértice lo toca.
- **Sombreado de Phong** (*Phong shading*, Phong, 1975): se interpola la **normal** (y la posición) dentro del triángulo y se calcula la luz **en cada píxel**. Es el que da los reflejos correctos y el más caro; es lo que hacen los *shaders* de fragmentos modernos.

Cuidado con el nombre: «Phong» nombra dos cosas distintas, el **modelo de reflexión** (la fórmula del brillo de la sección anterior) y el **método de sombreado** (interpolar la normal y evaluar en el píxel). Se pueden combinar en cualquier orden: Blinn-Phong con sombreado de Gouraud es perfectamente posible, y es lo que hacían las tarjetas de funciones fijas.

*Diagrama: **La misma ecuación, evaluada en tres lugares.** A la izquierda, el perfil del brillo $(\mathbf{N}\cdot\mathbf{H})^{128}$ a lo largo de una superficie curva formada por tres triángulos, con vértices donde la normal está a −27°, −7°, 13° y 33° y el centro del reflejo en 0°. Phong sigue la curva y alcanza 1; Gouraud interpola entre los valores de los vértices (0,38 en $v_1$, 0,04 en $v_2$) y se pierde el pico; el sombreado plano da un solo valor por cara (0,84 en la central). A la derecha, las tres filas muestran en qué etapa se calcula la luz: en el triángulo, en los vértices o en los píxeles.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-5))

El caso del dibujo es la falla clásica de Gouraud: el máximo del reflejo cae entre dos vértices, que solo ven valores bajos, y la interpolación lineal de colores lo borra. Con una malla fina el problema desaparece, porque cada triángulo es tan pequeño que el vértice ya cae cerca del reflejo. Con una malla gruesa, el reflejo aparece y desaparece al mover la luz o al girar el objeto. En código, la diferencia entre Gouraud y Phong es qué se interpola, y se escribe con el `dibujarTriangulo` del [capítulo 4](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html): un vértice de pantalla es `[x, y, z, w, ...atributos]` y el `sombreador(atr)` recibe los atributos ya interpolados, con corrección de perspectiva. Para Gouraud, la luz se calcula en los tres vértices y el **color en lineal** viaja como atributo (`s0`, `s1` y `s2` son los vértices en pantalla; `P[i]` y `N[i]`, la posición y la normal de cada uno en el mundo). `aBytes` pasa de lineal a los bytes de la pantalla, con la `linealASrgb` del [capítulo 5](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html):

```
// de color lineal [r, g, b] a bytes de sRGB (con recorte a [0, 1])
function aBytes(c) { return c.map(function (x) { return Math.round(linealASrgb(x) * 255); }); }

// Gouraud: la luz se evalúa en los tres vértices y el color es el atributo
var S = [s0, s1, s2];
var g = S.map(function (s, i) {
  var color = sombrearBlinnPhong(P[i], N[i], normalizar(restar(OJO, P[i])), LUZ, TETERA);
  return s.slice(0, 4).concat(color);                          // [x, y, z, w, r, g, b]
});
dibujarTriangulo(img, zbuf, g[0], g[1], g[2], aBytes);         // el atributo interpolado ya es el color
```

Para Phong, lo que se interpola es el dato de entrada, la posición y la normal (`atr = [px, py, pz, nx, ny, nz]`), y se evalúa la ecuación completa en el píxel:

```
// Phong: los atributos son la posición y la normal en el mundo; la luz se evalúa en cada píxel
var f = S.map(function (s, i) { return s.slice(0, 4).concat(P[i], N[i]); });   // [x, y, z, w, px, py, pz, nx, ny, nz]
dibujarTriangulo(img, zbuf, f[0], f[1], f[2], function (atr) {
  var p = atr.slice(0, 3), n = normalizar(atr.slice(3, 6));    // la normal interpolada se vuelve a normalizar
  return aBytes(sombrearBlinnPhong(p, n, normalizar(restar(OJO, p)), LUZ, TETERA));
});
```

Observa que hay que **volver a normalizar** la normal interpolada: el promedio de dos vectores unitarios no es unitario. Hay un detalle más: se interpola el **color en lineal** y la conversión a sRGB se hace después, por píxel; interpolar bytes de sRGB repetiría el error del capítulo 5. Los laboratorios de este capítulo traen su propio rasterizador interno, más simple, que reparte los atributos con las mismas baricéntricas; lo que muestran es lo mismo que hacen estos fragmentos. La esfera de pocos triángulos del laboratorio muestra todo esto: con 8 meridianos (64 triángulos) el reflejo ocupa 104 píxeles con Phong y ninguno con Gouraud ni con sombreado plano; con 16 (256 triángulos), Phong 125 píxeles, el plano 262 (la cara que cae sobre el brillo se pinta entera) y Gouraud sigue en 0.

> **Laboratorio interactivo: Plano, Gouraud y Phong sobre una esfera de pocos triángulos: compara los reflejos**
>
> Con 8 meridianos, el reflejo de Phong (104 píxeles) no existe en Gouraud ni en el plano. Sube los meridianos a 16 y a 32: Gouraud sigue casi ciego (0 y 15 píxeles, frente a 125 y 124 de Phong) y el plano pinta una cara entera. Baja el exponente a 16: el reflejo se ensancha y con 16 meridianos Gouraud ya lo muestra, más tenue (522 píxeles frente a 931). Activa las aristas para ver los triángulos.
>
> Es la esfera de radio 1 con centro (0; 1; 0), el material de la tetera y la luz y el ojo de la escena. La cámara se acerca con un lente de 14° para que la esfera llene cada recuadro. Con 8 meridianos y 4 paralelos tiene 64 triángulos (los de cada polo cuentan aunque uno del par sea degenerado y no pinte nada).
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-lab-2

La interpolación de normales explica otro detalle de las mallas: una esfera de 64 triángulos con sombreado de Phong se **ve** redonda aunque su silueta sea un polígono, porque la iluminación usa normales de la esfera ideal, no las de las caras. La silueta, en cambio, no se arregla con sombreado: delata la malla. Por eso la tetera del curso, con 2.256 triángulos y normales analíticas, se ve lisa aunque tenga caras planas.

## Sombras con mapas de sombra

El modelo local no sabe que algo tapa la luz: un punto del piso bajo la tetera recibiría la misma luz que uno al sol. Hace falta una **sombra** (*shadow*): saber si, entre el punto y la luz, hay algo. Las sombras no son un adorno: sin ellas los objetos parecen flotar, y el cerebro las usa para juzgar la posición y la forma.

> **Imagínalo así.** Imagina que la luz es una persona con una linterna que mira la escena y anota, en una cuadrícula, qué tan lejos está lo primero que ve en cada casilla: «por aquí, un objeto a 8 metros; por allá, el piso a 14». Después, otra persona (la cámara) recorre cada punto que ve y le pregunta a la cuadrícula: «desde la linterna, ¿lo primero que ves en esta dirección está a la misma distancia que este punto?». Si está más cerca, algo tapa la luz y el punto está en sombra.

Es el **mapa de sombras** (*shadow mapping*), de Lance Williams (1978). Se hace en dos pasadas con las herramientas que el curso ya tiene:

1. **Pasada de la luz.** Se dibuja la escena con el *z-buffer* (*depth buffer*, búfer de profundidad) del capítulo 4 como si la cámara estuviera en la luz y mirara hacia la escena (una matriz de vista y de proyección para la luz). En lugar del color, se guarda en cada **texel** (*texture element*, un elemento del mapa, como un píxel de una textura) la **distancia** al objeto más cercano: es el mapa de sombras.
2. **Pasada de la cámara.** Para cada punto $p$ que ve la cámara, se lleva al espacio de la luz con la misma matriz, se obtiene el texel donde cae y su distancia $d(p)$ a la luz, y se compara con la guardada en el mapa. Si $d(p) - \text{sesgo} > d_\text{mapa}$, algo tapa al punto: la visibilidad es 0 y se omiten el difuso y el especular (el ambiente sigue). Si no, es 1.

*Diagrama: **El mapa de sombras en dos pasadas.** Vista de perfil: la luz mira la escena y el mapa guarda, en cada texel, la distancia al objeto más cercano. El punto $P_1$, detrás del objeto, está más lejos de la luz que lo guardado y queda en sombra; el punto $P_2$ tiene la misma distancia que lo guardado y recibe luz. A la derecha, los tres pasos: dibujar desde la luz, llevar cada punto visible al espacio de la luz y comparar.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-6))

```
// pasada de la luz: guarda en el mapa la distancia (w) al plano de la luz del objeto más cercano de cada texel
var PVL = mul(perspectiva(rad(55), 1, 1, 40), lookAt(luzPos, [0, 0.8, 0], [0, 1, 0]));
// pasada de la cámara: visibilidad de un punto p
function visibilidad(p, sesgo) {
  var c = aplicar(PVL, [p[0], p[1], p[2], 1]), w = c[3];           // w: distancia de p al plano de la luz
  var sx = (c[0] / w + 1) / 2 * N, sy = (1 - c[1] / w) / 2 * N;    // texel (capítulo 3: de NDC a píxeles)
  if (sx < 0 || sy < 0 || sx >= N || sy >= N) return 1;            // fuera del mapa: sin sombra
  return w - sesgo > prof[Math.floor(sy) * N + Math.floor(sx)] ? 0 : 1;
}
// y la luz directa se multiplica por la visibilidad (sexto argumento opcional de sombrearBlinnPhong):
//   c[k] = ka·kd[k] + visibilidad · intensidad · (kd[k]·nl + ks·esp)
```

La comparación es exacta solo en teoría. En la práctica, el mapa tiene resolución finita: guarda la profundidad del *centro* de cada texel y vale para toda su área. Una superficie inclinada que se compara contra ese valor constante queda, en la mitad de cada texel, ligeramente más lejos de la luz que lo guardado, y se tapa a sí misma. El resultado es el **acné de sombra** (*shadow acne*): franjas y puntos oscuros sobre superficies que sí ven la luz. La corrección es el **sesgo** (*bias*): restar un margen a la distancia antes de comparar, del tamaño del error máximo del texel. El otro lado del problema es que un sesgo demasiado grande «despega» la sombra del objeto y la tetera parece flotar: *peter panning*, por el niño que perdió su sombra.

*Diagrama: **Acné y sesgo.** Sin sesgo (izquierda), la profundidad guardada es constante dentro de cada texel (línea azul) y la superficie inclinada queda, en la mitad de cada uno, más lejos que lo guardado: ahí se ensombrece a sí misma (tramos rojos). Con un sesgo del tamaño justo (centro), la superficie entera queda más cerca que lo guardado y el acné desaparece. Con un sesgo demasiado grande (derecha), la sombra de un objeto sobre el piso empieza lejos de su base.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-diagrama-7))

El tamaño del texel manda: depende de la resolución del mapa, del ángulo de visión de la luz y de la distancia. En el laboratorio, con un mapa de 256 × 256 y la luz de la escena, un texel cubre unas 0,043 unidades a la distancia de la tetera. Con sesgo 0 el acné cubre la tetera y el piso; con 0,10 (unos 2,3 texeles) desaparece, con 7,0 % de los puntos que miran a la luz en sombra y 8,4 % del piso visible; con 1,2 (unos 28 texeles) las sombras se despegan. La regla práctica es el tamaño del texel, no el número: con un mapa de 64 × 64, un texel es cuatro veces más grande (unas 0,17 unidades) y el sesgo de 0,10 son solo 0,6 texeles, así que el acné vuelve; hace falta un sesgo de unos 2 texeles, cerca de 0,35. Otros dos problemas tienen su remedio. Los bordes de la sombra salen en escalera cuando el mapa tiene menos texeles que los píxeles que lo miran; el remedio más usado es el **filtrado por porcentaje más cercano** (*percentage-closer filtering*, PCF, de Reeves, Salesin y Cook, 1987): comparar con varios texeles vecinos y promediar los resultados (0 o 1 de cada uno), lo que da un borde suave. Y una luz direccional como el Sol necesita mapas **en cascada** (*cascaded shadow maps*) para que haya más texeles cerca de la cámara que lejos. La alternativa que no tiene resolución es lanzar un rayo de sombra desde cada punto hacia la luz, que es lo que hace el trazado de rayos del [capítulo 10](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html).

> **Laboratorio interactivo: Un mapa de sombras visto desde la luz, y el acné de sombra al cambiar el sesgo**
>
> La escena parte con sesgo 0: la tetera y el piso se llenan de acné. Sube el sesgo a 0,10 y desaparece; súbelo a 1,2 y la sombra se despega de la base. Cambia la resolución del mapa de 256 a 64 y mira los bordes en escalera: con sesgo 0,10 el acné vuelve y hacen falta unos 2 texeles (cerca de 0,35); activa el PCF para suavizarlos. Elige «Solo el resultado de la prueba» para ver la visibilidad en blanco y negro, y mueve la luz en x y en z: la sombra y el mapa (a la derecha) se mueven juntos.
>
> Primera pasada: la escena se dibuja desde la luz (ojo en la luz, mirando a (0; 0,8; 0), lente de 55°) y en cada píxel se guarda la distancia al plano de la luz, no el color. Segunda pasada: cada punto que ve la cámara se lleva al mapa y está en sombra si su distancia supera, más el sesgo, la guardada. Con la luz en (5; 8; 6) y sesgo 0 aparece el acné de sombra.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/06-sombreado.html#06-lab-3

### Práctica (en el navegador): Mira el mapa de sombras de dos luces en un ejemplo público de three.js

Los dos mapas de sombras que dibuja three.js, una de las bibliotecas de WebGL más usadas, se pueden ver en un ejemplo público que no pide registrarse. Hace falta un navegador con WebGL; abre `https://threejs.org/examples/webgl_shadowmap_viewer.html`, y si no ves la escena, mira `chrome://gpu` (o la página equivalente de tu navegador) para ver si WebGL está activo.

1. Arrastra el ratón para girar la cámara y mira las sombras de los objetos sobre el piso.
2. En la parte inferior izquierda hay dos recuadros pequeños en blanco y negro: son los mapas de sombras de las dos luces (una focal y una direccional). Compáralos con la vista principal.
3. Acerca la cámara a una sombra y busca los bordes dentados, y observa cómo cambian cuando los objetos se mueven.

**Qué observar:** cada recuadro es la escena vista desde una luz, con la distancia al objeto más cercano como brillo, lo mismo que el lienzo de la derecha del laboratorio. La zona en la que el mapa se queda sin información es la zona sin sombra. El ejemplo usa un mapa de 1024 × 1024 texeles y objetos con material Phong; los bordes de las sombras muestran el tamaño del texel. Los detalles del ejemplo pueden cambiar con las versiones de three.js.

> **En la práctica.** **Dónde vive esto hoy.** Casi todo motor de tiempo real calcula las sombras con mapas de sombras, con cascadas para el Sol, PCF y variantes suaves (los de penumbra variable, *percentage-closer soft shadows*), y aplica la ecuación de Blinn-Phong, o su versión basada en física del capítulo 11, **por píxel**, en el *shader* de fragmentos del [capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html). El sombreado de Gouraud sobrevive en dispositivos muy baratos y en las partes de un *shader* que se calculan por vértice por rendimiento. Cuando se suma una imagen de la luz que rebota de verdad (iluminación global), las sombras salen solas: los trazadores de rayos como los de los motores de cine las obtienen lanzando un rayo hacia cada luz, sin mapas, sin sesgo y sin acné.

## La idea clave

El color de una superficie es la suma de lo que refleja de cada luz según el ángulo con la normal: un término **ambiente** constante $k_a k_d$, un término **difuso** $k_d\,\max(0, \mathbf{N}\cdot\mathbf{L})$ que no depende del ojo (Lambert) y un término **especular** $k_s\,\max(0, \mathbf{N}\cdot\mathbf{H})^n$ que sí depende (Blinn-Phong; con el exponente cuatro veces el de Phong para el mismo brillo). Se calcula en lineal, y se puede evaluar por cara, por vértice (Gouraud) o por píxel con la normal interpolada (Phong), que es el único que no pierde los reflejos de una malla gruesa. Las sombras no vienen en la ecuación: se agregan con un **mapa de sombras**, una segunda pasada de dibujo desde la luz que guarda las distancias y las compara, con el sesgo como contrapeso del acné. El color de una superficie es la suma de lo que refleja de cada luz según el ángulo con la normal.

## Pruébate

### Pruébate

- **En la cima de la esfera del curso, $\mathbf{N}\cdot\mathbf{L} = 0{,}6092$. ¿Qué ángulo forman la normal y la luz y qué color difuso lineal resulta para la tetera ($k_d$ = 0,6939; 0,1845; 0,0437)?**
  Respuesta: $\arccos(0{,}6092) = 52{,}5°$. El difuso es $k_d \times 0{,}6092 = (0{,}4227;\ 0{,}1124;\ 0{,}0266)$.
- **¿Por qué el especular de Blinn-Phong con $n = 128$ se parece al de Phong con $n = 32$?**
  Respuesta: Porque el ángulo entre $\mathbf{N}$ y $\mathbf{H}$ es la mitad del ángulo entre $\mathbf{R}$ y $\mathbf{V}$: $\cos(\beta)^{4n} \approx \cos(2\beta)^n$, y el exponente de Blinn-Phong tiene que ser unas cuatro veces el de Phong.
- **Un píxel de la tetera tiene $\mathbf{N}\cdot\mathbf{L} = 0{,}9221$ y $\mathbf{N}\cdot\mathbf{H} = 1$. ¿Qué color lineal da con el material del curso?**
  Respuesta: $0{,}1\,k_d + k_d \cdot 0{,}9221 + 0{,}5 \cdot 1 = (1{,}2092;\ 0{,}6885;\ 0{,}5447)$, que tras el recorte y sRGB es (255, 216, 195).
- **La luz del curso está a unas 11 unidades de la tetera. Si se duplicara esa distancia, ¿cuánta luz llegaría con el modelo del curso y cuánta con atenuación $1/d^2$?**
  Respuesta: Con el modelo del curso (sin atenuación), la misma. Con $1/d^2$, la cuarta parte.
- **En una malla gruesa, el reflejo especular desaparece con Gouraud pero no con Phong. ¿Por qué?**
  Respuesta: Gouraud solo calcula la luz en los vértices e interpola el color; si el centro del reflejo cae dentro de un triángulo y los vértices quedan fuera, ninguno lo ve y la interpolación lo borra. Phong interpola la normal y evalúa en cada píxel.
- **Un mapa de sombras de 256 × 256 muestra acné con sesgo 0. ¿Qué pasa si subes el sesgo a un valor enorme y qué cambiar para necesitar menos sesgo?**
  Respuesta: Las sombras se despegan de los objetos (*peter panning*). Con más resolución, el texel es más chico y el error máximo, menor, así que basta un sesgo más pequeño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la normalización de energía en Blinn-Phong, el factor $(n+8)/(8\pi)$, y por qué un reflejo más estrecho debe ser más intenso para repartir la misma luz?
   Pista: busca «normalized Blinn-Phong (n+8)/8π energy conserving».
2. ¿Cómo estima la oclusión ambiental en pantalla (SSAO, *screen-space ambient occlusion*) cuánto está tapado un rincón?
   Pista: busca «SSAO screen space ambient occlusion Crytek hemisphere sampling».
3. ¿Qué son los mapas de sombras en cascada y cómo se reparten los rangos?
   Pista: busca «cascaded shadow maps split scheme practical logarithmic».
4. ¿Qué son las bandas de Mach y cómo se relacionan con la interpolación de Gouraud?
   Pista: busca «Mach bands Gouraud shading artifact».
5. ¿Qué es el sesgo con pendiente (*slope-scaled bias*) y por qué ayuda con el acné y el *peter panning*?
   Pista: busca «slope scaled depth bias shadow mapping glPolygonOffset».

## Para saber más

### Para saber más

- [Phong, «Illumination for Computer Generated Pictures» (1975)](https://users.cs.northwestern.edu/~ago820/cs395/Papers/Phong_1975.pdf) · el artículo original del modelo de reflexión y del sombreado, en inglés
- [Wikipedia, «Phong reflection model»](https://en.wikipedia.org/wiki/Phong_reflection_model) · el modelo con sus fórmulas, en inglés
- [Wikipedia, «Blinn–Phong reflection model»](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_reflection_model) · la variante del vector medio y por qué el exponente cambia, en inglés
- [Wikipedia, «Gouraud shading»](https://en.wikipedia.org/wiki/Gouraud_shading) · el sombreado por vértice, en inglés
- [Wikipedia, «Shadow mapping»](https://en.wikipedia.org/wiki/Shadow_mapping) · el algoritmo de Williams, el acné y las variantes, en inglés
- [Pharr, Jakob y Humphreys, «Physically Based Rendering: Light Sources»](https://www.pbr-book.org/4ed/Light_Sources) · los tipos de luz con su rigor físico, en inglés

---

# Texturas y muestreo

*El renderizador del curso ya llena triángulos y calcula su color con luz. Pero un piso gris no se parece a un piso: le falta detalle, y el detalle no se modela con triángulos, se pega en forma de imagen. Este capítulo escribe `muestrear(textura, u, v, modo)`, la función que pregunta «¿de qué color es este punto de la imagen?», y descubre que la pregunta es más difícil de lo que parece. De cerca, la imagen se ve a cuadritos; de lejos, un solo píxel cubre decenas de texeles y la imagen tiembla y forma dibujos que no existen. Con el piso de ajedrez de la escena, 256 × 256 texeles repetidos diez veces por lado, el capítulo recorre los remedios: el filtrado bilineal, los *mipmaps*, el filtrado trilineal y el anisotrópico. Al final, las texturas que no son color, como los mapas de normales, y los mapas de entorno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/07-texturas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Coordenadas de textura (UV) y cómo se despliegan sobre una malla

> **Imagínalo así.** Forrar un regalo con papel de envolver. El papel es plano y tiene un dibujo; el regalo es una caja. Para forrarlo hay que decidir qué parte del papel va en cada cara: a cada punto de la caja le corresponde un punto del papel. Si el papel es más chico que la caja se repite, como en el papel de regalo de rollo. Ese «a cada punto de la caja, un punto del papel» es toda la idea de las coordenadas de textura.

Una **textura** (*texture*) es una imagen que se pega sobre una superficie. Sus píxeles se llaman **texeles** (*texels*, de *texture elements*) para no confundirlos con los píxeles de la pantalla. Para saber qué texel va en cada punto de una malla, cada vértice guarda, además de su posición y su normal, un par de números $(u, v)$, las **coordenadas de textura** (*texture coordinates*, o **UV**). Van de 0 a 1 en la imagen entera, sin importar su tamaño: $(0, 0)$ es una esquina, $(1, 1)$ la opuesta, y $(0{,}5; 0{,}5)$ el centro, tenga la textura 256 o 4.096 texeles de lado. La idea de pegar imágenes sobre superficies viene de la tesis de Edwin Catmull (1974), y Jim Blinn y Martin Newell la extendieron en 1976 al reflejo del entorno; el mismo Newell de la tetera.

La convención del curso, la de WebGL al subir un arreglo sin voltearlo: $u$ crece hacia la derecha y $v$ hacia abajo en la imagen, de modo que la fila 0 de los datos es $v = 0$.

El rasterizador del capítulo 4 ya sabe interpolar cualquier dato de vértice con coordenadas baricéntricas y con corrección de perspectiva: `u` y `v` son dos atributos más, como el color. Para cada fragmento llegan $(u, v)$ interpolados, y el sombreador los usa para pedirle un color a la textura. La corrección de perspectiva no es un lujo aquí: sin ella, la textura de un piso que se aleja se vería torcida, como en la figura del capítulo 4.

**El piso de la escena.** Es el plano $y = 0$ de 20 × 20 unidades, de $-10$ a $10$ en $x$ y en $z$. Su textura es un ajedrez de $256 \times 256$ texeles con $2 \times 2$ casillas de 128 texeles, y el piso la repite 10 veces por lado: sus UV van de 0 a 10. Con $x$ y $z$ de $-10$ a $10$, queda $u = (x + 10)/2$ y $v = (z + 10)/2$: una repetición de la textura cubre 2 unidades del piso, y cada casilla, 1 unidad. Hay $10 \times 10 \times 4 = 400$ casillas en total, y una unidad del piso son 128 texeles.

¿Qué pasa con $u > 1$? El **modo de envoltura** (*wrap mode*) lo decide. **Repetir** (*repeat*) toma solo la parte fraccionaria: $u = 2{,}3$ cae donde $u = 0{,}3$, y es el modo del piso. **Espejo** (*mirror*) refleja la imagen en cada repetición, y evita saltos visibles en texturas que no encajan consigo mismas. **Sujetar** (*clamp*) repite el texel del borde indefinidamente, y es lo que se usa para texturas que se pegan una sola vez.

*Diagrama: **Del espacio UV al piso.** A la izquierda, el espacio de la textura: un cuadrado de $u$ de 0 a 1 y $v$ de 0 a 1 con el ajedrez de $2 \times 2$ casillas de 128 texeles, 256 texeles por lado. En el centro, el piso de 20 × 20 unidades visto desde arriba, con la textura repetida 10 veces por lado: UV de 0 a 10, una repetición cada 2 unidades; se dibuja una cuadrícula de $10 \times 10$ repeticiones y se marca una. A la derecha, los tres modos de envoltura para $u$ entre 0 y 3: repetir, espejo y sujetar.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-diagrama-1))

¿Quién inventa los UV de una malla? Para un plano, una fórmula; para la tetera de Utah, el propio teselado: cada parche se recorre en una cuadrícula $(a/n, b/n)$ con $a, b = 0 \ldots n$, y ese par es un UV natural por parche (cada uno de los 32 parches mostraría la imagen entera). Para una malla cualquiera, el artista **despliega** la superficie (*UV unwrapping*): la corta por **costuras** (*seams*) hasta que quede plana, como el patrón de un molde de costura, y acomoda las piezas en el cuadrado. Todo despliegue distorsiona algo, porque una esfera no se aplana sin estirarse, igual que un planisferio; y en cada costura un mismo punto del espacio queda con dos UV distintos, de modo que ahí los vértices se duplican.

## Muestreo: vecino más cercano y bilineal

> **Imagínalo así.** Una hoja de papel milimetrado en que cada cuadrito está pintado de un solo color. Alguien te pregunta de qué color es el punto que está a 3,4 cuadritos del borde izquierdo. Puedes responder con el color del cuadrito que lo contiene, y entonces el dibujo es de bloques. O puedes decir «a medio camino entre este cuadrito y el siguiente», y mezclar. La primera respuesta es rápida y tosca; la segunda es suave.

Una textura es una función definida solo en puntos discretos, los centros de sus texeles; pero el rasterizador pide su valor en cualquier $(u, v)$. A responder esa pregunta se le llama **muestrear** (*sampling*). El centro del texel $(i, j)$ está en $\left(\frac{i + 0{,}5}{W}, \frac{j + 0{,}5}{H}\right)$, el mismo criterio de «el centro del píxel es $(i + 0{,}5; j + 0{,}5)$» del resto del curso.

El **vecino más cercano** (*nearest neighbor*) devuelve el texel que contiene el punto: $i = \lfloor uW \rfloor$, $j = \lfloor vH \rfloor$. Es lo más barato (una lectura), y cuando la cámara está cerca y un texel cubre muchos píxeles, la imagen se ve **pixelada**, hecha de cuadros: es el aspecto de los juegos retro, a veces buscado.

El **filtrado bilineal** (*bilinear filtering*) mezcla los cuatro texeles que rodean el punto. Desplazado medio texel, el punto cae entre cuatro centros: $x = uW - 0{,}5$, con parte entera $i$ y parte fraccionaria $f_x$ (y lo mismo en $y$). Con $a$, $b$, $c$, $d$ los texeles de arriba a la izquierda, arriba a la derecha, abajo a la izquierda y abajo a la derecha, el resultado es:

$$
t = (1 - f_x)(1 - f_y)\,a + f_x(1 - f_y)\,b + (1 - f_x)f_y\,c + f_x f_y\,d
$$

Cada peso es el área del rectángulo opuesto al texel, y suman 1. Con los cuatro texeles $\begin{bmatrix} 0 & 255 \\ 255 & 0 \end{bmatrix}$ y el punto $f_x = 0{,}25$, $f_y = 0{,}75$, el resultado es $0{,}0625 \cdot 255 + 0{,}5625 \cdot 255 = 159{,}38$: más cerca de 255 porque el punto está más cerca de los dos texeles claros.

La textura en el código del renderizador es una lista de **niveles**; por ahora, uno solo. Guarda los texeles como RGB en **lineal** (el capítulo 5: los promedios se hacen en lineal, nunca sobre los valores sRGB):

```
// Una textura es una lista de niveles; cada nivel guarda texeles RGB en lineal, por filas (la fila 0 es v = 0).
function crearTextura(ancho, alto, datos) {
  return { niveles: [{ ancho: ancho, alto: alto, datos: datos }] };
}

// El ajedrez del piso: casillas x casillas, de tam / casillas texeles cada una (claro y oscuro son [r, g, b] en lineal).
function texturaAjedrez(tam, casillas, claro, oscuro) {
  var datos = new Float32Array(tam * tam * 3), lado = tam / casillas;
  for (var j = 0; j < tam; j++) for (var i = 0; i < tam; i++) {
    var c = ((Math.floor(i / lado) + Math.floor(j / lado)) % 2) ? oscuro : claro;
    datos.set(c, (j * tam + i) * 3);
  }
  return crearTextura(tam, tam, datos);
}

// Un texel, con el modo «repetir»: los índices fuera del nivel dan la vuelta.
function texel(nivel, i, j) {
  i = ((i % nivel.ancho) + nivel.ancho) % nivel.ancho;
  j = ((j % nivel.alto) + nivel.alto) % nivel.alto;
  var k = (j * nivel.ancho + i) * 3;
  return [nivel.datos[k], nivel.datos[k + 1], nivel.datos[k + 2]];
}

function bilineal4(a, b, c, d, fx, fy) {
  return (1 - fx) * (1 - fy) * a + fx * (1 - fy) * b + (1 - fx) * fy * c + fx * fy * d;
}

// Muestrea un nivel en (u, v): vecino más cercano o bilineal.
function muestrearNivel(nivel, u, v, bilineal) {
  var x = u * nivel.ancho, y = v * nivel.alto;            // coordenadas en texeles
  if (!bilineal) return texel(nivel, Math.floor(x), Math.floor(y));
  x -= 0.5; y -= 0.5;                                     // los centros de los texeles están en (i + 0,5)
  var i = Math.floor(x), j = Math.floor(y), fx = x - i, fy = y - j;
  var a = texel(nivel, i, j), b = texel(nivel, i + 1, j);
  var c = texel(nivel, i, j + 1), d = texel(nivel, i + 1, j + 1);
  return [bilineal4(a[0], b[0], c[0], d[0], fx, fy),
          bilineal4(a[1], b[1], c[1], d[1], fx, fy),
          bilineal4(a[2], b[2], c[2], d[2], fx, fy)];
}
```

El piso del curso sale de `texturaAjedrez(256, 2, claro, oscuro)`, con casillas de sRGB 230 y 60 pasadas a lineal con `srgbALineal`.

Dos detalles. El `%` de JavaScript conserva el signo del dividendo, así que `texel` suma el ancho antes del segundo `%` para que los índices negativos (que aparecen al pedir el vecino de la izquierda del texel 0) den la vuelta en vez de salirse. Y en la práctica la GPU (el procesador gráfico) hace esto mismo en circuitos dedicados, las **unidades de textura** (*texture units*): leer cuatro texeles y mezclarlos es tan común que el hardware lo hace en un solo paso.

El filtrado bilineal resuelve la **magnificación** (*magnification*): cuando un texel cubre más de un píxel de pantalla, el bilineal suaviza el escalón. Pero deja sin resolver el problema opuesto, que es el del resto del capítulo.

## Minificación, *aliasing* y *mipmaps*

> **Imagínalo así.** Una foto de 12.000 píxeles de ancho que se reduce a una miniatura de 300 tomando uno de cada 40 píxeles: la miniatura sale con trazos rotos, porque quedó al azar lo que cayó en cada muestra. Los programas de edición la reducen bien promediando cada bloque de 40 × 40 antes de tirarlo. Un renderizador no puede promediar 40 × 40 texeles para cada píxel de cada cuadro, así que hace el trabajo una sola vez, por adelantado, para varios tamaños: un álbum de miniaturas ya hechas, de cada tamaño, y para cada píxel elige la que corresponde.

Ahora el piso se aleja. Con la cámara del curso (ojo en $(0; 4; 9)$, objetivo en $(0; 1{,}5; 0)$), un píxel del piso cubre más de un texel, y en el fondo muchos más. La cuenta sale del renderizador: se traza el rayo del centro de cada píxel hasta el plano $y = 0$ y se mide cuánto avanza $(u, v)$ de un píxel al vecino. En la columna central, en la fila 239 (la de abajo del todo, a 6,5 unidades del ojo), un píxel cubre 2,7 texeles a lo ancho y 4,0 a lo alto; en la fila 160, a 10,0 unidades, 4,4 por 10,8; y en la fila 102, el borde del fondo del piso, a 19,1 unidades, **8,4 por 39,7 texeles**. Un píxel promedia en la realidad la luz de unos 330 texeles, y el vecino más cercano o el bilineal leen **uno solo** (o cuatro, que da igual). Qué texel resulte leído depende del azar de dónde cae el centro del píxel, y al mover la cámara el resultado salta de un texel claro a uno oscuro: el **parpadeo** (*shimmering*). Cuando las casillas son más chicas que un píxel, el resultado se descompone en franjas que no existen en la textura, el **muaré** (*moiré*). Es el *aliasing* del capítulo 4, ahora en el espacio de la textura: un muestreo demasiado escaso de una señal que cambia demasiado rápido.

*Diagrama: **Lo que ve un píxel del piso.** Tres huellas del mismo píxel sobre el ajedrez de la textura, con el texel como unidad. Abajo del todo (fila 239, distancia 6,5): la huella mide 2,7 × 4,0 texeles. En el medio (fila 160, 10,0): 4,4 × 10,8. En el fondo (fila 102, 19,1): 8,4 × 39,7, una tira larga y angosta. Al lado de cada una, el nivel de *mipmap* que le toca, 2,0; 3,4 y 5,3. El punto es el único texel que leería el muestreo por vecino más cercano: de los cientos que cubre la huella, uno.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-diagrama-2))

El remedio es filtrar **antes**: el ***mipmapping*** (de *multum in parvo*, «mucho en poco») que Lance Williams presentó en 1983 en *Pyramidal Parametrics*. Se guarda la textura junto con versiones reducidas a la mitad, cada una el promedio de bloques de $2 \times 2$ de la anterior, hasta llegar a un solo texel. Cada versión es un **nivel** (*level*): el nivel 0 es la textura original; el nivel 1, de $128 \times 128$; y así hasta el nivel 8, de $1 \times 1$. Son **9 niveles**, de 256 a 1. Todos juntos ocupan 87.381 texeles, un **33,3 % más** que la textura sola: la serie $1 + \frac{1}{4} + \frac{1}{16} + \cdots$ tiende a $\frac{4}{3}$. Con cuatro canales de 8 bits (rojo, verde, azul y transparencia, *RGBA*) son 341,3 KiB frente a los 256 KiB de la textura sola.

```
// Construye la pirámide: cada nivel es el promedio de bloques de 2 x 2 del anterior (en lineal).
function generarMipmaps(textura) {
  var n = textura.niveles[0];
  while (n.ancho > 1 || n.alto > 1) {
    var a = Math.max(1, n.ancho >> 1), h = Math.max(1, n.alto >> 1);
    var d = new Float32Array(a * h * 3);
    for (var j = 0; j < h; j++) for (var i = 0; i < a; i++) {
      var i1 = Math.min(2 * i + 1, n.ancho - 1), j1 = Math.min(2 * j + 1, n.alto - 1);
      var a0 = (2 * j * n.ancho + 2 * i) * 3, a1 = (2 * j * n.ancho + i1) * 3;   // arriba: izquierda y derecha
      var b0 = (j1 * n.ancho + 2 * i) * 3, b1 = (j1 * n.ancho + i1) * 3;         // abajo: izquierda y derecha
      for (var c = 0; c < 3; c++) {
        d[(j * a + i) * 3 + c] = 0.25 * (n.datos[a0 + c] + n.datos[a1 + c] + n.datos[b0 + c] + n.datos[b1 + c]);
      }
    }
    n = { ancho: a, alto: h, datos: d };
    textura.niveles.push(n);
  }
  return textura;
}
```

Como el promedio es en lineal, el nivel de $1 \times 1$ de nuestro ajedrez no es el gris medio de los valores sRGB: con casillas de sRGB 230 y 60, el promedio en lineal se codifica como sRGB 173, y el de los valores sRGB sería 145. Un piso lejano se ve claro porque, de verdad, refleja el promedio de la luz y no el de los números. (En la GPU, una textura de formato sRGB hace esa conversión sola antes de filtrar.)

**¿Qué nivel le toca a cada píxel?** El que haga que un texel de ese nivel cubra más o menos un píxel. Se mide con las derivadas de $(u, v)$ respecto de la pantalla, $\partial \mathbf{t}/\partial x$ y $\partial \mathbf{t}/\partial y$, convertidas a texeles del nivel 0. Con sus largos $\ell_x$ y $\ell_y$, el **nivel de detalle** (*level of detail*, LOD) es:

$$
\lambda = \log_2 \max(\ell_x, \ell_y)
$$

Si un píxel cubre 4 texeles de ancho, $\lambda = 2$ y toca el nivel 2, donde cada texel mide 4 de los originales. Para las filas anteriores sale $\lambda = 2{,}0$; 3,4 y 5,3 (el máximo de los dos ejes, no su promedio). La GPU obtiene las derivadas de un modo ingenioso: ejecuta los fragmentos en **cuadritos de $2 \times 2$** (*quads*) y resta lo que valía $(u, v)$ en el vecino de al lado y en el de abajo (`dFdx` y `dFdy` en GLSL, el lenguaje de los sombreadores de WebGL y OpenGL, *OpenGL Shading Language*, que usa el [capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html)). En el renderizador propio, el rasterizador del capítulo 4 puede evaluar $(u, v)$ en los píxeles $(i + 1, j)$ y $(i, j + 1)$ con las mismas baricéntricas y restar.

```
// ddx = [du/dx, dv/dx] y ddy = [du/dy, dv/dy]: cuánto avanza (u, v) de un píxel al vecino. Devuelve el LOD.
function calcularLod(textura, ddx, ddy) {
  var n0 = textura.niveles[0];
  var lx = Math.hypot(ddx[0] * n0.ancho, ddx[1] * n0.alto);      // largo de la huella en x, en texeles
  var ly = Math.hypot(ddy[0] * n0.ancho, ddy[1] * n0.alto);
  var lod = Math.log2(Math.max(lx, ly));
  return Math.min(Math.max(lod, 0), textura.niveles.length - 1);  // si lod < 0, es magnificación: nivel 0
}
```

Con el LOD y el nivel a mano, `muestrear(textura, u, v, "mipmap", lod)` elige el nivel entero más cercano y filtra en él con bilineal: lee 4 texeles de un nivel que ya vino promediado. El resultado deja de parpadear.

Los *mipmaps* tienen un segundo beneficio, menos visible. Los píxeles vecinos de la pantalla leen texeles vecinos de un nivel pequeño, y esos texeles caben juntos en la caché; sin *mipmaps*, un piso lejano salta por todo el nivel 0 con cada píxel (la caché se cuenta en el capítulo [La caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html) de Arquitectura del computador). Por eso las GPU generan *mipmaps* hasta para texturas que nunca se ven lejos.

*Diagrama: **La pirámide de *mipmaps* de la textura del piso.** Nueve niveles, del 0 (256 × 256 texeles, 65.536) al 8 (1 × 1, un texel), cada uno la mitad del anterior y dibujado a escala. A la derecha de cada nivel, su tamaño, y abajo la suma: 87.381 texeles, 33,3 % más. Cada nivel es el promedio en lineal de bloques de 2 × 2 del anterior. A la izquierda, las tres huellas de la figura anterior apuntan al nivel que les toca: 2, 3 y 5.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-diagrama-3))

## Filtrado trilineal y anisotrópico

El `mipmap` de arriba tiene un defecto que se ve en cuanto la cámara avanza. Mientras $\lambda$ cruza 2,5, la elección salta del nivel 2 al 3 de golpe y aparece una **frontera** en el piso: una línea donde la nitidez cambia de pronto. El **filtrado trilineal** (*trilinear filtering*) la borra: toma el bilineal de los **dos niveles** que rodean a $\lambda$ y los mezcla según la parte fraccionaria. «Tri» porque a las dos direcciones del bilineal agrega una tercera, el nivel: son 8 texeles por muestra.

```
// modo: "vecino" y "bilineal" (nivel 0), "mipmap" (el nivel más cercano a lod, con bilineal)
// o "trilineal" (dos niveles).
function muestrear(textura, u, v, modo, lod) {
  var niv = textura.niveles;
  if (modo === "vecino") return muestrearNivel(niv[0], u, v, false);
  if (modo === "bilineal" || !niv[1]) return muestrearNivel(niv[0], u, v, true);
  lod = Math.min(Math.max(lod || 0, 0), niv.length - 1);
  if (modo === "mipmap") return muestrearNivel(niv[Math.round(lod)], u, v, true);
  var l0 = Math.floor(lod), l1 = Math.min(l0 + 1, niv.length - 1), f = lod - l0;   // trilineal
  var a = muestrearNivel(niv[l0], u, v, true), b = muestrearNivel(niv[l1], u, v, true);
  return [a[0] + f * (b[0] - a[0]), a[1] + f * (b[1] - a[1]), a[2] + f * (b[2] - a[2])];
}
```

Queda un problema que ningún nivel resuelve. El piso visto de lado no encoge igual en las dos direcciones: en la fila 102 la huella del píxel mide 8,4 texeles a lo ancho y 39,7 a lo largo, una tira. El LOD escoge el máximo, 5,3, para cubrir la dimensión larga, y en el nivel 5 el texel mide 32 de los originales: la dimensión angosta queda **sobrefiltrada**, con 4 veces más promedio del necesario. El resultado: el piso lejano se ve **borroso**, un gris sin casillas, justo donde la vista rasante más debería mostrarlas. Es el precio del filtro isotrópico (igual en todas las direcciones), que usa una huella cuadrada para cubrir una tira.

El **filtrado anisotrópico** (*anisotropic filtering*) responde a la forma de la huella en vez de a su lado mayor. Toma varias muestras **a lo largo del eje mayor** de la huella, cada una con el LOD que corresponde al eje **menor**, y las promedia. El **grado de anisotropía** es el cociente entre los dos ejes: en la fila 102 es $39{,}7 / 8{,}4 = 4{,}7$; en la 239, $1{,}5$. Las GPU lo ofrecen con topes de 2×, 4×, 8× y 16× muestras (la extensión `EXT_texture_filter_anisotropic` de WebGL y OpenGL): el tope marca cuántas muestras se aceptan como máximo, y una huella más alargada de lo que el tope cubre se queda un poco borrosa.

```
// Filtrado anisotrópico: n muestras trilineales a lo largo del eje mayor de la huella, con el LOD del eje menor.
// ddx y ddy son las derivadas de (u, v) por píxel, como en calcularLod; maxAniso es el tope (1, 2, 4, 8 o 16).
function muestrearAnisotropico(textura, u, v, ddx, ddy, maxAniso) {
  var n0 = textura.niveles[0];
  var lx = Math.hypot(ddx[0] * n0.ancho, ddx[1] * n0.alto), ly = Math.hypot(ddy[0] * n0.ancho, ddy[1] * n0.alto);
  var mayor = Math.max(lx, ly), menor = Math.max(Math.min(lx, ly), 1e-6);
  var n = Math.max(1, Math.min(Math.ceil(mayor / menor), maxAniso));   // cuántas muestras
  var eje = lx >= ly ? ddx : ddy;                                       // dirección larga, en UV por píxel
  var lod = Math.min(Math.max(Math.log2(mayor / n), 0), textura.niveles.length - 1);
  var suma = [0, 0, 0];
  for (var k = 0; k < n; k++) {
    var s = (k + 0.5) / n - 0.5;                                        // de -1/2 a 1/2 a lo largo de la huella
    var c = muestrear(textura, u + eje[0] * s, v + eje[1] * s, "trilineal", lod);
    suma[0] += c[0]; suma[1] += c[1]; suma[2] += c[2];
  }
  return [suma[0] / n, suma[1] / n, suma[2] / n];
}
```

Es la **calidad** que se paga con **ancho de banda**: la anisotropía de 16× hace hasta 16 muestras trilineales, o 128 lecturas de texel por fragmento. Por eso en los ajustes de un videojuego aparece como una opción, y es de las más baratas de subir en una GPU moderna.

*Diagrama: **El camino de una llamada a `muestrear`.** Tres participantes: el fragmento, `muestrear()` y la pirámide de niveles. ① El fragmento entrega $(u, v)$ y las derivadas de $(u, v)$ por píxel. ② Se miden los largos $\ell_x$ y $\ell_y$ de la huella en texeles y se calcula $\lambda = \log_2 \max(\ell_x, \ell_y)$; en el anisotrópico, $n = \min(\lceil \text{mayor}/\text{menor} \rceil, \text{tope})$ y $\lambda = \log_2(\text{mayor}/n)$. ③ Se piden a la pirámide el nivel (o dos niveles), o $n$ puntos de la huella; con vecino o bilineal solo se usa el nivel 0. ④ La pirámide devuelve 1 texel (vecino) o 4 (bilineal) por nivel. ⑤ Se mezclan: bilineal, trilineal entre dos niveles o el promedio de las $n$ muestras. ⑥ El color vuelve al fragmento. A la derecha, el costo en lecturas de texel por fragmento: 1, 4, 4, 8 y hasta 128.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-diagrama-4))

> **Laboratorio interactivo: Un piso de ajedrez que se aleja: cambia el filtrado y mira aparecer y desaparecer el muaré**
>
> El piso de la escena (ajedrez de 256 × 256 texeles, repetido 10 veces por lado) con la cámara del curso, dibujado píxel a píxel por el renderizador. A la derecha, una referencia calculada con supermuestreo de 6 × 6 por píxel. Empieza con «Vecino más cercano»: el fondo se descompone en franjas, y el error frente a la referencia es el más alto (5,9 de 255 con la cámara del curso). Pasa a bilineal (5,2: casi no cambia) y a mipmap (3,7: el muaré desaparece y el fondo se vuelve un gris borroso). El trilineal quita la frontera entre niveles, pero no baja el error (4,4: un poco más que el mipmap, porque mezcla un nivel más borroso). Por último, anisotrópico: con tope 1× es igual al trilineal; a 2× el error cae a 1,8 y, desde 4×, a 1,0 (4× y 16× dan prácticamente lo mismo en este piso): las casillas del fondo recuperan su forma. Activa «Colorear el nivel de mipmap» para ver dónde cambia de nivel cada píxel, y baja la altura de la cámara para ver el piso más rasante y la anisotropía crecer. Pulsa el piso para ver los números de ese píxel.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-lab-1

### Práctica (en la terminal): Construye la pirámide de *mipmaps* y comprueba las cifras del capítulo

Un script de Node (Node.js 18 o más reciente, gratuito, de nodejs.org) que genera la textura del piso, su pirámide y el muestreo bilineal. No instala nada más y no toca archivos fuera de la carpeta donde lo guardes.

1. Crea una carpeta nueva, `mip`, y dentro un archivo `mip.js` con este contenido:

```
function ajedrez(tam, casillas) {
  var d = new Float32Array(tam * tam), lado = tam / casillas;
  for (var j = 0; j < tam; j++) for (var i = 0; i < tam; i++)
    d[j * tam + i] = ((Math.floor(i / lado) + Math.floor(j / lado)) % 2) ? 0.05 : 0.8;   // valores en lineal
  return { ancho: tam, datos: d };
}
function reducir(n) {
  var a = n.ancho >> 1, d = new Float32Array(a * a);
  for (var j = 0; j < a; j++) for (var i = 0; i < a; i++)
    d[j * a + i] = 0.25 * (n.datos[2*j*n.ancho + 2*i] + n.datos[2*j*n.ancho + 2*i + 1]
                         + n.datos[(2*j+1)*n.ancho + 2*i] + n.datos[(2*j+1)*n.ancho + 2*i + 1]);
  return { ancho: a, datos: d };
}
var niveles = [ajedrez(256, 2)], total = 256 * 256;
while (niveles[niveles.length - 1].ancho > 1) {
  var n = reducir(niveles[niveles.length - 1]);
  niveles.push(n); total += n.ancho * n.ancho;
}
niveles.forEach(function (n, k) {
  var suma = 0, min = 9, max = -9;
  for (var i = 0; i < n.datos.length; i++) {
    suma += n.datos[i]; min = Math.min(min, n.datos[i]); max = Math.max(max, n.datos[i]);
  }
  console.log("nivel " + k + ": " + n.ancho + " x " + n.ancho + ", promedio " + (suma / n.datos.length).toFixed(4)
    + ", mínimo " + min.toFixed(4) + ", máximo " + max.toFixed(4));
});
var mas = ((total / 65536 - 1) * 100).toFixed(1);
console.log("texeles en total: " + total + " (" + mas + " % más que el nivel 0)");
var bil = function (a, b, c, d, fx, fy) {
  return (1-fx)*(1-fy)*a + fx*(1-fy)*b + (1-fx)*fy*c + fx*fy*d;
};
console.log("bilineal en (0,25; 0,75) entre [[0, 255], [255, 0]]: " + bil(0, 255, 255, 0, 0.25, 0.75));
```

2. Ejecútalo:

```
# Windows (PowerShell)
cd mip
node mip.js

# macOS y Linux
cd mip
node mip.js
```

3. Cambia `ajedrez(256, 2)` por `ajedrez(256, 64)` (casillas de 4 texeles) y vuelve a ejecutar. Mira desde qué nivel el mínimo y el máximo se igualan.

**Qué observar:** son 9 niveles, de 256 a 1, con 87.381 texeles en total, un 33,3 % más que la textura sola. El promedio es 0,4250 en todos los niveles (reducir conserva el promedio), pero el contraste desaparece: con 2 casillas por lado, el mínimo (0,0500) y el máximo (0,8000) se mantienen hasta el nivel 7, donde cada texel es una casilla entera, y en el nivel 8 los dos valen 0,4250, un gris uniforme; con 64 casillas pasa desde el nivel 3. Por eso un píxel lejano puede leer un solo texel del nivel adecuado en vez de cientos del nivel 0 y obtener el mismo promedio. La última línea imprime 159,375, que el capítulo redondea a 159,38.

### Práctica (en el navegador): Compara los filtros de textura en dos ejemplos públicos de three.js

Las páginas son ejemplos públicos de la biblioteca three.js, gratuitos y sin registro. Solo mira: no cambian nada de tu equipo. 1. Abre [threejs.org/examples/webgl_materials_texture_filters.html](https://threejs.org/examples/webgl_materials_texture_filters.html). La pantalla se parte en dos: un piso de ajedrez que se aleja y, encima, una pintura. A la izquierda, el piso usa filtrado lineal con *mipmaps* (`LinearMipmapLinear`); a la derecha, vecino más cercano (`Nearest`). Mueve el ratón para mover la cámara. 2. Compara el fondo del piso (lejos) con el primer plano (cerca) en cada mitad, y mira la pintura: a la izquierda suave, a la derecha en bloques. 3. Abre [threejs.org/examples/webgl_materials_texture_anisotropy.html](https://threejs.org/examples/webgl_materials_texture_anisotropy.html): un piso con una textura repetida, a la izquierda con la anisotropía máxima de tu GPU y a la derecha con anisotropía 1. Compara el fondo de las dos mitades.

**Qué observar:** con vecino más cercano, el fondo del piso se rompe en franjas y parpadea cuando la cámara se mueve; con *mipmaps*, el fondo es más estable pero se vuelve un gris borroso. En el segundo ejemplo, con anisotropía 1 el fondo del piso se difumina, y con la máxima las casillas lejanas se ven más largas y definidas. Es lo mismo que el laboratorio, con las perillas de una API real: `NearestFilter`, `LinearMipmapLinearFilter` y `anisotropy`.

## Texturas que no son color: normales, rugosidad y desplazamiento

> **Imagínalo así.** Un sello de relieve en papel mojado: de lejos parece una hoja plana, pero la luz rasante deja ver el relieve porque cada punto reacciona a la luz como si estuviera inclinado. No hay montañas en el papel: solo se **engaña a la luz** diciéndole cómo está inclinado cada punto.

Una textura guarda números en una cuadrícula; no tienen por qué ser colores. Cualquier propiedad que cambie de un punto a otro de la superficie se puede almacenar y muestrear igual. Las más comunes:

- **Mapa de normales** (*normal map*): cada texel guarda una normal. El sombreado del capítulo 6 usa la normal de la superficie en cada fragmento, y si esa normal viene de una textura, la superficie plana se comporta ante la luz como si tuviera relieve, sin un solo triángulo más. Es la técnica que deriva del *bump mapping* («mapeo de relieve») de Jim Blinn (1978).
- **Mapa de rugosidad** (*roughness map*) o de brillo especular: el exponente de Blinn-Phong o la rugosidad de los materiales físicos (capítulo 11) cambian punto a punto: el cuero brilla distinto al borde que al centro.
- **Mapa de oclusión ambiental** (*ambient occlusion map*): cuánta luz ambiente llega a cada punto, que oscurece los rincones.
- **Mapa de desplazamiento** (*displacement map*): una altura que sí **mueve** los vértices (con teselado), de modo que cambia la silueta, cosa que el mapa de normales no logra.

Un detalle de formato que cuesta una tarde de depuración: estos mapas son **datos**, no imágenes que se ven. No se les aplica la conversión de sRGB a lineal (los mapas de color sí la llevan); se guardan y se leen tal cual.

**Cómo se codifica una normal.** Sus componentes están en $[-1, 1]$, y un texel de 8 bits guarda $[0, 255]$. La codificación es $\mathrm{rgb} = (\mathbf{n} + 1)/2$ y se deshace con $\mathbf{n} = 2\,\mathrm{rgb} - 1$. Una normal que apunta derecho hacia afuera, $(0, 0, 1)$, es $(0{,}5; 0{,}5; 1)$, el celeste violáceo que domina cualquier mapa de normales.

La normal del mapa no está en coordenadas del mundo, sino en el **espacio tangente** (*tangent space*): una base local de la superficie con la **tangente** $T$ (la dirección de $u$), la **bitangente** $B$ (la de $v$) y la normal geométrica $N$. Así el mismo mapa sirve para un muro y para una esfera: «un poco hacia $u$» significa lo mismo en los dos. La normal del fragmento es

$$
\mathbf{n} = n_x\,T + n_y\,B + n_z\,N
$$

y entra al Blinn-Phong del capítulo 6 en lugar de la normal interpolada. Tiene un costo: cada vértice necesita su tangente (se calcula de los UV de cada triángulo), y los tres vectores se interpolan y se renormalizan en el fragmento.

¿De dónde sale un mapa de normales? De una imagen de alturas $h(u, v)$ (la altura de los ladrillos, los bultos de un cuero) con diferencias finitas: la pendiente en cada eje da la inclinación, y la normal es $(-\partial h/\partial u, -\partial h/\partial v, 1)$ normalizada. En producción, los artistas las **hornean** (*bake*) desde una versión de altísima resolución del modelo y las aplican sobre una versión simplificada.

```
// Mapa de normales a partir de una imagen de alturas h (ancho x alto, valores 0..1).
// Devuelve RGB codificado (n + 1) / 2.
// fuerza multiplica la pendiente: 0 da una pared lisa y valores mayores exageran el relieve.
function normalesDeAltura(h, ancho, alto, fuerza) {
  var datos = new Float32Array(ancho * alto * 3);
  var alt = function (i, j) { return h[((j + alto) % alto) * ancho + ((i + ancho) % ancho)]; };
  for (var j = 0; j < alto; j++) for (var i = 0; i < ancho; i++) {
    var dx = (alt(i + 1, j) - alt(i - 1, j)) * 0.5 * ancho * fuerza / 16;   // pendiente en u
    var dy = (alt(i, j + 1) - alt(i, j - 1)) * 0.5 * alto * fuerza / 16;    // pendiente en v
    var n = normalizar([-dx, -dy, 1]);
    datos.set([n[0] * 0.5 + 0.5, n[1] * 0.5 + 0.5, n[2] * 0.5 + 0.5], (j * ancho + i) * 3);
  }
  return datos;
}

// La normal del fragmento: se lee el mapa, se decodifica y se lleva del espacio tangente al del mundo.
function normalDelMapa(textura, u, v, T, B, N) {
  var c = muestrear(textura, u, v, "bilineal");
  var nx = 2 * c[0] - 1, ny = 2 * c[1] - 1, nz = 2 * c[2] - 1;
  return normalizar([T[0] * nx + B[0] * ny + N[0] * nz,
                     T[1] * nx + B[1] * ny + N[1] * nz,
                     T[2] * nx + B[2] * ny + N[2] * nz]);
}
```

(`normalizar` es la de `mat.js`.) Un mapa de normales tiene límites que conviene conocer: la silueta sigue siendo la de la malla, el relieve no proyecta sombras sobre sí mismo y, visto de muy lado, la ilusión se rompe. Y filtrar normales con los *mipmaps* las aplana (el promedio de normales inclinadas hacia lados distintos es más corto que 1), lo que acaba por suavizar el relieve a lo lejos, que es lo que se quiere.

*Diagrama: **Un mapa de normales.** A la izquierda, un corte de una pared con ladrillos: la altura $h$ dibujada como una línea con salientes y hendiduras. Debajo, el mismo corte sin relieve: la geometría real es plana y su normal $N$ es la misma en todas partes. En el centro, la regla de codificación: $\mathrm{rgb} = (\mathbf{n} + 1)/2$, con $(0, 0, 1) \to (0{,}5; 0{,}5; 1)$, una inclinación hacia $+u$ y una hacia $-u$. A la derecha, el efecto: con la luz del mismo lado, los bordes que miran a la luz se aclaran y los que miran al lado contrario se oscurecen, con la pared plana.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-diagrama-5))

> **Laboratorio interactivo: Activa el mapa de normales en una pared plana y mueve la luz: el relieve aparece sin agregar triángulos**
>
> Una pared plana, de solo dos triángulos, vista con la cámara del curso y la luz de la escena en $(5; 8; 6)$, con el material de la tetera y Blinn-Phong con $n = 128$. Con el mapa de normales apagado, la pared es lisa. Enciéndelo: aparecen los ladrillos, sin un triángulo más. Mueve la luz con los tres controles (o arrástrala sobre la imagen) y mira cómo el relieve cambia con ella: los bordes que miran a la luz se aclaran y los opuestos se oscurecen. Sube la intensidad del relieve y cambia el patrón. La miniatura del mapa de normales (RGB codificado) muestra lo que está guardado, y la lectura da, para el píxel central, la normal sin mapa, la del mapa y el producto $N \cdot L$ de cada una.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-lab-2

## Mapas de entorno y reflejos baratos

> **Imagínalo así.** Un espejo de verdad obliga a mirar toda la sala, y es caro. Una forma más barata es fotografiar una vez la sala entera desde el centro y pegar la foto, como un papel tapiz, en el interior de una caja. Un objeto brillante dentro de la caja no refleja la sala de verdad, sino su foto: para saber qué refleja en cada punto, basta mirar en qué dirección sale el rayo y buscar ese lugar en la caja.

Un **mapa de entorno** (*environment map*) es una textura que guarda lo que se ve **en cada dirección** desde un punto: el cielo, la sala, el horizonte. Con él se finge un reflejo sin trazar un solo rayo. Para un fragmento de una superficie brillante, con $\mathbf{V}$ de la superficie al ojo y normal $\mathbf{n}$, se calcula el **vector de reflexión** $\mathbf{R}$ (el del capítulo 6, la reflexión del rayo que va del ojo al punto) y se usa $\mathbf{R}$ como la **dirección de búsqueda**: el texel que está en esa dirección es el color del reflejo. Blinn y Newell la presentaron en 1976 con una proyección esférica. La proyección que se usa hoy es el **mapa cúbico** (*cube map*): seis imágenes cuadradas, una por cara de un cubo centrado en el origen, que cubren todas las direcciones.

Dada una dirección $\mathbf{d}$, la cara es la del eje con mayor valor absoluto, y las otras dos coordenadas, divididas entre ese mayor, dan el UV dentro de la cara:

```
// Mapa cúbico: de una dirección d a (cara, u, v), con la convención de OpenGL.
// Las caras son 0:+x 1:-x 2:+y 3:-y 4:+z 5:-z.
function caraDelCubo(d) {
  var ax = Math.abs(d[0]), ay = Math.abs(d[1]), az = Math.abs(d[2]), cara, sc, tc, ma;
  if (ax >= ay && ax >= az) {
    ma = ax;
    if (d[0] > 0) { cara = 0; sc = -d[2]; tc = -d[1]; } else { cara = 1; sc = d[2]; tc = -d[1]; }
  } else if (ay >= az) {
    ma = ay;
    if (d[1] > 0) { cara = 2; sc = d[0]; tc = d[2]; } else { cara = 3; sc = d[0]; tc = -d[2]; }
  } else {
    ma = az;
    if (d[2] > 0) { cara = 4; sc = d[0]; tc = -d[1]; } else { cara = 5; sc = -d[0]; tc = -d[1]; }
  }
  return { cara: cara, u: (sc / ma + 1) / 2, v: (tc / ma + 1) / 2 };
}
```

Para la dirección $(0, 0, -1)$, por ejemplo, la cara es la 5 ($-z$) y $(u, v) = (0{,}5; 0{,}5)$: el centro de la cara del fondo. Dentro del sombreador, la GPU hace todo esto en una sola instrucción: `texture(uEntorno, R)` con un `samplerCube`.

El reflejo es un **truco**, con límites: el mapa se fotografió desde un punto, y vale para ese punto. Una tetera en medio del piso refleja el cielo del mapa, pero no el piso ni su propio pico (no hay autorreflejo), y los objetos cercanos reflejan mal porque el mapa supone que lo reflejado está infinitamente lejos. Para el cielo y para un objeto que se mueve lejos de todo, funciona de maravilla, y es la base de los reflejos de casi todos los videojuegos. Para reflejos exactos se traza el rayo de verdad, que es el [capítulo 10](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html); el mismo mapa cúbico sirve ahí como el color del fondo cuando el rayo se escapa de la escena.

*Diagrama: **Un reflejo con mapa cúbico.** A la izquierda, la tetera en el centro de un cubo transparente con sus seis caras (cielo, suelo y cuatro lados); el ojo mira un punto brillante de la tetera por la dirección $I$, y desde ahí salen la normal $N$ y el vector reflejado $R = I - 2(I \cdot N)N$. $R$ cruza la cara $+x$ del cubo. A la derecha, la cuenta: para $d = (0{,}8; 0{,}4; -0{,}2)$ el eje mayor es $x$, la cara es $+x$, y $u = (-d_z/d_x + 1)/2 = 0{,}625$, $v = (-d_y/d_x + 1)/2 = 0{,}25$.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/07-texturas.html#07-diagrama-6))

> **En la práctica.** **Dónde vive esto hoy.** Cada GPU tiene **unidades de textura** que hacen el bilineal, el trilineal y el anisotrópico en circuitos dedicados, y las APIs gráficas (WebGL, OpenGL, Vulkan, Direct3D, Metal) los exponen como parámetros del objeto textura: `TEXTURE_MIN_FILTER`, `TEXTURE_MAG_FILTER`, `generateMipmap` y la extensión de anisotropía. Los motores de juego (Unreal, Unity, Godot) generan los *mipmaps* al importar un asset. Las texturas de un juego se guardan **comprimidas** en formatos que la GPU descomprime por bloques al leer (BC7, *Block Compression 7*, en PC; ASTC, *Adaptive Scalable Texture Compression*, en móviles; ETC2, *Ericsson Texture Compression 2*, en muchos Android) para gastar menos memoria y menos ancho de banda. Y los materiales modernos son pilas de texturas: color base, normales, rugosidad, metalizado y oclusión, que el capítulo 11 usa con los materiales físicos.

## La idea clave

Una **textura** es una imagen de **texeles** que se lee con las coordenadas **UV** interpoladas por el rasterizador, y **muestrear** es contestar «¿qué color hay en este punto?» entre los centros de los texeles. El **vecino más cercano** da bloques y el **bilineal** mezcla cuatro texeles y suaviza la magnificación. Cuando un píxel cubre muchos texeles (**minificación**), cualquier lectura puntual es *aliasing*: parpadeo y muaré. Los ***mipmaps*** guardan la textura ya promediada a la mitad, a la cuarta parte, y así hasta 1 × 1 (9 niveles, 87.381 texeles, un 33,3 % más), y el **LOD** $\lambda = \log_2 \max(\ell_x, \ell_y)$ elige el nivel; el **trilineal** mezcla dos niveles para borrar la frontera, y el **anisotrópico** muestrea a lo largo de la huella alargada del piso rasante para no borronearlo. Con la misma maquinaria, una textura puede guardar **normales** (relieve sin triángulos) o servir de **mapa de entorno** (reflejos baratos). Muestrear bien es filtrar antes.

## Pruébate

### Pruébate

- **¿Cuántos niveles de *mipmap* tiene una textura de 256 × 256 y cuántos texeles suman, frente a los de la textura sola?**
  Respuesta: 9 niveles, de 256 a 1; suman 87.381 texeles, 21.845 más que los 65.536 del nivel 0, un 33,3 % más.
- **Los cuatro texeles son $a = 0$, $b = 255$, $c = 255$, $d = 0$ y el punto está en $f_x = 0{,}25$, $f_y = 0{,}75$. ¿Cuánto da el bilineal?**
  Respuesta: $0{,}25 \cdot 0{,}25 \cdot 255 + 0{,}75 \cdot 0{,}75 \cdot 255 = 159{,}375$, que se redondea a 159,38.
- **Un píxel de un piso cubre 8 texeles en $x$ y 2 en $y$. ¿Qué LOD calcula el filtro isotrópico y cuál el anisotrópico con tope 16?**
  Respuesta: El isotrópico usa el máximo: $\log_2 8 = 3$. El anisotrópico toma $n = \lceil 8/2 \rceil = 4$ muestras a lo largo del eje de 8 texeles, cada una con $\lambda = \log_2(8/4) = 1$: nivel 1, que desborda mucho menos.
- **¿Por qué se hace el promedio de los *mipmaps* en espacio lineal y no sobre los valores sRGB?**
  Respuesta: Porque la luz se suma en lineal (capítulo 5): el promedio de casillas sRGB 230 y 60 es 145 en los números, pero el de la luz que de verdad llega al ojo es lineal y se codifica como 173; sobre los números el piso lejano se vería demasiado oscuro.
- **¿Qué dirección $\mathbf{d} = (0; 0; 1)$ da en un mapa cúbico?**
  Respuesta: El eje mayor es $+z$: cara 4 ($+z$), con $(sc, tc) = (0, 0)$ y por tanto $(u, v) = (0{,}5; 0{,}5)$, el centro de esa cara.
- **¿Por qué un mapa de normales no cambia la silueta de un objeto?**
  Respuesta: Porque no mueve ningún vértice: solo cambia la normal que se usa en el cálculo de la luz; el borde sigue siendo el de la malla. Para cambiar la silueta se necesita desplazamiento real.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo guarda BC7 un bloque de 4 × 4 texeles en solo 16 bytes, y qué se pierde en el camino?
   Pista: busca «BC7 block compression endpoints indices».
2. ¿Qué son las texturas virtuales o *sparse textures* y qué problema resuelven para mundos con terrenos gigantes?
   Pista: busca «sparse virtual texturing megatexture».
3. ¿Qué es el mapeo de paralaje (*parallax mapping*) y en qué se diferencia del mapa de normales y del de desplazamiento?
4. ¿Qué es el **filtrado EWA** (*elliptical weighted average*) y cómo se compara con el filtrado anisotrópico de la GPU?
5. ¿Cómo se calcula la tangente de cada vértice a partir de los UV de la malla, y qué es el estándar MikkTSpace?
   Pista: busca «MikkTSpace tangent space».

## Para saber más

### Para saber más

- [Mipmap, en Wikipedia](https://en.wikipedia.org/wiki/Mipmap) · el origen de los mipmaps (Lance Williams, 1983) y sus variantes, en inglés
- [WebGL2 Fundamentals: texturas](https://webgl2fundamentals.org/webgl/lessons/webgl-3d-textures.html) · cómo se suben y se filtran las texturas en WebGL, con ejemplos, en inglés
- [Extensión EXT_texture_filter_anisotropic](https://registry.khronos.org/OpenGL/extensions/EXT/EXT_texture_filter_anisotropic.txt) · la especificación de Khronos del filtrado anisotrópico, en inglés
- [Physically Based Rendering](https://www.pbr-book.org/) · el libro de Pharr, Jakob y Humphreys, con un capítulo de texturas y de filtrado, en inglés

---

# *Shaders* en WebGL

*Hasta aquí el renderizador era un programa de JavaScript que recorría triángulos y píxeles uno por uno, y por eso 320 × 240 ya pedía paciencia. Este capítulo pasa la escena a la GPU (el procesador gráfico, *graphics processing unit*), que hace lo mismo con miles de píxeles a la vez, y lo hace con dos programas pequeños que escribe quien dibuja: un *shader* de vértices que aplica las matrices del capítulo 3 y un *shader* de fragmentos que calcula el Blinn-Phong del capítulo 6 y lee la textura del capítulo 7. El capítulo recorre WebGL 2 (la interfaz de la web para dibujar con la GPU) desde el contexto hasta la llamada de dibujo, escribe los dos *shaders* en GLSL con los mismos nombres y las mismas matrices del renderizador, y termina con la herramienta que más se usa en la GPU, que es pintar un valor como color para poder verlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html.

El material de Computación está en proceso de curado: puede tener errores.

## Del *pipeline* fijo al programable: por qué existen los *shaders*

> **Imagínalo así.** Una línea de ensamblaje con estaciones soldadas al piso: una pinta, otra pule, otra pone el sello, y la única perilla que tiene el operario es el color de la pintura. Si el cliente pide un acabado nuevo, hay que construir otra fábrica. Una línea con estaciones **programables** tiene las mismas cintas y la misma disposición, pero en dos estaciones el operario recibe una hoja de instrucciones que puede cambiar. La hoja es el *shader*, y las dos estaciones que se programan son las que tratan a cada vértice y a cada fragmento.

El capítulo 1 describió el *pipeline* gráfico: vértices, ensamblado, rasterizado, fragmentos y salida. Las primeras GPU lo traían **fijo** (*fixed-function pipeline*). La GeForce 256 (NVIDIA, 1999) hacía en hardware la transformación y la iluminación de los vértices, pero con una fórmula de iluminación única, la de Blinn-Phong por vértice con unos pocos parámetros: se podía mover la luz, no cambiar la fórmula. Quien quería un efecto distinto, como el agua, el metal pulido o el relieve del capítulo 7, lo hacía en la CPU (el procesador principal, *central processing unit*) o no lo hacía.

La salida fue dejar de fijar las fórmulas. La GeForce 3 (2001) y Direct3D 8 (2000) trajeron los primeros **programas de sombreado** (*shaders*) de vértices y de píxeles; OpenGL 2.0 (2004) incorporó GLSL (*OpenGL Shading Language*), su lenguaje de *shaders*. La palabra viene de RenderMan, el sistema de Pixar, cuyo lenguaje de sombreado describieron Hanrahan y Lawson en 1990. Hoy el *pipeline* de las GPU de escritorio y de celular es **programable**: las fórmulas las escribe el programador, y la GPU solo las ejecuta, muchas veces y en paralelo.

**WebGL** (*Web Graphics Library*) es la interfaz de la web para esta GPU. WebGL 1.0 (Khronos, 2011) es OpenGL ES 2.0 expuesto a JavaScript a través del elemento `canvas`, y funciona sin instalar nada. **WebGL 2** (OpenGL ES 3.0) llegó a Chrome y Firefox a comienzos de 2017 y a Safari en 2021; es el que usa el curso, con GLSL ES 3.00. Quien lo programa escribe dos lenguajes a la vez: JavaScript para el lado de la CPU, que prepara los datos y manda las órdenes, y GLSL para el lado de la GPU.

*Diagrama: **Del *pipeline* fijo al programable.** Dos cadenas con las mismas siete etapas. Arriba, el *pipeline* fijo de 1999: transformación e iluminación de vértices en hardware, ensamblado, rasterizado, texturizado y mezcla fijos, y operaciones de salida; cada caja se configura con perillas, ninguna se programa. Abajo, el programable: el *shader* de vértices y el *shader* de fragmentos son las dos cajas que escribe el programador (en color); el ensamblado, el recorte, la división por *w*, el *viewport* (el paso de coordenadas normalizadas a píxeles de la ventana), el rasterizado y las pruebas de profundidad y mezcla siguen fijos pero configurables. Al pie, la correspondencia con el curso: el *shader* de vértices es `transformarVertice` de los capítulos 2 y 3; el de fragmentos, `sombrearBlinnPhong` y `muestrear` de los capítulos 6 y 7.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-diagrama-1))

Dos etapas se programan, y entre ellas hay etapas que no. El **vértice** y el **fragmento** son las dos unidades de trabajo. Un **fragmento** (*fragment*) es lo que el rasterizado produce para cada píxel que un triángulo cubre: lleva sus atributos interpolados y todavía no es un píxel, porque puede perder la prueba de profundidad contra otro. Lo que está entre los dos *shaders* sigue siendo el de siempre: el recorte, la división por $w$, el *viewport* (capítulo 3) y el rasterizado con las baricéntricas y la corrección de perspectiva (capítulo 4).

La idea que sostiene todo el capítulo: un *shader* es una **función pura** que la GPU ejecuta en paralelo, una vez por vértice o una vez por fragmento. Recibe sus entradas, devuelve sus salidas y no puede leer lo que calculan sus vecinos ni escribir en memoria compartida (la excepción son las derivadas `dFdx` y `dFdy` del capítulo 7, que la GPU obtiene comparando los fragmentos de un cuadrito de $2 \times 2$). Esa limitación es la que permite ejecutarla miles de veces a la vez sin coordinación, en los multiprocesadores que describe el capítulo [GPU por dentro](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html) de Computación paralela y GPU. WebGL 2 no ofrece *shaders* de cómputo ni de geometría; de esos habla el [capítulo 9](https://aaramirez.github.io/computacion-grafica/09-webgpu.html).

## WebGL 2: contexto, *buffers*, atributos y *uniforms*

> **Imagínalo así.** Un restaurante grande: la cocina es la GPU y la oficina de pedidos es JavaScript. Hay dos tipos de información. La **lista de ingredientes** de cada plato, distinta para cada uno, se lleva a la cocina una vez y se deja en la despensa: son los *buffers* de vértices. Las **instrucciones del día**, las mismas para todos los platos del turno («poca sal hoy»), se pegan en la pared de la cocina: son los *uniforms*. Y cada plato recibe su ración de ingredientes de la despensa y las instrucciones de la pared: son los atributos y los *uniforms* que ve un *shader*.

Lo primero es el **contexto** (*context*): el objeto `gl` que representa a la GPU para un `canvas`. Si el navegador no tiene WebGL 2, `getContext` devuelve `null` y el programa debe estar preparado, como los laboratorios de este capítulo, que en ese caso dibujan con el renderizador de la CPU.

```
var canvas = document.querySelector("canvas");
var gl = canvas.getContext("webgl2", { antialias: false });
if (!gl) { /* sin WebGL 2: usar el renderizador de la CPU */ }
```

Un *shader* es texto que se compila **en tiempo de ejecución** con el compilador del controlador de la GPU. Hace falta compilar el de vértices, compilar el de fragmentos y **enlazarlos** (*link*) en un **programa**. Los errores son de GLSL y llegan como un texto (el *info log*), que hay que leer: si no, la pantalla queda en blanco sin explicación.

```
function compilar(gl, tipo, fuente) {
  var sh = gl.createShader(tipo);
  gl.shaderSource(sh, fuente);
  gl.compileShader(sh);
  if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) {
    var log = gl.getShaderInfoLog(sh);
    gl.deleteShader(sh);
    throw new Error(log);                       // «ERROR: 0:12: ...»: línea 12 del código del shader
  }
  return sh;
}

function crearPrograma(gl, fuenteVertices, fuenteFragmentos) {
  var vs = compilar(gl, gl.VERTEX_SHADER, fuenteVertices);
  var fs = compilar(gl, gl.FRAGMENT_SHADER, fuenteFragmentos);
  var prog = gl.createProgram();
  gl.attachShader(prog, vs); gl.attachShader(prog, fs);
  gl.bindAttribLocation(prog, 0, "aPosicion");  // el atributo 0 es la posición
  gl.bindAttribLocation(prog, 1, "aNormal");
  gl.bindAttribLocation(prog, 2, "aUV");
  gl.linkProgram(prog);
  gl.deleteShader(vs); gl.deleteShader(fs);     // el programa ya los lleva dentro
  if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) {
    var log = gl.getProgramInfoLog(prog);
    gl.deleteProgram(prog);
    throw new Error(log);
  }
  return prog;
}
```

Los datos de la malla viajan a la GPU en **buffers** (*buffer objects*): bloques de memoria de la GPU que se llenan con `bufferData`. La tetera de `teselarTetera(6)` tiene 1.568 vértices y 2.256 triángulos. Sus posiciones ocupan 1.568 × 3 × 4 = 18.816 bytes; las normales, otro tanto; y sus 6.768 índices de 4 bytes, 27.072: **64.704 bytes, 63,2 KiB**, que se suben una sola vez y se quedan en la GPU. Los **índices** (*index buffer*) cuentan por qué: sin ellos habría que repetir las posiciones de cada triángulo, 6.768 vértices en vez de 1.568, y el *shader* de vértices correría 4,3 veces más veces.

Cada vértice tiene varios **atributos** (*attributes*): posición, normal, UV (coordenadas de textura). Para que la GPU sepa cómo leer el *buffer*, se declara su forma con `vertexAttribPointer`: cuántos componentes, de qué tipo, con qué separación. Todo ese conjunto de declaraciones se guarda en un **objeto de arreglo de vértices** (*vertex array object*, VAO), que luego se activa de un golpe.

```
// Sube una malla a la GPU. Devuelve su VAO y cuántos índices tiene.
function subirMalla(gl, posiciones, normales, uvs, indices) {
  var vao = gl.createVertexArray();
  gl.bindVertexArray(vao);
  function atributo(ubicacion, datos, componentes) {
    var b = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, b);
    gl.bufferData(gl.ARRAY_BUFFER, datos, gl.STATIC_DRAW);
    gl.enableVertexAttribArray(ubicacion);
    gl.vertexAttribPointer(ubicacion, componentes, gl.FLOAT, false, 0, 0);
  }
  atributo(0, posiciones, 3);
  atributo(1, normales, 3);
  if (uvs) atributo(2, uvs, 2); else gl.vertexAttrib2f(2, 0, 0);   // sin UV: un valor constante
  var ib = gl.createBuffer();
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ib);
  gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, indices, gl.STATIC_DRAW);
  gl.bindVertexArray(null);
  return { vao: vao, cantidad: indices.length };
}
```

Tres tipos de variables conectan el JavaScript con el *shader*, y es lo que más cuesta entender al empezar:

- **Atributo** (`in` en el *shader* de vértices): un dato **por vértice**, que viene de un *buffer*. Cada ejecución del *shader* de vértices ve los de su vértice: `aPosicion`, `aNormal`, `aUV`.
- ***Uniform***: un dato **por llamada de dibujo**, el mismo para todos los vértices y todos los fragmentos de esa llamada. Las matrices, la luz y el ojo son *uniforms*: `uModelo`, `uVista`, `uProyeccion`, `uMatrizNormal`, `uLuz`, `uOjo`. Se fijan desde JavaScript con `gl.uniform...`.
- ***Varying*** (en español, «valor interpolado»; `out` del *shader* de vértices y `in` del de fragmentos): un valor que el *shader* de vértices calcula en cada vértice y que el rasterizador **interpola** dentro del triángulo con las baricéntricas y la corrección de perspectiva del capítulo 4. Los fragmentos reciben el valor ya interpolado: aquí `vPosicion`, `vNormal`, `vUV`.

Las matrices del renderizador (`mat.js`) viajan sin cambios: están guardadas por columnas y con vectores columna, que es lo que WebGL espera. `gl.uniformMatrix4fv(ubicacion, false, matriz)` recibe directamente la `Float32Array` de 16 números; el `false` es el «no transponer», y en WebGL es obligatorio.

*Diagrama: **Del JavaScript a la pantalla: preparar y dibujar.** Participantes: el JavaScript de la página, el estado de WebGL (el objeto `gl`) y la GPU. Preparación, una sola vez: ① `getContext("webgl2")`; ② `compilar` y `crearPrograma`, con el registro de errores a la vista; ③ `subirMalla`: `bufferData` mueve 63,2 KiB a la GPU y el VAO recuerda cómo leerlos; ④ la textura del piso, con `generateMipmap`. Por cada cuadro: ⑤ `useProgram`, los *uniforms* y la textura; ⑥ `bindVertexArray` y `drawElements`: nace la llamada de dibujo; ⑦ la GPU ejecuta el *shader* de vértices 1.568 veces, ensambla 2.256 triángulos, rasteriza, ejecuta el de fragmentos una vez por fragmento y aplica la prueba de profundidad; ⑧ el resultado queda en el *canvas*. A la derecha, qué se hace una vez y qué cada cuadro.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-diagrama-2))

## El *shader* de vértices: las matrices del capítulo 3 en GLSL

El primer programa es el de vértices. Hace con cada vértice lo que `transformarVertice` hacía en JavaScript. **GLSL** se parece a C con tipos de vectores y matrices integrados: `vec3`, `vec4`, `mat4`, y operadores que ya entienden de álgebra (`mat4 * vec4` es el producto de matriz por vector). Las operaciones de los capítulos 2 y 3 son una línea cada una.

```
#version 300 es
// Se ejecuta una vez por vértice (1.568 veces para la tetera).
in vec3 aPosicion;           // atributos: distintos en cada vértice
in vec3 aNormal;
in vec2 aUV;

uniform mat4 uModelo;        // uniforms: iguales para toda la llamada de dibujo
uniform mat4 uVista;
uniform mat4 uProyeccion;
uniform mat4 uMatrizNormal;  // (M⁻¹)ᵀ, la de la sección de normales del capítulo 2

out vec3 vPosicion;          // salidas: el rasterizador las interpola
out vec3 vNormal;
out vec2 vUV;

void main() {
  vec4 mundo = uModelo * vec4(aPosicion, 1.0);
  vPosicion = mundo.xyz;
  vNormal = mat3(uMatrizNormal) * aNormal;
  vUV = aUV;
  gl_Position = uProyeccion * uVista * mundo;    // coordenadas de recorte: P · V · M · p
}
```

La primera línea, `#version 300 es`, es obligatoria y debe ir en la primera línea del texto. `gl_Position` es la salida especial del *shader* de vértices: las **coordenadas de recorte** del capítulo 3. Todo lo que va después, el recorte, la división por $w$ y el *viewport*, lo hace el hardware. Es la cadena $P \cdot V \cdot M \cdot p$ del capítulo 3, con el orden de multiplicación igual y los mismos números.

Con la punta del pico, que es el vértice que se sigue desde el capítulo 1, el *shader* recibe `aPosicion` $= (3{,}525; 2{,}494; 0{,}250)$. La primera línea con `uModelo` (la rotación de 30° alrededor de $y$) da `vPosicion` $= (3{,}178; 2{,}494; -1{,}546)$. La matriz de vista lo lleva a $(3{,}178; 1{,}371; -10{,}564)$ y la de proyección, a `gl_Position` $= (5{,}754; 3{,}311; 9{,}768; 10{,}564)$. De ahí en adelante no es asunto del programador: la GPU divide entre $w = 10{,}564$ para obtener el NDC (coordenadas normalizadas de dispositivo, *normalized device coordinates*) $(0{,}5446; 0{,}3134; 0{,}9246)$ y lo lleva al píxel $(247, 82)$ de 320 × 240.

*Diagrama: **Atributos, *uniforms* y *varyings*.** A la izquierda, tres cuadros de datos: el *buffer* de la malla con sus 1.568 vértices (posición, normal, UV), que son los atributos y cambian en cada ejecución; y los *uniforms* de la llamada (`uModelo`, `uVista`, `uProyeccion`, `uMatrizNormal`, `uLuz`, `uOjo`), que no cambian. En el centro, el *shader* de vértices ejecutado 1.568 veces, una por vértice, y sus salidas `vPosicion`, `vNormal` y `vUV`, más `gl_Position`. A la derecha, el rasterizador convierte los tres vértices de un triángulo en fragmentos e interpola las salidas con las baricéntricas $(\lambda_0, \lambda_1, \lambda_2)$; y el *shader* de fragmentos se ejecuta una vez por fragmento y recibe esos valores como entradas.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-diagrama-3))

Una nota sobre las normales: `matrizNormal` de `mat.js` calcula $(M^{-1})^T$ en JavaScript, una sola vez por llamada de dibujo, en vez de invertir una matriz dentro del *shader* para cada uno de los 1.568 vértices. En el *shader*, `mat3(uMatrizNormal)` toma el bloque de $3 \times 3$ de arriba a la izquierda, porque la traslación no afecta a las normales (capítulo 2).

## El *shader* de fragmentos: Blinn-Phong y texturas en la GPU

El segundo programa corre una vez por fragmento, con las salidas del primero ya interpoladas. Aquí vive el sombreado del capítulo 6 y la textura del capítulo 7. Las entradas son `vPosicion`, `vNormal` y `vUV`; los *uniforms*, la luz, el ojo y el material. La salida es el color del fragmento.

```
#version 300 es
precision highp float;       // en los fragmentos hay que declarar la precisión de los float
in vec3 vPosicion;
in vec3 vNormal;
in vec2 vUV;

uniform vec3 uLuz;           // (5; 8; 6)
uniform vec3 uOjo;           // (0; 4; 9)
uniform vec3 uKd;            // color difuso en lineal: #D9773B = (0,6939; 0,1845; 0,0437)
uniform float uKs;           // especular: 0,5 para la tetera
uniform float uBrillo;       // exponente de Blinn-Phong: 128
uniform bool uUsarTextura;   // el piso usa la textura; la tetera, su color
uniform sampler2D uTextura;
uniform int uDepurar;        // 0: color final; los demás, valores pintados como colores
out vec4 color;

vec3 aSrgb(vec3 c) {         // lineal -> sRGB (capítulo 5)
  c = clamp(c, 0.0, 1.0);
  return mix(c * 12.92, 1.055 * pow(c, vec3(1.0 / 2.4)) - 0.055, step(0.0031308, c));
}

void main() {
  vec3 n = normalize(vNormal);                      // la interpolación la acorta: se renormaliza
  if (!gl_FrontFacing) n = -n;                      // la tetera se dibuja por las dos caras
  vec3 l = normalize(uLuz - vPosicion);
  vec3 v = normalize(uOjo - vPosicion);
  vec3 h = normalize(l + v);                        // el vector intermedio de Blinn
  vec3 kd = uUsarTextura ? texture(uTextura, vUV).rgb : uKd;   // la textura sRGB sale ya en lineal
  float nl = max(dot(n, l), 0.0);
  float nh = nl > 0.0 ? pow(max(dot(n, h), 0.0), uBrillo) : 0.0;
  vec3 lineal = 0.1 * kd + kd * nl + uKs * nh;      // ambiente + difuso + especular

  if (uDepurar == 1) { color = vec4(n * 0.5 + 0.5, 1.0); return; }          // la normal como color
  if (uDepurar == 2) { color = vec4(fract(vUV), 0.0, 1.0); return; }        // las UV como color
  if (uDepurar == 3) { color = vec4(vec3(nl), 1.0); return; }               // solo N · L
  if (uDepurar == 4) { color = vec4(vec3(1.0 / gl_FragCoord.w / 30.0), 1.0); return; }   // profundidad / 30
  color = vec4(aSrgb(lineal), 1.0);                 // al final se codifica para la pantalla
}
```

Es el mismo cálculo de `sombrearBlinnPhong(p, n, v, luz, material)`, línea por línea, con los mismos números: $0{,}1 \cdot k_d + k_d (N \cdot L) + 0{,}5 (N \cdot H)^{128}$. Lo único nuevo es de dónde salen las cosas. `vNormal` llegó interpolada: es el sombreado **de Phong** del capítulo 6, donde la luz se calcula por fragmento. `gl_FrontFacing` es una variable que la GPU llena: dice si el triángulo se ve por su cara frontal (antihoraria), y permite invertir la normal en las caras de adentro, como el interior del pico. `texture(uTextura, vUV)` es la unidad de textura del capítulo 7 en una sola instrucción: elige el nivel de *mipmap* con las derivadas de `vUV` entre fragmentos vecinos, mezcla los niveles y, si se activó, aplica el filtrado anisotrópico.

Y el color de salida se codifica para la pantalla con `aSrgb` **al final**, como pide el capítulo 5: la luz se suma en lineal. La textura se sube en formato `SRGB8_ALPHA8` y la GPU la convierte a lineal **antes** de filtrar, así que los *mipmaps* y el bilineal promedian luz y no números, como en el capítulo 7.

La textura se prepara una vez, en JavaScript. El ajedrez de 256 × 256 es el del capítulo 7: casillas de 128 texeles, de sRGB 230 y 60.

```
function crearTexturaAjedrez(gl) {
  var tam = 256, lado = 128, bytes = new Uint8Array(tam * tam * 4);
  for (var j = 0; j < tam; j++) for (var i = 0; i < tam; i++) {
    var c = ((Math.floor(i / lado) + Math.floor(j / lado)) % 2) ? 60 : 230;
    bytes.set([c, c, c, 255], (j * tam + i) * 4);
  }
  var t = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, t);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.SRGB8_ALPHA8, tam, tam, 0, gl.RGBA, gl.UNSIGNED_BYTE, bytes);
  gl.generateMipmap(gl.TEXTURE_2D);                  // la pirámide de 9 niveles, hecha por la GPU
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.REPEAT);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.REPEAT);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);   // trilineal
  var ext = gl.getExtension("EXT_texture_filter_anisotropic");
  if (ext) gl.texParameterf(gl.TEXTURE_2D, ext.TEXTURE_MAX_ANISOTROPY_EXT, 16);      // anisotrópico
  return t;
}
```

Los nombres de los parámetros son los del capítulo 7: `LINEAR` es el bilineal, `LINEAR_MIPMAP_LINEAR` es el trilineal y la anisotropía es una extensión que casi todas las GPU ofrecen.

*Diagrama: **El viaje de un vértice, ahora en el *shader*.** La punta del pico, con sus números. Entra `aPosicion` $= (3{,}525; 2{,}494; 0{,}250)$. ① `uModelo * vec4(aPosicion, 1.0)` da `vPosicion` $= (3{,}178; 2{,}494; -1{,}546)$ (mundo). ② `uVista * mundo` da $(3{,}178; 1{,}371; -10{,}564)$ (vista). ③ `uProyeccion * ...` da `gl_Position` $= (5{,}754; 3{,}311; 9{,}768; 10{,}564)$ (recorte). Aquí termina el *shader* de vértices. ④ La GPU divide entre $w = 10{,}564$: NDC $(0{,}5446; 0{,}3134; 0{,}9246)$. ⑤ El *viewport* de 320 × 240 lo lleva al píxel $(247, 82)$. Al lado, qué parte hace el programador (①②③) y cuál el hardware (④⑤).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-diagrama-4))

*Diagrama: **Un fragmento por el *shader* de fragmentos.** Entran los tres valores interpolados (`vPosicion`, `vNormal`, `vUV`) y los *uniforms* (`uLuz`, `uOjo`, `uKd`, `uKs`, `uBrillo`, `uTextura`). ① `n = normalize(vNormal)`, invertida si el triángulo se ve por detrás. ② `l`, `v` y `h = normalize(l + v)`. ③ El color base: la textura en lineal, o `uKd`. ④ `nl = max(dot(n, l), 0)` y `nh = pow(max(dot(n, h), 0), uBrillo)`. ⑤ `lineal = 0,1·kd + kd·nl + uKs·nh`. ⑥ `aSrgb(lineal)` y `color`. Después de la salida, el hardware hace la prueba de profundidad contra el *z-buffer*, mezcla si hay transparencia y escribe el píxel. A la derecha, el caso de la tetera en el centro del brillo: `nl` = 0,9221 y `nh` = 1, para el material de la tetera sale $(1{,}2092; 0{,}6885; 0{,}5447)$ en lineal, que se recorta a sRGB $(255; 216; 195)$.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-diagrama-5))

> **Laboratorio interactivo: Un editor de *shaders* de fragmentos con el resultado en vivo: ondas, ruido y patrones a partir de las coordenadas del píxel**
>
> Elige un ejemplo (ondas, ruido, patrón, o las coordenadas del píxel como color) y pulsa «Ejecutar»: el *shader* de fragmentos del cuadro de texto corre en la GPU una vez por píxel del lienzo. Cambia la frecuencia con el deslizador, que llega al *shader* como el *uniform* `uFrecuencia`, y mueve el tiempo (`uTiempo`) o pulsa «Animar». Edita el código: cambia un número, una constante de color, la función. Rómpelo a propósito y lee el registro de compilación. Con «Ctrl + Intro» también se ejecuta. Si tu navegador no tiene WebGL 2, el laboratorio muestra una versión en JavaScript de cada ejemplo (sin poder ejecutar tus cambios) y lo dice.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-lab-1

## Estado, llamadas de dibujo y por qué agruparlas

> **Imagínalo así.** Un mesero que lleva pedidos a la cocina. Cada viaje cuesta lo mismo, lleve un plato o cinco. Si por cada plato hace un viaje, la cocina espera mientras él camina; si junta los pedidos, la cocina trabaja sin pausas. Y antes de cada viaje, cambiarle al mesero la hoja de instrucciones es más caro que cambiarle el plato.

WebGL es una **máquina de estados** (*state machine*): casi todo lo que se hace con `gl` cambia una variable de un estado global, y las llamadas de dibujo usan el estado que haya en ese momento. `useProgram` elige el programa, `bindVertexArray` la malla, `bindTexture` la textura en la unidad activa, `uniform...` los *uniforms* del programa en uso, `enable(DEPTH_TEST)` la prueba de profundidad. Una **llamada de dibujo** (*draw call*), `drawArrays` o `drawElements`, es la orden que lanza el *pipeline* con todo ese estado. Un cuadro de la escena del curso son dos llamadas, la del piso y la de la tetera.

```
function dibujar(gl, prog, u, vista, proyeccion, escena) {
  gl.viewport(0, 0, 320, 240);
  gl.enable(gl.DEPTH_TEST);
  gl.clearColor(170 / 255, 200 / 255, 235 / 255, 1);
  gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);

  gl.useProgram(prog);
  gl.uniformMatrix4fv(u.uVista, false, vista);              // iguales para las dos llamadas
  gl.uniformMatrix4fv(u.uProyeccion, false, proyeccion);
  gl.uniform3f(u.uLuz, 5, 8, 6);
  gl.uniform3f(u.uOjo, 0, 4, 9);

  // Llamada 1: el piso, con la textura
  gl.uniformMatrix4fv(u.uModelo, false, identidad());
  gl.uniformMatrix4fv(u.uMatrizNormal, false, identidad());
  gl.uniform1i(u.uUsarTextura, 1); gl.uniform1f(u.uKs, 0);
  gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, escena.textura);
  gl.uniform1i(u.uTextura, 0);                              // la textura está en la unidad 0
  gl.bindVertexArray(escena.piso.vao);
  gl.drawElements(gl.TRIANGLES, escena.piso.cantidad, gl.UNSIGNED_INT, 0);

  // Llamada 2: la tetera, con su color y su pose de 30°
  var modelo = rotacionY(rad(30));
  gl.uniformMatrix4fv(u.uModelo, false, modelo);
  gl.uniformMatrix4fv(u.uMatrizNormal, false, matrizNormal(modelo));
  gl.uniform1i(u.uUsarTextura, 0); gl.uniform1f(u.uKs, 0.5); gl.uniform1f(u.uBrillo, 128);
  gl.uniform3f(u.uKd, 0.6939, 0.1845, 0.0437);
  gl.bindVertexArray(escena.tetera.vao);
  gl.drawElements(gl.TRIANGLES, escena.tetera.cantidad, gl.UNSIGNED_INT, 0);
}
```

(`identidad`, `rotacionY`, `rad` y `matrizNormal` son las de `mat.js`; `u` es el objeto con las ubicaciones de los *uniforms*, que se piden una vez con `gl.getUniformLocation(prog, "uModelo")` y compañía.)

¿Por qué importa cuántas llamadas hay? Porque cada una tiene un costo **fijo en la CPU**, aparte de lo que cueste dibujar: el navegador valida el estado, el controlador de la GPU lo traduce y se arma una orden para la cola. Es trabajo del anfitrión, y en WebGL, además, pasa por una capa de validación. La GPU puede dibujar la tetera de 2.256 triángulos en una fracción de milisegundo; si se pide en 2.256 llamadas de un triángulo cada una, la CPU se vuelve el cuello de botella. Un cuadro a 60 por segundo dura 16,7 ms, y esa CPU también tiene que hacer lo demás.

Las reglas que salen de ahí son las de siempre en un motor gráfico:

- **Agrupar la geometría**: una malla grande en una sola llamada, no una por parche; los objetos del mismo material, juntos.
- **Cambiar el estado lo menos posible**: ordenar las llamadas por programa, y dentro del programa, por textura; cada `useProgram` o `bindTexture` de más es un cambio de estado que hay que validar.
- **Instanciar**: para muchas copias de una malla (hojas, partículas), una sola llamada con `drawElementsInstanced`, y el *shader* recibe `gl_InstanceID` para saber cuál copia es.
- **Subir una vez**: los *buffers* con `STATIC_DRAW` y los VAO se crean al cargar, no por cuadro.

*Diagrama: **Estado y llamadas de dibujo.** A la izquierda, el estado de WebGL como un tablero con sus casillas: programa activo, VAO, unidades de textura, *uniforms* del programa, `DEPTH_TEST`, `viewport`. Cada `bind`, `useProgram` o `uniform` mueve una casilla. A la derecha, tres maneras de dibujar la tetera de 2.256 triángulos: **1 llamada** (todo el índice junto), **141 llamadas** de 16 triángulos y **2.256 llamadas** de un triángulo. El número de triángulos es el mismo y lo que crece es el trabajo de la CPU, dibujado como barras de las mismas llamadas; la GPU hace el mismo trabajo de vértices y de fragmentos en los tres casos. Abajo, la regla: agrupar, ordenar por estado e instanciar.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-diagrama-6))

## Depurar en la GPU: pintar valores como colores

Un *shader* no se puede ejecutar paso a paso, ni tiene `console.log`: corre miles de veces a la vez, en otro procesador, y lo único que produce es un color. De ahí sale la técnica más antigua y más útil de los gráficos: **pintar el valor que quieres ver como color**. Si no sabes si las normales están bien, haz que el *shader* devuelva la normal como color. Si no sabes si las UV llegan, devuelve las UV. En el *shader* del capítulo están las cuatro primeras, y se activan con `uDepurar`:

- **La normal.** Sus componentes están en $[-1, 1]$ y un color solo admite $[0, 1]$, así que se codifica igual que en un mapa de normales: `n * 0.5 + 0.5`. Una esfera bien orientada se ve con rojo a la derecha, verde arriba y azul hacia el que mira. Si la normal se ve negra donde debería haber color, está al revés.
- **Las UV.** `vec4(fract(vUV), 0.0, 1.0)`: rojo crece con $u$, verde con $v$, y `fract` hace visible la repetición. En el piso verás diez repeticiones por lado.
- **N · L** como gris: es el término difuso solo. Si está bien, la iluminación defectuosa es del especular o del color.
- **La profundidad**, como gris: `1.0 / gl_FragCoord.w` es la profundidad del fragmento en el eje de la vista (su coordenada $w$ de recorte), no la distancia en línea recta al ojo, y se divide entre algo que la acote a $[0, 1]$.

Algunas reglas de la técnica: acotar siempre el valor a $[0, 1]$ (lo demás se recorta sin avisar); mostrar **una** cosa a la vez; usar `step` o `smoothstep` para convertir una condición («¿es mayor que 1?») en blanco y negro; y recordar que la salida de depuración no debe pasar por `aSrgb`, porque lo que se busca es ver el número, no la luz. Otras herramientas completan el cuadro. `gl.getError()` devuelve la primera orden mal formada desde la última vez que se consultó. `gl.readPixels` trae de vuelta un píxel concreto para compararlo con el que debería salir (el laboratorio lo usa para medir la diferencia con la CPU). Y las herramientas que capturan un cuadro completo, como **Spector.js**, que la práctica de más abajo usa, muestran cada llamada de dibujo con su estado.

> **Laboratorio interactivo: La tetera del curso en WebGL: edita el *shader* de vértices y el de fragmentos y compara con el renderizador propio**
>
> A la izquierda, la escena del curso (la tetera con el material de la página y el piso de ajedrez) dibujada por WebGL 2 con los dos *shaders* del capítulo, que puedes editar; a la derecha, la misma escena dibujada por el renderizador de la CPU. La lectura da la diferencia media entre las dos imágenes: con los *shaders* originales es de menos de 1 a unas pocas unidades de 255, y se debe a las 8 bits de la textura, al filtrado anisotrópico y al redondeo de cada GPU. Elige las vistas de depuración (la normal, las UV, N · L, la profundidad) y mira los valores como colores. Cambia el filtrado del piso. Edita el *shader* de fragmentos, por ejemplo cambia `0.1 * kd` por `0.5 * kd`, y pulsa «Ejecutar»: la diferencia con la CPU crece, porque la CPU sigue con la fórmula original. Provoca un error de compilación (borra un punto y coma) y lee el registro. Cambia el número de llamadas de dibujo de la tetera y mira el tiempo que tarda la CPU en pedirlas. Si tu navegador no tiene WebGL 2, el laboratorio dibuja solo la imagen de la CPU y lo dice.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html#08-lab-2

### Práctica (en el navegador): Captura un cuadro de WebGL con Spector.js y lee cada llamada de dibujo

Spector.js es una extensión gratuita de código abierto (del equipo de Babylon.js) para Chrome y Firefox. Instálala solo si te sientes cómodo con extensiones; no necesita cuenta y solo observa la página que tú le indicas.

1. Instala la extensión desde la [Chrome Web Store](https://chromewebstore.google.com/detail/spectorjs/denbgaamihkadbghdceggmchnflmhpmk) (en Firefox, desde [addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/addon/spector-js/)). La página del proyecto es [spector.babylonjs.com](https://spector.babylonjs.com/).
2. En el laboratorio «La tetera del curso en WebGL» de esta página, marca la casilla «Redibujar continuamente (para capturar con Spector.js)». Spector captura el siguiente cuadro que la página dibuja, y por eso hace falta que dibuje cuadros.
3. Pulsa el ícono de Spector en la barra del navegador y elige «Record» (o «Capture»). Si te pide elegir un `canvas`, elige el del laboratorio. Se abre un panel con el cuadro capturado.
4. Recorre la lista de comandos. Busca los `drawElements`: debe haber dos, el del piso y el de la tetera. Pulsa uno y mira la información: el programa con el código de sus *shaders*, los *uniforms* y las texturas, y el estado en ese momento.
5. En el laboratorio, cambia las llamadas de dibujo de la tetera a «141» y repite la captura. Para otra comparación, abre el [ejemplo de la tetera de three.js](https://threejs.org/examples/webgl_geometry_teapot.html) y captura un cuadro suyo.

**Qué observar:** la lista de llamadas de dibujo (dos en el laboratorio con la opción de una llamada para la tetera, y 142 con la de 141), los *shaders* de cada una, con el texto que escribiste, y el estado de la GPU en cada paso: el programa en uso, la textura en la unidad 0, el `DEPTH_TEST` activo y los *uniforms* con sus valores (compara `uLuz` y `uBrillo` con el capítulo). Verás también las llamadas de preparación, como `bufferData` y `texImage2D`, si capturas un cuadro justo después de cargar. Según la versión de la extensión, los paneles tienen nombres algo distintos.

### Práctica (en el navegador): Provoca un error de *shader* y lee su registro en la consola

Un cuaderno en blanco del navegador y las herramientas de desarrollo bastan. El código crea un `canvas` que no se muestra, compila un *shader* con un error a propósito y no toca nada de tu equipo.

1. Abre una pestaña nueva con la dirección `about:blank`.
2. Abre las herramientas de desarrollo (F12 en Windows y Linux; Opción + Comando + I en macOS) y entra a la pestaña «Console» (Consola).
3. Pega este código y pulsa Intro. Chrome y Firefox, la primera vez, piden escribir `allow pasting` en la consola y pulsar Intro antes de aceptar texto pegado:

```
var gl = document.createElement("canvas").getContext("webgl2");
var sh = gl.createShader(gl.FRAGMENT_SHADER);
gl.shaderSource(sh, "#version 300 es\nprecision highp float;\nout vec4 color;\nvoid main() {\n  color = vec4(1.0, 0.5, 0.0)\n}\n");
gl.compileShader(sh);
console.log(gl.getShaderParameter(sh, gl.COMPILE_STATUS), gl.getShaderInfoLog(sh));
```

4. Corrige el error (le falta un componente al `vec4` y un punto y coma) y vuelve a pegar. Cambia `vec4(1.0, 0.5, 0.0)` por `vec4(1.0, 0.5, 0.0, 1.0);` y comprueba que la primera salida pasa a `true`.

**Qué observar:** la primera salida es `false` y el registro de Chrome tiene dos líneas: `ERROR: 0:5: 'constructor' : not enough data provided for construction` (al `vec4` le faltan datos) y `ERROR: 0:6: '}' : syntax error` (falta el punto y coma de la línea anterior). El 5 y el 6 son las líneas del *shader* donde el compilador tropezó (la primera línea del texto es `#version 300 es`). Es el mismo registro que muestra el laboratorio del capítulo cuando rompes un *shader*. El mensaje exacto lo escribe el controlador de tu GPU, así que cambia de un equipo a otro. Si `getContext` devuelve `null`, tu navegador no tiene WebGL 2 y la línea siguiente falla con un error de JavaScript: es la razón de que los laboratorios comprueben el contexto.

## La idea clave

Un ***shader*** es una **función pura** que la GPU ejecuta en paralelo para cada vértice o para cada fragmento. Las dos etapas que se programan son el ***shader* de vértices**, que lleva cada vértice del modelo al espacio de recorte con la cadena $P \cdot V \cdot M \cdot p$ del capítulo 3 (`gl_Position`), y el ***shader* de fragmentos**, que calcula el Blinn-Phong del capítulo 6 y lee la textura del capítulo 7. Los datos llegan por **atributos** (por vértice, de un *buffer* guardado en un VAO), por ***uniforms*** (los mismos para toda la **llamada de dibujo**: las matrices, la luz, el ojo) y por ***varyings*** (calculados por vértice e interpolados por el rasterizador). WebGL 2 es una máquina de estados: cada llamada usa el estado vigente, y cada una cuesta tiempo de CPU, así que conviene agrupar la geometría, ordenar por estado e instanciar. Y como un *shader* no se depura paso a paso, se **pinta como color** el valor que se quiere ver.

## Pruébate

### Pruébate

- **¿Qué viene de un *buffer* y qué viene de un *uniform*: `aNormal`, `uLuz`, `aUV`, `uModelo`?**
  Respuesta: Vienen de *buffers* (atributos, distintos en cada vértice) `aNormal` y `aUV`; son *uniforms* (iguales para toda la llamada) `uLuz` y `uModelo`.
- **¿Por qué la tetera, con 2.256 triángulos, tiene 1.568 vértices y no 6.768 en el *buffer*?**
  Respuesta: Porque los triángulos comparten vértices y se reutilizan con un *buffer* de índices: 2.256 triángulos × 3 = 6.768 referencias a 1.568 vértices. El *shader* de vértices corre 4,3 veces menos.
- **¿Qué hace el hardware después de `gl_Position`? ¿Cuál es el píxel de la punta del pico si `gl_Position` es (5,754; 3,311; 9,768; 10,564)?**
  Respuesta: Divide entre $w$ y aplica el *viewport*. NDC = (0,5446; 0,3134; 0,9246); $x_p = (0{,}5446 + 1)/2 \cdot 320 = 247{,}1$ e $y_p = (1 - 0{,}3134)/2 \cdot 240 = 82{,}4$: el píxel (247, 82).
- **¿Por qué el *shader* de fragmentos convierte a sRGB al final y no antes?**
  Respuesta: Porque la luz se suma en espacio lineal (capítulo 5): el ambiente, el difuso y el especular se suman en lineal y solo el resultado se codifica con `aSrgb`.
- **¿Por qué `n * 0.5 + 0.5` para pintar una normal como color?**
  Respuesta: Los componentes de la normal van de −1 a 1 y un color solo admite de 0 a 1: la transformación lineal $(n + 1)/2$ los lleva al rango de los colores; una normal (0, 0, 1) sale (0,5; 0,5; 1).
- **Si la tetera se dibuja en 2.256 llamadas de un triángulo, ¿qué cambia con respecto a una sola llamada?**
  Respuesta: La GPU hace el mismo trabajo de vértices y de fragmentos, pero la CPU paga 2.256 veces el costo fijo de validar y enviar una llamada. En un cuadro de 16,7 ms, esa CPU es el cuello de botella.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los objetos de *buffer* uniformes (*uniform buffer objects*) de WebGL 2 y qué problema resuelven frente a fijar los *uniforms* uno por uno?
   Pista: busca «WebGL2 uniform buffer objects».
2. ¿Qué es la **retroalimentación de transformación** (*transform feedback*) y por qué permite calcular partículas en la GPU en WebGL 2?
   Pista: busca «WebGL2 transform feedback particles».
3. ¿Qué es el *overdraw* y cómo lo reduce la prueba de profundidad temprana (*early-Z*)?
4. ¿Cómo traduce ANGLE las llamadas de WebGL a Direct3D, Metal o Vulkan según el sistema?
   Pista: busca «ANGLE WebGL Direct3D».
5. ¿Qué precisión tienen los tipos `lowp`, `mediump` y `highp` en GLSL ES y por qué en los celulares a veces se nota la diferencia?

## Para saber más

### Para saber más

- [WebGL2 Fundamentals](https://webgl2fundamentals.org/) · tutoriales paso a paso de WebGL 2, desde el primer triángulo hasta la iluminación, en inglés
- [El libro de los shaders](https://thebookofshaders.com/) · una introducción amable a los shaders de fragmentos, con editor en vivo, en varios idiomas incluido el español
- [Especificación de WebGL 2.0](https://registry.khronos.org/webgl/specs/latest/2.0/) · el estándar de Khronos, en inglés
- [Especificación de OpenGL ES 3.0 (con GLSL ES 3.00)](https://registry.khronos.org/OpenGL/specs/es/3.0/GLSL_ES_Specification_3.00.pdf) · el lenguaje de los shaders de este capítulo, en inglés
- [Spector.js](https://spector.babylonjs.com/) · la herramienta de la práctica para capturar y mirar un cuadro de WebGL, en inglés
- [Buenas prácticas de WebGL, en MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) · cómo reducir el costo de las llamadas y de los cambios de estado, en inglés

---

# WebGPU y el *pipeline* moderno

*El capítulo anterior pasó la escena del curso a WebGL 2, una API que funciona como una máquina de estados: cada llamada cambia algo y el controlador adivina el resto. Este capítulo la pasa a WebGPU, la API nueva de la web, donde el estado entero se declara por adelantado en una *pipeline*. Escribe los *shaders* en WGSL (*WebGPU Shading Language*), cambia la matriz de proyección porque la profundidad ahora va de 0 a 1, encadena pasadas de posprocesamiento (desenfoque, *bloom*, corrección de color), separa la geometría de la luz con el sombreado diferido y deja el cómputo de propósito general a Computación paralela y GPU. Todo con respaldo: si tu navegador no tiene WebGPU, el renderizador del curso dibuja lo mismo con el procesador central.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/09-webgpu.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué una API nueva: de OpenGL a Vulkan, Metal y Direct3D 12

> **Imagínalo así.** Un restaurante antiguo funciona con un mesero que recibe cada pedido en voz alta: «ponle sal», «ahora sin cebolla», «mejor al horno». Para cada plato tiene que recordar el estado de la mesa, y la cocina debe comprobar en cada instrucción que todo siga siendo coherente. Un restaurante moderno recibe la comanda completa y escrita antes de encender el fuego: plato, guarniciones, punto de cocción. Se revisa una vez y se cocina sin interrupciones. OpenGL es el primero; WebGPU es el segundo.

**OpenGL** (*Open Graphics Library*, una API: *Application Programming Interface*, interfaz de programación) nació en 1992 en Silicon Graphics, cuando una tarjeta gráfica era un circuito casi fijo que se configuraba con interruptores: activar la iluminación, elegir la mezcla, enlazar una textura. La API quedó como una **máquina de estados** (*state machine*): cada llamada cambia una variable global y el siguiente dibujo usa lo que haya quedado. Es cómoda para empezar, y el capítulo 8 la usó mediante WebGL 2. Pero tiene un costo escondido: como el controlador (*driver*) no sabe de antemano qué combinación de estados vas a usar, tiene que validarla y, a veces, compilar o recompilar código en pleno dibujo. El tiempo de CPU (procesador central, *Central Processing Unit*) de esas decisiones es difícil de predecir, y una sola hebra de la aplicación es la que habla con la GPU (procesador gráfico, *Graphics Processing Unit*).

Entre 2013 y 2016 llegó una generación de APIs que le dio la vuelta: **Mantle** (AMD, 2013), **Metal** (Apple, 2014), **Direct3D 12** (Microsoft, 2015) y **Vulkan** (Khronos, 1.0 en 2016). Comparten tres ideas: el estado completo se declara en un objeto inmutable creado de antemano; la validación pasa al crearlo y no en cada dibujo; y las órdenes se graban en **búferes de comandos** (*command buffers*) que se envían a una cola, desde varias hebras si hace falta. A cambio exigen más código: el programador asume tareas que antes hacía el controlador.

**WebGPU** (*Web Graphics Processing Unit*) es la versión para la web, un estándar del W3C (*World Wide Web Consortium*). No es un puente a una sola de esas APIs: el navegador la traduce a la que haya (Direct3D 12 en Windows, Metal en macOS y iOS, Vulkan en Linux y Android) y la hace segura, porque el código viene de un sitio web desconocido. Chrome la activó por omisión en la versión 113, en 2023. Según [caniuse](https://caniuse.com/webgpu), Safari la trae desde la versión 26 (macOS 26 e iOS 26) y Firefox la activa solo en algunas plataformas (Windows desde la versión 141 y macOS reciente con Apple Silicon desde la 145); puedes ver el estado del tuyo en [webgpureport.org](https://webgpureport.org). Además de dibujar, WebGPU permite **cómputo de propósito general** con los mismos objetos, algo que WebGL nunca tuvo.

*Diagrama: **De OpenGL a WebGPU.** Una línea de tiempo con OpenGL 1.0 (1992), WebGL 1.0 (2011), Mantle (2013), Metal (2014), Direct3D 12 (2015), Vulkan 1.0 (2016), WebGL 2.0 (2017) y WebGPU en Chrome 113 (2023). Abajo, dos cuadros: a la izquierda, OpenGL y WebGL como máquina de estados que el controlador valida en cada dibujo; a la derecha, las APIs modernas, con objetos que se declaran una vez y órdenes que se graban y se envían a una cola.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-1))

## Dispositivo, cola, *pipelines* y grupos de enlace

> **Imagínalo así.** Para encargar una obra a un taller primero hay que elegir el taller (el **adaptador**), abrir una cuenta con él (el **dispositivo**) y usar su ventanilla de pedidos (la **cola**). Los planos de la obra son los **recursos**: los materiales (buffers y texturas), las instrucciones (los *shaders*) y el plan de trabajo completo (la *pipeline*). Una carpeta con los materiales que cada puesto puede tocar es el **grupo de enlace**.

Todo en WebGPU empieza por pedir una GPU. Es asíncrono, porque el navegador puede tener que despertar al controlador, y puede fallar: por eso cada laboratorio de este capítulo lo comprueba y, si no hay GPU, usa el respaldo en la CPU.

```
if (!navigator.gpu) throw new Error("este navegador no tiene WebGPU");
const adaptador = await navigator.gpu.requestAdapter();   // una de las GPU del equipo, o null
if (!adaptador) throw new Error("ninguna GPU disponible");
const dispositivo = await adaptador.requestDevice();       // la conexión con esa GPU
const cola = dispositivo.queue;                            // por aquí se envían las órdenes
const lienzo = document.querySelector("canvas").getContext("webgpu");
const formato = navigator.gpu.getPreferredCanvasFormat();  // "bgra8unorm" o "rgba8unorm"
lienzo.configure({ device: dispositivo, format: formato, alphaMode: "opaque" });
```

*Diagrama: **Los objetos de WebGPU.** Tres columnas. Primera, pedir la GPU: `navigator.gpu`, `requestAdapter` da un adaptador, `requestDevice` da el dispositivo y de él sale la cola. Segunda, los recursos que el dispositivo fabrica: buffers, texturas, módulos de *shader*, grupos de enlace y *pipelines* de render. Tercera, grabar y enviar: un codificador de comandos, una pasada de render con `setPipeline`, `setBindGroup`, `setVertexBuffer` y `drawIndexed`, el `finish` que produce el búfer de comandos y el `queue.submit` que lo ejecuta. Una nota al pie: nada corre al grabar.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-2))

Con el dispositivo se crean los recursos. Un **buffer** (*buffer*) es memoria de la GPU con un uso declarado (vértices, índices, uniformes, almacenamiento); una **textura** (*texture*) es una imagen con un formato. La malla de la tetera del renderizador del curso, que `teselarTetera(6)` devuelve como 1.568 vértices y 2.256 triángulos, sube así:

```
function crearBuffer(datos, uso) {
  const b = dispositivo.createBuffer({ size: (datos.byteLength + 3) & ~3, usage: uso | GPUBufferUsage.COPY_DST });
  dispositivo.queue.writeBuffer(b, 0, datos);   // copia de la CPU a la GPU
  return b;
}
const tet = teselarTetera(6);
const posiciones = crearBuffer(tet.posiciones, GPUBufferUsage.VERTEX);
const normales   = crearBuffer(tet.normales,   GPUBufferUsage.VERTEX);
const indices    = crearBuffer(tet.indices,    GPUBufferUsage.INDEX);   // Uint32Array
```

Las matrices del renderizador (`mul`, `lookAt`, `rotacionY`) ya están guardadas por columnas, que es lo que WGSL espera de una `mat4x4<f32>`: se copian tal cual a un buffer **uniforme**. Un uniforme tiene reglas de alineación (un `vec3` mide 12 bytes pero se alinea a 16, por ejemplo, así que deja un hueco); por eso la estructura del curso usa solo `mat4x4` y `vec4`, que no necesitan relleno:

| Campo del uniforme | Tipo | Bytes | Qué es |
|---|---|---|---|
| `uProyeccion` | `mat4x4<f32>` | 64 | la proyección (con z de 0 a 1, ver abajo) |
| `uVista`, `uModelo` | `mat4x4<f32>` | 64 + 64 | la cámara y la pose de la tetera |
| `uMatrizNormal` | `mat4x4<f32>` | 64 | $(M^{-1})^T$, del capítulo 2 |
| `uLuz`, `uOjo`, `uMat` | `vec4<f32>` | 16 + 16 + 16 | luz (y su intensidad), ojo, y datos del material |

Son los mismos seis nombres del capítulo 8 (`uModelo`, `uVista`, `uProyeccion`, `uMatrizNormal`, `uLuz`, `uOjo`), ahora campos de una estructura en vez de variables sueltas: 304 bytes en total. Es una diferencia de fondo. En WebGL se llamaba a `gl.uniformMatrix4fv` por cada uniforme y el controlador los iba guardando; en WebGPU se arma un bloque y se envía con una sola copia.

Para que un *shader* vea un buffer o una textura hace falta un **grupo de enlace** (*bind group*), una tabla «en la posición 0 de este grupo está este buffer». La forma de esa tabla, sin los recursos concretos, es el **diseño del grupo** (*bind group layout*). Separar el diseño de los datos es lo que permite cambiar de recursos entre dibujos sin tocar la *pipeline*: el piso y la tetera comparten *pipeline* y tienen cada uno su propio grupo, con su propio uniforme.

Por último, la ***pipeline* de render** junta todo lo que no cambia durante una pasada: los módulos de *shader* y sus puntos de entrada, el formato de los buffers de vértices, la topología (listas de triángulos), la prueba de profundidad y el formato de cada salida. Una vez creada es inmutable.

```
const modulo = dispositivo.createShaderModule({ code: codigoWGSL });   // el texto WGSL de la sección siguiente
const pipeline = dispositivo.createRenderPipeline({
  layout: "auto",                                   // el diseño de los grupos se deduce de los shaders
  vertex: { module: modulo, entryPoint: "vs", buffers: [
    { arrayStride: 12, attributes: [{ shaderLocation: 0, offset: 0, format: "float32x3" }] },   // posiciones
    { arrayStride: 12, attributes: [{ shaderLocation: 1, offset: 0, format: "float32x3" }] },   // normales
  ] },
  fragment: { module: modulo, entryPoint: "fs", targets: [{ format: formato }] },   // el formato del lienzo (en el posprocesamiento será "rgba16float")
  primitive: { topology: "triangle-list", cullMode: "none" },   // la tetera se ve por las dos caras
  depthStencil: { format: "depth32float", depthWriteEnabled: true, depthCompare: "less" },
});
```

*Diagrama: **Una pasada de render.** Siete etapas en fila: buffers de vértices e índices (1.568 vértices y 2.258 triángulos con el piso), el *shader* de vértices `@vertex` (la cadena $P \cdot V \cdot M \cdot p$ una vez por vértice), ensamblado con recorte y división por $w$ (z de NDC, las coordenadas de dispositivo normalizadas o *Normalized Device Coordinates*, en [0, 1]), rasterizado (69.380 fragmentos, 1,50 veces los visibles), el *shader* de fragmentos `@fragment` (Blinn-Phong con n = 128), la prueba de profundidad (quedan 46.332 píxeles visibles) y el lienzo de salida (`bgra8unorm` o `rgba8unorm`, según el equipo, a 320 × 240). Las etapas violetas se escriben en WGSL; las blancas las hace el hardware y solo se configuran. Abajo, los seis campos de la *pipeline*: `layout`, `vertex`, `primitive`, `fragment`, `depthStencil` y `multisample`.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-3))

La *pipeline* es el cambio de mentalidad. Es el equivalente de la comanda completa: crearla cuesta (compila los *shaders*, valida combinaciones), pero usarla es casi gratis. Por eso se crean al cargar la página, y para no congelarla existe `createRenderPipelineAsync`.

## WGSL: el lenguaje de *shaders* de WebGPU

> **Imagínalo así.** Un lenguaje de programación para la GPU es como una receta escrita para una cocina donde cada cocinero trabaja en un plato distinto sin hablar con los demás. No hay variables compartidas que cambien por sorpresa ni cocineros que se esperen: cada uno recibe sus ingredientes y devuelve su plato. WGSL (*WebGPU Shading Language*) es esa receta con una sintaxis parecida a Rust: tipos explícitos, `let` para valores que no cambian y `var` para los que sí.

Si escribiste GLSL (*OpenGL Shading Language*) en el capítulo 8, WGSL se parece en la idea y cambia en la sintaxis. Algunas equivalencias: `vec3<f32>` en vez de `vec3`; `fn nombre(x: f32) -> f32` en vez de `float nombre(float x)`; los atributos con `@` (`@vertex`, `@fragment`, `@builtin(position)`, `@location(0)`) en vez de `in`, `out` y `gl_Position`; y `mat4x4<f32>` guardada por columnas, igual que las del renderizador. Es estricto: no convierte entre tipos concretos (un `i32` no pasa solo a `f32`); un literal sin punto, como `1`, se adapta si el contexto pide un decimal. Y el compilador devuelve errores con línea y columna.

El *shader* de la escena del curso, el de Blinn-Phong con una luz que el capítulo 6 escribió en JavaScript, queda así:

```
struct Escena {
  uProyeccion: mat4x4<f32>,
  uVista: mat4x4<f32>,
  uModelo: mat4x4<f32>,
  uMatrizNormal: mat4x4<f32>,
  uLuz: vec4<f32>,      // xyz: posición; w: intensidad
  uOjo: vec4<f32>,
  uMat: vec4<f32>,      // x: 0 tetera, 1 piso; y: coeficiente especular ks
}
@group(0) @binding(0) var<uniform> u: Escena;

struct Salida {
  @builtin(position) pos: vec4<f32>,
  @location(0) mundo: vec3<f32>,
  @location(1) normal: vec3<f32>,
}

@vertex fn vs(@location(0) p: vec3<f32>, @location(1) n: vec3<f32>) -> Salida {
  var o: Salida;
  let m = u.uModelo * vec4<f32>(p, 1.0);
  o.mundo = m.xyz;
  o.normal = (u.uMatrizNormal * vec4<f32>(n, 0.0)).xyz;
  o.pos = u.uProyeccion * u.uVista * m;      // recorte: lo que devuelve el vértice
  return o;
}

@fragment fn fs(e: Salida) -> @location(0) vec4<f32> {
  var n = normalize(e.normal);
  let v = normalize(u.uOjo.xyz - e.mundo);
  if (dot(n, v) < 0.0) { n = -n; }                 // la tetera se ve por las dos caras
  let kd = colorBase(e.mundo);                     // el naranja de la tetera o el ajedrez del piso
  let l = normalize(u.uLuz.xyz - e.mundo);
  let h = normalize(l + v);
  let nl = max(dot(n, l), 0.0);
  var esp = 0.0;
  if (nl > 0.0) { esp = u.uMat.y * pow(max(dot(n, h), 0.0), 128.0); }
  let c = kd * 0.1 + u.uLuz.w * (kd * nl + vec3<f32>(esp));   // en lineal; el sRGB se aplica al final
  return vec4<f32>(c, 1.0);
}
```

Compara con la función `sombrearBlinnPhong` del capítulo 6: es la misma cuenta, con $n = 128$ y ambiente 0,1. El piso usa aquí $k_s = 0{,}1$ (en el capítulo 8 usaba 0), un brillo especular muy leve. La diferencia es dónde corre. Esta función se ejecuta una vez por cada uno de los 69.380 fragmentos que rasteriza el *pipeline* de la escena, y la GPU los reparte entre miles de unidades de cálculo. Cada fragmento no sabe nada de los demás: es la «función pura» que cierra el capítulo.

### La proyección de WebGPU: z de 0 a 1

Hay un cambio que tropieza a casi todos al migrar. En OpenGL y WebGL, tras la división por $w$, la profundidad de NDC va de −1 a 1. En WebGPU, Metal y Direct3D va de **0 a 1**. $x$ e $y$ siguen de −1 a 1, y el origen de la textura del lienzo está arriba a la izquierda, como en la pantalla del renderizador del curso. Si usas la matriz de WebGL, desaparece todo lo que esté entre el plano cercano y la distancia 0,99 (con cerca 0,5), porque cualquier $z < 0$ se recorta.

La corrección es una proyección distinta, que el renderizador gana como `perspectivaWebGPU`. La tercera fila cambia, y las demás no:

$$
z' = \frac{f}{n - f}\, z_{vista} + \frac{f\,n}{n - f}, \qquad w' = -z_{vista}, \qquad z_{NDC} = \frac{z'}{w'}
$$

```
function perspectivaWebGPU(fovy, aspecto, cerca, lejos) {
  var f = 1 / Math.tan(fovy / 2), m = new Float32Array(16);
  m[0] = f / aspecto; m[5] = f;
  m[10] = lejos / (cerca - lejos); m[11] = -1;            // WebGL: (lejos + cerca) / (cerca - lejos)
  m[14] = lejos * cerca / (cerca - lejos);                // WebGL: 2 * lejos * cerca / (cerca - lejos)
  return m;
}
```

Es la matriz de WebGL con $z_{NDC}' = (z_{NDC} + 1)/2$ aplicado a la salida, y eso se puede comprobar con la cámara del curso (cerca 0,5, lejos 50). La tercera fila pasa de $(0, 0, -1{,}0202, -1{,}0101)$ a $(0, 0, -1{,}0101, -0{,}5051)$. La punta del pico, que el capítulo 3 llevó a NDC $(0{,}5446;\ 0{,}3134;\ 0{,}9246)$ y al píxel (247, 82), ahora tiene $z_{NDC} = 0{,}9623$: el mismo punto con otra regla. Y los valores del capítulo 3 de «profundidad [0, 1]» (0,5051 a la distancia 1; 0,9091 a la 5) son justamente los que da esta matriz.

*Diagrama: **La profundidad en dos escalas.** Dos barras con los mismos seis puntos (distancias 0,5; 1; 2; 5; 10 y 50, con cerca 0,5 y lejos 50). En WebGL, $z_{NDC}$ va de −1 a 1: −1,0000; 0,0101; 0,5152; 0,8182; 0,9192; 1,0000. En WebGPU va de 0 a 1: 0,0000; 0,5051; 0,7576; 0,9091; 0,9596; 1,0000. Abajo, las dos matrices de proyección (solo difiere la tercera fila) y la punta del pico: 0,9246 con WebGL y 0,9623 con WebGPU.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-4))

Dos detalles más de la migración. El **sentido de las caras** sigue siendo antihorario para las frontales (`frontFace: "ccw"` es el valor por omisión), y como la tetera se dibuja por ambas caras la *pipeline* usa `cullMode: "none"`. Y en las texturas, la coordenada $v$ crece hacia abajo (origen arriba a la izquierda), la misma convención del capítulo 7. Lo que cambia respecto de WebGL es la subida de imágenes: allí se activaba `UNPACK_FLIP_Y_WEBGL` para voltearlas, y en WebGPU la imagen se copia tal cual.

## Pasadas de render, *render targets* y posprocesamiento

> **Imagínalo así.** Una fotografía de estudio rara vez sale de la cámara lista: pasa por el laboratorio, donde se ajusta la exposición, se afina el color y se agrega un resplandor a las luces. Cada paso toma la imagen del anterior y la entrega al siguiente. El posprocesamiento hace lo mismo con la imagen que la escena acaba de dibujar.

Hasta aquí la escena se dibujó directamente en el lienzo, y la CPU solo enviaba órdenes a la GPU. Pero una **pasada de render** (*render pass*) puede dibujar en cualquier **textura de salida** (*render target*). Eso permite guardar la imagen sin mostrarla y pasarla después por otros *shaders* que la leen. Es lo que hace el **posprocesamiento** (*post-processing*): una cadena de pasadas donde cada una lee una textura y escribe otra.

Hay dos decisiones de diseño. La primera es el formato: la imagen intermedia es HDR (*High Dynamic Range*, alto rango dinámico). La escena calcula la luz en lineal (capítulo 5) y los brillos pasan de 1: el centro del brillo de la tetera, con el material del curso, da $(1{,}209;\ 0{,}689;\ 0{,}545)$. Si se guardara en `rgba8unorm`, todo lo que pase de 1 se recortaría; en `rgba16float` (rojo, verde, azul y alfa, 16 bits decimales cada uno: 8 bytes por píxel, 600 KiB a 320 × 240) se conserva, y para eso la *pipeline* de la escena cambia su salida a `format: "rgba16float"`; y solo la última pasada aplica el **mapeo de tonos** y la codificación sRGB. La segunda decisión es cómo dibujar «toda la pantalla»: un solo triángulo enorme que la cubre, sin buffers, generado a partir del `vertex_index`:

```
@vertex fn vsPantalla(@builtin(vertex_index) i: u32) -> @builtin(position) vec4<f32> {
  var pts = array<vec2<f32>, 3>(vec2<f32>(-1.0, -1.0), vec2<f32>(3.0, -1.0), vec2<f32>(-1.0, 3.0));
  return vec4<f32>(pts[i], 0.0, 1.0);
}
```

Con `rp.draw(3)` el rasterizador recorta el triángulo a la pantalla y el *shader* de fragmentos corre una vez por píxel de la salida. Leer el píxel vecino es `textureLoad` con coordenadas enteras, sin filtrar. Un desenfoque de caja, la media de $2r + 1$ píxeles a lo largo de una dirección, es:

```
@fragment fn fsDesenfoque(@builtin(position) pos: vec4<f32>) -> @location(0) vec4<f32> {
  let dim = vec2<i32>(textureDimensions(entrada));
  let c = vec2<i32>(pos.xy);
  let d = vec2<i32>(i32(p.a.x), i32(p.a.y));        // (1, 0) horizontal o (0, 1) vertical
  let r = i32(p.a.z);
  var suma = vec3<f32>(0.0);
  for (var k = -r; k <= r; k++) {
    suma += textureLoad(entrada, clamp(c + d * k, vec2<i32>(0, 0), dim - vec2<i32>(1, 1)), 0).rgb;
  }
  return vec4<f32>(suma / f32(2 * r + 1), 1.0);
}
```

El desenfoque se hace en dos pasadas, una horizontal y otra vertical: cuesta $2(2r + 1)$ lecturas por píxel en vez de $(2r + 1)^2$ (para $r = 3$, 14 frente a 49). Esa propiedad, que el desenfoque de caja sea **separable**, también es la que usa Computación paralela y GPU con el filtro de la foto.

Los tres efectos del laboratorio son pasadas de este tipo:

- **Desenfoque**: las dos pasadas anteriores sobre toda la imagen.
- ***Bloom*** (resplandor): una pasada de **brillo** deja solo lo que pasa de un umbral, esa imagen se desenfoca (aquí con cuatro pasadas de caja) y se suma a la original multiplicada por una fuerza. Es el halo que rodea a las luces fuertes en un videojuego.
- **Corrección de color**: la pasada final multiplica por $2^{\text{exposición}}$ (cada paso de exposición duplica la luz), cambia la saturación mezclando cada color con su luminancia, aplica el mapeo de tonos (recorte, Reinhard o ACES (*Academy Color Encoding System*), con el ajuste de Narkowicz del capítulo 5) y codifica a sRGB.

Una regla de la GPU explica la alternancia de texturas: una pasada no puede leer y escribir la misma textura. Con los tres efectos, la cadena usa cuatro texturas (S, A, B y C) y diez pasadas.

*Diagrama: **La cadena del laboratorio.** Siete cajas en fila, de la escena al lienzo: la escena a la textura HDR S; desenfoque horizontal de S a A y vertical de A a B; brillo de B a A; cuatro desenfoques de caja entre A y C que terminan en A; suma de B y A (con la fuerza del *bloom*) en C; y la pasada final de C al lienzo con exposición, ACES y sRGB. Abajo, las cinco líneas que graban una pasada, desde `beginRenderPass` hasta `rp.end()`.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-5))

> **Laboratorio interactivo: La escena del curso en WebGPU con un efecto de posprocesamiento que activas y combinas: desenfoque, *bloom* y corrección de color**
>
> Activa uno, dos o los tres efectos con las casillas y mueve sus controles: el radio del desenfoque, el umbral y la fuerza del *bloom* (con el umbral en 0,8 solo el brillo de la tetera supera el corte) y la exposición, la saturación y el mapeo de tonos. La tabla muestra qué pasada lee y escribe cada textura; la lectura cuenta las pasadas, el tiempo y la profundidad de la punta del pico con las dos convenciones. Si tu navegador no tiene WebGPU, el laboratorio dibuja la misma cadena con el renderizador del curso en la CPU y lo dice arriba.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-lab-1

## Sombreado diferido: separar la geometría de la luz

> **Imagínalo así.** Un fotógrafo de bodas tiene dos formas de trabajar con muchos flashes. Puede iluminar cada persona de la foto con todos los flashes, uno por uno, aunque la mitad de las personas queden tapadas por otras. O puede, primero, anotar para cada punto de la imagen quién es y dónde está (posición, orientación, color), y solo después calcular la luz una vez por punto visible. La segunda manera es el **sombreado diferido**.

En el **sombreado directo** (*forward shading*), que es lo que hizo el renderizador hasta aquí, el *shader* de fragmentos calcula la luz de cada fragmento mientras dibuja. Con una luz es barato. Con $L$ luces, cada fragmento recorre las $L$: $69.380 \times L$ evaluaciones en la escena del curso, aunque solo 46.332 píxeles acaben visibles. Hay fragmentos que se calculan y después se pisan, el llamado **sobredibujo** (*overdraw*): aquí 1,50 veces.

El **sombreado diferido** (*deferred shading*) lo parte en dos pasadas:

1. La **pasada de geometría** dibuja la escena y, en vez de un color, guarda en varias texturas a la vez lo que la luz necesitará: posición en el mundo, normal y color de la superficie con su brillo. Se llama **G-buffer** (*geometry buffer*) y es un uso de las **salidas múltiples** (*multiple render targets*) de la pipeline: el `fragment` devuelve una estructura con tres `@location`.
2. La **pasada de luces** dibuja un triángulo que cubre la pantalla y, para cada píxel, lee el G-buffer y recorre la lista de luces. Cada píxel visible se ilumina una sola vez, sin importar cuántos triángulos lo taparon.

```
struct GSal {
  @location(0) pos: vec4<f32>,   // rgba16float: posición en el mundo
  @location(1) nor: vec4<f32>,   // rgba16float: normal
  @location(2) alb: vec4<f32>,   // rgba8unorm: albedo (rgb) y brillo ks (a)
}
@fragment fn fsG(e: Salida) -> GSal {
  var o: GSal;
  o.pos = vec4<f32>(e.mundo, 1.0);                 // w = 1 marca «aquí hay geometría»
  o.nor = vec4<f32>(normalDeCara(e), 0.0);
  o.alb = vec4<f32>(colorBase(e.mundo), u.uMat.y);
  return o;
}
```

*Diagrama: **El sombreado diferido paso a paso.** ① La pasada de geometría dibuja los 2.258 triángulos. ② Escribe el G-buffer, con capturas reales del laboratorio: la posición (codificada como color), la normal (xyz como rgb), el albedo con el ajedrez del piso y la profundidad, que muestra la distancia. ③ La pasada de luces las lee, junto con la lista de luces; ④ recorre las luces para cada píxel visible y ⑤ produce el resultado en `rgba16float`. Pie: 8 + 8 + 4 + 4 = 24 B por píxel, 1,76 MiB a 320 × 240 y 47,46 MiB a Full HD (1.920 × 1.080); la pasada de luces corre una vez por cada uno de los 46.332 píxeles visibles.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-6))

El diferido tiene un precio y no siempre gana. Cuesta **memoria y ancho de banda**: 24 bytes por píxel en el diseño del laboratorio (se podría ahorrar la posición, reconstruyéndola desde la profundidad y la matriz de la cámara). No maneja bien la **transparencia** ni el **suavizado por muestreo múltiple** (*MSAA*, de *multisample anti-aliasing*), porque cada píxel del G-buffer solo guarda una superficie. Y con pocas luces, o cuando la GPU descarta pronto los fragmentos tapados, el directo es igual de rápido: el laboratorio recorre todas las luces por píxel en los dos modos, así que el diferido solo ahorra el sobredibujo (1,50 veces aquí) y los tiempos de las dos maneras pueden quedar cerca. Gana cuando hay **muchas luces** que afectan a pocos píxeles cada una (cada luz con un radio de alcance) y mucho sobredibujo. Por eso lo usan los motores con escenas urbanas llenas de farolas, y por eso los motores modernos mezclan ambos enfoques.

> **Laboratorio interactivo: Sombreado diferido: mira cada búfer intermedio (posición, normal, color) y agrega luces hasta que el rendimiento cae**
>
> Elige qué búfer mirar: el resultado del sombreado diferido, el G-buffer (posición, normal, albedo), la profundidad o el resultado del sombreado directo. Con el deslizador agregas hasta 512 luces puntuales de colores (128 en la CPU), siempre las mismas, además de la luz del curso. La lectura da las evaluaciones de luz de las dos maneras y, con WebGPU, el tiempo medido de cada una; la tabla suma los bytes del G-buffer. Compara los tiempos con 8, 128 y 512 luces: el costo crece con el número de luces, y los dos enfoques se acercan o se separan según tu GPU.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-lab-2

## *Shaders* de cómputo para gráficos (partículas y desenfoque)

> **Imagínalo así.** Hasta ahora todas las pasadas eran de dibujo: la GPU recibe triángulos y produce píxeles. Un *shader* de cómputo es contratar a la misma cuadrilla para una tarea que no dibuja nada: actualizar una lista, mezclar una tabla. El resultado queda en una caja que el siguiente puesto puede usar para dibujar.

Un ***compute shader*** (*shader* de cómputo) es una función WGSL marcada `@compute` que no pertenece al *pipeline* de dibujo: no hay vértices ni fragmentos, sino **invocaciones** agrupadas en grupos de trabajo que lanzas con `dispatchWorkgroups`. Para los gráficos es útil en dos lugares. Uno son las **partículas**: humo, chispas, polvo. Se guardan 100.000 posiciones y velocidades en un buffer de almacenamiento; un *shader* de cómputo las avanza con el paso de tiempo (el integrador de semiimplícito del capítulo 13) y la pasada de render dibuja ese mismo buffer, sin que los datos pasen por la CPU. El otro es el **desenfoque** y los filtros de imagen en general, que pueden ser dos pasadas de cómputo de una textura a otra.

```
struct Particula { pos: vec4<f32>, vel: vec4<f32> }                 // 32 bytes
@group(0) @binding(0) var<storage, read_write> particulas: array<Particula>;
@group(0) @binding(1) var<uniform> dt: vec4<f32>;

@compute @workgroup_size(64)
fn avanzar(@builtin(global_invocation_id) id: vec3<u32>) {
  if (id.x >= arrayLength(&particulas)) { return; }                 // los hilos sobrantes del último grupo no hacen nada
  var p = particulas[id.x];
  p.vel.y = p.vel.y - 9.8 * dt.x;                                   // la gravedad cambia la velocidad…
  p.pos = p.pos + p.vel * dt.x;                                     // …y la velocidad, la posición
  particulas[id.x] = p;
}
// en JavaScript: pasada.dispatchWorkgroups(Math.ceil(100000 / 64));  // 1.563 grupos
```

*Diagrama: **Cómputo y dibujo en un mismo cuadro.** El buffer de 100.000 partículas lo lee y lo escribe una pasada de cómputo con grupos de 64 invocaciones, lanzada con 1.563 grupos; después la pasada de render lee ese mismo buffer para dibujar, sin que los datos vuelvan a la CPU. Abajo, el desenfoque como dos pasadas de cómputo, con grupos de 16 × 16 que cubren 320 × 240 con 300 grupos.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/09-webgpu.html#09-diagrama-7))

Cómo se reparten las invocaciones en grupos y bloques, qué es la memoria compartida y por qué importa que los hilos vecinos lean direcciones vecinas es lo que enseña Computación paralela y GPU. El capítulo [«Programar la GPU: CUDA y WebGPU»](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html) escribe justamente el filtro de desenfoque como *kernel* (la función que ejecuta cada invocación de la GPU) en WGSL y mide el costo de subir y bajar los datos; el [capítulo anterior](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html) abre la GPU por dentro (multiprocesadores, *warps*). Aquí el cómputo solo es una pasada más del cuadro.

### Práctica (en el navegador): Revisa si tu equipo soporta WebGPU y qué GPU usa

No instala nada ni envía datos tuyos. Sirve para saber, antes de los laboratorios, cuál de las dos ramas (GPU o CPU) vas a ver.

1. Abre [webgpureport.org](https://webgpureport.org) en tu navegador. Si la página dice que WebGPU no está disponible, anota el motivo.
2. En Chrome o Edge abre una pestaña nueva y escribe `chrome://gpu` (o `edge://gpu`). Busca la línea «WebGPU» y la de «Graphics Feature Status», y anota qué dice de la aceleración por hardware.
3. Abre las herramientas de desarrollo (F12), la consola, y ejecuta cada línea:

```
navigator.gpu !== undefined
```

```
(await navigator.gpu.requestAdapter()).info
```

```
(await navigator.gpu.requestAdapter()).limits.maxComputeInvocationsPerWorkgroup
```

4. Vuelve a los laboratorios de este capítulo y mira la franja de colores de arriba: verde si usan tu GPU, naranja si usan el respaldo de la CPU.

**Qué observar:** el nombre de la GPU y su fabricante (`info.vendor`, `info.architecture`), los límites del dispositivo (por ejemplo, 256 invocaciones por grupo de trabajo con los valores por omisión) y si la aceleración por hardware está activa. Si tu equipo usa un adaptador de software, la lista dirá «SwiftShader» o «fallback adapter»: WebGPU funciona, pero lenta. Los límites por omisión son conservadores a propósito: el navegador no revela de más tu hardware.

### Práctica (en la terminal): Calcula con Node la matriz de proyección de WebGPU y compárala con la de WebGL

Necesitas Node 18 o más nuevo. Crea una carpeta de trabajo y guarda este programa como `proyecciones.js`.

```
// Compara la profundidad de WebGL ([-1, 1]) y de WebGPU ([0, 1]) para cerca 0,5 y lejos 50.
const cerca = 0.5, lejos = 50;
const zWebGL = (d) => ((lejos + cerca) / (cerca - lejos) * -d + 2 * lejos * cerca / (cerca - lejos)) / d;
const zWebGPU = (d) => (lejos / (cerca - lejos) * -d + lejos * cerca / (cerca - lejos)) / d;
for (const d of [0.5, 1, 2, 5, 10, 50]) {
  console.log(`distancia ${d}: WebGL ${zWebGL(d).toFixed(4)}  WebGPU ${zWebGPU(d).toFixed(4)}  (z + 1) / 2 = ${((zWebGL(d) + 1) / 2).toFixed(4)}`);
}
```

```
node proyecciones.js
```

1. Ejecuta el programa y compara las dos columnas con la figura de la profundidad.
2. Cambia `lejos` a 1000 y vuelve a ejecutarlo.

**Qué observar:** la columna de WebGPU es siempre la de WebGL pasada por $(z + 1)/2$, como confirma la tercera columna de números (con un «-0,0000» a la distancia 0,5 que es solo redondeo de punto flotante). Con `lejos` = 1000, casi todo el rango se gasta cerca de la cámara: a la distancia 1 la profundidad ya vale 0,5003 y a la 10, 0,9505; la no linealidad del capítulo 3 sigue ahí, solo que en [0, 1].

> **En la práctica.** **Dónde vive esto hoy.** WebGPU está en los navegadores basados en Chromium desde 2023, en Safari desde la versión 26 y en Firefox en algunas plataformas (según caniuse), así que ya sirve para productos reales. Sus usos públicos más visibles son los visores 3D y los editores de imagen que corren en el navegador con cientos de miles de elementos, y las bibliotecas de gráficos para la web (como Three.js y Babylon.js) que ofrecen un *renderer* de WebGPU junto al de WebGL. Fuera del navegador, el mismo diseño de objetos (dispositivo, cola, *pipelines*, grupos de enlace) aparece en Vulkan, Metal y Direct3D 12, y existen implementaciones de WebGPU como biblioteca (como `wgpu`, en Rust, y Dawn, la de Chromium) que muchos motores usan para escribir una sola vez y correr en todas. Los motores de videojuegos de gran presupuesto mezclan el sombreado diferido, el directo y el posprocesamiento que viste aquí.

## La idea clave

Describir todo el estado por adelantado en una ***pipeline*** deja que la GPU trabaje sin preguntar: la validación ocurre al crear los objetos, el dibujo es solo grabar órdenes en un codificador y enviarlas a la **cola**, y los **grupos de enlace** cambian los datos sin tocar la *pipeline*. Los *shaders* se escriben en **WGSL**, con la misma matemática del renderizador pero una profundidad de 0 a 1 (otra matriz de proyección). Una **pasada de render** puede escribir en texturas: así se encadena el **posprocesamiento** (desenfoque, *bloom*, color) y se separa la geometría de la luz en el **sombreado diferido**, que ilumina una vez por píxel visible a costa de memoria. El cómputo de propósito general es una pasada más, y es el tema de Computación paralela y GPU.

## Pruébate

### Pruébate

- **¿Qué cuesta más en WebGPU, crear una *pipeline* o usarla en un dibujo, y por qué?**
  Respuesta: Crearla: compila y valida los *shaders* y el estado completo, por eso se hace al cargar. Usarla es casi gratis, porque la validación ya ocurrió; es la razón de ser de declarar el estado por adelantado.
- **Con la cámara del curso (cerca 0,5 y lejos 50), ¿qué $z_{NDC}$ tiene un punto a la distancia 1 en WebGL y en WebGPU?**
  Respuesta: En WebGL 0,0101; en WebGPU 0,5051. Es $(z + 1)/2$, la relación entre las dos proyecciones.
- **¿Por qué el uniforme del curso usa solo `mat4x4` y `vec4`?**
  Respuesta: Porque los uniformes tienen reglas de alineación (un `vec3` mide 12 bytes y se alinea a 16): con `vec4` y matrices no hace falta relleno y las matrices del renderizador (guardadas por columnas) se copian tal cual.
- **Un efecto de dos pasadas, el desenfoque horizontal y el vertical, ¿por qué no puede leer y escribir la misma textura?**
  Respuesta: Porque una pasada no puede usar una textura como entrada y como salida a la vez (cada píxel leería vecinos ya modificados). Se alternan dos texturas, A y B.
- **¿Cuántos bytes ocupa el G-buffer del laboratorio por píxel y cuántos MiB a Full HD?**
  Respuesta: 8 (posición) + 8 (normal) + 4 (albedo) + 4 (profundidad) = 24 bytes; 24 × 1.920 × 1.080 = 49.766.400 B, unos 47,46 MiB.
- **¿Cuándo conviene el sombreado diferido y cuándo no?**
  Respuesta: Conviene con muchas luces de alcance limitado y mucho sobredibujo. No ayuda con pocas luces, con transparencia (el G-buffer guarda una sola superficie) ni cuando el ancho de banda de memoria es el límite.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo sincroniza Vulkan el trabajo entre colas y pasadas con barreras y semáforos, y por qué WebGPU lo hace por ti?
   Pista: busca «Vulkan synchronization barriers semaphores».
2. ¿Qué es el *reversed-Z* (profundidad invertida) y por qué mejora la precisión del búfer de profundidad con coma flotante?
   Pista: busca «reversed-Z depth buffer precision».
3. ¿Qué es el *tiled deferred shading* o *clustered shading* y cómo evita recorrer todas las luces en cada píxel?
4. ¿Qué son los *timestamp queries* de WebGPU y por qué medir con `onSubmittedWorkDone`, como hace el laboratorio, sobreestima el tiempo de la GPU?
5. ¿Cómo comprueba el navegador que un *shader* de un sitio desconocido no puede leer memoria ajena? ¿Qué papel tienen la validación y los límites del dispositivo?

## Para saber más

### Para saber más

- [Especificación de WebGPU](https://www.w3.org/TR/webgpu/) · el estándar del W3C, con las pasadas, las pipelines y los límites, en inglés
- [Especificación de WGSL](https://www.w3.org/TR/WGSL/) · el lenguaje de shaders, con sus tipos y su alineación, en inglés
- [WebGPU Fundamentals](https://webgpufundamentals.org/) · tutoriales con ejemplos de pasadas de render, texturas y cómputo, en inglés
- [Deferred shading](https://en.wikipedia.org/wiki/Deferred_shading) · el sombreado diferido, con el G-buffer, sus ventajas y sus límites, en inglés
- [webgpureport.org](https://webgpureport.org) · muestra si tu navegador tiene WebGPU y los límites de tu adaptador

---

# Trazado de rayos

*Hasta aquí el renderizador respondió «qué se ve en cada píxel» proyectando triángulos sobre la pantalla. Este capítulo lo responde al revés: desde cada píxel lanza un rayo hacia la escena y sigue lo que encuentra. Escribe `trazar`, `intersecarEsfera` e `intersecarTriangulo`, agrega rayos de sombra, y con un solo mecanismo recursivo obtiene lo que la rasterización solo imita: espejos, vidrio y reflejos dentro de reflejos. Calcula con la ley de Snell cuánto se tuerce la luz al entrar en el vidrio, con la aproximación de Schlick por qué el agua es un espejo al mirarla de lado y, al final, cómo una jerarquía de cajas (BVH) baja de 173 millones de pruebas a poco más de un millón en la tetera de 2.256 triángulos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un rayo por píxel desde la cámara

> **Imagínalo así.** Para saber qué ve una persona dentro de una habitación, se puede pintar la habitación sobre un vidrio frente a su ojo (la rasterización, *rasterization*: proyectar cada objeto sobre la pantalla) o preguntarle, mirada por mirada, qué toca primero. El **trazado de rayos** (*ray tracing*) hace lo segundo: para cada píxel sigue una línea desde el ojo, a través del píxel, hasta el primer objeto que toca.

El capítulo 1 planteó las dos maneras de dibujar. La rasterización recorre los **triángulos** y pregunta a cuántos píxeles cubre cada uno; el trazado de rayos recorre los **píxeles** y pregunta qué objeto ve cada uno. La segunda cuesta más en la escena completa, pero responde con naturalidad cosas que la primera tiene que simular: sombras, reflejos, vidrio. Por eso el cine lo fue adoptando: la animación de producción se hizo durante años con rasterización (la de RenderMan), y el trazado de caminos, que es esta idea llevada más lejos, se volvió estándar a mediados de la década de 2010 con los motores nuevos de RenderMan y Arnold. Y por eso las tarjetas gráficas actuales traen hardware específico para acelerarlo (capítulo 11).

Un **rayo** (*ray*) es un origen $\mathbf{o}$ y una dirección unitaria $\mathbf{d}$; sus puntos son $\mathbf{o} + t\,\mathbf{d}$ con $t > 0$. El que sale de la cámara por un píxel se llama **rayo primario** (*primary ray*); los que nacen después en un choque (de sombra, reflejado, refractado) son los secundarios. Para generar el rayo del píxel $(i, j)$ de una imagen de $W \times H$ con ángulo vertical $\theta$ y aspecto $a = W/H$, se toma el centro del píxel, $(i + 0{,}5;\ j + 0{,}5)$, se pasa a coordenadas de pantalla $[-1, 1]$ y se escala por $\tan(\theta/2)$:

$$
s_x = \left(\frac{i + 0{,}5}{W}\cdot 2 - 1\right) a \tan\tfrac{\theta}{2}, \qquad s_y = \left(1 - \frac{j + 0{,}5}{H}\cdot 2\right) \tan\tfrac{\theta}{2}, \qquad \mathbf{d} = \operatorname{normalizar}(s_x\,\mathbf{x} + s_y\,\mathbf{y} - \mathbf{z})
$$

donde $\mathbf{x}$, $\mathbf{y}$ y $\mathbf{z}$ son los ejes de la cámara, los mismos que arma `lookAt` en el capítulo 3 (recuerda que la cámara mira hacia $-\mathbf{z}$). En el código del renderizador:

```
function crearCamara(ojo, objetivo, fovy, ancho, alto) {
  var z = normalizar(restar(ojo, objetivo)), x = normalizar(cruz([0, 1, 0], z)), y = cruz(z, x);
  var th = Math.tan(fovy / 2), asp = ancho / alto;
  return function (i, j) {                       // el rayo del píxel (i, j)
    var sx = ((i + 0.5) / ancho * 2 - 1) * asp * th, sy = (1 - (j + 0.5) / alto * 2) * th;
    return { o: ojo, d: normalizar(sumar(sumar(escalar(x, sx), escalar(y, sy)), escalar(z, -1))) };
  };
}
```

Con la cámara del curso (ojo en (0; 4; 9), objetivo (0; 1,5; 0), 45°), el rayo que pasa por el **centro exacto** de la imagen tiene dirección $(0{,}0000;\ -0{,}2676;\ -0{,}9635)$: baja unos 15° y avanza casi todo hacia $-z$.

*Diagrama: **Un rayo por píxel.** El ojo, en (0; 4; 9), lanza rayos que cruzan un plano de imagen dividido en una rejilla de píxeles. El rayo del píxel resaltado pasa por su centro, $(i + 0{,}5;\ j + 0{,}5)$, y sigue hasta una esfera, donde está su primer impacto, a la distancia $t$. Abajo, la fórmula de $s_x$, $s_y$ y $\mathbf{d}$, y el rayo del centro de la imagen: origen (0; 4; 9), dirección (0; −0,2676; −0,9635).* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-1))

## Intersecciones: rayo con esfera, plano y triángulo (Möller-Trumbore)

> **Imagínalo así.** Un rayo láser en una habitación sale de tu mano; la pregunta es dónde toca la pared, la pelota o la mesa. Cada objeto tiene su propia manera de contestar: para la pelota se resuelve una ecuación de segundo grado; para el piso, una división; para un triángulo, un truco con productos cruz.

Cada objeto responde a «¿en qué $t$ me toca este rayo?» con una fórmula. La **esfera** de centro $\mathbf{c}$ y radio $r$ cumple $|\mathbf{p} - \mathbf{c}|^2 = r^2$; al sustituir $\mathbf{p} = \mathbf{o} + t\mathbf{d}$ queda una ecuación de segundo grado en $t$. Con $\mathbf{oc} = \mathbf{o} - \mathbf{c}$, $h = \mathbf{oc}\cdot\mathbf{d}$ y $k = \mathbf{oc}\cdot\mathbf{oc} - r^2$:

$$
t^2 + 2h\,t + k = 0, \qquad t = -h \mp \sqrt{h^2 - k}
$$

Si el discriminante $h^2 - k$ es negativo, el rayo falla; si es cero, roza; si es positivo, entra en $t_1$ y sale en $t_2$. En el ejemplo corto (origen en (0; 0; 0), dirección $(0; 0; -1)$, esfera de radio 1 centrada en $(0; 0; -5)$) salen $h = -5$ y $k = 24$, discriminante 1 y $t = 4$ y $t = 6$.

```
function intersecarEsfera(rayo, esfera) {          // devuelve [t1, t2] (t1 <= t2) o null
  var oc = restar(rayo.o, esfera.c), h = punto(oc, rayo.d), c = punto(oc, oc) - esfera.r * esfera.r;
  var disc = h * h - c;
  if (disc < 0) return null;
  var s = Math.sqrt(disc);
  return [-h - s, -h + s];
}
```

El **plano** $y = 0$ del piso es más simple: $t = -o_y / d_y$ si $d_y \neq 0$ y $t$ es positivo. La textura de ajedrez no hace falta: el color sale del punto de impacto, con casillas de una unidad, par o impar según $\lfloor x \rfloor + \lfloor z \rfloor$.

Con la escena del trazador del curso, el rayo del centro de la imagen contra la esfera espejo (centro (0; 1; −1,5), radio 1) da $t_1 = 9{,}9231$ (entra) y $t_2 = 11{,}9166$ (sale). El punto de entrada es $(0;\ 1{,}3441;\ -0{,}5611)$, la normal es la dirección del centro al punto, $(0;\ 0{,}3441;\ 0{,}9389)$, y el rayo reflejado, que veremos pronto, $(0;\ 0{,}4184;\ 0{,}9083)$. El resultado se descarta si $t$ no pasa de un épsilon pequeño ($10^{-4}$): así un rayo que sale de una superficie no choca consigo mismo, el defecto llamado **acné de sombra** del capítulo 6.

*Diagrama: **Rayo con esfera.** Tres casos en una vista lateral. Con dos soluciones, el rayo entra y sale: en el ejemplo, una esfera de radio 1 a distancia 5 da $t = 4$ y $t = 6$ y discriminante 1. Con una, roza la esfera (discriminante 0). Con ninguna, el discriminante es negativo y el rayo falla. Debajo, la ecuación, el ejemplo y el rayo del centro de la imagen contra la esfera espejo: $t = 9{,}9231$ y $11{,}9166$.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-2))

Para los **triángulos** (la tetera tiene 2.256) se usa el algoritmo de **Möller-Trumbore** (Tomas Möller y Ben Trumbore, 1997). Un punto del triángulo $(\mathbf{a}, \mathbf{b}, \mathbf{c})$ es $\mathbf{a} + u\,\mathbf{e}_1 + v\,\mathbf{e}_2$ con $\mathbf{e}_1 = \mathbf{b} - \mathbf{a}$ y $\mathbf{e}_2 = \mathbf{c} - \mathbf{a}$; están dentro si $u \geq 0$, $v \geq 0$ y $u + v \leq 1$ (las coordenadas baricéntricas del capítulo 4, ahora en 3D). Igualar eso con $\mathbf{o} + t\mathbf{d}$ da tres ecuaciones lineales en $(t, u, v)$ que se resuelven con la regla de Cramer, usando dos productos cruz y cuatro productos punto, sin precalcular nada:

```
function intersecarTriangulo(rayo, a, b, c) {      // devuelve {t, u, v} o null; no descarta caras
  var e1 = restar(b, a), e2 = restar(c, a), p = cruz(rayo.d, e2), det = punto(e1, p);
  if (Math.abs(det) < 1e-12) return null;          // el rayo es paralelo al triángulo
  var inv = 1 / det, s = restar(rayo.o, a), u = punto(s, p) * inv;
  if (u < 0 || u > 1) return null;
  var q = cruz(s, e1), v = punto(rayo.d, q) * inv;
  if (v < 0 || u + v > 1) return null;
  var t = punto(e2, q) * inv;
  return t > 1e-4 ? { t: t, u: u, v: v } : null;
}
```

Con el rayo desde $(0{,}2;\ 0{,}3;\ 1)$ hacia $(0; 0; -1)$ y el triángulo $(0;0;0)$, $(1;0;0)$, $(0;1;0)$, da $t = 1{,}00$, $u = 0{,}20$ y $v = 0{,}30$: dentro. El resultado $u$ y $v$ sirve para interpolar normales, colores o coordenadas de textura, como en el rasterizador.

## Sombras con rayos de sombra

> **Imagínalo así.** Para saber si un punto del piso está al sol, se estira un hilo desde el punto hasta el sol. Si el hilo choca con algo antes de llegar, hay sombra. Es todo el algoritmo: una pregunta de sí o no.

En el capítulo 6 las sombras necesitaron un mapa de sombras, una segunda imagen dibujada desde la luz con su sesgo y sus artefactos. Con rayos es directo. Desde el punto de impacto $\mathbf{p}$ se lanza un **rayo de sombra** (*shadow ray*) hacia la luz, con dirección $\mathbf{L} = \operatorname{normalizar}(\text{luz} - \mathbf{p})$; si algún objeto lo corta antes de recorrer la distancia a la luz, el punto no la recibe, y solo queda la luz ambiente. El origen se desplaza un poco a lo largo de la normal para no chocar con la propia superficie.

```
function luzLocal(p, n, v, kd, ks, brillo, opciones) {
  var L = restar(ESCENA.luz, p), dist = largo(L); L = escalar(L, 1 / dist);
  var color = escalar(kd, ESCENA.ambiente);                        // ambiente 0,1
  var nl = punto(n, L);
  if (nl <= 0) return color;                                       // de espaldas a la luz
  if (opciones.sombras) {
    var h = masCercano({ o: sumar(p, escalar(n, 1e-3)), d: L }, true);
    if (h && h.t < dist) return color;                             // hay algo entre el punto y la luz
  }
  var H = normalizar(sumar(L, v)), esp = ks * Math.pow(Math.max(punto(n, H), 0), brillo);   // Blinn-Phong del capítulo 6
  return [color[0] + kd[0] * nl + esp, color[1] + kd[1] * nl + esp, color[2] + kd[2] * nl + esp];
}
```

Las sombras salen **exactas** y sin acné de mapa, y con luces puntuales son duras: un punto o ve la luz o no la ve. Las sombras suaves del mundo real (que vienen de luces con tamaño) necesitan varios rayos hacia puntos de la luz, que es Monte Carlo y el tema del capítulo 11. En esta versión el vidrio no tapa la luz (los rayos de sombra lo atraviesan): es una simplificación, porque la luz real que pasa por una esfera de vidrio se enfoca en una mancha brillante llamada **cáustica** (*caustic*).

*Diagrama: **Rayos de sombra.** Un corte lateral de la escena con la luz en (5; 8). El punto P1 del piso, detrás de la esfera roja respecto de la luz, lanza un rayo hacia la luz que choca con la esfera: queda en sombra. El punto P2 lanza el suyo sin obstáculo y queda iluminado. A la izquierda, la regla (origen desplazado, dirección hacia la luz, comparar $t$ con la distancia) y la simplificación del vidrio.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-3))

## Trazado recursivo de Whitted (1980): reflexión y refracción con la ley de Snell

> **Imagínalo así.** En un salón de espejos, lo que ves en un espejo es lo que ve ese espejo; y si mira a otro espejo, lo que ve el otro. Seguir el rayo de tu mirada es repetir la misma pregunta («¿qué veo yo en esta dirección?») desde cada punto donde el rayo rebota. Una pregunta que se contesta con la misma pregunta es una función recursiva.

En 1980 Turner Whitted publicó el artículo que sentó la forma básica del trazado de rayos: cuando el rayo toca una superficie brillante, el color depende de lo que llegue por **otros dos rayos** que nacen en ese punto, uno **reflejado** y otro **refractado**, y cada uno se traza con la misma función. Es la función que da nombre al capítulo, `trazar(rayo, escena, profundidad)`: busca el impacto más cercano, calcula la luz local (con rayo de sombra), y si el material es reflectante o transparente y todavía quedan rebotes (`profundidad > 0`), se llama a sí misma.

El **rayo reflejado** es el de la ley de la reflexión: el ángulo de salida iguala al de llegada, $\mathbf{r} = \mathbf{d} - 2(\mathbf{d}\cdot\mathbf{n})\mathbf{n}$ (la función `reflejar` de `mat.js`). La **refracción** (*refraction*) es el cambio de dirección de la luz al pasar de un medio a otro, de **índice de refracción** (*refractive index*) $n_1$ a $n_2$ (1 el aire; 1,5 el vidrio; 1,33 el agua; 2,42 el diamante). Lo rige la **ley de Snell**:

$$
n_1 \operatorname{sen}\theta_1 = n_2 \operatorname{sen}\theta_2
$$

Del aire al vidrio con 45° de incidencia: $\operatorname{sen}\theta_2 = \operatorname{sen}45°/1{,}5$, y $\theta_2 = 28{,}13°$: el rayo se acerca a la normal. Del aire al agua (1,33), 32,12°. En sentido contrario, del vidrio al aire, hay un ángulo más allá del cual no existe solución: $\operatorname{sen}\theta_2 > 1$. Es el **ángulo crítico** (*critical angle*; 41,81° para el vidrio, 48,75° para el agua, 24,41° para el diamante), y más allá de él la luz no sale: se refleja entera, la **reflexión interna total** (*total internal reflection*), que explica el brillo del diamante y la fibra óptica.

```
// d: dirección unitaria que llega; n: normal unitaria opuesta a d; eta = n1 / n2. null si hay reflexión interna total.
function refractar(d, n, eta) {
  var ci = -punto(d, n), k = 1 - eta * eta * (1 - ci * ci);
  if (k < 0) return null;
  return sumar(escalar(d, eta), escalar(n, eta * ci - Math.sqrt(k)));
}

function trazar(rayo, escena, profundidad, opciones) {          // opciones: { sombras, reflejos, refraccion, fresnel }
  var h = masCercano(rayo, false);
  if (!h) return cielo(rayo.d);                                   // el rayo se escapa: degradado del cielo
  /* ... luz local con rayo de sombra; n, n1 y n2 según el rayo vaya entrando o saliendo ... */
  if (profundidad <= 0) return local;
  var dt = refractar(rayo.d, n, n1 / n2);                         // null si hay reflexión interna total
  var F = dt ? fresnel(...) : 1;                                  // sin rayo refractado, todo se refleja
  var reflejado = trazar({ o: p, d: reflejar(rayo.d, n) }, escena, profundidad - 1, opciones);
  var color = sumar(local, escalar(reflejado, F));
  if (dt) {
    var refractado = trazar({ o: p, d: dt }, escena, profundidad - 1, opciones);
    color = sumar(color, escalar(refractado, 1 - F));
  }
  return color;
}
```

Este `trazar` es el caso del **vidrio**. En el laboratorio, el espejo y el piso reflejan una fracción fija del color del reflejo (0,9 y 0,2) mezclada con su propio color, sin Fresnel; solo el vidrio reparte la luz entre reflejado y refractado según el ángulo. El cuarto argumento, `opciones`, son los interruptores del laboratorio (sombras, reflejos, refracción y Fresnel).

Un rayo **dentro** del vidrio vuelve a chocar con la esfera, pero desde dentro: la normal se invierte y $n_1$ y $n_2$ se intercambian. Para que el árbol de rayos no crezca sin límite hay una **profundidad máxima**: cada rayo nuevo tiene un rebote menos disponible. Un rayo termina cuando se escapa al cielo, toca un objeto difuso o se agota la profundidad. Con profundidad $d$ y dos ramas por impacto, el peor caso por píxel son $2(2^{d+1} - 1)$ rayos contando una sombra por nodo: 126 para $d = 5$. En la práctica casi nunca se alcanza: en la escena del curso, con $d = 5$, se lanzan 288.976 rayos para 76.800 píxeles, unos 3,76 por píxel, porque la mayoría de los rayos termina en un objeto difuso o en el cielo.

*Diagrama: **El árbol de Whitted.** El rayo primario choca con la esfera de vidrio y genera tres rayos: uno de sombra hacia la luz, uno reflejado con peso $F$ y uno refractado con peso $1 - F$. El reflejado termina en el cielo o el piso; el refractado sale del vidrio (índice 1,5 a 1) o se refleja por dentro si pasa de 41,81°, y sigue con la profundidad reducida. Un rayo se detiene si no choca con nada, si toca un objeto difuso o si la profundidad llega a cero. Cota con profundidad 5: 126 rayos por píxel; promedio medido: 3,76.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-4))

> **Laboratorio interactivo: Un trazador de rayos en la página: cambia la profundidad de recursión y mira aparecer los reflejos dentro de los reflejos**
>
> Mueve la profundidad de 0 a 6. En 0 solo se lanza el rayo primario: el espejo no refleja nada y el vidrio casi no se ve. En 1 aparecen los reflejos del piso y de las esferas en el espejo; en 2, la esfera roja dentro del espejo y el piso a través del vidrio; en 3 y más, los reflejos dentro de los reflejos, cada vez más tenues. Apaga las sombras, los reflejos o la refracción por separado, y cambia a «rayos por píxel» para ver dónde se concentra el costo. La lectura da el rayo del centro de la imagen (dirección y distancia al espejo, t = 9,9231) y cuenta los rayos por tipo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-lab-1

## Fresnel: por qué el agua refleja más al mirarla de lado

> **Imagínalo así.** Mirando un lago desde un puente, justo hacia abajo, se ve el fondo. Mirando hacia el horizonte, el lago es un espejo con el cielo y los árboles. La misma agua; lo que cambia es el ángulo. Una ventana de noche funciona igual: de frente es transparente, de lado se vuelve un espejo.

El trazador tiene un detalle que lo vuelve creíble: **cuánta luz se refleja y cuánta se refracta** no es un capricho, depende del ángulo. Las **ecuaciones de Fresnel** (*Fresnel equations*, de Augustin-Jean Fresnel, siglo XIX) dan la fracción $R$ reflejada; es mínima de frente y crece hasta 1 con ángulos rasantes. Son largas, y en gráficos se usa casi siempre la **aproximación de Schlick** (Christophe Schlick, 1994):

$$
R(\theta) = R_0 + (1 - R_0)(1 - \cos\theta)^5, \qquad R_0 = \left(\frac{n_1 - n_2}{n_1 + n_2}\right)^2
$$

con $\theta$ el ángulo con la normal. Para el vidrio, $R_0 = 0{,}0400$ (el 4 % de la luz se refleja de frente); para el agua, $R_0 = 0{,}0201$. Con el agua a 0° y 30° da $0{,}0201$, a 60° $0{,}0507$, a 75° $0{,}2392$, a 85° $0{,}6412$ y a 89° $0{,}9174$. Los pesos del trazador, en el vidrio, son $F = R$ para el rayo reflejado y $1 - R$ para el refractado. Si hay reflexión interna total, $R = 1$.

*Diagrama: **Schlick para el agua y el vidrio.** Dos curvas de $R$ frente al ángulo con la normal (0° a 90°), con $R_0$ de 0,0201 y de 0,0400: casi planas hasta unos 60° y subiendo de golpe hasta 1. Puntos del agua: 60° 0,0507; 75° 0,2392; 85° 0,6412; 89° 0,9174. A la derecha, Snell (45° del aire al vidrio, 28,13°, y al agua, 32,12°) y los ángulos críticos: vidrio 41,81°, agua 48,75°, diamante 24,41°.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-5))

> **Laboratorio interactivo: Una esfera de vidrio: mueve el índice de refracción y mira cómo se deforma lo que está detrás**
>
> Mueve el índice de refracción de 1,00 a 2,50. Con $n = 1$ la esfera desaparece; con 1,5 (vidrio) el piso y el cielo se ven invertidos dentro de la esfera, como en una lupa; con 2,42 (diamante) la imagen se tuerce más y aparecen más reflejos internos. El diagrama de la derecha muestra un rayo que llega a la frontera con el ángulo de incidencia que elijas: el reflejado (más grueso cuanto mayor $R$), el refractado y, al cambiar a «del material al aire», el ángulo crítico más allá del cual hay reflexión interna total. Desactiva Fresnel para ver el vidrio con un 4 % fijo de reflexión.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-lab-2

### Práctica (en la terminal): Verifica con Node las cifras del capítulo: intersecciones, Snell y Schlick

Necesitas Node 18 o más nuevo. Guarda este programa como `rayos.js`: son las funciones del capítulo en forma corta.

```
// Intersecciones y leyes ópticas del trazador, con los números del capítulo.
const restar = (a, b) => [a[0] - b[0], a[1] - b[1], a[2] - b[2]];
const punto = (a, b) => a[0] * b[0] + a[1] * b[1] + a[2] * b[2];
const cruz = (a, b) => [a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0]];
const grados = (r) => r * 180 / Math.PI;

function esfera(o, d, c, r) {                     // devuelve [t1, t2] o null
  const oc = restar(o, c), h = punto(oc, d), k = punto(oc, oc) - r * r, disc = h * h - k;
  return disc < 0 ? null : [-h - Math.sqrt(disc), -h + Math.sqrt(disc)];
}
function triangulo(o, d, a, b, c) {               // Möller-Trumbore: {t, u, v} o null
  const e1 = restar(b, a), e2 = restar(c, a), p = cruz(d, e2), det = punto(e1, p);
  if (Math.abs(det) < 1e-12) return null;
  const s = restar(o, a), u = punto(s, p) / det, q = cruz(s, e1), v = punto(d, q) / det;
  if (u < 0 || v < 0 || u + v > 1) return null;
  return { t: punto(e2, q) / det, u, v };
}
const snell = (n1, n2, grad) => grados(Math.asin(n1 / n2 * Math.sin(grad * Math.PI / 180)));
const schlick = (n1, n2, grad) => { const r0 = ((n1 - n2) / (n1 + n2)) ** 2; return r0 + (1 - r0) * (1 - Math.cos(grad * Math.PI / 180)) ** 5; };

console.log("esfera de radio 1 a distancia 5:", esfera([0, 0, 0], [0, 0, -1], [0, 0, -5], 1));
console.log("Möller-Trumbore:", triangulo([0.2, 0.3, 1], [0, 0, -1], [0, 0, 0], [1, 0, 0], [0, 1, 0]));
console.log("Snell aire -> vidrio a 45 grados:", snell(1, 1.5, 45).toFixed(2));
console.log("angulo critico vidrio -> aire:", grados(Math.asin(1 / 1.5)).toFixed(2));
console.log("Schlick, agua a 85 grados:", schlick(1, 1.33, 85).toFixed(4));
```

```
node rayos.js
```

1. Ejecuta el programa y compara cada línea con las cifras del capítulo.
2. Cambia el origen del rayo, el primer argumento de la llamada a `triangulo(...)`, a `[0.9, 0.9, 1]` y vuelve a ejecutar.
3. Cambia `snell(1, 1.5, 45)` por `snell(1.5, 1, 45)` y mira qué devuelve.

**Qué observar:** la primera línea da `[ 4, 6 ]`, la segunda `t: 1, u: 0.2, v: 0.3`, la tercera 28,13, la cuarta 41,81 y la última 0,6412. En el paso 2, $u + v = 1{,}8 > 1$ y la función devuelve `null`: el rayo pasa por fuera del triángulo. En el paso 3 el resultado es `NaN`, porque 45° está por encima del ángulo crítico de 41,81°: no hay rayo refractado y toda la luz se refleja.

## Acelerar: cajas envolventes y jerarquías BVH

> **Imagínalo así.** Buscar una persona en un edificio probando puerta por puerta tarda días. Si hay un directorio («piso 1, piso 2…») y cada piso tiene el suyo («ala norte, ala sur»), se descarta medio edificio con cada pregunta. Una **jerarquía de volúmenes envolventes** es ese directorio de cajas dentro de cajas.

El costo ingenuo es enorme: cada rayo prueba **todos** los triángulos. La tetera de $n = 6$ tiene 2.256, y los 76.800 rayos primarios de la imagen de 320 × 240 hacen $76.800 \times 2.256 = 173.260.800$ pruebas rayo-triángulo, sin contar los de sombra y los secundarios. Para escenas de millones de triángulos es imposible.

Un **volumen envolvente** (*bounding volume*) es una forma simple que encierra a un grupo de triángulos; si el rayo no toca la caja, no toca a ninguno de ellos. La **jerarquía de volúmenes envolventes** (*BVH*, *Bounding Volume Hierarchy*) es un árbol binario: la raíz es una caja con todos los triángulos; sus dos hijos encierran a la mitad cada uno, y así hasta unas **hojas** con unos pocos triángulos. Para trazar un rayo se baja por el árbol: se prueba la caja del nodo y solo si el rayo la toca se visitan los hijos; en las hojas se prueban sus pocos triángulos. La prueba rayo-caja alineada con los ejes es muy barata: para cada eje, el intervalo de $t$ en que el rayo está entre los dos planos, y se intersectan los tres intervalos (el método de las «losas», *slabs*).

Se construye de arriba abajo: en cada nodo se calcula la caja de sus triángulos, se elige el eje en que se extienden más los centroides, se ordenan por esa coordenada y se parte **por la mediana**, de modo que las dos mitades tengan la misma cantidad de triángulos. Se repite hasta que quedan pocos.

```
function construirBVH(T, hojaMax, estrategia) {
  /* idx: lista de índices de triángulos; cada nodo cubre un rango idx[ini..fin) */
  function construir(ini, fin, prof) {
    var caja = cajaDe(ini, fin), nodo = { min: caja[0], max: caja[1], izq: -1, der: -1, ini: ini, fin: fin, prof: prof };
    if (fin - ini <= hojaMax) return agregar(nodo);                   // una hoja
    var eje = ejeMasLargoDeLosCentroides(ini, fin);
    ordenarPorCentroide(ini, fin, eje);
    var mitad = (ini + fin) >> 1;                                      // la mediana
    nodo.izq = construir(ini, mitad, prof + 1);
    nodo.der = construir(mitad, fin, prof + 1);
    return agregar(nodo);
  }
  construir(0, T.n, 0);
}
function recorrerBVH(B, T, o, d, cont) {                               // el impacto más cercano
  var pila = [0], mejor = Infinity;
  while (pila.length) {
    var nodo = B.nodos[pila.pop()];
    if (!rayoTocaCaja(nodo, o, d, mejor)) continue;                    // se descarta todo el subárbol
    if (nodo.izq < 0) { /* hoja: probar sus triángulos con Möller-Trumbore */ }
    else { pila.push(nodo.der); pila.push(nodo.izq); }
  }
  return mejor;
}
```

*Diagrama: **Construir una BVH.** A la izquierda, doce triángulos (cajas naranjas) con la caja de la raíz, el corte por la mediana del eje más largo y las cajas de los niveles siguientes. A la derecha, el árbol: la raíz con 12 triángulos, dos hijos de 6 y cuatro hojas de 3. Abajo, los cuatro pasos: calcular la caja y los centroides, elegir el eje más largo, partir por la mediana y repetir hasta que queden pocos triángulos.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-6))

Con la tetera y hojas de hasta 4 triángulos, el árbol tiene 1.439 nodos, 720 hojas y profundidad 10 (11 niveles contando la raíz). Los 76.800 rayos primarios hacen 1.077.604 pruebas de caja y 300.603 pruebas de triángulo, unas 17,9 por rayo: 576 veces menos pruebas de triángulo que la fuerza bruta, o 126 veces menos contando también las cajas. Es sin pérdida de calidad: la imagen es idéntica. Ayuda que la mayoría de los rayos (11.698 de 76.800 tocan la tetera) fallen en la caja raíz con una sola prueba.

*Diagrama: **Cuántas pruebas por rayo.** La fuerza bruta hace 2.256 pruebas de triángulo por rayo. La BVH hace de 18 a 20 pruebas en total según el tamaño de la hoja: con hojas de 1 triángulo, 18,14 de caja y 1,23 de triángulo; de 2, 15,92 y 2,34; de 4, 14,03 y 3,91; de 8, 12,61 y 5,72; de 16, 10,84 y 9,22. Hojas grandes: menos cajas y más triángulos; hojas de uno: lo contrario. Con hojas de 4, el total es 1.077.604 pruebas de caja y 300.603 de triángulo, frente a 173.260.800.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-7))

Así se recorre el árbol para un rayo, con la pila de `recorrerBVH`: cada nodo se saca, se prueba su caja y, según el resultado, se descarta, se prueba como hoja o se abren sus hijos.

*Diagrama: **Recorrer una BVH para un rayo.** El flujo de `recorrerBVH`: se saca un nodo de la pila y se prueba su caja con el mejor impacto hasta ahora. Si el rayo no la toca antes, se descarta el nodo y todo lo que cuelga de él; si la toca y es una hoja, se prueban sus triángulos y se actualiza el mejor impacto; si no es una hoja, se apilan sus dos hijos. Las tres ramas vuelven a preguntar si quedan nodos, y cuando la pila se vacía el resultado es el mejor impacto.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-diagrama-8))

> **Laboratorio interactivo: Construye la BVH de una escena y cuenta cuántas pruebas de intersección ahorra**
>
> La página construye la BVH de la tetera (2.256 triángulos) y lanza sus 76.800 rayos primarios. Cambia el tamaño máximo de las hojas (1 a 32), la manera de partir (por la mediana o por la mitad del espacio) y el nivel de cajas que se dibuja sobre la tetera. La tabla da los nodos, la profundidad y las pruebas de caja y de triángulo; la lectura las compara con las 173.260.800 de la fuerza bruta y comprueba, en 792 rayos de muestra, que la BVH y la fuerza bruta dan el mismo impacto. El mapa «pruebas por píxel» muestra dónde se concentra el costo. «Sin BVH» mide una muestra y estima el tiempo de la imagen entera.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html#10-lab-3

> **En la práctica.** **Dónde vive esto hoy.** Los motores de cine (como RenderMan, de Pixar, o Arnold) y los de código abierto (como Blender Cycles) trazan rayos para casi todo. En tiempo real, desde 2018 las tarjetas gráficas (GPU, *graphics processing units*) traen unidades dedicadas a recorrer BVH y a probar rayos con triángulos, y los videojuegos las usan para reflejos y sombras que antes se fingían con mapas y trucos de pantalla; las API (*Application Programming Interface*) de la GPU (DirectX Raytracing, Vulkan y Metal) exponen ese recorrido de BVH como una operación del hardware. El mismo algoritmo de este capítulo, con millones de triángulos y la BVH reconstruida cuadro a cuadro, y con el truco del capítulo 11 para limpiar el ruido.

## La idea clave

Trazar rayos es preguntar, para cada píxel, qué objeto ve y de dónde le llega la luz. Un **rayo** (origen y dirección) se prueba contra cada objeto con una fórmula: una ecuación de segundo grado para la esfera, una división para el plano y **Möller-Trumbore** para el triángulo. Un **rayo de sombra** hacia la luz decide si un punto la recibe. El **trazado recursivo de Whitted** repite la misma pregunta desde cada impacto con rayos reflejados y refractados (ley de Snell), con una profundidad máxima, y la **aproximación de Schlick** reparte la luz entre ambos según el ángulo: de frente casi todo se refracta, de lado casi todo se refleja. Como cada rayo prueba todos los triángulos, la **BVH** los organiza en cajas dentro de cajas: en la tetera baja de 173 millones de pruebas a poco más de un millón.

## Pruébate

### Pruébate

- **¿Qué $t$ salen al intersecar el rayo desde el origen hacia (0; 0; −1) con la esfera de radio 1 centrada en (0; 0; −5)?**
  Respuesta: $h = -5$, $k = 24$, discriminante $25 - 24 = 1$, entonces $t = 5 \mp 1$: 4 (entra) y 6 (sale).
- **¿Por qué un rayo de sombra desplaza su origen a lo largo de la normal?**
  Respuesta: Para que no choque con la superficie de la que sale (por redondeo, $t$ saldría casi 0), lo que dejaría el punto en sombra con acné.
- **Un rayo pasa del aire al vidrio (n = 1,5) con 45°, ¿con qué ángulo sigue?**
  Respuesta: $\operatorname{sen}\theta_2 = \operatorname{sen}45°/1{,}5 = 0{,}4714$, $\theta_2 = 28{,}13°$, más cerca de la normal.
- **¿Por qué un rayo que va del vidrio al aire a 50° no sale?**
  Respuesta: Porque 50° pasa del ángulo crítico (41,81°): $\operatorname{sen}\theta_2 = 1{,}5 \cdot \operatorname{sen}50° = 1{,}149 > 1$, no hay solución, y la luz se refleja por dentro (reflexión interna total).
- **¿Cuántas pruebas rayo-triángulo hace la fuerza bruta con 76.800 rayos y 2.256 triángulos? ¿Y la BVH del laboratorio?**
  Respuesta: $76.800 \times 2.256 = 173.260.800$. La BVH, con hojas de 4: unas 300.603 pruebas de triángulo (3,9 por rayo) y 1.077.604 de caja.
- **¿Por qué aumentar la profundidad de recursión de 3 a 6 casi no cambia la imagen, pero sí el tiempo?**
  Respuesta: Cada rebote deja pasar menos luz (el peso $F$ o $1 - F$ y el color de los objetos), así que los rayos más profundos aportan casi nada, y aun así hay que lanzarlos: el costo crece con el número de rayos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el trazado de Whitted, que solo sigue rayos desde el ojo y trata el vidrio como una dirección perfecta, no puede producir cáusticas, y cómo las obtiene el mapeo de fotones?
   Pista: busca «caustics ray tracing photon mapping».
2. ¿Qué es la *surface area heuristic* (SAH) para construir una BVH y por qué da mejores árboles que partir por la mediana?
   Pista: busca «surface area heuristic BVH».
3. ¿Qué diferencia hay entre una BVH y un *kd-tree* o un *octree* para acelerar rayos?
4. ¿Por qué la prueba rayo-caja usa el inverso de la dirección ($1/d$) y qué pasa cuando una componente de $d$ es cero?
5. ¿Cómo se maneja un material con absorción, como un vidrio verde, con la ley de Beer-Lambert?

## Para saber más

### Para saber más

- [Ray Tracing in One Weekend](https://raytracing.github.io/) · un trazador de rayos de cero con esferas, vidrio y cámara, en inglés
- [Scratchapixel](https://www.scratchapixel.com/) · lecciones de trazado de rayos, intersecciones y aceleración, en inglés
- [Physically Based Rendering: From Theory to Implementation](https://www.pbr-book.org/) · el libro de Pharr, Jakob y Humphreys, gratuito en línea, con las BVH y la integración, en inglés

---

# Iluminación global y materiales físicos

*El trazador del capítulo anterior sigue la luz por dos caminos perfectos, el espejo y el vidrio. Pero en una habitación la luz rebota por todas partes: una pared roja tiñe de rosa la pared blanca que tiene al lado. Este capítulo escribe la ecuación que lo describe todo, la de Kajiya (1986), y la resuelve con azar: el trazado de caminos de Monte Carlo refina en la página una caja de Cornell, con su luz de radiancia 12, hasta que el color sangra de pared a pared. Después cambia Blinn-Phong por un material basado en física, con rugosidad y metalizado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html.

El material de Computación está en proceso de curado: puede tener errores.

## La ecuación de renderizado (Kajiya, 1986)

> **Imagínalo así.** Entras a una sala de paredes pintadas con una sola lámpara. Lo que ves sobre la mesa es la lámpara, más la luz que rebotó en la pared roja, más la que rebotó en el techo después de rebotar en el piso, y así sin fin. Cada superficie es a la vez espectadora y fuente para todas las demás. Para saber cuánta luz sale de un punto hay que preguntarles a todos los demás puntos cuánta le mandan, y cada uno de ellos, para responder, tiene que preguntarles a todos los demás. Esa pregunta que se muerde la cola es la **iluminación global**.

Hasta aquí la luz se calculó con trucos. En el [capítulo 6](https://aaramirez.github.io/computacion-grafica/06-sombreado.html), cada punto sumaba las luces puntuales y un ambiente constante, 0,1, parche para todo lo que rebota. En el [capítulo 10](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html), el trazador de Whitted seguía solo dos direcciones, la del espejo y la del vidrio. En ambos, la luz que llega de las paredes difusas simplemente no existe. La **iluminación global** (*global illumination*) es calcular la luz que llega a cada punto desde toda la escena, incluida la que ya rebotó.

La ecuación que lo resume todo la introdujeron a la vez, en 1986, James Kajiya, en «The Rendering Equation», y David Immel y colaboradores, en otro artículo del mismo congreso, SIGGRAPH (*Special Interest Group on Graphics*, el encuentro anual de gráficos por computador); el nombre y la forma que se usan hoy son los de Kajiya. Con la radiancia que se definió en el [capítulo 5](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html) (potencia por unidad de área proyectada y de **ángulo sólido**, *solid angle*), dice:

$$
L_o(\mathbf{x}, \omega_o) = L_e(\mathbf{x}, \omega_o) + \int_{\Omega} f_r(\mathbf{x}, \omega_i, \omega_o)\, L_i(\mathbf{x}, \omega_i)\, \cos\theta_i \, d\omega_i
$$

Se lee de izquierda a derecha como una cuenta de la luz de un punto $\mathbf{x}$ hacia la dirección $\omega_o$ (la de la cámara):

- $L_o$ es la **radiancia que sale** (*outgoing radiance*) de $\mathbf{x}$ hacia $\omega_o$: lo que mide el píxel.
- $L_e$ es la que el punto **emite** por sí mismo. Es cero salvo en las luces: en la caja de Cornell del curso, 12 en el cuadrado del techo.
- La integral suma, sobre el hemisferio $\Omega$ de direcciones por encima de la superficie, la luz que **llega** desde cada $\omega_i$.
- $L_i$ es la **radiancia que llega** desde esa dirección.
- $\cos\theta_i$ es la ley del coseno de Lambert del capítulo 6: la luz rasante reparte su energía en más superficie.
- $f_r$ es la **BRDF** (la sección siguiente): cuánta de la luz que llega desde $\omega_i$ sale hacia $\omega_o$.

*Diagrama: **Los términos de la ecuación de renderizado.** Un punto sobre una superficie con su normal y el hemisferio de direcciones de donde le llega luz. Llegan tres rayos: de la luz, de una pared roja y del piso. Cada uno se pondera con la BRDF y con el coseno de su ángulo, y la suma, junto con lo que el punto emite, es la luz que sale hacia la cámara. A la derecha, la ecuación con cada término rotulado.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-1))

La ecuación esconde un círculo. La luz que llega a $\mathbf{x}$ desde la dirección $\omega_i$ es la que **sale** del primer punto $\mathbf{y}$ que ese rayo encuentra, en dirección contraria:

$$
L_i(\mathbf{x}, \omega_i) = L_o(\mathbf{y}, -\omega_i), \qquad \mathbf{y} = \text{el primer choque del rayo desde } \mathbf{x} \text{ hacia } \omega_i
$$

Encontrar $\mathbf{y}$ es lo que hace el trazador de rayos del capítulo 10 con `masCercano`; en la caja de Cornell se usa `intersectar(o, d)`, su versión para esta escena, que además del choque devuelve la normal y el albedo. Así, $L_o$ aparece a los dos lados de la ecuación: se llama **ecuación integral** (*integral equation*) porque lo que se busca está dentro de la integral. Si se desarrolla, cada vuelta del círculo agrega un rebote:

$$
L = \underbrace{L_e}_{\text{emitida}} + \underbrace{T\, L_e}_{\text{directa}} + \underbrace{T^2 L_e}_{\text{un rebote}} + \underbrace{T^3 L_e}_{\text{dos rebotes}} + \cdots
$$

donde $T$ es la operación «una vez de reflexión». La luz directa, la de un rebote, la de dos: cada término es más débil que el anterior (cada reflexión pierde algo, porque ninguna pared devuelve el 100 %), y por eso la suma converge.

| Método del curso | Qué parte de la ecuación resuelve |
|---|---|
| Blinn-Phong (capítulo 6) | $L_e$ y la luz directa de luces puntuales; la integral se reemplaza por una suma sobre las luces, y lo indirecto por un ambiente constante |
| Trazador de Whitted (capítulo 10) | Lo anterior más la luz que llega por el espejo o el vidrio, una sola dirección por superficie |
| Trazado de caminos (este capítulo) | Toda la integral, en todas las direcciones y todos los rebotes |

El problema es obvio: una integral sobre infinitas direcciones, dentro de otra integral, dentro de otra. No hay fórmula cerrada para una escena con geometría. Lo que sí hay es una manera de estimarla con números al azar, y es el centro del capítulo.

## La BRDF y sus propiedades: reciprocidad y conservación de energía

> **Imagínalo así.** Un espejo, una pared mate y un metal cepillado reciben exactamente la misma luz y la devuelven muy distinto: el espejo, hacia un solo lado; la pared, parejo hacia todos; el metal cepillado, en una mancha alargada. Si se pudiera medir, para cada dirección de entrada, hacia dónde y cuánto sale, se tendría la «personalidad» de la superficie. Esa tabla es la BRDF.

La **función de distribución de reflectancia bidireccional** (*bidirectional reflectance distribution function*, BRDF) $f_r(\omega_i, \omega_o)$ es la razón entre la radiancia que sale hacia $\omega_o$ y la **irradiancia** (*irradiance*, la potencia que llega por unidad de área) que llega desde $\omega_i$:

$$
f_r(\omega_i, \omega_o) = \frac{dL_o(\omega_o)}{L_i(\omega_i)\,\cos\theta_i\, d\omega_i} \qquad [\text{sr}^{-1}]
$$

Se mide en estereorradianes (*steradians*) a la menos uno. Fred Nicodemus la definió así en 1965.

El caso más simple es el difuso de Lambert, que devuelve la luz igual hacia todas las direcciones. Su BRDF es una constante, $f_r = \rho/\pi$, donde $\rho$ es el **albedo** (la fracción de la luz que se refleja, entre 0 y 1). El $\pi$ no es arbitrario: sale de exigir que la superficie no regale energía, y se ve en la cuenta:

$$
\int_{\Omega} \frac{\rho}{\pi} \cos\theta \, d\omega = \frac{\rho}{\pi} \cdot \pi = \rho
$$

La integral de $\cos\theta$ sobre el hemisferio vale $\pi$. Con el canal rojo del blanco de la caja de Cornell, $\rho = 0{,}725$, así que $f_r = 0{,}725/\pi = 0{,}2308\ \text{sr}^{-1}$.

Para que una BRDF sea física tiene que cumplir tres propiedades.

- **Positividad.** $f_r \ge 0$: ninguna superficie devuelve luz negativa.
- **Reciprocidad de Helmholtz** (*Helmholtz reciprocity*). Si se intercambian la dirección de entrada y la de salida, el valor es el mismo: $f_r(\omega_i, \omega_o) = f_r(\omega_o, \omega_i)$. Por eso el trazador puede lanzar rayos desde la cámara hacia la luz, al revés de como viaja la luz.
- **Conservación de energía** (*energy conservation*). Para cada dirección de salida, la superficie no puede reflejar más luz que la que recibe: $\int_\Omega f_r \cos\theta_i\, d\omega_i \le 1$. Esa integral es el **albedo direccional**.

Las dos últimas se pueden comprobar con el código. Para la BRDF de Cook-Torrance que se verá en la sección 5, con 1.000 pares de direcciones al azar, la diferencia relativa entre $f_r(\omega_i, \omega_o)$ y $f_r(\omega_o, \omega_i)$ es de $10^{-15}$, el error del punto flotante: cumple la reciprocidad.

La energía es menos amable con Blinn-Phong. Con la luz de intensidad $\pi$, el término $k_s (N \cdot H)^n$ del capítulo 6 equivale a una BRDF, y su albedo mirando de frente, con $k_s = 0{,}5$, es:

| Exponente $n$ | 8 | 32 | 128 | 512 |
|---|---|---|---|---|
| Albedo del brillo | 0,3875 | 0,1176 | 0,0308 | 0,0078 |

Cada vez que $n$ se multiplica por 4, el brillo **pierde cuatro veces su energía**: se vuelve más estrecho pero no más intenso, y una superficie brillante parece más apagada que una mate. Ninguna superficie real hace eso: es un truco que se ve bien, no una BRDF física.

*Diagrama: **Lóbulos de reflexión.** Cada panel es un corte, en el plano de incidencia, de la BRDF para una luz que llega a 45° desde la izquierda. La distancia desde el centro es el valor de $f_r$ en esa dirección de salida, normalizado en cada panel por su máximo (indicado debajo). El difuso reparte igual hacia todas partes. Al bajar la rugosidad, el lóbulo de GGX se estrecha y crece alrededor de la dirección del espejo; con rugosidad alta es ancho, bajo y se inclina hacia el rasante, por el Fresnel. El espejo perfecto es un solo rayo.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-2))

## Integrar con Monte Carlo: trazado de caminos

> **Imagínalo así.** Quieres saber la estatura promedio de una ciudad de dos millones de personas. No las mides todas: eliges mil al azar y promedias. El resultado no será exacto, pero cada persona que agregas lo mejora, y sabes cuánto: con cuatro veces más personas, el error baja a la mitad. Así se estima una integral que no se puede resolver: se evalúa la función en puntos al azar y se promedia.

El **método de Monte Carlo** (*Monte Carlo method*) estima una integral con puntos al azar. Para $\int f(x)\,dx$, se eligen $N$ puntos $X_i$ con una densidad $p$ y se promedia el cociente:

$$
F_N = \frac{1}{N} \sum_{i=1}^{N} \frac{f(X_i)}{p(X_i)}, \qquad E[F_N] = \int f(x)\,dx
$$

El valor esperado de $F_N$ es exactamente la integral: el estimador no tiene **sesgo** (*bias*) y, cuando se promedian muchas muestras, el resultado se acerca a la respuesta correcta. Lo que sí tiene es **varianza** (*variance*): una estimación aislada se aleja de la verdad, y esa distancia es **ruido**. Para $\sigma^2$ la varianza de una muestra, el error típico de $F_N$ es $\sigma/\sqrt{N}$. Es decir, proporcional a $1/\sqrt{N}$:

| Muestras por píxel $N$ | 1 | 4 | 16 | 64 | 256 | 1.024 |
|---|---|---|---|---|---|---|
| Error relativo $\propto 1/\sqrt{N}$ | 1,0000 | 0,5000 | 0,2500 | 0,1250 | 0,0625 | 0,0313 |

La mitad del ruido cuesta cuatro veces más trabajo. Monte Carlo a fondo, con sus demostraciones, está en [Matemáticas de la simulación](https://aaramirez.github.io/mate-simulacion/temario.html); aquí solo hace falta esa regla.

Aplicado a la ecuación de renderizado, el **trazado de caminos** (*path tracing*), que Kajiya propuso en el mismo artículo de 1986, es muy directo. Para cada píxel, se lanza un rayo por un punto al azar dentro del píxel. Cuando choca con una superficie, no se calcula la luz de todas las direcciones: se elige **una sola** dirección al azar, se lanza otro rayo, y se repite. Esa cadena de rayos es un **camino** (*path*) de luz, al revés de como viaja: de la cámara a la luz. El resultado del píxel es el promedio de muchos caminos.

Con un material difuso, la elección de la dirección es lo único nuevo. Si la dirección se elige con densidad $p(\omega) = \cos\theta/\pi$ (el **muestreo por coseno**, *cosine-weighted sampling*, que se verá en la sección siguiente), el cociente $f_r \cos\theta / p$ se simplifica a $\rho$: cada rebote multiplica el «rendimiento» del camino por el albedo de la superficie. Y el camino acaba con éxito cuando llega a la luz, donde suma lo que ella emite:

```
// Forma corta de la radianciaCamino(o, d, op, azar, sal) del laboratorio: sin sus opciones op ni la parte indirecta sal.
// Una muestra de la radiancia que llega por el rayo (o, d). Solo luz difusa y rebotes por coseno.
function radianciaCamino(o, d, profMax, azar) {
  var rad = [0, 0, 0], T = [1, 1, 1];                  // T: el rendimiento del camino hasta aquí
  for (var k = 0; k <= profMax; k++) {
    var h = intersectar(o, d);                         // el choque más cercano, o null (con h.n y h.albedo)
    if (!h) break;                                     // el rayo se fue por la abertura
    if (h.luz) {                                       // llegó a la luz: suma lo que emite
      rad = [T[0] * LE, T[1] * LE, T[2] * LE];
      break;
    }
    if (k === profMax) break;                          // demasiados rebotes: se descarta
    var n = punto(h.n, d) < 0 ? h.n : escalar(h.n, -1); // la normal que mira hacia el rayo
    T = [T[0] * h.albedo[0], T[1] * h.albedo[1], T[2] * h.albedo[2]]; // cada rebote pierde color
    o = sumar(h.p, escalar(n, 1e-4));                  // un poco afuera, para no chocar consigo mismo
    d = direccionPorCoseno(n, azar(), azar());         // una dirección al azar
  }
  return rad;
}
```

La dirección por coseno se obtiene de dos números al azar $u_1$, $u_2$ entre 0 y 1: $\cos\theta = \sqrt{u_1}$ y $\varphi = 2\pi u_2$, alrededor de la normal:

```
function baseOrtonormal(n) {                           // dos vectores perpendiculares a n y entre sí
  var a = Math.abs(n[0]) > 0.9 ? [0, 1, 0] : [1, 0, 0];
  var t = normalizar(cruz(a, n));
  return [t, cruz(n, t)];
}
function direccionPorCoseno(n, u1, u2) {
  var cosT = Math.sqrt(u1), sinT = Math.sqrt(1 - u1), fi = 2 * Math.PI * u2, b = baseOrtonormal(n);
  return sumar(sumar(escalar(b[0], sinT * Math.cos(fi)), escalar(b[1], sinT * Math.sin(fi))), escalar(n, cosT));
}
```

La escena es **la caja de Cornell del curso** (*Cornell box*), el banco de pruebas de la iluminación global desde que el Programa de Gráficos de la Universidad de Cornell la construyó en 1984. Mide 1 por 1 por 1: la pared izquierda es roja (albedo lineal 0,63; 0,065; 0,05), la derecha verde (0,14; 0,45; 0,091) y el piso, el techo y el fondo blancos (0,725; 0,71; 0,68). En el techo, centrada, hay una luz cuadrada de 0,3 × 0,3 con radiancia 12, y en el piso, dos esferas blancas, de radio 0,2 y 0,15. La cámara está en (0,5; 0,5; 1,4), mira hacia (0,5; 0,5; −0,5) con 40° de campo de visión, y el frente de la caja está abierto.

*Diagrama: **Un camino de luz en la caja de Cornell, visto desde arriba.** El camino sale de la cámara y toca el piso blanco, rebota hacia la pared roja y de ahí hacia la luz. Cada rebote multiplica el rendimiento por el albedo de la superficie: al llegar a la luz, la muestra es rojiza. Promediados miles de caminos así, la pared blanca del fondo y el piso cercanos a la pared roja se vuelven rosados.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-3))

El rendimiento de ese camino se ve con números: tras el piso, $T = (0{,}725;\ 0{,}710;\ 0{,}680)$; tras la pared roja, $T = (0{,}457;\ 0{,}046;\ 0{,}034)$; y al llegar a la luz suma $T \times 12 = (5{,}48;\ 0{,}55;\ 0{,}41)$. Una muestra casi roja pura desde un punto del piso que la cámara ve blanco. Eso es el **sangrado de color** (*color bleeding*), y ninguno de los métodos anteriores del curso puede producirlo.

*Diagrama: **El bucle del trazado de caminos.** Cada muestra de cada píxel recorre este diagrama. Los rombos son las decisiones. Los recuadros en verde son la luz directa y la ruleta rusa, que se explican en la sección siguiente; sin ellos el bucle es el del código de arriba. La flecha de la izquierda es lo que vuelve a lanzar: un nuevo rayo desde el último choque.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-4))

Los rebotes máximos no pueden ser infinitos, y cortar tiene un costo. En la caja de Cornell, midiendo con el motor del laboratorio la radiancia lineal promedio de la imagen (160 × 120 píxeles, 16 muestras cada uno, muestreo de la luz y sin ruleta rusa, semilla 2024), cada rebote agrega menos:

| Rebotes máximos | 1 (solo directa) | 2 | 3 | 5 | 8 | 20 |
|---|---|---|---|---|---|---|
| Rojo | 0,1805 | 0,2070 | 0,2200 | 0,2282 | 0,2327 | 0,2327 |
| Verde | 0,1735 | 0,1941 | 0,2035 | 0,2085 | 0,2118 | 0,2115 |
| Azul | 0,1625 | 0,1751 | 0,1799 | 0,1813 | 0,1833 | 0,1829 |

La luz indirecta es entre el 11 % (azul) y el 22 % (rojo) de la imagen, y el primer rebote ya trae la mitad: pasar de 1 a 2 suma 0,0265 de los 0,0522 que suma pasar de 1 a 20, en rojo. El rojo sube más que el azul: ese tinte es el sangrado. (Las diferencias en el último dígito entre 8 y 20 rebotes son ruido de muestreo.)

> **Laboratorio interactivo: Una caja de Cornell con trazado de caminos que se refina en vivo: mira el color sangrar de las paredes rojas y verdes**
>
> Deja correr el laboratorio con los valores por omisión y mira cómo la imagen pasa del ruido a la caja. Cambia «Qué se ve» a «Solo la indirecta»: es lo que ningún método anterior del curso puede dibujar, y es rojizo junto a la pared roja y verdoso junto a la verde. Con «Rebotes máximos» en 1 desaparece. Pasa a «Uniforme» y a «Solo por azar» y compara el ruido con el mismo número de muestras.
>
> Cada píxel promedia muestras: cada una es un camino de luz al azar. El laboratorio calcula 160 × 120 píxeles por tramos de unos 12 ms, se detiene solo en la meta y se pausa cuando sale de la pantalla. Los dos cuadros de la derecha muestran la parte *indirecta* (la que rebotó antes de llegar a la luz) de dos tiras de la pared del fondo, pegadas a la pared roja y a la verde.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-lab-1

## Ruido, muestreo por importancia y ruleta rusa

El ruido es el precio del método, y casi todo el arte del trazado de caminos es bajarlo sin sesgar el resultado. Hay tres herramientas, y las tres están en el laboratorio de arriba.

### Muestreo por importancia

> **Imagínalo así.** Para promediar las estaturas de una ciudad que tiene un barrio de jugadores de baloncesto, no te conviene visitar los barrios con la misma frecuencia: si sabes que en ese barrio la estatura varía mucho, visítalo más. Pero al promediar corrige por la frecuencia de visita, para no pensar que toda la ciudad es de gigantes.

El **muestreo por importancia** (*importance sampling*) elige los puntos con una densidad $p$ parecida a la función que se integra. El estimador es el mismo, $f/p$, pero si $p$ sigue a $f$ el cociente casi no varía y la varianza baja. En el caso perfecto, $p \propto f$, el cociente es una constante y la varianza es cero.

El ejemplo más claro está en el hemisferio: se quiere estimar $\int_\Omega \cos\theta\, d\omega = \pi$.

- **Muestreo uniforme.** Con $p = 1/(2\pi)$ cada muestra vale $X = f/p = 2\pi\cos\theta$, y como $\cos\theta$ es uniforme en $[0, 1]$, la media es $\pi$ y la varianza por muestra es $\pi^2/3 = 3{,}29$ (desvío 1,8138).
- **Muestreo por coseno.** Con $p = \cos\theta/\pi$ cada muestra vale $X = \cos\theta / (\cos\theta/\pi) = \pi$, siempre. La varianza es 0.

Con $N = 16$ muestras, el desvío del uniforme es $1{,}8138/\sqrt{16} = 0{,}4535$ y el del coseno, 0. Con la luz real la función ya no es solo el coseno y la varianza no llega a cero, pero el principio es el mismo.

> **Laboratorio interactivo: Muestreo uniforme frente a muestreo por importancia con el mismo número de muestras**
>
> Con N = 16 y «cos θ», el muestreo uniforme reparte 200 estimaciones alrededor de π con un desvío de 0,45, y el de coseno las pone todas sobre la línea. Sube N a 1.024: el desvío uniforme baja a 0,057, es decir, 8 veces menos con 64 veces más muestras (1/√64). Cambia a la ventana brillante: el coseno ya no es perfecto, y el desvío del uniforme sigue siendo mayor.
>
> Cada punto es el resultado de una estimación completa con N muestras. Cuanto más se juntan alrededor de la línea del valor verdadero, menos ruido. A la derecha, las direcciones de las primeras muestras vistas desde arriba (el centro es la normal): el muestreo uniforme las reparte parejo en el hemisferio y el de coseno las junta cerca de la normal, donde pesa más cos θ. La ventana brillante es un cono de 15° de radio a 35° de la normal con luz 8; el resto del cielo tiene luz 0,4. El valor verdadero y los desvíos teóricos se calculan con una cuadrícula fina.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-lab-3

### Práctica (en la terminal): Mide cómo baja el ruido de una integral de Monte Carlo con y sin muestreo por importancia

Vas a guardar un programa de Node.js de unas 40 líneas que estima $\int \cos\theta\, d\omega = \pi$ de las dos maneras de la sección, repite cada estimación 2.000 veces y mide cuánto se dispersan los resultados. Guárdalo como `monte_carlo.js`. Solo hace cuentas; no toca archivos. Necesitas Node.js 18 o posterior.

```
// monte_carlo.js: estima la integral de cos θ sobre el hemisferio (vale π) con dos densidades distintas
function crearAzar(semilla) {
  var s = semilla >>> 0;
  return function () {
    s = (s + 0x6D2B79F5) >>> 0;
    var t = s;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
var azar = crearAzar(42);

// Una estimación con N muestras. coseno = true: p = cos θ / π; false: p = 1 / (2π)
function estimar(N, coseno) {
  var suma = 0;
  for (var i = 0; i < N; i++) {
    var c = coseno ? Math.sqrt(1 - azar()) : 1 - azar();  // cos θ de la dirección elegida
    var p = coseno ? c / Math.PI : 1 / (2 * Math.PI);      // su densidad
    suma += c / p;                                         // f / p, con f = cos θ
  }
  return suma / N;
}
function desvio(N, coseno, repeticiones) {
  var v = [], media = 0, i;
  for (i = 0; i < repeticiones; i++) { v.push(estimar(N, coseno)); media += v[i]; }
  media /= repeticiones;
  var s = 0;
  v.forEach(function (x) { s += (x - media) * (x - media); });
  return Math.sqrt(s / (repeticiones - 1));
}
console.log("N       uniforme (medido)  teoría 1,8138/√N   por coseno");
[1, 4, 16, 64, 256, 1024].forEach(function (N) {
  console.log(String(N).padEnd(7), desvio(N, false, 2000).toFixed(4).padEnd(18), (1.8138 / Math.sqrt(N)).toFixed(4).padEnd(18), desvio(N, true, 2000).toFixed(4));
});
```

```
node monte_carlo.js
```

**Qué observar:** que el desvío del muestreo uniforme sigue la columna de la teoría, $1{,}8138/\sqrt{N}$, y se divide por 2 cada vez que $N$ se multiplica por 4 (1,8150 con $N = 1$, 0,4505 con 16, 0,0564 con 1.024); y que el desvío del muestreo por coseno es 0 en todas las filas, porque cada muestra vale exactamente $\pi$.

### Muestrear la luz

El otro gran pedazo de ruido está en la luz misma. En la caja de Cornell la luz mide 0,09 de un techo de área 1: desde el centro del piso, solo el 2,8 % de los rayos por coseno le atina ($1{,}05/(12\pi)$), y cuando le atina, aporta 12, mucho más que cualquier otra cosa. El resultado son píxeles negros y píxeles muy brillantes, las **luciérnagas** (*fireflies*).

La solución es no esperar a atinarle: en cada choque se elige un punto al azar **sobre la luz** y se lanza un **rayo de sombra** hacia él. Si no hay nada en medio, se suma su aporte. A este muestreo de la luz se le dice **luz directa explícita** (*next event estimation*). Se elige un punto con densidad uniforme sobre el área ($p_A = 1/A$, con $A = 0{,}09$) y se pasa a ángulo sólido con $d\omega = \cos\theta_l\, dA / d^2$:

```
// La luz directa que llega a p con normal n: un punto al azar de la luz y un rayo de sombra.
// Se multiplica después por T y por el albedo.
function luzDirecta(p, n, azar) {
  var q = [0.35 + 0.3 * azar(), 0.999, -0.65 + 0.3 * azar()];        // punto al azar en el cuadrado de la luz
  var w = restar(q, p), d2 = punto(w, w), dist = Math.sqrt(d2);
  w = escalar(w, 1 / dist);
  var cs = punto(n, w), cl = w[1];                                   // cosenos en la superficie y en la luz
  if (cs <= 0 || cl <= 0) return 0;
  var s = intersectar(sumar(p, escalar(n, 1e-4)), w);                // el rayo de sombra
  if (s && !s.luz && s.t < dist - 1e-3) return 0;                    // algo tapa la luz
  return LE * cs * cl * AREA / (Math.PI * d2);                       // (albedo/π) · Le · cos · cos / (d² · p_A)
}
```

Con esta función, el bucle cambia un poco. En cada choque suma `T · albedo · luzDirecta(...)`, y un rayo que cae en la luz por azar ya no suma nada (si no, la contaría dos veces), excepto el que sale directo de la cámara. Es la mejora que más rinde en la imagen. En el píxel (80, 100), sobre el piso delante de las esferas (160 × 120, canal verde, 400 repeticiones por cada columna), el ruido relativo medido es:

| Muestras $N$ | 1 | 4 | 16 | 64 | 256 |
|---|---|---|---|---|---|
| Solo por azar | 4,654 | 2,757 | 1,450 | 0,722 | 0,358 |
| Muestreando la luz | 0,818 | 0,384 | 0,200 | 0,097 | 0,048 |

*Diagrama: **El ruido baja con la raíz de $N$, y la luz muestreada lo baja de golpe.** Desvío relativo de un píxel (canal verde) en la caja de Cornell, en escala logarítmica, según las muestras por píxel, con dos estrategias. La marca punteada es $0{,}818/\sqrt{N}$, la raíz perfecta a partir de la primera muestra. El muestreo de la luz queda sobre esa marca; el azar puro está muy arriba.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-5))

Con 256 muestras el ruido es 7,5 veces menor, es decir, equivale a unas 55 veces más muestras ($7{,}46^2$). Y de 1 a 256 muestras baja 17 veces en la columna de la luz muestreada, casi los 16 que predice $\sqrt{256}$. En la de solo azar baja 13 veces: con pocas muestras, unas pocas luciérnagas dominan la media.

Las dos estrategias se pueden **combinar** con pesos para quedarse con lo mejor de cada una: es el **muestreo múltiple por importancia** (*multiple importance sampling*, MIS) de Veach y Guibas (1995), que usan los renderizadores de producción.

### Ruleta rusa

Un camino tiene que parar, y cortarlo en el rebote $k$ descarta todo lo que aportaría después, lo que sesga el resultado hacia abajo (la tabla de arriba: con 5 rebotes se pierde el 1,9 % del rojo frente a 20). Se puede cortar sin sesgo con la **ruleta rusa** (*Russian roulette*): en cada rebote, el camino continúa con probabilidad $q$ y, si continúa, se divide su rendimiento entre $q$:

$$
E\left[\text{aporte}\right] = q \cdot \frac{x}{q} + (1 - q) \cdot 0 = x
$$

El promedio es el mismo $x$ del camino que no se corta, y los caminos que ya no pesan casi nada, los que tienen rendimiento bajo, se matan con más frecuencia. Se elige $q$ igual al mayor componente del rendimiento, con tope en 0,95. En la caja de Cornell (160 × 120, 16 muestras, 20 rebotes y la luz muestreada), el número medio de intersecciones por camino (rayos de sombra incluidos) baja de 7,66 a 4,09, un 47 % menos, con la misma radiancia roja media, 0,2327 en ambos casos. En el laboratorio la ruleta empieza en el tercer rebote (`k >= 2`): los dos primeros siempre continúan. El costo es algo más de ruido, porque cada división entre $q$ amplifica los caminos que sobreviven. A cambio, el costo por muestra baja casi a la mitad.

## Materiales basados en física: microfacetas y el modelo de Cook-Torrance

> **Imagínalo así.** Una pared pintada, vista de cerca, no es lisa: está llena de granos, cada uno con su inclinación. Cada grano es un espejito diminuto. Si todos apuntan casi igual, la pared se ve como un espejo; si apuntan para todos lados, difusa. La luz que ves en una dirección es la de los espejitos que, por casualidad, están inclinados justo para mandártela, menos los que otros granos tapan.

Los materiales **PBR** (*physically based rendering*, «render basado en física») parten de esa idea, la **teoría de microfacetas** (*microfacet theory*): la superficie es un conjunto de microfacetas, cada una un espejo perfecto. Robert Cook y Kenneth Torrance la llevaron a los gráficos en 1982, sobre el trabajo de Torrance y Sparrow (1967). Para que una microfaceta mande luz de $\omega_i$ hacia $\omega_o$ su normal tiene que ser el **vector medio** (*half vector*) $\mathbf{h}$, el que está a mitad de camino entre ambos, el mismo $H$ de Blinn-Phong. La BRDF tiene tres factores y un denominador:

$$
f_r(\omega_i, \omega_o) = \frac{D(\mathbf{h})\; F(\omega_o \cdot \mathbf{h})\; G(\omega_i, \omega_o)}{4\,(\mathbf{n}\cdot\omega_i)\,(\mathbf{n}\cdot\omega_o)}
$$

- $D$ es la **distribución de normales** (*normal distribution function*): qué fracción de las microfacetas tiene la normal $\mathbf{h}$. Controla qué tan ancho es el brillo.
- $F$ es el **Fresnel** del capítulo 10: cuánta luz refleja cada microfaceta según el ángulo.
- $G$ es el **término de geometría** (*geometry term*) o de sombra y enmascaramiento: qué fracción de las microfacetas orientadas hacia $\mathbf{h}$ no están tapadas por otras, ni para la luz ni para el ojo.
- El denominador $4(\mathbf{n}\cdot\omega_i)(\mathbf{n}\cdot\omega_o)$ viene de cambiar la densidad de microfacetas por la de direcciones de salida.

*Diagrama: **Una superficie rugosa vista de cerca.** Arriba, el perfil de la superficie con sus microfacetas: la luz llega desde la izquierda y el ojo está a la derecha. Las microfacetas en azul tienen la normal igual al vector medio $\mathbf{h}$ y mandan la luz al ojo: son las que cuenta $D$. Las rosadas están tapadas por una vecina, y de eso se ocupa $G$. Abajo, los tres factores de la BRDF.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-6))

Los tres factores tienen forma cerrada. Los que usa el curso son los de Brian Karis, de Epic Games, en «Real Shading in Unreal Engine 4» (2013), que hoy son el estándar de la industria:

- $D$: la de **Trowbridge-Reitz**, a la que Walter y colegas (2007) llamaron **GGX** (por *ground glass*, vidrio esmerilado), con $\alpha = \text{rugosidad}^2$ (el cambio que propuso Disney en 2012 para que la rugosidad se sienta uniforme):

$$
D(\mathbf{h}) = \frac{\alpha^2}{\pi\left((\mathbf{n}\cdot\mathbf{h})^2(\alpha^2 - 1) + 1\right)^2}
$$

- $F$: la aproximación de **Schlick** (1994), la misma del capítulo 10: $F = F_0 + (1 - F_0)(1 - \mathbf{v}\cdot\mathbf{h})^5$.
- $G$: **Smith**, con la forma de Schlick para GGX, $G_1(x) = x / (x(1 - k) + k)$ y $G = G_1(\mathbf{n}\cdot\omega_i)\,G_1(\mathbf{n}\cdot\omega_o)$. Karis usa $k = (\text{rugosidad} + 1)^2 / 8$ para luces puntuales.

El **flujo metalizado-rugosidad** (*metallic-roughness workflow*) usa dos números por material, entre 0 y 1: la **rugosidad** (*roughness*: qué tan ancho es el brillo) y el **metalizado**. Un **dieléctrico** (*dielectric*: plástico, madera, la tetera) refleja un 4 % en el frente ($F_0 = 0{,}04$) y el resto de la luz entra, rebota y sale por todas partes: es difuso, con el color base. Un metal refleja de verdad (su $F_0$ es el color base) y no tiene difuso: toda su luz sale por el brillo, y con el color del metal.

```
// Cook-Torrance con GGX, Schlick y Smith. Devuelve el color de un punto; la luz tiene intensidad π,
// para que el difuso sea el mismo kd · N·L de Blinn-Phong.
function sombrearPBR(p, n, v, luz, base, rugosidad, metalizado) {
  var l = normalizar(restar(luz, p)), h = normalizar(sumar(l, v));
  var nl = Math.max(punto(n, l), 1e-4), nv = Math.max(punto(n, v), 1e-4);
  var nh = Math.max(punto(n, h), 0), vh = Math.max(punto(v, h), 0);
  var alfa = rugosidad * rugosidad, k = (rugosidad + 1) * (rugosidad + 1) / 8;
  var d = nh * nh * (alfa * alfa - 1) + 1;
  var D = alfa * alfa / (Math.PI * d * d);                                  // GGX
  var G = (nl / (nl * (1 - k) + k)) * (nv / (nv * (1 - k) + k));            // Smith
  return base.map(function (c) {
    var f0 = 0.04 * (1 - metalizado) + c * metalizado;                      // reflectancia en el frente
    var F = f0 + (1 - f0) * Math.pow(1 - vh, 5);                            // Schlick
    var difuso = c * (1 - metalizado) / Math.PI, especular = D * F * G / (4 * nl * nv);
    return 0.1 * c * (1 - metalizado) + Math.PI * nl * (difuso + especular);
  });
}
```

El brillo de GGX tiene un núcleo y una cola. Con la distribución $D$ en tres rugosidades, y con Blinn-Phong normalizado de exponente 128 (con $D = (n+2)/(2\pi)\,\cos^n\theta$) como referencia:

| Ángulo entre $\mathbf{n}$ y $\mathbf{h}$ | GGX, rugosidad 0,1 | GGX, rugosidad 0,35 | GGX, rugosidad 0,8 | Blinn-Phong, $n = 128$ |
|---|---|---|---|---|
| 0° | 3.183 | 21,2 | 0,777 | 20,7 |
| 10° | 0,0348 | 2,39 | 0,714 | 2,92 |
| 30° | 0,00051 | 0,0700 | 0,420 | $2 \cdot 10^{-7}$ |

Con rugosidad 0,35 ($\alpha = 0{,}1225$), GGX y Blinn-Phong de $n = 128$ casi coinciden en el centro y a 10°: $n \approx 2/\alpha^2 - 2 = 131$ es la correspondencia aproximada entre ambos. Pero a 30° GGX vale 0,07 y Blinn-Phong, unas 300.000 veces menos: GGX tiene una **cola larga**, y por eso los materiales PBR tienen un halo suave alrededor del brillo, más parecido a una superficie real. En el centro del brillo de la tetera, con el material del curso, Blinn-Phong da en lineal (1,21; 0,69; 0,54), sRGB (255; 216; 195), y el PBR de rugosidad 0,35 da (1,40; 0,88; 0,74), sRGB (255; 242; 223): más claro: el brillo del PBR vale 0,70 y el de Blinn-Phong 0,50.

La conservación de energía de la sección 2 se verifica también aquí. El albedo direccional del lóbulo especular, con $F = 1$, es:

| Rugosidad | 0,1 | 0,35 | 0,8 |
|---|---|---|---|
| Mirando de frente (0°) | 1,001 | 0,958 | 0,515 |
| A 60° | 0,749 | 0,645 | 0,491 |

Nunca pasa de 1 (el 1,001 es el error de la cuadratura numérica), pero con rugosidad alta pierde casi la mitad de la energía: el modelo de un solo rebote entre microfacetas ignora la luz que rebota dos veces dentro de la rugosidad. Las correcciones de **dispersión múltiple** (*multiple scattering*) de Kulla y Conty (2017) devuelven esa energía; los motores actuales las incluyen.

> **Laboratorio interactivo: Mueve la rugosidad y el metalizado de un material PBR y compara con Blinn-Phong**
>
> Con los valores por omisión, la esfera de la izquierda es Blinn-Phong con n = 128 y la de la derecha, PBR con rugosidad 0,35: brillos parecidos, pero el PBR tiene un halo más suave. Sube el metalizado a 1: el color difuso desaparece y el brillo toma el color de la tetera. Baja la rugosidad a 0,1: el brillo se vuelve un punto blanco recortado. Mira la gráfica de abajo: es la forma del lóbulo de cada modelo. Usa «Igualar el exponente a la rugosidad» para ver cuánto se parecen.
>
> La cámara es la del curso (ojo en (0; 4; 9)) mirando a la esfera de radio 1 del capítulo 6, con el campo de visión cerrado a 17°. La luz es la del curso, puntual en (5; 8; 6) y de intensidad 1 (en el PBR, de intensidad π, para que el término difuso sea el mismo kd · N·L). Se calcula en lineal y se convierte a sRGB al final, con recorte. El color base es el de la tetera, #D9773B; el dieléctrico tiene F0 = 0,04 y el metal usa el color base como F0. Esta escena no tiene luz de entorno: un metal solo brilla donde su reflejo toca la luz puntual, y por eso, fuera del brillo, se ve casi negro.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-lab-2

### Práctica (en la terminal): Comprueba que un material basado en física conserva la energía

Vas a guardar un programa de Node.js de unas 30 líneas que calcula, con una integral numérica sobre el hemisferio, el albedo direccional del lóbulo especular de GGX para varias rugosidades. Guárdalo como `albedo_ggx.js`. Solo hace cuentas; no toca archivos. Necesitas Node.js 18 o posterior.

```
// albedo_ggx.js: el albedo direccional del lóbulo especular de GGX (F = 1) para varias rugosidades
function ggx(nh, a) { var d = nh * nh * (a * a - 1) + 1; return a * a / (Math.PI * d * d); }
function g1(x, k) { return x / (x * (1 - k) + k); }
function albedo(rug, anguloVista) {
  var a = rug * rug, k = (rug + 1) * (rug + 1) / 8, nv = Math.cos(anguloVista), v = [Math.sin(anguloVista), 0, nv];
  var mt = 600, mp = 600, suma = 0;
  for (var i = 0; i < mt; i++) for (var j = 0; j < mp; j++) {
    var th = (i + 0.5) / mt * Math.PI / 2, fi = (j + 0.5) / mp * 2 * Math.PI;
    var l = [Math.sin(th) * Math.cos(fi), Math.sin(th) * Math.sin(fi), Math.cos(th)];
    var h = [l[0] + v[0], l[1] + v[1], l[2] + v[2]], lh = Math.hypot(h[0], h[1], h[2]), nh = h[2] / lh;
    var f = ggx(nh, a) * g1(l[2], k) * g1(nv, k) / (4 * l[2] * nv);   // D · G / (4 n·l n·v), con F = 1
    suma += f * l[2] * Math.sin(th) * (Math.PI / 2 / mt) * (2 * Math.PI / mp);
  }
  return suma;
}
[0.1, 0.35, 0.8].forEach(function (r) {
  console.log("rugosidad", r, " de frente:", albedo(r, 0).toFixed(3), " a 60 grados:", albedo(r, Math.PI / 3).toFixed(3));
});
```

```
node albedo_ggx.js
```

**Qué observar:** que ningún valor pasa de 1 (salvo un 1,001 por el error de la integral numérica), y que baja cuando la rugosidad sube: con 0,8 y de frente se pierde casi la mitad de la energía (0,515), porque el modelo no cuenta la luz que rebota dos veces entre microfacetas. Cambia `mt` y `mp` a 100 y mira cómo se mueven los decimales con la rugosidad 0,1, de lóbulo muy estrecho.

## Trazado de rayos en tiempo real y eliminación de ruido, como ejemplos del mercado

El trazado de caminos de este capítulo es el que usan las películas: los renderizadores de producción de Pixar (RenderMan), Autodesk (Arnold) y Blender (Cycles) son trazadores de caminos de la familia que acabas de ver. Una imagen de cine lleva cientos de muestras por píxel y minutos u horas por cuadro.

Un videojuego tiene 16,7 milisegundos. En Full HD (*high definition*, 1.920 × 1.080 píxeles) a 60 cuadros por segundo hay 124,4 millones de píxeles por segundo, y con una sola muestra por píxel serían 124 millones de caminos por segundo: unas 124 veces lo que hace el laboratorio de este capítulo en un navegador (del orden de un millón por segundo). Cerrar esa brecha tomó dos cosas, hardware y un truco.

**Hardware.** En 2018 Microsoft anunció **DirectX Raytracing** (DXR) y NVIDIA lanzó la serie GeForce RTX (RTX es la marca de NVIDIA para sus tarjetas con trazado de rayos), con unidades de función fija, los núcleos RT (*RT cores*), que recorren jerarquías de cajas envolventes (la BVH, *bounding volume hierarchy*, del capítulo 10) y prueban triángulos sin gastar instrucciones del procesador. En 2020 llegaron las extensiones de Vulkan Ray Tracing, y AMD y Apple también agregaron aceleración de rayos en sus GPU (*graphics processing units*). Cómo es una GPU por dentro está en [La GPU por dentro](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html).

**Un truco, o dos.** Con una o dos muestras por píxel la imagen es pura nieve. Se arregla con un **eliminador de ruido** (*denoiser*) que combina tres cosas: la acumulación de cuadros anteriores (con vectores de movimiento para seguir los objetos), los datos baratos de un pase de rasterizado (normales, albedo y profundidad, el *G-buffer* del [capítulo 9](https://aaramirez.github.io/computacion-grafica/09-webgpu.html)) para no desenfocar los bordes, y un filtro que promedia vecinos. Los filtros hechos a mano, como SVGF (*spatiotemporal variance-guided filtering*, 2017), fueron los primeros; hoy lo hacen **redes neuronales**: OptiX Denoiser de NVIDIA (2017), Intel Open Image Denoise (de código abierto) y, en tiempo real, DLSS Ray Reconstruction (2023; DLSS es *deep learning super sampling*). Las redes convolucionales que hay por dentro están en [Redes convolucionales](https://aaramirez.github.io/aprendizaje-profundo/06-redes-convolucionales.html).

*Diagrama: **El *pipeline* del trazado de rayos en tiempo real.** De izquierda a derecha, lo que hace un cuadro: un pase de rasterizado hace el G-buffer, el hardware traza una o dos muestras por píxel, el resultado es una imagen ruidosa, el eliminador de ruido la limpia con ayuda del G-buffer y de los cuadros anteriores, y el mapeo de tonos del capítulo 5 la prepara para la pantalla. Debajo de cada etapa, ejemplos del mercado.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html#11-diagrama-7))

Además del ruido, hay que repartir los rayos. Con millones de luces en una escena, muestrear una al azar da más ruido que ninguna otra cosa, y **ReSTIR** (*reservoir-based spatiotemporal importance resampling*; Bitterli y colegas, 2020) reutiliza las mejores muestras de luz entre píxeles vecinos y cuadros sucesivos. Con eso, algunos juegos ya trazan caminos completos (*Quake II RTX*, 2019); el enfoque habitual es **híbrido**: rasterizar lo primario y trazar solo lo que el rasterizado hace mal, como sombras suaves, reflejos o luz indirecta.

> **En la práctica.** **Dónde vive la idea.** Los materiales PBR son hoy el idioma común de los gráficos: el formato glTF 2.0 (*GL Transmission Format*; Khronos, 2017) define sus materiales con un color base, un metalizado y una rugosidad, igual que Unreal Engine, Unity, Blender (el nodo *Principled BSDF*, basado en el modelo de Disney; la BSDF, *bidirectional scattering distribution function*, es la BRDF ampliada a la luz que atraviesa el material) y three.js (`MeshStandardMaterial`, que usa GGX, Schlick y Smith). Si lo exportas de Blender y lo abres en un visor de glTF, el material se ve igual. El trazado de caminos es el estándar en el cine y en el diseño, y la caja de Cornell sigue en los artículos de investigación como escena de prueba: si tu algoritmo de luz no sangra el color de las paredes, falla.

## La idea clave

La luz de un punto es la **integral** de la que le llega de todas las direcciones, ponderada por la BRDF y el coseno ($L_o = L_e + \int f_r L_i \cos\theta\, d\omega_i$), y como la luz que llega sale de otros puntos, la ecuación se muerde la cola: eso es la iluminación global. Una BRDF física es positiva, recíproca y no crea energía; el difuso de Lambert es $\rho/\pi$, y Blinn-Phong pierde energía a medida que su brillo se estrecha. **Monte Carlo** la estima con caminos al azar, un rebote por vez, y el error baja con $1/\sqrt{N}$: la mitad del ruido cuesta cuatro veces más muestras. Para bajarlo sin sesgo, se muestrea **por importancia** (por coseno, la luz misma) y se corta con **ruleta rusa**: en la caja de Cornell, muestrear la luz baja el ruido unas 7,5 veces a las 256 muestras. Los **materiales PBR** de microfacetas, $D F G / (4 (\mathbf{n}\cdot\omega_i)(\mathbf{n}\cdot\omega_o))$ con GGX, Schlick y Smith, tienen un brillo con cola larga y dos parámetros, rugosidad y metalizado. En tiempo real se traza una o dos muestras y un eliminador de ruido hace el resto.

## Pruébate

### Pruébate

- **¿Por qué se dice que la ecuación de renderizado es recursiva, y qué hace el trazador de caminos para que el cálculo termine?**
  Respuesta: Porque la luz que llega a un punto, $L_i$, es la que sale de otro punto, $L_o$, que a su vez depende de la que le llega, y así sin fin. El trazador lo corta con un máximo de rebotes o con ruleta rusa, y en vez de sumar todas las direcciones elige una por rebote.
- **¿Cuál es la BRDF de una pared de Lambert con albedo 0,725, y cuánto vale su integral con el coseno?**
  Respuesta: $f_r = 0{,}725/\pi = 0{,}2308\ \text{sr}^{-1}$. Su integral con el coseno, el albedo direccional, es $0{,}2308 \cdot \pi = 0{,}725$, menor que 1: conserva energía.
- **Estimas $\int \cos\theta\, d\omega$ con muestreo uniforme y 64 muestras. ¿Cuál es el desvío esperado de la estimación y cuál sería con muestreo por coseno?**
  Respuesta: Uniforme: $1{,}8138/\sqrt{64} = 0{,}2267$. Por coseno: 0, porque cada muestra vale exactamente $\pi$.
- **Un píxel de la caja de Cornell tiene un ruido relativo de 0,25 con 16 muestras. ¿Cuántas necesitas para bajarlo a 0,0625?**
  Respuesta: El error es proporcional a $1/\sqrt{N}$: para dividirlo por 4 hay que multiplicar las muestras por 16, es decir, 256.
- **La ruleta rusa mata un camino con probabilidad 0,5 y, si sobrevive, divide su aporte entre 0,5. ¿Por qué no sesga el resultado?**
  Respuesta: Porque el valor esperado queda igual: $0{,}5 \cdot (x/0{,}5) + 0{,}5 \cdot 0 = x$. Lo que cambia es la varianza, no la media.
- **Un material tiene metalizado 1 y color base (0,69; 0,18; 0,04) en lineal. ¿Cuánto vale su color difuso y cuánto su $F_0$?**
  Respuesta: Su color difuso es 0, porque se multiplica por $(1 - \text{metalizado})$; su $F_0$ es el color base, (0,69; 0,18; 0,04). Todo su color sale por el brillo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las secuencias de baja discrepancia (Sobol, Halton) y el muestreo estratificado, y por qué bajan el ruido más rápido que el azar puro?
   Pista: busca «low discrepancy sequence Sobol rendering stratified sampling quasi-Monte Carlo».
2. ¿Cómo se calculan los pesos de la *balance heuristic* de Veach y Guibas, y por qué la combinación de muestrear la BRDF y la luz tiene menos varianza que cada estrategia sola?
   Pista: busca «Veach Guibas optimally combining sampling techniques balance heuristic».
3. ¿Cómo se construye la tabla de compensación de energía de Kulla y Conty y qué guarda para devolver la energía que pierde un solo rebote?
   Pista: busca «Kulla Conty multiple scattering microfacet energy compensation».
4. ¿Qué son los mapas de luz (*lightmaps*) y las sondas de luz, y cuándo conviene precalcular la iluminación global en vez de trazarla?
   Pista: busca «lightmap light probes baked global illumination spherical harmonics».
5. ¿Qué es un reservorio en ReSTIR y de dónde sale el sesgo al reutilizar muestras de píxeles vecinos?
   Pista: busca «ReSTIR Bitterli spatiotemporal reservoir resampling».

## Para saber más

### Para saber más

- [Wikipedia, «Rendering equation»](https://en.wikipedia.org/wiki/Rendering_equation) · la ecuación, su historia y sus variantes, en inglés
- [Pharr, Jakob y Humphreys, Physically Based Rendering: From Theory to Implementation, cuarta edición](https://pbr-book.org/4ed/contents) · el libro de referencia, completo y gratuito en línea, en inglés
- [Karis, «Real Shading in Unreal Engine 4» (2013)](https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf) · de dónde salen la GGX, la Schlick y la Smith del capítulo, en inglés
- [Burley, «Physically-Based Shading at Disney» (2012)](https://media.disneyanimation.com/uploads/production/publication_asset/48/asset/s2012_pbs_disney_brdf_notes_v3.pdf) · el origen del flujo de rugosidad y metalizado, en inglés
- [Walter, Marschner, Li y Torrance, «Microfacet Models for Refraction through Rough Surfaces» (2007)](https://www.graphics.cornell.edu/~bjw/microfacetbsdf.pdf) · donde se bautizó GGX, en inglés
- [Shirley, «Ray Tracing: The Rest of Your Life»](https://raytracing.github.io/books/RayTracingTheRestOfYourLife.html) · un trazador de caminos paso a paso, con muestreo por importancia, en inglés
- [Intel Open Image Denoise](https://www.openimagedenoise.org/) · el eliminador de ruido de código abierto mencionado en el capítulo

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

---

# Animación y física básica

*Una pelota que cae desde 5 metros tarda exactamente 1,0102 segundos en tocar el piso, y la misma pelota, simulada con el método más ingenuo y 60 pasos por segundo, rebota cada vez un poco más alto: en 10 segundos gana energía de la nada y llega a 67,05 julios por kilogramo cuando solo tenía 49. Cambiar dos líneas de orden en el código lo arregla. Este capítulo trata de cómo se mueven las cosas en una imagen que cambia 60 veces por segundo: cuadros clave, rotaciones que no se tuercen, esqueletos que deforman una malla, integradores numéricos y colisiones. Al final, todo el curso se junta en una escena que se mueve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cuadros clave e interpolación; curvas de suavizado

Un artista no dibuja los 24 cuadros por segundo de una película uno por uno. Dibuja las poses importantes, los **cuadros clave** (*keyframes*), y deja que un asistente, antes una persona y hoy el programa, dibuje los que faltan en medio. Esos cuadros intermedios se llaman *in-betweens*, y calcularlos es **interpolar**: dados el valor de un atributo en el cuadro clave A y en el B, calcular su valor en cualquier momento entre los dos.

> **Imagínalo así.** Un tren sale de una estación a las 10:00 y debe llegar a la siguiente a las 10:10. Los horarios de las estaciones son los cuadros clave. Lo que falta es decidir cómo se mueve el tren entre ambas: a velocidad constante desde la salida hasta el frenazo, o acelerando con suavidad al arrancar y frenando con suavidad al llegar. Los pasajeros notan la diferencia, aunque el horario sea el mismo.

Lo que se anima no es solo la posición: puede ser cualquier número del programa (el ángulo de una articulación, el color de una luz, la escala de un objeto, el campo de visión de la cámara). Cada atributo animado es una **pista** (*track*), una lista de pares (tiempo, valor) ordenada por tiempo. Para evaluar la pista en un momento $t$ se busca el par de cuadros clave que lo rodean, $(t_0, v_0)$ y $(t_1, v_1)$, se normaliza el tiempo a $u = (t - t_0)/(t_1 - t_0)$, que va de 0 a 1, y se mezcla:

$$
v(t) = v_0 + (v_1 - v_0)\,f(u)
$$

La función $f$ es el **suavizado** (*easing*). Con $f(u) = u$, la interpolación es **lineal**: velocidad constante dentro de cada tramo y un cambio brusco de velocidad en cada cuadro clave, que se nota como un «tirón». Con una $f$ que arranca y termina con pendiente cero, el movimiento acelera y frena con suavidad. La más usada es la **cúbica de entrada y salida** (*ease in-out*, también llamada *smoothstep*):

$$
f(u) = 3u^2 - 2u^3
$$

En $u = 0{,}25$ vale $3(0{,}0625) - 2(0{,}015625) = 0{,}1563$: a un cuarto del tiempo, solo se ha recorrido el 15,6 % de la distancia, porque todavía está arrancando. Existen también el suavizado de entrada ($u^2$, arranca lento y termina a toda velocidad), el de salida ($1 - (1 - u)^2$, al revés), y decenas más (rebote, elástico) que catalogó Robert Penner (sus ecuaciones circulan desde 2001 y las recogió en su libro de 2002) y que hoy están en CSS, en los motores de juegos y en las bibliotecas de animación.

*Diagrama: **Cuadros clave y suavizado.** A la izquierda, una posición con cuatro cuadros clave (0, 4, 1,5 y 3 en los segundos 0, 1, 2 y 3): la interpolación lineal (gris punteada) tiene esquinas de velocidad en cada cuadro clave, mientras que la de entrada y salida (verde) llega a cada uno con velocidad cero. A la derecha, las curvas de suavizado, con su valor en $u = 0{,}25$: 0,25 (lineal), 0,0625, 0,4375 y 0,1563.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-1))

Hay una limitación: una interpolación por tramos para en cada cuadro clave, porque cada tramo termina con velocidad cero. Para que un objeto **pase** por varios puntos sin detenerse se usan curvas que enlazan los tramos, y son las del [capítulo 12](https://aaramirez.github.io/computacion-grafica/12-curvas-y-superficies.html): una Bézier cúbica por tramo, con las tangentes de los extremos alineadas (continuidad $C^1$), o la **spline de Catmull-Rom**, que pasa por todos los puntos sin necesidad de puntos de control aparte. En una animación, los editores muestran justo esto: una curva por atributo, que el artista deforma arrastrando manijas de Bézier.

```
// Evalúa una pista de cuadros clave [{t, v}, ...] ordenada por tiempo, con suavizado de entrada y salida
function evaluarPista(pista, t) {
  if (t <= pista[0].t) return pista[0].v;
  for (let i = 0; i < pista.length - 1; i++) {
    const a = pista[i], b = pista[i + 1];
    if (t <= b.t) {
      const u = (t - a.t) / (b.t - a.t);
      const f = 3 * u * u - 2 * u * u * u;        // el suavizado
      return a.v + (b.v - a.v) * f;
    }
  }
  return pista[pista.length - 1].v;
}
```

## Interpolar rotaciones: *slerp* con cuaterniones

Para los números sueltos, mezclar con $(1 - u)\,v_0 + u\,v_1$ funciona. Para las **rotaciones** no. Los ángulos de Euler se interpolan mal (se tuercen y sufren el bloqueo del cardán, [capítulo 2](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html)), y mezclar dos matrices de rotación elemento por elemento da una matriz que ya no es una rotación (se encoge o se deforma). Ya hay una representación que sí sirve: el **cuaternión unitario** (*unit quaternion*) $q = (\cos\tfrac\theta2;\ \sin\tfrac\theta2\,\mathbf{u})$, que el capítulo 2 presentó. Aquí solo hace falta saber que una rotación es un punto sobre una esfera de cuatro dimensiones de radio 1, y que **interpolar una rotación es caminar sobre esa esfera**.

El camino más corto entre dos puntos de una esfera es el arco de círculo máximo que los une, y recorrerlo con velocidad angular constante es la **interpolación lineal esférica** (*spherical linear interpolation*, **slerp**), propuesta para animación por Ken Shoemake en 1985:

$$
\text{slerp}(q_0, q_1, t) = \frac{\sin((1 - t)\,\Omega)}{\sin\Omega}\,q_0 + \frac{\sin(t\,\Omega)}{\sin\Omega}\,q_1, \qquad \cos\Omega = q_0 \cdot q_1
$$

$\Omega$ es el ángulo entre los dos cuaterniones como vectores de cuatro componentes. Con la rotación de 0° (el cuaternión $(1; 0; 0; 0)$) y la de 90° alrededor de $y$ ($(0{,}7071; 0; 0{,}7071; 0)$), $\Omega = 45°$ y en $t = 0{,}5$ sale $(0{,}9239; 0; 0{,}3827; 0)$: la rotación de 45° alrededor de $y$, justo a la mitad.

> **Imagínalo así.** Un avión que vuela de una ciudad a otra sigue un arco de círculo máximo, y no una recta que atravesaría la Tierra. Si imaginamos que la ruta recta fuera un túnel, el avión llegaría más rápido, pero **ya no estaría sobre la superficie**. La interpolación lineal de cuaterniones ($(1 - t)\,q_0 + t\,q_1$) es ese túnel: sus puntos intermedios quedan dentro de la esfera, con largo menor que 1, y hay que reescalarlos.

*Diagrama: **Slerp frente a lerp.** Un corte del espacio de cuaterniones unitarios entre las rotaciones de 0° y de 90° alrededor de $y$. El arco verde (slerp) tiene puntos igualmente espaciados en ángulo: 22,5°, 45° y 67,5° en $t = 0{,}25$, $0{,}5$ y $0{,}75$. La cuerda naranja (lerp) tiene puntos igualmente espaciados sobre la cuerda, dentro de la esfera: su largo en $t = 0{,}5$ es 0,9239. Al normalizarlos, dan rotaciones de 21,6°, 45° y 68,4°: el camino es el mismo, pero la velocidad angular no es constante.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-2))

La alternativa barata es **nlerp** (*normalized lerp*): mezclar linealmente y **normalizar** el resultado. Recorre el mismo camino, pero con velocidad angular algo irregular (en el ejemplo, 21,6° en lugar de 22,5° a un cuarto del tiempo), y para ángulos pequeños la diferencia no se nota. Muchos motores usan nlerp para mezclar animaciones y slerp para cuando la velocidad angular importa (una cámara que gira).

Hay dos detalles que se olvidan seguido. Primero, $q$ y $-q$ representan **la misma rotación**: si el producto punto $q_0 \cdot q_1$ es negativo, el arco largo da la vuelta por el otro lado, y se corrige negando $q_1$ para tomar el camino corto. Segundo, cuando $\Omega$ es casi cero, $\sin\Omega$ vale casi cero y la división es inestable: se cambia a nlerp.

```
// Cuaterniones como [w, x, y, z]; q0 y q1 unitarios
function slerp(q0, q1, t) {
  let d = q0[0] * q1[0] + q0[1] * q1[1] + q0[2] * q1[2] + q0[3] * q1[3];
  if (d < 0) { q1 = q1.map((c) => -c); d = -d; }              // camino corto
  let a, b;
  if (d > 0.9995) { a = 1 - t; b = t; }                         // casi iguales: nlerp
  else {
    const omega = Math.acos(d), s = Math.sin(omega);
    a = Math.sin((1 - t) * omega) / s;
    b = Math.sin(t * omega) / s;
  }
  const q = q0.map((c, i) => a * c + b * q1[i]);
  const largo = Math.hypot(...q);
  return q.map((c) => c / largo);
}
```

En la escena del curso, un cuadro clave de la tetera lleva una posición, una escala y un cuaternión. Las posiciones y las escalas se interpolan con la pista de la sección anterior, y los cuaterniones con slerp; luego se convierten en una matriz de modelo para la cadena de matrices del [capítulo 3](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html).

## Esqueletos y *skinning*

Animar un personaje moviendo sus miles de vértices uno por uno es imposible. En su lugar, se anima un **esqueleto** (*skeleton*), un puñado de **huesos** (*bones*) organizados en jerarquía, y se hace que la malla del cuerpo (la **piel**, *skin*) siga a los huesos. Una pose del esqueleto necesita un ángulo por articulación, no una posición por vértice: una mano humana tiene 27 huesos y su malla puede tener decenas de miles de vértices.

El esqueleto es la jerarquía de transformaciones que ya conocemos del [capítulo 2](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html) (el brazo que mueve a la mano): cada hueso guarda una rotación relativa a su padre, y la matriz de un hueso en el mundo es la matriz del padre por la suya. Recorrer la jerarquía de la raíz a las hojas se llama **cinemática directa** (*forward kinematics*); el problema contrario, dónde poner los ángulos para que la mano llegue a un punto, es la **cinemática inversa** (*inverse kinematics*), que se trata en [Robótica, cap. 4 «Cinemática inversa y el jacobiano»](https://aaramirez.github.io/robotica/04-cinematica-inversa.html).

La conexión entre huesos y malla se llama **revestimiento** (*skinning*) y su versión estándar es la **mezcla lineal de huesos** (*linear blend skinning*, LBS):

1. En la **pose de reposo** (*bind pose*), cada hueso $i$ tiene una matriz de mundo $B_i$, y cada vértice guarda su posición $v$ y unos **pesos** $w_i$ que dicen cuánto lo mueve cada hueso (suman 1; la mayoría de los vértices tienen uno o dos pesos distintos de cero, y por convención de formatos como glTF, el formato abierto de Khronos para escenas 3D, *graphics library transmission format*, hasta cuatro).
2. En una pose cualquiera, el hueso $i$ tiene una matriz de mundo $M_i$. La transformación que lleva un punto de la pose de reposo a la pose actual **de ese hueso** es $M_i\,B_i^{-1}$: «deshaz la pose de reposo, aplica la actual».
3. El vértice se mueve a la mezcla de lo que le diría cada hueso:

$$
v' = \sum_i w_i\,M_i\,B_i^{-1}\,v
$$

*Diagrama: **Skinning con dos huesos.** Dos huesos de largo 2. A la izquierda, la pose de reposo con los vértices coloreados por sus pesos (rojo: solo el hueso 1; naranja: solo el 2; violeta: mezcla). A la derecha, el codo doblado 90°. El vértice de la cara superior en la articulación, $(2;\ 0{,}5)$, con pesos $(0{,}5;\ 0{,}5)$, seguiría al hueso 1 hasta $(2;\ 0{,}5)$ y al hueso 2 hasta $(1{,}5;\ 0)$; la mezcla lo deja en $(1{,}75;\ 0{,}25)$, más cerca del eje: la piel se aplasta en el interior del doblez.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-3))

Con el vértice de la figura, a la mitad entre los dos huesos, la mezcla es el promedio $(0{,}5\cdot(2;\ 0{,}5) + 0{,}5\cdot(1{,}5;\ 0)) = (1{,}75;\ 0{,}25)$. Está a 0,35 del centro de la articulación y antes estaba a 0,5: el brazo, en esa sección, se vuelve más delgado. Esa **pérdida de volumen** (*volume collapse*) y su pariente el «caramelo» (*candy wrapper*, cuando un antebrazo se tuerce y la piel se retuerce hasta cerrarse sobre sí misma) son los defectos conocidos de LBS. Se arreglan con **huesos de corrección**, con **formas de mezcla** (*blend shapes*) que se activan según la pose o con **skinning por cuaterniones duales** (*dual quaternion skinning*, Kavan y otros, 2007), que mezcla rotaciones en lugar de matrices. Aun así, LBS sigue siendo el estándar por su simplicidad.

El *skinning* es muy barato para la **GPU** (*graphics processing unit*, unidad de procesamiento gráfico), y por eso se hace allí: la **paleta de matrices** (*matrix palette*) $M_i\,B_i^{-1}$ de todos los huesos va a un `uniform` (lo del [capítulo 8](https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html)), cada vértice trae sus cuatro índices de hueso y sus cuatro pesos como atributos, y el *shader* de vértices calcula la suma. La **CPU** (*central processing unit*, procesador central) solo evalúa las poses (cinemática directa y las pistas de animación), unas decenas de matrices por personaje.

```
// LBS en el renderizador del curso. S[i] = mundo[i] · inversa(reposo[i]); cada vértice trae {p: [x, y, z], hueso: [..], peso: [..]}
function deformarVertice(v, S) {
  const r = [0, 0, 0];
  for (let k = 0; k < v.hueso.length; k++) {
    const q = aplicar(S[v.hueso[k]], [v.p[0], v.p[1], v.p[2], 1]);   // aplicar de mat.js
    r[0] += v.peso[k] * q[0]; r[1] += v.peso[k] * q[1]; r[2] += v.peso[k] * q[2];
  }
  return r;
}
```

Las normales se transforman igual, con la inversa transpuesta de la mezcla (cuidado del capítulo 2); en la práctica se mezclan las normales de cada hueso y se normaliza.

> **Laboratorio interactivo: Un personaje de palitos con *skinning*: mueve los huesos y mira deformarse la malla**
>
> Dobla el codo 90° o más con la mezcla lineal y mira el interior del doblez: el grosor de la piel baja (la lectura lo dice). Cambia a «Rígida»: cada vértice sigue a un solo hueso y la piel se parte en la articulación. Activa «Pesos» para ver cómo se reparte la influencia cerca del codo y de la rodilla, y «Animar» para ver el movimiento completo.
>
> Cada vértice de la malla guarda, en reposo, hasta dos pesos: cuánto sigue a cada hueso. Cerca de una articulación los pesos se reparten y la piel se dobla de forma continua. Con «Rígida», cada vértice sigue a su hueso principal y la piel se parte en el codo y en la rodilla. Dobla el codo 90° o más: en la mezcla lineal, el interior del doblez se aplasta (se pierde volumen).
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-lab-3

## Integración numérica: Euler explícito, Euler semiimplícito y Verlet

La física de un objeto es una **ecuación diferencial** (*differential equation*): la aceleración depende de la posición y de la velocidad ($a = F(x, v)/m$), y de ella se quiere obtener cómo cambian la velocidad y la posición con el tiempo. Una computadora no sabe resolverla en general: la **integra por pasos** (*numerical integration*), avanzando un pequeño intervalo de tiempo $\Delta t$ (dt) cada vez. De la elección del método depende que la simulación sea creíble o que, de repente, explote.

La pelota del curso cae desde 5 m con $g = 9{,}8\ \text{m/s}^2$. Con cálculo exacto, tarda $\sqrt{2 \cdot 5/9{,}8} = 1{,}0102$ s y llega al piso con $9{,}899$ m/s, y la energía por kilogramo $E = g\,y + \tfrac12 v^2$ vale siempre 49 J/kg. Tres métodos, de menos a más recomendado:

**Euler explícito** (*explicit Euler*, el método ingenuo): usa la velocidad y la aceleración **del comienzo del paso**.

$$
x_{n+1} = x_n + v_n\,\Delta t, \qquad v_{n+1} = v_n + a(x_n)\,\Delta t
$$

**Euler semiimplícito** (*semi-implicit Euler*, o *symplectic Euler*, Euler simpléctico): actualiza primero la velocidad y **usa la nueva** para mover la posición. Es un cambio de orden de dos líneas:

$$
v_{n+1} = v_n + a(x_n)\,\Delta t, \qquad x_{n+1} = x_n + v_{n+1}\,\Delta t
$$

**Verlet** (por Loup Verlet, que lo usó en 1967 para simular moléculas): no guarda la velocidad, sino la posición anterior, y deduce el movimiento de ellas:

$$
x_{n+1} = 2\,x_n - x_{n-1} + a(x_n)\,\Delta t^2
$$

La velocidad, cuando hace falta, es $(x_n - x_{n-1})/\Delta t$. Este método es muy popular para telas y *ragdolls* (muñecos de trapo, cuerpos articulados que caen sin control) porque las restricciones se imponen moviendo posiciones directamente, y la velocidad queda bien sola; Thomas Jakobsen explicó en una charla de 2001 cómo lo usó en el motor de física del juego *Hitman: Codename 47*.

Medido con la pelota, 10 s simulados, con rebote perfectamente elástico, la energía máxima que alcanza en cada método (la inicial es 49,0):

| Paso dt | Euler explícito | Semiimplícito | Verlet |
|---|---|---|---|
| 1/60 s (0,0167) | 67,05 | 51,08 | 49,80 |
| 1/30 s (0,0333) | 79,52 | 50,60 | 51,91 |
| 0,1 s | 150,80 | 53,80 | 62,05 |

El Euler explícito inventa energía: la pelota rebota cada vez más alto, hasta unos 6,8 m con dt = 1/60 (67,05 / 9,8), y con dt = 0,1 llega a 150 J/kg, tres veces la inicial. Los otros dos se quedan acotados cerca de 49 (hasta 62 con dt = 0,1) sin acumular el error.

Para ver *por qué*, el sistema más simple es un resorte, que además aparece en telas y en cualquier cosa elástica. Una masa $m = 1$ kg en un resorte de rigidez $k = 100$ N/m oscila con frecuencia $\omega = \sqrt{k/m} = 10$ rad/s, período $2\pi/\omega = 0{,}6283$ s. Su energía debería ser constante. Pero un paso de Euler explícito multiplica la energía por

$$
1 + \omega^2\,\Delta t^2
$$

en **cada** paso: con dt = 1/60 es 1,0278, y en un segundo (60 pasos) la energía se multiplica por 5,18. Con dt = 1/30, por 1,1111 por paso y 23,59 en un segundo; con dt = 0,1, por 2,0 por paso y 1.024 en un segundo. No es mala suerte: es una propiedad del método, que **siempre** agrega energía a un oscilador, y por eso el resorte se «dispara».

*Diagrama: **Plano de fase del resorte.** Posición en horizontal y velocidad dividida entre $\omega$ en vertical; la solución exacta es un círculo de radio 1. Con dt = 1/60 durante 2 s, Euler explícito (rosado) se aleja en espiral hasta radio 5,2 (energía por 26,8); el semiimplícito (verde) da una elipse cerrada, casi el círculo. A la derecha, el factor de energía de Euler explícito para cada dt.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-4))

El Euler semiimplícito es **simpléctico**: no conserva exactamente la energía, pero la oscila alrededor del valor correcto sin acumular error. Su límite es la estabilidad: sigue acotado **mientras $\omega\,\Delta t < 2$**. Con $\omega = 10$ el paso máximo es 0,2 s. En el borde, con dt = 0,2 ($\omega\,\Delta t = 2$), el semiimplícito ya diverge (221 veces la energía en 1 s en el laboratorio) y Verlet, que con su arranque queda en 2,00, está al límite; con dt = 0,25 explotan los tres. Verlet tiene el mismo límite teórico. La regla práctica es que **el paso debe ser una fracción pequeña del período más corto** del sistema: con las cosas rígidas (telas con resortes fuertes), hay que bajar dt o pasar a métodos implícitos, que son estables con pasos grandes pero cuestan resolver un sistema de ecuaciones en cada paso (Baraff y Witkin, 1998). El método de Runge-Kutta de orden 4 es más preciso por paso, pero no es simpléctico y cuesta cuatro evaluaciones de la fuerza.

> **Laboratorio interactivo: Una pelota que rebota con Euler explícito, semiimplícito y Verlet: cambia el paso de tiempo y mira cuál explota**
>
> Con el paso por omisión (1/60 s) y rebote elástico, la lectura da la energía máxima en 10 s: 67,05 con Euler explícito, 51,08 con semiimplícito y 49,80 con Verlet (la inicial es 49,0). Sube dt hasta 0,1 y mira crecer la energía del explícito. Baja la restitución a 0,8 para ver la pelota perder altura. Cambia al resorte, donde el explícito se multiplica por 5,18 en 1 s con dt = 1/60 y con dt = 0,2 ($\omega\,\Delta t = 2$) solo el semiimplícito diverge (221 veces en 1 s; Verlet queda en 2,00) y con 0,25 explotan los tres.
>
> La simulación corre en tiempo real y avanza con el paso dt que elijas, sin interpolar: con pasos grandes se ve a saltos. La gráfica muestra la energía relativa a la inicial (en el resorte, en escala logarítmica); en un sistema sin pérdidas debería ser una línea horizontal. La lectura mide también, sin dibujar, 10 s simulados con el mismo paso.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-lab-1

### Práctica (en la terminal): Mide cuánta energía gana un resorte con Euler explícito y cuánta con el semiimplícito

Vas a guardar un programa de Node.js de unas 35 líneas que integra el resorte del capítulo (m = 1 kg, k = 100 N/m) durante un segundo con tres pasos de tiempo. Solo necesita Node.js. Guárdalo como `resorte.js`.

```
const w2 = 100; // k / m, con m = 1 kg y k = 100 N/m: omega = 10 rad/s

function energia(x, v) {
  return 0.5 * v * v + 0.5 * w2 * x * x;
}

function simular(metodo, dt, segundos) {
  let x = 1, v = 0;
  const pasos = Math.round(segundos / dt);
  for (let i = 0; i < pasos; i++) {
    if (metodo === "explicito") {
      const xAntes = x;
      x = x + v * dt;
      v = v - w2 * xAntes * dt;
    } else if (metodo === "semiimplicito") {
      v = v - w2 * x * dt;
      x = x + v * dt;
    }
  }
  return energia(x, v) / energia(1, 0);
}

for (const dt of [1 / 60, 1 / 30, 0.1]) {
  console.log("dt =", dt.toFixed(4), "s");
  console.log("  Euler explícito:     energía a 1 s =", simular("explicito", dt, 1).toFixed(2), "veces la inicial");
  console.log("  Euler semiimplícito: energía a 1 s =", simular("semiimplicito", dt, 1).toFixed(2), "veces la inicial");
}
```

```
node resorte.js
```

1. Compara las seis líneas de salida con los factores del capítulo.
2. Cambia el arreglo `[1 / 60, 1 / 30, 0.1]` por `[0.19, 0.2, 0.21]` y vuelve a correr: busca dónde el semiimplícito deja de ser estable.
3. Intercambia las dos líneas del caso `semiimplicito` (primero `x`, luego `v`) y mira que sigue estable: es la variante simpléctica con la posición primero, no el explícito.

**Qué observar:** con dt = 1/60, el explícito da 5,18 veces la energía inicial al cabo de 1 s, con 1/30 da 23,59 y con 0,1 da 1.024, como predice $(1 + \omega^2\,\Delta t^2)^{n}$. El semiimplícito se queda cerca de 1 (0,93; 0,86; 1,00): oscila alrededor de la energía correcta. Con `[0.19, 0.2, 0.21]` el semiimplícito da 1,23, 221,00 y 3.806,24: cerca de dt = 0,2 ($\omega\,\Delta t = 2$) pierde la estabilidad. Con las líneas intercambiadas, la energía a 1 s es 1,08, 1,18 y 2,00 (frente a 5,18, 23,59 y 1.024 del explícito): también queda acotada, porque es el otro Euler simpléctico. Node muestra los números con punto decimal.

## Partículas, resortes y telas

Un **sistema de partículas** (*particle system*) es el modelo físico más simple: puntos con masa, posición y velocidad, que no giran ni tienen forma. William Reeves lo inventó para el efecto de fuego de la película *Star Trek II* (1982) y lo publicó en 1983. Con partículas se hacen el humo, las chispas, la lluvia, y, con **fuerzas** entre ellas, objetos que se deforman.

La fuerza más usada es la del **resorte** (*spring*), la ley de Hooke: una partícula $i$ conectada a una $j$ con un resorte de largo de reposo $L$ y rigidez $k$ recibe

$$
\mathbf{f}_i = -k\,(|\mathbf{d}| - L)\,\hat{\mathbf{d}} - c\,\big((\mathbf{v}_i - \mathbf{v}_j)\cdot\hat{\mathbf{d}}\big)\,\hat{\mathbf{d}}, \qquad \mathbf{d} = \mathbf{x}_i - \mathbf{x}_j
$$

y $j$ recibe lo opuesto. El primer término tira de las partículas hacia la distancia de reposo; el segundo, con **coeficiente de amortiguamiento** $c$ (*damping*), frena la velocidad relativa a lo largo del resorte y evita que oscile para siempre.

> **Imagínalo así.** Piensa en una hamaca hecha de cuerdas elásticas: cada nudo es una partícula y cada cuerda, un resorte. Si dejas caer una pelota sobre ella, los nudos cercanos bajan, jalan a sus vecinos, y la deformación se reparte por toda la red. Si las cuerdas son muy rígidas, la hamaca casi no cede; si son blandas, se estira. Sin fricción, rebota un buen rato; con amortiguamiento, se asienta.

Una **tela** (*cloth*) es una malla de partículas en cuadrícula unidas por tres clases de resortes, como los describió Xavier Provot en 1995:

- **Estructurales** (*structural*): a los cuatro vecinos de arriba, abajo, izquierda y derecha. Sostienen el largo de la tela.
- **De corte** (*shear*): a las cuatro diagonales. Evitan que el cuadrado se deforme en rombo.
- **De flexión** (*bend*): a las partículas a dos lugares de distancia en línea recta. Resisten que la tela se pliegue.

*Diagrama: **Una tela de partículas y resortes.** A la izquierda, la partícula central de una cuadrícula con sus 12 resortes: 4 estructurales (azul), 4 de corte (naranja) y 4 de flexión (verde). A la derecha, el conteo de la tela de $20 \times 20$ del laboratorio: 760 estructurales, 722 de corte y 720 de flexión, 2.202 resortes para 400 partículas.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-5))

Para una malla de $20 \times 20$ partículas, 760 resortes estructurales ($2 \cdot 20 \cdot 19$), 722 de corte ($2 \cdot 19 \cdot 19$) y 720 de flexión ($2 \cdot 20 \cdot 18$) son 2.202 resortes. En cada paso se hace lo mismo para todos: se calcula la fuerza de cada resorte y se suma en sus dos partículas; se suma la gravedad; se integra con Euler semiimplícito. Cada paso es un recorrido de 2.202 resortes y 400 partículas, y tomar 600 pasos por segundo (10 por cuadro) cuesta del orden de 1,3 millones de resortes evaluados por segundo, que hasta un navegador soporta.

```
// Un paso de la tela, Euler semiimplícito. p, v, f: listas de [x, y, z] por partícula; resortes: {a, b, largo}
function pasoDeTela(p, v, f, resortes, masa, k, c, dt) {
  for (let i = 0; i < p.length; i++) f[i] = [0, -masa * 9.8, 0];          // gravedad
  for (const r of resortes) {
    const d = restar(p[r.a], p[r.b]), len = largo(d) || 1e-9, u = escalar(d, 1 / len);
    const vr = punto(restar(v[r.a], v[r.b]), u);                           // velocidad relativa a lo largo del resorte
    const fuerza = escalar(u, -k * (len - r.largo) - c * vr);
    f[r.a] = sumar(f[r.a], fuerza); f[r.b] = restar(f[r.b], fuerza);
  }
  for (let i = 0; i < p.length; i++) {
    v[i] = sumar(v[i], escalar(f[i], dt / masa));                         // primero la velocidad
    p[i] = sumar(p[i], escalar(v[i], dt));                                // luego la posición
  }
}
```

Los resortes fuertes obligan a pasos pequeños (la regla $\omega\,\Delta t < 2$ de la sección anterior), y por eso el laboratorio usa 600 pasos por segundo. Una alternativa muy popular en juegos es la **dinámica basada en posiciones** (*position-based dynamics*, Müller y otros, 2007): en lugar de fuerzas, se mueven las partículas directamente para cumplir las distancias, con Verlet por debajo, y es estable con rigidez infinita.

> **Laboratorio interactivo: Una tela de resortes que cae sobre una esfera: mueve la rigidez y el amortiguamiento**
>
> La tela de 20 × 20 partículas, con 2.202 resortes, cae sobre una esfera de radio 1 apoyada en el piso. Sube la rigidez: el estiramiento máximo de los resortes baja. Baja el amortiguamiento a 0: la tela rebota y se mece mucho más tiempo. Cuelga dos esquinas para ver cómo se acomoda. Con k = 1.500 y poco amortiguamiento se acerca al límite de estabilidad.
>
> La tela se simula con partículas de 0,05 kg, resortes estructurales, de corte y de flexión, Euler semiimplícito con 600 pasos por segundo y colisiones con la esfera y el piso; no hay colisión de la tela consigo misma. Con poca rigidez se estira como una goma; con mucha, se comporta casi como un trapo inextensible. Sin amortiguamiento, la tela rebota sobre la esfera mucho más tiempo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-lab-2

## Colisiones: detección y respuesta

Sin colisiones, la tela atravesaría la esfera y la pelota caería para siempre por el piso. Todo sistema de colisiones tiene dos tareas, que casi siempre se resuelven por separado.

La **detección** (*collision detection*) responde si dos objetos se tocan y, si se tocan, dónde, con qué normal y con cuánta profundidad. Para una partícula y una esfera de centro $c$ y radio $r$ es una resta y una comparación: hay colisión si $|p - c| < r$, la normal es $n = (p - c)/|p - c|$ y la profundidad es $r - |p - c|$. Para formas complicadas se necesita un buscador rápido. Comparar todos contra todos cuesta $n^2$; con **cajas envolventes** y **jerarquías** (la jerarquía de volúmenes envolventes, **BVH** por *bounding volume hierarchy*, del [capítulo 10](https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html) sirve también aquí) o con una **cuadrícula espacial**, solo se prueban los vecinos cercanos.

La **respuesta** (*collision response*) corrige el estado para que la colisión no ocurra o se resuelva con sentido físico. Con la partícula del curso adentro de una esfera hay dos arreglos:

1. **Corregir la posición**: llevar la partícula a la superficie, $p' = c + n\,r$.
2. **Corregir la velocidad**: quitar la componente que entra en la superficie y devolver una parte según el **coeficiente de restitución** (*coefficient of restitution*) $e$ (entre 0, un golpe sin rebote, y 1, un rebote perfectamente elástico):

$$
\mathbf{v}' = \mathbf{v} - (1 + e)\,(\mathbf{v}\cdot\mathbf{n})\,\mathbf{n} \quad \text{si } \mathbf{v}\cdot\mathbf{n} < 0
$$

Si $\mathbf{v} \cdot \mathbf{n} \ge 0$ la partícula ya se aleja y no se toca nada. Con una pelota que cae sobre el piso ($\mathbf{n} = (0;\ 1)$) a $\mathbf{v} = (0;\ -4)$ y $e = 0{,}5$ resulta $\mathbf{v}' = (0;\ 2)$: sube a la mitad de la velocidad. En el rebote de la pelota con $e = 0{,}8$, la altura de cada rebote es $e^2 = 0{,}64$ de la anterior: 5 m, 3,2 m, 2,05 m, 1,31 m.

*Diagrama: **Colisión de una partícula con una esfera.** La partícula $p = (0{,}3;\ 1{,}8)$ entró 0,146 en la esfera de centro $(0;\ 1)$ y radio 1. Paso 1: detectar (distancia 0,854 menor que 1). Paso 2: corregir la posición, que pasa a $(0{,}351;\ 1{,}936)$. Paso 3: corregir la velocidad, con $e = 0{,}5$: de $(0{,}5;\ -2)$ a $(1{,}394;\ 0{,}384)$.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-6))

Dos problemas clásicos. El primero es el **efecto túnel** (*tunneling*): un objeto rápido y pequeño puede estar de un lado de una pared delgada en un paso y del otro en el siguiente, sin que ninguna posición intermedia se compruebe. Con dt = 1/60 s, una bala a 100 m/s avanza 1,67 m por paso. Se resuelve con **detección continua de colisiones** (*continuous collision detection*), que prueba el segmento recorrido y no solo el punto final. El segundo es el **rozamiento**: la fuerza tangencial que se opone al deslizamiento, que se agrega a la respuesta; el laboratorio de la tela usa uno muy simple.

Los motores de física reales (por ejemplo, Bullet, PhysX o Box2D, como ejemplos del mercado) hacen lo mismo con muchos objetos a la vez, y resuelven todas las colisiones simultáneamente con un solucionador de restricciones (*constraint solver*), porque corregir una pareja puede empujar a otra.

## El renderizador completo: la escena del curso animada

Hasta aquí, cada capítulo mostró una pieza del renderizador. Falta juntarlas en el único lugar donde viven de verdad: el **bucle principal** (*main loop*). Un programa gráfico interactivo repite, para cada cuadro, tres trabajos: leer la entrada, **actualizar** el estado del mundo en el tiempo, y **dibujar** ese estado.

La pregunta que decide si el movimiento se ve bien es cuánto dura el paso de actualización. Los cuadros del navegador no llegan a intervalos exactos: `requestAnimationFrame` avisa antes de dibujar, a unos 16,7 ms en una pantalla de 60 Hz (hercios: 60 actualizaciones por segundo), pero con variaciones, y se detiene si la pestaña no se ve. Si la física usara el tiempo del cuadro como paso, el resultado dependería de la computadora (y vimos que el paso decide la estabilidad). La solución es el **paso de tiempo fijo** (*fixed timestep*): la física avanza siempre en pasos de dt, por ejemplo 1/60 s, y el bucle los acumula.

*Diagrama: **El bucle del renderizador animado.** Cada cuadro se mide el tiempo, se suma a un acumulador y se hacen tantos pasos de física de tamaño fijo como quepan (fuerzas, integración y colisiones). Con lo que sobra se calcula $\alpha$ = acumulador / dt, y se interpola entre el estado anterior y el actual antes de dibujar con las piezas del renderizador. A la derecha, un ejemplo con cuadros de 25, 15, 30 y 13,3 ms: hacen 1, 1, 2 y 0 pasos.* ([ver el diagrama](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html#13-diagrama-7))

```
// Bucle principal del renderizador del curso: física con paso fijo, dibujo a la velocidad del navegador
const DT = 1 / 60;
let acumulador = 0, anterior = performance.now();
let estadoAnterior = copiar(estado);

function cuadro(ahora) {
  acumulador += Math.min((ahora - anterior) / 1000, 0.25);      // tope: evita la «espiral de la muerte»
  anterior = ahora;
  while (acumulador >= DT) {
    estadoAnterior = copiar(estado);
    actualizarFisica(estado, DT);          // pelota, tela, esqueleto: capítulos 12 y 13
    acumulador -= DT;
  }
  const alfa = acumulador / DT;
  const e = interpolar(estadoAnterior, estado, alfa);   // lerp de posiciones, slerp de rotaciones

  limpiar(img, zbuf);
  const PVM = mul(proyeccion, mul(vista, e.modelo));    // capítulos 2 y 3
  for (const t of malla.triangulos) {                   // la tetera: 2.256 triángulos (capítulo 12)
    const v0 = transformarVertice(PVM, t.a), v1 = transformarVertice(PVM, t.b), v2 = transformarVertice(PVM, t.c);
    dibujarTriangulo(img, zbuf, v0, v1, v2,
      (atr) => sombrearBlinnPhong([atr[0], atr[1], atr[2]], [atr[3], atr[4], atr[5]], e.ojo, luz, material));   // atr = [px, py, pz, nx, ny, nz]: capítulos 4, 6 y 7
  }
  presentar(img);                           // pasar el lienzo a la pantalla
  requestAnimationFrame(cuadro);
}
requestAnimationFrame(cuadro);
```

El tope de 0,25 s en el acumulador evita la **espiral de la muerte** (*spiral of death*): si un cuadro tarda tanto que la física necesita aun más pasos para alcanzarse, cada cuadro se atrasa más que el anterior. La interpolación con $\alpha$ es lo que evita el temblor visual cuando la frecuencia de dibujo no es múltiplo de la de física: se dibuja un estado entre los dos últimos pasos.

La escena animada del curso es la de siempre, ahora con tiempo: la tetera gira desde su pose (la matriz de modelo $R_y(30°)$ más un giro que avanza con el reloj), la luz puntual de $(5;\ 8;\ 6)$ puede orbitar, la cámara recorre una trayectoria de cuadros clave con slerp, una pelota rebota sobre el piso de ajedrez y una tela cae sobre una esfera. En cada cuadro, el presupuesto es de 16,7 ms: con la imagen de 320 × 240 son 76.800 píxeles y 2.256 triángulos que dibujar. A pantalla completa en Full HD (*high definition*, 1920 × 1080), 60 cuadros por segundo son 124,4 millones de píxeles por segundo, y por eso lo que el renderizador de JavaScript hace con un hilo y paciencia, la GPU lo hace en paralelo.

Es un buen punto para mirar hacia atrás. El renderizador creció así:

| Capítulo | Pieza que se agregó |
|---|---|
| 1 | `crearImagen`, `ponerPixel`: la imagen como arreglo de píxeles |
| 2 y 3 | `transformarVertice`: la cadena modelo, vista y proyección |
| 4 | `dibujarLinea`, `dibujarTriangulo`, el *z-buffer* |
| 5 | color lineal y sRGB, mapeo de tonos |
| 6 | `sombrearBlinnPhong`, sombras |
| 7 | `muestrear`, *mipmaps* |
| 8 y 9 | el mismo *pipeline* en WebGL 2 y WebGPU |
| 10 | `trazar` y `masCercano`: reflejos y refracción |
| 11 | `radianciaCamino` e `intersectar`: luz indirecta |
| 12 | `teselarTetera`, subdivisión y funciones de distancia |
| 13 | el bucle: tiempo, física y esqueletos |

Lo que viene después son los temas de cada área: la GPU como computadora de propósito general está en [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html), y la teoría de las matrices, en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).

### Práctica (en el navegador): Mide en tu navegador cuánto dura de verdad cada cuadro

Vas a abrir la consola de las herramientas de desarrollo y pegar un programa corto que mide 120 cuadros consecutivos con `requestAnimationFrame`. No toca la página ni guarda nada.

```
const marcas = [];
function medir(t) {
  marcas.push(t);
  if (marcas.length < 121) { requestAnimationFrame(medir); return; }
  const dts = marcas.slice(1).map((t, i) => t - marcas[i]);
  console.log("media", (dts.reduce((a, b) => a + b) / dts.length).toFixed(2), "ms",
              "mínimo", Math.min(...dts).toFixed(2), "máximo", Math.max(...dts).toFixed(2));
}
requestAnimationFrame(medir);
```

1. Abre las herramientas de desarrollo con F12 (en macOS, Cmd + Opción + J en Chrome) y la pestaña «Consola». Pega el programa y pulsa Enter. Espera dos segundos y lee la línea.
2. Repítelo cambiando de pestaña justo después de pegar el programa, espera unos segundos y vuelve.

**Qué observar:** en una pantalla de 60 Hz, la media es de unos 16,7 ms (8,3 ms en una de 120 Hz), pero el mínimo y el máximo no son iguales a la media. Al cambiar de pestaña, el navegador detiene `requestAnimationFrame` y el máximo salta a segundos. Por eso el bucle del capítulo acumula el tiempo, hace pasos fijos y pone un tope al acumulador.

> **En la práctica.** **Dónde vive la idea.** Todo motor de juegos o de animación tiene un bucle con paso fijo para la física y uno variable para el dibujo (Unity tiene `FixedUpdate` para la física y `Update` para el dibujo; Godot, `_physics_process` y `_process`). El *skinning* con una paleta de matrices es lo que mueve a los personajes de casi todos los videojuegos, y se guarda en formatos abiertos como glTF, que trae los índices y los pesos de hueso en cada vértice. Las telas y el pelo de las películas se simulan con integradores semiimplícitos o implícitos, y los videojuegos usan variantes de Verlet y de la dinámica basada en posiciones. Los motores de física de código abierto, como Bullet y Box2D, son colecciones de detección de colisiones y solucionadores de restricciones.

## La idea clave

Animar es **integrar en el tiempo**, y el integrador decide si la simulación es estable. Los **cuadros clave** se interpolan con un suavizado (el cúbico $3u^2 - 2u^3$ vale 0,1563 en $u = 0{,}25$) y las rotaciones, con **slerp** sobre cuaterniones: a mitad de camino entre 0° y 90°, el cuaternión es $(0{,}9239;\ 0;\ 0{,}3827;\ 0)$. Un **esqueleto** con pesos por vértice deforma una malla con $v' = \sum w_i M_i B_i^{-1} v$, a costa de perder volumen en los dobleces. Euler explícito multiplica la energía de un resorte por $1 + \omega^2 \Delta t^2$ en cada paso (5,18 veces en 1 s con 60 pasos por segundo); el semiimplícito, que cambia el orden de dos líneas, es estable mientras $\omega\,\Delta t < 2$. Las telas son partículas con 2.202 resortes, las colisiones son detección más corrección de posición y velocidad, y el bucle que lo mantiene todo junto usa un **paso fijo** con un acumulador.

## Pruébate

### Pruébate

- **¿Cuánto vale la cúbica de entrada y salida $3u^2 - 2u^3$ en $u = 0{,}25$, y qué dice eso del movimiento?**
  Respuesta: 0,1563: a un cuarto del tiempo solo se recorrió el 15,6 % de la distancia, porque el movimiento recién arranca.
- **¿Cuál es el cuaternión de slerp entre 0° y 90° en $y$ en $t = 0{,}5$, y qué largo tendría la mezcla lineal sin normalizar?**
  Respuesta: $(0{,}9239;\ 0;\ 0{,}3827;\ 0)$, la rotación de 45°; la mezcla lineal sin normalizar tiene largo 0,9239.
- **Un vértice con pesos 0,5 y 0,5 sobre dos huesos queda a la mitad entre las dos posiciones que le darían los huesos por separado. ¿Por qué eso aplasta el interior de un codo doblado?**
  Respuesta: Porque el promedio de dos puntos que se separan al girar queda más cerca del eje de giro que cualquiera de los dos; el grosor de la piel en la articulación baja.
- **¿Por cuánto multiplica Euler explícito la energía de un resorte con $\omega = 10$ rad/s y dt = 1/60 en un paso y en un segundo?**
  Respuesta: Por $1 + \omega^2\,\Delta t^2 = 1{,}0278$ por paso y por 5,18 en 1 s (60 pasos).
- **¿Cuál es el paso máximo estable del Euler semiimplícito para un resorte con $\omega = 10$ rad/s?**
  Respuesta: $\omega\,\Delta t < 2$ da dt menor que 0,2 s; con 0,2 el semiimplícito ya diverge y con 0,25 explotan los tres.
- **¿Qué velocidad queda tras chocar contra el piso una partícula con $\mathbf{v} = (0;\ -4)$ y $e = 0{,}5$?**
  Respuesta: $\mathbf{v}' = (0;\ 2)$: $\mathbf{v} - 1{,}5\,(-4)\,(0;\ 1)$.
- **¿Por qué la física usa un paso de tiempo fijo aunque el dibujo vaya a otro ritmo?**
  Respuesta: Porque el paso decide la estabilidad y el resultado; con paso variable, la simulación depende de la velocidad de la máquina y puede explotar en un cuadro lento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo resuelve un paso de tela la integración implícita de Baraff y Witkin y por qué permite pasos de tiempo grandes?
   Pista: busca «implicit integration cloth large steps Baraff Witkin».
2. ¿Cómo se resuelve la cinemática inversa con el descenso cíclico de coordenadas (*cyclic coordinate descent*) y con FABRIK?
   Pista: busca «FABRIK inverse kinematics Aristidou».
3. ¿Cómo se pasa de un cuaternión a una matriz de rotación de $3 \times 3$?
   Pista: busca «quaternion to rotation matrix».
4. ¿Qué son los *blend shapes* y para qué se usan en las caras animadas?
   Pista: busca «blend shapes morph targets facial animation».
5. ¿Cómo mueve la restricción de distancia de la dinámica basada en posiciones a dos partículas para que queden a su largo de reposo?
   Pista: busca «position based dynamics distance constraint projection».
6. ¿Qué es una máquina de estados de animación y cómo mezcla caminar, correr y saltar?
   Pista: busca «animation state machine blending Mecanim».

## Para saber más

### Para saber más

- [Glenn Fiedler, «Fix Your Timestep!»](https://gafferongames.com/post/fix_your_timestep/) · el bucle de paso fijo con acumulador e interpolación, en inglés
- [Glenn Fiedler, «Integration Basics»](https://gafferongames.com/post/integration_basics/) · Euler explícito, semiimplícito y Runge-Kutta de orden 4 con ejemplos, en inglés
- [Thomas Jakobsen, «Advanced Character Physics» (2001)](https://www.cs.cmu.edu/afs/cs/academic/class/15462-s13/www/lec_slides/Jakobsen.pdf) · Verlet y restricciones para telas y ragdolls, en inglés
- [Baraff y Witkin, «Large Steps in Cloth Simulation» (1998)](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) · integración implícita para telas, en inglés
- [Wikipedia, «Slerp»](https://en.wikipedia.org/wiki/Slerp) · la fórmula, el camino corto y sus variantes, en inglés
- [Khronos, especificación de glTF 2.0: skins](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#skins-and-animations) · cómo se guardan los huesos, los pesos y las matrices de reposo, en inglés
