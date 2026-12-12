# Sonrisa Plena v2 – Lista de cambios por archivo

**Cómo ejecutarlo:** descomprime la carpeta, ábrela en VS Code y usa **Live Server** (clic derecho en `index.html` → *Open with Live Server*). Debe abrirse con un servidor porque `main.js` carga las fotos desde `img/`.

```
SonrisaPlena_v2/
├── index.html    → estructura (HTML semántico)
├── styles.css    → capa visual (tokens, componentes, animaciones)
├── main.js       → lógica (agendamiento, Mis citas, panel, animaciones)
├── img/          → 21 fotos .jpg (antes iban en base64 dentro del HTML)
└── CAMBIOS.md
```

## Arquitectura (antes → ahora)
- **Antes:** un solo `index.html` de ~1,5 MB con CSS, JS y fotos en base64.
- **Ahora:** HTML, CSS y JS separados (separación de responsabilidades) y fotos como archivos, con `loading="lazy"`. El HTML pesa unos 30 KB y las fotos se descargan solo cuando se van a ver.

## styles.css (nuevo, reemplaza el `<style>` interno)
- **Tokens en `:root`:** `--navy #0A1A33`, `--gold #D2B67C`, `--gold-text #7A5B24`, `--cream #F1F4F8` (fondo de secciones), `--primary-tint`, `--muted`, radios de 16 px y sombras suaves. Incluye alias de los nombres anteriores para no romper el JS.
- **Dirección visual B "navy profundo y oro champán":** navy `#0A1A33`, oro champán `#D2B67C` (sobre fondos oscuros) y oro oscuro `#7A5B24` para texto sobre blanco (contraste 6,3:1). Se eliminó el verde.
- **Tipografía:** Manrope en toda la página; títulos ligeros (300) con la frase clave en negrita, y etiquetas en mayúsculas con letras espaciadas. Escala fluida con `clamp()`.
- **Enfoque mobile-first:** los estilos base son para celular y `@media (min-width)` agrega el escritorio.
- **Componentes nuevos:** barra superior, encabezado que se encoge, franja de confianza, tarjetas de servicio, pasos 01-02-03, carrusel, testimonios, FAQ, llamado final, mapa del pie, barra fija inferior en celular, barra de progreso y resumen compacto del agendamiento.
- **Accesibilidad:**
  - foco visible (`:focus-visible`);
  - botones y controles de mínimo 44 px;
  - contraste AA;
  - `prefers-reduced-motion` desactiva todas las animaciones.
- **Se eliminó:** el CSS del probador RA y las animaciones de scroll de la versión anterior.

## index.html
- **Inicio reestructurado en 11 bloques:**
  1. barra superior (dirección y teléfono);
  2. encabezado fijo con "Agendar cita";
  3. hero con el título "Tu sonrisa, *en manos expertas*", los botones "Agendar cita" y "Escribir por WhatsApp", la calificación y la foto;
  4. franja de cifras;
  5. 8 servicios;
  6. cómo funciona;
  7. carrusel de especialistas;
  8. testimonios;
  9. preguntas frecuentes;
  10. llamado final;
  11. pie con mapa, horarios y contacto.
- **Agendar:** barra de progreso (`role="progressbar"`), resumen compacto fijo en celular, botón "Atrás" y, en la confirmación, "Añadir al calendario".
- **Formulario:** cada campo tiene `aria-describedby` hacia su mensaje de error (`aria-live`).
- **Se conservan** los mismos `id` que usa la lógica de agendamiento, Mis citas, panel, Nosotros y Contacto.

## main.js (la lógica de negocio se conserva)
- **Sin cambios:** datos (8 servicios, 11 especialistas), reglas del agendamiento (especialistas filtrados por servicio, horarios ocupados), guardado (base de datos o navegador), Mis citas, cancelación y panel.
- **Fotos:** `pic()` carga `img/<id>.jpg` con `loading="lazy"`.
- **Rutas:** además de `#agendar-ID` acepta `#agendar?servicio=ID`. Las 8 tarjetas del inicio llevan al paso 1 con el servicio preseleccionado.
- **Animaciones nuevas:**
  - a) título palabra por palabra (600 ms, en CSS);
  - b) encabezado que se encoge después de 80 px de scroll (`requestAnimationFrame` y evento pasivo);
  - c) tarjetas que aparecen subiendo 16 px con 80 ms entre una y otra (`IntersectionObserver`);
  - d) contador de cifras que se anima una sola vez.
