# Estructuras y vigas

Calculadora web de estructuras que funciona en el navegador, sin instalar nada. Es compañera de los simuladores de [engranajes](https://github.com/maalarconz/engranajes) y [polipastos](https://github.com/maalarconz/polipastos) y sigue su mismo estilo: un único `index.html` con un lienzo de plano técnico y un panel de control.

**Demo:** https://maalarconz.github.io/estructuras/

Tiene dos módulos, que se eligen arriba del panel:

## Estructuras (celosías, cerchas, triangulaciones)

- Dibuja a mano alzada con **✎ Dibujar** (tecla D), como en engranajes: cada tramo recto del trazo se convierte en una barra; las esquinas pasan a ser nudos y se ajustan al nudo más cercano o a la cuadrícula de 0,5 m, y si cierras el trazo se cierra la figura (un triángulo de un solo trazo da tres barras). Un triangulito dibujado justo debajo de un nudo le pone un apoyo articulado fijo; otro triangulito lo cambia a deslizante.
- Dibuja barras con **╱ Barra** (tecla B): arrastra de un punto a otro, o toca dos puntos. Los extremos se ajustan a una cuadrícula de 0,5 m y, si no hay nudo, se crea uno. Si el nudo nuevo cae sobre una barra, la barra se parte y queda unida a él.
- **Modo libre** (botón **# Cuadrícula**, tecla G): desactivado el ajuste, los nudos van donde los pongas (al centímetro), así que las barras pueden tener cualquier longitud y ángulo; siguen pegándose a los nudos cercanos y, si un nudo nuevo cae sobre una barra, la barra se parte en él. Mientras dibujas una barra se ve su longitud y su ángulo. La elección se recuerda en el navegador.
- **Longitud y ángulo exactos**: al seleccionar una barra se pueden escribir su longitud (m) y su ángulo (°, desde la horizontal en sentido antihorario); se mueve el nudo final de la barra.
- **Partir una barra en dos**: doble clic sobre la barra con «↖ Seleccionar» pone un nudo en ese punto (en la cuadrícula si cae en ella; si no, al centímetro); también se puede seleccionar la barra, escribir a qué distancia de su primer nudo va el nudo nuevo (por defecto, el centro) y pulsar «Partir en dos».
- **Quitar un nudo uniendo sus barras**: si a un nudo llegan exactamente dos barras, el botón «Quitar el nudo y unir sus 2 barras» del panel (o Mayús + Supr) lo quita y deja una sola barra entre los otros dos extremos (por ejemplo, dos barras seguidas pasan a ser una más larga). Si el nudo tenía apoyo o carga, se pierden.
- Pon apoyos con **▲ Apoyo** (tecla A): cada toque en un nudo cambia entre articulado fijo, deslizante sobre el suelo, deslizante sobre una pared y sin apoyo.
- Pon cargas con **↓ Carga** (tecla F): un toque pone 10 kN hacia abajo; arrastrando desde el nudo se elige la dirección. El valor y el ángulo se cambian en el panel.
- Selecciona y mueve con **↖ Seleccionar** (tecla S o M): toca un nudo o una barra para ver sus datos y arrástralo para moverlo (con Mayús se mueven libres), o escribe sus coordenadas en el panel.
- Calcula el **esfuerzo axil** de cada barra (azul: tracción, rojo: compresión, gris: sin esfuerzo; el grosor es proporcional al esfuerzo), las **reacciones** de los apoyos y la clasificación: isostática (b + r = 2n), hiperestática (de qué grado) o mecanismo.
- Cada barra lleva su **número** en un circulito sobre el dibujo (botón **N.º**, tecla N, para mostrarlo u ocultarlo), el mismo que en la tabla.
- **Resistencia de las barras** (panel «Resistencia de las barras» → «Comprobar»): eliges el material (acero S275, aluminio, madera de pino C24 o PLA de impresión 3D) y la sección, la misma para todas las barras (tubo redondo D × e, redondo macizo o rectangular/listón b × h). Para cada barra calcula la tensión `σ = N / A`, la carga crítica de pandeo de Euler `Ncr = π²·E·I / L²` (barras articuladas en los extremos, con la inercia mínima de la sección) y el aprovechamiento. Si supera el 100 %, la barra **se rompe** (tracción), **se aplasta** (compresión) o **pandea** (compresión, se dibuja doblada). El panel dice qué barra es la más exigida y cuántas veces se podrían multiplicar las cargas antes de que falle la primera; la tabla añade σ, Ncr, el aprovechamiento y el estado de cada barra. Son valores orientativos, sin coeficientes de seguridad.
- **Estructuras inestables que se mueven**: si la estructura es un mecanismo, el botón «▶ Ver cómo se deforma» del panel (o directamente, con «Comprobar» activado) enseña cómo cede: las barras giran por sus articulaciones sin cambiar de longitud, en la dirección en que empujan las cargas, hasta que se bloquea o llega al suelo; la posición inicial queda dibujada en gris discontinuo. Si las cargas no la mueven (por ejemplo, porque están alineadas con las barras), se balancea a un lado y a otro para enseñar el movimiento posible. «↺ Volver a la posición inicial» o tocar el lienzo la devuelven a su sitio.
- **Unidades de fuerza**: en la tarjeta «Módulo», el selector pequeño «Unidades de fuerza: kN | N» (también junto a las casillas de cada carga) cambia todas las fuerzas a la vez (cargas, reacciones, axiles, cortantes, flectores, carga crítica de pandeo, tablas y casillas donde se escriben las cargas). Los ficheros siguen guardándose en kN, así que los ejercicios valen para las dos opciones. La elección se recuerda en el navegador.
- El programa se abre con el lienzo en blanco (salvo que la dirección indique un ejercicio).
- Ejemplos: triángulo, cercha de cubierta, celosías Pratt, Howe y Warren, ménsula anclada a una pared, grúa con carga inclinada, estructura hiperestática y mecanismo.

## Vigas

- Viga horizontal de la longitud que se quiera, con **apoyos fijos, apoyos móviles y empotramientos**, y **cargas puntuales, repartidas (uniformes o triangulares) y momentos**. Se añaden desde el panel «Añadir a la viga», se arrastran a lo largo de la viga y sus valores se cambian en el panel.
- Las cargas puntuales pueden ir **inclinadas**: se escribe el ángulo con la viga en el panel o se arrastra el círculo de la cola de la flecha, y el ángulo se ve en el lienzo. Su componente horizontal la recogen los apoyos fijos y los empotramientos, y la tabla añade el esfuerzo axil N.
- Calcula las **reacciones** y dibuja los diagramas de **esfuerzo cortante** y **momento flector**, con los valores en los puntos clave y el flector máximo (donde el cortante se anula). La tabla de abajo da V a cada lado y M en cada punto.
- Resuelve también vigas **hiperestáticas** (continuas, biempotradas…), suponiendo sección y material constantes.

## Criterio de signos

- Estructuras: axil positivo = tracción. Reacciones positivas hacia la derecha y hacia arriba.
- Vigas: cargas positivas hacia abajo; momentos aplicados positivos en sentido antihorario (↺). Cortante positivo si lo que hay a la izquierda del corte empuja hacia arriba; flector positivo si la viga se curva hacia arriba (fibra inferior traccionada), y se dibuja por encima del eje.

## Cálculo

Las dos partes usan el método de rigidez: barras articuladas (con la misma EA en todas) para las estructuras y elementos de viga (EI constante) para las vigas. En las isostáticas el resultado es el mismo que con el método de los nudos o con las ecuaciones de equilibrio y no depende de EA ni de EI. Después, V(x) y M(x) se obtienen por equilibrio de la parte izquierda de la viga.

## Ejercicios por URL

Añade a la dirección el nombre de un fichero de la carpeta `ejercicios/` y se abre directamente, p. ej. `https://maalarconz.github.io/estructuras/?ejercicio=cercha` (también vale `?f=cercha`, `?cercha` o la dirección corta `https://maalarconz.github.io/estructuras/cercha`, que funciona gracias a `404.html`). Con `?modo=vigas` se abre directamente el módulo de vigas. Para crear un ejercicio, guarda el diseño en .json y súbelo a esa carpeta.

Los botones «Abrir…» y «Guardar…» están ocultos: se activan escribiendo la palabra clave en una etiqueta (**Aa Etiqueta**, tecla T), igual que en las otras aplicaciones.

## Uso

Abre `index.html` en cualquier navegador moderno, o visita la demo de GitHub Pages. (Los ejercicios por URL necesitan servir la página desde un servidor web, como GitHub Pages.)

| Acción | Cómo |
|---|---|
| Cambiar de módulo | Botones «Estructuras» / «Vigas» del panel |
| Dibujar a mano alzada | «✎ Dibujar» (D) y traza la estructura; un triangulito bajo un nudo pone un apoyo |
| Dibujar una barra | «╱ Barra» (B) y arrastra de un punto a otro |
| Mostrar u ocultar el número de las barras | «N.º» (N) |
| Comprobar si las barras aguantan | Panel «Resistencia de las barras» → «Comprobar», y elige material y sección |
| Poner o cambiar un apoyo | «▲ Apoyo» (A) y toca el nudo |
| Poner una carga | «↓ Carga» (F) y toca el nudo; cambia el valor en el panel |
| Moverse por el plano | Arrastra el fondo; rueda del ratón para el zoom |
| Mostrar u ocultar los valores | «Valores» (V) |
| Añadir una etiqueta | «Aa Etiqueta» (T), toca el lienzo y escribe; Intro para terminar |
| Seleccionar varias piezas | Mayús + clic en nudos y barras, o Mayús + arrastrar un recuadro sobre el fondo; Ctrl+A, todo |
| Copiar y pegar | Ctrl+C y Ctrl+V: se pega donde esté el ratón, con sus apoyos y cargas, y se puede arrastrar como grupo |
| Borrar lo seleccionado | Tecla Supr o botón «Eliminar» |
| Partir una barra en dos | Doble clic sobre ella, o selecciónala y pulsa «Partir en dos» |
| Quitar un nudo y unir sus dos barras | Selecciona el nudo y pulsa «Quitar el nudo y unir sus 2 barras» (o Mayús + Supr) |
| Dibujar sin cuadrícula (cualquier longitud y ángulo) | «# Cuadrícula» (G) para desactivar el ajuste |
| Dar a una barra una longitud o un ángulo exactos | Selecciónala y escríbelos en el panel |
| Deshacer | Ctrl+Z o botón «Deshacer» |
