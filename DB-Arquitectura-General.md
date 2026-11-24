# Arquitectura General de Base de Datos

Esta sección documenta el esquema de base de datos de **Conexión Empresarial**, desglosando el modelo Entidad-Relación (ERD) en dominios de negocio modulares (*Bounded Contexts*) para facilitar la comprensión del dominio y el mantenimiento evolutivo de la plataforma.

---

## Convenciones del Esquema

El esquema está diseñado sobre **PostgreSQL** y gestionado mediante migraciones de **Laravel**, siguiendo estas convenciones globales:

### 1. Nomenclatura
* **Tablas:** Sustantivos en inglés, en plural y formato `snake_case` (ej. `profiles`, `opportunity_applications`).
* **Tablas Pivote:** Nombres en singular en orden alfabético separados por guion bajo (ej. `category_profile`), salvo cuando la relación tiene semántica de negocio propia con atributos de ciclo de vida (ej. `opportunity_applications`).
* **Columnas y Claves Foráneas:** Formato `snake_case`. Las claves foráneas utilizan por defecto `<entidad_singular>_id` (ej. `profile_id`, `member_type_id`), o nombres semánticos cuando apuntan a `users` según la acción de negocio (`approved_by`, `reviewed_by`, `submitted_by_user_id`), o códigos ISO estándar (`country_code`).

### 2. Estrategia de Identificadores (IDs)
* **Claves Primarias Internas (`id`):** Tipo `bigint` autoincremental en la mayoría de las tablas de dominio, optimizado para `JOIN`s e indexación interna.
* **Identificadores Públicos (`public_id` y `slug`):**
  * `public_id` (`ulid`, único): Utilizado en entidades principales como `profiles` para exponer identificadores ordenables lexicográficamente sin revelar secuencias internas.
  * `slug` (`string`, único): Identificador amigable para URLs y SEO en `profiles`, `categories` y `member_types`.
* **Claves Primarias Naturales / Compuestas:**
  * `category_profile` utiliza clave primaria compuesta `(category_id, profile_id)`.
  * `password_reset_tokens` (`email`), `sessions` (`id` alfanumérico), `job_batches` (`id` UUID/string), `cache` y `cache_locks` (`key`) utilizan claves tipo `string`.
  * `countries` utiliza `id` (`bigint`) como PK, pero expone `code` (`char(2)`, ISO) como clave candidata única (`UK`) referenciada directamente por `regions.country_code` y `profile_locations.country_code`.

### 3. Columnas de Auditoría y Borrado Lógico (Soft Deletes)
* **Trazabilidad Temporal:** Las entidades mutables incluyen `created_at` y `updated_at` (`timestamp`). Los registros inmutables de eventos como `contact_clicks` solo almacenan `created_at`.
* **Borrado Lógico (`deleted_at`):** Las entidades de contenido principal del negocio (`profiles`, `offerings`, `opportunities`) implementan *Soft Deletes* mediante la columna `deleted_at` (`timestamp`, nullable) para preservar la integridad histórica y permitir recuperación.
* **Moderación y Aprobación:** Tanto `users` como `opportunities` incluyen trazabilidad de revisión administrativa (`approved_by` / `reviewed_by`, `approved_at` y `rejection_reason`).

### 4. Extensiones y Reglas Especiales de PostgreSQL
* **Extensiones activas:** `unaccent` (búsqueda insensible a acentos) y `pg_trgm` (búsqueda difusa y similitud por trigramas), habilitadas en `2026_11_20_000001_enable_postgres_extensions.php`.
* **Índices Únicos Parciales (`WHERE is_primary`):** Se emplean índices únicos parciales en PostgreSQL para garantizar en motor de base de datos que un perfil tenga a lo sumo una categoría principal, una ubicación principal y un contacto principal por canal.

---

## Diagrama ERD de Alto Nivel (Aggregate Roots)

El siguiente diagrama muestra únicamente las entidades raíz (*Aggregate Roots*) y los catálogos principales que articulan los dominios de negocio, omitiendo columnas y tablas satélite para ofrecer una vista arquitectónica global:

```mermaid
erDiagram
    users ||--o{ users : "aprueba (approved_by)"
    users ||--o{ profiles : "es propietario (user_id)"
    users ||--o{ opportunities : "modera (reviewed_by)"

    member_types ||--o{ profiles : "clasifica"
    categories ||--o{ categories : "jerarquía (parent_id)"
    categories }o--o{ profiles : "clasifica (category_profile)"
    countries ||--o{ profiles : "ubica (profile_locations)"

    profiles ||--o{ opportunities : "publica"
    profiles }o--o{ opportunities : "postula (opportunity_applications)"

    users {
    }
    member_types {
    }
    categories {
    }
    countries {
    }
    profiles {
    }
    opportunities {
    }
```

---

## Índice de Dominios de Base de Datos

Explora cada dominio en detalle (tablas completas, tipos de datos, restricciones e índices) a través de los siguientes módulos:

1. **[[DB-Dominio-Usuarios-y-Autenticacion]]**
   * Gestión de cuentas (`users`), flujo de aprobación de miembros, sesiones activas (`sessions`), recuperación de contraseñas (`password_reset_tokens`) y autenticación sin contraseña con WebAuthn (`passkeys`).
2. **[[DB-Dominio-Catalogos-y-Geografia]]**
   * Datos maestros y taxonomías: países (`countries`), regiones/estados (`regions`), tipos de miembro (`member_types`) y árbol jerárquico de categorías (`categories`).
3. **[[DB-Dominio-Perfiles-y-Directorio]]**
   * Núcleo del directorio empresarial: perfiles públicos (`profiles`), clasificación por categorías (`category_profile`), ubicaciones (`profile_locations`), canales de contacto (`profile_contacts`), oferta de productos/servicios (`offerings`) y registro de clics de contacto (`contact_clicks`).
4. **[[DB-Dominio-Oportunidades]]**
   * Mercado de oportunidades comerciales (`opportunities`), flujo de moderación y postulaciones entre perfiles (`opportunity_applications`).
5. **[[DB-Dominio-Infraestructura]]**
   * Tablas operativas de Laravel para caché (`cache`, `cache_locks`) y procesamiento de colas de trabajos asíncronos (`jobs`, `job_batches`, `failed_jobs`).
