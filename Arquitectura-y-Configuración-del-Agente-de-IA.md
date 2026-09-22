# 🤖 Documentación del Agente de IA — Royal Concierge

## 1. 🛠️ Modalidad Tecnológica Utilizada

El agente de inteligencia artificial del **Hotel Royal Suites** está construido bajo una arquitectura modular en **Spring Boot**, integrando modelos avanzados de lenguaje y procesamiento de audio en la nube mediante **Groq API**[cite: 7].

- **Core Backend:** Spring Boot (Java), Spring Security con JWT, Spring Web/RestClient[cite: 7].
- **Modelo de Lenguaje (LLM):** `openai/gpt-oss-120b` a través de **Groq API**, optimizado para respuestas rápidas y precisas mediante *Function Calling*[cite: 7].
- **Procesamiento de Voz (STT):** `whisper-large-v3-turbo` (Groq Audio API) para la transcripción de notas de voz de los usuarios a texto en español[cite: 7].
- **Gestión de Estado y Memoria:** Control de historial conversacional temporal por usuario (`ConcurrentHashMap`) con límite de interacciones para mantener el contexto de la reserva[cite: 7].
- **Herramientas (Tools / Function Calling):**
  - `consultar_habitaciones`: Búsqueda de catálogo general o disponibilidad en rangos de fechas específicos[cite: 7].
  - `consultar_servicios_hotel`: Consulta de servicios adicionales disponibles en el hotel[cite: 7].
  - `solicitar_reserva_habitacion`: Validación y registro de solicitudes de reserva en la base de datos para usuarios autenticados[cite: 7].

---

## 2. 📋 Requisitos Previos

Antes de ejecutar el proyecto, asegúrate de contar con lo siguiente instalado en tu entorno de desarrollo:

- **Java Development Kit (JDK):** Versión 17 o superior.
- **Maven:** Gestor de dependencias de Java.
- **Base de Datos Relacional:** MySQL / MariaDB configurada con el esquema del hotel.
- **API Key de Groq:** Clave de acceso válida para consumir los servicios de chat y audio (`groq.api.key`).

---

## 3. ⚙️ Instrucciones de Instalación y Configuración

### Paso 1: Configurar propiedades

Abre tu archivo de configuración (`application.properties` o `application.yml`) y añade tu clave de API de Groq y los parámetros de conexión:

```properties
# Configuración de Groq API (IA y Whisper)
groq.api.key=tu_api_key_de_groq_aqui

# Configuración de Base de Datos
spring.datasource.url=jdbc:mysql://localhost:3306/tu_base_de_datos?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=tu_contraseña
```

### Paso 2: Compilar el proyecto

Abre una terminal en la carpeta raíz del proyecto (donde se encuentra el archivo `pom.xml`) y ejecuta el comando de Maven para limpiar compilaciones previas, descargar dependencias y empaquetar el código:

```bash
mvn clean install
```

## 4. 🚀 Ejecución de la Aplicación

Para poner en marcha el servidor Spring Boot y habilitar todos los endpoints del agente de IA, tienes dos opciones principales:

### Opción A: Mediante el plugin de Spring Boot en Maven

```bash
mvn spring-boot:run
```

### Opción B: Ejecutando el archivo JAR empaquetado

Una vez compilado el proyecto, puedes arrancar el artefacto generado directamente desde la carpeta `target`:

```bash
java -jar target/hotel-0.0.1-SNAPSHOT.jar
```

El servidor se iniciará por defecto en el puerto configurado (usualmente `http://localhost:8080`).

## 5. 🔌 Endpoints Principales del Agente de IA

Una vez que el servidor esté activo, podrás consumir los siguientes endpoints expuestos por la API REST:

### A. Chat de Texto

**URL:** `POST /api/ai/chat`

**Descripción:** Recibe un mensaje de texto plano, procesa el flujo con el LLM en Groq y ejecuta automáticamente las herramientas necesarias (Function Calling) como catálogos o reservas.

**Body de ejemplo (JSON):**

```json
{
  "mensaje": "¿Qué habitaciones dobles tienen disponibles del 20 de diciembre al 24 de diciembre?"
}
```

### B. Procesamiento de Voz (Audio a Texto + Asistente)

**URL:** `POST /api/ai/voice`

**Descripción:** Endpoint diseñado para recibir notas de voz de los usuarios. El archivo de audio se envía al modelo `whisper-large-v3-turbo` de Groq para su transcripción exacta a texto y, acto seguido, se inyecta de manera fluida en la lógica del conserje virtual.

**Parámetro Form-Data:**

- `audio`: Archivo binario con la grabación (formatos compatibles comunes como `.webm`, `.mp3`, `.wav` o `.m4a`).

**Ejemplo de prueba rápida usando cURL:**

```bash
curl -X POST http://localhost:8080/api/ai/voice \
  -F "audio=@/ruta/de/tu/audio.webm"
```
