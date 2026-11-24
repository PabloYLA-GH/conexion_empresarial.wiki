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
* **Base de Datos:** PostgreSQL (con extensiones `unaccent` y `pg_trgm` para búsqueda avanzada e índices únicos parciales)
* **Autenticación:** Laravel Fortify / Sesiones + 2FA (TOTP) + WebAuthn (`passkeys`)

---

## Mapa de Documentación

### 1. Base de Datos y Modelo de Dominio (ERD)
Documentación modular del esquema Entidad-Relación dividida por *Bounded Contexts*:
* **[[DB-Arquitectura-General|Arquitectura General y Convenciones de Base de Datos]]** *(Punto de partida recomendado: convenciones y ERD de alto nivel)*
* **Dominios:**
  * [[DB-Dominio-Usuarios-y-Autenticacion|Usuarios y Autenticación]] — Cuentas, flujo de aprobación, sesiones y Passkeys.
  * [[DB-Dominio-Catalogos-y-Geografia|Catálogos y Geografía]] — Países, regiones, tipos de miembro y categorías jerárquicas.
  * [[DB-Dominio-Perfiles-y-Directorio|Perfiles y Directorio]] — Perfiles, ubicaciones, contactos, ofertas y analítica de clics.
  * [[DB-Dominio-Oportunidades|Oportunidades de Negocio]] — Publicación de oportunidades, moderación y postulaciones.
  * [[DB-Dominio-Infraestructura|Infraestructura del Sistema]] — Caché, bloqueos y colas de trabajos de Laravel.

---

### 2. Próximas Secciones del Proyecto *(En construcción)*
A medida que crezca la documentación, se irán incorporando nuevas páginas siguiendo prefijos por área:
* **Arquitectura y Backend (`ARQ-*`):** Estructura de módulos, políticas de autorización, flujos de moderación y servicios.
* **Guía de Desarrollo (`DEV-*`):** Configuración del entorno local, estándares de código, ejecución de migraciones y pruebas automatizadas.
* **Producto y Reglas de Negocio (`PRD-*`):** Flujos de usuario, visibilidad de perfiles (*low profile*, perfiles destacados) y ciclo de vida de oportunidades.
