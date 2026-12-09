# Sylphra Launcher — contexto del proyecto

## Objetivo
Desarrollar una variante independiente de ZFL Launcher bajo el nombre de trabajo **Sylphra Launcher**, priorizando una experiencia visual inspirada en iOS y HONOR MagicOS, con especial atención a las animaciones de apertura y regreso a la pantalla principal.

## Repositorio de origen
- Upstream: https://github.com/nihmadev/ZFL-Launcher
- Fork: https://github.com/sylphie07/ZFL-Launcher
- Licencia observada: GPL-3.0.
- Rama de trabajo: `sylphra-development`.
- Rama upstream sincronizada al iniciar: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.

## Prioridades funcionales
1. Diagnosticar y mejorar la animación de apertura de aplicaciones.
2. Diseñar una transición de regreso al launcher coherente con el icono de origen.
3. Mantener el diseño y las funciones existentes de ZFL siempre que sea posible.
4. Evitar dependencias, permisos y servicios innecesarios.
5. Mantener `main` sin modificaciones; todo desarrollo propio va en `sylphra-development`.

## Entorno de prueba conocido
- Dispositivo objetivo: Infinix X6886.
- Android 16 / XOS.
- SoC Helio G200, GPU Mali.
- El usuario no dispone de PC y prefiere compilaciones mediante GitHub Actions.

## Herramientas de compilación observadas
- Android Gradle Plugin: 9.4.1.
- Gradle Wrapper: 9.8.1.
- Kotlin Compose Compiler Gradle plugin: actualizado a 2.5.0 para alinearse con la matriz de compatibilidad de AGP/Gradle.
- JVM target: 17.

## Restricciones de trabajo
- No afirmar compatibilidad ni resultados de rendimiento sin pruebas.
- Diferenciar cambios propuestos, aplicados y verificados.
- No publicar ni fusionar a `main` sin autorización explícita.
- Conservar avisos de copyright y cumplir GPL-3.0, incluida la disponibilidad del código fuente correspondiente al distribuir binarios modificados.
- Antes de cambiar código, revisar arquitectura y mecanismo de transición en el estado actual del repositorio.
