# MENTALIDAD 7 · PRO

App personal (PWA) de mentalidad, emociones, recuperación y entrenamiento.
Interfaz en **GitHub Pages** · Datos en **Google Sheets** (Apps Script) · Notificaciones con **OneSignal** · Salud desde **Apple Watch** con un Atajo de iPhone.

```
index.html     interfaz completa (secciones, animaciones, sincronización sin conexión)
sw.js          caché offline + OneSignal
manifest.json  app instalable
icons/  audio/ (sin cambios)
```

`Code.gs` NO va en GitHub: se pega solo en Apps Script (contiene tu clave).

## Actualizar
1. Apps Script: pega el nuevo `Code.gs`, completa `CLAVE` y `ONESIGNAL_API_KEY`, ejecuta `setup`,
   luego *Implementar > Administrar implementaciones > ✏️ > Nueva versión*.
2. GitHub: sube `index.html`, `sw.js`, `manifest.json` y `README.md`.
3. iPhone: cierra la app por completo y ábrela dos veces. En *Ajustes* debe decir **VERSIÓN 21 PRO**.

## Apple Watch
Recuperación → *Cómo conectarlo*: guía paso a paso para crear el Atajo **M7 Salud**.
