# Cafetería Salta · Demo Sistema RAVE (VB 26)

Demo HTML5 de un solo archivo (`index.html`), sin dependencias ni servidor. Café de especialidad · pet friendly.

- Menú público/turnero: abrir `index.html` (o `?mesa=I5`, `?mesa=E2` para la carta de una mesa).
- Acceso del equipo: `index.html#acceso` — ADMIN · 1234 (más usuarios de prueba en la pantalla de acceso).
- Datos: *Configuración → Datos de la demo* permite **Cargar datos de ejemplo** o **Vaciar demo (en blanco)**.
- Los datos se guardan en el navegador (localStorage). Todos los datos son de ejemplo.

Desarrollado por VINCULAR BUSINESS · Sistema RAVE.

## V27.64 · estética final de Vincular Business (06/12/2026)
- Negro #0B0B0D y naranja #FF841A como el resto de las demos (sólo colores y letra: no cambia ninguna función ni dato). Plan VB Pro.
- Se aplica con `python3 <AlmacenRAVE>/tools/demos/vb_skin.py cafeteria index.html` (idempotente).

## V27.74 · listas nuevas, Vender con cantidad y acceso por el logo (19/12/2026)
- **Listas** con el diseño nuevo de Vincular Business: «Filtrar», «Columnas» y «Fecha» al lado del buscador, paginado abajo (filas por página), columnas que se ocultan y se recuerdan, iniciales del nombre y botón de WhatsApp.
- **Vender:** se elige el artículo, el cursor pasa a la cantidad y con Enter vuelve a «Buscar». Con el lector de código suma 1 y sigue.
- **Periféricos y ticket:** «¿Qué querés configurar?» baja hasta la sección elegida e interruptores con su forma (balanza).
- **Para entrar al sistema:** doble clic en el logo de la web o «Acceso del equipo»; lo indica una franja chica abajo en la web (se puede cerrar). Sin claves: se elige el usuario.
- **Sin Centro Inteligente** en la demo (es del plan Pro y Total). «Menú y web» con Menú público y Legal.
- Se aplica sobre el `index.html` publicado con `python3 tools/vb_v2.py index.html` (kit en `tools/vb2_kit.js`, armado desde la fuente de AlmacenRAVE).
