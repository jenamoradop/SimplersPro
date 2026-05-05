---
name: Simplers Design System
colors:
  surface: '#f9f9ff'
  surface-dim: '#d8d9e3'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3fd'
  surface-container: '#ecedf7'
  surface-container-high: '#e6e7f2'
  surface-container-highest: '#e1e2ec'
  on-surface: '#191b23'
  on-surface-variant: '#424754'
  inverse-surface: '#2e3038'
  inverse-on-surface: '#eff0fa'
  outline: '#727785'
  outline-variant: '#c2c6d6'
  surface-tint: '#005ac2'
  primary: '#0058be'
  on-primary: '#ffffff'
  primary-container: '#2170e4'
  on-primary-container: '#fefcff'
  inverse-primary: '#adc6ff'
  secondary: '#585f6c'
  on-secondary: '#ffffff'
  secondary-container: '#dce2f3'
  on-secondary-container: '#5e6572'
  tertiary: '#924700'
  on-tertiary: '#ffffff'
  tertiary-container: '#b75b00'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#dce2f3'
  secondary-fixed-dim: '#c0c7d6'
  on-secondary-fixed: '#151c27'
  on-secondary-fixed-variant: '#404754'
  tertiary-fixed: '#ffdcc6'
  tertiary-fixed-dim: '#ffb786'
  on-tertiary-fixed: '#311400'
  on-tertiary-fixed-variant: '#723600'
  background: '#f9f9ff'
  on-background: '#191b23'
  surface-variant: '#e1e2ec'
  primary-50: '#EFF6FF'
  primary-100: '#DBEAFE'
  primary-500: '#3B82F6'
  primary-600: '#2563EB'
  primary-700: '#1D4ED8'
  gray-50: '#F9FAFB'
  gray-100: '#F3F4F6'
  gray-200: '#E5E7EB'
  gray-300: '#D1D5DB'
  gray-400: '#9CA3AF'
  gray-500: '#6B7280'
  gray-600: '#4B5563'
  gray-700: '#374151'
  gray-800: '#1F2937'
  gray-900: '#111827'
  success-50: '#ECFDF5'
  success-600: '#059669'
  success-700: '#047857'
  error-50: '#FEF2F2'
  error-600: '#DC2626'
  error-700: '#B91C1C'
  warning-50: '#FFFBEB'
  warning-600: '#D97706'
  warning-700: '#B45309'
  info-50: '#EFF6FF'
  info-600: '#2563EB'
  info-700: '#1D4ED8'
typography:
  metric:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: '1.25'
    letterSpacing: -0.02em
  page-title:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.25'
  subtitle:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '500'
    lineHeight: '1.5'
  body-main:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-secondary:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.25'
    letterSpacing: 0.05em
  hint:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.25'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  base: 16px
  lg: 24px
  xl: 32px
  header-air: 48px
---

# design.md — Sistema de diseño Simplers

> Guía de referencia para todas las decisiones visuales y de UX de Simplers Pro y Simplers Terminal.
> Última actualización: 25 abril 2026

---

## 1. Filosofía de diseño

### Principios fundacionales

**Honestidad sobre marketing visual.**
Cada elemento visual cumple una función. No usamos gradientes, sombras dramáticas, ni decoración por decoración. Si un elemento no comunica algo operativo, no va.

**Confianza por reducción.**
El usuario debe sentir que la app es predecible y simple, no que tiene "muchas cosas". Ocultar complejidad detrás de menús contextuales es preferible a mostrar todo a la vez.

**Densidad apropiada por contexto.**
- Pro puede ser denso (información rápida para decisiones de owner desde escritorio).
- Terminal debe ser espacioso (botones grandes, fácil de pulsar con dedos en tablet, legible de un vistazo).

**Coherencia entre productos.**
Pro, Terminal y Lite comparten el mismo lenguaje visual. Un usuario que usa los tres debe sentir que es el mismo producto, no tres apps distintas.

**Lo que ya funciona, no se rompe.**
Cualquier cambio visual debe ser quirúrgico, no rediseño. Mejor 5 ajustes específicos que 1 rediseño completo.

### Inspiración explícita

