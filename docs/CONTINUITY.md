# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream al iniciar: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Documentación inicial creada en `docs/`.
- No se ha cambiado código de la aplicación.
- No se ha verificado una compilación ni se ha descargado una APK.

## Objetivo inmediato
Completar el diagnóstico del comportamiento de `ActivityOptions.makeScaleUpAnimation` en Android 16/XOS antes de modificar código. Después diseñar una alternativa visual de regreso que sea compatible con una APK launcher convencional.

## Hechos confirmados
- `HomeIcon.kt` reporta los límites del icono.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; guarda `LayoutCoordinates` mediante `onPlaced` y consulta `boundsInWindow()`.
- `MainActivity.kt` convierte esos límites a `android.graphics.Rect` y crea `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`.
- La API oficial define startX/startY relativos a la vista de origen. La implementación AOSP suma la posición de la vista en pantalla. Falta comprobar el alineamiento exacto en el dispositivo.
- El lanzamiento se realiza mediante `LauncherApps.startMainActivity`.
- El tema principal tiene fondo transparente y `windowIsTranslucent=false`.
- El regreso actual anima la capa completa de Home (escala 1.15→1.0 y alfa 0→1).
- Ajustes `openCloseAnimation` y `resumeAnimation` existen.
- AOSP exige un permiso de nivel firma/privilegiado/Recents para registrar animaciones remotas; no es una base viable para una APK launcher normal.
- SDK configurado: compile/target 37, min 31; JVM 17.
- CI incluye build debug, unit tests y lint; la consulta de Actions no devolvió runs para los commits documentales.

## Pendientes
1. Analizar insets y coordenadas en la ventana real de Android 16/XOS.
2. Revisar si XOS respeta `ActivityOptions.makeScaleUpAnimation` al iniciar apps por `LauncherApps`.
3. Evaluar opciones públicas de lanzamiento (scale-up, clip reveal, custom animation) como pruebas comparativas, no como soluciones ya verificadas.
4. Definir una animación de regreso honesta y visualmente agradable sin control remoto de la ventana externa.
5. Obtener un run CI real y revisar resultados/artifacts.
6. Probar APK en Infinix X6886.
7. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Auditoría de arquitectura y restricciones de API ampliada. Ningún archivo Kotlin/XML/Gradle de la aplicación ha sido modificado.
