# Diagrama Entidad-Relación (ERD) - Base de Datos

Este documento contiene el diagrama Entidad-Relación (ERD) generado a partir de las migraciones de `database/migrations`, utilizando **Mermaid**.

## Diagrama Principal (Dominio de Negocio y Autenticación)

```mermaid
erDiagram
    users ||--o{ users : "approves (approved_by)"
    users ||--o{ passkeys : "has"
    users ||--o{ sessions : "has"
    users ||--o{ profiles : "owns (user_id)"
    users ||--o{ opportunities : "reviews (reviewed_by)"
    users ||--o{ opportunity_applications : "submits (submitted_by_user_id)"

    member_types ||--o{ profiles : "classifies"

    categories ||--o{ categories : "subcategories (parent_id)"
    categories ||--o{ category_profile : "categorizes"
    categories ||--o{ offerings : "categorizes"

    countries ||--o{ regions : "has (country_code)"
    countries ||--o{ profile_locations : "located in (country_code)"
    regions ||--o{ profile_locations : "located in (region_id)"

    profiles ||--o{ category_profile : "belongs to"
    profiles ||--o{ profile_locations : "has"
    profiles ||--o{ profile_contacts : "has"
    profiles ||--o{ offerings : "offers"
    profiles ||--o{ opportunities : "publishes"
    profiles ||--o{ contact_clicks : "receives"
    profiles ||--o{ opportunity_applications : "applies (applicant_profile_id)"

    opportunities ||--o{ opportunity_applications : "receives"

    users {
        bigint id PK
        string name
        string email UK
        timestamp email_verified_at "nullable"
        string password
        text two_factor_secret "nullable"
        text two_factor_recovery_codes "nullable"
        timestamp two_factor_confirmed_at "nullable"
        string remember_token "nullable"
        string role "default: member"
        string approval_status "default: pending"
        bigint approved_by FK "nullable -> users.id"
        timestamp approved_at "nullable"
        text rejection_reason "nullable"
        timestamp created_at
        timestamp updated_at
    }

    password_reset_tokens {
        string email PK
        string token
        timestamp created_at "nullable"
    }

    sessions {
        string id PK
        bigint user_id FK "nullable -> users.id"
        string ip_address "nullable"
        text user_agent "nullable"
        longtext payload
        int last_activity
    }

    passkeys {
        bigint id PK
        bigint user_id FK "users.id"
        string name
        string credential_id UK
        json credential
        timestamp last_used_at "nullable"
        timestamp created_at
        timestamp updated_at
    }

    countries {
        bigint id PK
        char code UK "len: 2"
        string name
    }

    regions {
        bigint id PK
        char country_code FK "countries.code"
        string code UK "len: 6"
        string name
    }

    member_types {
        bigint id PK
        string name
        string plural_name
        string slug UK
        timestamp created_at
        timestamp updated_at
    }

    categories {
        bigint id PK
        bigint parent_id FK "nullable -> categories.id"
        string name
        string slug UK
        timestamp created_at
        timestamp updated_at
    }

    profiles {
        bigint id PK
        ulid public_id UK
        string slug UK
        bigint member_type_id FK "member_types.id"
        bigint user_id FK "nullable -> users.id"
        string name
        string legal_name "nullable"
        string tagline "nullable, max: 80"
        string summary "nullable, max: 280"
        text description "nullable"
        string logo_path "nullable"
        string status "default: draft"
        boolean is_low_profile "default: false"
        boolean is_featured "default: false"
        int featured_order "nullable"
        timestamp published_at "nullable"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "nullable (softDelete)"
    }

    category_profile {
        bigint category_id PK, FK "categories.id"
        bigint profile_id PK, FK "profiles.id"
        boolean is_primary "default: false"
    }

    profile_locations {
        bigint id PK
        bigint profile_id FK "profiles.id"
        char country_code FK "default: MX -> countries.code"
        bigint region_id FK "nullable -> regions.id"
        string city
        string postal_code "nullable, max: 10"
        boolean is_primary "default: false"
        string visibility "default: public"
        timestamp created_at
        timestamp updated_at
    }

    profile_contacts {
        bigint id PK
        bigint profile_id FK "profiles.id"
        string channel "max: 20"
        string value
        string visibility "default: public"
        boolean is_primary "default: false"
        timestamp created_at
        timestamp updated_at
    }

    offerings {
        bigint id PK
        bigint profile_id FK "profiles.id"
        bigint category_id FK "nullable -> categories.id"
        string kind "max: 20"
        string name
        text description "nullable"
        int sort_order "default: 0"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "nullable (softDelete)"
    }

    opportunities {
        bigint id PK
        bigint profile_id FK "profiles.id"
        string kind "max: 30"
        string direction "max: 30"
        string title
        text description "nullable"
        string status "default: open"
        date expires_at "nullable"
        string moderation_status "default: pending"
        bigint reviewed_by FK "nullable -> users.id"
        timestamp approved_at "nullable"
        text rejection_reason "nullable"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "nullable (softDelete)"
    }

    opportunity_applications {
        bigint id PK
        bigint opportunity_id FK "opportunities.id"
        bigint applicant_profile_id FK "profiles.id"
        bigint submitted_by_user_id FK "nullable -> users.id"
        text message "nullable"
        string status "default: pending"
        timestamp created_at
        timestamp updated_at
    }

    contact_clicks {
        bigint id PK
        bigint profile_id FK "profiles.id"
        string channel "max: 20"
        string session_hash "max: 64"
        timestamp created_at
    }
```

---

## Tablas de Infraestructura del Sistema (Laravel)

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

## Notas y Restricciones Especiales de PostgreSQL

1. **Extensiones habilitadas**:
   - `unaccent` y `pg_trgm` (habilitadas en `2026_11_20_000001_enable_postgres_extensions.php`).
2. **Índices únicos parciales / compuestos**:
   - `category_profile`: Índice único parcial `category_profile_one_primary_per_profile` sobre `(profile_id) WHERE is_primary` (garantiza una sola categoría principal por perfil).
   - `profile_locations`: Índice único parcial `profile_locations_one_primary_per_profile` sobre `(profile_id) WHERE is_primary` (garantiza una sola ubicación principal por perfil).
   - `profile_contacts`: Índice único parcial `profile_contacts_one_primary_per_channel` sobre `(profile_id, channel) WHERE is_primary` (garantiza un solo contacto principal por canal y perfil).
   - `opportunity_applications`: Restricción única compuesta `opportunity_applications_once_per_profile` sobre `(opportunity_id, applicant_profile_id)`.
