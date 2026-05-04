# 🏛️ Guía de Propiedad Intelectual para Proyectos Tecnológicos

> Referencia rápida para proteger creaciones digitales: software, datos, marca e innovación.
> Orientado al mercado español/europeo con referencias internacionales.

---

## 1. Derechos de Autor en Software (Automáticos)

### ¿Qué está protegido automáticamente?

El software original está protegido por **derechos de autor desde el momento de su creación**, sin necesidad de registro formal, gracias al **Convenio de Berna** (168 países signatarios).

Incluye:
- Código fuente y binario
- Documentación y comentarios
- Estructura y arquitectura del programa
- Interfaces gráficas (si son originales)

**NO protege**:
- Ideas, algoritmos o conceptos abstractos
- Funcionalidades (solo la expresión concreta)
- Lenguajes de programación
- APIs (en general — discutido legalmente)

### Duración de la protección

| Jurisdicción | Duración |
|-------------|---------|
| España / UE | Vida del autor + 70 años |
| USA | Vida del autor + 70 años |
| Internacional (Berna) | Mínimo vida + 50 años |

---

## 2. Cómo Reforzar la Prueba de Autoría

Aunque la protección es automática, **probar la fecha de creación** es crucial en disputas.

### Métodos (de menor a mayor fuerza probatoria)

| Método | Coste | Fuerza Legal | Proceso |
|--------|-------|-------------|---------|
| **Email a uno mismo** | Gratuito | Baja | Enviar zip del código por email |
| **Commit en Git con firma** | Gratuito | Media | `git commit -S` con GPG key |
| **OpenTimestamps (blockchain)** | Gratuito | Media-Alta | https://opentimestamps.org |
| **Registro en SafeCreative** | Gratuito/€ | Alta | https://www.safecreative.org |
| **Depósito en OEPM** | €€ | Muy Alta | Obra inédita: formulario oficial |
| **Notario/Acta notarial** | €€€ | Máxima | Notaría con archivos en USB firmado |

### Procedimiento recomendado (mínimo viable)

```bash
# 1. Generar hash SHA-256 del código fuente
find ./src -type f | sort | xargs sha256sum > registro_código_$(date +%Y%m%d).txt

# 2. Firmar el hash con tu clave GPG
gpg --detach-sign --armor registro_código_$(date +%Y%m%d).txt

# 3. Hacer timestamping gratuito en blockchain
# Subir el archivo .txt a https://opentimestamps.org/
# Guardar el archivo .ots resultante

# 4. Archivar: código + hash + firma + timestamp
```

---

## 3. Tipos de Licencias de Software

### Licencias de Código Abierto

| Licencia | Copyleft | Uso Comercial | Compatible GPL | Cuándo usar |
|---------|---------|--------------|---------------|------------|
| **MIT** | ❌ | ✅ | ✅ | Máxima adopción, librerías |
| **Apache 2.0** | ❌ | ✅ | ✅ (GPLv3) | Proyectos corporativos |
| **GPL v3** | ✅ Fuerte | ✅ (derivados = GPL) | — | Software libre comprometido |
| **LGPL v3** | ✅ Débil | ✅ | ✅ | Librerías que se pueden enlazar |
| **AGPL v3** | ✅ Fuerte + red | ✅ | — | SaaS que quieres mantener libre |
| **BSL 1.1** | Delayed | ❌ (4 años) | No | Proyectos con modelo de negocio |

### Licencia Propietaria (Plantilla Básica)

```
Copyright (c) [AÑO] [TU NOMBRE / EMPRESA]. Todos los derechos reservados.

Este software y su código fuente son propiedad exclusiva de [NOMBRE].
Queda prohibida su reproducción, distribución, modificación o uso
sin autorización expresa y por escrito del titular.

Para licencias comerciales o consultas: [EMAIL]
```

### Añadir copyright a archivos fuente

```javascript
/**
 * @copyright Copyright (c) 2026 [AI BELL PROJECT]
 * @license Propietario — Ver LICENSE en la raíz del proyecto
 * @author Bellaou Mustapha Mohamed <belmusmoh@gmail.com>
 */
```

```python
# Copyright (c) 2025 [Tu Nombre/Empresa]. Todos los derechos reservados.
# Licencia: Propietaria. Consultar LICENSE en la raíz del proyecto.
```

---

## 4. Patentes de Software

### Situación en la Unión Europea

> ⚠️ Las patentes de software **puro** no son patentables en la UE según el Convenio de Patente Europea (Art. 52 CPE). Sin embargo, si el software produce un **efecto técnico**, puede ser patentable.

**Patentable en UE**:
- Software integrado en hardware con efecto técnico novedoso
- Métodos industriales con soporte de software
- Invenciones implementadas por ordenador con carácter técnico

**No patentable en UE**:
- Algoritmos matemáticos puros
- Métodos de negocio abstractos
- Interfaces de usuario sin novedad técnica

