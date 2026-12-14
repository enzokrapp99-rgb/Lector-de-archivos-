# Lector de documentos → Tracker COMEX

Aplicación web estática para leer facturas, BL, AWB, CRT, despachos y notas escritas a mano con la API de Gemini y copiar las filas directo a las hojas `OC_SAP` y `Embarques` o descargarlas en Excel.

## Publicar en GitHub Pages

1. Creá un repositorio público en GitHub (ej. `lector-tracker`).
2. Subí `index.html` (no subas el `.zip` sin descomprimir).
3. Andá a **Settings → Pages**, elegí Branch `main` / carpeta `/ (root)` y guardá.
4. Abrí el enlace generado (`https://tu-usuario.github.io/lector-tracker/`).

## Configurar la API key

1. Generá una clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey).
2. Pegala en el campo **API key de Google AI Studio** dentro de la página y tocá **Probar clave**.
3. La clave se guarda únicamente en tu navegador (`localStorage`) y nunca se sube al repositorio.