- **Carrusel accesible:** `aria-roledescription`, diapositivas "n de 11", botones que se deshabilitan en los extremos y navegación con las flechas del teclado.
- **FAQ:** acordeón con `aria-expanded` y `aria-controls`, y región con `aria-labelledby`.
- **Validación en línea:** cada campo se valida al salir de él y se corrige mientras escribes. El documento y el celular solo aceptan números.
- **.ics:** archivo iCalendar (RFC 5545) con hora de Medellín (UTC-5), duración del servicio y recordatorio 2 horas antes.
- **Barra inferior en celular:** el `body` recibe `padding-bottom` igual a su alto y la barra se oculta dentro de Agendar.

## Encabezados animados por tema (páginas internas)
- Testimonios en estilo editorial: sin tarjeta ni fondo gris, con línea dorada lateral y la cita en tamaño grande.
- Fondo navy con texto blanco (alto contraste) e íconos dorados que se mueven según la página:
  - Servicios: dientes y destellos;
  - Agendar y Panel: calendarios y relojes;
  - Mis citas: check que late;
  - Nosotros: corazones y escudos;
  - Contacto: chat, teléfono y ubicación.
- Se hace solo con CSS (`transform` y `opacity`); los íconos son decorativos (`aria-hidden`), en celular se muestran menos y se detienen con "reducir movimiento".

## Modo oscuro
- Botón luna/sol en el encabezado (44 px, `aria-pressed` y etiqueta que cambia).
- Al abrir, sigue la preferencia del sistema (`prefers-color-scheme`); si el usuario elige, se recuerda en `localStorage` (con `try/catch`).
- Un script pequeño en el `<head>` aplica el tema antes de pintar, para evitar el destello blanco.
- Tokens redefinidos en `[data-theme="dark"]`: fondo `#0B1424`, superficies `#111E33`, texto `#E8EDF5`, acentos dorados. El botón principal pasa a dorado para mantener el contraste.

## Seguridad (se mantiene)
- Los datos del usuario se pintan con `textContent`, nunca con `innerHTML`.
- Regex por campo, código de reserva con `crypto.getRandomValues` y documento enmascarado.
- Enlaces externos con `rel="noopener"`.

## Nota académica
Las cifras, la calificación y los testimonios son **de ejemplo** y así se indica en la página.

## Ajustes para la rúbrica de la Actividad 4 (21 de noviembre de 2026)

- **index.html**: sección «Así creamos este sitio» en Inicio con el video del proyecto (`#video`), tabla de precios y tiempos y glosario con enlaces en Servicios, tabla de horarios y listas en Contacto, enlace al video en el pie y segunda fuente (Fraunces) en la línea 12.
- **styles.css** (sección 17, al final): títulos en Fraunces, estilos de la sección del video, tablas con fondo y borde de color, y listas.
- **main.js** (sección 17, al final): constante `VIDEO_YOUTUBE` para pegar el enlace del video, tabla de servicios generada con los datos de `SERVICIOS` y desplazamiento a `#video`. Se corrigió el mensaje de almacenamiento de la línea 48.
- Las líneas citadas en el informe y en el guion (index.html 1-13 y 27-37, styles.css 8-20, main.js 97-106 y 200-205) no cambiaron de posición.

## Corrección de fotos del carrusel de especialistas (21 de noviembre de 2026)

- **main.js** (función `pic`, línea 12): si una foto no carga, se reintenta una vez; si vuelve a fallar, se muestran las iniciales del especialista en lugar del ícono de imagen rota.
- **main.js** (`renderCarrusel`): las fotos del carrusel cargan de inmediato (sin `loading="lazy"`), porque la carga diferida dentro de un desplazamiento horizontal no siempre se dispara.
- **styles.css** (al final): estilo `.foto-ph` para las iniciales.

## Política de tratamiento de datos (Ley 1581 de 2012)

