# 🔔 AI BELL PROJECT

**Plan de Negocio Interactivo — Infraestructura de IA para Empresas del Futuro**

[![Estado](https://img.shields.io/badge/estado-producción-brightgreen)]()
[![Licencia](https://img.shields.io/badge/licencia-propietaria-blue)]()
[![Web](https://img.shields.io/badge/web-aibellproject.com-blueviolet)](https://aibellproject.com)
[![Deploy](https://img.shields.io/badge/deploy-Vercel-black)](https://belmusmoh-ai.vercel.app)

---

## 📋 Descripción

**AI Bell Project** es una plataforma web interactiva que presenta un plan de negocio completo para una consultoría senior de ingeniería de IA. La aplicación combina un diseño premium con herramientas de inteligencia artificial en tiempo real, impulsadas por la API de **Google Gemini**, para demostrar el valor de la automatización empresarial.

El proyecto funciona como carta de presentación comercial, demo técnica y calculadora de ROI, todo en una interfaz unificada y visualmente impactante.

---

## ✨ Características Principales

### 🎨 Diseño & UX
- Interfaz premium con gradientes vibrantes y glassmorphism
- Tipografía moderna con **Inter** (Google Fonts)
- Animaciones fluidas (hero parallax, hover effects, fade-in transitions)
- Navegación fija con efecto glass blur
- Diseño 100% responsive
- Scrollbar personalizada con colores de marca

### 🤖 Centro de Inteligencia Operativa (IA en Vivo)
Cinco herramientas interactivas alimentadas por **Gemini**:

| Herramienta | Descripción |
|---|---|
| 💡 **Generador de Casos de Uso** | Descubre oportunidades de automatización IA específicas para cualquier industria |
| 🤝 **Simulador de Negociación** | Practica el manejo de objeciones comerciales con respuestas estratégicas |
| 🔍 **Auditoría de Procesos** | Analiza procesos manuales e identifica oportunidades de automatización con RAG + Herramientas |
| 📢 **Traductor Tech-to-CEO** | Convierte conceptos técnicos (RAG, Embeddings, Fine-tuning) en valor de negocio ejecutivo |
| 📈 **Calculadora de ROI** | Calcula el ahorro anual estimado con análisis inteligente de retorno de inversión |

### 📊 Modelo de Negocio
- **Managed AI Services**: $1.5k – $5k/mes por optimización continua
- **Implementation Fees**: $5k – $50k por arquitectura propietaria
- Gráfico interactivo de proyección de ingresos vs. costes (Chart.js)

### 🔍 Gestión de Riesgos
Cuatro vectores de riesgo con soluciones específicas:
- 🌐 **Vendor Lock-in** → Arquitectura multi-modelo con failover automático
- 🔒 **Soberanía de Datos** → Despliegue regional + cumplimiento GDPR
- ⚡ **Uptime Operativo** → Failover inteligente en tiempo real
- 💸 **Erosión de Márgenes** → Modelos pequeños para tareas simples

### 🏭 Arquitectura de Empleados Digitales
Stack tecnológico de 4 capas:
1. 🧠 **Cerebro Dinámico** — Selección automática del LLM óptimo por tarea
2. 📚 **Memoria Privada** — RAG con bases vectoriales seguras
3. ⚙️ **Capa de Acción** — Integración con CRM, ERP y herramientas
4. 🛡️ **Auditoría Ética** — Monitorización de alucinaciones y sesgos

---

## 🛠️ Stack Tecnológico

| Tecnología | Uso |
|---|---|
| **HTML5** | Estructura semántica |
| **CSS3** | Diseño custom (variables CSS, gradientes, glassmorphism, keyframe animations) |
| **Tailwind CSS** (CDN) | Utilidades de layout y responsive |
| **JavaScript** (Vanilla) | Lógica de negocio, interacciones y llamadas a API |
| **Google Gemini API** | Motor de IA generativa (modelo `gemini-3-pro-preview`) |
| **Chart.js** | Visualización de datos financieros |
| **Inter** (Google Fonts) | Tipografía principal |

---

## 🚀 Inicio Rápido

### Requisitos Previos
- Un navegador web moderno (Chrome, Firefox, Edge, Safari)
- Una **API Key** de [Google AI Studio](https://aistudio.google.com/app/apikey) (para las herramientas de IA)

### Ejecución Local

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/belmusmoh-ai/HABILIDADES-ANTIGRAVITY.git
   cd HABILIDADES-ANTIGRAVITY
   ```

2. **Abre el archivo en tu navegador:**
   ```bash
   # Opción 1: Doble clic en ai_bell_project.html
   # Opción 2: Usar Live Server en VS Code
   # Opción 3: Servidor local
   npx serve .
   ```

3. **Configura tu API Key:**
   - Navega a la sección **"IA en Vivo"**
   - Introduce tu API Key de Gemini en el campo correspondiente
   - ¡Comienza a usar las herramientas!

---

## 🌐 Despliegue

El proyecto está desplegado en producción mediante **Vercel**:

- **Dominio principal:** [aibellproject.com](https://aibellproject.com)
- **Dominio Vercel:** [belmusmoh-ai.vercel.app](https://belmusmoh-ai.vercel.app)

Para desplegar tu propia instancia:
```bash
npx vercel --prod
```

---

## 📁 Estructura del Proyecto

```
HABILIDADES-ANTIGRAVITY/
├── ai_bell_project.html          # 🔔 Aplicación principal (SPA)
├── design-demo.html              # 🎨 Demo de diseño
├── README.md                     # 📄 Este archivo
├── agents/                       # 🤖 Agentes IA configurados
├── agent_development/            # 🧪 Desarrollo de agentes
├── creador_de_habilidades/       # 🛠️ Módulo creador de skills
├── experto_diseno_web_ia/        # 🎨 Agente experto en diseño web
├── experto_estrategia_empleabilidad/ # 💼 Agente de empleabilidad
├── experto_proteccion_tecnologica/   # 🛡️ Agente de protección tecnológica
├── experto_transformacion_digital/   # 🔄 Agente de transformación digital
├── ingeniero_de_prompts_experto/     # ✍️ Agente de prompt engineering
└── paid_ads_expert/              # 📢 Agente de publicidad digital
```

---

## 🔑 Configuración de la API

Las herramientas de IA requieren una API Key de Google Gemini:

1. Visita [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Crea o selecciona un proyecto de Google Cloud
3. Genera una nueva API Key
4. Introdúcela directamente en la interfaz de la aplicación

> [!NOTE]
> La API Key se almacena **únicamente en la sesión del navegador** y nunca se envía a servidores de terceros más allá de la API de Google Gemini.

---

## 🔒 Seguridad

- Las API Keys se gestionan exclusivamente del lado del cliente
- No hay backend que almacene credenciales
- Comunicación directa con la API de Google Gemini vía HTTPS
- Se recomienda usar variables de entorno cifradas para entornos de producción

---

## 📄 Licencia

© 2026 **AI Bell Project** — Consultoría Senior de Ingeniería de IA. Todos los derechos reservados.

Este software es propietario. Queda prohibida su reproducción, distribución o uso comercial sin autorización expresa por escrito del propietario.

---

## 📬 Contacto

- 🌐 **Web:** [aibellproject.com](https://aibellproject.com)
- 📧 **Email:** contacto@aibellproject.com
- 🚀 **Vercel:** [belmusmoh-ai.vercel.app](https://belmusmoh-ai.vercel.app)

---

<p align="center">
  <strong>🔔 AI BELL PROJECT</strong><br>
  <em>Infraestructura de IA para Empresas del Futuro</em>
</p>