- **Linear**: densidad de información y restricción cromática.
- **Stripe Dashboard**: tablas y métricas.
- **Notion**: componentes y patrones de modal.
- **Square POS**: vista de POS de Terminal.
- **Toggl Track**: limpieza visual general.

### Anti-inspiración (qué evitar)

- Apps con muchos colores saturados y gradientes.
- Cards con sombras dramáticas o bordes muy redondeados.
- Iconografía decorativa (íconos solo cuando aportan claridad funcional).
- Diseños "amigables" tipo Duolingo o Mailchimp.
- Apps que se ven como 2015 (Material Design clásico con elevations exageradas).
- Badges con gradientes para llamar atención sobre cosas no críticas.

---

## 2. Sistema de color

### Paleta primaria

```
Azul Simplers (primario):
- 50:  #EFF6FF
- 100: #DBEAFE
- 500: #3B82F6  ← color de acción principal (botones, links)
- 600: #2563EB  ← hover de botón primario
- 700: #1D4ED8  ← active
```

### Escala de grises (la columna vertebral)

```
- 50:  #F9FAFB  ← backgrounds sutiles
- 100: #F3F4F6  ← cards alternados, hover
- 200: #E5E7EB  ← bordes
- 300: #D1D5DB  ← bordes más visibles
- 400: #9CA3AF  ← íconos por defecto, texto deshabilitado
- 500: #6B7280  ← texto secundario
- 600: #4B5563  ← texto cuerpo
- 700: #374151  ← texto principal
- 800: #1F2937  ← títulos
- 900: #111827  ← títulos enfáticos
```

### Colores semánticos (uso restringido)

```
Éxito:
- 50:  #ECFDF5  ← background de badge/alert
- 600: #059669  ← texto/ícono
- 700: #047857  ← borde

Error:
- 50:  #FEF2F2
- 600: #DC2626
- 700: #B91C1C

Advertencia:
- 50:  #FFFBEB
- 600: #D97706
- 700: #B45309

Info:
- 50:  #EFF6FF
- 600: #2563EB
- 700: #1D4ED8
```

### Reglas de uso de color

**Regla 1: el gris es el default de todo.**
Si no tenés razón explícita para usar color, usá gris. Texto, íconos, bordes, backgrounds: todos arrancan en gris.

**Regla 2: los semánticos comunican estado, no decoración.**
- Verde = éxito real (venta confirmada, sync exitosa, stock disponible).
- Rojo = error real o destructivo (eliminar, anular, sin stock).
- Amarillo = advertencia (stock crítico, vencimiento próximo).
- Azul = información o acción primaria.

Nunca usar verde porque "queda lindo" si no comunica éxito. Nunca usar rojo porque "destaca" si no comunica error.

**Regla 3: máximo 3 colores con peso visual por pantalla.**
Si una pantalla tiene 5+ elementos pidiendo atención visual, alguno tiene que bajar a gris. La jerarquía visual se logra por contraste, no por suma de colores.

**Regla 4: gradientes prohibidos.**
No usar `bg-gradient-to-*` salvo en casos excepcionales y aprobados. Los gradientes envejecen mal y comunican "marketing", no "producto serio".

**Regla 5: backgrounds saturados solo para badges pequeños.**
Un fondo `bg-blue-500` está bien para un badge de 30px. Está mal para una card grande. Las áreas grandes van en gris muy claro o blanco.

---

## 3. Tipografía

### Familia tipográfica

**Una sola fuente sans-serif para todo el producto**: Inter (o la que ya estés usando).

```css
font-family: 'Inter', system-ui, -apple-system, sans-serif;
```

Razones:
- Buena legibilidad a todos los tamaños.
- Soporta números tabulares (importante para POS).
- Open source, sin restricciones de licencia.
- Estándar en SaaS modernas.

**No usar fuentes serif, display, o decorativas en ninguna parte.**

### Escala tipográfica (5 tamaños, 3 pesos)

