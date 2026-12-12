---
titulo: "Iluminación global y materiales físicos"
curso: "Computación gráfica"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/computacion-grafica/11-iluminacion-global.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