### Situación en Estados Unidos

Más permisivo que la UE. Es posible patentar "procesos" implementados en software. Requiere:
- Novedad (no prior art)
- No obviedad
- Utilidad demostrable
- Coste: $5,000-$15,000+ con abogado especialista

### Recomendación práctica

Para la mayoría de proyectos: **Trade Secret + Derechos de Autor** es más eficiente que una patente.

---

## 5. Secretos Comerciales (Trade Secrets)

### ¿Qué son?

Información que tiene valor comercial por ser secreta y sobre la que se han tomado medidas razonables para mantenerla confidencial.

**Protegidos en España**: Ley 1/2019 de Secretos Empresariales (transpone Directiva UE 2016/943)

### Requisitos para ser "secreto comercial"

1. **Secreto**: No conocido ni fácilmente accesible
2. **Valor comercial**: Precisamente por ser secreto
3. **Medidas de protección razonables**: NDA, acceso restringido, técnicas de seguridad

### Medidas técnicas recomendadas

```markdown
✅ Casos de uso protegidos como Trade Secret:
- Algoritmos propietarios clave (ofuscar código)
- Datasets de entrenamiento únicos
- Arquitecturas de IA propietarias
- Fórmulas de pricing y modelos de negocio
- Listas de clientes y contratos

✅ Medidas técnicas mínimas:
- Código dividido en módulos (núcleo propietario separado)
- Ofuscación del código crítico
- Contratos NDA con empleados y colaboradores
- Acceso con need-to-know basis
- Logs de acceso al código fuente
```

---

## 6. Marcas Comerciales

### Tipos de registro

| Organismo | Cobertura | Coste aprox. | Plazo |
|----------|----------|-------------|------|
| **OEPM** | España | €150-900 | 12-18 meses |
| **EUIPO** | Unión Europea | €850-1.500 | 6-12 meses |
| **WIPO (sistema Madrid)** | Internacional | €2.000+ | 12-24 meses |
| **USPTO** | Estados Unidos | $250-350 por clase | 12-18 meses |

### Qué se puede registrar

- Nombre del proyecto / producto
- Logo e imagen gráfica
- Eslogan distintivo
- Nombre de dominio (como parte de la marca)

### Búsqueda de anterioridades (OBLIGATORIA antes de registrar)

- España: https://www.oepm.es/es/marca/
- UE: https://euipo.europa.eu/eSearch/#basic
- USA: https://tmsearch.uspto.gov/

---

## 7. Protección de Datos y Privacidad (GDPR)

### Aplicación: Si manejas datos personales de personas en la UE

**Obligaciones básicas**:

1. **Base legal** para procesar datos (consentimiento, contrato, interés legítimo, etc.)
2. **Política de privacidad** clara y accesible
3. **Registro de actividades de tratamiento** (si +250 empleados o datos sensibles)
4. **DPO** (Delegado de Protección de Datos) si aplica
5. **Notificación de brechas** a AEPD en 72 horas
6. **Derechos del usuario**: acceso, rectificación, supresión, portabilidad

### Multas máximas GDPR

- Artículo 83.4: Hasta **€10M o 2% facturación global**
- Artículo 83.5: Hasta **€20M o 4% facturación global** (infracciones graves)

### Recurso: AEPD (España)

- Web: https://www.aepd.es
- Herramienta de adecuación: https://www.aepd.es/herramientas/facilita

---

## 8. Checklist de Propiedad Intelectual por Fase del Proyecto

### 🟣 Fase de Concepción
- [ ] Documentar idea con fecha (email, Notion, etc.)
- [ ] Buscar anterioridades de marca y patente
- [ ] Definir modelo de licenciamiento

### 🟦 Fase de Desarrollo
- [ ] Añadir headers de copyright en archivos fuente
- [ ] Crear `LICENSE` file
- [ ] Generar hash SHA-256 en hitos clave
- [ ] Firmar commits con GPG

### 🟩 Fase de Lanzamiento
- [ ] Registro de marca (OEPM/EUIPO mínimo)
- [ ] OpenTimestamps o SafeCreative del código completo
- [ ] Contratos NDA con colaboradores firmados
- [ ] Política de privacidad publicada si hay datos de usuarios

### 🟨 Fase de Mantenimiento
- [ ] Renovar marcas cada 10 años
- [ ] Actualizar copyright en nuevas versiones
- [ ] Monitorizar usos no autorizados (Google Alerts, marcas)
- [ ] Actualizar política de privacidad ante cambios

---

*Fuentes: Convenio de Berna, Directiva UE 2009/24/CE (software), Ley 1/2019 Secretos Empresariales, RGPD 2016/679*
*⚠️ Este documento es orientativo. Para casos específicos, consultar con abogado especialista en propiedad intelectual.*
