# Atelier Bokeh (Android)

App Android (Capacitor) que envuelve la página web: desenfoque bokeh suave + parámetros de cámara (apertura, velocidad, ISO, lente) sobre tus fotos. Funciona **sin internet**: tipografías y conversor HEIC van incluidos.

```
www/              la app web (index.html, fonts/, vendor/)
android/          proyecto Android (Gradle) listo para compilar
.github/workflows compilación automática en GitHub
docs/             política de privacidad y guía de tiendas
store-assets/     iconos 512 y 1024 px para las fichas
```

## 1. Identificador de la app
El identificador (`appId`) ya está definido como `io.github.mbelluominichs_sketch.atelierbokeh`, derivado de tu usuario de GitHub. Es **definitivo una vez publicado**. Si algún día quisieras otro, hay que cambiarlo en `capacitor.config.json` y en `android/app/build.gradle` (`namespace` y `applicationId`), y mover la carpeta del paquete en `android/app/src/main/java`.

## 2. Obtener el APK sin instalar nada (GitHub Actions)
1. Subí **todo este proyecto** a un repositorio de GitHub (rama `main`).
2. Entrá en **Actions → Compilar Android**. Se ejecuta solo en cada push, o con *Run workflow*.
3. Al terminar (5–10 min), bajá el artefacto **atelier-debug-apk** y probalo en tu Android (permití "instalar apps desconocidas").

## 3. APK/AAB firmados para las tiendas
1. Creá tu llave **una sola vez** y guardala en lugar seguro (si la perdés no podés actualizar la app):
   ```
   keytool -genkeypair -v -keystore atelier.jks -alias atelier -keyalg RSA -keysize 2048 -validity 10000
   base64 -w0 atelier.jks      # en Mac: base64 -i atelier.jks
   ```
2. En GitHub: **Settings → Secrets and variables → Actions** y creá:
   `KEYSTORE_BASE64` (el texto base64), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`atelier`), `KEY_PASSWORD`.
3. Volvé a ejecutar el flujo: aparece el artefacto **atelier-release** con el `.apk` y el `.aab` firmados.

Para cada versión nueva subí `versionCode` (entero, siempre mayor) y `versionName` en `android/app/build.gradle`.

## 4. Compilar en tu PC (opcional)
Requiere Node 20, JDK 17 y Android Studio.
```
npm ci
npx cap sync android
cd android && ./gradlew assembleDebug
```

## Cómo guarda las imágenes
En Android, **GUARDAR COMO** escribe el archivo en la caché de la app y abre el menú *Compartir* del sistema, donde elegís "Guardar en Fotos / Archivos / Drive". No pide permisos de almacenamiento.

Guía de tiendas: `docs/TIENDAS.md`.
