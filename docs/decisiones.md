# Documento de decisiones de diseño

> Cada decisión: **qué** elegiste, **por qué**, y **qué alternativa descartaste**.
> Se evalúa la justificación, no la longitud. Máximo 2 páginas en la Fase 1.

## Ruta de trabajo

- [ ] Ruta A · Figma (enlace con permiso de lectura: …)
- [x] Ruta B · VS Code (diseño directamente en `guia.html`)

## 1. Color (RA1 · CE b)

- **Tono de acento y escala:** el tono es 352° (OKLCH), un rosa frambuesa. He creado la escala en oklch.com con el tono fijo y la luminosidad del 96 % (50) al 26 % (950). La croma es de ≈ 0,15 en los pasos medios y menor en los extremos, para no salir de la gama sRGB. Solo defino los pasos que uso. *Descartado:* HSL o `color.scale()`, porque dan saltos de luminosidad irregulares y desvían el tono.
- **El 700 en claro y el 400 en oscuro:** el 700 es el paso más claro que supera 4,5:1 sobre blanco (6,52:1), así que sirve para el texto y para el fondo del botón. El 400 solo da 2,66:1. En oscuro es al revés: el 400 da 5,50:1 sobre la superficie. El hover va un paso más lejos del fondo (800 / 300), y el contraste sube a 8,8:1.
- **Tokens semánticos añadidos:** `error` y `error-tenue`, en un rojo de 27° alejado del acento para que «error» no se confunda con «seleccionado». Se usan en el turno ocupado y en el aviso de pago no recibido. El resto viene de la plantilla, con mis primitivos de acento.
- **Pares añadidos a `$pares-contraste`:** `error` sobre `error-tenue` y sobre `superficie`, y `texto` sobre los tres fondos tenues (para el aviso de pago). Todos superan 4,5:1 en los dos temas. La tabla de `guia.html` recoge los contrastes de cada token.

## 2. Tipografía (RA1 · CE b)

- **Familia:** fuentes del sistema (`system-ui`, Segoe UI, Roboto…). Cargan 0 KB, el texto no parpadea al cargar, cada plataforma usa la fuente que mejor renderiza y no hay licencia que registrar. *Descartado:* Google Fonts, porque suma 20–40 KB por peso y una petición a un servidor externo (un problema de privacidad en la UE) sin aportar nada a una app de reservas.
- **Base y razón:** en móvil, 16 px y razón 1,2 (h1 ≈ 33 px); en escritorio, 18 px y 1,333 (h1 ≈ 57 px). Con 16 px iOS no amplía la página al tocar un campo. En móvil, una razón suave evita títulos que ocupan media pantalla. Cambié la razón de escritorio de 1,25 a 1,333 porque el h1 se distinguía poco del h2. Entre los dos anchos, `clamp()` interpola sin media queries. *Descartado:* 1,333 también en móvil, porque el h1 pasaría de 50 px.
- **Medida de línea:** `max-inline-size: 65ch`, que da entre 60 y 75 caracteres por línea, el rango más cómodo para leer. Va en `ch` para que la medida se mantenga si cambia el tamaño de la fuente.

## 3. Espaciado y forma

Mantengo la escala de la plantilla: múltiplos de 4 px (de 4 a 64), escritos en px y publicados en rem para que respeten el zoom del usuario. Los radios son 8 px en los controles y 12 px en las tarjetas; el radio mayor va fuera, para que las esquinas sean concéntricas. **Único cambio:** el borde de `.turno` pasa a 2 px, porque con 1 px los estados seleccionado y ocupado apenas se distinguían. *Descartado:* valores libres por componente, porque se pierde la rejilla de 8.

## 4. Componentes (RA1 · CE f)

| Componente | Estados | Cómo se resuelve cada estado en CSS |
| --- | --- | --- |
| Botón | normal, hover, foco, desactivado, secundario | `&:hover` cambia a `acento-hover`. `&:focus-visible` usa el mixin `foco-visible`. `&:disabled` lleva `opacity` y `cursor: not-allowed`. `.boton--secundario` va fuera del bloque para que su `:hover` quede en (0,2,0). |
| Turno | disponible, seleccionado, ocupado, foco | Es un `<label>` con un radio, y cada estado se lee con `:has()`, sin JS: `:has(:checked)` da borde y fondo de acento y «✓ Seleccionado»; `:has(:disabled)` da borde discontinuo, hora tachada y «✕», sin mostrar la vivienda; `:has(:focus-visible)` da el anillo de foco. Ningún estado depende solo del color. El radio se oculta con `opacity: 0`, no con `display: none`, para que siga accesible por teclado. `:where()` mantiene los `::before` en (0,1,1). |
| Contador de invitados | normal, mínimo, máximo, hover, foco | Dos `<button>` de 44 px con `aria-label` y un `<output>` (0–2, 2,50 € por invitado). En el mínimo y el máximo, el botón correspondiente lleva `disabled`: borde discontinuo y `cursor: not-allowed`. Como `:disabled` va después de `:hover` con la misma especificidad, gana. En el máximo, un texto lo indica. *Descartado:* `<input type="number">`, porque sus flechas son diminutas en el móvil. |
| Aviso de pago | pendiente, pagado, error | `.aviso` con modificadores BEM. Cada uno solo cambia `--aviso-color`, `--aviso-fondo` y `--aviso-icono` (i, ✓, !), así que no se repite código. El estado se indica con icono y título. El error usa `role="alert"` y los otros, `role="status"`. |

