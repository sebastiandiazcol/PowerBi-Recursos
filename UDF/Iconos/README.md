# 🎨 IconSelector UDF — Documentación de Uso

**Archivos fuente:**
- `UDF_Iconos.txt` — Función principal `IconSelector` + función abreviada `Icon`
- `IconsCatalog.txt` — Tabla de catálogo con los 125 iconos disponibles

---

## ¿Qué es?

`IconSelector` es una función DAX UDF que genera íconos SVG inline como cadenas de texto codificadas en formato `data:image/svg+xml`, listas para usarse en columnas calculadas o medidas de Power BI. Soporta **125 íconos** organizados en 8 categorías, todos personalizables por color HTML.

---

## 📋 Parámetros

### Función principal: `IconSelector`

```dax
IconSelector(
    iconType,   -- Nombre del icono (STRING) — ver catálogo
    colorHex    -- Color en HEX sin # (STRING) — ejemplo: "F5F5F5"
)
```

### Función abreviada: `Icon`

```dax
Icon(
    iconType    -- Solo el nombre del icono. Color fijo: azul #0066CC
)
```

---

## 🚀 Cómo implementar en Power BI

### Paso 1 — Cargar el código UDF

1. Abre **Power BI Desktop**
2. Ve a **Modelado → Nueva tabla** *(o abrir el editor DAX)*
3. Pega **TODO el contenido** de `UDF_Iconos.txt` (desde `DEFINE` hasta el final)

> ⚠️ **Importante:** El bloque `DEFINE` completo debe estar presente. Incluye la función `IconSelector` y la función auxiliar `Icon`.

### Paso 2 — Usar en una medida o columna calculada

```dax
-- En una columna calculada (dentro de una tabla):
Icono = 
VAR IconType = "Home"      -- Nombre del icono
VAR Color = "F5F5F5"       -- Color HTML sin #
RETURN
    IconSelector(IconType, Color)
```

### Paso 3 — Mostrar el ícono en Power BI

1. En el visual de **Tabla** o **Matriz**, agrega la columna `Icono`
2. Selecciona la columna → en el panel de Formato, cambia **Tipo de datos** a **Imagen** o usa la opción **Categoría de datos → URL de imagen**
3. ¡El ícono SVG aparecerá renderizado!

> **Tip:** En algunas versiones de Power BI, usa la opción **Formato de imagen** en el panel de propiedades del campo.

---

## 💡 Ejemplos de Uso

### Ejemplo 1 — Tu caso: Home en color gris claro
```dax
Icono = 
VAR IconType = "Home"
VAR Color = "F5F5F5"
RETURN
    IconSelector(IconType, Color)
```

### Ejemplo 2 — Icono dinámico basado en estado
```dax
IconoEstado = 
VAR Estado = [KPI_Status]
VAR IconType = 
    SWITCH(Estado,
        "OK",      "Check",
        "Warning", "Warning",
        "Error",   "Error",
        "Info"
    )
VAR Color = 
    SWITCH(Estado,
        "OK",      "4CAF50",    -- Verde
        "Warning", "FF9800",    -- Naranja
        "Error",   "F44336",    -- Rojo
        "2196F3"                -- Azul (default)
    )
RETURN
    IconSelector(IconType, Color)
```

### Ejemplo 3 — Usando la función abreviada `Icon`
```dax
IconoSimple = Icon("Dashboard")
-- Genera icono Dashboard en azul #0066CC
```

### Ejemplo 4 — Para navegar entre páginas del reporte
```dax
IconoNavegacion = 
SWITCH([Pagina],
    "Inicio",    IconSelector("Home",      "FFFFFF"),
    "Ventas",    IconSelector("Sale",      "FFFFFF"),
    "Finanzas",  IconSelector("Money",     "FFFFFF"),
    "Logística", IconSelector("Truck",     "FFFFFF"),
    "RRHH",      IconSelector("Team",      "FFFFFF"),
    "Reportes",  IconSelector("Report",    "FFFFFF"),
    IconSelector("Dashboard", "FFFFFF")
)
```

### Ejemplo 5 — Usar el Catálogo completo con vista previa
```dax
-- Crear una tabla con todos los iconos para previsualizar
IconsCatalog = 
VAR BaseTable = 
    DATATABLE(...)
-- (Pegar contenido de IconsCatalog.txt)
```

---

## 🗂️ Catálogo Completo de 125 Íconos

