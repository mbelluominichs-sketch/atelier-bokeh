# Guía de tiendas (verificada en diciembre de 2026)

| Tienda | ¿Sirve? | Qué subir |
|---|---|---|
| **Samsung Galaxy Store** | Sí | APK o AAB |
| **Huawei AppGallery** | Sí (con límite) | APK (recomendado) o AAB |
| **Amazon Appstore** | Casi no | Ver abajo |
| **F-Droid** | Difícil | No se sube binario: compilan desde tu código |

## Samsung Galaxy Store
- Cuenta Samsung → registrarse en **Seller Portal** (seller.samsungapps.com) → pedir estado de vendedor.
- Acepta APK y AAB. Con AAB, Galaxy Store administra la firma. Exige `targetSdk` ≥ 33 y binario de 64 bits (este proyecto usa 34).
- Pide política de privacidad (usá `docs/PRIVACIDAD.md` publicada en GitHub Pages), iconos y capturas de pantalla.
- Puede pedirte datos de empresa (DUNS o documento comercial) según el tipo de vendedor: revisá la cuenta antes de armar la ficha.

## Huawei AppGallery
- Cuenta gratuita en Huawei Developers → **AppGallery Connect → Mis apps → Nueva app** (Android).
- Aceptan APK y AAB. Con APK firmás con tu propia llave; con AAB Huawei guarda la llave de firma.
- Requiere paquete de 64 bits. La app no usa servicios de Google, así que no necesita adaptación a HMS.
- **Límite importante:** los Huawei de China con HarmonyOS NEXT no instalan APK de Android. En el resto del mundo los equipos con EMUI sí.

## Amazon Appstore
- Amazon cerró la tienda para teléfonos y tablets Android (20/08/2025) y su consola indica que ya no se pueden enviar ni actualizar apps para móviles Android. Sigue en Fire TV y tablets Fire.
- Antes de invertir tiempo, confirmá en developer.amazon.com si todavía aceptan apps nuevas para tablets Fire. Los Fire TV nuevos usan Vega OS, que no corre APK.

## F-Droid
- Exige licencia libre (este proyecto: MIT), sin rastreadores ni servicios de Google, y compilación 100 % desde el código fuente.
- Punto débil: `www/vendor/heic2any.min.js` es un archivo ya compilado (contiene libheif). F-Droid desconfía de binarios precompilados; puede que pidan quitarlo o generarlo desde las fuentes.
- Camino: repositorio público con licencia → enviar una solicitud (merge request) al proyecto `fdroiddata` con el archivo de metadatos del app. El proceso lo revisan voluntarios y tarda semanas.
- Alternativa más rápida: repositorios de terceros que distribuyen APK de proyectos libres desde GitHub Releases (por ejemplo IzzyOnDroid), con requisitos propios.

## Para todas
- Capturas de pantalla (tomalas desde el celular con la app), icono 512 px (`store-assets/icono-512.png`), descripción, categoría *Fotografía* y clasificación por edades.
- Declaración de datos: la app **no recopila datos**.
- Guardá la llave de firma `.jks` y sus contraseñas: son imprescindibles para actualizar.
