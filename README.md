# RHL 360 - App Android

## Cómo compilar el APK

### Opción 1: Android Studio (Recomendado)
1. Instala [Android Studio](https://developer.android.com/studio)
2. Abre la carpeta `RHL360` en Android Studio
3. Espera a que se descarguen las dependencias (automático)
4. Menú: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. El APK estará en: `app/build/outputs/apk/debug/app-debug.apk`

### Opción 2: Línea de comandos (con Android SDK instalado)
```bash
# Configura la variable de entorno
export ANDROID_HOME=/path/to/android/sdk

# Compila el APK de debug
./gradlew assembleDebug

# El APK estará en:
# app/build/outputs/apk/debug/app-debug.apk
```

### Opción 3: Servicio online gratuito
1. Sube esta carpeta (comprimida en ZIP) a [Appetize.io](https://appetize.io) o
2. Usa [PWABuilder.com](https://pwabuilder.com) con la URL del archivo
3. Usa [GoNative.io](https://gonative.io) (pago)

## Instalar el APK en el móvil
1. Activa **"Orígenes desconocidos"** en Ajustes → Seguridad
2. Transfiere el APK al móvil por USB o email
3. Toca el archivo para instalar

## Requisitos técnicos
- Android 5.0 (API 21) o superior
- Pantalla de 4" o mayor
- 10 MB de espacio libre

## Estructura del proyecto
```
RHL360/
├── app/src/main/
│   ├── assets/index.html    ← La aplicación completa
│   ├── java/.../MainActivity.java
│   ├── res/                 ← Iconos y recursos
│   └── AndroidManifest.xml
├── build.gradle
└── settings.gradle
```
