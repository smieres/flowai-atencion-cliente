# 🤖 FlowAI — Atención al Cliente Automatizada con IA

Sistema de atención al cliente 100% automatizado, construido con **n8n**, **Groq (LLaMA 3.3)**, **Gmail** y **Google Sheets**.

El cliente completa un formulario web y en segundos recibe una respuesta personalizada por email generada por inteligencia artificial. Cada consulta queda registrada automáticamente en un CRM basado en Google Sheets.

---

## 🎯 ¿Qué problema resuelve?

Las empresas reciben consultas constantemente. Sin automatización, alguien tiene que leer cada mensaje, clasificarlo y responder manualmente. Eso lleva tiempo, es inconsistente y no escala.

**FlowAI** elimina ese proceso manual. Desde que el cliente envía su consulta hasta que recibe la respuesta, todo ocurre automáticamente en menos de 10 segundos.

---

## ⚙️ ¿Cómo funciona?

```
Cliente llena el formulario web
        ↓
n8n recibe los datos a través del Webhook
        ↓
Groq (LLaMA 3.3-70b) analiza el mensaje, lo clasifica y genera una respuesta personalizada
        ↓
        ├→ Gmail envía la respuesta automática al cliente
        ├→ Google Sheets registra la consulta (categoría, prioridad, respuesta)
        └→ El formulario muestra una confirmación al cliente
```

Cada nodo del workflow tiene una función específica:

- **Webhook**: es la puerta de entrada. Escucha los datos que llegan desde el formulario web.
- **AI Agent + Groq**: el cerebro del sistema. Recibe el mensaje, lo clasifica y redacta una respuesta empática y profesional.
- **Código JavaScript**: procesa y limpia la respuesta de la IA para que los siguientes nodos puedan usarla correctamente.
- **Gmail**: envía la respuesta al email del cliente de forma automática.
- **Google Sheets**: registra cada consulta como una fila nueva, con todos los datos y metadatos generados por la IA.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **n8n** | Orquestación del workflow y automatización |
| **Groq (LLaMA 3.3-70b)** | Clasificación y generación de respuestas con IA |
| **Gmail API** | Envío automático de respuestas por email |
| **Google Sheets** | Registro de consultas como CRM básico |
| **Webhook** | Comunicación entre el formulario y n8n |
| **JavaScript** | Procesamiento y limpieza de datos entre nodos |
| **HTML / CSS / JS** | Landing page con formulario de contacto |

---

## 📋 Clasificación automática de consultas

La IA clasifica cada mensaje del cliente en una de estas categorías y le asigna una prioridad:

| Categoría | Prioridad |
|---|---|
| `CONSULTA_GENERAL` | Media |
| `SOPORTE_TECNICO` | Media / Alta |
| `PRESUPUESTO` | Alta |
| `QUEJA` | Alta |
| `OTRO` | Baja |

Esto permite que el equipo pueda ordenar y priorizar las consultas sin leerlas una por una.

---

## 📁 Estructura del proyecto

```
flowai-atencion-cliente/
│
├── flowai.html                      # Landing page con formulario de contacto
├── workflow_atencion_cliente.json   # Workflow de n8n listo para importar
└── README.md                        # Documentación del proyecto
```

---

## 💡 Lo que aprendí construyendo este proyecto

- Cómo diseñar y estructurar un workflow de automatización de punta a punta
- Integración de modelos de lenguaje (LLMs) dentro de flujos de trabajo reales
- Manejo de APIs externas (Groq, Gmail, Google Sheets) con autenticación OAuth2
- Procesamiento y transformación de datos entre nodos con JavaScript
- Resolución de problemas reales como CORS, manejo de errores y validación de datos

---

## 👤 Autor

**Santiago Mieres**
Automatización de procesos con IA | n8n | APIs | Workflows

- LinkedIn: [linkedin.com/in/santiago-mieres](https://www.linkedin.com/in/santiago-mieres-9b816b352/)
- Email: santimieres100@gmail.com
- GitHub: [github.com/smieres](https://github.com/smieres)
