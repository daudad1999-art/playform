# PLAYFORM — notas para Claude Code

Plataforma de arte interactivo jugable: juegos creados con IA, organizados en universos, con catálogo inmersivo, vista previa de cine, LIVE, AWARDS y estudio Play to Create. Ahora es un prototipo de un solo archivo.

## Estructura
- `index.html`: toda la web (HTML + CSS + JS en un bloque `{ ... }`). Router por hash (`#home`, `#explore`, `#crear`, `#live`, `#awards`, `#mi-espacio`, `#<universo>`, `#juego-<id>`, `#creador-<id>`).
- `covers/<id>.jpg`: portadas. Para añadir una, guarda la imagen con el id del juego y añade el id al `Set` `COV`.
- Librerías por CDN (sin build): Three.js r128 (cdnjs) + examples/js de three@0.128.0 (jsdelivr) para bloom, Lenis 1.1.20 (jsdelivr).

## Dirección visual (decidida con la fundadora)
- Negro profundo, acento verde eléctrico `#c6ff2e` usado con moderación (no en el hover de los juegos).
- Portadas fotorrealistas de cine estilo Higgsfield; tipografía ancha (Archivo) + fina futurista (Jost) en la entrada.
- Referencias: Higgsfield (web y portadas), Awwwards (scroll, transiciones), Vault Nine / Vault XYZ (entrada futurista, botones píldora finos).
- Cada universo tiene estilo propio: ARTVERSE (Fraunces cursiva, malva), LITTLE WORLDS (Baloo, amarillo), REIMAGINED (Press Start 2P, neón rosa, scanlines), CINEMA (Jost ultrafina / Archivo, ámbar, bandas de cine).

## Piezas clave en `index.html`
- `vHome` + `entryInit`: entrada 3D en un cráter lunar; el haz de la pilona se atenúa con el scroll; botón ENTER (`enterWorlds`) con inmersión en el haz y destello hacia las salas `#ues`.
- Salas de universo (`.ue`) a pantalla completa, apiladas con `position:sticky`.
- Hover de juego: pestaña flotante tipo Netflix (`popShow`) con el juego en vivo; clic → Quick Look (`qlOpen`) con transición FLIP y navegación entre juegos.
- Capa inmersiva: Lenis, revelado de texto, parallax `data-px`, zoom `data-zoom`, marquee, View Transitions.
- Juegos jugables: `eLight` (Artverse), `eBakery` (Little Worlds, idiomas), `eRally` (Reimagined), `eStory` (Cinema y juegos con historia en `ST`).
- Datos de demostración en `U` (universos), `C` (creadores), `G` (juegos), `LIVES`.

## Pendiente
- ~~Portadas Higgsfield~~ hechas en V10: 14 juegos con portada (1920×1080). Faltan `ultima-senal` y `faro` (se dibujan en canvas).
- ~~EXPLORE~~ hecho en V10 (`vExp`/`expWire`: carrusel EN FOCO, «¿Qué te apetece hoy?» con `MOODS`, barra de filtros fija con búsqueda, duración `DURS`, colecciones).
- ~~CREATE y LIVE~~ hechos en V11. CREATE (`vEd`/`edWire`): prompt «Generar mundo» que `aiParse` traduce a parámetros (simulado, sin API), pasos Idea → Mundo → Publicar, pestañas Mundo/Luz/Forma, captura, pantalla completa, publicar con universo y remix. LIVE (`vLive`/`liveWire`): reacciones flotantes, capítulos `LCH` con tiempo en emisión, mensaje fijado `LPIN`, filtros por tipo, agenda `NEXT` con «Recordarme» (`S.rem`) y bloque «Emite tu proceso».
- Siguiente idea: conectar «Generar mundo» a una IA real (Claude) cuando haya backend.
- Ideas para la entrada: túnel de luz al pulsar ENTER, haz con el color de cada universo, sonido ambiente.

## Cómo probar
Abrir `index.html` en el navegador (o `npx serve .`). Respetar `prefers-reduced-motion`; todo debe funcionar en tablet.
