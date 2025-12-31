# Deploy en Replit

Instrucciones rápidas para hospedar este bot en Replit:

1. Crea un nuevo Repl (Python) y sube estos archivos.
2. En Replit, ve a la sección "Secrets" (o Environment Variables) y añade la clave `DISCORD_TOKEN` con el token de tu bot.
   - No subas ni pegues el token en el código fuente.
3. El archivo `.replit` ya está configurado para ejecutar `main.py`.
4. Asegúrate de que `requirements.txt` incluya las dependencias (ya se añadió `Flask` y `python-dotenv`). Replit instalará las dependencias automáticamente.
5. Pulsa Run. El servidor Flask sirve una ruta en `/` para mantener el repl despierto (útil junto con uptime monitors).

Notas:
- Para desarrollo local puedes copiar `.env.template` a `.env` y añadir `DISCORD_TOKEN=tu_token`.
- Nunca comites tu token ni lo compartas públicamente.

## Nota sobre Netlify y hosting del bot

Has pedido migrar a Netlify: Netlify es ideal para sitios estáticos y serverless (Netlify Functions), pero NO puede ejecutar procesos de larga duración como un bot de Discord que mantiene una conexión WebSocket persistente.

Opciones recomendadas:

- Alojar el bot en una plataforma que soporte procesos persistentes (Railway, Render, Fly.io, Heroku, un VPS, o correr en un contenedor en un servicio de cloud), y usar Netlify solamente para una página de estado/landing.
- Si quieres mantener todo en Netlify, sólo es viable exponer una página estática aquí; el bot deberá estar alojado en otro lado y Netlify puede servir una página que muestre el estado (p. ej. hacen ping a la ruta `/` del host del bot).

He añadido una pequeña página estática `public/index.html` y `netlify.toml` para que puedas desplegar un status site en Netlify rápidamente.

Dime si quieres que también prepare instrucciones para desplegar el bot en una de las plataformas persistentes (puedo generar un Dockerfile optimizado, o pasos para Render/Heroku/Fly). Si prefieres que el bot quede alojado en otro servicio, indícame cuál y lo preparo.

## Deploy en Render

Si prefieres desplegar directamente en Render, hay un `Dockerfile` en la raíz listo para construir la imagen y ejecutar `main.py`. He añadido `render.md` con pasos detallados.

Resumen mínimo para Render:

1. Conecta tu repo a Render y crea un "Web Service" desde Dockerfile.
2. Añade la Environment Variable `DISCORD_TOKEN` en Settings.
3. Configura la health check path a `/`.
4. Despliega y mira los logs.

Si quieres, intento construir la imagen localmente y validar la construcción aquí (o te doy los comandos para hacerlo localmente).
# tulio-albeiro
# tulio-albeiro
