# Agent Development Skill - README

Skill completo para desarrollo de agentes personalizados en Claude Code y OpenAI Code.

## 📁 Estructura del Skill

```
agent_development/
├── SKILL.md                          # Documentación principal del skill
├── README.md                         # Este archivo
├── examples/                         # Ejemplos de agentes completos
│   ├── code-auditor.md              # Agente de auditoría de código
│   ├── content-generator.md         # Agente creativo con Opus
│   └── playwright-runner.md         # Agente de automatización browser
├── templates/                        # Plantillas reutilizables
│   ├── agent-template.md            # Plantilla base
│   ├── batch-processor-prompt.md    # Para procesamiento paralelo
│   ├── settings.json                # Configuración de permisos
│   └── README.md                    # Guía de plantillas
└── resources/                        # Recursos adicionales
    ├── delegation-flowchart.md      # Diagrama de flujo de delegación
    ├── troubleshooting.md           # Guía de solución de problemas
    └── best-practices.md            # Mejores prácticas consolidadas
```

## 🚀 Inicio Rápido

### 1. Crear un Agente Nuevo

```bash
# Copiar plantilla base
cp templates/agent-template.md .claude/agents/my-agent.md

# Editar y personalizar
# - Cambiar name, description (con MUST BE USED, Use PROACTIVELY)
# - Configurar tools apropiadas
# - Completar secciones Your Role, Process, Output
```

### 2. Configurar Permisos

```bash
# Copiar configuración de permisos
cp templates/settings.json .claude/settings.json

# Ajustar según necesidades del proyecto
```

### 3. Reiniciar Sesión

Los agentes se cargan al inicio. Después de crear/modificar agentes:
- Reiniciar Claude Code
- Verificar que el agente aparece en tipos disponibles

## 🎯 Casos de Uso

### Auditoría de Código
```bash
# Ver example: examples/code-auditor.md
# Para: validar calidad, standards, best practices
# Modelo: sonnet
```

### Generación de Contenido
```bash
# Ver example: examples/content-generator.md
# Para: marketing, docs, copy creativo
# Modelo: opus (calidad máxima)
```

### Automatización Browser
```bash
# Ver example: examples/playwright-runner.md
# Para: testing E2E, visual regression, scraping
# Modelo: sonnet
```

### Procesamiento por Lotes
```bash
# Ver template: templates/batch-processor-prompt.md
# Para: auditar N items, validar múltiples archivos
# Patrón: 2-3 agentes paralelos, batches de ~5 items
```

## 📚 Conceptos Clave

### 1. Descripción Fuerte = Delegación Automática

```yaml
# ❌ Débil
description: "Analyzes screenshots"

# ✅ Fuerte
description: |
  Visual QA specialist. MUST BE USED when analyzing screenshots.
  Use PROACTIVELY for visual quality assurance.
  Keywords: screenshot, visual, QA, image analysis
```

### 2. Declarativo > Imperativo

```markdown
# ❌ Imperativo
Process:
1. Run `grep -r "TODO" src/`
2. Use Write tool to create report.md

# ✅ Declarativo
Process:
1. Search all source files for TODO markers
2. Create structured report of findings
```

### 3. Subagente > API Remota

```javascript
// ❌ API remota (contexto limitado)
const response = await fetch('https://api.anthropic.com/...')

// ✅ Subagente (acceso completo a herramientas)
// Invoke Task with subagent_type: "general-purpose"
```

### 4. Autodocumentación

Cada aprendizaje durante desarrollo → codificar en "Common Issues":

```markdown
## Common Issues

### Issue: Grid shows 3+1 layout with 4 items
**Why**: Default grid-template-columns doesn't handle n=4
**Solution**: Use :has(:nth-child(4):last-child) for 2x2 grid
```

## 🛠️ Herramientas

### Dar Todas las Herramientas

No microgestionar. Usar conjunto estándar:

```yaml
tools: Read, Write, Edit, Glob, Grep, Bash
```