```
Tamaños:
- xs:   12px / 0.75rem  ← labels de cards, etiquetas
- sm:   14px / 0.875rem ← contenido de tablas, body secundario
- base: 16px / 1rem     ← body principal
- lg:   18px / 1.125rem ← subtítulos
- 2xl:  24px / 1.5rem   ← títulos de página
- 3xl:  30px / 1.875rem ← solo para números grandes (métricas)

Pesos:
- normal:    400  ← body, contenido general
- medium:    500  ← subtítulos, énfasis suave
- semibold:  600  ← títulos, números importantes
```

**No usar `font-bold` (700) ni `font-extrabold` (800).** Para énfasis usar `semibold`. El bold se reserva para muy pocos casos puntuales.

### Patrones tipográficos por contexto

```jsx
// Título de página
<h1 className="text-2xl font-semibold text-gray-900">Inventario</h1>

// Label de card de métrica
<p className="text-xs uppercase tracking-wide text-gray-500">Total en Stock</p>

// Valor de métrica grande
<p className="text-3xl font-semibold text-gray-900">48</p>

// Header de tabla
<th className="text-xs font-medium text-gray-500 uppercase tracking-wide">Nombre</th>

// Celda de tabla
<td className="text-sm text-gray-700">Cámara de Seguridad Domo</td>

// Body de párrafo
<p className="text-base text-gray-600">Descripción del producto...</p>

// Texto secundario / hint
<p className="text-xs text-gray-400">Última actualización hace 2 horas</p>
```

### Reglas de uso de tipografía

**Regla 1: jerarquía por tamaño, no por peso.**
Usar `text-2xl text-gray-700` antes de `text-base font-bold text-gray-900`. La jerarquía visual la da el tamaño primero.

**Regla 2: el color del texto refuerza la jerarquía.**
- Títulos: `text-gray-900` o `text-gray-800`.
- Body: `text-gray-700` o `text-gray-600`.
- Secundario: `text-gray-500`.
- Hint/disabled: `text-gray-400`.

**Regla 3: números siempre con `tabular-nums`.**
Para precios, cantidades, totales: agregar clase `tabular-nums` para que los dígitos se alineen verticalmente en columnas.

```jsx
<span className="tabular-nums">L 1,234.56</span>
```

**Regla 4: línea de altura cómoda en body.**
`leading-relaxed` (1.625) para párrafos largos. `leading-normal` (1.5) para listas y contenido medio. `leading-tight` (1.25) solo para títulos.

---

## 4. Espaciado

### Sistema base de 4px

Todos los espaciados son múltiplos de 4. Tailwind lo maneja nativamente con sus clases (1 = 4px, 2 = 8px, 4 = 16px, etc.).

### Valores base recomendados

```
Espaciados verticales/horizontales que usaremos consistentemente:

- 1  = 4px   ← gap muy chico (íconos pegados a texto)
- 2  = 8px   ← gap chico (elementos relacionados)
- 3  = 12px  ← gap medio (entre items de lista)
- 4  = 16px  ← gap estándar (entre secciones cortas)
- 6  = 24px  ← gap grande (entre cards/secciones)
- 8  = 32px  ← gap muy grande (separación entre bloques principales)
- 12 = 48px  ← gap de aire (entre header y contenido principal)

Padding interno de componentes:

- Botones: px-3 py-2 (chico) | px-4 py-2.5 (medio) | px-5 py-3 (grande)
- Cards: p-4 (chico) | p-5 (medio) | p-6 (grande)
- Modales: p-6 contenido / p-4 footer
- Celdas de tabla: px-4 py-3
```

### Reglas de espaciado

**Regla 1: consistencia primero, optimización después.**
Si todas las secciones usan `mb-6`, todas usan `mb-6`. No "esta sección queda mejor con `mb-7`". La consistencia visual vale más que el ajuste fino.

**Regla 2: respiración generosa entre secciones distintas.**
Cards diferentes: `gap-6`. Items de la misma lista: `gap-3`. La distancia comunica relación.

**Regla 3: padding interno proporcional al tamaño del componente.**
Un botón chico tiene padding chico. Una card grande tiene padding grande. No mezclar (botón chico con padding enorme se ve raro).

---

## 5. Sombras y bordes

### Sombras (uso restringido)

```
shadow-sm:  para cards estáticas (uso default)
shadow:     para elementos elevados sobre el fondo (modales pequeños)
shadow-md:  raro, solo para dropdowns flotantes
shadow-lg:  solo para modales grandes
shadow-xl:  no usar
shadow-2xl: nunca usar
```

