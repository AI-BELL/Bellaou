# Guía de Troubleshooting para Agentes

Soluciones a problemas comunes en desarrollo de agentes.

---

## 🚫 Problema: Delegación No Funciona

### Síntomas
- Agente existe pero no se invoca automáticamente
- Requiere invocación explícita con subagent_type

### Diagnóstico
1. ¿Description tiene "MUST BE USED" y "PROACTIVELY"?
2. ¿Keywords incluyen términos trigger?
3. ¿Reiniciaste sesión después de cambios?

### Solución
```yaml
description: |
  [Role] specialist. MUST BE USED when [triggers].
  Use PROACTIVELY for [categories].
  Keywords: [trigger, words]
```

Reiniciar sesión es obligatorio.

---

## 🔔 Problema: Spam de Aprobación Bash

### Síntomas
Docenas de prompts "¿Ejecutar bash ...?" por cada agente

### Causa
Agente usa Bash pero nada está en allowlist

### Solución
```json
{
  "permissions": {
    "allow": [
      "Write", "Edit",
      "Bash(cat *)", "Bash(grep *)", "Bash(ls *)"
    ]
  }
}
```

O eliminar Bash de tools si no es necesario.

---

## 📄 Problema: Output Genérico con Placeholders

### Síntomas
- "Use CLIENT_NAME here"
- "Add statistics from discovery"
- Output ~100 líneas en vez de 600+

### Causa
API remota con contexto limitado

### Solución
Usar Task subagent en vez de fetch API:
```javascript
// ❌ fetch('https://api.anthropic.com/...')
// ✅ Task tool con subagent_type
```

---

## 💥 Problema: Crashes por Memoria

### Síntomas
"JavaScript heap out of memory"

### Solución Permanente
```bash
echo 'export NODE_OPTIONS="--max-old-space-size=16384"' >> ~/.bashrc
source ~/.bashrc
```

### Solución Temporal
```bash
NODE_OPTIONS="--max-old-space-size=16384" claude
```

---

## 🔗 Problema: Agente "Huérfano" en Pipeline

### Síntomas
Agente nunca se ejecuta en flujo automático

### Causa
Predecesor no apunta a él en campo "Next"

### Diagnóstico
```bash
grep -n "Next:" .claude/agents/*.md
```

### Solución
Actualizar campo "Next:" en agente predecesor

---

## 🎨 Problema: Grid Layout Incorrecto

### Síntomas
4 items muestran 3+1 en vez de 2x2

### Solución
```css
.grid:has(:nth-child(4):last-child) {
  grid-template-columns: repeat(2, 1fr);
}
```

Codificar en Common Issues del agente.

---

Para más información, ver **best-practices.md** y **SKILL.md**.