## 5. Comparativa de tecnologías (RA1 · CE e · RA2 · CE i)

| Criterio | Figma | Penpot | Diseño en código |
| --- | --- | --- | --- |
| Coste / licencia | Privativo, con un plan gratuito limitado y uno para estudiantes. Dev Mode es de pago. | Libre (MPL 2.0) y gratuito; se puede instalar en un servidor propio. | Gratis: VS Code, Sass y Stylelint. |
| Traslado a código (handoff) | Manual. El código de los plugins no sirve. | Mejor: se basa en flex y grid y exporta tokens. | No hay traslado: la guía son los componentes reales. |
| Mantenimiento del sistema | Dos fuentes que sincronizar. Cómodo para explorar ideas. | Dos fuentes, aunque los tokens ayudan. | Una sola fuente (`_tokens.scss`), con Git y comprobaciones automáticas. |

| Criterio | Sass + CSS propio | CSS nativo sin preprocesador | Bootstrap / Tailwind |
| --- | --- | --- | --- |
| Tokens y temas | Mapas que se convierten en Custom Properties con `light-dark()`, y **contraste comprobado al compilar**. | Los mismos temas, pero sin comprobaciones ni escala calculada. | Imponen sus nombres (`primary`, `dark:`…). Ninguno comprueba el contraste. |
| Peso del CSS final | ≈ 12,7 KB sin minificar. | Similar. | Bootstrap: ≈ 230 KB minificado. Tailwind: ≈ 10–20 KB, pero con su propia herramienta de compilación. |
| Control de la cascada | `@layer`, especificidad máxima de (0,2,0) y BEM, comprobados por Stylelint. | Igual: la cascada no depende de Sass. | Bootstrap suele obligar a usar `!important`. Tailwind lleva el diseño al HTML. |

**Decisión y motivo:** diseño en código (Ruta B) con Sass y CSS propio. El sistema es pequeño y lo diseño y programo yo, así que una segunda fuente en Figma solo añade trabajo y el riesgo de que no coincida. Si tuviera que trabajar con un diseñador, elegiría Penpot, porque es libre y está más cerca de CSS. Sass aporta lo que el CSS nativo no tiene: comprobar el contraste y calcular la escala al compilar. Bootstrap y Tailwind pesan más o sacan el diseño del CSS, e imponen sus nombres sobre los tokens del caso. El coste es cero y todo funciona sin conexión.

## 6. Decisiones por dispositivo (RA1 · CE c)

Se trabaja Mobile-First: lo que está fuera de `@include desde()` es el móvil y cada breakpoint (`md` 768 px, `lg` 1024 px, `xl` 1440 px) solo añade. Los breakpoints van en `em` para que, si el usuario sube el tamaño de letra del navegador, la página cambie antes de diseño en lugar de apretar el texto.

- **Menú abajo en móvil y arriba en escritorio.** En el móvil se sujeta con una mano y el pulgar no llega bien a la parte de arriba; la barra inferior deja los cuatro destinos en la zona cómoda, siempre a la vista y con objetivos de 44 px. En escritorio se usa el ratón, la distancia no importa y la convención es el menú en la cabecera. Es **el mismo `<nav class="menu">`**: solo cambia el CSS (`position: fixed` en móvil, `static` desde `md`), así que no hay que mantener dos menús ni el lector de pantalla los anuncia dos veces.
  - **Orden del foco:** en el HTML el menú va justo después de la marca, así que con Tab el foco pasa de la cabecera a la barra inferior y luego vuelve al contenido. Visualmente es un salto, pero **no lo considero un problema**: el orden es lógico (primero la navegación, después el contenido), es el mismo en todas las páginas y es el que sigue el lector de pantalla. Quien navega con teclado puede usar «Saltar al contenido» para no pasar por el menú. Lo que sí sería un problema es que la barra tapase lo que tiene el foco: lo he comprobado tabulando por el final de Normas a 390 px y el navegador centra el elemento enfocado, que queda por encima de la barra. Además, `.pagina` reserva abajo el alto de la barra para que no tape el pie.
