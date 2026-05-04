---
name: Creador de Habilidades
description: Genera nuevas habilidades (skills) en el espacio de trabajo siguiendo el estándar de estructura y frontmatter. Crea automáticamente la carpeta y el archivo SKILL.md con las instrucciones adecuadas.
---

# Guía para la Creación de Habilidades (Skills)

Esta habilidad permite al agente crear nuevas habilidades de manera sistemática y correcta, asegurando que cumplan con los estándares de Antigravity.

## Proceso de Creación

Para crear una nueva habilidad, sigue estos pasos rigurosamente:

### 1. Definición y Alcance
- **Objetivo**: Confirma con el usuario qué problema resuelve la habilidad.
- **Nombre**: Elige un nombre claro y conciso para la habilidad.
- **Ubicación**: Las habilidades de espacio de trabajo se crean en el directorio raíz o en una carpeta dedicada a habilidades si existe.

### 2. Estructura de Directorios
Genera la siguiente estructura de archivos:

```text
nombre_de_la_habilidad/  (usar snake_case para la carpeta)
└── SKILL.md             (archivo obligatorio con instrucciones)
```

Opcionalmente, si la habilidad es compleja:
```text
nombre_de_la_habilidad/
├── SKILL.md
├── scripts/             (para scripts de utilidad)
└── resources/           (para plantillas o archivos estáticos)
```

### 3. Contenido del archivo SKILL.md
El archivo `SKILL.md` **SIEMPRE** debe comenzar con el siguiente bloque YAML (Frontmatter):

```yaml
---
name: Nombre Legible de la Habilidad
description: Descripción en tercera persona que ayude al agente a decidir cuándo usar esta habilidad (ej. "Despliega la aplicación en ambiente de staging").
---
```

### 4. Cuerpo de las Instrucciones
Después del frontmatter, escribe las instrucciones en formato Markdown.
- **Qué son**: Pasos claros y accionables.
- **Mejores Prácticas**: Incluye consejos específicos para la tarea.
- **Estilo**: Sé directo. Usa listas numeradas para secuencias de pasos.

## Plantilla de Ejemplo

Cuando el usuario pida crear una habilidad, puedes usar esta plantilla como base para el archivo `SKILL.md`:

````markdown
---
name: [Nombre de la Habilidad]
description: [Descripción breve en tercera persona]
---

# [Nombre de la Habilidad]

[Breve introducción de lo que hace esta habilidad]

## Instrucciones

1. [Primer paso que debe realizar el agente]
2. [Segundo paso...]

## Reglas y Convenciones

- [Regla 1]
- [Regla 2]
````

## Mejores Prácticas al Crear Habilidades
- **Enfoque Único**: Si la habilidad intenta hacer demasiadas cosas, sugiérele al usuario dividirla en dos habilidades distintas.
- **Descripciones Efectivas**: La descripción en el YAML es lo único que ve el agente antes de cargar la habilidad. Asegúrate de que incluya las palabras clave relevantes.
- **Scripts**: Si incluyes scripts, indica al agente que use `--help` antes de ejecutarlos.
