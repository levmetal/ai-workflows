# Instalar las apps Craft como MCP

1. Descarga la app desde `github.com/storytold/<app>/releases` (vectorcraft, photocraft, designcraft).
2. Registra su CLI. Sustituye lo que va entre `< >`:

```bash
claude mcp add --scope user vectorcraft -- "<ruta>/vectorcraft-cli" mcp \
  --automation-read-root "<carpeta de proyectos>" --automation-write-root "<carpeta de proyectos>"

claude mcp add --scope user photocraft -- "<ruta>/photocraft-cli" mcp \
  --automation-read-root "<carpeta de proyectos>" --automation-write-root "<carpeta de proyectos>"

claude mcp add --scope user designcraft -- "<ruta>/designcraft-cli" mcp
```

3. Comprueba con `claude mcp list` y abre una sesión nueva.

Autoriza solo la carpeta donde trabajas, no todo el disco.
