# Simulador de Algoritmos — Ciencias de la Computación II

Aplicación web para visualizar, paso a paso, los algoritmos de búsqueda, las estructuras y los grafos que se ven en Ciencias de la Computación II (Universidad Distrital Francisco José de Caldas).

Todo el aplicativo está en un solo archivo: `aplicativo_ciencias_2.html` (HTML, CSS y JavaScript puro, sin frameworks ni instalación).

## Cómo ejecutarlo

1. Descargue `aplicativo_ciencias_2.html`.
2. Ábralo con doble clic en cualquier navegador moderno (Chrome, Edge, Firefox).

No necesita servidor. Solo necesita internet para dos cosas: las fuentes tipográficas y la librería jsPDF que usa el botón **Exportar a PDF**. Sin conexión, el aplicativo funciona igual y la exportación descarga la imagen y el texto de la terminal por separado.

## Navegación

- **Inicio**: pantalla con tres grupos: **Búsquedas**, **Estructuras** y **Grafos**.
- **Barra superior**: acceso directo a todas las secciones, agrupadas.
- **Pestañas**: cuando una sección tiene varios algoritmos, cada uno es una pestaña.
- **Volver**: con la ruta `Inicio › Grupo › Sección`, el botón **← Atrás**, el botón **Inicio** o el botón de atrás del navegador.

Cada pantalla tiene dos columnas:

- **Izquierda**: configuración, operaciones y archivo (Reset, Guardar JSON, Cargar JSON, Exportar a PDF).
- **Derecha**: la visualización y la terminal con el resultado de cada operación.

## Contenido

### Búsquedas

| Sección | Algoritmos |
|---|---|
| Búsquedas internas | Búsqueda secuencial, búsqueda binaria y transformación de claves |
| Búsquedas externas | Secuencial por bloques, binaria por bloques, hash externa y conversión de base |

- **Transformación de claves**: funciones módulo, cuadrado, plegamiento y truncamiento. Métodos de colisión: prueba lineal, prueba cuadrática, doble hash, arreglos anidados y encadenamiento.
- En la prueba lineal, la cuadrática y el doble hash, una clave eliminada deja la casilla marcada como **✕ borrada**, para que las claves ubicadas después de ella se sigan encontrando.
- El doble hash usa el primo más grande menor que el tamaño de la tabla.

### Estructuras

| Sección | Algoritmos |
|---|---|
| Árboles | Árboles digitales, árboles de residuos, árboles de residuos múltiples y árboles de Huffman |
| Estructuras dinámicas | Expansión total y expansión parcial |
| Índices | Índice primario, índice secundario, multinivel primario y multinivel secundario |

- **Árboles**: las letras se codifican A=1 … Z=26 en binario de 5 bits. Las búsquedas se animan nodo por nodo y el nodo encontrado queda resaltado. En Huffman, **Buscar código** recorre el camino 0 = izquierda, 1 = derecha y muestra el código.
- **Estructuras dinámicas**: las cubetas se numeran desde **0**, porque la función es H(K) = K mod N. Se muestran la densidad de ocupación de expansión y la de reducción, y el desbordamiento de cada cubeta.
- **Índices**: con r, B, R y Ri calcula bfr, bloques de datos, bloques de índice y accesos a disco con y sin índice.

### Grafos

| Sección | Operaciones |
|---|---|
| Grafos | Unión, intersección, suma anillo, suma, producto cartesiano, producto tensorial y composición entre G₁ y G₂; adición y eliminación de vértices y aristas, contracción, fusión y complemento |
| Grafos avanzados | Árbol de expansión mínima, Dijkstra, Bellman, Floyd y función ordinal |
| Árboles como grafos | Centro y bicentro, árbol de expansión mínima (Prim) con su complemento y distancia entre dos árboles de expansión |
| Conjuntos en grafos | Independencia, dominancia y pareamiento, con consulta específica y recorrido paso a paso |
| Matrices de grafos | Adyacencia de vértices, adyacencia de aristas, incidencia, distancias, circuitos, circuitos fundamentales, cortes y cortes fundamentales |
| Coloración de grafos | Número cromático χ(G), índice cromático χ′(G) y polinomio cromático |

**Grafo cargado.** Todas las secciones de grafos trabajan sobre un único grafo, que se mantiene al cambiar de sección. Arranca vacío y se puede crear de tres formas:

1. Escribiendo la lista de vértices y aristas, y pulsando **Cargar grafo**.
2. Uno por uno, con **+ Vértice** y **+ Arista** (y sus botones para quitar).
3. Con **Generar**, que crea un grafo aleatorio apto para la sección: un árbol en Centro y bicentro, un grafo dirigido sin ciclos en Función ordinal.

Formato de aristas: `u-v:peso` (no dirigida) o `u>v:peso` (dirigida), separadas por comas. El peso es opcional. Ejemplo:

```
Vértices: A,B,C,D
Aristas:  A-B:3,B-C:1,C-D:4,A-D:2
```

La terminal muestra solo el resultado de la operación que se pidió.

## Generación aleatoria

Todas las secciones que piden datos tienen un botón **Aleatorio** (o **Generar** en grafos), además de la entrada manual uno a uno.

## Claves numéricas

Las claves tienen una cantidad fija de dígitos y se completan con ceros a la izquierda. Con claves de 3 dígitos, escribir `1` guarda `001` y escribir `12` guarda `012`.

## Guardar y cargar

- **Guardar JSON** descarga el estado de la estructura o del grafo de la pantalla actual.
- **Cargar JSON** lo restaura desde un archivo guardado antes.
- **Exportar a PDF** genera un documento con la visualización y la terminal.

Guardar y cargar no está disponible para los árboles.