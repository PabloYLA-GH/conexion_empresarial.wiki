# Enrutador File-Based y Sistema de Layouts

Este documento especifica el diseño y las reglas del mecanismo de **File-Based Routing** y **Resolución Jerárquica de Layouts** sobre **Laravel**, **Inertia.js** y **React**. El sistema elimina la declaración imperativa de rutas de vistas en el backend y el mapeo manual de contenedores visuales en el frontend, derivando ambos directamente de la topología del sistema de archivos.

---

## 1. Arquitectura del Flujo

El sistema opera en dos fases complementarias a partir del árbol de directorios de páginas (`resources/js/pages/`):

```mermaid
flowchart LR
    A["Árbol de Archivos (.tsx)"] --> B["Descubrimiento de Rutas (Backend)"]
    A --> C["Resolución de Layouts (Frontend)"]
    B --> D["Registro de Rutas HTTP GET + Middlewares"]
    D --> E["Generación de Contratos de Rutas Tipadas"]
    C --> F["Composición Jerárquica de Layouts"]
```

1. **Fase de Descubrimiento (Servidor):** El enrutador escanea recursivamente el directorio de páginas, transforma la ruta relativa de cada archivo en una URI HTTP `GET`, extrae los middlewares declarados en los segmentos de agrupación y asigna un identificador de ruta canónico.
2. **Fase de Envoltorio Visual (Cliente / SSR):** El cliente de Inertia intercepta el identificador del componente resuelto y recorre sus segmentos hacia arriba buscando definiciones `_layout.tsx` para envolver la vista.

---

## 2. Reglas de Transformación de Rutas

Cada archivo con extensión `.tsx` ubicado dentro del directorio base de páginas se evalúa bajo las siguientes reglas sintácticas:

| Token / Patrón en Ruta de Archivo | Transformación de URI | Transformación de Nombre de Ruta | Efecto en Middlewares |
| :--- | :--- | :--- | :--- |
| `index.tsx` (en raíz) | `/` | `index` | Ninguno adicional |
| `<segment>/<page>.tsx` | `/<segment>/<page>` | `<segment>.<page>` | Ninguno adicional |
| `<segment>/index.tsx` | `/<segment>` | `<segment>.index` | Ninguno adicional |
| `[<param>].tsx` | `{<param>}` | `<param>` | Ninguno adicional |
| `(<middleware>)/` | *(Omitido de la URI)* | *(Omitido del nombre)* | Agrega `<middleware>` |
| `(<mw-a>,<mw-b>)/` | *(Omitido de la URI)* | *(Omitido del nombre)* | Agrega `<mw.a>` y `<mw.b>` |
| `_<name>.tsx` o `_<folder>/*` | *(Excluido del registro)* | *(Excluido del registro)* | — |

---

## 3. Especificación de Patrones del Sistema de Archivos

### 3.1. Archivos Índice (`index.tsx`)
Un archivo llamado `index.tsx` representa la raíz del directorio que lo contiene. Al construir la URI, el sufijo `/index` (o `index` si se encuentra en el nivel superior) se elimina, exponiendo la ruta limpia del directorio padre.

### 3.2. Segmentos Dinámicos (`[<param>]`)
Cualquier nombre de archivo o carpeta delimitado por corchetes `[` y `]` se traduce en un parámetro de ruta obligatorio de Laravel `{<param>}`:

* **Prioridad de evaluación:** El motor de descubrimiento clasifica todos los archivos detectados antes de registrarlos, garantizando que las rutas estáticas se evalúen siempre antes que las rutas parametrizadas en el mismo nivel jerárquico.
* **Inyección de parámetros:** Todos los parámetros capturados en la URI por el enrutador HTTP se inyectan automáticamente como propiedades (*props*) de primer nivel en el componente renderizado.

```tsx
// Definición genérica de página con parámetro dinámico [<param>].tsx
export default function DynamicPage({ param }: { param: string }) {
    return <div>{param}</div>;
}
```

### 3.3. Grupos de Rutas y Middlewares (`(<middleware>)`)
Cualquier directorio delimitado por paréntesis `(` y `)` actúa como un grupo lógico de enrutamiento:

