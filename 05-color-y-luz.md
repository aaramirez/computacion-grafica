---
titulo: "Color y luz: del espectro al píxel"
curso: "Computación gráfica"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
