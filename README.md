# Otra app que agarra la cámara Android → PC!

Recomiendo usar la ip local en vez de usb.
Si sienten que existe una latencia grande al momento de transmitir: pausa-esperar-activa!

Compilación y api ocupadas:

- Android: Gradle 8.5, JDK 17 y Android SDK 34.
- PC: Node.js/npm y Electron 28; electron-builder 24.13.3 para generar el portable.
- Cámara virtual Windows: Visual Studio Build Tools 18/MSVC y Windows SDK para compilar el controlador DirectShow.
-  Pruebas e instalación: FFmpeg y ADB 37.0.1. Instalé el APK debug en tu Motorola por USB.
- Publicación: Git y GitHub CLI para subir el commit y crear el release 1.0.1.

APIs y tecnologías utilizadas
- En Android: CameraX/Camera2 para la cámara, MediaCodec para codificar H.264, servicios foreground y notificaciones de Android
-  Entre el celular y el PC: HTTP local, especialmente POST /stream-h264 y GET /status.
-  En el PC: Electron IPC, Node.js, FFmpeg/libx264 para decodificar y grabar MP4, y JPEG-JS para los cuadros del visor.
-  Para la cámara virtual: DirectShow/COM y APIs Win32 de memoria compartida y registro de DLL.
-  No se usaron APIs de nube ni servicios externos para transmitir el video; el flujo entre el teléfono y el PC es local.


 -------------------------- Explicación IA ------------------------------------------------

## JyroCam: celular Android → PC Windows

**Aplicación vigente:** `CamStreamApp/` (Android, nombre visible JyroCam) transmite H.264 a `CamStreamDesktop/` (Electron, nombre visible JyroCam). La aplicación de PC recibe el vídeo en el puerto 8080, lo muestra y puede enviarlo por NDI o a la cámara virtual DirectShow **JyroCam**. Si vas a modificar o ejecutar el proyecto, comienza por esas dos carpetas y consulta `AGENTS.md`.

`server.js`, `phone.html` y `viewer.html` en la raíz son un prototipo anterior basado en el navegador; no son el servidor ni el visor usados por la app Android vigente. No ejecutes `server.js` junto con CamStream Desktop: ambos utilizan el puerto 8080.

## Versión verificada

**JyroCam — Windows 1.0.5 / Android 1.0.6**

Descargas:
- Windows x64: [JyroCam-Portable-1.0.5.exe](https://github.com/jyrocchi/video-app/releases/download/v1.0.5/JyroCam-Portable-1.0.5.exe)
- Android 7.0+: [JyroCam-1.0.6.apk](https://github.com/jyrocchi/video-app/releases/download/v1.0.6/JyroCam-1.0.6.apk) (ID `com.anomaly.camstream.debug`, versionCode 7, versionName `1.0.6-debug`)
- Integridad SHA256: [checksums-1.0.5.sha256](https://github.com/jyrocchi/video-app/releases/download/v1.0.5/checksums-1.0.5.sha256) (incluye ambos archivos)

## Uso

### Instalación rápida (solo Wi-Fi local)

| Plataforma | Qué descargar | Pasos |
|------------|---------------|-------|
| **Android** (7.0+) | [`JyroCam-1.0.6.apk`](https://github.com/jyrocchi/video-app/releases/download/v1.0.6/JyroCam-1.0.6.apk) | 1. Activa *Fuentes desconocidas* / *Instalar apps desconocidas*.<br>2. Abre el APK e instala.<br>3. Concede permiso de **Cámara** y (Android 13+) **Notificaciones**. |
| **Windows** (x64) | [`JyroCam-Portable-1.0.5.exe`](https://github.com/jyrocchi/video-app/releases/download/v1.0.5/JyroCam-Portable-1.0.5.exe) | 1. Ejecuta el portable (sin instalación).<br>2. Pulsa **Instalar / Actualizar cámara virtual** (requiere admin).<br>3. La app muestra tu **IPv4 local** (p. ej. `192.168.1.42`). |

### Conexión (solo Wi-Fi, mismo router / AP)

1. **Conecta los dos dispositivos a la misma red Wi-Fi** (misma SSID, sin aislamiento de cliente / *AP isolation* desactivado).
2. En Windows abre JyroCam → copia la **IPv4 local** que muestra (p. ej. `192.168.1.42`).
3. En Android abre JyroCam → en **“Ipv4 Local PC”** pega esa IP (solo números y puntos).  
   Se construye automáticamente `http://<IP>:8080`.
4. Elige **Resolución / FPS** (720p30 / 720p60 / 1080p30) y cámara (trasera / frontal).
5. Pulsa **Iniciar transmisión**.
6. En Windows verás el vídeo en la ventana de JyroCam y la cámara virtual **“JyroCam”** aparecerá en cualquier app de videollamada / streaming.

### Notas clave
- **Puerto fijo 8080** — asegúrate de que el firewall de Windows lo permite en red privada.
- **Una sola instancia** del servidor en el PC a la vez.
- **Enfocar**: en Android toca el botón **Enfocar** (esquina inferior derecha) para auto-enfoque al centro.
- **Rotación automática**: activa **Rot. auto** para que el sensor gire la imagen mientras transmites.
- No se usa Internet; todo el tráfico queda en tu LAN.

## Desarrollar y generar aplicaciones

Requisitos: Node.js/npm, JDK 17 y Android SDK 36. Se incluye el wrapper Gradle 8.13 con checksum fijado; Android usa AGP 8.13.2, Kotlin 2.2.21 y CameraX 1.6.2. El APK conserva minSdk 24 y targetSdk 34.

```powershell
# Desde CamStreamDesktop/
npm ci
npm test
npm start
virtual-cam/build.bat
npm run pack     # dist/win-unpacked/JyroCam.exe
npm run build    # ejecutable portable en dist/

# Desde CamStreamApp/
.\gradlew.bat :app:assembleDebug
# app/build/outputs/apk/debug/app-debug.apk
```

`dist/`, `app/build/` y los APK ignorados por Git son **artefactos locales**, no la fuente de verdad. Un ejecutable antiguo en `dist/` puede tener código distinto del último commit: recompila o descarga los binarios asociados al tag del [release](https://github.com/jyrocchi/video-app/releases) antes de probar cambios.

## Dónde modificar

- `CamStreamApp/app/src/main/java/com/anomaly/camstream/StreamService.kt`: captura CameraX, resolución y FPS.
- `H264Encoder.kt` y `FrameUploader.kt` en ese mismo directorio: codificación y transmisión H.264 persistente (`POST /stream-h264`).
- `CamStreamDesktop/main.js` y `h264-decoder.js`: servidor, FFmpeg, salidas de vídeo y métricas.
- `CamStreamDesktop/viewer.html`, `preload.js`, `styles.css`: interfaz Electron e IPC.
- `CamStreamDesktop/virtual-cam/` y `virtual-cam-writer.js`: filtro DirectShow y memoria compartida.

El ADR y el índice persistente de Codebase Memory (`video-app`) conservan diagnóstico/mediciones; Serena tiene memorias reutilizables en `.serena/memories/`, versionadas junto con el proyecto. Sigue el código y los commits como fuente de verdad para la implementación.