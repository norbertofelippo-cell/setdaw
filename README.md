# SetDaw 0.1

Primera versión funcional de SetDaw: metrónomo manual en tiempo real, Tap Tempo,
compás, subdivisión, acento, volumen, selección de salida cuando el navegador
lo permite, grabación básica de una entrada de audio y captura de eventos MIDI
en navegadores compatibles.

## Probar en PC
1. Extraé el ZIP.
2. Publicá la carpeta en un hosting HTTPS (por ejemplo GitHub Pages) o ejecutá
   un servidor local desde esa carpeta.
3. Abrí `index.html` en Chrome o Edge.
4. Permití el acceso al micrófono para probar grabación.

## Probar en Android
1. Publicá la carpeta en un sitio HTTPS.
2. Abrí el enlace con Chrome.
3. Menú ⋮ > Añadir a pantalla principal / Instalar aplicación.
4. Para grabar, permití el acceso al micrófono.

## Limitaciones de esta versión
- La grabación de audio es una toma estéreo/mono del navegador, no multipista.
- La captura MIDI depende del soporte Web MIDI del navegador/dispositivo.
- La salida de audio seleccionable depende del soporte `setSinkId`; no todos
  los teléfonos Android permiten elegir una salida independiente.
- No usar todavía como click crítico de escenario: probar latencia, cortes,
  interfaz de audio y dispositivo concreto antes de un show.
- Esta versión no incluye todavía edición de pistas, reproducción de sesiones,
  instrumentos virtuales ni plugins VST3.

## Próximas etapas
1. Motor de audio nativo y reloj de transporte robusto.
2. Sesiones multipista y reproducción sincronizada.
3. Grabación MIDI con edición y reproducción.
4. Efectos e instrumentos propios.
5. Empaquetado nativo para Windows y Android.

Licencia: proyecto inicial preparado para desarrollo libre. Las dependencias
futuras se elegirán con licencias compatibles con distribución gratuita.