**Regla**: la sombra comunica elevación. Si dos elementos están al mismo "nivel", deben tener la misma sombra (o ninguna).

### Bordes

```
Borde sutil (default):     border border-gray-200
Borde más visible:         border border-gray-300
Borde de acción:           border border-blue-500 (input focused)
Borde de error:            border border-red-500
```

### Radius (esquinas redondeadas)

```
rounded:      4px   ← inputs, badges
rounded-md:   6px   ← botones, badges medianos
rounded-lg:   8px   ← cards, modales pequeños
rounded-xl:   12px  ← modales grandes (raro)
rounded-2xl:  16px  ← solo para hero cards o overlays
rounded-full: redondo total ← avatares, dots de estado
```

**Regla**: dentro de un mismo componente o sección, usar el mismo radius. No mezclar `rounded` con `rounded-xl` en cosas relacionadas.

---

## 6. Componentes base

### Botones

```jsx
// Primario (acción principal de la pantalla)
<button className="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-blue-600 text-white text-sm font-medium hover:bg-blue-700 transition disabled:opacity-50 disabled:cursor-not-allowed">
  <PlusIcon className="size-4" />
  Crear factura
</button>

// Secundario (acción importante pero no la principal)
<button className="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg border border-gray-300 bg-white text-gray-700 text-sm font-medium hover:bg-gray-50 transition">
  Cancelar
</button>

// Ghost (acción terciaria, link-style)
<button className="inline-flex items-center gap-2 px-3 py-2 rounded-lg text-gray-600 text-sm font-medium hover:bg-gray-100 transition">
  Ver más
</button>

// Destructivo (eliminar, anular)
<button className="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-red-600 text-white text-sm font-medium hover:bg-red-700 transition">
  <TrashIcon className="size-4" />
  Eliminar
</button>

// Ícono de acción en tabla (gris neutro por default)
<button className="text-gray-400 hover:text-gray-700 hover:bg-gray-100 p-1.5 rounded-md transition">
  <EditIcon className="size-4" />
</button>

// Ícono destructivo en tabla
<button className="text-gray-400 hover:text-red-600 hover:bg-red-50 p-1.5 rounded-md transition">
  <TrashIcon className="size-4" />
</button>
```

**Regla**: una pantalla típica tiene UN botón primario, varios secundarios, muchos ghost/íconos. Si tenés 3 botones primarios en pantalla, alguno debe degradarse.

### Inputs

```jsx
// Input de texto estándar
<input
  type="text"
  className="w-full px-3 py-2 rounded-lg border border-gray-300 text-sm text-gray-700 placeholder-gray-400 focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100 transition"
  placeholder="Buscar productos..."
/>

// Input con ícono prefijo (búsqueda)
<div className="relative">
  <SearchIcon className="absolute left-3 top-1/2 -translate-y-1/2 size-4 text-gray-400" />
  <input
    type="text"
    className="w-full pl-10 pr-3 py-2 rounded-lg border border-gray-300 text-sm ..."
    placeholder="Buscar..."
  />
</div>

// Select
<select className="w-full px-3 py-2 rounded-lg border border-gray-300 text-sm text-gray-700 bg-white focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100">
  <option>Todas las categorías</option>
</select>
```

### Cards

```jsx
// Card estándar
<div className="rounded-lg border border-gray-200 bg-white p-5">
  {/* contenido */}
</div>

// Card de métrica
<div className="rounded-lg border border-gray-200 bg-white p-5">
  <p className="text-xs uppercase tracking-wide text-gray-500">Total en Stock</p>
  <p className="mt-2 text-3xl font-semibold text-gray-900 tabular-nums">48</p>
  <p className="mt-1 text-xs text-gray-400">+3 desde ayer</p>
</div>

// Card con acción (clickable)
<button className="w-full text-left rounded-lg border border-gray-200 bg-white p-5 hover:bg-gray-50 hover:border-gray-300 transition">
  {/* contenido */}
</button>
```

### Tablas

