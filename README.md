# Todo List AI Assistant

## Proyecto base

https://github.com/mukhlisakhusanboyeva/Todo-List

## Tecnologías

- **Vue 3.4.31** (Composition API)
- **Vite 5.3.5**
- **Ollama** (para ejecutar el modelo de lenguaje local)

## Modelo utilizado

- **qwen3:1.7b**

## Instalación y ejecución

Para instalar y ejecutar el proyecto, seguir los siguientes pasos:

1. Asegurar que Ollama está instalado en el sistema.
2. Iniciar el servidor de Ollama:
   ```
   ollama serve
   ```
3. Ejecutar el modelo qwen3:1.7b:
   ```
   ollama run qwen3:1.7b
   ```
4. Instalar las dependencias del proyecto:
   ```
   npm install
   ```
5. Iniciar el servidor de desarrollo de Vite:
   ```
   npm run dev
   ```

## Integración mediante fetch y POST

El componente `ChatAI.vue` se comunica con Ollama usando la API local `http://localhost:11434/api/chat`. La integración se realiza mediante `fetch` en el método `POST`, con la siguiente estructura del cuerpo de la petición:

```json
{
  "model": "qwen3:1.7b",
  "messages": [
    { "role": "user", "content": "mensaje del usuario" }
  ],
  "stream": false
}
```

La respuesta se procesa y se añade al historial de mensajes como un mensaje del asistente (`role: "assistant"`). Los mensajes se mantienen en una lista de objetos `{ role, content }`.

## Estructura de archivos

### ChatAI.vue

El componente `src/components/ChatAI.vue` implementa la interfaz de chat con Ollama. Características principales:

- **Entradas y salida de mensajes**: un campo de texto para escribir mensajes y un botón "Enviar".
- **Historial de mensajes**: se guardan los mensajes del usuario y del asistente en un array `messages`, persistidos en `localStorage` bajo la clave `chatHistory`.
- **Indicador de escritura**: mientras la petición al servidor está en curso, el botón muestra "⏳" y se deshabilita el campo de entrada.
- **Botón para limpiar**: el botón "✖" en el encabezado del chat restablece el historial y elimina los datos guardados en `localStorage`.
- **Manejo de errores**: si la petición falla (por ejemplo, Ollama no está en ejecución), el mensaje de error se añade al historial como un mensaje del asistente con el texto correspondiente.
- **Envío con Enter**: presionar Enter envía el mensaje (Shift+Enter podría usarse para salto de línea si se quisiera).
- El historial se restaura al recargar la página si existía un valor guardado en `localStorage`.

### App.vue

Contiene la lógica de la aplicación de lista de tareas (crear tareas, completar, eliminar) y la integración del componente `ChatAI`, que se renderiza debajo de la sección de la lista de tareas. Las funciones de tareas no se modificaron.

### style.css

Archivo de estilos globales. Se agregaron los estilos del chat (`.chat-container`, `.chat-header`, `.chat-messages`, `.message`, `.user-msg`, `.assistant-msg`, `.loading-msg`, `.loading-dots`, `.chat-input`, `.chat-input-field`, `.chat-submit-btn`) usando las variables CSS existentes del diseño original (`--primary`, `--dark`, `--grey`, `--shadow`, etc.) para mantener la coherencia visual.

## Mejoras visuales y responsive

- Las burbujas de mensaje del usuario y del asistente tienen colores diferenciados (usuario usa `--primary`; asistente usa un fondo gris claro) y alineación a la derecha/izquierda respectivamente.
- El historial de mensajes se muestra en un área con scroll.
- En pantallas móviles (máximo 600px), el contenedor del chat se reduce, el encabezado se apila, el campo de entrada y el botón se apilan verticalmente, y se ajustan los márgenes y paddings.
- Se respeta el diseño original del proyecto (usos de variables CSS, sombras, bordes redondeados).

## Dificultades encontradas y soluciones

- **Dificultad: El archivo ChatAI.vue se sobrescribió accidentalmente** al escribir el componente en dos pasos. *Solución*: se reescribió el archivo completo con el bloque `<script setup>` unificado junto con template y estilos.
- **Dificultad: npm no disponible en el entorno de análisis** para verificar el build. *Solución*: se realizó una revisión manual del código para asegurar la corrección sintáctica.

## ODS 8: Trabajo decente y crecimiento económico

Este proyecto, al integrar un asistente de IA local mediante Ollama y el modelo qwen3:1.7b, ilustra varios ejes del ODS 8:

- **IA local y soberanía tecnológica**: la IA se ejecuta localmente (http://localhost:11434/api/chat) sin depender de servicios en la nube, lo que permite el control total sobre los datos y la infraestructura. Esto favorece la soberanía tecnológica al no enviar información sensible a proveedores externos.
- **Competencias laborales**: el desarrollo de una interfaz que interactúa con un modelo de lenguaje local requiere conocimientos en Vue 3, consumo de APIs REST, manejo de estado (ref, watch) y diseño responsive, habilidades demandadas en el entorno laboral actual.

## Instrucciones de uso

1. Ejecutar `ollama serve` y `ollama run qwen3:1.7b` para el modelo de IA.
2. Ejecutar `npm install` y luego `npm run dev` para iniciar la aplicación.
3. Usar la barra de entrada del chat para enviar mensajes con Enter.
4. Usar el botón "Enviar" para enviar el mensaje escrito.
5. Usar el botón "✖" para limpiar el historial de conversación.
6. La conversación persiste en el navegador (localStorage).

## Requisitos del sistema

- Navegador moderno con JavaScript y soporte para módulos ES.
- Node.js y npm (versión que soporte scripts `dev`, `build`, `preview`).
- Ollama instalado y en ejecución (servidor y modelo qwen3:1.7b).
- El servidor de Ollama debe estar accesible en http://localhost:11434.
- Espacio en disco suficiente para las dependencias y el modelo.