- **Resumen de la reserva encima en móvil y a la derecha en escritorio.** En el móvil solo hay una columna y lo primero que hay que leer es *qué* se está confirmando (fecha, hora, pista), antes de elegir invitados y aceptar las normas. En escritorio sobra ancho: el formulario, que es la tarea, va a la izquierda y con el doble de ancho, y el resumen pasa a una columna derecha con `position: sticky` para que siga a la vista mientras se rellena. El orden del HTML no cambia (resumen antes que formulario), así que el lector de pantalla y el teclado lo recorren igual en todos los tamaños.
- **La rejilla de turnos no necesita breakpoints.** `repeat(auto-fill, minmax(min(100%, 14rem), 1fr))` hace que la propia rejilla calcule cuántas tarjetas caben: 1 columna a 360 px, 2 a 768 px y 4 a 1440 px. Depende del ancho que tiene la lista, no del de la pantalla, así que también funciona si la lista cambia de sitio o si el usuario amplía el texto.
- **Páginas de lectura con índice lateral desde `lg`.** Por debajo, el índice va encima del texto. Desde `lg` pasa a una columna de 15 rem fija al hacer scroll, para saltar de apartado sin volver arriba; desde `xl` se ensancha a 19 rem porque sobra espacio.

**Alternativa descartada: menú hamburguesa (desplegable) en móvil.** Ganaría espacio: sin la barra, `<main>` pasaría del 76,7 % real a 390 px a unos 83,0 % (estimación a partir de las dos medidas del README: con barra restada y sin restar). Pero lo descarto:

- *Ergonomía:* el botón suele ir arriba, fuera del alcance del pulgar, y cada cambio de página son dos toques en vez de uno.
- *Accesibilidad:* hay que gestionar `aria-expanded`, el foco al abrir y cerrar y la tecla Esc; si falla, el menú queda inaccesible. Las opciones escondidas también se descubren menos.
- *Mantenimiento:* necesita JavaScript, y el proyecto funciona sin JS. Con cuatro enlaces la barra todavía los muestra todos en una línea (con letra un paso menor en móvil); a partir de cinco o seis sí me plantearía otra solución.

Con cuatro destinos, 61 px de barra (6,3 puntos de superficie) son un precio razonable por tener la navegación siempre a un toque.

**Otra corrección apoyada en medidas (Fase 3):** con el margen lateral original de 16 px, `<main>` ocupaba el 86,8 % a 390 px, por encima del 85 %. Subí el margen en móvil a 24 px y adelanté el margen ancho a `md`: 83,0 %.

## 7. Hojas alternativas (RA2 · CE d y e)

- **El tema solo redefine tokens.** El selector de tema (Sistema, Claro, Oscuro) no cambia ningún componente: `:where(:root:has([name="tema"][value="oscuro"]:checked))` solo fuerza `color-scheme`, y cada `--color-*` está publicado con `light-dark(claro, oscuro)`. La hoja de impresión hace lo mismo: redefine los `--color-*` con el mapa `$impresion` de `_tokens.scss`. Así hay una sola fuente de verdad: un componente nuevo funciona en los dos temas y en papel sin escribir nada más, y un cambio de color corporativo se hace solo en `_tokens.scss`. *Descartado:* reglas `.tema-oscuro .boton {…}` por componente, porque duplican cada componente por tema y suben la especificidad.
- **El tema no se recuerda al cambiar de página.** Si marco *Oscuro* en Turnos y paso a Mis turnos, la página nueva vuelve a *Sistema*: sin JavaScript ni servidor, una página no sabe lo que se eligió en la anterior. Se resiente la heurística de Nielsen **«Control y libertad del usuario»** (y la de **consistencia**): la persona eligió algo y el sistema lo olvida, así que tiene que repetir la elección en cada página. Aun así, *Sistema* es el valor por defecto correcto: respeta lo que la persona ya configuró en su dispositivo (modo oscuro por la noche, alto contraste…), así que en la mayoría de los casos no necesita tocar el selector. El selector queda para quien quiera otra cosa en un momento concreto. Guardar la elección (`localStorage` o una cookie) es programación y queda fuera de este módulo.
- **Qué quité de la impresión y por qué.** En papel no se puede pulsar nada, así que oculto el enlace de salto, el menú (además es `position: fixed` en móvil, y el papel usa los estilos de móvil porque un A4 mide unos 794 px: saldría impreso encima del contenido), el selector de tema, los enlaces legales del pie y los botones. Quito los fondos de la cabecera y del pie para ahorrar tinta, y la rejilla `.pagina` (con `100dvh` el pie se iría al fondo de la hoja y el hueco de la barra dejaría un blanco inútil). Los enlaces que quedan salen en negro y con su dirección escrita detrás, salvo los anclas internas, el correo (ya se lee) y la marca. `dl`, `table` y `.aviso` llevan `break-inside: avoid` para que ningún dato quede partido entre dos hojas. Resultado: `docs/justificante.pdf` cabe en una sola hoja A4, también con *Oscuro* marcado.
