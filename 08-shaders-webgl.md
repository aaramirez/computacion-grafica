---
titulo: "*Shaders* en WebGL"
curso: "Computación gráfica"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/computacion-grafica/08-shaders-webgl.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
