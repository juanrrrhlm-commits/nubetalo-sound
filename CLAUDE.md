# Nubetalo Sound — instrucciones del proyecto

## ECC (Everything Claude Code) — uso obligatorio en todas las sesiones

- El plugin `ecc@ecc` (https://github.com/affaan-m/ECC) está habilitado a nivel de proyecto en `.claude/settings.json`; Claude Code lo instala automáticamente al abrir el repo (aprobar el marketplace si lo pide).
- Reglas ECC (`common` + `cpp`) viven en `.claude/rules/ecc/` y aplican siempre.
- Usa las skills, agentes y comandos de ECC siempre que apliquen: planificación antes de implementar, TDD, revisión de código (`/code-review`), revisión de seguridad y verificación antes de dar algo por terminado.
- Si `/plugin list` no muestra `ecc@ecc`, ejecuta `/plugin marketplace add https://github.com/affaan-m/ECC` y `/plugin install ecc@ecc`.
- No apiles instalaciones: no ejecutes `install.sh --profile full` encima del plugin.

## LLM Council (Ole Lehmann) — skill general del proyecto

- Skill `llm-council` en `.claude/skills/llm-council/` (fuente: https://github.com/aiwithremy/claude-skills-llm-council, de Ole Lehmann).
- Úsala siempre que haya una decisión con costo real de equivocarse o el usuario diga "council this", "pressure-test this", "debate this", "estoy dudando entre X e Y": 5 asesores en paralelo, revisión anónima entre pares y veredicto del chairman, presentado en el chat.
- No la uses para preguntas triviales o de una sola respuesta correcta.

## MCP de normativa colombiana

- Servidor `normativa-colombia` (https://github.com/Angelthebestone/Normativa-colombiana-MCP) declarado en `.mcp.json`.
- Úsalo para consultar leyes, decretos y jurisprudencia de Colombia. Verifica siempre la vigencia en SUIN-Juriscol: no sustituye asesoría legal.
- Las consultas viajan a servidores del Estado colombiano con la IP del usuario; no consultar datos sensibles de procesos personales.
- Requiere acceso de red a los dominios `.gov.co` y `normograma.info`.
- En la nube, `NODE_USE_ENV_PROXY=1` (en `.mcp.json`) hace que Node use el proxy del entorno; sin eso las consultas fallan con ENOTFOUND. Es inofensivo en local.

## Reparto de modelos entre agentes (líder piensa, Sonnet escribe, Haiku explora)

- **Líder (sesión principal):** planifica, decide y revisa. No leas archivos masivamente ni escribas grandes bloques de código tú mismo.
- **Exploración y lectura** → subagente `Explore` (Haiku, solo lectura, definido en `.claude/agents/Explore.md`). Úsalo siempre antes de leer varios archivos.
- **Escritura de código** → subagente `implementer` (Sonnet, `.claude/agents/implementer.md`) con instrucciones concretas.
- Para pensar a fondo o decidir arquitectura, el líder debería ser Opus (`/model opus`); si la sesión ya es Sonnet, igual delega la lectura a `Explore`.
- Los agentes de ECC (`ecc:planner`, `ecc:code-reviewer`, etc.) se siguen usando para planificar y revisar.
