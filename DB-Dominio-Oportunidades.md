# Dominio: Oportunidades de Negocio

Este dominio modela el **mercado de oportunidades comerciales** dentro de la comunidad empresarial. Permite que los perfiles publiquen requerimientos de compra, ofertas, alianzas o proyectos (`opportunities`), que dichas publicaciones pasen por un flujo de moderación administrativa y que otros perfiles empresariales se postulen o respondan formalmente (`opportunity_applications`).

---

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    users ||--o{ opportunities : "reviews (reviewed_by)"
    users ||--o{ opportunity_applications : "submits (submitted_by_user_id)"

    profiles ||--o{ opportunities : "publishes"
    profiles ||--o{ opportunity_applications : "applies (applicant_profile_id)"

    opportunities ||--o{ opportunity_applications : "receives"

    %% Entidades Externas Simplificadas
    users {
        bigint id PK "EXTERNAL -> DB-Dominio-Usuarios-y-Autenticacion"
    }

    profiles {
        bigint id PK "EXTERNAL -> DB-Dominio-Perfiles-y-Directorio"
    }

    %% Entidades del Dominio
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

    classDef external fill:#1e293b,color:#f8fafc,stroke:#64748b,stroke-dasharray: 5 5
    class users,profiles external
```

> **Enlaces a Dominios Externos Referenciados:**
> * **`profiles`**: Definida en **[[DB-Dominio-Perfiles-y-Directorio]]**.
> * **`users`**: Definida en **[[DB-Dominio-Usuarios-y-Autenticacion]]**.

---

## Restricciones Especiales de PostgreSQL

* **Una sola postulación por perfil y oportunidad (`opportunity_applications`):**
  * Restricción única compuesta: `opportunity_applications_once_per_profile` sobre `(opportunity_id, applicant_profile_id)`.
  * Impide a nivel de base de datos que un mismo perfil empresarial envíe postulaciones duplicadas a la misma oportunidad de negocio.

---

## Relaciones y Consultas Frecuentes

### 1. Publicación, Vigencia y Moderación de Oportunidades (`opportunities`)
Toda oportunidad es publicada en nombre de un perfil empresarial (`profile_id -> profiles.id`) y se clasifica mediante dos ejes semánticos:
* **`kind` (`max: 30`) y `direction` (`max: 30`):** Definen la naturaleza de la oportunidad y si el perfil está demandando (buscando proveedor/socio) u ofreciendo una capacidad.
* **Doble estado (Operativo vs. Moderación):**
  * `status` (`default: open`): Estado comercial u operativo de la oportunidad (ej. abierta o cerrada), complementado con la fecha de expiración `expires_at` (`date`, nullable) y borrado lógico `deleted_at`.
  * `moderation_status` (`default: pending`): Controla la revisión administrativa previa a su exposición pública. Cuando un moderador la revisa, se registra su usuario en `reviewed_by` (`users.id`), la fecha en `approved_at` o la causa de rechazo en `rejection_reason`.
* **Consulta típica del tablón de oportunidades activas:**
  * Filtrar por `deleted_at IS NULL`, `status = 'open'`, `moderation_status = 'approved'` (o estado aprobado equivalente) y `(expires_at IS NULL OR expires_at >= CURRENT_DATE)`.

### 2. Postulación a una Oportunidad (`opportunity_applications`)
Cuando un miembro se interesa en una oportunidad publicada por otro perfil:
* Se registra en `opportunity_applications` vinculando la oportunidad (`opportunity_id`) con el perfil postulante (`applicant_profile_id -> profiles.id`).
* Además, se guarda auditoría de qué usuario concreto ejecutó la acción en `submitted_by_user_id` (`nullable -> users.id`), junto con su mensaje de propuesta (`message`) y el estado de la postulación (`status`, por defecto `pending`).
* **Consultas frecuentes:**
  * **Bandeja de entrada del publicador:** Obtener todas las postulaciones recibidas en las oportunidades de un perfil (`JOIN opportunities ON ... WHERE opportunities.profile_id = ?`), cargando los datos del perfil postulante (`applicant_profile_id`).
  * **Historial de postulaciones enviadas:** Consultar todas las aplicaciones donde `applicant_profile_id = ?` para dar seguimiento a su `status`.
