# Enrutador File-Based y Sistema de Layouts (Inertia + React)

Esta página documenta la arquitectura de **File-Based Routing** y **Resolución Jerárquica de Layouts** implementada en **Conexión Empresarial**. Su objetivo es eliminar el registro manual de páginas tanto en Laravel (`routes/web.php`) como en React (`resources/js/app.tsx`), ofreciendo una experiencia de desarrollo estilo **Next.js App Router** sin paquetes ni dependencias externas adicionales.

---

## 1. Visión General del Flujo

El sistema conecta automáticamente los archivos `.tsx` creados dentro de `resources/js/pages/` con el enrutador de **Laravel**, **Laravel Wayfinder** (generación de rutas tipadas en TypeScript) e **Inertia.js v3**:

```mermaid
flowchart LR
    A["resources/js/pages/**/*.tsx"] --> B["routes/web.php (Auto-Discovery)"]
    A --> C["resources/js/app.tsx (_layout.tsx Resolver)"]
    B --> D["Rutas GET + Middlewares en Laravel"]
    D --> E["Laravel Wayfinder (@/routes)"]
    C --> F["Árbol de Layouts en React"]
```

Al crear un archivo en `resources/js/pages/`:
1. **Laravel (`routes/web.php`)** lo descubre automáticamente, deduce su URI, sus parámetros dinámicos, su nombre de ruta y sus middlewares según la carpeta donde se encuentre.
2. **Inertia + Vite (`resources/js/app.tsx`)** resuelve el componente y lo envuelve automáticamente con el `_layout.tsx` más cercano en su jerarquía de carpetas.
3. **Laravel Wayfinder** genera el helper tipado en `resources/js/routes/` para poder enlazar a la página desde React con autocompletado.

---

## 2. Convenciones de Archivos y Carpetas (`resources/js/pages/`)

Todas las páginas viven dentro de `resources/js/pages/` y siguen convenciones en **inglés**:

| Regla / Convención | Ejemplo de Archivo en `resources/js/pages/` | URI Generada en Laravel | Nombre de Ruta (`route()`) | Middleware Aplicado |
| :--- | :--- | :--- | :--- | :--- |
| **Índice raíz** (`index.tsx`) | `index.tsx` | `GET /` | `index` | `web` |
| **Página estática** | `directory.tsx` | `GET /directory` | `directory` | `web` |
| **Índice de subcarpeta** | `companies/index.tsx` | `GET /companies` | `companies.index` | `web` |
| **Parámetro dinámico** (`[param]`) | `companies/[slug].tsx` | `GET /companies/{slug}` | `companies.slug` | `web` |
| **Grupo de middleware** (`(mw)`) | `(auth)/dashboard.tsx` | `GET /dashboard` | `dashboard` | `web`, `auth` |
| **Grupo con múltiples middlewares** | `(auth,verified)/billing.tsx` | `GET /billing` | `billing` | `web`, `auth`, `verified` |
| **Grupo guest anidado** | `(guest)/registration/pending.tsx` | `GET /registration/pending` | `registration.pending` | `web`, `guest` |
| **Archivos privados / Layouts** (`_*`) | `_layout.tsx` / `_components/card.tsx` | *(Ignorado por el router)* | — | — |

---

## 3. Grupos de Rutas y Middlewares `(middleware)`

Inspirado en los *Route Groups* de Next.js, cualquier carpeta cuyo nombre esté entre paréntesis —por ejemplo `(auth)` o `(guest)`— cumple tres funciones simultáneas:

1. **No altera la URL pública:** El segmento `(auth)` o `(guest)` se omite al construir la URI y el nombre de la ruta.
   * Ejemplo: `resources/js/pages/(auth)/dashboard.tsx` genera la ruta `GET /dashboard` con nombre `dashboard`.
