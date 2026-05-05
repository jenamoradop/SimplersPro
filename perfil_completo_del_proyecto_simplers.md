# Perfil del Proyecto: Simplers Pro & Simplers Terminal

Este documento detalla la visión, arquitectura, flujos de datos y especificaciones de diseño del ecosistema **Simplers**, una solución integral de Punto de Venta (POS) y Administración Empresarial.

---

## 1. Visión del Producto
Simplers es una plataforma dual diseñada para digitalizar la operación minorista:
- **Simplers Terminal**: Una interfaz táctil optimizada para el punto de venta (tablet/mobile), centrada en la rapidez transaccional, registro de clientes y gestión de apartados.
- **Simplers Pro**: Un dashboard administrativo potente (desktop-first) para dueños de negocios, enfocado en analítica, configuración de reglas financieras (créditos/apartados), inventario y control de personal.

---

## 2. Arquitectura del Sistema

### Capas Principales
1.  **Frontend (UI/UX)**: Basado en el sistema "Modern Fluid", priorizando bordes redondeados, jerarquía visual clara y adaptabilidad responsiva.
2.  **Lógica de Negocio (Backend)**:
    *   Módulo de Transacciones (Ventas, Créditos, Apartados).
    *   Módulo de Gestión de Clientes (CRM operativo).
    *   Módulo de Auditoría (Cierres de caja, conciliación).
3.  **Persistencia de Datos**: Almacenamiento en tiempo real con capacidad de sincronización offline para la Terminal.

---

## 3. Funciones del Sistema

### Administrativas (Simplers Pro)
-   **Dashboard de Métricas**: Visualización de ingresos, ventas a crédito y salud financiera.
-   **Control de Créditos**: Configuración de tasas de interés, períodos de gracia y límites por cliente.
-   **Gestión de Apartados (Layaways)**: Definición del porcentaje inicial mínimo y duración de las reservas.
-   **Cierre de Caja**: Auditoría de flujo de caja real vs. esperado, incluyendo depósitos de apartados.

### Operativas (Simplers Terminal)
-   **Venta Ágil**: Escaneo de productos y selección de métodos de pago.
-   **Registro de Clientes**: Modal integrado para capturar datos fiscales y personales durante la venta.
-   **Flujo de Crédito**: Validación de perfil de cliente y límite de crédito disponible.
-   **Módulo de Apartados**: Recepción de anticipos y bloqueo de inventario.

---

## 4. Diseño y Branding (Modern Fluid System)

### Filosofía Visual
"Honestidad sobre marketing". El diseño es sobrio, profesional y funcional. Inspirado en herramientas como Linear y Stripe.

### Paleta de Colores (Basada en {{DATA:DESIGN_SYSTEM:DESIGN_SYSTEM_1}})
-   **Primario (Acción)**: `#3B82F6` (Azul Simplers) - Usado para botones principales y estados activos.
-   **Superficies**: `#F8F9FF` (Fondo claro), `#FFFFFF` (Cards).
-   **Texto**:
    *   Títulos: `#111827` (Gris 900).
    *   Cuerpo: `#4B5563` (Gris 600).
-   **Semánticos**:
    *   Éxito: `#059669` (Verde).
    *   Error/Destructivo: `#DC2626` (Rojo).
    *   Advertencia: `#D97706` (Ámbar).

### Estructura Gráfica UI/UX
-   **Bordes**: Radio de 12px a 16px para una apariencia fluida y moderna.
-   **Tipografía**: Familia Inter. Uso de `tabular-nums` para precisión financiera.
-   **Sombras**: `shadow-sm` para elevación sutil de cards; ausencia de gradientes decorativos.
-   **Densidad**: Alta en Pro (tablas de datos); Baja/Espaciosa en Terminal (botones táctiles de 44px+).

---

## 5. Inventario de Pantallas Generadas

### Simplers Pro (Administración)
-   **Dashboard Principal**: Vista general de métricas.
-   **Configuración de Crédito**: Panel para reglas financieras.
-   **Historial de Abonos**: Seguimiento de cobros y cartera.
-   **Cierre de Caja (Desktop/Mobile)**: Reporte detallado de la jornada.

### Simplers Terminal (Punto de Venta)
-   **Checkout de Venta**: Flujo de pago con opción de crédito.
-   **Registro de Cliente**: Modal de captura de datos.
-   **Gestión de Apartados**: Interfaz para crear nuevas reservas de productos.

---

## 6. Flujos de Datos Críticos
1.  **Venta a Crédito**: Terminal solicita ID cliente -> Pro valida límite de crédito -> Terminal emite ticket -> Pro actualiza deuda del cliente.
2.  **Apartado**: Terminal recibe % inicial -> Pro bloquea stock -> Se genera ticket de reserva -> Se registra en "Apartados del día" del reporte de cierre.
3.  **Cierre de Caja**: Terminal consolida transacciones -> Pro compara efectivo real ingresado -> Se genera PDF y se notifica al administrador.