```jsx
<table className="w-full">
  <thead>
    <tr className="border-b border-gray-200">
      <th className="text-left px-4 py-3 text-xs font-medium text-gray-500 uppercase tracking-wide">
        Nombre
      </th>
      {/* ... */}
    </tr>
  </thead>
  <tbody>
    <tr className="border-b border-gray-100 hover:bg-gray-50 transition">
      <td className="px-4 py-3 text-sm text-gray-700">Cámara Domo</td>
      {/* ... */}
    </tr>
  </tbody>
</table>
```

**Regla de tablas**:
- Header: gris claro, mayúsculas, peso medium.
- Filas: borde inferior sutil para separación.
- Hover sutil para feedback de interacción.
- Alineación: texto a la izquierda, números a la derecha (con `tabular-nums`).
- No usar zebra striping (filas alternadas con color), genera ruido.

### Badges (pills)

```jsx
// Badge neutro (estado informativo)
<span className="inline-flex items-center px-2 py-0.5 rounded-md bg-gray-100 text-gray-700 text-xs font-medium">
  Plan Free
</span>

// Badge éxito
<span className="inline-flex items-center px-2 py-0.5 rounded-md bg-green-50 text-green-700 text-xs font-medium border border-green-200">
  Disponible
</span>

// Badge advertencia
<span className="inline-flex items-center px-2 py-0.5 rounded-md bg-amber-50 text-amber-700 text-xs font-medium border border-amber-200">
  Crítico
</span>

// Badge error
<span className="inline-flex items-center px-2 py-0.5 rounded-md bg-red-50 text-red-700 text-xs font-medium border border-red-200">
  Sin stock
</span>
```

**Regla**: badges son chicos. No agrandar. Si necesitás más prominencia, usá un alert/banner, no un badge gigante.

### Modales

```jsx
<div className="fixed inset-0 z-50 flex items-center justify-center bg-black/40 px-4">
  <div className="w-full max-w-md rounded-lg border border-gray-200 bg-white shadow-lg">
    <div className="px-6 py-4 border-b border-gray-200">
      <h2 className="text-lg font-semibold text-gray-900">Título del modal</h2>
    </div>
    <div className="px-6 py-4">
      {/* contenido */}
    </div>
    <div className="px-6 py-4 border-t border-gray-200 flex gap-2 justify-end">
      <button className="...">Cancelar</button>
      <button className="...">Confirmar</button>
    </div>
  </div>
</div>
```

**Regla de modales**:
- Overlay con `bg-black/40`, no más oscuro.
- Width `max-w-md` para confirmaciones, `max-w-2xl` para formularios, `max-w-4xl` solo para vistas complejas.
- Header, contenido, footer claramente separados.
- Botón de acción primaria a la derecha, cancelar a la izquierda.

### Toasts / notificaciones

```jsx
// Éxito
<div className="rounded-lg border border-green-200 bg-green-50 p-4 flex items-start gap-3">
  <CheckCircleIcon className="size-5 text-green-600 mt-0.5" />
  <div>
    <p className="text-sm font-medium text-green-900">Venta registrada</p>
    <p className="text-xs text-green-700 mt-0.5">Factura FAC-001 sincronizada</p>
  </div>
</div>

// Error
<div className="rounded-lg border border-red-200 bg-red-50 p-4 ...">
  <AlertCircleIcon className="size-5 text-red-600" />
  ...
</div>
```

---

## 7. Iconografía

### Librería oficial

**Solo usar `lucide-react`** (o si seguís con `react-icons`, mantener una sola familia consistente).

**No mezclar familias** (no usar Material Icons + Font Awesome + Lucide en la misma app).

### Tamaños estándar

```
size-4 (16px): íconos en texto inline, en botones
size-5 (20px): íconos en alerts, en headers de cards
size-6 (24px): íconos de navegación principal, sidebar
size-8 (32px): íconos protagonistas (vacíos de estado, hero)
```

### Reglas de íconos

**Regla 1: íconos comunican función, no decoran.**
Si quitás el ícono y el texto de al lado se entiende igual, el ícono sobra. Salvo en navegación donde el ícono ayuda a la memorización.

