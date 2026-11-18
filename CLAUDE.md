# Nubetalo Sound — instrucciones del proyecto

## ECC (Everything Claude Code) — uso obligatorio en todas las sesiones

- El plugin `ecc@ecc` (https://github.com/affaan-m/ECC) está habilitado a nivel de proyecto en `.claude/settings.json`; Claude Code lo instala automáticamente al abrir el repo (aprobar el marketplace si lo pide).
- Reglas ECC (`common` + `cpp`) viven en `.claude/rules/ecc/` y aplican siempre.
- Usa las skills, agentes y comandos de ECC siempre que apliquen: planificación antes de implementar, TDD, revisión de código (`/code-review`), revisión de seguridad y verificación antes de dar algo por terminado.
- Si `/plugin list` no muestra `ecc@ecc`, ejecuta `/plugin marketplace add https://github.com/affaan-m/ECC` y `/plugin install ecc@ecc`.
- No apiles instalaciones: no ejecutes `install.sh --profile full` encima del plugin.