### 🔵 Iconos Básicos (1-10)
| IconType | Descripción |
|----------|-------------|
| `Home` | 🏠 Página principal |
| `User` | 👤 Usuario / Perfil |
| `Settings` | ⚙️ Configuración |
| `Chart` | 📊 Estadísticas |
| `Mail` | ✉️ Correo |
| `Calendar` | 📅 Calendario / Fechas |
| `Folder` | 📁 Carpeta |
| `Search` | 🔍 Buscar |
| `Bell` | 🔔 Notificaciones |
| `Star` | ⭐ Favoritos |

### 🔷 Acciones y Sistema (11-50)
| IconType | Descripción |
|----------|-------------|
| `Dashboard` | Panel de control |
| `Download` | Descargar |
| `Upload` | Subir |
| `Delete` | Eliminar |
| `Edit` | Editar |
| `Save` | Guardar |
| `Print` | Imprimir |
| `Share` | Compartir |
| `Lock` | Bloqueado |
| `Unlock` | Desbloqueado |
| `Check` | ✅ Completado |
| `Close` | ❌ Cerrar |
| `Add` | ➕ Agregar |
| `Remove` | ➖ Quitar |
| `Info` | ℹ️ Información |
| `Warning` | ⚠️ Advertencia |
| `Error` | 🚫 Error crítico |
| `Help` | ❓ Ayuda |
| `Refresh` | 🔄 Actualizar |
| `Filter` | Filtrar datos |
| `Sort` | Ordenar lista |
| `Menu` | Menú principal |
| `MoreVert` | Más opciones (vertical) |
| `MoreHoriz` | Más acciones (horizontal) |
| `ArrowUp` | ↑ Subir |
| `ArrowDown` | ↓ Bajar |
| `ArrowLeft` | ← Anterior |
| `ArrowRight` | → Siguiente |
| `Phone` | 📞 Llamar |
| `Location` | 📍 Ubicación |
| `Time` | 🕐 Tiempo |
| `Favorite` | ❤️ Me gusta |
| `Bookmark` | 🔖 Guardar para después |
| `Visibility` | 👁️ Mostrar |
| `VisibilityOff` | 🙈 Ocultar |
| `Cloud` | ☁️ Nube |
| `CloudUpload` | ⬆️ Subir a nube |
| `CloudDownload` | ⬇️ Bajar de nube |
| `AttachFile` | 📎 Adjuntar |
| `Link` | 🔗 Enlace |

### 📈 Gráficos y Visualización (51-70)
| IconType | Descripción |
|----------|-------------|
| `BarChart` | Gráfico de barras |
| `LineChart` | Gráfico de líneas |
| `PieChart` | Gráfico de torta |
| `DonutChart` | Gráfico de dona |
| `AreaChart` | Gráfico de área |
| `ScatterPlot` | Gráfico de dispersión |
| `BubbleChart` | Gráfico de burbujas |
| `GaugeChart` | Medidor / KPI |
| `TrendUp` | 📈 Tendencia positiva |
| `TrendDown` | 📉 Caída / Disminución |
| `TableView` | Vista tabular |
| `KanbanBoard` | Tablero Kanban |
| `FunnelChart` | Embudo de ventas |
| `WaterfallChart` | Flujo financiero |
| `Heatmap` | Mapa de calor |
| `Timeline` | Cronología |
| `GanttChart` | Planificación de proyectos |
| `DashboardGrid` | Panel de control grid |
| `Report` | Reporte detallado |
| `Analytics` | Análisis de datos |

### 👥 Recursos Humanos (71-80)
| IconType | Descripción |
|----------|-------------|
| `Team` | Equipo / Grupos |
| `Badge` | Carnet de identificación |
| `Interview` | Entrevista laboral |
| `Training` | Capacitación |
| `Payroll` | Nómina |
| `Benefits` | Beneficios |
| `Attendance` | Asistencia |
| `Recruitment` | Reclutamiento |
| `Performance` | Desempeño |
| `Contract` | Contrato |

### 💰 Finanzas (81-95)
| IconType | Descripción |
|----------|-------------|
| `Money` | Dinero / Moneda |
| `CreditCard` | Tarjeta de crédito |
| `Invoice` | Factura |
| `Budget` | Presupuesto |
| `Calculator` | Calculadora |
| `Bank` | Banco |
| `Revenue` | Ingresos |
| `Expense` | Gastos |
| `Profit` | Ganancias |
| `Tax` | Impuestos |
| `Audit` | Auditoría |
| `Investment` | Inversión |
| `Cashflow` | Flujo de caja |
| `AccountBalance` | Balance contable |
| `Wallet` | Billetera |