2. **Inyecta Middlewares de Laravel automáticamente:** El contenido entre paréntesis se asigna como middleware de la ruta en Laravel.
   * `(auth)` aplica `->middleware(['auth'])`.
   * `(guest)` aplica `->middleware(['guest'])`.
   * Si se requieren varios middlewares, se separan por coma: `(auth,verified)` aplica `->middleware(['auth', 'verified'])`.
3. **Agrupa un Layout compartido (`_layout.tsx`):** Permite que todas las pantallas dentro de `(auth)/` compartan el layout del panel privado (`AppLayout`), mientras que las de `(guest)/` o la raíz comparten sus propios layouts.

---

## 4. Parámetros Dinámicos `[param]`

Para crear rutas con parámetros en la URL, nombra el archivo o carpeta usando corchetes `[nombre]`:

* **Archivo:** `resources/js/pages/directory/[slug].tsx`
* **Ruta registrada:** `GET /directory/{slug}` (nombre: `directory.slug`)
* **Orden de prioridad:** El escáner en `routes/web.php` ordena y registra primero todas las rutas estáticas antes que las rutas dinámicas (`[param]`), evitando que `/directory/{slug}` intercepte rutas estáticas como `/directory/featured`.
* **Inyección automática de Props:** El auto-router pasa automáticamente `$request->route()->parameters()` a `inertia()`, por lo que tu componente de React recibe el parámetro directamente en sus props:

```tsx
// resources/js/pages/directory/[slug].tsx
import { Head } from '@inertiajs/react';

export default function ProfileDetail({ slug }: { slug: string }) {
    return (
        <>
            <Head title={`Perfil ${slug}`} />
            <div>Viendo el perfil: {slug}</div>
        </>
    );
}
```

---

## 5. Convivencia con Rutas Explícitas y Laravel Fortify

El auto-router en `routes/web.php` se ejecuta **después** de que Laravel Fortify y `routes/settings.php` hayan registrado sus rutas:

1. Antes de escanear `resources/js/pages/`, el router toma una instantánea (`$registeredUris`) de todas las rutas `GET` que ya fueron declaradas explícitamente.
2. Si un archivo en `resources/js/pages/` coincide con una URI que ya existe (por ejemplo, `pages/(guest)/login.tsx` cuya URI `/login` ya fue registrada por **Laravel Fortify** con sus propios datos e inyección de catálogos), **el auto-router respeta la ruta existente y no la sobrescribe**.
3. De esta manera:
   * Los archivos en `resources/js/pages/(guest)/` (`login.tsx`, `register.tsx`, `forgot-password.tsx`, `reset-password/[token].tsx`) reflejan exactamente la URL real donde viven (`/login`, `/register`, `/forgot-password`, `/reset-password/{token}`).
   * Si una pantalla necesita lógica de negocio compleja desde el backend antes de renderizar, puedes definir su ruta o controlador explícitamente antes del bloque de auto-descubrimiento (o consumir datos mediante endpoints bajo `/api/*`).

---

## 6. Sistema Jerárquico de Layouts (`_layout.tsx`)

En `resources/js/app.tsx` no existe ningún `switch` con nombres de páginas. En su lugar, se utiliza `import.meta.glob('./pages/**/_layout.tsx')` para resolver el layout de forma jerárquica desde la carpeta más específica hacia la raíz `resources/js/pages/_layout.tsx`.

### Estructura actual de `_layout.tsx`

