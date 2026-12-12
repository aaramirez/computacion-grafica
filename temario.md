---
titulo: "Tabla de contenido"
curso: "Computación gráfica"
url: https://aaramirez.github.io/computacion-grafica/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
