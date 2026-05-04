# Mejores Prácticas para Desarrollo de Agentes

Guía consolidada de mejores prácticas basadas en experiencia real de desarrollo de agentes.

---

## 🎯 Principios Fundamentales

### 1. Calidad Primero
NO degradar modelo para solucionar problemas de configuración.

### 2. Confiar en el Modelo
Dar herramientas completas, dejar que el modelo elija.

### 3. Declarativo sobre Imperativo
Describir QUÉ lograr, no CÓMO usar herramientas.

### 4. Autodocumentación
Cada aprendizaje → instrucción permanente en Common Issues.

---

## 📝 Diseño de Prompts

### Estructura Completa

```markdown
## Your Role
## Blocking Check  
## Input
## Process
## Output
## Quality Checklist
## Common Issues
```

### Descripciones que Activan Delegación

```yaml
description: |
  [Role] specialist. MUST BE USED when [triggers].
  Use PROACTIVELY for [categories].
  Keywords: [words]
```

---

## 🛠️ Configuración de Herramientas

### Patrón de Allowlist

```json
{
  "permissions": {
    "allow": ["Write", "Edit", "Bash(cat *)", "Bash(grep *)"]
  }
}
```

---

## 🔄 Subagente vs API Remota

Siempre preferir Task subagents sobre API calls directas.

---

## 📊 Selección de Modelo

- **Opus**: Trabajo creativo
- **Sonnet**: Default balanceado  
- **Haiku**: Solo scripts simples

---

## 💾 Gestión de Memoria

```bash
export NODE_OPTIONS="--max-old-space-size=16384"
```

Límites paralelos: 2-3 agentes Sonnet, 1-2 Opus

---

Ver **SKILL.md** para documentación completa.
