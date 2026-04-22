COMPILAR EL APK AUTOMÁTICAMENTE CON GITHUB
=========================================

Este proyecto incluye un workflow para compilar la APK solo subiéndolo a GitHub.

Pasos:
1. Crear un repositorio nuevo en GitHub.
2. Subir todo el contenido de esta carpeta.
3. Ir a la pestaña "Actions".
4. Ejecutar el workflow "Build Android APK".
5. Al terminar, descargar el artefacto "app-debug-apk".

Archivo esperado:
app/build/outputs/apk/debug/app-debug.apk

Notas:
- Es una APK DEBUG, sirve para instalar y probar.
- Si quieres una APK RELEASE firmada, hay que agregar un keystore.
