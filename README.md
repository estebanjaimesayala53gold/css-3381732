## Hallazgos: Grid CSS Avanzado

* **Creación y aislamiento de la rama:**
  Me posicione en la estructura anterior y cree la rama limpia llamada `feature/arquitectura-grid`, tal como lo pidió la guía, para trabajar el nuevo diseño sin afectar el código que ya tenía en Flexbox.

* **Macro-arquitectura con Grid Areas:**
  Modifiqué el contenedor principal (`.app-layout`) en el archivo `style.css` para cambiar de Flexbox a **CSS Grid** (`display: grid`).
  Dibujé el plano de la página usando `grid-template-areas` con las zonas semánticas de mi sitio (`header`, `sidebar`, `contenido` y `footer`), haciendo que la estructura sea sumamente fácil de leer y entender.
  Definí las filas y columnas maestras (`grid-template-rows` y `grid-template-columns: 250px 1fr`) para fijar el menú lateral y permitir que el contenido central mande el pie de página hacia abajo.

* **Vitrina de productos fluida (Responsive Grid):**
  Apliqué en el catálogo la regla automática `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`, logrando que las tarjetas se acomoden solas según el tamaño de la pantalla del monitor sin necesidad de escribir Media Queries.

* **Simbiosis profesional (Grid + Flexbox):**
  Cumplí con la regla de oro: usé **Grid** exclusivamente para la estructura grande de la página (macro-arquitectura) y mantuve **Flexbox** dentro de los detalles pequeños y componentes internos (micro-arquitectura), como alinear los botones y elementos de las tarjetas.

* **Protección total de mis archivos:**
  Integré todo el código de manera limpia y unificada en mi `style.css`, respetando absolutamente todas mis rutas de imágenes, clases y estilos previos .
1. ¿Por qué usar grid-template-areas hace que el código sea más legible para un humano?

Actúa como un plano arquitectónico visual donde se "pinta" la distribución geométrica de la página mediante nombres semánticos (header, sidebar, contenido, footer), permitiendo comprender la macro-estructura a simple vista en lugar de lidiar con coordenadas numéricas abstractas.

2. ¿Qué magia matemática ocurre cuando combinas auto-fit con minmax() en una galería?

El motor del navegador calcula dinámicamente y en tiempo real cuántas columnas de un ancho mínimo (ej. 280px) caben exactamente en el ancho disponible del contenedor, expandiéndolas de forma equitativa (1fr) para llenar el espacio sobrante de manera fluida y sin requerir Media Queries.

3. ¿Cuál es la regla de oro moderna para decidir cuándo usar Grid y cuándo usar Flexbox?

Grid se emplea para la macro-arquitectura bidimensional (controlar simultáneamente filas y columnas de la estructura general de la página), mientras que Flexbox se reserva para la micro-arquitectura unidimensional (alinear y distribuir elementos internos dentro de un componente menor, como un menú o una tarjeta).