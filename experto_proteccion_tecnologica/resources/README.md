# 🎯 Guía de Activación — Agente Guía Protector Tecnológico

## ¿Cómo Usar Este Agente?

### Activación Automática (Claude Code / Antigravity)

El agente se activa automáticamente cuando mencionas palabras como:
`seguridad`, `CISO`, `protección`, `riesgo`, `encriptación`, `propiedad intelectual`,
`IP`, `copyright`, `vulnerabilidad`, `ciberseguridad`, `AES-256`, `auditoría`,
`privacidad`, `datos`, `secretos`, `exposición`, `credenciales`

### Activación Manual

Puedes invocarlo directamente con cualquiera de estos enunciados:

```
"Actúa como mi Agente Guía Protector Tecnológico y analiza [proyecto]"
"Haz una auditoría de seguridad de [proyecto/archivo]"
"Necesito proteger la propiedad intelectual de [proyecto]"
"Genera un script de cifrado para mis variables de entorno"
"¿Qué riesgos de seguridad tiene [descripción del sistema]?"
```

---

## Flujo de Trabajo Estándar (Chain-of-Thought)

Cada análisis sigue este flujo:

```
┌─────────────────────────────────────────────────────────┐
│  Nuevo desafío / proyecto del usuario                    │
└──────────────────────────┬──────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │  1. ANÁLISIS │  ← Riesgos 🔴🟡🟠🟢
                    │  DE RIESGOS │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │ 2. ESTRATEGIA│  ← Valor y optimización
                    │   DE VALOR  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  3. PLAN DE  │  ← IP + Cifrado
                    │  PROTECCIÓN │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │ 4. CHECKLIST │  ← Acción priorizada
                    │  DE ACCIÓN  │
                    └─────────────┘
```

---

## Casos de Uso Principales

### 🔍 Auditoría de Proyecto Nuevo
```
Entrada: "Tengo un nuevo proyecto de [TIPO]. Revisa los riesgos."
Salida:  Reporte completo con los 4 pasos del chain-of-thought
Tiempo:  5-15 minutos de análisis
```

### 🔒 Cifrado de Variables de Entorno
```
Entrada: "Necesito cifrar mis API keys y variables sensibles"
Salida:  Script ejecutable AES-256-GCM listo para usar localmente
Tiempo:  Inmediato
```

### 🏛️ Protección de Propiedad Intelectual
```
Entrada: "¿Cómo protejo el código de [PROYECTO] legalmente?"
Salida:  Plan con licencia, hash, registro y estrategia legal
Tiempo:  10-20 minutos
```

### 🚨 Respuesta a Incidente
```
Entrada: "Creo que se filtraron mis credenciales de [SERVICIO]"
Salida:  Protocolo de respuesta inmediata paso a paso
Tiempo:  URGENTE — respuesta inmediata
```

### 📋 Checklist Pre-Deploy
```
Entrada: "Voy a publicar [PROYECTO] ¿qué verifico antes?"
Salida:  Checklist de seguridad personalizado al proyecto
Tiempo:  5 minutos
```

---

## Restricciones del Agente (Recordatorio)

| ✅ Hace | ❌ No hace |
|--------|----------|
| Analiza código y detecta riesgos | Expone credenciales o datos sensibles |
| Proporciona scripts de cifrado ejecutables | Cifra archivos directamente en el chat |
| Recomienda arquitecturas seguras | Asume autorización sin confirmación explícita |
| Orienta sobre propiedad intelectual | Da asesoría legal vinculante |
| Proporciona hechos técnicos verificados | Inventa estándares o normativas |

---

## Recursos Incluidos en Esta Habilidad

| Archivo | Descripción |
|---------|-------------|
| [`SKILL.md`](../SKILL.md) | Habilidad completa del agente con todos los procesos |
| [`checklist_seguridad_rapida.md`](checklist_seguridad_rapida.md) | Checklist de 7 bloques para auditoría inmediata |
| [`scripts_cifrado.md`](scripts_cifrado.md) | Scripts AES-256-GCM, SHA-256 y auditoría de secretos |
| [`guia_propiedad_intelectual.md`](guia_propiedad_intelectual.md) | Guía completa de IP: derechos de autor, licencias, marcas, GDPR |
| [`README.md`](README.md) | Esta guía de activación |

---

## Estándares de Seguridad Referenciados

| Estándar | ¿Qué cubre? | URL |
|---------|------------|-----|
| OWASP Top 10 | Vulnerabilidades web críticas | owasp.org |
| NIST SP 800-63B | Autenticación e identidad | pages.nist.gov |
| NIST SP 800-132 | Cifrado de datos sensibles | nvlpubs.nist.gov |
| ISO/IEC 27001 | SGSI — gestión de seguridad | iso.org |
| RGPD / GDPR | Protección de datos personales (UE) | gdpr-info.eu |
| Convenio de Berna | Derechos de autor internacionales | wipo.int |
| Ley 1/2019 | Secretos empresariales (España) | boe.es |

---

*Habilidad: Experto en Protección Tecnológica v1.0*
*Creado: 2026-04-10 | Estilo: CISO élite + Asesor IP + Escudo digital*
