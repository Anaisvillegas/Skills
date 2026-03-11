# AIBO Skills Plugin

Plugin de Claude que empaqueta las skills del ecosistema AIBO para Claude Desktop y Claude Code.

## Instalacion

### Opcion 1: Desde el marketplace

```bash
/plugin marketplace add Anaisvillegas/Skills
/plugin install aibo-skills
```

### Opcion 2: Desde URL directa

```bash
claude /plugin add https://github.com/Anaisvillegas/Skills
```

### Opcion 3: Local

```bash
claude --plugin-dir ./Skills
```

## Skills incluidas

### Metodologias AIBO (requieren MCP metodologias)

| Skill | Comando | Descripcion |
|-------|---------|-------------|
| Crear Objetivo | `/crear-objetivo` | Disenar y persistir objetivos AIBO individuales en Neo4j |
| Crear Metodologia | `/crear-metodologia` | Componer objetivos existentes en una metodologia |
| Editar Metodologia | `/editar-metodologia` | Modificar metodologias: agregar/quitar objetivos y relaciones |

### Desarrollo y Testing

| Skill | Comando | Descripcion |
|-------|---------|-------------|
| TDD Autonomo | `/tdd-autonomo` | Desarrollo guiado por tests de forma autonoma |
| Debug Autonomo | `/debug-autonomo` | Diagnostico y correccion de errores |
| Gherkin Spec | `/gherkin-spec` | Generar especificaciones en formato Gherkin |

### DevOps y Seguridad

| Skill | Comando | Descripcion |
|-------|---------|-------------|
| Docker CI Patterns | `/docker-ci-patterns` | Patrones de CI/CD con Docker |
| DevOps Engineer | `/devops-engineer` | Practicas de ingenieria DevOps |
| OWASP Security | `/owasp-security` | Analisis de seguridad basado en OWASP |

### Arquitectura y Diseno

| Skill | Comando | Descripcion |
|-------|---------|-------------|
| Vercel React Best Practices | `/vercel-react-best-practices` | Mejores practicas React + Vercel |
| Mermaid Architect | `/mermaid-architect` | Diagramas de arquitectura con Mermaid |
| Design MD | `/design-md` | Documentos de diseno en Markdown |
| Audit Context Building | `/audit-context-building` | Construccion de contexto para auditorias |

## Requisitos

- Claude Desktop o Claude Code
- Para skills de metodologias: MCP `mcp-metodologias` configurado con una instancia Neo4j

## Autor

Tecnoandina SPA
