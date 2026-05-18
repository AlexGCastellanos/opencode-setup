# OpenCode Setup — Sakata Edition

Repositorio de documentación y configuración para instalar y configurar OpenCode desde cero en una máquina nueva.

## Qué incluye

| Componente | Herramientas |
|---|---|
| **LSP** | TypeScript/JS (`typescript-language-server`), Python (`pyright`), Java (`jdtls` + JDK 21) |
| **Formatters** | `ruff` (Python), `prettier` (JS/TS/JSON/MD/HTML/CSS/YAML) |
| **MCP Servers** | `github` (PRs, issues, repos), `context7` (búsqueda de docs), `gh_grep` (búsqueda de código en GitHub) |
| **Agentes** | `code-reviewer` (revisión de código), `docs-writer` (documentación) |
| **Skills** | `model-selector` (selección de modelos por tarea y complejidad) |
| **SDD** | `specify` CLI (GitHub Spec Kit — desarrollo guiado por especificaciones) |
| **Permisos** | Modo "auto" (no pide confirmación excepto para operaciones peligrosas) |

## Instalación rápida

```bash
git clone https://github.com/AlexGCastellanos/opencode-setup.git
cd opencode-setup
bash scripts/install.sh
```

El script instala: Node.js (nvm), OpenCode, LSPs, formateadores, GitHub CLI, GitHub MCP, Spec Kit, y enlaza todas las configuraciones a `~/.config/opencode/`.

### Post-instalación

```bash
# 1. Recargar shell
source ~/.bashrc

# 2. Autenticar GitHub
gh auth login

# 3. Iniciar OpenCode
opencode
```

### Habilitar SDD en un proyecto

```bash
cd mi-proyecto
specify init --integration opencode
```

Luego usa los comandos `/speckit.*` dentro de OpenCode.

## Estructura del repo

```
opencode-setup/
├── config/
│   ├── opencode.json          # Configuración principal de OpenCode
│   ├── agents/
│   │   ├── code-reviewer.md    # Agente de revisión de código
│   │   └── docs-writer.md      # Agente de documentación
│   └── skills/
│       └── model-selector/
│           └── SKILL.md        # Skill para seleccionar modelos por tarea
├── scripts/
│   └── install.sh              # Script de instalación automatizada
└── README.md
```

## Configuración detallada

### Modelos recomendados (model-selector skill)

Pregunta _"qué modelo debo usar para..."_ dentro de OpenCode y la skill te recomendará el mejor modelo según:
- **Fase**: planificación vs ejecución
- **Complejidad**: alta / media / baja
- **Prioridad**: precisión vs velocidad

### LSP Servers

| Lenguaje | Servidor | Extensiones |
|---|---|---|
| TypeScript/JavaScript | `typescript-language-server` | `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs` |
| Python | `pyright` | `.py`, `.pyi` |
| Java | `jdtls` (Eclipse) | `.java` |

### Formateadores automáticos

OpenCode formatea archivos automáticamente al escribir/editar:

| Formatter | Extensiones |
|---|---|
| `ruff` | `.py`, `.pyi` |
| `prettier` | `.js`, `.jsx`, `.ts`, `.tsx`, `.json`, `.md`, `.html`, `.css`, `.yaml` |

### MCP Servers

| Servidor | Tipo | Descripción |
|---|---|---|
| `github` | local | PRs, issues, búsqueda de repos, gestión de releases |
| `context7` | remote | Búsqueda en documentación de librerías |
| `gh_grep` | remote | Búsqueda de ejemplos de código en GitHub |

### Permisos (modo auto)

- **Permitido automáticamente**: leer/escribir archivos, comandos bash, web fetch/search, subagentes
- **Pide confirmación**: `git push`, `git commit`, `rm -rf`, `sudo`, `chmod 777`, `npm publish`, `docker rm`, `gh pr merge`, acceso a `~/.ssh/` y `~/.gnupg/`

### Agentes personalizados

- **code-reviewer**: Analiza código sin modificarlo — busca bugs, problemas de seguridad, performance, mantenibilidad
- **docs-writer**: Crea y mantiene documentación — READMEs, API docs, comentarios de código

Para invocarlos: `@code-reviewer revisa este archivo` o `@docs-writer genera README`.

## Requisitos del sistema

- Linux (Ubuntu/Debian, Fedora, Arch) o macOS
- `curl`, `git`, `python3`
- Terminal moderno con truecolor (WezTerm, Alacritty, Kitty, Ghostty)
