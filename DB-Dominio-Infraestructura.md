# Dominio: Infraestructura del Sistema (Laravel)

Este dominio agrupa las tablas técnicas utilizadas por el framework **Laravel** para proveer servicios de infraestructura: almacenamiento de caché basado en base de datos, bloqueos atómicos distribuidos (*atomic locks*) y gestión de colas de trabajos asíncronos (*queues*, *job batches* y registro de fallos). Ninguna de estas tablas mantiene claves foráneas hacia las tablas de dominio de negocio.

---

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    cache {
        string key PK
        mediumtext value
        bigint expiration
    }

    cache_locks {
        string key PK
        string owner
        bigint expiration
    }

    jobs {
        bigint id PK
        string queue
        longtext payload
        smallint attempts
        int reserved_at "nullable"
        int available_at
        int created_at
    }

    job_batches {
        string id PK
        string name
        int total_jobs
        int pending_jobs
        int failed_jobs
        longtext failed_job_ids
        mediumtext options "nullable"
        int cancelled_at "nullable"
        int created_at
        int finished_at "nullable"
    }

    failed_jobs {
        bigint id PK
        string uuid UK
        string connection
        string queue
        longtext payload
        longtext exception
        timestamp failed_at
    }
```

---

## Detalle de Tablas del Dominio

| Tabla | Rol en el Sistema |
| :--- | :--- |
| **`cache`** | Almacén clave-valor (`key` como PK) para el driver `database` de caché de Laravel. `expiration` almacena el timestamp UNIX de expiración. |
| **`cache_locks`** | Control de concurrencia y bloqueos atómicos (`Cache::lock()`). Evita condiciones de carrera en procesos críticos o tareas programadas identificando al propietario del bloqueo (`owner`) y su expiración (`expiration`). |
| **`jobs`** | Cola activa de trabajos en segundo plano pendientes o en ejecución. Almacena la cola destino (`queue`), el trabajo serializado (`payload`), el contador de intentos (`attempts`) y timestamps UNIX (`reserved_at`, `available_at`, `created_at`). |
| **`job_batches`** | Seguimiento de lotes de trabajos (`Bus::batch()`). Registra el progreso agregado (`total_jobs`, `pending_jobs`, `failed_jobs`), los IDs de trabajos fallidos (`failed_job_ids`) y el ciclo de vida del lote (`created_at`, `cancelled_at`, `finished_at`). |
| **`failed_jobs`** | Registro histórico de trabajos de cola que agotaron sus reintentos o lanzaron una excepción no recuperable. Guarda el identificador único (`uuid` UK), el `payload` original, la traza completa del error (`exception`) y la fecha del fallo (`failed_at`). |

---

## Operaciones y Consultas Frecuentes

### 1. Monitoreo y Reintento de Colas (`jobs` y `failed_jobs`)
* **Consumo de trabajos (`jobs`):** Los workers de Laravel (`php artisan queue:work`) consultan registros de una `queue` específica donde `reserved_at IS NULL AND available_at <= <now>`, incrementan `attempts` y asignan `reserved_at`. Al completarse con éxito, el registro se elimina de `jobs`.
* **Gestión de fallos (`failed_jobs`):** Si un trabajo falla definitivamente, se mueve de `jobs` a `failed_jobs`. Los administradores o desarrolladores pueden inspeccionar la columna `exception`, listar fallos con `php artisan queue:failed` o reencolarlos mediante su `uuid` (`php artisan queue:retry <uuid>`).

### 2. Limpieza de Caché Expirada (`cache` y `cache_locks`)
* Los registros con `expiration < <unix_timestamp_actual>` se consideran expirados y son reemplazados en lecturas subsecuentes o purgados mediante comandos de mantenimiento de caché.
