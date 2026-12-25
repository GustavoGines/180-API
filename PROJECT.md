# PROJECT.md — Especificación Maestra "180° Grados Pastelería" (Ecosistema Full-Stack)

## 1. Visión General
Plataforma integral de gestión operativa, agenda de producción, ventas, logística de entregas, analítica financiera y asistente inteligente (voz + chat) desarrollada a medida para **180° Grados Pastelería**.

El ecosistema está compuesto por dos repositorios hermanos sincronizados por versión semántica (`vX.Y.Z`):
1. **`180-API` (`C:\laragon\www\180-API`)**: Backend REST API en Laravel 12 + PHP 8.3 sobre PostgreSQL, desplegado en **Render** (`https://one80-api.onrender.com/api`).
2. **`180-flutter` (`C:\laragon\www\180-flutter`)**: Aplicación multiplataforma (Android / Web / Desktop) en Flutter 3.47+ con Riverpod, distribuida al equipo interno mediante **Firebase App Distribution**.

---

## 2. Arquitectura y Módulos Funcionales

### 2.1 Autenticación, Roles y Dispositivos (`Sanctum` + `FCM`)
- **Seguridad de Acceso**: Registro público deshabilitado. Alta y gestión de usuarios exclusiva para rol `admin` (`/api/users`), operando junto al rol `staff`.
- **Tokens Sanctum**: Emisión por dispositivo (`/api/auth/token`), revocación efectiva en base de datos en `/api/logout` (`auth:web,sanctum`) y revocación cruzada al cambiar contraseña.
- **Dispositivos Push (`/api/devices`)**: Asociación única de `fcm_token` al usuario activo (desvinculando sesiones previas en teléfonos compartidos) y soporte `POST`/`DELETE` en `/api/devices/unregister`.

### 2.2 Gestión de Pedidos, Cupos y Logística (`Orders`)
- **Ciclo de Vida**: Estados `pending`, `confirmed`, `ready`, `delivered` y `canceled`.
- **Control de Disponibilidad (`/api/orders/check-availability` y `StoreBotOrderRequest`)**: Validación de días de cierre configurables (`config('shop.closed_days')`), cupo máximo diario (`default_daily_capacity` y `special_capacities`) y alerta de pedidos express (< 24 h).
- **Cálculo Financiero e Imágenes**: Cálculo centralizado en `OrderPriceCalculator` (`(base_price + adjustments) * qty + delivery_cost`), validación de señas (`deposit <= total`), compresión en cliente y almacenamiento de fotos de referencia en **Cloudflare R2 (S3)**.
- **Comprobantes PDF**: Generación local en Flutter (`pdf_generator.dart`) con desglose de ítems, rellenos/extras, ajustes por cantidad, envío, seña abonada y saldo pendiente.

### 2.3 Clientes y Direcciones Geolocalizadas (`Clients`)
- **Búsqueda Acentuada**: Consultas insensibles a tildes y mayúsculas mediante `unaccent()` + `ILIKE` en PostgreSQL.
- **Normalización Telefónica Argentina**: Conversión limpia a formato internacional `+549...` para enlaces directos `wa.me`, preservando códigos de área (ej. `11`, `3704`, `341`) al remover prefijos `0` y `15`.
- **Libreta de Direcciones (`ClientAddress`)**: Múltiples domicilios por cliente con etiqueta, coordenadas GPS, enlace a Google Maps y `SoftDeletes`.

### 2.4 Catálogo Dinámico y Campañas (`Catalog`)
- **Estructura**: Productos con variantes, tipos de venta (por peso en kg, unidad o docena), rellenos gratuitos/con costo por kg y extras por kg o unidad.
- **Motor de Campañas**: Campos `is_combo`, `campaign_name`, `available_from` y `available_until` con filtrado automático de vigencia tanto en `/api/catalog` como en el cerebro de IA.
- **Caché Centralizada**: `CatalogController::clearAllCatalogCaches()` invalida simultáneamente la API pública y el contexto del bot ante cualquier mutación administrativa.

