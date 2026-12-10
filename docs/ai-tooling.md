# Herramientas de IA en Melange

Este documento explica cómo conviven los agentes del proyecto (`.claude/agents/`) con los
plugins y skills instalados a nivel de usuario: **oh-my-claudecode** (OMC), **Hallmark** y
**CoDesign**. `AGENTS.md` sigue siendo la fuente única de reglas: si un plugin o skill propone
algo que la contradice, manda `AGENTS.md`.

> OMC, Hallmark y CoDesign se instalan en `~/.claude/` de cada desarrollador; no viven en el
> repositorio. Quien no los tenga instalados puede seguir trabajando solo con lo de
> `.claude/`.

## Agentes: cuál usar

Los agentes del proyecto llevan el prefijo `melange-` para no confundirse con los de OMC
(que se llaman `oh-my-claudecode:<nombre>`). Los del proyecto conocen las reglas de Melange
(COP en enteros, `env.ts`, Zod, `requireAdmin()`, Ley 1581…); los de OMC son genéricos.

| Tarea                             | Usar                                   | No usar en su lugar                                                                      |
| --------------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------- |
| Revisión de código antes de un PR | `melange-code-reviewer`                | `oh-my-claudecode:code-reviewer`                                                         |
| Pruebas Vitest / Playwright       | `melange-qa-tester`                    | `oh-my-claudecode:test-engineer`, `oh-my-claudecode:qa-tester` (CLI con tmux, no aplica) |
| Auditoría de seguridad            | `melange-security-auditor`             | `oh-my-claudecode:security-reviewer`                                                     |
| Esquema Prisma y migraciones      | `melange-db-architect` + `/db-migrate` | —                                                                                        |
| Diseño visual de páginas nuevas   | skill `hallmark`                       | `oh-my-claudecode:designer`                                                              |
| Piezas gráficas (posts, flyers)   | CoDesign / Canva                       | — (no generan código de la tienda)                                                       |

Los agentes de OMC sin equivalente en el proyecto (`explore`, `debugger`, `tracer`, `architect`,
`planner`, `critic`, `verifier`, `git-master`…) se pueden usar libremente, siempre con las
reglas de `AGENTS.md`.

Comandos: `/new-feature`, `/open-pr` y `/db-migrate` son los del flujo del proyecto. El skill
`oh-my-claudecode:pr` puede redactar el cuerpo de un PR, pero el PR se abre con `/open-pr`
(checks + plantilla de `.github/pull_request_template.md`).

## oh-my-claudecode: qué no ejecutar en este repositorio

- **`/deepinit`** genera `AGENTS.md` jerárquicos por carpeta y **`/drydock`** siembra
  `CLAUDE.md` y `GLOSSARY.md`: pisarían las reglas del proyecto. No los ejecutes aquí.
- **`/omc-setup`** escribe un `~/.claude/CLAUDE.md` global con instrucciones de OMC. Si lo
  ejecutas, revisa que no contradiga `AGENTS.md` (idioma, flujo de Git, seguridad).
- **Modos autónomos** (`autopilot`, `ralph`, `team`, `ultragoal`…): OMC los activa también por
  palabras clave en el mensaje. Pueden usarse, pero deben respetar el flujo de Git
  (rama desde `dev`, PR hacia `dev`, checks en verde, nunca push a `qa`/`main`, nunca
  `--no-verify`). Para cancelarlos: `/oh-my-claudecode:cancel`.
- **Memoria:** el estado del plan vive en `docs/progress.md`. La memoria de OMC
  (`.omc/`, notepad, wiki) es local y desechable; está en `.gitignore`.

## Hallmark para el front de la tienda

Hallmark es el skill de diseño para **páginas nuevas** (`/hallmark <pedido>`). Sobre páginas
existentes solo se usa si se pide explícitamente: `/hallmark audit <ruta>` (informe) o
`/hallmark redesign <ruta>`. Cualquier otro cambio de UI se hace con el sistema del proyecto.

Cómo encaja con el stack:

- **Sistema bloqueado.** La primera página construida con Hallmark debe terminar con
  «lock the system», que crea `DESIGN.md` en la raíz. Ese archivo se versiona y desde ahí
  todas las páginas comparten paleta, tipografía y escala (una tienda no debe cambiar de tema
  entre páginas).
- **Tokens en Tailwind v4.** Los tokens de Hallmark (`tokens.css`) se importan desde
  `src/app/globals.css` justo después de `@import "tailwindcss"` y se exponen en `@theme`.
  En los componentes solo se usan esas clases (`bg-background`, `text-foreground`…), nunca
  colores de la paleta por defecto de Tailwind ni hex sueltos.
- **Server Components por defecto.** La interactividad de Hallmark (estados, reveal) va en
  componentes `"use client"` pequeños; respetando las reglas de Cache Components de
  `AGENTS.md`.
- **Contenido real o marcadores.** Hallmark nunca inventa cifras, testimonios ni logos, igual
  que la regla de «Datos de la propietaria». Las fotos de su biblioteca son marcadores que se
  reemplazan por las de Cloudinary; regístralo en `docs/datos-pendientes-propietaria.md`.
- **Idioma y formato.** Textos en español (es-CO); precios con `src/lib/format.ts`.
- **Verificación.** Además de `npm run lint && npm run typecheck && npm test && npm run build`,
  pasar `sloplint` contra el servidor local:

  ```powershell
  node "$env:USERPROFILE\.claude\skills\hallmark\scripts\sloplint.mjs" src/app/globals.css --render --url http://localhost:3000
  ```

  (En macOS/Linux la ruta es `~/.claude/skills/hallmark/scripts/sloplint.mjs`.)

- **Caché de Hallmark.** `.hallmark/*.json` (preflight y registro de temas) es local y está
  en `.gitignore`; `.hallmark/brand-spec.md`, si se crea, sí se versiona.
