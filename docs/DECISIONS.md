# Decisiones técnicas

## D-001 — Mantener un fork del proyecto original
**Estado:** Adoptada.

Se trabaja sobre el fork público `sylphie07/ZFL-Launcher` para conservar historial y procedencia upstream.

## D-002 — Rama de desarrollo aislada
**Estado:** Aplicada.

La rama `sylphra-development` se crea desde el commit `f760a4862e3235ae71fdb9fe834bcccb32edbb86`. La rama `main` no se usa para cambios propios.

## D-003 — No reescribir el sistema de launcher antes de completar la auditoría
**Estado:** Adoptada.

Primero se debe comprender el flujo de coordenadas, insets, opciones de actividad, temas de ventana y ciclo de vida. No se añadirá una librería de animación sin demostrar que resuelve una limitación real.

## D-004 — No asumir que una animación Compose equivale a una transición entre ventanas
**Estado:** Adoptada.

La animación de regreso actual escala y desvanece el contenido del launcher; no se considerará una transición inversa del icono.

## D-005 — Validación en dispositivo
**Estado:** Pendiente.

La compilación CI verifica que el código compila, pero la percepción y compatibilidad de las animaciones requieren prueba en el Infinix X6886 con Android 16/XOS.
