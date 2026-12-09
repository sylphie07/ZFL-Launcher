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

### Investigación realizada
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, `SettingsState.kt`, `PreferenceScreens.kt`, `AndroidManifest.xml`, `themes.xml`, `app/build.gradle.kts`, `build.gradle.kts`, `ci.yml` y `release.yml`.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; almacena `LayoutCoordinates` con `onPlaced` y devuelve `boundsInWindow()`.
- Apertura: `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`; lanzamiento por `LauncherApps.startMainActivity`.
- Regreso: evento de ciclo de vida y animación Compose de escala/alfa aplicada a la capa completa de Home.
- Tema principal: fondo transparente, `windowShowWallpaper=true`, `windowIsTranslucent=false`.
- Configuración: compile/target SDK 37, min SDK 31, JVM 17.
- CI configurada para build debug, pruebas JVM y lint; release solo desde `main`.
- Hay una suite de pruebas JVM extensa, sin prueba dedicada identificada para estas transiciones.

### CI y pruebas
- Consultada la lista de ejecuciones de Actions para la rama y los commits documentales: no se encontraron ejecuciones.
- No se ejecutó compilación local ni CI manual.
- No se declara éxito de build, tests o lint.

### Errores y limitaciones de herramientas
- La consulta de algunos nombres de archivos asumidos devolvió 404; se recuperó la ubicación real de `WindowBounds` mediante el árbol del repositorio y la inspección de `AppLibrary.kt`.
- No hay acceso a una sesión Android/XOS para observar la transición en tiempo real.

### Cambios de aplicación
- Ningún cambio Kotlin, XML, Gradle o manifest aplicado.

### Próximos pasos
1. Completar análisis de API pública de animaciones de actividad y restricciones de launcher.
2. Determinar protocolo de prueba para el Infinix X6886.
3. Hacer una modificación acotada solo si existe una causa verificable.
4. Obtener un run CI real y revisar sus artifacts/reportes.