**Regla 2: por defecto, gris.**
`text-gray-400` para íconos en estado normal. Solo color cuando hay razón semántica (verde para éxito, rojo para destructivo).

**Regla 3: íconos en sidebar y navegación pueden ser azules cuando están activos.**
Es la excepción: el azul comunica "estás acá".

```jsx
// Item de sidebar
<a className="flex items-center gap-3 px-4 py-2.5 rounded-lg text-gray-600 hover:bg-gray-100 transition">
  <PackageIcon className="size-5 text-gray-400" />
  <span className="text-sm font-medium">Inventario</span>
</a>

// Item de sidebar activo
<a className="flex items-center gap-3 px-4 py-2.5 rounded-lg bg-blue-50 text-blue-700 transition">
  <PackageIcon className="size-5 text-blue-600" />
  <span className="text-sm font-medium">Inventario</span>
</a>
```

---

## 8. Patrones de UX

### Estados de la interfaz

Toda vista que muestra datos debe manejar 4 estados:

**1. Loading (cargando)**
Skeleton loaders, no spinners. El esqueleto del contenido en gris claro pulsando.

```jsx
<div className="animate-pulse space-y-3">
  <div className="h-4 bg-gray-200 rounded w-3/4"></div>
  <div className="h-4 bg-gray-200 rounded w-1/2"></div>
</div>
```

**2. Empty (vacío)**
Nunca tabla vacía sin contexto. Siempre con mensaje + acción siguiente.

```jsx
<div className="text-center py-12">
  <PackageIcon className="size-12 text-gray-300 mx-auto" />
  <h3 className="mt-3 text-sm font-medium text-gray-900">Aún no tenés productos</h3>
  <p className="mt-1 text-sm text-gray-500">Agregá tu primer producto para empezar a vender.</p>
  <button className="mt-4 ...">Agregar producto</button>
</div>
```

**3. Error**
Nunca solo "Algo falló". Siempre con qué hacer.

```jsx
<div className="text-center py-12">
  <AlertCircleIcon className="size-12 text-red-300 mx-auto" />
  <h3 className="mt-3 text-sm font-medium text-gray-900">No pudimos cargar el inventario</h3>
  <p className="mt-1 text-sm text-gray-500">Verificá tu conexión y reintentá.</p>
  <button className="mt-4 ...">Reintentar</button>
</div>
```

**4. Success (con datos)**
Estado normal de la vista.

### Confirmaciones para acciones destructivas

Toda acción irreversible debe pedir confirmación explícita:
- Eliminar producto.
- Anular factura.
- Cerrar turno con ventas pendientes.
- Borrar terminal activa.

Modal de confirmación con texto claro:

```
"¿Anular factura FAC-2026-04-0074?"
"Esta acción no se puede deshacer. La factura quedará registrada como anulada."
[Cancelar] [Sí, anular]
```

**No usar `window.confirm()`** del navegador. Usar modal propio para mantener consistencia visual.

### Feedback de operaciones

Toda operación que tarda más de 200ms necesita feedback visual:
- Botón con loader: deshabilitado + spinner pequeño + texto cambiado ("Guardando...").
- Toast de confirmación cuando termina.
- Toast de error si falla, con acción de reintentar si aplica.

### Tono de voz en la interfaz

**Español neutro latinoamericano.** Nunca españolismos. Tono cercano pero profesional.

Ejemplos correctos:
- ✅ "Tu caja se cerró correctamente"
- ✅ "No pudimos sincronizar 3 ventas. Reintentamos en 1 minuto."
- ✅ "Agregá tu primer producto"

Ejemplos incorrectos:
- ❌ "Operación de cierre de caja completada exitosamente"
- ❌ "Error: sync failure on batch operations [code 503]"
- ❌ "Vale, todo pillao" (españolismo)

**Reglas de copy**:
- Verbos en imperativo o segunda persona ("Agregá", "Confirmá").
- Mensajes cortos, una idea por oración.
- Nada de errores técnicos visibles al usuario.
- Números siempre formateados (L 1,234.56, no 1234.56).

---

## 9. Reglas específicas de Pro

**Densidad mayor**: tablas pueden mostrar más columnas, cards más compactas.

