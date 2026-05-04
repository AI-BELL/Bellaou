# ✅ Checklist de Seguridad Rápida — Uso Inmediato

> Aplicar en cualquier nuevo proyecto antes de hacer el código público o compartirlo con terceros.
> Tiempo estimado: 15-30 minutos por proyecto.

---

## 🔐 Bloque 1: Secretos y Credenciales (CRÍTICO — hacer primero)

- [ ] **`.gitignore` configurado** antes del primer commit
  ```
  .env
  .env.local
  .env.production
  .env.*.local
  *.pem
  *.key
  *.p12
  config/secrets.*
  ```
- [ ] **Sin credenciales hardcodeadas** en el código fuente
  - Buscar: `grep -rn "sk-\|pk_\|AIza\|AAAA\|ghp_\|xoxb-" --exclude-dir=.git .`
- [ ] **Variables de entorno documentadas** en `.env.example` (sin valores reales)
- [ ] **Historial de git limpio** — no hay commits con `.env` o credenciales
  - Verificar: `git log --all --full-history -- "*.env" "*.key"`
- [ ] **API keys rotadas** si alguna vez fueron expuestas accidentalmente

---

## 🏛️ Bloque 2: Propiedad Intelectual

- [ ] **Archivo `LICENSE`** presente en la raíz del proyecto
  - Tipos recomendados:
    - Código abierto no comercial → `GPL-3.0`
    - Uso libre con atribución → `MIT` o `Apache-2.0`
    - Propietario / SaaS → `Licencia Propietaria Personalizada`
- [ ] **Header de copyright** en archivos fuente principales
  ```
  // Copyright (c) [AÑO] [NOMBRE/EMPRESA]. Todos los derechos reservados.
  // Licencia: [TIPO DE LICENCIA]
  ```
- [ ] **Hash SHA-256 del código registrado** como prueba de autoría
  ```bash
  # Windows PowerShell
  Get-FileHash -Algorithm SHA256 .\src\ -Recurse | Export-Csv hash_autoría.csv
  # Linux/Mac
  find ./src -type f | sort | xargs sha256sum > hash_autoria.txt
  ```
- [ ] **Timestamp notarial** considerado para proyectos de alto valor
  - Gratuito: https://opentimestamps.org/
  - De pago certificado: notario digital o FNMT (España)

---

## 🌐 Bloque 3: Seguridad de Aplicación Web

- [ ] **HTTPS obligatorio** — no servir contenido por HTTP en producción
- [ ] **Cabeceras de seguridad HTTP** configuradas:
  ```
  Content-Security-Policy: default-src 'self'
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Strict-Transport-Security: max-age=31536000; includeSubDomains
  Referrer-Policy: strict-origin-when-cross-origin
  ```
- [ ] **Validación de inputs** en formularios (cliente Y servidor)
- [ ] **Sin XSS** — no insertar HTML sin sanitizar
  - Usar `DOMPurify` en frontend, `bleach` en Python, `sanitize-html` en Node
- [ ] **CORS configurado** correctamente (no usar `*` en producción con credenciales)
- [ ] **Rate limiting** en endpoints de API públicos

---

## 📦 Bloque 4: Dependencias

- [ ] **Auditoría de dependencias** ejecutada:
  ```bash
  npm audit                    # Node.js
  pip-audit                    # Python
  bundle-audit check           # Ruby
  ```
- [ ] **Sin dependencias con vulnerabilidades CRÍTICAS** sin parchear
- [ ] **Versiones de dependencias fijadas** (no usar `*` o `latest` en producción)
- [ ] **Dependencias revisadas antes de instalar** (supply chain attack prevention)

---

## 🔑 Bloque 5: Autenticación y Acceso

- [ ] **Contraseñas hasheadas** con algoritmo moderno (bcrypt, Argon2id, scrypt)
  - NUNCA: MD5, SHA1 sin sal para contraseñas
- [ ] **MFA disponible** para cuentas con acceso privilegiado
- [ ] **Sesiones con expiración** configurada (máximo 24h para tokens de acceso)
- [ ] **Principio de mínimo privilegio** — cada servicio solo puede lo que necesita
- [ ] **Tokens JWT con expiración corta** (15-60 minutos) + refresh tokens

---

## 📊 Bloque 6: Datos Personales (GDPR / RGPD)

- [ ] **Inventario de datos personales** manejados documentado
- [ ] **Política de privacidad** presente y actualizada
- [ ] **Consentimiento explícito** para cookies no esenciales
- [ ] **Derecho al olvido** implementable (capacidad de borrar datos de usuario)
- [ ] **Cifrado de datos personales en reposo** si se almacenan datos sensibles

---

## 🚨 Bloque 7: Plan de Respuesta a Incidentes

- [ ] **Contacto de emergencia** definido para brechas de seguridad
- [ ] **Proceso de rotación de credenciales** documentado y practicado
- [ ] **Backups cifrados** con proceso de restauración verificado
- [ ] **Logs de acceso** habilitados y almacenados de forma segura
- [ ] **Notificación de brecha** planificada (RGPD: 72h para notificar a la autoridad)

---

## 📅 Recordatorios de Mantenimiento

| Tarea | Frecuencia |
|-------|-----------|
| `npm audit` / `pip-audit` | Semanal |
| Rotación de API keys críticas | Trimestral |
| Revisión de permisos de acceso | Mensual |
| Backup cifrado verificado | Semanal |
| Renovación de certificados SSL | Antes de la expiración (alerta 30 días antes) |
| Auditoría completa de seguridad | Anual o ante cambios mayores |

---

*Generado por: Bellaou M.M. | Estándares: OWASP, NIST, GDPR*
