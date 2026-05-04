# 🔒 Scripts de Cifrado — Ejecutar Localmente

> **AVISO DE SEGURIDAD**: Todos estos scripts deben ejecutarse **localmente** en tu máquina.
> NUNCA compartas las claves o contraseñas maestras generadas. La IA no puede cifrar
> archivos directamente — estos scripts son para tu uso autónomo y seguro.

---

## Script 1: Cifrado AES-256-GCM de Variables de Entorno (Python)

**Requisito**: `pip install cryptography`

```python
#!/usr/bin/env python3
"""
Cifrador seguro de variables de entorno con AES-256-GCM.
Genera archivos .env.encrypted para almacenar de forma segura.
Estándar: NIST SP 800-38D (AES-GCM) + PBKDF2-SHA256 (480.000 iteraciones)
"""

import os
import sys
import json
import base64
import getpass
from pathlib import Path
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes

def derive_key(password: str, salt: bytes) -> bytes:
    kdf = PBKDF2HMAC(
        algorithm=hashes.SHA256(),
        length=32,
        salt=salt,
        iterations=480000,
    )
    return kdf.derive(password.encode('utf-8'))

def encrypt_env_file(env_path: str, output_path: str):
    """Cifra un archivo .env completo."""
    env_content = Path(env_path).read_text(encoding='utf-8')
    
    password = getpass.getpass("🔑 Contraseña maestra (no se mostrará): ")
    confirm = getpass.getpass("🔑 Confirmar contraseña: ")
    
    if password != confirm:
        print("❌ Las contraseñas no coinciden.")
        sys.exit(1)
    
    salt = os.urandom(16)
    nonce = os.urandom(12)
    key = derive_key(password, salt)
    aesgcm = AESGCM(key)
    
    ciphertext = aesgcm.encrypt(nonce, env_content.encode('utf-8'), None)
    
    payload = {
        "version": "1.0",
        "algorithm": "AES-256-GCM",
        "kdf": "PBKDF2-SHA256",
        "kdf_iterations": 480000,
        "data": base64.urlsafe_b64encode(salt + nonce + ciphertext).decode()
    }
    
    Path(output_path).write_text(json.dumps(payload, indent=2), encoding='utf-8')
    print(f"✅ Archivo cifrado guardado en: {output_path}")
    print(f"⚠️  ELIMINA el archivo .env original si ya no lo necesitas.")
    print(f"⚠️  NUNCA subas {output_path} a un repositorio público.")

def decrypt_env_file(encrypted_path: str, output_path: str = None):
    """Descifra un archivo .env.encrypted."""
    payload = json.loads(Path(encrypted_path).read_text(encoding='utf-8'))
    password = getpass.getpass("🔑 Contraseña maestra: ")
    
    combined = base64.urlsafe_b64decode(payload["data"].encode())
    salt = combined[:16]
    nonce = combined[16:28]
    ciphertext = combined[28:]
    
    key = derive_key(password, salt)
    aesgcm = AESGCM(key)
    
    try:
        plaintext = aesgcm.decrypt(nonce, ciphertext, None).decode('utf-8')
        if output_path:
            Path(output_path).write_text(plaintext, encoding='utf-8')
            print(f"✅ Descifrado en: {output_path}")
        else:
            print("✅ Contenido descifrado:\n")
            # Solo mostrar nombres de variables, no valores
            for line in plaintext.split('\n'):
                if '=' in line and not line.startswith('#'):
                    var_name = line.split('=')[0]
                    print(f"  {var_name}=***OCULTO***")
    except Exception:
        print("❌ Contraseña incorrecta o archivo corrupto.")
        sys.exit(1)

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Uso:")
        print("  python cifrador.py encrypt [.env] [.env.encrypted]")
        print("  python cifrador.py decrypt [.env.encrypted] [.env.output]")
        sys.exit(1)
    
    command = sys.argv[1]
    if command == "encrypt":
        env_file = sys.argv[2] if len(sys.argv) > 2 else ".env"
        out_file = sys.argv[3] if len(sys.argv) > 3 else ".env.encrypted"
        encrypt_env_file(env_file, out_file)
    elif command == "decrypt":
        enc_file = sys.argv[2] if len(sys.argv) > 2 else ".env.encrypted"
        out_file = sys.argv[3] if len(sys.argv) > 3 else None
        decrypt_env_file(enc_file, out_file)
```

**Uso**:
```bash
# Cifrar tu .env
python cifrador.py encrypt .env .env.encrypted

# Verificar variables (sin revelar valores)
python cifrador.py decrypt .env.encrypted

# Restaurar para uso local (¡no subir este archivo!)
python cifrador.py decrypt .env.encrypted .env.restored
```

