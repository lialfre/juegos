# Pesca Gacha Venezuela - Proyecto listo para APK Android

Este paquete contiene el código fuente optimizado para pantallas táctiles de teléfonos y la configuración de **Capacitor** para generar el archivo `.apk` instalable.

## Opción 1: Generar el APK gratis en la nube (Sin instalar Android Studio)
1. Crea un repositorio nuevo en **GitHub** (gratuito).
2. Sube todos los archivos de este ZIP (incluyendo la carpeta `.github/workflows/build-apk.yml`).
3. Ve a la pestaña **Actions** de tu repositorio en GitHub, selecciona **Compilar APK Android** y pulsa **Run workflow**.
4. Al terminar (~2 minutos), descarga el artefacto `PescaGachaVenezuela-APK` que contiene el archivo `app-debug.apk` listo para instalar en cualquier Android.

## Opción 2: Compilar localmente en tu PC
1. Ejecuta en la terminal dentro de esta carpeta:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   ```
2. Abre la carpeta `android` con **Android Studio** y selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**, o ejecuta `cd android && ./gradlew assembleDebug`.
3. El APK quedará en `android/app/build/outputs/apk/debug/app-debug.apk`.