1. **Transparencia de URI y Nombre:** El segmento entre paréntesis se descarta por completo al calcular tanto la URI pública como el nombre canónico de la ruta.
2. **Asignación de Middlewares:** El identificador dentro de los paréntesis se registra como middleware de la ruta resultante.
   * **Múltiples middlewares:** Se expresan separados por comas dentro del mismo paréntesis: `(<mw1>,<mw2>)`.
   * **Notación con puntos:** Dado que el buscador de vistas convierte puntos (`.`) en separadores de directorio (`/`), los nombres de middleware que contienen puntos se escriben utilizando guiones medios (`-`) en el nombre de la carpeta; el motor los normaliza automáticamente a puntos al registrar el middleware (`<namespace>-<action>` → `<namespace>.<action>`).
3. **Anidamiento:** Si una página se encuentra dentro de múltiples carpetas con paréntesis en distintos niveles, la ruta hereda la unión de todos los middlewares declarados en su rama.

### 3.4. Archivos Privados y de Sistema (`_*`)
Todo archivo o directorio cuyo nombre comience con un guion bajo (`_`) es ignorado por el escáner de rutas HTTP. Este prefijo se reserva para archivos de configuración visual (`_layout.tsx`) o módulos internos colocados junto a las páginas.

---

## 4. Precedencia y Coexistencia con Rutas Explícitas

El motor de auto-descubrimiento opera bajo un principio de **no colisión**:

1. Las rutas explícitas del servidor (controladores personalizados, paquetes de autenticación, redirecciones o endpoints de API) se cargan **antes** de ejecutar el escáner de archivos.
2. El escáner indexa todas las URIs `GET` previamente registradas.
3. Si un archivo del árbol de páginas produce una URI que ya existe en la tabla de rutas, el escáner omite su registro y preserva intacta la definición explícita.

Esto permite mantener los archivos de vista organizados en la ruta exacta que representa su URL final (incluyendo su carpeta de grupo y su `_layout.tsx`), incluso cuando la respuesta HTTP es servida por un controlador externo o paquete de terceros.

---

## 5. Resolución Jerárquica de Layouts (`_layout.tsx`)

El sistema de vistas desacopla la asignación de layouts del punto de entrada de la aplicación mediante resolución ascendente por directorio.

### 5.1. Algoritmo de Resolución
Cuando se renderiza una página cuyo identificador relativo es `segment_1/segment_2/.../page`:

```mermaid
flowchart TD
    A["Solicitud de renderizado: a/b/page"] --> B{"¿El componente define Page.layout?"}
    B -- "Sí (Componente o null)" --> C["Usa el layout explícito del componente"]
    B -- "No (o define solo objeto de props)" --> D{"¿Existe ./pages/a/b/_layout.tsx?"}
    D -- "Sí" --> E["Aplica ./pages/a/b/_layout.tsx"]
    D -- "No" --> F{"¿Existe ./pages/a/_layout.tsx?"}
    F -- "Sí" --> G["Aplica ./pages/a/_layout.tsx"]
    F -- "No" --> H["Aplica ./pages/_layout.tsx (Raíz)"]
```

1. El cliente divide la ruta interna del componente en segmentos de directorio.
2. Busca un archivo `_layout.tsx` comenzando por el directorio inmediato del componente y ascendiendo nivel por nivel hasta llegar a `./pages/_layout.tsx`.
3. El primer `_layout.tsx` encontrado en ese recorrido ascendente se aplica como contenedor visual de la página.

### 5.2. Contratos de Exportación en `_layout.tsx`

Un archivo `_layout.tsx` puede exportar por defecto:

* **Un único componente de Layout:**
  ```tsx
  export default PrimaryLayout;
  ```
* **Una tupla o lista de Layouts anidados** (se componen de afuera hacia adentro):
  ```tsx
  export default [OuterLayout, InnerLayout];
  ```

### 5.3. Interacción entre la Página y el Layout

Cada componente de página puede interactuar con el sistema de layouts mediante su propiedad estática `.layout`:

1. **Inyección de propiedades al layout heredado:**
   Si `.layout` es un objeto plano de propiedades (sin componente), el sistema mantiene el `_layout.tsx` resuelto por su carpeta y le inyecta dichas propiedades:
   ```tsx
   PageComponent.layout = {
       title: 'Section Title',
   };
   ```
2. **Sustitución de layout a nivel de página:**
   Si `.layout` es un componente (o un arreglo `[LayoutComponent, { ...props }]`), sustituye al `_layout.tsx` de la carpeta únicamente para esa página:
   ```tsx
   PageComponent.layout = AlternativeLayout;
   ```
3. **Desactivación de layout:**
   Asignar `null` renderiza la página sin ningún contenedor superior:
   ```tsx
   PageComponent.layout = null;
   ```
