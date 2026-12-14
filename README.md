# HFGR-app Agents

Prompts fuente, perfiles de OpenCode y skills para coordinar el trabajo de HFGR-app. Incluye los requisitos y contratos que consumen los agentes para mantener el alcance y las reglas de datos alineados.

## Estructura

- `agents/frontend/` y `agents/backend/`: prompts fuente detallados por rol.
- `.opencode/agents/`: perfiles que OpenCode carga para cada agente.
- `.opencode/commands/ejecuta-agentes.md`: comando coordinador del flujo full-stack.
- `.opencode/skills/`: guía visual y movimiento.
- `AGENTS.md` y `docs/`: instrucciones y contratos compartidos.

## Uso

Abre este repositorio como workspace en OpenCode y ejecuta `/ejecuta-agentes`. El comando instruye al orquestador a leer los requisitos, contratos y prompts antes de coordinar frontend y backend.

Los prompts no sustituyen los datos locales del proyecto: videos, anotaciones, base de datos y modelos no se distribuyen en este repositorio.
