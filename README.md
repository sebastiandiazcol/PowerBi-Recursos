# 📊 PowerBi-Recursos

> Librería de recursos DAX para Power BI: funciones UDF reutilizables para proyectos de análisis de datos.

---

## 🗂️ Contenido

### [`/UDF`](./UDF/)
Funciones DAX personalizadas (User Defined Functions) listas para usar en Power BI Desktop.

| UDF | Descripción | Archivo |
|-----|-------------|---------|
| 📅 **SmartCalendarUDF** | Dimensión de fechas inteligente multi-país con festivos móviles | [`/UDF/Calendario/`](./UDF/Calendario/) |
| 🎨 **IconSelector** | Íconos SVG dinámicos y personalizables por color (125 íconos) | [`/UDF/Iconos/`](./UDF/Iconos/) |

---

## 📅 SmartCalendarUDF

Genera una tabla de dimensión de fechas completa con más de **40 columnas** automáticas.

**Características:**
- 🌍 16 países con festivos oficiales (incluye Ley Emiliani para 🇨🇴 Colombia)
- 📆 Festivos móviles calculados: Pascua, Ascensión, Corpus Christi, Carnaval, etc.
- 💼 Año fiscal configurable desde cualquier mes
- 🌐 Idioma: Español (`"ES"`) o Inglés (`"EN"`)
- ⏱️ Flags de período: YTD, MTD, QTD, L7D, L30D, L90D, LY...

```dax
DateDimension = 
    SmartCalendarUDF(
        DATE(2023, 1, 1),   -- Fecha inicio
        DATE(2028, 12, 31), -- Fecha fin
        1,                   -- Mes inicio año fiscal (1 = Enero)
        "CO",                -- Código país (Colombia)
        TRUE(),              -- Incluir festivos
        "ES"                 -- Idioma: ES o EN
    )
```

📖 [Ver documentación completa →](./UDF/Calendario/README.md)

---

## 🎨 IconSelector

Genera íconos SVG inline listos para mostrar en visuals de Power BI.

**Características:**
- 🖼️ 125 íconos en 8 categorías profesionales
- 🎨 Color personalizable vía HEX (sin `#`)
- ⚡ Función abreviada `Icon()` con color por defecto
- 🗂️ Catálogo visual completo para previsualización

```dax
Icono = 
VAR IconType = "Home"     -- Nombre del icono
VAR Color    = "F5F5F5"   -- HEX sin #
RETURN
    IconSelector(IconType, Color)

-- Ícono condicional por KPI:
IconoTendencia = 
IF([Variacion] >= 0,
    IconSelector("TrendUp",   "4CAF50"),   -- Verde ▲
    IconSelector("TrendDown", "F44336")    -- Rojo  ▼
)
```

📖 [Ver documentación completa →](./UDF/Iconos/README.md)

---

## 🛠️ Cómo usar

1. **Clona** este repositorio o descarga el archivo `.txt` que necesitas
2. Abre **Power BI Desktop** → **Modelado → Nueva tabla**
3. **Pega** el contenido completo del archivo (incluido el bloque `DEFINE`)
4. Llama la función desde cualquier medida o columna calculada
5. Consulta el **README.md** de cada carpeta para ejemplos detallados

---

## 📁 Estructura del repositorio

```
PowerBi-Recursos/
├── 📂 UDF/
│   ├── 📂 Calendario/
│   │   ├── Calendario.txt      ← Código DAX del SmartCalendarUDF
│   │   └── README.md           ← Documentación
│   ├── 📂 Iconos/
│   │   ├── UDF_Iconos.txt      ← Código DAX de IconSelector + Icon
│   │   ├── IconsCatalog.txt    ← Catálogo con 125 íconos
│   │   └── README.md           ← Documentación
│   └── README.md               ← Índice de UDFs
└── README.md                   ← Este archivo
```

---

## 👤 Autor

**Sebastián Díaz** · [@sebastiandiazcol](https://github.com/sebastiandiazcol)

---

*⭐ Si te resulta útil, dale una estrella al repo.*
