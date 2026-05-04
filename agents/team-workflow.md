# Workflow del Equipo AI Bell Project

Documentación del flujo de trabajo colaborativo entre los 5 agentes especializados.

---

## Equipo de Agentes

| Agente | Especialidad | Modelo | Siguiente en Pipeline |
|--------|-------------|--------|---------------------|
| **web-designer** | UI/UX, Diseño visual | Opus | web-developer |
| **web-developer** | Desarrollo, Refactoring | Sonnet | content-strategist |
| **content-strategist** | Copywriting, SEO | Opus | qa-specialist |
| **qa-specialist** | Auditoría, Testing | Sonnet | deployment-agent |
| **deployment-agent** | Producción, Hosting | Sonnet | [fin] |

---

## Flujo de Trabajo Principal

```mermaid
graph LR
    A[Usuario: Solicitud de mejora] --> B[Web Designer]
    B --> |Propuesta de diseño| C[Web Developer]
    C --> |Código implementado| D[Content Strategist]
    D --> |Contenido optimizado| E[QA Specialist]
    E --> |Tests passed| F[Deployment Agent]
    F --> |Deployed| G[Producción]
    
    E -.Issues found.-> C
    D -.Necesita ajustes UI.-> B
```

---

## Pipeline Secuencial

### 1. Web Designer (Diseño)

**Input**: Solicitud de mejora o proyecto nuevo
**Output**: `design-proposal.md` con:
- Análisis del diseño actual
- Propuesta de paleta de colores
- Componentes mejorados
- Código CSS

**Invocación**:
```
Analiza el diseño de ai_bell_project.html y propón mejoras visuales
```

**Siguiente**: Web Developer recibe propuesta

---

### 2. Web Developer (Implementación)

**Input**: `design-proposal.md` + código actual
**Output**: Código refactorizado + `implementation-report.md`
- Archivos separados (HTML/CSS/JS)
- Funcionalidades implementadas
- Optimizaciones de código

**Invocación**:
```
Implementa las mejoras de diseño propuestas en design-proposal.md
```

**Siguiente**: Content Strategist revisa contenido

---

### 3. Content Strategist (Contenido)

**Input**: Código implementado
**Output**: `content-strategy.md` + HTML actualizado
- Headlines mejorados
- Propuestas de valor optimizadas
- SEO keywords integradas
- CTAs efectivos

**Invocación**:
```
Optimiza el contenido de ai_bell_project.html para conversión y SEO
```

**Siguiente**: QA Specialist audita todo

---

### 4. QA Specialist (Calidad)

**Input**: Código completo con diseño, desarrollo y contenido
**Output**: `qa-report.md` con:
- Issues por severidad (Crítico/Mayor/Menor)
- Validación de estándares
- Accesibilidad WCAG
- Performance metrics

**Invocación**:
```
Audita ai_bell_project.html y reporta todos los issues encontrados
```

**Siguiente**: 
- Si hay issues críticos → Web Developer para fixes
- Si todo OK → Deployment Agent

---

### 5. Deployment Agent (Producción)

**Input**: Código validado por QA
**Output**: `deployment-report.md` + sitio en producción
- Assets optimizados
- Configuración de hosting
- URL de producción
- Monitoreo configurado

**Invocación**:
```
Prepara ai_bell_project.html para producción y despliega en [plataforma]
```

**Resultado**: Sitio web en vivo

---

## Workflows Alternativos

### Workflow Rápido (Solo Mejoras Menores)

```
Web Developer → QA Specialist → Deployment
```

Usar cuando:
- Solo fixes de bugs
- Cambios pequeños de código
- No hay cambios de diseño o contenido

### Workflow Paralelo (Features Independientes)

```
Web Designer     →  Web Developer (UI)
                      ↓
Content Strategist → Web Developer (Content)
                      ↓
                  QA Specialist → Deployment
```

Usar cuando:
- Mejoras de diseño y contenido son independientes
- Equipos trabajando en paralelo
- Deadline ajustado

### Workflow Iterativo (Proyecto Nuevo)

```
Iteración 1: Designer → Developer → QA
Iteración 2: Content → Developer → QA
Iteración 3: Designer (refinamiento) → Developer → QA → Deploy
```

Usar cuando:
- Proyecto complejo
- Múltiples rondas de feedback
- Desarrollo incremental

---

## Retroalimentación y Loops

### Loop de Diseño

```
Web Designer → Web Developer → QA encuentra issue UI → Web Designer
```

**Trigger**: QA reporta problema visual o UX

### Loop de Desarrollo

```
Web Developer → QA encuentra bugs → Web Developer
```

