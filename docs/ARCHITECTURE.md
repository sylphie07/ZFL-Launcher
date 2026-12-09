# Arquitectura técnica (inspección inicial)

## Plataforma
- Aplicación Android nativa.
- Kotlin y Jetpack Compose.
- Módulo principal: `:app`.

## Flujo de apertura de aplicaciones
1. `HomeIcon` calcula y conserva los límites del icono mediante `WindowBounds`.
2. `HomeCallbacks.kt` recibe el toque y delega en `LauncherActions.launch(app, iconBounds)`.
3. `MainActivity.kt` convierte el rectángulo Compose a `android.graphics.Rect`.
4. Si `openCloseAnimation` está habilitado, crea `ActivityOptions.makeScaleUpAnimation(window.decorView, left, top, width, height)`.
5. Inicia la actividad mediante `LauncherApps.startMainActivity(..., sourceBounds, options)`.

## Flujo de regreso
1. `MainActivity.onStop()` marca que el launcher salió de primer plano.
2. En `onResume()`, `leftHome` provoca `vm.returnedHome`.
3. `HomeScreen.kt` observa el evento y, si `resumeAnimation` está habilitado, anima un `Animatable` de 0 a 1.
4. La capa completa de Home aplica escala de 1.15 a 1.0 y alfa de 0 a 1.

## Hallazgo técnico
La apertura solicita una animación de escala de ventana desde el rectángulo del icono. El regreso actual no es una transición de ventana inversa: es una animación de entrada de la capa completa del launcher. La razón de que la apertura no se vea en el Infinix/XOS aún no está determinada.

## Archivos relevantes inspeccionados
- `app/src/main/java/com/zfl/launcher/MainActivity.kt`
- `app/src/main/java/com/zfl/launcher/ui/home/HomeIcon.kt`
- `app/src/main/java/com/zfl/launcher/ui/home/HomeCallbacks.kt`
- `app/src/main/java/com/zfl/launcher/ui/home/HomeScreen.kt`
- `app/src/main/java/com/zfl/launcher/settings/SettingsState.kt`
- `app/src/main/java/com/zfl/launcher/ui/settings/PreferenceScreens.kt`
- `app/src/main/AndroidManifest.xml`

## Pendiente de inspección
- Implementación exacta de `WindowBounds` y coordenadas en ventanas/insets.
- Temas y estilos de ventana completos.
- Configuración Gradle, SDK objetivo, dependencias y pruebas automatizadas.
- Historial de cambios upstream que afecten las transiciones.
- Compatibilidad de las opciones de transición con Android 16 y ROM XOS.
