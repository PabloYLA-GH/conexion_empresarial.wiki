# Dominio: Perfiles y Directorio

Este dominio constituye el **núcleo del directorio empresarial**. Gestiona la identidad pública o semipública de las organizaciones y miembros (`profiles`), su clasificación sectorial (`category_profile`), sus sedes o ubicaciones geográficas (`profile_locations`), sus medios de contacto (`profile_contacts`), su catálogo de productos o servicios (`offerings`) y la telemetría de interacciones de contacto (`contact_clicks`).

---

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    users ||--o{ profiles : "owns (user_id)"
    member_types ||--o{ profiles : "classifies"

    categories ||--o{ category_profile : "categorizes"
    categories ||--o{ offerings : "categorizes"

    countries ||--o{ profile_locations : "located in (country_code)"
    regions ||--o{ profile_locations : "located in (region_id)"

    profiles ||--o{ category_profile : "belongs to"
    profiles ||--o{ profile_locations : "has"
    profiles ||--o{ profile_contacts : "has"
    profiles ||--o{ offerings : "offers"
    profiles ||--o{ contact_clicks : "receives"

    %% Entidades Externas Simplificadas
    users {
        bigint id PK "EXTERNAL -> DB-Dominio-Usuarios-y-Autenticacion"
    }

    member_types {
        bigint id PK "EXTERNAL -> DB-Dominio-Catalogos-y-Geografia"
    }

    categories {
        bigint id PK "EXTERNAL -> DB-Dominio-Catalogos-y-Geografia"
    }

    countries {
        bigint id PK
        char code UK "EXTERNAL (len: 2) -> DB-Dominio-Catalogos-y-Geografia"
    }

    regions {
        bigint id PK "EXTERNAL -> DB-Dominio-Catalogos-y-Geografia"
    }

    %% Entidades del Dominio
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

    contact_clicks {
        bigint id PK
        bigint profile_id FK "profiles.id"
        string channel "max: 20"
        string session_hash "max: 64"
        timestamp created_at
    }

    classDef external fill:#1e293b,color:#f8fafc,stroke:#64748b,stroke-dasharray: 5 5
    class users,member_types,categories,countries,regions external
```

> **Enlaces a Dominios Externos Referenciados:**
> * **`users`**: Definida en **[[DB-Dominio-Usuarios-y-Autenticacion]]**.
> * **`member_types`**, **`categories`**, **`countries`**, **`regions`**: Definidas en **[[DB-Dominio-Catalogos-y-Geografia]]**.
> * **Referencias entrantes desde otros dominios:** En **[[DB-Dominio-Oportunidades]]**, `profiles` participa como publicador de oportunidades (`opportunities.profile_id`) y como postulante (`opportunity_applications.applicant_profile_id`).

---

## Restricciones Especiales e Índices de PostgreSQL

Para garantizar la consistencia del directorio a nivel de motor de base de datos, este dominio utiliza **índices únicos parciales** y extensiones de búsqueda de texto en PostgreSQL:

1. **Una sola categoría principal por perfil (`category_profile`):**
   * Índice único parcial: `category_profile_one_primary_per_profile` sobre `(profile_id) WHERE is_primary`.
   * Permite que un perfil pertenezca a múltiples categorías, pero solo una puede tener `is_primary = true`.
2. **Una sola ubicación principal por perfil (`profile_locations`):**
   * Índice único parcial: `profile_locations_one_primary_per_profile` sobre `(profile_id) WHERE is_primary`.
   * Garantiza que cada perfil tenga a lo sumo una sede/ubicación marcada como principal para mostrar en tarjetas de resumen.
3. **Un solo contacto principal por canal y perfil (`profile_contacts`):**
   * Índice único parcial: `profile_contacts_one_primary_per_channel` sobre `(profile_id, channel) WHERE is_primary`.
   * Permite tener varios contactos del mismo canal (ej. dos teléfonos o dos correos), asegurando que solo uno sea el principal por cada `channel`.
4. **Búsqueda textual tolerante a acentos y errores tipográficos:**
   * Se apoya en las extensiones `unaccent` y `pg_trgm` de PostgreSQL para búsquedas sobre `profiles.name`, `profiles.legal_name`, `profiles.tagline`, `profiles.summary` y `offerings.name`.

---

## Relaciones y Consultas Frecuentes

### 1. Ciclo de Vida, Visibilidad y Destacados de un Perfil (`profiles`)
* **Propiedad opcional (`user_id` nullable):** Un perfil puede ser creado por administración antes de ser reclamado o asignado a un usuario (`user_id IS NULL`), o pertenecer directamente a un usuario registrado (`users.id`).
* **Estados y privacidad:**
  * `status` (por defecto `draft`) y `published_at` controlan si el perfil ya es visible en el directorio.
  * `is_low_profile` (`default: false`) indica perfiles que requieren discreción o visibilidad restringida dentro de la plataforma.
  * `is_featured` (`default: false`) y `featured_order` (`int`, nullable) permiten destacar perfiles en la portada con un ordenamiento curado (`WHERE is_featured = true AND deleted_at IS NULL ORDER BY featured_order ASC`).

### 2. Consulta de Tarjeta de Directorio (Datos Primarios)
Al listar perfiles en el directorio general, no se cargan todas las ubicaciones ni todas las categorías, sino únicamente las marcadas con `is_primary = true`:
* Categoría principal: `JOIN category_profile ON ... AND category_profile.is_primary = true`.
* Ubicación principal: `LEFT JOIN profile_locations ON ... AND profile_locations.is_primary = true`.
* Además, tanto `profile_locations` como `profile_contacts` cuentan con la columna `visibility` (`default: public`) para filtrar datos sensibles según el nivel de acceso del visitante.

### 3. Catálogo de Productos y Servicios (`profiles -> offerings`)
Cada perfil puede registrar lo que ofrece a través de `offerings`:
* Clasificado por `kind` (`max: 20`, ej. producto vs. servicio) y opcionalmente vinculado a una categoría del catálogo global (`category_id -> categories.id`).
* Ordenado en la vista de detalle del perfil mediante `sort_order` (`default: 0`) y protegido con borrado lógico (`deleted_at`).

### 4. Analítica de Interacción con Canales de Contacto (`profiles -> contact_clicks`)
Cuando un visitante hace clic en un botón de contacto (WhatsApp, teléfono, email, sitio web, etc.) de un perfil:
* Se inserta un evento en `contact_clicks` indicando el `profile_id`, el `channel` (`max: 20`) y un `session_hash` (`max: 64`) anónimo para deduplicar clics repetidos en una misma sesión y medir la tracción comercial de cada perfil.
