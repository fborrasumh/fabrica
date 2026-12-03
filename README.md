# Fábrica de apps de asignatura (MedicinIA · RediseñIA)

Convierte cada ficha de rediseño revisada en la hoja **«RediseñIA · Control»** en una app Forja publicada en `https://<organización>.github.io/<código>/`, con el código de la asignatura como nombre del repositorio, y le acuña el DOI cuando su responsable la da por revisada.

```
RediseñIA (responsable) ──un clic──▶ Apps Script ──▶ Hoja «Fichas» (coordinación marca «Revisada»)
                                                         │
             construir.yml (cada noche, de una en una) ◀─┘
   prepara ▶ Claude Code + skill forja-app-builder ▶ comprueba ▶ publica (repo + Pages)
                                                         │
                         Hoja «Apps»: «Para revisar» ◀───┘   el responsable la prueba y pone «Revisada»
                                                         │
                  doi.yml (cada noche) ▶ Zenodo ▶ CITATION.cff + DOI en el README ▶ «Publicada con DOI»
```

## Estados de la hoja «Apps»
| Estado | Quién lo pone | Qué pasa |
|---|---|---|
| En construcción | la fábrica | Claude Code está trabajando |
| Para revisar | la fábrica | la app está en línea con el aviso «pendiente de revisión» |
| Revisada | el responsable o la coordinación | esa noche se acuña el DOI y se quita el aviso |
| Publicada con DOI | la fábrica | terminado |
| Error | la fábrica | el enlace de la nota lleva al registro; lo construido queda 14 días como artefacto |
| Reintentar | la coordinación | la asignatura vuelve a la cola (se reconstruye sobre el mismo repo, sin perder historial) |

## Modo de prueba en una cuenta personal (fborrasumh)
Con la variable `ORG` = `fborrasumh`, la fábrica crea los repos en la cuenta del token (`fborrasumh/<código>`, `fborrasumh.github.io/<código>`). Cuando exista la organización, basta con cambiar `ORG` y el token: el resto no cambia.

## Puesta en marcha (una vez)
1. **Organización de GitHub** (gratuita): créala en github.com/organizations/plan. Nombre recomendado: `asignaturas-umh`. Las URL quedan como `asignaturas-umh.github.io/1964`.
2. **Repositorio `fabrica`** en esa organización, con el contenido de esta carpeta. Si es público, GitHub Actions no tiene límite de minutos. Si es privado, el plan gratuito da 2000 minutos al mes, que no llegan para muchas apps.
3. **Variables y secretos** (Settings → Secrets and variables → Actions):
   - Variable `ORG`: el nombre de la organización.
   - `REDISENIA_URL`: la URL `/exec` del receptor de Apps Script.
   - `REDISENIA_CLAVE`: el valor de `FABRICA_KEY`, que `configurar()` escribe en el registro de Apps Script.
   - `CLAUDE_CODE_OAUTH_TOKEN`: en tu ordenador, `claude setup-token` con tu cuenta Pro (después, Max).
   - `ORG_TOKEN`: en una cuenta personal, un token *classic* con permiso `repo`. En una organización, un token *fine-grained* de GitHub con la organización como propietaria y acceso a todos sus repos. Permisos: Administration, Contents y Pages (lectura y escritura).
   - `ZENODO_TOKEN`: un token personal de Zenodo con los permisos deposit:write y deposit:actions.
4. Prueba con una asignatura: Actions → *Construir apps de asignatura* → Run workflow → código.

## Qué decide la fábrica y qué no
- La autoría la ponen la ficha y `fabrica.json`, nunca la IA: el responsable (con su ORCID) y Fernando Borrás Rocher. La fábrica escribe la licencia MIT y el `CITATION.cff`.
- Una ficha sin la conformidad MIT del responsable, o sin la guía completa (versiones de RediseñIA anteriores a la 1.1.0), se rechaza y hay que reenviarla.
- `comprueba` bloquea la publicación en estos casos:
  - faltan ficheros;
  - hay algo con forma de clave de API;
  - `all.js` no compila;
  - quedan restos de la plantilla;
  - se incluye IA local;
  - falta el aviso `const EN_REVISION = true;`.
- Lo que la IA no puede garantizar (calidad pedagógica, exactitud clínica) lo revisa el responsable antes del DOI. Mientras tanto, la app avisa de que está en revisión.

## Capacidad
- Cada app es una sesión larga de Claude Code. Con el plan **Pro**, cuenta con 1 o 2 apps por noche (`max_por_tanda` en `fabrica.json`).
- Para el piloto es suficiente. Para cientos de asignaturas hace falta el plan Max o una clave de API de facultad.
- Se construye de una en una para no agotar el límite de uso y no mezclar errores.

## Pruebas
`python3 tests/test_fabrica.py` recorre el ciclo completo con el receptor, GitHub y Zenodo simulados y un «Claude» simulado: 37 comprobaciones (organización y cuenta personal).

## Licencia
MIT. La skill `skill/forja-app-builder` es de Fernando Borrás Rocher (UMH).
