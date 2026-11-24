# Dominio: Usuarios y Autenticación

Este dominio gestiona la identidad, credenciales, sesiones y control de acceso de las personas que operan dentro de la plataforma. Además de la autenticación tradicional (contraseña + 2FA TOTP) y autenticación moderna sin contraseña (**WebAuthn / Passkeys**), implementa un **flujo de admisión y aprobación de cuentas** para asegurar que solo miembros verificados accedan a las funcionalidades privadas de la comunidad empresarial.

---

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    users ||--o{ users : "approves (approved_by)"
    users ||--o{ passkeys : "has"
    users ||--o{ sessions : "has"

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
```

> **Referencias desde otros dominios hacia `users`:**
> * **[[DB-Dominio-Perfiles-y-Directorio]]:** La tabla `profiles` referencia a `users.id` mediante `user_id` (propietario o administrador del perfil empresarial).
> * **[[DB-Dominio-Oportunidades]]:** La tabla `opportunities` referencia a `users.id` mediante `reviewed_by` (moderador que aprueba o rechaza la oportunidad), y `opportunity_applications` referencia a `users.id` mediante `submitted_by_user_id` (usuario que envió la postulación).

---

## Detalle de Tablas del Dominio

| Tabla | Rol en el Dominio |
| :--- | :--- |
| **`users`** | Entidad raíz de identidad. Almacena datos de cuenta, configuración de doble factor (`two_factor_*`), rol (`role`, por defecto `member`) y el estado de admisión (`approval_status`, por defecto `pending`). |
| **`passkeys`** | Credenciales WebAuthn/FIDO2 asociadas a un usuario (`user_id`). Permite iniciar sesión con biometría o llaves de seguridad físicas (`credential_id` único y `credential` en JSON). |
| **`sessions`** | Almacén de sesiones HTTP activas de Laravel. Permite invalidar sesiones remotamente, auditar IP/User-Agent y rastrear `last_activity`. `user_id` es `nullable` para soportar sesiones de invitados. |
| **`password_reset_tokens`** | Tokens temporales indexados por `email` (PK) para el flujo de recuperación de contraseña. |

---

## Relaciones y Consultas Frecuentes

### 1. Autorelación de Aprobación de Usuarios (`users.approved_by -> users.id`)
Cuando un usuario se registra, su cuenta inicia con `approval_status = 'pending'`. Un usuario con permisos administrativos revisa la solicitud:
* Si es **aprobado**, se actualiza `approval_status`, se registra el ID del administrador en `approved_by` y la marca de tiempo en `approved_at`.
* Si es **rechazado**, se documenta el motivo en `rejection_reason`.
* **Consulta típica:** Listar usuarios pendientes de aprobación (`WHERE approval_status = 'pending' ORDER BY created_at ASC`) o auditar qué administrador aprobó a cada miembro mediante un `LEFT JOIN users AS approver ON users.approved_by = approver.id`.

### 2. Autenticación Multi-Dispositivo con Passkeys (`users -> passkeys`)
Un usuario puede registrar múltiples llaves de acceso (ej. TouchID en laptop, llave YubiKey, teléfono móvil):
* Durante el login WebAuthn, se busca la credencial por `credential_id` (`UK`), se valida la firma criptográfica contra el JSON `credential` y se actualiza `last_used_at`.

### 3. Gestión de Sesiones Activas (`users -> sessions`)
La relación `1:N` entre `users` y `sessions` permite:
* Mostrar al usuario en su panel de seguridad todas sus sesiones abiertas (`ip_address`, `user_agent`, `last_activity`).
* Cerrar todas las sesiones activas de un usuario (por ejemplo, si su cuenta es suspendida o rechazada) ejecutando `DELETE FROM sessions WHERE user_id = ?`.
