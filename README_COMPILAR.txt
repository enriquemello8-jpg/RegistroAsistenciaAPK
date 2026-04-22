PROYECTO ANDROID LISTO PARA COMPILAR APK
=======================================

Nombre de la app:
Registro Asistencia

Qué contiene:
- Tu HTML cargado dentro de app/src/main/assets/index.html
- WebView configurado con JavaScript, DOM Storage e IndexedDB
- Guardado local dentro de la app en Android
- Proyecto listo para abrir en Android Studio

Cómo compilar la APK:
1. Descomprime este ZIP.
2. Abre Android Studio.
3. Elige "Open" y selecciona la carpeta RegistroAsistenciaAPK.
4. Espera a que Gradle sincronice.
5. Ve a:
   Build > Build Bundle(s) / APK(s) > Build APK(s)
6. Android Studio generará la APK.

Dónde suele quedar la APK:
app/build/outputs/apk/debug/app-debug.apk

Notas:
- No incluí local.properties porque se crea en tu PC automáticamente.
- Si Android Studio te pide actualizar Gradle o SDK, puedes aceptar.
- El HTML original fue convertido a una app WebView sin cambiar su lógica principal.

Paquete Android:
com.enriquemello.registroasistencia
