# Escáner de exámenes

Herramienta web tipo Plickers: cada alumno tiene una tarjeta impresa con un código. La levanta con la letra de su respuesta (A, B, C o D) hacia arriba, el celular del maestro la escanea con la cámara y las respuestas se exportan a Excel.

## Abrirla

Con GitHub Pages activado: `https://luisedus.github.io/escaner_examen/`

La cámara en vivo necesita https. Si se abre el archivo directo, se puede usar el botón **Tomar foto**.

## Uso

1. **Grupo**: pega la lista o sube un Excel/CSV (número en la columna A, nombre en la B).
2. **Tarjetas**: imprime una tarjeta por alumno. El número de lista es el número de la tarjeta.
3. **Examen**: número de preguntas y respuesta correcta de cada una.
4. **Escanear**: recorre el salón con la cámara. Cada lectura se guarda por alumno y pregunta.
5. **Resultados**: calificación de 0 a 10 y descarga en Excel (hojas "Resultados" y "Por pregunta").

Los datos se guardan en el navegador del dispositivo. Descarga el Excel al terminar cada examen.

## Tecnología

Un solo `index.html` sin servidor ni dependencias externas:

- [js-aruco2](https://github.com/damianofalcioni/js-aruco2) (MIT): detección de marcadores ArUco, diccionario ARUCO_MIP_36h12 (IDs 1–249).
- [SheetJS](https://sheetjs.com) (Apache 2.0): lectura de listas y exportación a Excel.
- La respuesta se obtiene de la orientación del marcador: el lado que queda arriba es la letra elegida.
