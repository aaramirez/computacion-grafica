---
titulo: "Texturas y muestreo"
curso: "Computación gráfica"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/computacion-grafica/07-texturas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
