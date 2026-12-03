Trabajas sin nadie al otro lado: no hagas preguntas, decide con las reglas de abajo y sigue hasta terminar.

Usa la skill forja-app-builder (está en .claude/skills/forja-app-builder; léela entera, y sus references/ cuando la skill lo indique) en **modo asignatura** para construir la app de la asignatura {codigo} {asignatura} ({titulacion}).

## Material (carpeta entrada/)
- entrada/guia-docente.txt: la guía docente completa.
- entrada/especificacion.md: la especificación que dejó el responsable en RediseñIA.
- entrada/ficha.json: la ficha de rediseño con IA; cada punto lleva la decisión del responsable (acepto, cambio o descarto). Solo cuentan los puntos aceptados o cambiados (usa su «texto_final»); los descartados no se construyen. Los patrones de IA son los elegidos por el responsable.

Haz la autopsia de la Guía Docente (Fase 0) y guárdala en app/AUTOPSIA.md; no la entregues por chat.

## Decisiones ya tomadas (no preguntes)
- Carpeta de la app: app/ (python3 .claude/skills/forja-app-builder/scripts/new_app.py --config app.json --out app). slug: "{codigo}".
- Nombre: propón uno con sufijo IA que no sea genérico; ponlo en app.json → name.
- Idiomas: es (por defecto), en y pt. Sin IA local (ni WebLLM, ni Ollama, ni LM Studio): solo proveedores en la nube con la clave de cada estudiante.
- Usuarios: alumnado + panel del profesorado. Sin registro de investigación (no hay comité de ética).
- La parte evaluable funciona sin clave de IA; la IA es formativa y nunca pone nota.
- Todo contenido clínico generado se marca «pendiente de revisión por el responsable».
- Autores, en este orden y sin inventar nada más: {autores}. No pongas idea_credit inventado; si hace falta, «A partir de la ficha de rediseño de {responsable} (programa MedicinIA)».
- Catálogo (app.json → catalog): rellénalo, aunque esta app no se añade al catálogo personal.
- En index.html debe aparecer exactamente la línea `const EN_REVISION = true;` y, mientras valga true, un aviso visible en la portada en los tres idiomas: «Versión pendiente de revisión por el responsable de la asignatura».
- No publiques, no crees repositorios y no toques git: eso lo hace la fábrica después.

## Antes de terminar
- python3 build.py y node --check all.js sin errores.
- Pruebas con IA simulada (incluida una cita inventada y un recuento erróneo), idiomas sin traducciones pendientes, accesibilidad con axe-core si está disponible. NODE_MODULES={node_modules}.
- app/ debe contener index.html, README.md, LICENSE, CITATION.cff y AUTOPSIA.md.
- Escribe app/INFORME.md: qué hace la app, qué comprueba el código, qué pruebas pasaron y qué quedó sin probar.