### 🚚 Logística (96-110)
| IconType | Descripción |
|----------|-------------|
| `Truck` | 🚛 Camión de entrega |
| `Package` | 📦 Paquete |
| `Warehouse` | 🏭 Almacén / Bodega |
| `Inventory` | Inventario |
| `Shipping` | Envío |
| `Route` | Ruta de despacho |
| `Barcode` | Código de barras |
| `QRCode` | Código QR |
| `Scale` | Balanza |
| `Pallet` | Paleta |
| `Forklift` | Montacargas |
| `Container` | Contenedor |
| `Tracking` | Rastreo / Seguimiento |
| `SupplyChain` | Cadena de suministro |
| `Distribution` | Distribución |

### 🛍️ Ventas (111-125)
| IconType | Descripción |
|----------|-------------|
| `ShoppingCart` | 🛒 Carrito de compras |
| `Store` | 🏪 Tienda |
| `Sale` | Venta / Etiqueta precio |
| `Target` | 🎯 Objetivo / Meta |
| `Customer` | Cliente |
| `Leads` | Prospectos |
| `Deal` | Negocio / Acuerdo |
| `Quote` | Cotización |
| `Campaign` | Campaña de marketing |
| `Promotion` | Promoción / Descuento |
| `CRM` | Gestión de clientes |
| `Commission` | Comisión |
| `POS` | Punto de venta |
| `Pipeline` | Embudo de ventas |
| `Discount` | Descuento |

---

## 🎨 Guía de Colores Recomendados

| Color | HEX | Uso típico |
|-------|-----|-----------|
| Blanco | `FFFFFF` | Íconos sobre fondo oscuro |
| Gris claro | `F5F5F5` | Tu caso por defecto |
| Gris medio | `9E9E9E` | Íconos neutros en catálogo |
| Azul primario | `0066CC` | Íconos de acción principal |
| Azul claro | `2196F3` | Información / Info |
| Verde | `4CAF50` | OK / Éxito / Positivo |
| Naranja | `FF9800` | Advertencia |
| Rojo | `F44336` | Error / Crítico |
| Morado | `9C27B0` | Destacado / Premium |
| Negro | `212121` | Sobre fondos blancos |

### Paletas de marca comunes
```
Power BI Amarillo:  FFC000
Power BI Naranja:   E8602A
Corporate Azul:     0078D4
Dark Theme BG:      1E1E2E
```

---

## 📐 Cómo mostrar íconos en un visual de Power BI

### Opción A — Tabla con imágenes
1. Crea la columna calculada con `IconSelector`
2. Agrega el campo a un visual **Tabla**
3. En el panel de **Campo → Formato**, cambia **Tipo de datos** a **Imagen**

### Opción B — KPI Cards con ícono
```dax
-- Medida que combina ícono + valor
KPI_Revenue = IconSelector("Revenue", "4CAF50")
```

### Opción C — Ícono condicional por umbral
```dax
IconoTendencia = 
IF(
    [Variacion_YOY] >= 0,
    IconSelector("TrendUp", "4CAF50"),    -- Verde si positivo
    IconSelector("TrendDown", "F44336")   -- Rojo si negativo
)
```

---

## ❓ Preguntas Frecuentes

**¿El ícono `Home` con color `F5F5F5` es gris casi blanco?**
Sí. `F5F5F5` es un gris muy claro. Es ideal para íconos sobre fondos oscuros. Si estás en fondo blanco, usa `616161` (gris oscuro) o `000000` (negro).

**¿Puedo usar colores con alfa/transparencia?**
No, `colorHex` solo acepta colores sólidos en formato HEX de 6 dígitos sin el `#`.

**¿Por qué algunos íconos usan `fill='white'` hardcodeado?**
Algunos íconos compuestos (como `Badge`, `Container`) tienen detalles internos en blanco para que sean visibles sobre el color de la forma base. Esto es intencional.

**¿El ícono funciona en Power BI Service (cloud)?**
Sí, los SVG inline via `data:image` funcionan en Power BI Desktop y en Power BI Service.

**¿Puede usarse el catálogo `IconsCatalog` para previsualizar todos los íconos?**
Sí. El archivo `IconsCatalog.txt` genera una tabla DATATABLE con todos los 125 íconos, y en la última línea llama a `IconSelector` para agregar la columna de previsualización. Es ideal para explorar el catálogo visualmente en un reporte.

---

## 🔢 Resumen de archivos

| Archivo | Contenido | Cómo usar |
|---------|-----------|-----------|
| `UDF_Iconos.txt` | Función `IconSelector` y `Icon` | Pegar en bloque `DEFINE` del modelo |
| `IconsCatalog.txt` | Tabla de catálogo con 125 íconos | Crear nueva tabla → pegar contenido |
| `README.md` | Esta documentación | Referencia |

---

*Archivo generado automáticamente | PowerBi-Recursos/UDF/Iconos/*
