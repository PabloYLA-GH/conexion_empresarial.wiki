# Wiki — Conexión Empresarial

Bienvenido a la documentación técnica y funcional de **Conexión Empresarial**, una plataforma diseñada para conectar miembros, organizaciones y empresas a través de un directorio curado y un mercado de oportunidades de negocio.

Esta Wiki es el punto central de referencia para desarrolladores, diseñadores y administradores del proyecto.

---

## Resumen del Proyecto

**Conexión Empresarial** permite a miembros verificados:
* Gestionar **perfiles empresariales o profesionales** con ubicaciones geográficas, canales de contacto con control de visibilidad y catálogo de productos/servicios (*offerings*).
* Explorar un **directorio clasificado** por tipos de miembro, categorías jerárquicas y regiones geográficas.
* Publicar y postularse a **oportunidades comerciales** (requerimientos, ofertas y alianzas) bajo un esquema de admisión y moderación que cuida la calidad y confianza dentro de la comunidad.

### Stack Tecnológico Principal
* **Backend:** Laravel (PHP)
* **Frontend:** React 19 + TypeScript + Inertia.js v3 + Tailwind CSS v4
* **Base de Datos:** PostgreSQL (con extensiones `unaccent` y `pg_trgm` para búsqueda avanzada e índices únicos parciales)
* **Autenticación:** Laravel Fortify / Sesiones + 2FA (TOTP) + WebAuthn (`passkeys`)

---

## Mapa de Documentación

### 1. Base de Datos y Modelo de Dominio (ERD)
Documentación modular del esquema Entidad-Relación dividida por *Bounded Contexts*:
* **[[DB-Arquitectura-General]]** *(Punto de partida recomendado: convenciones y ERD de alto nivel)*
* **Dominios:**
  * **[[DB-Dominio-Usuarios-y-Autenticacion]]** — Cuentas, flujo de aprobación, sesiones y Passkeys.
  * **[[DB-Dominio-Catalogos-y-Geografia]]** — Países, regiones, tipos de miembro y categorías jerárquicas.
  * **[[DB-Dominio-Perfiles-y-Directorio]]** — Perfiles, ubicaciones, contactos, ofertas y analítica de clics.
  * **[[DB-Dominio-Oportunidades]]** — Publicación de oportunidades, moderación y postulaciones.
  * **[[DB-Dominio-Infraestructura]]** — Caché, bloqueos y colas de trabajos de Laravel.

---

### 2. Arquitectura y Frontend (`ARQ-*`)
* **[[ARQ-Enrutador-File-Based-y-Layouts]]** — Enrutador automático basado en archivos (`resources/js/pages`), grupos de middlewares `(auth)` / `(guest)`, rutas dinámicas `[param]` y resolución jerárquica de layouts (`_layout.tsx`).

---

### 3. Próximas Secciones del Proyecto *(En construcción)*
A medida que crezca la documentación, se irán incorporando nuevas páginas siguiendo prefijos por área:
* **Arquitectura y Backend (`ARQ-*`):** Estructura de módulos, políticas de autorización, flujos de moderación y servicios.
* **Guía de Desarrollo (`DEV-*`):** Configuración del entorno local, estándares de código, ejecución de migraciones y pruebas automatizadas.
* **Producto y Reglas de Negocio (`PRD-*`):** Flujos de usuario, visibilidad de perfiles (*low profile*, perfiles destacados) y ciclo de vida de oportunidades.
