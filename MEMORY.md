# MEMORY.md — Memoria Operativa (180° Pastelería — Backend `180-API`)

## Identidad y Entorno
- **Repositorio Actual**: `C:\laragon\www\180-API` (`https://github.com/GustavoGines/180-API.git`) · Hermano: `C:\laragon\www\180-flutter`.
- **Stack**: Laravel 12.72, PHP 8.3 (Laragon), PostgreSQL (`unaccent`), Sanctum, OpenAI (`gpt-4o-mini` + `whisper-1`), FCM (`kreait/laravel-firebase`), Google Calendar, Cloudflare R2 (S3).
- **Gobernanza**: Prohibido leer `.env*` o secretos. Pedir autorización antes de `git commit` y **doble confirmación** antes de `git merge`, `git tag` o `git push` (ver `AGENTS.md`).

## Estado Actual (2026-12-24)
- **`180-API` en Producción (`v2.4.7`, `main` en `6e3b078`)**: Desplegado en Render (`Deploy API to Render` verde) y `Laravel CI` `#84` en verde (`35 passed`). `deploy.yml` soporta tanto tags `v*.*.*` como `workflow_dispatch` de 1 clic.
- **`180-flutter` en Firebase App Distribution (`v2.4.9`, Build `#71`)**: Compilado y distribuido con éxito al grupo `staff` en GitHub Actions (run `51686034518` verde completo).
- **Gobernanza y Guía de Releases Activas**: Documentado el procedimiento exacto de subida de tags (`git tag vX.Y.Z` + `git push origin vX.Y.Z` o `workflow_dispatch`) tanto en `AGENTS.md` como en `PROJECT.md` de ambos repositorios.

## Último Hito Completado
- **Auditoría Full-Stack `/teamwork`, Remediación Integral y Automatización CI/CD**:
  - Backend: fix de comandos FCM `SendToday`/`SendTomorrow`, índices únicos parciales con `SoftDeletes` en PostgreSQL, normalización de teléfonos con área `11`, logout Sanctum real, streaming + límite 25 MB en audio Whisper, analíticas por `deposit`, reintentos en Google Calendar, eager load de `clientAddress`, búsqueda en `/api/users` y fix de `special_capacities` en `AvailabilityTest`.
  - Frontend + CI: 13 bugs corregidos en Flutter + actualización Android a Gradle `9.3.1`, AGP `9.1.0`, Java `21`, `force_compile_sdk.gradle` (`compileSdk 36`), `--build-number` automático y `flutter-ci.yml`.

## Siguiente Paso Inmediato
1. *(Opcional)* Evaluar actualización controlada de dependencias Composer en `180-API` para cubrir los nuevos advisories de diciembre reportados por `composer audit`.

## Decisiones Técnicas Activas
- **Nunca usar `env()` fuera de `config/*.php`**: El contenedor Docker en Render ejecuta `php artisan config:cache` al iniciar.
- **Sincronía Cross-Stack**: Mantener paridad en `CatalogController.php` al cerrar releases de catálogo, e incluir siempre `clientAddress` en las respuestas de mutación de `OrderController`.