```text
resources/js/pages/
├── _layout.tsx                      # Exporta PublicLayout (Layout por defecto para páginas públicas)
├── index.tsx                        # Usa PublicLayout (heredado de pages/_layout.tsx)
├── directory.tsx                    # Usa PublicLayout
├── connections.tsx                  # Usa PublicLayout
├── coming-soon.tsx                  # Usa PublicLayout
├── welcome.tsx                      # Define Welcome.layout = null (sin layout)
├── (guest)/
│   ├── _layout.tsx                  # Exporta AuthLayout
│   ├── login.tsx                    # Sobrescribe con Login.layout = PublicLayout
│   ├── register.tsx                 # Sobrescribe con Register.layout = PublicLayout
│   ├── forgot-password.tsx          # Sobrescribe con ForgotPassword.layout = PublicLayout
│   ├── two-factor-challenge.tsx     # Usa AuthLayout (heredado de (guest)/_layout.tsx)
│   ├── reset-password/
│   │   └── [token].tsx              # Usa AuthLayout + props de título/descripción
│   └── registration/
│       └── pending.tsx              # Sobrescribe con RegistrationPending.layout = PublicLayout
└── (auth)/
    ├── _layout.tsx                  # Exporta AppLayout
    ├── dashboard.tsx                # Usa AppLayout (heredado) + breadcrumbs
    └── settings/
        ├── _layout.tsx              # Exporta [AppLayout, SettingsLayout] (Layouts anidados)
        ├── profile.tsx              # Usa [AppLayout, SettingsLayout] + breadcrumbs
        ├── security.tsx             # Usa [AppLayout, SettingsLayout] + breadcrumbs
        └── appearance.tsx           # Usa [AppLayout, SettingsLayout] + breadcrumbs
```

### Cómo funciona la resolución de Layouts

1. **Herencia por carpeta (`_layout.tsx`):**
   Cualquier carpeta puede tener un archivo `_layout.tsx` que exporte por defecto un componente de layout (ej. `export default AppLayout;`) o un arreglo de layouts anidados (ej. `export default [AppLayout, SettingsLayout];`). Todas las páginas dentro de esa carpeta y sus subcarpetas lo heredarán automáticamente.
2. **Paso de props al layout desde la página (`Component.layout = { ... }`):**
   En Inertia v3, si una página define un objeto plano en `.layout` (como `breadcrumbs`), Inertia conserva el `_layout.tsx` resuelto por su carpeta y le inyecta esas props:
   ```tsx
   // resources/js/pages/(auth)/dashboard.tsx
   Dashboard.layout = {
       breadcrumbs: [{ title: 'Dashboard', href: dashboard() }],
   };
   ```
3. **Sobrescritura de layout en una página específica (`Component.layout = OtroLayout`):**
   Si una página individual dentro de una carpeta necesita un layout distinto al `_layout.tsx` de su carpeta (o ningún layout), puede asignarlo directamente en el componente:
   ```tsx
   // Usar otro layout específico
   Login.layout = PublicLayout;

   // O desactivar el layout por completo
   Welcome.layout = null;
   ```

---

## 7. Guía Rápida: ¿Cómo crear una nueva pantalla?

### Caso A: Nueva página pública (con `PublicLayout`)
1. Crea el archivo `resources/js/pages/contact.tsx`:
   ```tsx
   import { Head } from '@inertiajs/react';

   export default function Contact() {
       return (
           <>
               <Head title="Contacto" />
               <main>Contenido de contacto</main>
           </>
       );
   }
   ```
2. ¡Eso es todo! Ya está disponible en `GET /contact` con `PublicLayout` y nombre de ruta `contact`.

### Caso B: Nueva página privada del panel (con middleware `auth` y `AppLayout`)
1. Crea el archivo dentro de `resources/js/pages/(auth)/`, por ejemplo `resources/js/pages/(auth)/reports/index.tsx`.
2. Automáticamente:
   * **URL:** `GET /reports`
   * **Nombre de ruta:** `reports.index`
   * **Middleware:** `auth`
   * **Layout:** `AppLayout`

### Caso C: Regenerar helpers tipados de Wayfinder
Si tienes `npm run dev` (`vp dev`) corriendo, el plugin `@laravel/vite-plugin-wayfinder` regenerará las rutas en TypeScript automáticamente. Si necesitas regenerarlas manualmente por consola:
```bash
php artisan wayfinder:generate --with-form
```
