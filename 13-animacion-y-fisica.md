---
titulo: "Animación y física básica"
curso: "Computación gráfica"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
