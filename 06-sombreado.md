---
titulo: "Sombreado e iluminación local"
curso: "Computación gráfica"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/computacion-grafica/06-sombreado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
