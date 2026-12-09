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
- Añadidos los seis documentos de contexto, arquitectura, decisiones, continuidad, registro y problemas conocidos.
- Modificado `build.gradle.kts`: plugin Compose Kotlin 2.4.21 → 2.5.0.
- No se modificaron fuentes Kotlin, XML, manifest ni recursos de la aplicación.

### Investigación de arquitectura
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, `SettingsState.kt`, `PreferenceScreens.kt`, `AndroidManifest.xml`, `themes.xml`, `app/build.gradle.kts`, `build.gradle.kts`, `ci.yml` y `release.yml`.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; almacena `LayoutCoordinates` con `onPlaced` y devuelve `boundsInWindow()`.
- Apertura: `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`; el lanzamiento se realiza mediante `LauncherApps.startMainActivity`.
- Regreso: evento de ciclo de vida y animación Compose de escala/alfa aplicada a la capa completa de Home.
- AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; Launcher3 condiciona el registro a disponer del permiso. No es una solución general para launcher de terceros.

### CI y corrección de configuración
- Primera ejecución: https://github.com/sylphie07/ZFL-Launcher/actions/runs/48234637269 — falló al resolver el plugin Compose 2.4.21 durante la configuración.
- Kotlin Compose 2.4.21 sí está publicado; el log no demuestra que el artefacto no exista.
- Se actualizó a 2.5.0 para alinear con AGP 9.4.1 y Gradle 9.8.1.
- Segunda ejecución: https://github.com/sylphie07/ZFL-Launcher/actions/runs/48235190430 — éxito en build debug, unit tests y lint; subió artifact debug de 18,197,795 bytes.
- SHA-256 del artifact debug: `722e4872baeb99a8686f4a789859c3a0851ee12bb526959db0b48609941013d5`.

### Primer test del usuario en dispositivo — reporte, no diagnóstico
- Dispositivo: Infinix X6886, Android 16/XOS.
- El usuario reportó que ZFL se detuvo inesperadamente (captura de Android muestra el diálogo “ZFL Launcher se ha detenido”).
- Reportó una caída muy marcada del rendimiento mientras ZFL está activo; al cerrar la aplicación, el teléfono recupera su fluidez inmediatamente.
- El usuario indicó que la versión original del repositorio funcionaba al 100% de rendimiento. No se registraron mediciones comparables ni se especificó si la versión original probada era una build release.
- Se comparó `main...sylphra-development` mediante GitHub: 17 commits ahead, 0 behind. Solo hay diferencias en `build.gradle.kts` y `docs/`; no hay diferencias en archivos de código de aplicación.
- `app/build.gradle.kts` confirma que debug está debuggable y sin minificación/reducción de recursos; release desactiva debug y activa R8/minificación y reducción de recursos.
- El workflow CI solo ejecuta `:app:assembleDebug`. Por ello, el APK probado no permite una comparación justa con una eventual APK release original.
- Hipótesis prioritaria: comprobar release antes de atribuir el problema a efectos Compose, GPU/Mali o cambios de código. No se identifica causa raíz todavía.

### Estado de cambios y verificación
- Aplicado: corrección de versión del plugin Compose.
- Verificado: build debug, pruebas unitarias y lint por CI.
- Verificado: comparación de archivos entre main y la rama de desarrollo; ningún archivo fuente de la app fue alterado.
- Reportado por el usuario: cierre inesperado y pérdida temporal de fluidez en el dispositivo.
- No verificado: rendimiento de una APK release de esta rama, causa del crash, consumo real de RAM/GPU y diferencia objetiva frente a la versión original.

### Próximos pasos
1. Añadir o ejecutar un job CI para generar APK release sin cambiar el código de la app.
2. Comparar release con el comportamiento de la versión original en el mismo dispositivo.
3. Si persiste el fallo, recopilar logcat/bug report y métricas de memoria/GPU.
4. No modificar animaciones, blur ni capas gráficas sin evidencia.
5. Mantener el trabajo en `sylphra-development`; no tocar `main`.
