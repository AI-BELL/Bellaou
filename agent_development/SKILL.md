---
name: Desarrollo de Agentes IA
description: |
  Experto en desarrollo de agentes para Claude Code y OpenAI Code. DEBE USARSE cuando se necesite crear, 
  optimizar o depurar agentes personalizados, sistemas de delegación, o arquitecturas multi-agente.
  Use PROACTIVAMENTE para diseño de agentes, configuración de herramientas, y patrones de prompts.
  Keywords: agente, subagente, Claude Code, OpenAI Code, delegación, Task tool, prompts, multi-agente
---

# Desarrollo de Agentes para Claude Code y OpenAI Code

Cree agentes personalizados eficaces con delegación adecuada, acceso a herramientas y diseño de prompts óptimo.

---

## Tabla de Contenidos

1. [Patrón de Descripción del Agente](#patrón-de-descripción-del-agente)
2. [Principio de Acceso a Herramientas](#principio-de-acceso-a-herramientas)
3. [Selección de Modelo](#selección-de-modelo)
4. [Límites de Memoria](#límites-de-memoria)
5. [Subagente vs API Remota](#subagente-vs-api-remota)
6. [Declarativo sobre Imperativo](#declarativo-sobre-imperativo)
7. [Principio de Autodocumentación](#principio-de-autodocumentación)
8. [Estructura de Prompts](#estructura-de-prompts)
9. [Agentes de Pipeline](#agentes-de-pipeline)
10. [Casos de Uso Óptimos](#casos-de-uso-óptimos)
11. [Referencia Rápida](#referencia-rápida)

---

## Patrón de Descripción del Agente

El campo de descripción determina si Claude delegará tareas automáticamente.

### Patrón de Activación Fuerte

```yaml
---
name: agent-name
description: |
  [Role] specialist. MUST BE USED when [specific triggers].
  Use PROACTIVELY for [task category].
  Keywords: [trigger words]
tools: Read, Write, Edit, Glob, Grep, Bash
model: sonnet
---
```

### Descripciones Débiles vs Fuertes

| Débil (no se delega automáticamente) | Fuerte (se delega automáticamente) |
|---------------------------|--------------------------|
| "Analiza capturas de pantalla de problemas" | "Especialista en control de calidad visual. DEBE UTILIZARSE al analizar capturas de pantalla. Úselo PROACTIVAMENTE para control de calidad visual." |
| "Ejecuta scripts de Playwright" | "Especialista en Playwright. DEBE USARSE al ejecutar scripts de Playwright. Úselo PROACTIVAMENTE para la automatización del navegador." |

**Frases clave**:
- "DEBE USARSE cuando..."
- "Utilizar PROACTIVAMENTE para..."
- Incluir palabras clave de activación

### Mecanismos de Delegación

1. **Explícito**: Task tool `subagent_type: "agent-name"` - siempre funciona
2. **Automático**: Claude relaciona la tarea con la descripción del agente - requiere redacción fuerte

> ⚠️ **IMPORTANTE**: Se requiere reinicio de sesión después de crear/modificar agentes.

---

## Principio de Acceso a Herramientas

**Si un agente no necesita Bash, no le des Bash.**

| El agente necesita... | Dar herramientas | No dar |
|-------------------|-------------|-------------|
| Crear solo archivos | Read, Write, Edit, Glob, Grep | Bash |
| Ejecutar scripts/CLI | Read, Write, Edit, Glob, Grep, Bash | — |
| Solo lectura/auditoría | Read, Glob, Grep | Write, Edit, Bash |

**¿Por qué?** Los modelos predeterminados son `cat > file << 'EOF'` heredocs en lugar de la herramienta Write. Cada comando bash requiere aprobación, lo que provoca docenas de indicaciones por ejecución del agente.

### Patrón de Lista de Permitidos

En lugar de restringir Bash, permita enumerar comandos seguros en `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Write", "Edit", "WebFetch(domain:*)",
      "Bash(cd *)", "Bash(cp *)", "Bash(mkdir *)", "Bash(ls *)",
      "Bash(cat *)", "Bash(head *)", "Bash(tail *)", "Bash(grep *)",
      "Bash(diff *)", "Bash(mv *)", "Bash(touch *)", "Bash(file *)"
    ]
  }
}
```

---

## Selección de Modelo

No rebaje la calidad para solucionar problemas; en su lugar, solucione las causas fundamentales.

| Modelo | Uso para |
|-------|---------|
| **Opus** | Trabajo creativo (creación de páginas, diseño, contenido) - la calidad importa |
| **Sonnet** | La mayoría de los agentes: contenido, código, investigación (predeterminado) |
| **Haiku** | Solo ejecutores de scripts donde la calidad no importa |

---

## Límites de Memoria

### Corrección de Causa Raíz (OBLIGATORIA)

Añadir a `~/.bashrc` o `~/.zshrc`:

```bash
export NODE_OPTIONS="--max-old-space-size=16384"
```

Aumenta el heap de Node.js de 4 GB a 16 GB.

### Límites Paralelos (incluso con solución)

| Tipo de agente | Paralelo máximo | Notas |
|------------|--------------|--------|
| Cualquier agente | 2-3 | El contexto se acumula; agrupar y luego pausar |
| Creatividad intensa (Opus) | 1-2 | Utiliza más memoria |

### Recuperación

1. `source ~/.bashrc` o reiniciar terminal
2. `NODE_OPTIONS="--max-old-space-size=16384" claude`
3. Comprueba qué archivos existen, continúa desde allí

---

## Subagente vs API Remota

**Siempre prefiero los subagentes de Task a las llamadas API remotas.**

| Aspecto | Llamada API remota | Subagente de Task |
|--------|-----------------|-----------------|
| Acceso a herramientas | Ninguno | Completo (Read, Grep, Write, Bash) |
| Lectura de archivos | Debe pasar todo el contenido en el mensaje | Puede leer archivos de forma iterativa |
| Referencias cruzadas | Ventana de contexto única | Puede razonar entre documentos |
| Calidad de la decisión | Sugerencias genéricas | Decisiones específicas con fundamento |
| Calidad de salida | ~100 líneas típicas | 600+ líneas con detalles |

### Patrón

```javascript
// ❌ WRONG - Remote API call
const response = await fetch('https://api.anthropic.com/v1/messages', {...})

// ✅ CORRECT - Use Task tool
// Invoke Task with subagent_type: "general-purpose"
```

---

## Declarativo sobre Imperativo

Describe **qué** lograr, no **cómo** utilizar las herramientas.

### ❌ Incorrecto (Imperativo)

```markdown
### Check for placeholders
bash
grep -r "PLACEHOLDER:" build/*.html
```

### ✅ Correcto (Declarativo)

```markdown
### Check for placeholders
Search all HTML files in build/ for:
- PLACEHOLDER: comments
- TODO or TBD markers
- Template brackets like [Client Name]

Any match = incomplete content.
```

### Qué Incluir

| Incluir | Saltar |
|---------|------|
| Objetivo de la tarea y contexto | Comandos explícitos de bash/herramienta |
| Rutas de archivos de entrada | "Utilice la herramienta X para..." |
| Rutas y formato de archivos de salida | Invocaciones de herramientas paso a paso |
| Criterios de éxito/fracaso | Sintaxis de la canalización de Shell |
| Comprobaciones de bloqueo (requisitos previos) | Flujos de trabajo microgestionados |
| Listas de verificación de calidad | |

---

## Principio de Autodocumentación

> "Los agentes que no tendrán su contexto deben poder reproducir el comportamiento de forma independiente"

Cada mejora debe codificarse en el mensaje del agente, no dejarse como conocimiento implícito.

### Qué Codificar

| Descubrimiento | Dónde capturar |
|-----------|------------------|
| Patrón de corrección de errores | Sección "Correcciones" o "Problemas comunes" del agente |
| Requisito de calidad | Sección "Lista de verificación de calidad" del agente |
| Convención de ruta de archivo | Sección "Salida" del agente |
| Patrón de uso de herramientas | Sección "Proceso" del agente |
| Requisito previo de bloqueo | Sección "Verificación de bloqueo" del agente |

### Prueba: ¿Un agente nuevo tendría éxito?

Antes de completar cualquier mejora del agente:
1. Lea el mensaje del agente como si no tuviera contexto
2. Pregunte: ¿Podría una nueva sesión seguir esto y producir la misma calidad?
3. En caso negativo: agregue instrucciones, patrones o referencias faltantes

### Antipatrones

| Antipatrón | Por qué falla |
|--------------|--------------|
| "Como comentamos antes..." | No existe ningún contexto previo |
| Confiar en los archivos leídos durante el desarrollo | Es posible que el agente no lea los mismos archivos |
| Suponiendo conocimiento de los errores | El agente no verá su depuración |
| "Al igual que la página de inicio" | El agente no ha creado la página de inicio |

---

## Estructura de Prompts

Las prompts efectivas del agente incluyen:

```markdown
## Your Role
[What the agent does]

## Blocking Check
[Prerequisites that must exist]

## Input
[What files to read]

## Process
[Step-by-step with encoded learnings]

## Output
[Exact file paths and formats]

## Quality Checklist
[Verification steps including learned gotchas]

## Common Issues
[Patterns discovered during development]
```

---

## Agentes de Pipeline

Al insertar un nuevo agente en un pipeline numerado (ej: HTML-01 → HTML-05 → HTML-11):

| Debe actualizarse | Qué |
|-------------|------|
| Nuevo agente | Diagrama "Posición del flujo de trabajo" + campo "Siguiente" |
| **Agente predecesor** | Su campo "Siguiente" apunta al nuevo agente |

**Error común**: el nuevo agente queda "huérfano" porque su predecesor todavía apunta al siguiente agente antiguo.

**Verificación**:
```bash
grep -n "Next:.*→\|Then.*runs next" .claude/agents/*.md
```

---

## Casos de Uso Óptimos

**Mejor caso de uso**: Tareas que son **repetitivas pero requieren juicio**.

**Ejemplo**: Auditar 70 habilidades manualmente = tedioso. Pero cada auditoría necesita inteligencia (verificar documentos, comparar versiones, decidir qué arreglar). Perfecto para agentes paralelos con instrucciones claras.

### ✅ Bueno para:
- Tareas repetitivas con juicio
- Items independientes que pueden procesarse en paralelo
- Verificación contra fuentes autorizadas
- Auditorías y validaciones

### ❌ No es bueno para:
- Tareas sencillas (simplemente hazlas)
- Tareas altamente creativas (necesitan dirección humana)
- Tareas que requieren coordinación entre archivos

---

## Plantilla de Mensaje Eficaz

```markdown
For each [item]:
1. Read [source file]
2. Verify with [external check - npm view, API call, etc.]
3. Check [authoritative source]
4. Score/evaluate
5. FIX issues found ← Critical instruction
```

**Elementos clave**:
- **"SOLUCIONAR problemas encontrados"** - Sin esto, los agentes solo informan
- **Rutas de archivo exactas** - Previene la ambigüedad
- **Plantilla de formato de salida** - Garantiza informes consistentes
- **Tamaño de lote ~5 elementos** - Suficiente trabajo para ser eficiente

---

## Patrón de Flujo de Trabajo

```
1. ME: Launch 2-3 parallel agents with identical prompt, different item lists
2. AGENTS: Work in parallel (read → verify → check → edit → report)
3. AGENTS: Return structured reports (score, status, fixes applied, files modified)
4. ME: Review changes (git status, spot-check diffs)
5. ME: Commit in batches with meaningful changelog
6. ME: Push and update progress tracking
```

**Por qué los agentes no se comprometen**: permite la revisión humana, el procesamiento por lotes y un historial de commits limpio.

---

## Señales de Buen Ajuste

**✅ Buen ajuste**:
- Se repiten los mismos pasos para muchos elementos
- Cada elemento requiere juicio (no sólo transformación)
- Los elementos son independientes (sin dependencias entre elementos)
- Criterios de éxito claros (puntuación, aprobado/reprobado, etc.)
- Existe una fuente autorizada para verificar

**❌ Mal ajuste**:
- Los elementos dependen de los resultados de los demás
- Requiere decisiones creativas/subjetivas
- Tarea única y compleja (utilice un agente normal en su lugar)
- Necesita intervención humana a mitad del proceso

---

## Referencia Rápida

### Plantilla de Frontmatter del Agente

```yaml
---
name: my-agent
description: |
  [Role] specialist. MUST BE USED when [triggers].
  Use PROACTIVELY for [task category].
  Keywords: [trigger words]
tools: Read, Write, Edit, Glob, Grep, Bash
model: sonnet
---
```

### Corregir el Spam de Aprobación de Bash

1. Elimine Bash de las herramientas si no es necesario
2. Coloque las instrucciones críticas PRIMERO (justo después del frontmatter)
3. Utilice listas de permitidos en `.claude/settings.json`

### Recuperación de Fallos de Memoria

```bash
export NODE_OPTIONS="--max-old-space-size=16384"
source ~/.bashrc && claude
```

---

## Principios de Diseño

### 1. Declarativo sobre Imperativo
Describe **qué** lograr, no **cómo** utilizar las herramientas.

### 2. Entregue Todas las Herramientas
No microgestione listas de herramientas por agente. Use un conjunto estándar completo.

### 3. Utilice Listas de Permitidos
En lugar de restringir Bash, permita enumerar comandos seguros.

---

## Cuándo Aplicar Este Skill

Use este skill cuando necesite:

- **Crear agentes personalizados** en `.claude/agents/` o para OpenAI Code
- **Optimizar la delegación automática** entre agentes
- **Diseñar sistemas multi-agente** con pipelines complejos
- **Solucionar problemas de memoria** en ejecuciones de agentes
- **Mejorar la calidad de respuestas** de agentes existentes
- **Auditar o validar** arquitecturas de agentes

---

## Ejemplos de Uso

Ver la carpeta `examples/` para implementaciones de referencia de:
- Agente de auditoría de código
- Pipeline de procesamiento de contenido
- Sistema de validación multi-archivo
- Agente creativo con Opus

Ver la carpeta `templates/` para plantillas listas para usar de:
- Agente básico con frontmatter
- Settings.json con permisos completos
- Prompt estructurado para agentes
