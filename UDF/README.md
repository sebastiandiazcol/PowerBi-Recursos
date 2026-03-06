# 📦 PowerBi-Recursos — UDF Library

Librería de funciones DAX personalizadas (User Defined Functions) para Power BI Desktop.

---

## 📁 Estructura de Carpetas

```
UDF/
├── 📂 Calendario/
│   ├── Calendario.txt          ← Código fuente DAX
│   └── README.md               ← Documentación de uso
│
├── 📂 Iconos/
│   ├── UDF_Iconos.txt          ← Código fuente DAX (IconSelector + Icon)
│   ├── IconsCatalog.txt        ← Catálogo de 125 íconos (tabla DAX)
│   └── README.md               ← Documentación de uso
│
└── README.md                   ← Este archivo (índice general)
```

---

## 🗂️ UDFs Disponibles

### 📅 [SmartCalendarUDF](./Calendario/README.md)
Genera una tabla de dimensión de fechas inteligente y completa.

**Características:**
- ✅ 16 países con festivos (incluye Ley Emiliani para Colombia)
- ✅ Festivos móviles automáticos (Pascua, Ascensión, Corpus Christi, etc.)
- ✅ Año fiscal configurable (cualquier mes de inicio)
- ✅ Idioma: Español (`"ES"`) o Inglés (`"EN"`)
- ✅ Más de 40 columnas: YTD, MTD, QTD, FiscalYear, Semanas, Quincenas, Semestres, etc.
- ✅ Funciones preconfiguradas por país (ej. `Calendar_CO_ES()`)

**Fórmula de uso:**
```dax
DateDimension = 
    SmartCalendarUDF(
        DATE(2023, 1, 1),
        DATE(2028, 12, 31),
        1,        -- Mes inicio año fiscal
        "CO",     -- País (Colombia)
        TRUE(),   -- Incluir festivos
        "ES"      -- Idioma español
    )
```

---

### 🎨 [IconSelector](./Iconos/README.md)
Genera íconos SVG inline dinámicos y personalizables por color.

**Características:**
- ✅ 125 íconos organizados en 8 categorías
- ✅ Color totalmente personalizable por parámetro HEX
- ✅ Función abreviada `Icon()` con color por defecto
- ✅ Catálogo visual completo (`IconsCatalog`) para previsualizar todos los íconos
- ✅ Compatible con Power BI Desktop y Power BI Service

**Categorías de íconos disponibles:**
| Categoría | Cantidad | Ejemplos |
|-----------|----------|---------|
| Básicos / Navegación | 10 | Home, User, Settings, Calendar |
| Acciones / Sistema | 40 | Edit, Delete, Save, Filter, Arrow |
| Gráficos / Visualización | 20 | BarChart, TrendUp, GaugeChart |
| Recursos Humanos | 10 | Team, Payroll, Training, Badge |
| Finanzas | 15 | Money, Invoice, Revenue, Budget |
| Logística | 15 | Truck, Package, Warehouse, QRCode |
| Ventas | 15 | Target, ShoppingCart, CRM, Pipeline |

**Fórmula de uso:**
```dax
Icono = 
VAR IconType = "Home"    -- Nombre del icono
VAR Color = "F5F5F5"     -- Color HEX sin #
RETURN
    IconSelector(IconType, Color)
```

**Ícono condicional por estado:**
```dax
IconoKPI = 
IF(
    [Variacion] >= 0,
    IconSelector("TrendUp",   "4CAF50"),   -- Verde ▲
    IconSelector("TrendDown", "F44336")    -- Rojo ▼
)
```

---

## 🛠️ Cómo usar cualquier UDF

1. **Copia** el contenido del archivo `.txt` correspondiente
2. En Power BI Desktop, ve a **Modelado → Nueva tabla**
3. **Pega** el código completo (incluido el bloque `DEFINE`)
4. El bloque `EVALUATE` al final sirve solo como prueba — puedes reemplazarlo por tu fórmula propia
5. Consulta el **README.md** de cada carpeta para ver ejemplos detallados

---

*Última actualización: Marzo 2026*