- **index.html**: los textos «Política de datos» del formulario de citas, del formulario de contacto y del pie de página ahora abren un diálogo (`#dlg-pol`) con los datos que se piden, para qué se usan, dónde se guardan y los derechos del titular.
- **main.js** (sección 18, al final): un solo manejador abre el diálogo desde los tres enlaces. El botón «Borrar mis datos de este navegador» elimina solo la llave `sonrisa-plena-citas` de `localStorage` (derecho de supresión) y conserva el tema claro/oscuro.
- **styles.css** (sección 18, al final): estilo del enlace `.link-pol` (accesible con teclado) y del diálogo largo `.dlg-doc`.

## Pestaña «Video» en el menú

- **index.html**: nueva pestaña «Video» en el menú principal (entre Nosotros y Contacto) y nueva vista `#v-video` con el video del proyecto y una explicación en texto de lo que se dice en cada parte (problema y objetivo, estructura y HTML, navegación y agendamiento, diseño, Git y publicación). La sección del video sale de Inicio.
- **main.js**: se agregó `'video'` a la lista `VISTAS` (línea 96), así `route()` muestra la vista sin cambiar su código. Se retiró el desplazamiento automático a `#video`, que ya no hace falta.
- **styles.css** (sección 19, al final): tarjetas del resumen, adaptables y con modo oscuro.
- La línea 34 de index.html cambió de contenido (se agregó la pestaña), sin mover las demás líneas citadas en el informe.

## Historial de versiones

- **index.html**: enlace «Historial de versiones» en el pie (columna Contacto) y diálogo `#dlg-hist` con las versiones 1.0 a 1.5 y el enlace a los commits del repositorio.
- **main.js** y **styles.css** (sección 19, al final): apertura y cierre del diálogo y estilo de la lista.
- Gestión de cambios: cada versión se subió como un commit separado, con su descripción, para conservar la trazabilidad.

## Video del proyecto en YouTube (versión 1.6)