### Excepción: Agentes de Solo Lectura

```yaml
# Para auditoría pura sin modificaciones
tools: Read, Glob, Grep
```

### Solución de Spam de Bash

NO restringir Bash. Usar allowlist en settings.json:

```json
{
  "permissions": {
    "allow": ["Write", "Edit", "Bash(cat *)", "Bash(grep *)", ...]
  }
}
```

## 💾 Límites de Memoria

### Fix Obligatorio

Agregar a `~/.bashrc`:

```bash
export NODE_OPTIONS="--max-old-space-size=16384"
source ~/.bashrc
```

### Límites Paralelos

- Máximo 2-3 agentes en paralelo
- Opus: 1-2 (más memoria)
- Procesar en lotes, pausar entre batches

## 🔄 Workflow de Procesamiento por Lotes

```
1. ME: Split 70 items → batches of 5
2. ME: Launch 3 agents in parallel (items 1-5, 6-10, 11-15)
3. AGENTS: read → verify → fix → report
4. AGENTS: Return structured reports
5. ME: Review diffs, commit batch 1
6. ME: Launch next batch (items 16-20, 21-25, 26-30)
7. Repeat until complete
```

**Clave**: Agentes NO hacen commit. Humano revisa y agrupa commits.

## 📊 Selección de Modelo

| Modelo | Cuándo Usar |
|--------|-------------|
| **Opus** | Trabajo creativo (páginas, diseño, contenido) - calidad crítica |
| **Sonnet** | Mayoría de tareas: código, investigación, auditorías |
| **Haiku** | Solo para scripts simples donde velocidad > calidad |

**NO degradar a Haiku para "ahorrar"**. Primero arreglar límites de memoria.

## 🐛 Troubleshooting

### Agente no se delega automáticamente
→ Descripción débil, falta "MUST BE USED" y "Use PROACTIVELY"
→ Reiniciar sesión después de cambios

### Spam de aprobaciones de Bash
→ Agregar permisos a allowlist en settings.json
→ O eliminar Bash de tools si no es necesario

### Crashes por memoria
→ Exportar NODE_OPTIONS=16384 en bashrc
→ Reducir agentes paralelos a 2-3

### Output genérico con placeholders
→ Agente no leyó suficiente contexto
→ Usar Task subagent en vez de API remota

### Agente "huérfano" en pipeline
→ Actualizar campo "Next:" del agente predecesor
→ Verificar con grep "Next:" .claude/agents/*.md

## 📖 Recursos Adicionales

- **SKILL.md**: Documentación completa con todos los patrones
- **resources/best-practices.md**: Mejores prácticas consolidadas
- **resources/troubleshooting.md**: Guía detallada de debugging
- **resources/delegation-flowchart.md**: Diagrama de flujo de delegación

## ✅ Checklist para Agente Nuevo

- [ ] Frontmatter con description fuerte (MUST BE USED, PROACTIVELY)
- [ ] Keywords relevantes al trigger de delegación
- [ ] Tools apropiadas (default: todas, excepción: solo lectura)
- [ ] Modelo según complejidad (opus/sonnet/haiku)
- [ ] Blocking Check con prerequisites claros
- [ ] Input específico (rutas de archivos)
- [ ] Process declarativo (qué, no cómo)
- [ ] Output con formato y rutas exactas
- [ ] Quality Checklist con criterios verificables
- [ ] Common Issues (vacío al inicio, se llena durante desarrollo)
- [ ] Reiniciar sesión para cargar agente

## 🎓 Filosofía del Skill

1. **Confiar en el modelo**: No microgestionar uso de herramientas
2. **Simplicidad**: Configuración mínima, máxima flexibilidad
3. **Autodocumentación**: Aprendizajes → instrucciones permanentes
4. **Declarativo**: Describir qué lograr, no cómo
5. **Calidad primero**: No degradar modelo para problemas de configuración

---

Para más información, consulta **SKILL.md** para documentación completa.