**Modo oscuro**: implementar con clases `dark:` de Tailwind. La paleta gris se invierte (gris-900 background, gris-100 texto).

**Sidebar siempre visible** en desktop. Colapsable a íconos, no oculta completamente.

**Header con info contextual**: nombre del negocio, plan, estado de caja. Sin elementos decorativos.

**Dashboards con métricas reactivas en tiempo real** (con `onSnapshot`). Histórico con lecturas únicas (con `getDocs`).

---

## 10. Reglas específicas de Terminal

**Botones grandes**: mínimo 44px de altura para tap en tablet. Padding generoso.

**Texto legible de un vistazo**: tamaños base más grandes que en Pro. `text-base` mínimo, no `text-sm`.

**POS tipo Square**: catálogo a la izquierda con búsqueda + filtros, carrito a la derecha con totales.

**Sin sidebar permanente**. Navegación principal con tabs grandes en el header (Vender / Mi Turno).

**Indicador de sync siempre visible**: dot de color (verde/amarillo/rojo) en posición fija. Click abre modal con detalle.

**Modo offline transparente**: la app no debe "preguntar" al usuario si está offline. Solo comunicarlo visualmente con el indicador. El cajero sigue vendiendo sin interrupción.

**Atajos de teclado** para operaciones comunes:
- Enter: confirmar venta.
- Escape: cancelar/cerrar modal.
- F2: buscar producto rápido.

---

## 11. Responsive

### Pro

**Desktop-first** (1280px+ es el target principal).

Breakpoints:
- `sm` (640px): teléfono.
- `md` (768px): tablet vertical.
- `lg` (1024px): tablet horizontal / laptop pequeña.
- `xl` (1280px): desktop estándar (target principal).

**En mobile (sm)**:
- Sidebar se convierte en hamburger menu.
- Tablas se transforman en cards stackeadas verticalmente.
- Cards de métrica pasan de grid de 4 a grid de 2 o stack.

### Terminal

**Tablet-first** (1024x768 horizontal es el target principal).

- Diseñar pensando que el usuario tiene 2 dedos pulgares para interactuar.
- Botones de menos de 44px de altura están prohibidos.
- Modales centrados, no full-screen.

---

## 12. Modo oscuro (Pro)

### Estrategia

Usar el sistema de clases `dark:` de Tailwind. Toggle en el header.

### Equivalencias claras / oscuras

```
Claro                       → Oscuro
bg-white                    → bg-gray-900
bg-gray-50                  → bg-gray-800
bg-gray-100                 → bg-gray-700
border-gray-200             → border-gray-700
text-gray-900 (títulos)     → text-gray-100
text-gray-700 (body)        → text-gray-300
text-gray-500 (secundario)  → text-gray-400
text-gray-400 (íconos)      → text-gray-500
```

Los semánticos cambian de tonalidad pero no de hue:

```
bg-green-50 → bg-green-900/30
text-green-700 → text-green-400
```

### Regla

**Si una pantalla no se ve bien en modo oscuro, no es solo "oscurecer colores". Probablemente la jerarquía visual está rota y se nota más en oscuro.** Aprovechar para mejorar.

---

## 13. Accesibilidad mínima

### Contraste

Todo texto debe pasar **WCAG AA**:
- Texto normal: ratio mínimo 4.5:1.
- Texto grande (18px+): ratio mínimo 3:1.

Verificar con cualquier extensión de browser (axe, Wave).

**Combinaciones que NO pasan**:
- `text-gray-400` sobre `bg-gray-100` (no usar).
- `text-blue-300` sobre `bg-white` (no usar).

### Estados focus

Todo elemento interactivo debe mostrar focus visible:

```jsx
className="... focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
```

**Nunca quitar el focus visible** sin reemplazarlo por algo equivalente.

### Tamaños mínimos de tap

Touch targets en Terminal: mínimo 44x44px.
Touch targets en Pro mobile: mínimo 44x44px.
En desktop pueden ser más chicos pero idealmente 32x32px mínimo.

### Texto en imágenes

No poner texto importante dentro de imágenes/SVGs. El texto va en HTML siempre, para que sea seleccionable y leíble por screen readers.

---

## 14. Lo que está prohibido (resumen)

