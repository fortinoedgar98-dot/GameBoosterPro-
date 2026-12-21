# Game Booster Pro para Android (v2 - con Shizuku)

Versión mejorada con **3 niveles de optimización** mediante **Shizuku** (sin necesidad de root).

## Niveles incluidos
- **Suave:** Activa No Molestar y cierra procesos en segundo plano permitidos por Android.
- **Rendimiento:** Usa Shizuku para hacer `am force-stop` a apps de usuario en segundo plano y activa `cmd game mode performance`.
- **Máximo:** Además de lo anterior, reduce la resolución interna del juego al **80%** (`cmd game set --downscale 0.8`) para subir FPS en Android 12+.
- **Botón Reset:** Restaura el juego a modo estándar y sin downscale.

## Requisitos en el celular para modo Rendimiento / Máximo
1. Instala **Shizuku** desde Play Store o GitHub.
2. Actívalo usando **Depuración inalámbrica** en Opciones de desarrollador.
3. Abre **Game Booster Pro** y pulsa **Conectar** para darle permiso.

## Cómo compilar el APK (GitHub Actions)
1. Sube todos los archivos de esta carpeta (incluida la carpeta oculta `.github`) a un repositorio en GitHub.
2. Ve a **Actions -> Build Android APK**.
3. Descarga el artefacto `GameBoosterPro-APK` y extrae `app-debug.apk`.
