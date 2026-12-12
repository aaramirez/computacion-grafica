---
titulo: "Trazado de rayos"
curso: "Computación gráfica"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/computacion-grafica/10-trazado-de-rayos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
