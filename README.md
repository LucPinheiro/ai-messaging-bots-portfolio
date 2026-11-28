# 🤖 AI Messaging Bots & ERP/IoT Agents Portfolio

Colección progresiva de **bots de mensajería y agentes conversacionales impulsados por Inteligencia Artificial**, desarrollados con **Python (FastAPI)** e integrados con plataformas de chat (**WhatsApp, Telegram, Discord, Web**), sistemas empresariales (**Odoo ERP**) y hardware IoT (**ESP32**).

![Python](https://shields.io)
![FastAPI](https://shields.io)
![WhatsApp API](https://shields.io)
![Telegram Bot](https://shields.io)
![Odoo](https://shields.io)
![ESP32](https://shields.io)
![PostgreSQL](https://shields.io)
![Docker](https://shields.io)


---

## 🎯 Objetivo del repositorio

Documentar la arquitectura y desarrollo de soluciones **Conversational AI & Automation** aplicadas a casos de uso reales de negocio, industria y administración de sistemas: desde atención comercial conectada a bases de conocimiento (**RAG**) hasta la automatización de procesos en **Odoo Community** y monitorización física en tiempo real con **ESP32**.

---

## 🏗️ Arquitectura General del Ecosistema

```text
[ 💬 WhatsApp / Telegram / Web ] ◄───(Webhooks / Bot API)───► [ 🐍 FastAPI Backend + AI Engine ]
                                                                        │             │
                                                        (XML-RPC / JSON-RPC)   (HTTP / MQTT)
                                                                        ▼             ▼
                                                                [ ⚙️ Odoo ERP ]  [ 📡 ESP32 IoT ]
```

---

## 🗺️ Hoja de ruta de proyectos

| # | Proyecto | Canal / Interfaz | Descripción y Conexión con Odoo / IoT | Stack Principal | Estado |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **01** | [`01-whatsapp-ai-concierge`](./01-whatsapp-ai-concierge) | **WhatsApp** | **Atención al cliente y catálogo inteligente:** Responde consultas en lenguaje natural mediante RAG (PDFs/FAQs) y verifica precios o stock en tiempo real en **Odoo (Ventas/Inventario)**. | Python, FastAPI, WhatsApp Cloud API, RAG | 🚧 En progreso |
| **02** | [`02-odoo-crm-lead-bot`](./02-odoo-crm-lead-bot) | **WhatsApp / Telegram** | **Captador automático de Leads:** Conversa con clientes potenciales, extrae datos clave (empresa, contacto, necesidad) con IA y crea oportunidades automáticamente en **Odoo CRM**. | Python, Odoo JSON-RPC, OpenAI / Gemini | ⏳ Pendiente |
| **03** | [`03-odoo-invoice-ocr-bot`](./03-odoo-invoice-ocr-bot) | **Telegram / WhatsApp** | **Digitalizador de tickets y facturas:** Recibe fotos o PDFs de gastos por chat, extrae proveedor, NIF, base e IVA mediante Vision LLM/OCR y genera borradores en **Odoo Contabilidad**. | Python, Vision LLM / OCR, Odoo API | ⏳ Pendiente |
| **04** | [`04-iot-odoo-coldchain-bot`](./04-iot-odoo-coldchain-bot) | **Telegram / WhatsApp** | **Alerta industrial híbrida (ESP32 + Odoo):** Un sensor **ESP32** (`DHT22`/`BME280`) detecta anomalías térmicas en almacén, abre incidencia en **Odoo Calidad** y envía alertas con botones al móvil. | ESP32, MQTT/HTTP, FastAPI, Odoo Calidad | ⏳ Pendiente |
| **05** | [`05-mrp-production-assistant`](./05-mrp-production-assistant) | **WhatsApp** | **Control de producción en planta (ESP32 + Odoo MRP):** Un ESP32 registra unidades/peso en línea de empaquetado actualizando **Odoo MRP**; los encargados consultan el estado de lotes por WhatsApp. | ESP32, FastAPI, Odoo MRP API, WhatsApp API | ⏳ Pendiente |
| **06** | [`06-web-helpdesk-widget`](./06-web-helpdesk-widget) | **Web (Widget)** | **Asistente de soporte embebible:** Chat web para sitios corporativos o e-commerce que resuelve incidencias frecuentes con IA y escala casos complejos creando tickets en **Odoo Helpdesk**. | FastAPI, React / JS, Odoo Helpdesk API | ⏳ Pendiente |
| **07** | [`07-ops-copilot-local-ai`](./07-ops-copilot-local-ai) | **Discord / Slack** | **Copiloto interno privado (100 % Local):** Bot para equipos que consulta proyectos, tareas y partes de horas en **Odoo** usando un LLM local (**Ollama**) sin exponer datos a la nube. | Python, Ollama, Discord.py, Odoo API | ⏳ Pendiente |
| **08** | [`08-odoo-community-watchdog-bot`](./08-odoo-community-watchdog-bot) | **Telegram / WhatsApp + ESP32** | **Watchdog y SysAdmin para Odoo Community:** Monitoriza servidores VPS (`HTTP/502`, PostgreSQL, disco/RAM y logs con IA). Incluye un **ESP32 de escritorio con LEDs (verde/rojo)** como monitor físico externo, envía alertas al móvil y permite reiniciar servicios vía SSH/Docker desde el chat. | Python, ESP32, Paramiko (SSH), Docker SDK, Bot API | ⏳ Pendiente |

---

## 🛠️ Stack Tecnológico y Herramientas

* **Backend & APIs:** Python 3.12+, FastAPI, Uvicorn, Pydantic, HTTPX, Asyncio.
* **Mensajería & Bots:** Meta WhatsApp Cloud API (Webhooks), `python-telegram-bot`, Discord.py.
* **Inteligencia Artificial:** OpenAI API, Google Gemini API, Ollama (LLMs locales), LangChain, RAG (Embeddings + Vector Search).
* **Integración ERP:** Odoo Community / Enterprise APIs (`xmlrpc.client`, JSON-RPC), PostgreSQL.
* **Hardware & IoT:** ESP32 DevKit V1, MicroPython / C++, indicadores LED / OLED, MQTT, HTTP REST.
* **DevOps & Monitorización:** Docker, Docker Compose, Paramiko (SSH), `psutil`, Git.

---

## 📂 Estructura del Repositorio

```text
ai-messaging-bots-portfolio/
├── 01-whatsapp-ai-concierge/
├── 02-odoo-crm-lead-bot/
├── 03-odoo-invoice-ocr-bot/
├── 04-iot-odoo-coldchain-bot/
├── 05-mrp-production-assistant/
├── 06-web-helpdesk-widget/
├── 07-ops-copilot-local-ai/
├── 08-odoo-community-watchdog-bot/
├── shared/
│   ├── odoo_client.py        # Conector reutilizable XML-RPC / JSON-RPC para Odoo
│   └── llm_service.py        # Abstracción común para proveedores LLM (Cloud / Local)
└── README.md
```

---

## 🚀 Cómo empezar

1. Clona este repositorio:
   ```bash
   git clone https://github.com
   cd ai-messaging-bots-portfolio
   ```
2. Entra en la carpeta del bot que quieras desplegar.
3. Crea un archivo `.env` siguiendo el `.env.example` de cada proyecto con tus tokens de **Meta / Telegram**, credenciales de **Odoo** y API Keys de IA.
4. Ejecuta el servidor con **FastAPI** o levanta el entorno mediante **Docker Compose**.

---

## 🔗 Otros Portafolios Relacionados

* 🧠 **AI & Automation Portfolio:** [LucPinheiro/ai-automation-portfolio](https://github.com)
* 📡 **ESP32 Cloud Sensors Portfolio:** [LucPinheiro/esp32-cloud-sensors-portfolio](https://github.com)

---

📫 **Contacto:** [GitHub @LucPinheiro](https://github.com) · [Web & CV](https://github.io)
