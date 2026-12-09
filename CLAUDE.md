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

## Blender (código 3D con Python/bpy)

- Plugin `blender-developer-tools` (https://github.com/TMHSDigital/Blender-Developer-Tools, rama `plugin-dist`) habilitado en `.claude/settings.json`: 26 skills (bmesh, geometry nodes, materiales procedurales, scripts headless, exportación a motores, add-ons, Blender 4.5 LTS y 5.x) más la skill `blender-rules` con guardarraíles contra errores comunes de la API.
- Úsalo siempre que se escriba o revise código `bpy`/Blender. Para scripts, preferir ejecución headless (`blender --background --python script.py`).
- Licencia del contenido: CC BY-NC-ND 4.0 (no comercial, sin derivadas). Por eso se instala como plugin y **no se copian sus archivos al repo**.
- El plugin opcional `blender-live-session` (MCP oficial de Blender, requiere Blender 5.1+ y `uv` en la máquina local) **no** está habilitado.