---

## Script 2: Generador de Hash SHA-256 para Prueba de Autoría (Bash/PowerShell)

### Linux / macOS:
```bash
#!/bin/bash
# Genera un registro de hashes SHA-256 de tu código fuente
# como prueba de autoría con timestamp.

TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
PROJECT_NAME=$(basename "$PWD")
OUTPUT_FILE="hash_autoria_${PROJECT_NAME}_${TIMESTAMP//:/}.txt"

echo "# Registro de Autoría SHA-256" > "$OUTPUT_FILE"
echo "# Proyecto: $PROJECT_NAME" >> "$OUTPUT_FILE"
echo "# Timestamp UTC: $TIMESTAMP" >> "$OUTPUT_FILE"
echo "# Generado por: Agente Protector Tecnológico" >> "$OUTPUT_FILE"
echo "" >> "$OUTPUT_FILE"

# Hash de todos los archivos fuente relevantes
find . -type f \( \
  -name "*.js" -o -name "*.ts" -o -name "*.py" \
  -o -name "*.html" -o -name "*.css" -o -name "*.md" \
  -o -name "*.json" -o -name "*.yaml" \
\) \
  ! -path "./.git/*" \
  ! -path "./node_modules/*" \
  ! -path "./__pycache__/*" \
  | sort \
  | xargs sha256sum >> "$OUTPUT_FILE"

# Hash del archivo completo para verificación
sha256sum "$OUTPUT_FILE" > "${OUTPUT_FILE}.sha256"

echo "✅ Registro guardado en: $OUTPUT_FILE"
echo "✅ Hash de verificación: ${OUTPUT_FILE}.sha256"
echo ""
echo "📌 PRÓXIMOS PASOS para registro de autoría:"
echo "  1. Guarda ambos archivos de forma segura"
echo "  2. Considera subirlos a OpenTimestamps: https://opentimestamps.org/"
echo "  3. O envíatelos por email inmediatamente (genera timestamp de correo)"
```

### Windows PowerShell:
```powershell
# Genera registro de hashes SHA-256 para prueba de autoría
$timestamp = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH-mm-ssZ")
$projectName = Split-Path -Leaf (Get-Location)
$outputFile = "hash_autoria_${projectName}_${timestamp}.txt"

$header = @"
# Registro de Autoría SHA-256
# Proyecto: $projectName
# Timestamp UTC: $timestamp
# Generado por: Agente Protector Tecnológico
"@
$header | Out-File -FilePath $outputFile -Encoding UTF8

# Hashear archivos fuente
Get-ChildItem -Recurse -Include *.js,*.ts,*.py,*.html,*.css,*.md,*.json |
  Where-Object { 
    $_.FullName -notmatch '\.git|node_modules|__pycache__' 
  } |
  Sort-Object FullName |
  ForEach-Object {
    $hash = Get-FileHash $_.FullName -Algorithm SHA256
    "$($hash.Hash)  $($_.FullName)"
  } | Add-Content -Path $outputFile

# Hash del registro completo
$finalHash = Get-FileHash $outputFile -Algorithm SHA256
"$($finalHash.Hash)  $outputFile" | Out-File "${outputFile}.sha256" -Encoding UTF8

Write-Host "✅ Registro: $outputFile"
Write-Host "✅ Verificación: ${outputFile}.sha256"
```

---

## Script 3: Auditoría de Secretos Expuestos (Bash)

