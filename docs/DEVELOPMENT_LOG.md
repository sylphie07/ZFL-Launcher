# Registro cronológico de desarrollo

## 2026-12-09 — Inicio y auditoría de Sylphra Launcher

### Inspección inicial
- Repositorio: `sylphie07/ZFL-Launcher`.
- Rama predeterminada: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Fork público del upstream `nihmadev/ZFL-Launcher`.
- Licencia declarada: GPL-3.0.
- Rama de trabajo: `sylphra-development`; HEAD al inicio de esta revisión: `67ab4e3a18e29cb130160407c4c5d232a093ace5`.

### Cambios y análisis previos
- Creada la rama `sylphra-development` desde el commit base.
- Añadidos seis documentos de continuidad y arquitectura en `docs/`.
- Modificado `build.gradle.kts`: plugin Compose Kotlin 2.4.21 → 2.5.0.
- CI run `48235190430` validó build debug, unit tests y lint.
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, ajustes, manifest, tema y workflows.
- Apertura: `ActivityOptions.makeScaleUpAnimation`; regreso: animación Compose de escala/alfa aplicada a Home.
- AOSP limita las animaciones remotas de cierre a apps con permiso privilegiado.

### Primer test del usuario en dispositivo — reporte, no diagnóstico
- Dispositivo: Infinix X6886, Android 16/XOS.
- El usuario reportó cierre inesperado de ZFL y caída marcada de fluidez mientras estaba activo; al cerrar ZFL, el teléfono recupera fluidez inmediatamente.
- El usuario indicó que la versión original del repositorio rendía al 100%; no se documentó si la build original era debug o release.
- El APK inicialmente probado era debug, sin minificación/reducción de recursos.
- Causa del cierre y consumo no identificada. No hay logcat ni métricas de profiler.

### Compilación release para comparación
- `.github/workflows/ci.yml` actualizado para construir debug y release, ejecutar unit tests/lint y subir artifacts.
- Commit de workflow: `085df8d06d59e596b0c39df3f357eed5c8f1f1cb`.
- CI run `48239044786`: conclusión `success`; build debug, build release, unit tests y lint completados.
- Artifact release: 1,897,534 bytes; SHA-256 `d911757e53300dea1d3a5892cd9ba2f9d3c1bc8919c73d27588fe410b95e30c2`; expiración 2026-12-23.
- Artifact debug: 18,197,781 bytes; SHA-256 `ad74778ca62d06c0a98f101aa1d1cddc818800f76915753e8997f4ff5da4377c`; expiración 2026-12-23.
- La firma release usa fallback de firma debug si no se configura `ZFL_KEYSTORE_FILE`; artifact solo para pruebas.

### Resultado release — reporte confirmado del usuario
- El usuario instaló el APK release del run `48239044786`.
- Confirmó que persisten los tres síntomas: (1) ZFL se cierra inesperadamente, (2) el teléfono pierde fluidez mientras ZFL está activo y (3) recupera fluidez inmediatamente al cerrar ZFL.
- La hipótesis de que el problema fuera únicamente la variante debug queda descartada como explicación suficiente.
- No se ha recibido logcat, bug report, stack trace ni medición de rendimiento.

### Auditoría comparativa y de renderizado
- Comparación GitHub `main...sylphra-development`: rama 20 commits ahead y 0 behind.
- Archivos diferentes respecto a `main`: `.github/workflows/ci.yml`, `build.gradle.kts` y seis documentos bajo `docs/`.
- No hay diferencias en código Kotlin, recursos ni manifest de la aplicación respecto a la base.
- La diferencia funcional de configuración es el plugin Compose Kotlin 2.4.21 → 2.5.0. Es una variable a aislar; no se ha probado que sea la causa.
- Revisados `HomeScreen.kt`, `HomeBlur.kt`, `Glass.kt`, `WallpaperBlur.kt`, `LiquidGlassShader.kt` y `MainActivity.kt`.
- `HomeScreen.kt` mantiene una copia en `GraphicsLayer` para blur de overlays; se dibuja al abrir overlay cuando `homeBlur` está activo.
- `WallpaperBlur.kt` carga bitmaps de wallpaper reducidos y aplica box blur en `Dispatchers.Default`.
- `MainActivity.kt` activa seguimiento del sensor de inclinación solo bajo condiciones de Liquid Glass, ajuste de inclinación y fuente de wallpaper.
- Estas rutas son candidatas de medición, no causas confirmadas.
- No hay métricas de FPS, CPU/GPU, memoria PSS ni trazas Perfetto; CI no mide rendimiento real en dispositivo.

### Estado de verificación
- Aplicado: plugin Compose 2.5.0; workflow de CI debug+release.
- Verificado: CI de ambas variantes, unit tests y lint exitosos.
- Reportado por usuario: debug y release presentan cierre, pérdida de fluidez y recuperación al cerrar ZFL.
- Verificado por comparación: fuentes de app idénticas a `main`.
- No verificado: causa raíz del crash y de la degradación de rendimiento.

### Próximos pasos
1. Obtener bug report/logcat del dispositivo con stack trace del cierre.
2. Medir rendimiento con launcher inactivo y al activar overlays, blur y Liquid Glass, aislando una variable a la vez.
3. Ejecutar una prueba de control con configuración de Compose upstream para aislar el cambio 2.5.0.
4. No modificar código de aplicación sin evidencia; mantener `main` intacta.
