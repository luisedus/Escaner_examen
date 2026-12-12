# Escáner de exámenes

Herramienta web tipo Plickers: cada alumno tiene una tarjeta impresa con un código. La levanta con la letra de su respuesta (A, B, C o D) hacia arriba, el celular del maestro la escanea con la cámara y las respuestas se exportan a Excel.

## Abrirla

Con GitHub Pages activado: `https://luisedus.github.io/escaner_examen/`

La cámara en vivo necesita https. Si se abre el archivo directo, se puede usar el botón **Tomar foto**.

## Uso

1. **Grupo**: pega la lista o sube un Excel/CSV (número en la columna A, nombre en la B).
2. **Tarjetas**: imprime una tarjeta por alumno. El número de lista es el número de la tarjeta.
3. **Examen**: número de preguntas, texto, opciones y respuesta correcta. También puedes **generar preguntas con IA**: escribe el tema, el nivel y la dificultad, elige las que te gusten, edítalas y agrégalas.
4. **Escanear**: recorre el salón con la cámara. Cada lectura se guarda por alumno y pregunta.
5. **Resultados**: calificación de 0 a 10 y descarga en Excel (hojas "Resultados" y "Por pregunta").

Los datos se guardan en el navegador del dispositivo. Descarga el Excel al terminar cada examen.

## Preguntas con IA

En **Examen → Generar preguntas con IA → Configurar IA** pega una llave de API:

- **Google Gemini** (tiene plan gratuito): crea la llave en aistudio.google.com → "Get API key".
- **DeepSeek** (de pago, barato): platform.deepseek.com.

La llave se guarda solo en ese dispositivo y la app consulta qué modelos tiene disponibles. Generar preguntas necesita internet; todo lo demás funciona sin conexión.

## Instalar como app (PWA)

- **Android / Chrome**: botón **Instalar app** arriba a la derecha, o menú ⋮ → "Instalar app".
- **iPhone / Safari**: Compartir → "Agregar a pantalla de inicio".

Una vez abierta, funciona sin internet. Al subir cambios, sube también el número de `VERSION` en `sw.js` para que los dispositivos descarguen la nueva versión.

## Tecnología

`index.html` (toda la app), `sw.js` (service worker offline), `manifest.webmanifest` e `icons/`. Sin servidor:

- [js-aruco2](https://github.com/damianofalcioni/js-aruco2) (MIT): detección de marcadores ArUco, diccionario ARUCO_MIP_36h12 (IDs 1–249).
- [SheetJS](https://sheetjs.com) (Apache 2.0): lectura de listas y exportación a Excel.
- La respuesta se obtiene de la orientación del marcador: el lado que queda arriba es la letra elegida.
