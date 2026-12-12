---
titulo: "WebGPU y el *pipeline* moderno"
curso: "Computación gráfica"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/computacion-grafica/09-webgpu.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
