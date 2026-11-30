# Atenea

Atenea es un prototipo local de entrevista técnica por voz en español. El candidato configura el puesto y los temas al inicio de cada entrevista. Atenea plantea un escenario práctico, hace una pregunta a la vez y adapta sus repreguntas a las respuestas. Al finalizar, genera una evaluación por tema con evidencia de la conversación.

El ejemplo inicial es Backend Developer con idempotencia, arquitectura orientada a eventos, retries y rate limits. La escala actual va de 1 (básico) a 3 (razonamiento sobre casos límite), con «evidencia insuficiente» cuando la conversación no permite asignar un nivel.

## Arquitectura actual

- `index.html` contiene la interfaz y la lógica WebRTC. Conserva la transcripción en memoria durante la entrevista.
- `server.mjs` sirve la página y expone `POST /api/call` y `POST /api/result`. Usa Node.js sin dependencias externas.
- Al iniciar, el navegador envía su oferta SDP, el puesto y los temas a `/api/call`. El servidor negocia la llamada con OpenAI Realtime usando la clave privada y devuelve la respuesta SDP. El audio viaja directamente entre el navegador y OpenAI por WebRTC.
- Al finalizar, el navegador envía el puesto, los temas y la transcripción a `/api/result`. El servidor usa la Responses API para producir el informe en texto.
- El diseño previo consideró React, NestJS, persistencia y un token temporal en el navegador. La implementación actual usa una sola página HTML, un servidor Node y negociación de la llamada desde el servidor.

## Desarrollo

1. Usa Node.js 22+ y crea un archivo `.env` local con `OPENAI_API_KEY`. Mantén la clave fuera del repositorio.
2. Ejecuta `node --env-file=.env server.mjs` y abre `http://localhost:3000`.
3. Mantén el MVP local y sencillo. Incorpora dependencias o persistencia cuando una tarea concreta las necesite.

La sintaxis se verificó. Queda pendiente probar una llamada completa porque el entorno original bloqueaba la apertura del puerto. La primera prueba manual debe cubrir el micrófono, la primera pregunta, una repregunta y la evaluación al finalizar.
