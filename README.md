# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → *Show Preview*) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script | Qué hace |
| --- | --- |
| `npm run dev` | Compila en modo vigilancia mientras trabajas |
| `npm run build` | Compila una vez |
| `npm run lint` | Revisa el SCSS con las reglas del proyecto |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón, turno, contador, aviso, campo, invitados, tema, ocupación, guía
├── themes/            Hojas alternativas: _impresion.scss (medio print, capa impresion)
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Mediciones de `<main>`

Porcentaje de la superficie visible que ocupa `<main>` (objetivo: entre el 50 % y el 85 %). Medido en el modo de dispositivo de Chrome, recargando sin hacer scroll y con el script del enunciado.

| Página | Viewport | `<main>` Fase 3 | `<main>` Fase 4 (con selector de tema) | Captura (Fase 3) |
| --- | --- | --- | --- | --- |
| Turnos | 390 × 844 | 83,0 % | 77,6 % | [index-390.png](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | 65,4 % | 61,0 % | [index-768.png](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 59,4 % | 59,4 % | [index-1440.png](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 83,0 % | 74,5 % | [reserva-390.png](docs/medidas/reserva-390.png) |
| Confirmar reserva | 768 × 1024 | 65,4 % | 61,0 % | [reserva-768.png](docs/medidas/reserva-768.png) |
| Confirmar reserva | 1440 × 900 | 59,4 % | 59,4 % | [reserva-1440.png](docs/medidas/reserva-1440.png) |

**Fase 4 · el selector de tema en la cabecera.** En móvil y a 768 px no cabe en la fila de la marca y baja a una segunda línea: la cabecera pasa de unos 45 px a 98 px y `<main>` pierde unos 5 puntos. A 1440 px cabe al lado del menú y no cambia nada. Todo sigue entre el 50 % y el 85 %, así que no hizo falta compactarlo (ya usa el paso −1 y poco relleno lateral). Confirmar reserva baja más a 390 px (74,5 %) por otro motivo: con *Ninguno* marcado el aviso de pago ya no se muestra, el contenido termina antes del borde inferior y se ve parte del pie. Restando la franja que tapa la barra inferior (61 px), el valor real a 390 × 844 es 71,3 % en Turnos y 68,2 % en Confirmar reserva.

Las dos páginas dan lo mismo porque en los tres tamaños su contenido llega hasta el borde inferior de la ventana: lo que cambia entre tamaños es solo lo que ocupan la cabecera y los márgenes laterales.

**Corrección en el diseño.** La primera medida a 390 px daba **86,8 %**: con 16 px de margen lateral el contenido llegaba casi al borde. Subí el margen del `.contenedor` en móvil a 24 px (`--espacio-m`) y adelanté el margen ancho de `lg` a `md`. Resultado: 83,0 % a 390 px y 65,4 % a 768 px.

**Nota crítica sobre la barra fija.** A 390 px el script cuenta como visible la franja de `<main>` que queda debajo de la barra inferior (61 px: 44 px de objetivo táctil + 2 × 8 px de relleno + 1 px de borde). Si se resta esa franja, el valor real a 390 × 844 es **76,7 %** en las dos páginas, que sigue dentro del rango. En 768 y 1440 px el menú está en la cabecera y no tapa nada, así que la medida es la real.

## Conflictos de cascada

### N.º 1 · Margen de los `<li>` del menú (Fase 3)

**Margen de los `<li>` del menú.** La capa `base` separa los elementos de las listas con `li + li { margin-block-start: … }`, especificidad **(0,0,2)**. En el menú inferior esos márgenes descuadran las tres celdas de la rejilla, así que la capa `layout` los anula con `.menu__lista > li { margin: 0; }`, especificidad **(0,1,1)**.

Aquí gana `layout`, pero **no por especificidad**: `@layer reset, tokens, base, layout, components, utilities;` declara `layout` después de `base`, y entre capas gana la última declarada, sea cual sea la especificidad. Aunque la regla de `layout` fuese `li { margin: 0 }` (0,0,1), seguiría ganando a (0,0,2). Por eso no hace falta `!important`.

**Dentro de la misma capa sí decide la especificidad y el orden.** En `_lectura.scss`, desde `lg`, `.lectura > *` (0,1,0) manda a todos los hijos a ocupar las dos columnas, y `.lectura__indice` (0,1,0) lleva el índice a la columna 1. Empatan en capa y en especificidad, así que gana la que aparece después en el CSS compilado: `.lectura__indice`.

### N.º 2 · Módulo condicional de invitados (Fase 4)

**La especificidad, calculada a mano.** Los dos selectores ocultan el aviso cuando está marcado *Ninguno*. Reglas: `:has()` suma lo que lleva su argumento más específico y `:where()` suma cero.

| Término | `.reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso` | `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso` |
| --- | --- | --- |
| `.reserva__formulario` | (0,1,0) | (0,1,0) |
| `[name="invitados"]` | (0,1,0) | dentro de `:where()`: (0,0,0) |
| `[value="0"]` | (0,1,0) | dentro de `:where()`: (0,0,0) |
| `:checked` | (0,1,0) | dentro de `:where()`: (0,0,0) |
| `:has(…)` en sí | no suma: vale lo de su argumento, (0,3,0) | no suma: su argumento vale (0,0,0) |
| `.aviso` | (0,1,0) | (0,1,0) |
| **Total** | **(0,5,0)** | **(0,2,0)** |

Stylelint rechaza el primero: `selector-max-specificity` está en (0,2,0) y (0,5,0) lo supera. Además, un selector tan específico obligaría a escalar la especificidad en cualquier regla que quisiera cambiarlo después. El segundo hace exactamente lo mismo y se queda en el límite.

**Experimento 1 · la capa.** Moví la regla que oculta el aviso a `layout/_reserva.scss` (`@layer layout`) y marqué *Ninguno*: el aviso **no se ocultó** (`display` calculado: `grid`).

| Selector | Especificidad | Capa | Resultado |
| --- | --- | --- | --- |
| `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso { display: none }` | (0,2,0) | `layout` | pierde |
| `.aviso { display: grid }` | (0,1,0) | `components` | **gana** |

`_capas.scss` declara `@layer reset, tokens, base, layout, components, impresion, utilities;` (la capa `impresion` se añadió en el Paso 6 y no cambia nada aquí): `components` va después de `layout` y entre capas gana la posterior **antes de mirar la especificidad**. Por eso la regla va en `_aviso.scss`, dentro de `components`: allí sí compite por especificidad, (0,2,0) contra (0,1,0), y gana.

**Experimento 2 · el orden.** En `_aviso.scss` puse el bucle `@for` antes de `.reserva__formulario .aviso__total { display: none }` y marqué 2 invitados: el aviso salía con «Importe:» y **ninguna cifra**.

| Selector | Especificidad | Capa | Resultado |
| --- | --- | --- | --- |
| `.reserva__formulario:has(:where([name="invitados"][value="2"]:checked)) .aviso__total--2 { display: inline }` | (0,2,0) | `components` | pierde si va antes |
| `.reserva__formulario .aviso__total { display: none }` | (0,2,0) | `components` | gana si va después |

Misma capa y misma especificidad: decide el **orden del código**, gana la última. Por eso primero se ocultan todos los importes y después el bucle enseña el de la opción marcada.

### N.º 3 · Impresión frente al tema oscuro (Fase 4)

Con *Oscuro* marcado, el Justificante se imprime igualmente en negro sobre blanco. Se enfrentan dos reglas sobre el mismo elemento (`<html>`) y las mismas propiedades:

| Selector | Qué declara | Especificidad | Capa | Resultado al imprimir |
| --- | --- | --- | --- | --- |
| `:where(:root:has([name="tema"][value="oscuro"]:checked))` | `color-scheme: dark` | (0,0,0) | `tokens` | pierde |
| `:root` (dentro de `@media print`) | `color-scheme: light` y `--color-texto: #000`, `--color-fondo: #fff`… | (0,1,0) | `impresion` | **gana** |

Gana `:root` de `impresion`, pero **no por su especificidad**: están en capas distintas, y `impresion` va declarada después de `tokens` (y de `components`), así que gana sin mirar la especificidad. Aunque el selector del tema oscuro no llevase `:where()` y valiese (0,4,0), seguiría perdiendo. Además, al imprimir no basta con `color-scheme: light`: la hoja **redefine los tokens** `--color-*` con los valores de `$impresion`. Los `light-dark()` de la capa `tokens` quedan sustituidos por negro y blanco, y como todos los componentes leen `var(--color-…)`, ninguno tiene que cambiar.

Los milímetros de `@page { margin: 15mm }` no dieron problemas: `.stylelintrc.json` no limita las unidades, así que no hizo falta añadir `mm`. Solo hubo que escribir `size: a4` en minúsculas por la regla `value-keyword-case` (CSS no distingue mayúsculas en las palabras clave).

## Estilos en línea

El único `style=""` de las páginas es el de la barra de ocupación de Mis turnos: `<span class="ocupacion" style="--ocupacion: 75%">3 de 4 plazas</span>` (y las muestras de color de `guia.html`, que funcionan igual). Es legítimo porque **pasa un dato, no un aspecto**: cada reserva tiene una ocupación distinta, y ese valor no puede vivir en la hoja de estilos, igual que la fecha o la pista de cada fila viven en el HTML. Cómo se pinta la barra (alto, borde, colores del tema, degradado) sigue en `components/_ocupacion.scss`, y `var(--ocupacion, 0%)` deja la barra vacía si una fila no trae el dato.

Escribir `style="width: 75%; background: …"` sería meter el **diseño** en el HTML: un estilo en línea gana a todas las capas, así que no respetaría el tema oscuro ni la hoja de impresión, no pasaría por Stylelint ni por el verificador de contraste, y cambiar el color o el alto de la barra obligaría a tocar cada fila de cada página en lugar de un solo componente.