- **main.js**: `VIDEO_YOUTUBE` apunta al video publicado (https://youtu.be/_PgZr43LglI). La pestaña Video lo muestra con el reproductor de youtube-nocookie.com (modo de privacidad mejorada de YouTube).
- **index.html**: versión 1.6 en el historial de versiones y ajuste del texto sobre el uso de inteligencia artificial en el resumen del video.
- **main.js** y **styles.css** (sección 21): enlace «Ver el video en YouTube» bajo el título de la sección. Si el sitio se abre como archivo (file://), el navegador no envía el encabezado Referer, que YouTube exige (error 153); en ese caso se muestra el enlace en lugar del reproductor.

## Actividad 5 · Sprint 1 · HU-03 Accesibilidad (versión 1.7)

Auditoría automática con axe-core 4 (reglas WCAG 2.0, 2.1 y 2.2 niveles A y AA) en las 8 vistas, en modo claro y oscuro. Se encontraron 3 tipos de problema en 70 elementos y se corrigieron:

- **Orden de títulos** (moderado): los títulos del pie de página eran `h4` después de un `h1`. Ahora son `h2` con la misma apariencia (`.foot-h`).
- **Nombre accesible distinto del texto visible** (grave, WCAG 2.5.3): las tarjetas de servicios del inicio y el mapa tenían un `aria-label` que no incluía el texto visible. Se quitó; el mapa conserva la dirección en un texto solo para lectores de pantalla.
- **Rol no permitido** (menor): las diapositivas del carrusel de especialistas pasaron de `article` a `div` con `role="group"`.

La segunda auditoría mostró casos que la primera no alcanzaba a reportar, y se corrigieron:

- **Orden de títulos** en Servicios, detalle de servicio, Agendar y Contacto: se agregaron títulos `h2` (visibles o solo para lectores de pantalla) para que no se salte del `h1` al `h3`.
- **Domingos del calendario**: el nombre accesible «Domingo cerrado» no incluía el número visible; ahora dice, por ejemplo, «7, domingo: cerrado».

Resultado: 0 problemas en la tercera auditoría, en las 8 vistas y en los dos temas.

## Actividad 5 · Sprint 1 · BUG-06 Contacto se salía de la pantalla en celular (versión 1.7.1)
- **Hallazgo:** en la prueba en celular (375 px) de la v1.7, la vista Contacto medía 584 px de ancho: las tarjetas de dirección y horario quedaban cortadas.
- **Causa raíz:** la tabla de horarios tiene `min-width:560px` para desplazarse dentro de su recuadro, pero los elementos de una grilla CSS no se encogen por debajo de su contenido mínimo (`min-width:auto`), así que la tabla ensanchaba toda la columna.
- **Solución:** `styles.css` → `.grid>*,.two>*{min-width:0}`. Ahora la tabla se desplaza dentro de su recuadro y todas las vistas miden 375 px.
- **Accesibilidad del desplazamiento:** como el recuadro de la tabla ahora se desplaza, en `index.html` se le agregó `tabindex="0"`, `role="region"` y un nombre (`aria-label`), para poder desplazarlo con el teclado (WCAG 2.1.1). La auditoría volvió a dar 0 problemas.

## Actividad 5 · Sprint 1 · HU-01 Reprogramar cita (versión 1.8)

- **main.js** (sección 22): botón «Reprogramar» en cada cita programada de Mis citas. Abre un diálogo con la nueva fecha (lista de días hábiles) y los horarios libres del mismo especialista. Al confirmar se conserva el código, se libera el horario anterior y se ocupa el nuevo. La cita queda marcada como «reprogramada».
- Validaciones: no deja confirmar sin fecha y hora, deshabilita la hora actual y las ocupadas, y vuelve a revisar si el horario se ocupó mientras el usuario elegía.
- **index.html**: diálogo `#dlg-rep` y versión 1.8 en el historial. La respuesta de preguntas frecuentes sobre cambios de cita explica la nueva opción.
- **styles.css** (sección 22): botones de acciones de la cita y diálogo.

## Actividad 5 · Sprint 2 · HU-02 Añadir al calendario (versión 1.9)

- **main.js** (sección 23): cada cita programada de Mis citas tiene «Añadir al calendario (.ics)» y «Google Calendar ↗». Antes solo se podía descargar el .ics en la pantalla de confirmación, justo después de agendar.
- El archivo .ics sigue el estándar iCalendar (RFC 5545) e incluye un recordatorio 2 horas antes. Si la cita se reprograma, el archivo y el enlace usan la nueva fecha.
- El enlace de Google Calendar abre el evento ya lleno (servicio, fecha, hora, lugar y código) para que la persona lo guarde en su propia cuenta; el sitio no pide permisos ni accede al calendario.
- **index.html**: enlace «Google Calendar ↗» también en la confirmación y versión 1.9 en el historial.
- **Error corregido (BUG-04):** la función `icsEsc` no escapaba el punto y coma (escribía `'\;'`, que en JavaScript es solo `;`). Un texto con `;` habría partido el campo del .ics. Ahora escribe `\;`, como pide el RFC 5545.

## Actividad 5 · Sprint 2 · HU-04 Buscador de preguntas frecuentes (versión 1.10)

- **index.html**: campo «Busca en las preguntas frecuentes» (con `role="search"`) sobre la sección de preguntas del inicio y versión 1.10 en el historial.
- **main.js** (sección 24): filtra mientras se escribe, por palabras de la pregunta o de la respuesta, sin importar tildes ni mayúsculas. Abre las respuestas que coinciden y anuncia cuántas hay. Si no hay resultados, ofrece el enlace a Contacto.
- Nuevas preguntas: horario de atención, duración de una cita, cómo recordar la cita y dirección (de 5 a 9 preguntas), con los mismos datos que ya muestra el sitio.
- **styles.css** (sección 24): campo de búsqueda en modo claro y oscuro.

## Actividad 5 · Sprint 2 · BUG-07 La búsqueda «dirección» no encontraba la pregunta de ubicación (versión 1.10.1)
- **Hallazgo:** en la prueba de la v1.10 publicada, buscar «direccion» o «dirección» en las preguntas frecuentes mostraba «No encontramos esa pregunta», aunque la pregunta de ubicación existe («¿Dónde quedan?»). «ubicacion», «donde» y «poblado» sí la encontraban.
- **Causa raíz:** el buscador compara el texto de la pregunta y la respuesta, y ninguno de los dos contenía la palabra «dirección», que es la que más usaría un paciente.
- **Solución:** `main.js` → la pregunta pasa a «¿Dónde quedan? ¿Cuál es la dirección?» y la respuesta empieza con «Nuestra dirección es…». Ahora «direccion», «dirección», «ubicacion», «donde» y «poblado» la encuentran.

