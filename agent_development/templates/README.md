# Agent Development Skill - Plantillas de Prompts

Esta carpeta contiene plantillas reutilizables para diferentes tipos de agentes.

## Estructura de un Prompt Efectivo

Un prompt de agente bien estructurado incluye:

### 1. Your Role
Define claramente qué hace el agente, qué problemas resuelve.

### 2. Blocking Check
Lista de prerequisitos que DEBEN existir antes de comenzar.

### 3. Input
Archivos y fuentes de datos que el agente debe leer.

### 4. Process
Pasos declarativos (qué lograr, no cómo usar herramientas).

### 5. Output
Formato exacto y rutas de archivos de salida.

### 6. Quality Checklist
Verificaciones antes de completar la tarea.

### 7. Common Issues
Patrones descubiertos durante desarrollo (autodocumentación).

---

## Tipos de Prompts Incluidos

### agent-template.md
Plantilla base para cualquier tipo de agente. Copiar y personalizar.

### batch-processor-prompt.md
Para agentes que procesan múltiples items en paralelo.

### pipeline-agent-prompt.md
Para agentes que son parte de un flujo de trabajo secuencial.

---

## Uso

1. **Copiar plantilla apropiada**
2. **Personalizar frontmatter** (name, description, tools, model)
3. **Completar secciones** con detalles específicos del dominio
4. **Codificar aprendizajes** en "Common Issues" mientras desarrollas
5. **Probar** con reinicio de sesión para validar autodocumentación

---

## Mejores Prácticas

### Descripciones que activan delegación automática
```yaml
description: |
  [Role] specialist. MUST BE USED when [triggers].
  Use PROACTIVELY for [categories].
  Keywords: [words]
```

### Proceso declarativo
```markdown
## Process
1. **Validate input**: Check all source files exist
2. **Extract data**: Read configuration and requirements
3. **Generate output**: Create structured report with findings
```

NO:
```markdown
## Process
1. Run `grep -r "TODO" src/`
2. Use the Write tool to create output.md
3. Execute bash command to verify
```

### Quality Checklist específica
```markdown
## Quality Checklist
- [ ] No PLACEHOLDER or TODO markers in output
- [ ] All data cross-referenced to source files
- [ ] Image references use actual filenames
```

NO:
```markdown
## Quality Checklist
- [ ] Good quality
- [ ] Looks correct
```
