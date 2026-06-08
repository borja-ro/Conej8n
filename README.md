# 🐰 CoNej8 - Trabajo para PIA con n8n 

**Por Borja Ramos Oliva**

---


## Descripción general

Este proyecto se basa, siendo continuación con alguna mejora implementada en el [presentado anteriormente en este repositorio](https://github.com/borja-ro/ConejoIoT)
Aquí implementamos un sistema completo de control IoT basado en lenguaje natural, donde un usuario puede enviar comandos desde Telegram y controlar un sistema de luces RGB conectado a un ESP32. Este trabajo tenía ya parte elaborada del anterior entregable, en el que mediante MAUI , y programando la ESP32 había que controlar mediante inteligencia artificial un circuito sencillo de LEDS que respondieran al lenguaje natural enviado por el usuario. En este caso hemos quitado de la ecuación la parte MAUI y hemos readaptado el flujo para que, reutilizando infraestructura de node red y de la misma programación de la placa, la comunicación directa sea mediante TELEGRAM. 

El flujo integra:

- 📱 Telegram (entrada/salida)
- 🤖 n8n (orquestación)
- 🧠 LLM (interpretación de lenguaje natural)
- 🔌 Node-RED (control físico del hardware)
- 📊 Airtable (logging de eventos)

---

## Arquitectura del sistema

```
Usuario (Telegram)
        ↓
Telegram Trigger (n8n)
        ↓
Normalizar entrada
        ↓
Asistente IA (LLM)
        ↓
Switch (lógica)
   ├── Estado sistema → Respuesta directa Telegram
   └── Comando IoT → Node-RED → Airtable → Telegram
```

---

## Gateway HTTPS (Caddy + VPS + Tailscale)

Para poder utilizar el **Telegram Trigger** de n8n en modo webhook, ha sido necesario crear un **gateway público HTTPS**.

Telegram exige que los webhooks apunten a una URL accesible públicamente y con HTTPS válido. Sin este requisito, el bot no puede recibir mensajes.

### Solución implementada

Se ha montado la siguiente arquitectura de red:

```
Telegram
   ↓ HTTPS
VPS (Caddy)
   ↓ reverse proxy
Tailscale (red privada)
   ↓
Raspberry Pi (n8n)
```

### Componentes clave

- 🌐 **Dominio público**: `telegramwebhook.borjen.dev`
- 🔒 **Caddy**: genera automáticamente certificados SSL
- 🔁 **Reverse proxy**: redirige tráfico hacia n8n
- 🕸️ **Tailscale**: conecta VPS con Raspberry de forma segura

### Resultado

Se consigue que Telegram pueda comunicarse con n8n aunque este esté en una red privada.

### Uso de red privada con Tailscale

Es importante destacar que **n8n no está expuesto directamente a Internet**, sino que se encuentra dentro de una red privada gestionada mediante Tailscale.

Tailscale crea una **red privada tipo VPN (tailnet)** donde todos los dispositivos (VPS, Raspberry, etc.) pueden comunicarse de forma segura.

### ¿Por qué se ha diseñado así?

- 🔐 **Seguridad**: evita exponer la Raspberry Pi directamente a Internet
- 🧱 **Aislamiento**: los servicios internos (n8n, Node-RED) solo son accesibles dentro de la red privada
- 🔄 **Control de acceso**: solo dispositivos autorizados pueden interactuar con la infraestructura
- ⚡ **Simplicidad**: evita configuraciones complejas de firewall o NAT

### Resultado práctico

El VPS actúa como **único punto de entrada público**, mientras que toda la lógica y ejecución real ocurre dentro de la red privada.

Esto permite combinar:

👉 Exposición controlada (HTTPS público)  
👉 Ejecución segura (infraestructura privada)

---

## Troubleshooting y decisiones técnicas

Durante el desarrollo del proyecto se encontraron varios problemas relevantes:

### 1. Webhook de Telegram no funciona en local

- Problema: Telegram requiere HTTPS público
- Solución: implementación de gateway con VPS + Caddy

---

### 2. n8n dentro de Docker no accede a servicios locales

- Problema: `localhost` dentro de Docker apunta al contenedor
- Solución: uso de dirección Tailscale:
  
```
http://raspborjen.lamancha-python.ts.net:1880
```

---

### 3. Variables de entorno en n8n

- Problema: n8n generaba URLs incorrectas (`localhost`)
- Solución: configuración:

```
N8N_HOST=telegramwebhook.borjen.dev
N8N_PROTOCOL=https
WEBHOOK_URL=https://telegramwebhook.borjen.dev
```

---

### 4. Airtable OAuth vs Access Token

- Problema: OAuth complejo para demo
- Solución: uso de **Personal Access Token (PAT)**

---

### 5. Diferenciación de comandos

- Problema: mezclar comandos de estado con IoT
- Solución: uso de nodo **Switch** para enrutar lógica

---

### 6. Control del LLM

- Problema: el modelo podía generar respuestas no deseadas
- Solución:
  - Prompt restringido
  - Lista cerrada de comandos
  - Respuesta obligatoria en formato controlado

---

### 7. Elección Webhook vs Polling

- Se opta por **Webhook** por:
  - Mayor realismo en producción
  - Menor latencia
  - Integración directa con Telegram

---

Estas decisiones permiten que el sistema sea robusto, reproducible y cercano a un entorno real de producción.

---

## 🔁 Flujo paso a paso

### 1. Telegram Trigger

- Escucha mensajes entrantes del bot
- Extrae el mensaje del usuario

---

### 2. Normalizar entrada

Convierte el input de Telegram a formato simple:

```json
{
  "message": "enciende la luz roja",
  "sessionId": "6304421892"
}
```

---

### 3. Asistente IA

- Usa un modelo LLM Gemma4 Instruct via Openrouter (podría hacerse en local)
- Traduce lenguaje natural a comandos estructurados

Ejemplo:

```
"enciende la luz roja" → "encender_roja"
```

Reglas importantes:
- No explica nada
- Devuelve SOLO el comando
- Si no entiende → `comando_no_valido`

#### System Prompt (resumen)

El asistente utiliza un prompt restringido para garantizar respuestas controladas:

```
Eres un asistente IoT que interpreta comandos de luces.
Devuelve SOLO el comando exacto (ej: encender_roja, apagar_todas, brillo_azul_50).
No expliques nada.
Si no entiendes → comando_no_valido.
Incluye comando especial: estado_sistema.
```

Esto asegura que el modelo no genere texto libre y se comporte como un traductor determinista de lenguaje natural a comandos.

---

### 4. Switch (lógica de rutas)

Se bifurca el flujo:

#### 🟢 Rama 1: Estado sistema

Si:

```
output == estado_sistema
```

→ Se responde directamente por Telegram con estado del sistema

#### 🔵 Rama 2: Comando IoT

Para cualquier otro comando:

→ Se envía a Node-RED

---

### 5. Enviar a Node-RED

POST a:

```
http://raspborjen.lamancha-python.ts.net:1880/api/luz
```

Body:

```json
{
  "mensaje": "encender_roja"
}
```

Node-RED:
- Publica en MQTT
- ESP32 ejecuta la acción

---

### 6. Airtable (logging)

Se guarda cada interacción:


| Campo              | Descripción |
|-------------------|------------|
| timestamp         | Fecha/hora |
| chat_id           | Usuario |
| mensaje_usuario   | Input original |
| comando           | Output del LLM |
| respuesta_nodered | Resultado |

---

### 7. Respuesta Telegram

Mensaje final:

```
✅ Arreglado, Borja.

He interpretado "enciende la luz roja" como:
⚙️ encender_roja

He mandado el registro a Airtable.
```

Incluye enlace a Airtable.

---

## Funcionalidades clave

- Control de luces por lenguaje natural
- Interpretación mediante IA
- Ejecución física en ESP32
- Logging automático
- Consulta de estado del sistema

---

## Comandos soportados

Ejemplos:

- `encender_roja`
- `apagar_todas`
- `brillo_azul_50`
- `parpadear_verde`
- `fade_roja`
- `vader`
- `alarma`
- `estado_sistema`

---

## Posibles mejoras

- Human-in-the-loop (confirmación antes de ejecutar)
- Medición de latencias (Telegram → ESP32)
- Dashboarding Grafana
- Persistencia en DB real (Postgres / Supabase)
- Sistema de alertas
- Autodiagnóstico real de Node-RED
- STT & TTS (no implementado ahora para no ralentizar el flujo). Telegram permite enviar notas de voz, pero la transcripción y síntesis de voz requieren nodos adicionales de STT/TTS. Por tanto, el flujo podría ampliarse con una rama para procesar audios mediante Whisper y otra para generar respuestas de voz mediante un servicio TTS.


---

## IMPORTANTE --

### Réplica local / Adaptación a otros entornos

Este proyecto está desplegado sobre una infraestructura propia (VPS + Tailscale + Raspberry Pi), por lo que **no es directamente replicable sin adaptar ciertos elementos**.

Sin embargo, la lógica del flujo sí es completamente reutilizable.

### Elementos que deben modificarse

Para ejecutar este workflow en otro entorno (por ejemplo, la cuenta pública del profesor en n8n), es necesario adaptar:

- 🤖 **Credenciales de Telegram**
  - Crear un nuevo bot con BotFather
  - Configurar nueva credencial en n8n

- 🧠 **Modelo de IA (OpenRouter / proveedor LLM)**
  - Sustituir credencial por una propia

- 🔌 **Endpoint de Node-RED**
  - Reemplazar la URL:
    ```
    http://raspborjen.lamancha-python.ts.net:1880/api/luz
    ```
  - Por un endpoint accesible desde el entorno del profesor
  - Alternativamente, usar servicios como `webhook.site` para simular la recepción

- 📊 **Airtable**
  - Crear nueva base y tabla
  - Configurar nueva credencial
  - Adaptar IDs de base y tabla

- 🔗 **Enlace final en Telegram**
  - Sustituir el enlace a Airtable por el correspondiente del nuevo entorno

---

### Elementos que NO necesitan cambios

La siguiente lógica es totalmente portable:

- ✔️ Prompt del asistente IA
- ✔️ Lista de comandos soportados
- ✔️ Nodo Switch (lógica de bifurcación)
- ✔️ Estructura del workflow
- ✔️ Flujo de datos (Telegram → IA → ejecución → logging)

---

### Modo simulación (sin hardware IoT)

En caso de no disponer de ESP32 o Node-RED, se puede:

- Sustituir el nodo HTTP por:
  ```
  https://webhook.site/
  ```
- Verificar que el sistema genera correctamente:
  ```json
  { "mensaje": "encender_roja" }
  ```

Esto permite validar completamente el comportamiento del sistema sin necesidad de hardware.

---

### Nota final

Este enfoque separa claramente:

- 🔁 **Lógica del sistema (portable)**
- 🏗️ **Infraestructura (dependiente del entorno)**

Lo que facilita tanto la replicación como la escalabilidad del proyecto.


---

## Conclusiones

Con este proyecto demostramos:

- Integración real de IA + IoT
- Uso de LLM como capa de interpretación
- Arquitectura desacoplada (n8n como orquestador)
- Escalabilidad hacia sistemas más complejos


En definitiva, un sistema completo, funcional y extensible que conecta:

>> Usuario → IA → Backend → Hardware → Feedback
