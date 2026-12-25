# AGENTS.md — Reglas de Gobernanza, Seguridad y Operación (180° Pastelería — Backend API)

Este documento establece las directivas obligatorias e inquebrantables para cualquier agente de IA o desarrollador que opere sobre el ecosistema **180° Grados Pastelería**:
- **Backend (`180-API`)**: `C:\laragon\www\180-API` (`https://github.com/GustavoGines/180-API.git`)
- **Frontend (`180-flutter`)**: `C:\laragon\www\180-flutter` (`https://github.com/GustavoGines/180-flutter.git`)

---

## 1. Reglas Críticas de Git, Releases y Control de Cambios

1. **DOBLE CONFIRMACIÓN ANTES DE `git merge`, `git tag` O `git push`**:
   - Está **terminantemente prohibido** ejecutar `git merge`, `git tag` o `git push` de forma autónoma.
   - Pushear un tag `v*.*.*` dispara despliegues automáticos reales a producción (**Render** en `180-API` y **Firebase App Distribution** grupo `staff` en `180-flutter`).
   - Si el usuario solicita un merge, push o release por tag, el agente debe pedir una **primera confirmación** detallando repositorio, rama, commits y versión involucrados y, tras recibirla, solicitar una **segunda confirmación final explícita** antes de ejecutar el comando.
2. **AUTORIZACIÓN PREVIA ANTES DE `git commit`**:
   - Ningún `git commit` puede ejecutarse sin autorización explícita previa del usuario en el turno correspondiente, mostrando antes el resumen de archivos modificados y el resultado de las validaciones de calidad.
   - Los mensajes de commit deben redactarse **siempre en español** siguiendo formato semántico (`fix:`, `feat:`, `chore:`).
3. **AUTORIZACIÓN PREVIA ANTES DE COMANDOS DESTRUCTIVOS**:
   - Queda prohibido ejecutar sin permiso explícito comandos destructivos o irreversibles: `php artisan migrate:fresh`, `migrate:reset`, `db:wipe`, `git reset --hard`, `git checkout -- .`, `git clean -fd`, `Remove-Item -Recurse` / `rm -rf`, eliminación de ramas/tags o purga de objetos en Cloudflare R2.
4. **PROCEDIMIENTO OFICIAL PARA SUBIR UN TAG / RELEASE (`vX.Y.Z`)**:
   - **Importante**: `git push origin main` solo sube commits y **NO** sube tags ni dispara despliegues. El comando que dispara GitHub Actions es `git push origin vX.Y.Z`.
   - **Release en `180-API` (Deploy a Render)**:
     1. *(Recomendado)* Actualizar `'version' => 'X.Y.Z'` en `app/Http/Controllers/CatalogController.php`, validar `php artisan test` y commitear.
     2. Subir rama y tag (previa doble confirmación):
        `git push origin main` → `git tag vX.Y.Z` → `git push origin vX.Y.Z`
     3. *(Alternativa 1 clic)* GitHub → *Actions* → *Deploy API to Render* → *Run workflow*.
   - **Release en `180-flutter` (APK a Firebase App Distribution, grupo `staff`)**:
     1. No requiere editar `pubspec.yaml` manualmente (el CI inyecta `--build-name` y `--build-number=${{ github.run_number }}` solo).
     2. Subir rama y tag (previa doble confirmación):
        `git push origin main` → `git tag vX.Y.Z` → `git push origin vX.Y.Z`
     3. *(Alternativa 1 clic)* GitHub → *Actions* → *Deploy Android to Firebase* → *Run workflow* (crea el tag solo al terminar).
   - **Verificar en GitHub que el tag subió**: `git ls-remote --tags origin | Select-Object -Last 5`

---

## 2. Prohibición Estricta sobre `.env*`, Credenciales y Secretos

1. **PROHIBIDO LEER O EXPONER `.env*` Y CREDENCIALES**:
   - Ningún agente puede abrir, leer (`read_file`, `Get-Content`, `cat`, `type`, `Select-String`), imprimir, resumir ni exponer el contenido de archivos `.env*` (`.env`, `.env.example`, `.env.production`, `.env.testing`), `storage/app/firebase_service_account.json`, credenciales de Google Calendar, `key.properties` ni keystores `*.jks`.
   - Cualquier ajuste de configuración debe definirse con valores por defecto seguros en `config/*.php` e informarse al usuario para que cargue la variable manualmente en su entorno local o en Render.
2. **PROHIBIDO USAR `env()` FUERA DE `config/*.php`**:
   - En producción (`start.sh` en Render) se ejecuta `php artisan config:cache`, lo que hace que `env()` devuelva `null` en controladores o servicios. Usar siempre `config('services.openai.api_key')`, `config('shop.*')`, etc.

---

## 3. Estándares de Arquitectura, Seguridad y Contratos Cross-Stack

- **Stack Backend (`180-API`)**: Laravel 12, PHP `^8.3`, PostgreSQL (con extensión `unaccent`), Laravel Sanctum, OpenAI (`gpt-4o-mini` / `whisper-1`), Firebase Cloud Messaging (`kreait/laravel-firebase`), Google Calendar API y almacenamiento S3 en Cloudflare R2.
- **Integridad de Base de Datos y `SoftDeletes`**:
  - En PostgreSQL, todo índice único sobre tablas con `SoftDeletes` (`clients`, `users`) debe ser un índice parcial con `WHERE deleted_at IS NULL`, y las reglas `Rule::unique(...)` en `FormRequests` deben incluir `->withoutTrashed()`.
  - El modelo `ClientAddress` utiliza `SoftDeletes` para no romper llaves foráneas históricas de pedidos entregados.
- **Contratos Inquebrantables con `180-flutter`**:
  - Toda respuesta de mutación en `OrderController` (`store`, `update`, `updateStatus`, `markAsPaid`, `markAsUnpaid`, `updateFromBot`) debe cargar `['client', 'items', 'clientAddress']` antes de devolver `OrderResource`, evitando que Riverpod sobrescriba la dirección con `null`.
  - Fórmula financiera única en todo el ecosistema: `total_item = (base_price + adjustments) * qty` y `grand_total = sum(total_item) + delivery_cost`. `OrderPriceCalculator`, `CopilotController` y `pdf_generator.dart` en Flutter deben mantenerse 100% alineados.
  - En `AnalyticsController`, el ingreso realizado contabiliza señas/pagos efectivamente cobrados (`deposit`) y el pendiente `GREATEST(0, total - deposit)` en pedidos no cancelados.
- **Edición Directa y Checklist Pre-Commit**:
  - Prohibido usar scripts temporales frágiles para inyectar o reemplazar código; utilizar siempre las herramientas directas de edición tras inspeccionar el contexto exacto.
  - Antes de solicitar autorización para un `git commit` en `180-API`, verificar sin errores: `php artisan test` y `composer audit` (0 vulnerabilidades). Al cerrar una versión pública del catálogo, sincronizar `version` en `CatalogController.php`.

---

## 4. Gestión de Memoria Continua (`MEMORY.md`)

- **Lectura Obligatoria**: Al iniciar cada sesión, leer `[MEMORY.md](file:///C:/laragon/www/180-API/MEMORY.md)` y, cuando la tarea involucre la app, `[180-flutter/MEMORY.md](file:///C:/laragon/www/180-flutter/MEMORY.md)`.
- **Actualización Ágil (~50 líneas máx.)**: Al finalizar cada hito o sesión, actualizar `MEMORY.md` eliminando contexto obsoleto y priorizando: **1. Estado Actual**, **2. Último Hito Completado**, **3. Siguiente Paso Inmediato** y **4. Decisiones Técnicas Activas**.
