# Estructuras y vigas

Calculadora web de estructuras que funciona en el navegador, sin instalar nada. Es compañera de los simuladores de [engranajes](https://github.com/maalarconz/engranajes) y [polipastos](https://github.com/maalarconz/polipastos) y sigue su mismo estilo: un único `index.html` con un lienzo de plano técnico y un panel de control.

**Demo:** https://maalarconz.github.io/estructuras/

Tiene dos módulos, que se eligen arriba del panel:

## Estructuras (celosías, cerchas, triangulaciones)

- Dibuja barras con **╱ Barra** (tecla B): arrastra de un punto a otro, o toca dos puntos. Los extremos se ajustan a una cuadrícula de 0,5 m y, si no hay nudo, se crea uno. Si el nudo nuevo cae sobre una barra, la barra se parte y queda unida a él.
- Pon apoyos con **▲ Apoyo** (tecla A): cada toque en un nudo cambia entre articulado fijo, deslizante sobre el suelo, deslizante sobre una pared y sin apoyo.
- Pon cargas con **↓ Carga** (tecla F): un toque pone 10 kN hacia abajo; arrastrando desde el nudo se elige la dirección. El valor y el ángulo se cambian en el panel.
- Mueve los nudos con **↖ Mover** (tecla M; con Mayús se mueven libres) o escribe sus coordenadas en el panel.
- Calcula el **esfuerzo axil** de cada barra (azul: tracción, rojo: compresión, gris: sin esfuerzo; el grosor es proporcional al esfuerzo), las **reacciones** de los apoyos y la clasificación: isostática (b + r = 2n), hiperestática (de qué grado) o mecanismo.
- Ejemplos: triángulo, cercha de cubierta, celosías Pratt, Howe y Warren, ménsula anclada a una pared, grúa con carga inclinada, estructura hiperestática y mecanismo.

## Vigas

- Viga horizontal de la longitud que se quiera, con **apoyos fijos, apoyos móviles y empotramientos**, y **cargas puntuales, repartidas (uniformes o triangulares) y momentos**. Se añaden desde el panel «Añadir a la viga», se arrastran a lo largo de la viga y sus valores se cambian en el panel.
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
| Dibujar una barra | «╱ Barra» (B) y arrastra de un punto a otro |
| Poner o cambiar un apoyo | «▲ Apoyo» (A) y toca el nudo |
| Poner una carga | «↓ Carga» (F) y toca el nudo; cambia el valor en el panel |
| Moverse por el plano | Arrastra el fondo; rueda del ratón para el zoom |
| Mostrar u ocultar los valores | «Valores» (V) |
| Añadir una etiqueta | «Aa Etiqueta» (T), toca el lienzo y escribe; Intro para terminar |
| Borrar lo seleccionado | Tecla Supr o botón «Eliminar» |
| Deshacer | Ctrl+Z o botón «Deshacer» |
