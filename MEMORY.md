# MEMORY.md — Memoria Operativa (180° Pastelería — Backend `180-API`)

## Identidad y Entorno
- **Repositorio Actual**: `C:\laragon\www\180-API` (`https://github.com/GustavoGines/180-API.git`) · Hermano: `C:\laragon\www\180-flutter`.
- **Stack**: Laravel 12.72, PHP 8.3 (Laragon), PostgreSQL (`unaccent`), Sanctum, OpenAI (`gpt-4o-mini` + `whisper-1`), FCM (`kreait/laravel-firebase`), Google Calendar, Cloudflare R2 (S3).
- **Gobernanza**: Prohibido leer `.env*` o secretos. Pedir autorización antes de `git commit` y **doble confirmación** antes de `git merge`, `git tag` o `git push` (ver `AGENTS.md`).

## Estado Actual (2026-12-24)
- **`180-API` en Producción (`v2.4.7`, commit `adfaae2`)**: Desplegado exitosamente en Render (`Deploy API to Render` verde en GitHub Actions, run `42923814038`). Suite de tests en verde (`35 passed`, `0` vulnerabilidades en `composer audit`).
- **`180-flutter` (`2.4.8+61` en preparación)**: Se diagnosticó que el tag `v2.4.7` falló en el paso `Build APK` de GitHub Actions porque Flutter `3.47+` exige Gradle `>= 8.14` y AGP `>= 8.11.1` (el proyecto tenía Gradle `8.12`, AGP `8.9.1` y Java `17`). Ya se actualizó la configuración Android en `180-flutter` a Gradle `9.3.1`, AGP `9.1.0`, Kotlin `2.4.0`, `resValues = true` y Java `21`.
- **Gobernanza Estandarizada**: Creados `AGENTS.md`, `PROJECT.md` y `MEMORY.md` en ambos repositorios siguiendo el estándar de `Sistema_POS` y `motos-de-la-cruz`.

## Último Hito Completado
- **Auditoría Full-Stack `/teamwork` y Remediación Integral (`v2.4.6` -> `v2.4.7`)**:
  - 71 vulnerabilidades de dependencias eliminadas, registro público cerrado, `OPENAI_API_KEY` migrada a `config/services.php`.
  - Inicialización segura de Firebase Messaging en comandos `SendToday`/`SendTomorrow`, migración de índices únicos parciales (`WHERE deleted_at IS NULL`) en PostgreSQL, fix de `normalizePhone` para código de área `11`, revocación Sanctum en `/logout`, streaming `fopen` + límite 25 MB en audio Whisper, cálculo contable por `deposit` en `AnalyticsController`, reintentos en `SyncOrderToGoogleCalendar`, carga eager de `clientAddress` y búsqueda por `query` en `/api/users`.

## Siguiente Paso Inmediato
1. Confirmar compilación exitosa del APK en `180-flutter`, commitear los archivos de gobernanza (`AGENTS.md`, `PROJECT.md`, `MEMORY.md`) y el fix de Gradle/CI previa autorización del usuario, y lanzar nuevo tag `v2.4.8` (`2.4.8+61`) en Flutter para publicar el APK en Firebase App Distribution (`1:1060028047975:android:8a3b5522dab182726aeac2`, grupo `staff`).

## Decisiones Técnicas Activas
- **Nunca usar `env()` fuera de `config/*.php`**: El contenedor Docker en Render ejecuta `php artisan config:cache` al iniciar.
- **Sincronía Cross-Stack**: Mantener paridad de versión en `CatalogController.php` con los tags `vX.Y.Z`, e incluir siempre `clientAddress` en las respuestas de mutación de `OrderController`.
