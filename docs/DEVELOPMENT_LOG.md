# Registro cronológico de desarrollo

## 2026-12-09 — Inicio y auditoría de Sylphra Launcher

### Inspección inicial
- Repositorio: `sylphie07/ZFL-Launcher`.
- Rama predeterminada: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Fork público del upstream `nihmadev/ZFL-Launcher`.
- Licencia declarada: GPL-3.0.
- No existía carpeta documental `docs/` en el árbol inicial.

### Cambios aplicados
- Creada la rama `sylphra-development` desde el commit base.
- Añadidos `docs/CONTEXT.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `KNOWN_ISSUES.md`, `DEVELOPMENT_LOG.md` y `CONTINUITY.md`.
- Actualizada la documentación tras la inspección de build, CI, tema y límites de ventana.
- Añadida investigación sobre las restricciones de las animaciones remotas del sistema.

### Investigación realizada
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, `SettingsState.kt`, `PreferenceScreens.kt`, `AndroidManifest.xml`, `themes.xml`, `app/build.gradle.kts`, `build.gradle.kts`, `ci.yml` y `release.yml`.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; almacena `LayoutCoordinates` con `onPlaced` y devuelve `boundsInWindow()`.
- Apertura: `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`; la API define las coordenadas relativas al View de origen. La implementación AOSP añade la posición de ese View en pantalla.
- Regreso: evento de ciclo de vida y animación Compose de escala/alfa aplicada a la capa completa de Home.
- Tema principal: fondo transparente, `windowShowWallpaper=true`, `windowIsTranslucent=false`.
- Configuración: compile/target SDK 37, min SDK 31, JVM 17.
- CI configurada para build debug, pruebas JVM y lint; release solo desde `main`.
- AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; Launcher3 condiciona el registro a disponer del permiso. No es una solución general para launcher de terceros.

### Fuentes técnicas consultadas
- Android ActivityOptions: https://developer.android.com/reference/android/app/ActivityOptions#makeScaleUpAnimation(android.view.View,int,int,int,int)
- AOSP ActivityOptions: https://android.googlesource.com/platform/frameworks/base/+/e277433/core/java/android/app/ActivityOptions.java
- Permisos Android: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- ActivityTaskManager: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Launcher3 Quickstep: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java

### CI y pruebas
- Consultada la lista de ejecuciones de Actions para la rama y los commits documentales: no se encontraron ejecuciones.
- No se ejecutó compilación local ni CI manual.
- No se declara éxito de build, tests o lint.

### Errores y limitaciones de herramientas
- La consulta de algunos nombres de archivos asumidos devolvió 404; se recuperó la ubicación real de `WindowBounds` mediante el árbol del repositorio y la inspección de `AppLibrary.kt`.
- No hay acceso a una sesión Android/XOS para observar la transición en tiempo real.
- No se dispone en la sesión de una acción conectada para disparar manualmente `workflow_dispatch`; el workflow ya incluye esa opción.

### Cambios de aplicación
- Ningún cambio Kotlin, XML, Gradle o manifest aplicado.

### Próximos pasos
1. Definir una prueba comparativa de opciones de lanzamiento que el usuario pueda evaluar en XOS.
2. Comprobar coordenadas/insets reales antes de tocar la geometría.
3. Implementar solo el mecanismo validado y mantener una alternativa de fallback.
4. Obtener un run CI real y revisar sus artifacts/reportes.