### 2.5 Inteligencia Artificial: Copiloto y Dictado por Voz (`OpenAI`)
- **Asistente de Voz (`/api/ai/process-voice`)**: Subida de audio validada hasta 25 MB y transmitida por stream (`fopen`) a **OpenAI Whisper (`whisper-1`)**, seguida de extracción estructurada (`AiBrainService`) para prellenar pedidos completos en Flutter (`VoiceAssistantFab` -> `NewOrderPage`).
- **Copiloto Conversacional (`/api/copilot/process`)**: Tool-calling seguro (roles sanitizados `user`/`assistant`) para crear clientes/pedidos, agregar ítems preservando `adjustments` y `delivery_cost`, registrar pagos individuales o masivos (`DB::transaction`), redactar borradores de catálogo (`draft_product_card`), consultar resúmenes de cocina excluyendo cancelados y gestionar notas internas (`CopilotNote`).

### 2.6 Integraciones Asíncronas y Analíticas
- **Google Calendar (`SyncOrderToGoogleCalendar`)**: Listener encolado (`ShouldQueue`, `$tries = 3`, `$backoff = [30, 120, 300]`) disparado tras `DB::afterCommit` en `OrderCreated`, `OrderUpdated` y `OrderDeleted`.
- **Notificaciones Programadas**: Comandos `app:send-today-notifications` y `app:send-tomorrow-notifications` para recordatorios push FCM al equipo `admin`/`staff`.
- **Analíticas (`/api/analytics/*`)**: Resumen mensual en una sola consulta SQL (`FILTER (WHERE ...)`) diferenciando dinero real ingresado por señas/pagos (`deposit`) de saldo por cobrar, y ranking de productos con gráfico Donut en Flutter.

---

## 3. Pipeline CI/CD y Distribución

| Repositorio | Trigger | Pipeline / Acción | Destino |
|---|---|---|---|
| **`180-API`** | Push/PR a `main` | `.github/workflows/laravel.yml` (`php artisan test` en SQLite) | Validación continua |
| **`180-API`** | Tag `v*.*.*` o botón `workflow_dispatch` | `.github/workflows/deploy.yml` (Tests + Render Deploy Hook + tag opcional) | Render (`one80-api.onrender.com`) |
| **`180-flutter`** | Push/PR a `main` | `.github/workflows/flutter-ci.yml` (`flutter analyze` + `flutter test`) | Validación continua |
| **`180-flutter`** | Tag `v*.*.*` o botón `workflow_dispatch` | `.github/workflows/deploy-android.yml` (Java 21, Flutter `3.47.x`, Gradle `9.3.1`, AGP `9.1.0`, auto `--build-number`, release notes automáticas) | Firebase App Distribution (`groups: staff`) |

- **Identificador Firebase App Distribution (Android `dev`)**:
  - `appId`: `1:1060028047975:android:8a3b5522dab182726aeac2` (`com.one80.pasteleria.pasteleria_180_flutter.dev`)
  - Artefacto generado: `build/app/outputs/flutter-apk/app-dev-release.apk`
  - Comando manual equivalente por Firebase CLI (requiere `key.properties` + `upload-keystore.jks` locales):
    ```powershell
    flutter build apk --release --flavor dev --dart-define=API_BASE=https://one80-api.onrender.com/api
    firebase appdistribution:distribute "build/app/outputs/flutter-apk/app-dev-release.apk" --app "1:1060028047975:android:8a3b5522dab182726aeac2" --groups "staff" --release-notes "Release vX.Y.Z"
    ```

### 3.1 Guía Rápida: Cómo Subir un Tag y Disparar Releases
> **Recordatorio clave**: `git push origin main` **no** sube tags. Para disparar los workflows de despliegue hay que pushear explícitamente el tag `vX.Y.Z` (o usar el botón *Run workflow* en GitHub).

- **Desplegar `180-API` a Render**:
  ```powershell
  cd C:\laragon\www\180-API
  git push origin main
  git tag v2.5.0
  git push origin v2.5.0
  git ls-remote --tags origin | Select-Object -Last 5
  ```
- **Desplegar `180-flutter` a Firebase App Distribution (`groups: staff`)**:
  ```powershell
  cd C:\laragon\www\180-flutter
  git push origin main
  git tag v2.5.0
  git push origin v2.5.0
  git ls-remote --tags origin | Select-Object -Last 5
  ```
  *(O desde GitHub Web: **Actions → Deploy Android to Firebase → Run workflow**, ingresando `2.5.0` sin tocar la consola ni editar `pubspec.yaml`).*