Para que sea fácil de revisar en code review:

- ❌ Gradientes (`bg-gradient-*`).
- ❌ Sombras `shadow-xl` o `shadow-2xl`.
- ❌ Bordes redondeados `rounded-3xl` o `rounded-full` en cards (sí en avatares y badges chicos).
- ❌ Más de 3 colores con peso visual por pantalla.
- ❌ Iconos de colores aleatorios sin significado semántico.
- ❌ `font-bold` o `font-extrabold` (usar `font-semibold` máximo).
- ❌ Mezclar librerías de íconos.
- ❌ `window.confirm()` o `window.alert()`.
- ❌ Spinners para cargas estáticas (usar skeleton loaders).
- ❌ Mensajes de error técnicos visibles al usuario.
- ❌ Tablas vacías sin estado vacío contextual.
- ❌ Botones primarios múltiples en la misma pantalla.
- ❌ Zebra striping en tablas.
- ❌ Animaciones decorativas (parallax, fade-in dramáticos, etc.).

---

## 15. Lo que es obligatorio (resumen)

- ✅ Una sola familia tipográfica (Inter o equivalente).
- ✅ Una sola librería de íconos (`lucide-react`).
- ✅ Paleta de máximo 12-15 colores totales.
- ✅ Espaciados múltiplos de 4.
- ✅ `tabular-nums` en todos los números.
- ✅ Estados loading/empty/error/success en toda vista de datos.
- ✅ Confirmación modal para acciones destructivas.
- ✅ Focus visible en todo interactivo.
- ✅ Contraste WCAG AA mínimo.
- ✅ Touch targets mínimo 44px en Terminal.
- ✅ Tono de voz en español neutro latinoamericano.
- ✅ Mensajes de error con acción de recuperación.

---

## 16. Cómo usar este documento

### En desarrollo de features nuevos

Antes de empezar, leer este documento y elegir los componentes/patrones que se aplican. No reinventar.

### En code review

Verificar contra las secciones "Prohibido" y "Obligatorio" como checklist.

### Cuando hay dudas

Si no estás seguro de cómo resolver algo visualmente, consultar:
1. ¿Hay un componente base en este documento que aplique?
2. ¿Cómo lo resuelven Linear, Stripe, Notion?
3. Si nada de lo anterior funciona, decidir y agregarlo a este documento.

### Evolución del documento

Este documento es vivo. Cuando aparezcan patrones nuevos válidos, agregarlos. Cuando algo aquí deje de tener sentido, removerlo.

**Pero**: cambios al sistema requieren decisión consciente, no improvisación. Si un dev quiere "hacer una excepción", primero revisar si la regla está mal o si la implementación está mal. Casi siempre es lo segundo.

---

## 17. Próximos pasos

### Hoy
- Leer este documento completo.
- Identificar 3 componentes actuales que ya cumplen estas reglas (validar que la dirección es correcta).
- Identificar 3 componentes actuales que las violan (anotar para refactor en semana 3).

### Semana 3 (post-validación cliente nuevo)
- Aplicar fixes priorizados de `plan-pulido-pro-semana-3.md` siguiendo este sistema.
- Empezar a auditar componentes existentes contra estas reglas.
- Crear tokens de Tailwind si hace falta (config personalizado).

### Mes 2-3 después del cliente
- Migrar componentes legacy de Pro al sistema unificado.
- Considerar storybook o documentación viva de componentes.
- Evaluar si Terminal2 sigue patrones distintos y por qué.

---

## Lecciones internalizadas (para no repetir errores)

1. **Calibración antes que solución**: dimensionar el problema visual antes de elegir el alcance del cambio. "Rediseñar todo" raramente es la respuesta.

2. **Pulido quirúrgico, no rediseño**: 5 ajustes específicos > 1 rediseño completo.

3. **Coherencia entre productos**: lo que se ve bien en Lite/Terminal debe verse bien en Pro. No tener 3 estéticas distintas.

4. **Honestidad sobre marketing**: el producto serio gana más con sobriedad que con decoración.

5. **El cliente no nos va a comprar por la UI**: nos compra por resolver su problema operativo. La UI no debe estorbar, no debe brillar.