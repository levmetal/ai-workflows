# ai-workflows

Respaldo central de documentos para flujos de IA.

| Carpeta | Qué va ahí | Se carga con el plugin |
|---|---|---|
| `skills/<nombre>/SKILL.md` | Flujos que se activan solos según la tarea | Sí |
| `agents/<nombre>.md` | Subagentes con un rol concreto | Sí |
| `commands/<nombre>.md` | Comandos `/` | Sí |
| `mcps/` | Inventario y notas de servidores MCP | No |
| `prompts/` | Prompts reutilizables | No |
| `guias/` | Aprendizajes, comparativas, decisiones | No |
| `plantillas/` | Puntos de partida para crear documentos nuevos | No |

## Instalar en otra PC

```bash
claude plugin marketplace add levmetal/ai-workflows
claude plugin install ai-workflows@ai-workflows
```

Si las skills ya están en `~/.claude/skills`, instalar el plugin las duplica.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/es/): `tipo(categoria): descripción`.

- **Tipos:** `feat` (documento nuevo), `fix` (corrección), `docs` (notas, README), `refactor` (reorganizar), `chore` (mantenimiento).
- **Categorías:** `skills`, `agents`, `commands`, `mcps`, `prompts`, `guias`, `plantillas`.

Ejemplo: `feat(skills): agregar skill de diseño mixto`

## Regla: agnóstico y plug and play

Sin rutas de una máquina ni nombres de usuario. Cada skill detecta las herramientas disponibles, usa marcadores `<así>` y dice qué hacer si falta algo.

## Antes de subir

Sin claves, tokens, contraseñas ni datos de clientes. Solo material propio; lo de terceros se anota con su enlace.
