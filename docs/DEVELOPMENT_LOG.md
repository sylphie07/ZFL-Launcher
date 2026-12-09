# Registro cronológico de desarrollo

## 2026-12-09 — Inicio de Sylphra Launcher

### Inspección inicial
- Repositorio: `sylphie07/ZFL-Launcher`.
- Rama predeterminada: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Se verificó que el repositorio es un fork del upstream `nihmadev/ZFL-Launcher`.
- No se encontró carpeta documental `docs/` en el árbol inicial.
- Licencia declarada: GPL-3.0.

### Investigación realizada
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `SettingsState.kt`, `PreferenceScreens.kt` y `AndroidManifest.xml`.
- Apertura: `ActivityOptions.makeScaleUpAnimation` con límites del icono y lanzamiento vía `LauncherApps.startMainActivity`.
- Regreso: evento de ciclo de vida y animación Compose de escala/alfa aplicada a la capa completa del escritorio.
- No se ha demostrado todavía la causa del fallo visual de apertura en XOS.

### Cambios aplicados
- Creada rama `sylphra-development` desde el commit base indicado.
- Añadidos documentos iniciales de contexto, arquitectura, decisiones, problemas conocidos y registro.

### Pruebas y verificación
- Verificada la creación de la rama por la API de GitHub.
- Los documentos se están incorporando mediante commits de GitHub.
- No se ha modificado código Kotlin.
- No se ha ejecutado CI ni compilación en esta fase.

### Próximos pasos
1. Completar inspección de `WindowBounds`, recursos de tema y configuración Gradle.
2. Revisar pruebas existentes y workflows de CI.
3. Determinar hipótesis comprobables para el fallo de apertura.
4. Preparar una primera corrección acotada y probar compilación antes de alterar la animación de regreso.