**Trigger**: QA reporta issues críticos o mayores

### Loop de Contenido

```
Content → QA encuentra SEO/copy issues → Content
```

**Trigger**: QA reporta problemas de SEO o mensajes

---

## Comunicación entre Agentes

### Handoff Checklist

Al pasar trabajo al siguiente agente:

- [ ] Output está documentado en archivo markdown
- [ ] Cambios están en código fuente (no solo en docs)
- [ ] Archivos modificados están listados
- [ ] Issues conocidos están documentados
- [ ] Siguiente paso está claro

### Formato de Handoff

En cada reporte, incluir sección "Next Steps" o "Siguiente":

```markdown
## Next Steps

**Para**: [Nombre del siguiente agente]
**Acción requerida**: [Descripción de qué debe hacer]
**Archivos relevantes**: [Lista de archivos a revisar]
**Contexto adicional**: [Info importante]
```

---

## Invocación de Agentes

### Explícita (Recomendado)

Usar nombres directos para invocar:

```
@web-designer analiza el diseño de ai_bell_project.html
```

### Automática (Delegación)

Los agentes se invocan automáticamente si la descripción es fuerte:

- **"Necesito mejorar el diseño"** → web-designer
- **"Implementa esta funcionalidad"** → web-developer
- **"Optimiza el SEO"** → content-strategist
- **"Audita el código"** → qa-specialist
- **"Despliega a producción"** → deployment-agent

---

## Ejemplo de Workflow Completo

### Caso: Mejorar Hero Section

**1. Usuario solicita**:
```
Quiero mejorar el hero section de AI Bell Project para que sea más impactante
```

**2. Web Designer**:
- Analiza hero actual
- Propone gradientes premium, glassmorphism
- Genera CSS mejorado
- Output: `design-proposal.md`

**3. Web Developer**:
- Lee `design-proposal.md`
- Implementa CSS en archivo separado
- Refactoriza HTML del hero
- Output: `implementation-report.md`

**4. Content Strategist**:
- Lee código nuevo
- Reescribe headline para mayor impacto
- Optimiza CTA
- Output: `content-strategy.md` + HTML actualizado

**5. QA Specialist**:
- Audita cambios
- Verifica responsive design
- Valida contraste de colores
- Output: `qa-report.md` (0 issues críticos)

**6. Deployment Agent**:
- Optimiza assets
- Despliega a GitHub Pages
- Output: `deployment-report.md` + URL

**Resultado**: Hero section mejorado en producción en ~1 hora de trabajo colaborativo

---

## Best Practices del Equipo

### 1. Siempre Documentar

Cada agente genera reporte markdown documentando su trabajo

### 2. No Saltar Pasos

Seguir pipeline secuencial para garantizar calidad

### 3. QA es Obligatorio

Nunca deployment sin QA approval

### 4. Comunicación Clara

Usar formato de handoff estándar

### 5. Iteración Aceptable

Está bien volver atrás si QA encuentra issues

---

## Configuración

### Settings Compartidos

Todos los agentes usan `team-settings.json`:
- Permisos de Bash allowlisted
- Tools estándar configuradas
- Variables de entorno compartidas

### Actualización de Agentes

Después de actualizar cualquier agente:
1. Reiniciar sesión de Claude Code
2. Verificar que aparece en lista de agentes
3. Probar invocación con tarea simple

---

## Métricas de Éxito

### Velocidad
- Workflow completo: <2 horas para cambios medianos
- Iteración de fix: <30 minutos

### Calidad
- 0 issues críticos en producción
- Lighthouse score >90
- WCAG AA compliance

### Colaboración
- Cada agente genera output estructurado
- Handoffs documentados
- No ambigüedad en siguiente paso

---

## Troubleshooting

### Agente no se invoca automáticamente
**Solución**: Usar invocación explícita con @nombre

### Output de agente incompleto
**Solución**: Especificar formato esperado en prompt

### Loop infinito entre agentes
**Solución**: Usuario interviene y toma decisión

### Deployment falla
**Solución**: QA hacer re-audit, Developer hace fixes

---

## Mantenimiento del Equipo

### Agregar Nuevo Agente

1. Crear archivo `new-agent.md` siguiendo template
2. Actualizar `team-settings.json` con nombre
3. Actualizar este `team-workflow.md` con posición en pipeline
4. Reiniciar sesión

### Modificar Pipeline

1. Editar sección "Next" en agentes afectados
2. Actualizar diagrama de flujo en este documento
3. Documentar cambio en sección de release notes

---

Para más detalles sobre cada agente, ver archivos individuales en la carpeta `agents/`.
