# Dominio: Catálogos y Geografía

Este dominio concentra los **datos maestros, taxonomías y catálogos geográficos** que sirven como base de clasificación estandarizada para los perfiles empresariales y su oferta comercial. Mantener estas tablas desacopladas garantiza integridad referencial en filtros de búsqueda, navegación por directorios y segmentación regional.

---

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    countries ||--o{ regions : "has (country_code)"
    categories ||--o{ categories : "subcategories (parent_id)"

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
```

> **Referencias desde otros dominios hacia estos catálogos:**
> * **[[DB-Dominio-Perfiles-y-Directorio]]:**
>   * `profiles.member_type_id` referencia a `member_types.id`.
>   * `category_profile.category_id` y `offerings.category_id` referencian a `categories.id`.
>   * `profile_locations.country_code` referencia a `countries.code` y `profile_locations.region_id` referencia a `regions.id`.

---

## Detalle de Tablas del Dominio

| Tabla | Rol en el Dominio |
| :--- | :--- |
| **`countries`** | Catálogo de países. Además de su `id` (`bigint`), define `code` (`char(2)`, único, estándar ISO 3166-1 alpha-2, ej. `MX`) que se utiliza directamente como clave foránea natural en tablas dependientes. |
| **`regions`** | Divisiones administrativas o estados/provincias asociados a un país mediante `country_code` (`countries.code`). Su columna `code` (`len: 6`, único) sigue el formato ISO 3166-2 (ej. `MX-JAL`, `MX-CMX`). |
| **`member_types`** | Tipología de miembros del directorio (ej. Empresa, Consultor, Asociación). Incluye `name` (singular), `plural_name` (para encabezados y listados en UI) y `slug` único para rutas amigables. |
| **`categories`** | Taxonomía jerárquica de sectores, giros o categorías de negocio y servicios. Soporta niveles padre-hijo mediante la auto-relación `parent_id`. |

---

## Relaciones y Consultas Frecuentes

### 1. Árbol Jerárquico de Categorías (`categories.parent_id -> categories.id`)
La tabla `categories` modela tanto categorías raíz como subcategorías mediante su clave foránea reflexiva `parent_id`:
* **Categorías raíz (nivel superior):** Registros donde `parent_id IS NULL`.
* **Subcategorías:** Registros donde `parent_id` apunta al `id` de su categoría padre.
* **Consultas frecuentes:**
  * Obtener el árbol de navegación principal cargando categorías con `WHERE parent_id IS NULL` junto con sus subcategorías (`children`).
  * Resolver una categoría en rutas SEO mediante su `slug` único (`WHERE slug = ?`).

### 2. Relación País – Región por Código ISO (`countries.code <- regions.country_code`)
A diferencia de las claves foráneas numéricas convencionales, `regions` se vincula con `countries` a través de `country_code` (`char(2)`):
* **Ventaja:** Permite filtrar regiones por país directamente con el código ISO (ej. `WHERE country_code = 'MX'`) sin requerir un `JOIN` adicional con la tabla `countries`.
* Esta misma convención se extiende a `profile_locations` en el dominio [[DB-Dominio-Perfiles-y-Directorio]], donde `country_code` tiene como valor por defecto `'MX'`.

### 3. Clasificación por Tipo de Miembro (`member_types`)
Cada perfil en el directorio pertenece obligatoriamente a un `member_type`:
* Se consulta frecuentemente por `slug` para construir directorios segmentados y usar `plural_name` dinámicamente en la interfaz.
