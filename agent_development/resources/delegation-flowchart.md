# Flujo de Delegación de Agentes

Diagrama de flujo para entender cómo Claude delega a agentes personalizados.

---

## Mecanismos de Delegación

### 1. Explícito (Siempre Funciona)

```
Usuario/Agente → Task tool → subagent_type: "agent-name"
                                    ↓
                            Agente ejecuta
```

### 2. Automático (Requiere Description Fuerte)

```
Usuario: "Analiza estas capturas de pantalla"
           ↓
Claude analiza tarea
           ↓
Busca agentes con keywords: screenshot, visual, QA
           ↓
Encuentra: visual-qa-agent
           ↓
¿Description tiene "MUST BE USED"? → Sí
           ↓
Delega automáticamente
```

---

## Checklist de Delegación

Para que delegación automática funcione:

- [ ] Description contiene "MUST BE USED when [triggers]"
- [ ] Description contiene "Use PROACTIVELY for [categories]"
- [ ] Keywords cubren términos trigger
- [ ] Sesión reiniciada después de crear/modificar agente

---

## Ejemplo Comparativo

### ❌ No Delega Automáticamente

```yaml
name: screenshot-analyzer
description: "Analyzes screenshots for visual issues"
```

Usuario: "Revisa estas capturas"
→ Claude NO delega automáticamente

### ✅ Delega Automáticamente

```yaml
name: screenshot-analyzer
description: |
  Visual QA specialist. MUST BE USED when analyzing screenshots.
  Use PROACTIVELY for visual quality assurance.
  Keywords: screenshot, visual, QA, image
```

Usuario: "Revisa estas capturas"
→ Claude delega a screenshot-analyzer

---

## Debugging Delegación

Si no delega:

1. Verificar description tiene pattern fuerte
2. Confirmar keywords relevantes
3. **Reiniciar sesión** (crítico)
4. Invocar explícitamente si es necesario

---

Ver **SKILL.md** para más detalles sobre delegación.
