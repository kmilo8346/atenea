# Atenea

Entrevista técnica por voz en español. Cambia el puesto y los temas antes de iniciar. Atenea hace preguntas de seguimiento y al finalizar evalúa cada tema.

## Ejecutar

Requiere Node.js 22+ y una API key de OpenAI. Crea un archivo `.env` con `OPENAI_API_KEY=tu_clave` y ejecuta:

```sh
node --env-file=.env server.mjs
```

Abre http://localhost:3000. El servidor sirve la web y negocia WebRTC con OpenAI. El audio circula directamente entre el navegador y OpenAI. El navegador conserva la transcripción en memoria y la envía al servidor para evaluar al finalizar. El prototipo está pensado para uso local.