```bash
#!/bin/bash
# Detecta credenciales y secretos expuestos en el código fuente.
# Ejecutar antes de hacer cualquier commit público o compartir el código.

echo ""
echo "╔══════════════════════════════════════════════════╗"
echo "║  🔍 AUDITORÍA DE SECRETOS EXPUESTOS              ║"
echo "║  Agente Guía Protector Tecnológico               ║"
echo "╚══════════════════════════════════════════════════╝"
echo ""

ISSUES=0

# Función helper
check() {
  local desc=$1
  local pattern=$2
  local results
  results=$(grep -rn --include="*.js" --include="*.ts" --include="*.py" \
    --include="*.json" --include="*.yaml" --include="*.yml" \
    --include="*.env" --include="*.sh" \
    --exclude-dir=node_modules --exclude-dir=.git \
    --exclude-dir=__pycache__ \
    -E "$pattern" . 2>/dev/null | \
    grep -v "example\|placeholder\|template\|TODO\|#.*=\|//.*=")
  
  if [ -n "$results" ]; then
    echo "⚠️  $desc:"
    echo "$results" | head -5
    echo ""
    ISSUES=$((ISSUES + 1))
  fi
}

check "Google API Keys" "AIza[0-9A-Za-z_-]{35}"
check "OpenAI / Anthropic Keys" "(sk-[a-zA-Z0-9]{48}|sk-ant-[a-zA-Z0-9-]{90,})"
check "GitHub Tokens" "ghp_[a-zA-Z0-9]{36}"
check "AWS Keys" "AKIA[0-9A-Z]{16}"
check "Contraseñas en variables" "(password|passwd|pwd)\s*=\s*['\"][^'\"]{4,}"
check "Tokens genéricos" "(token|secret|api_key|apikey)\s*[:=]\s*['\"][^'\"]{8,}"
check "Cadenas Base64 largas sospechosas" "[A-Za-z0-9+/]{40,}={0,2}"

# .gitignore check
if [ ! -f ".gitignore" ]; then
  echo "🔴 CRÍTICO: No existe .gitignore en la raíz del proyecto"
  ISSUES=$((ISSUES + 1))
elif ! grep -q "\.env" .gitignore; then
  echo "🟡 ALERTA: .env no está en .gitignore"
  ISSUES=$((ISSUES + 1))
fi

# Archivos .env no ignorados
if git rev-parse --git-dir > /dev/null 2>&1; then
  ENV_TRACKED=$(git ls-files | grep -E "^\.env")
  if [ -n "$ENV_TRACKED" ]; then
    echo "🔴 CRÍTICO: Archivos .env están siendo tracked por git:"
    echo "$ENV_TRACKED"
    ISSUES=$((ISSUES + 1))
  fi
fi

echo ""
echo "═══════════════════════════════════════"
if [ "$ISSUES" -eq 0 ]; then
  echo "✅ Auditoría completada: 0 problemas detectados"
else
  echo "⚠️  Auditoría completada: $ISSUES problema(s) detectado(s)"
  echo "   → Revisar y corregir ANTES de hacer commit o deploy"
fi
echo "═══════════════════════════════════════"
```

---

## Script 4: Generador de .env.example (Node.js)

```javascript
#!/usr/bin/env node
/**
 * Genera automáticamente un .env.example desde un .env existente,
 * reemplazando todos los valores con placeholders descriptivos.
 * 
 * Uso: node gen_env_example.js
 */

const fs = require('fs');
const path = require('path');

const ENV_FILE = '.env';
const EXAMPLE_FILE = '.env.example';

if (!fs.existsSync(ENV_FILE)) {
  console.error('❌ No se encontró .env en el directorio actual');
  process.exit(1);
}

const content = fs.readFileSync(ENV_FILE, 'utf8');
const lines = content.split('\n');

const exampleLines = lines.map(line => {
  // Preservar comentarios y líneas vacías
  if (line.startsWith('#') || line.trim() === '') return line;
  
  const eqIndex = line.indexOf('=');
  if (eqIndex === -1) return line;
  
  const key = line.substring(0, eqIndex);
  const placeholder = generatePlaceholder(key);
  
  return `${key}=${placeholder}`;
});

const exampleContent = [
  '# ⚠️ ARCHIVO DE EJEMPLO — No contiene valores reales',
  '# Copia este archivo como .env y rellena con tus valores',
  '# NUNCA subas el .env real a un repositorio',
  '',
  ...exampleLines
].join('\n');

fs.writeFileSync(EXAMPLE_FILE, exampleContent, 'utf8');
console.log(`✅ Generado: ${EXAMPLE_FILE}`);
console.log(`📋 Variables documentadas: ${lines.filter(l => l.includes('=') && !l.startsWith('#')).length}`);

function generatePlaceholder(key) {
  const k = key.toLowerCase();
  if (k.includes('key') || k.includes('secret') || k.includes('token')) 
    return 'TU_CLAVE_AQUI';
  if (k.includes('url') || k.includes('host')) 
    return 'https://tu-dominio.com';
  if (k.includes('port')) 
    return '3000';
  if (k.includes('user') || k.includes('name')) 
    return 'tu_usuario';
  if (k.includes('pass') || k.includes('pwd')) 
    return 'tu_contraseña_segura';
  if (k.includes('db') || k.includes('database')) 
    return 'nombre_de_tu_base_de_datos';
  return 'TU_VALOR_AQUI';
}
```

---

*Scripts siguiendo estándares: NIST SP 800-132, OWASP Cryptographic Storage Cheat Sheet*
*Última actualización: Agente Guía Protector Tecnológico v1.0*
