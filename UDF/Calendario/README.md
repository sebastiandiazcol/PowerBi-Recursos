# 📅 SmartCalendarUDF — Documentación de Uso

**Versión:** 2.1 | **Archivo fuente:** `Calendario.txt`

---

## ¿Qué es?

`SmartCalendarUDF` es una función DAX avanzada (UDF) que genera una tabla de dimensión de fechas completa e inteligente para Power BI. Soporta **16 países**, festivos móviles, año fiscal configurable y textos en español o inglés.

---

## 📋 Parámetros de la función

```dax
SmartCalendarUDF(
    startDate,            -- Fecha de inicio del calendario
    endDate,              -- Fecha de fin del calendario
    fiscalYearStartMonth, -- Mes de inicio del año fiscal (1-12)
    countryCode,          -- Código de país (ver tabla abajo)
    includeHolidays,      -- TRUE() o FALSE() para incluir festivos
    language              -- "ES" (Español) o "EN" (English)
)
```

---

## 🚀 Cómo implementar en Power BI

### Paso 1 — Cargar el código UDF

1. Abre Power BI Desktop
2. Ve a **Inicio → Transformar datos → Editor de Power Query** *(opcional, no requerido)*
3. En el panel de **Modelado**, abre el **Editor DAX** o ve a **Nueva tabla**

### Paso 2 — Pegar el código fuente

Abre el archivo `Calendario.txt` y **copia TODO el contenido** (incluyendo el bloque `DEFINE` con todas las funciones auxiliares y la función principal).

> ⚠️ **Importante:** El bloque `DEFINE` completo debe estar presente. Las funciones auxiliares (`EasterSunday`, `NthWeekdayOfMonth`, `LastWeekdayOfMonth`, `MoveToNextMonday`) son necesarias para calcular festivos móviles.

### Paso 3 — Crear la tabla de calendario

En Power BI Desktop, ve a **Modelado → Nueva tabla** y escribe:

```dax
DateDimension = 
    SmartCalendarUDF(
        DATE(2023, 1, 1),   -- Fecha inicio
        DATE(2028, 12, 31), -- Fecha fin
        1,                   -- Año fiscal empieza en Enero
        "CO",                -- País: Colombia
        TRUE(),              -- Incluir festivos
        "ES"                 -- Idioma: Español
    )
```

---

## 🌍 Códigos de País Disponibles

| Código | País | Festivos Incluidos |
|--------|------|--------------------|
| `"US"` | 🇺🇸 Estados Unidos | 11 federales (móviles) |
| `"CN"` | 🇨🇳 China | Año Nuevo, Día del Trabajo, Semana Dorada |
| `"JP"` | 🇯🇵 Japón | 14 festivos (móviles) |
| `"DE"` | 🇩🇪 Alemania | 9 nacionales + Pascua |
| `"UK"` | 🇬🇧 Reino Unido | Bank Holidays + Pascua |
| `"IN"` | 🇮🇳 India | 4 nacionales |
| `"FR"` | 🇫🇷 Francia | 11 festivos + Pascua |
| `"IT"` | 🇮🇹 Italia | 11 festivos + Pascua |
| `"BR"` | 🇧🇷 Brasil | 13 festivos + Carnaval |
| `"CA"` | 🇨🇦 Canadá | 10 festivos (móviles) |
| `"CO"` | 🇨🇴 Colombia | **18 festivos (Ley Emiliani)** |
| `"MX"` | 🇲🇽 México | 7 obligatorios LFT (móviles) |
| `"PE"` | 🇵🇪 Perú | 16 feriados (2024) |
| `"BO"` | 🇧🇴 Bolivia | 11 festivos |
| `"EC"` | 🇪🇨 Ecuador | 11 festivos + Carnaval |
| `"CL"` | 🇨🇱 Chile | 16 festivos + Solsticio |

---

## 📊 Columnas que genera

La tabla resultante incluye **más de 40 columnas**, organizadas en las siguientes categorías:

### 📆 Datos Básicos
| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| `Date` | Fecha (clave principal) | 2024-01-15 |
| `Year` | Año | 2024 |
| `YearText` | Texto del año fiscal | AF 2024 / FY 2024 |
| `Quarter` | Trimestre (1-4) | 1 |
| `QuarterText` | Texto del trimestre | T1 / Q1 |
| `Month` | Número de mes (1-12) | 1 |
| `MonthName` | Nombre del mes | enero |
| `MonthShort` | Nombre corto | ene |
| `MonthYear` | Mes y año | ene 2024 |
| `Day` | Día del mes | 15 |
| `DayOfWeek` | Número del día de la semana | 2 |
| `DayName` | Nombre del día | lunes |
| `DayNameShort` | Nombre corto | lun |

### 📅 Semanas
| Columna | Descripción |
|---------|-------------|
| `WeekOfYear` | Semana del año (ISO Lunes) |
| `WeekOfMonth` | Semana dentro del mes |
| `ISOWeek` | Semana ISO 8601 |

### 💼 Año Fiscal
| Columna | Descripción | Ejemplo (Parámetro=1) |
|---------|-------------|----------------------|
| `FiscalYear` | Año fiscal | 2024 |
| `FiscalYearText` | Texto año fiscal | AF2024 / FY2024 |
| `FiscalQuarter` | Trimestre fiscal (1-4) | 1 |
| `FiscalQuarterText` | Texto trimestre fiscal | TF1 / FQ1 |
| `FiscalMonth` | Mes fiscal (1-12) | 1 |
| `FiscalPeriod` | Período fiscal completo | P01-AF2024 |

### 🏁 Flags Booleanos (TRUE/FALSE)
| Columna | Descripción |
|---------|-------------|
| `IsWeekend` | ¿Es fin de semana? |
| `IsWeekday` | ¿Es día hábil de semana? |
| `IsHoliday` | ¿Es festivo? |
| `IsWorkingDay` | ¿Es día laborable? (No weekend + No festivo) |
| `IsMonthStart` | ¿Primer día del mes? |
| `IsMonthEnd` | ¿Último día del mes? |
| `IsQuarterStart` | ¿Primer día del trimestre? |
| `IsQuarterEnd` | ¿Último día del trimestre? |
| `IsYearStart` | ¿1 de enero? |
| `IsYearEnd` | ¿31 de diciembre? |
| `IsToday` | ¿Es hoy? |
| `IsYesterday` | ¿Fue ayer? |
| `IsTomorrow` | ¿Es mañana? |
| `IsPast` | ¿Es fecha pasada? |
| `IsFuture` | ¿Es fecha futura? |
| `IsCurrentWeek` | ¿Es la semana actual? |
| `IsCurrentMonth` | ¿Es el mes actual? |
| `IsCurrentQuarter` | ¿Es el trimestre actual? |
| `IsCurrentYear` | ¿Es el año actual? |
| `IsPreviousMonth` | ¿Es el mes anterior? |
| `IsPreviousQuarter` | ¿Es el trimestre anterior? |
| `IsPreviousYear` | ¿Es el año anterior? |

### ⏱️ Períodos de Tiempo (Flags)
| Columna | Descripción |
|---------|-------------|
| `Is_L7D` | Últimos 7 días |
| `Is_L30D` | Últimos 30 días |
| `Is_L90D` | Últimos 90 días |
| `Is_L365D` | Últimos 365 días |
| `Is_MTD` | Mes hasta hoy (Month to Date) |
| `Is_QTD` | Trimestre hasta hoy (Quarter to Date) |
| `Is_YTD` | Año hasta hoy (Year to Date) |
| `Is_LYMTD` | Mismo período del año anterior (MTD) |
| `Is_LYQTD` | Mismo trimestre del año anterior (QTD) |
| `Is_LYTD` | Año anterior hasta hoy (YTD) |

### 🏖️ Festivos y Trabajo
| Columna | Descripción |
|---------|-------------|
| `IsHoliday` | TRUE si es festivo del país configurado |
| `HolidayName` | Nombre del festivo (en ES o EN) |
| `IsWorkingDay` | TRUE si es día laborable |
| `WorkingDaysInMonth` | Días laborables en ese mes |

### 📊 Columnas de Ordenación y Claves
| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| `DateKey` | Clave fecha entero | 20240115 |
| `MonthSort` | Ordenar meses | 202401 |
| `QuarterSort` | Ordenar trimestres | 20241 |
| `WeekSort` | Ordenar semanas | 202403 |
| `FiscalMonthSort` | Ordenar meses fiscales | 202401 |
| `YearMonth` | Año-Mes numérico | 202401 |
| `YearQuarter` | Texto Año-Trimestre | 2024-T1 |

### 🗓️ Extras
| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| `DayOfYear` | Día del año (1-366) | 15 |
| `DaysInMonth` | Total días del mes | 31 |
| `DaysInYear` | Total días del año (bisiesto) | 366 |
| `DaysRemainingInMonth` | Días restantes del mes | 16 |
| `DaysRemainingInQuarter` | Días restantes del trimestre | 76 |
| `DaysRemainingInYear` | Días restantes del año | 351 |
| `Fortnight` | Quincena (1 o 2) | 1 |
| `FortnightText` | Texto quincena | 1ra Quincena |
| `Semester` | Semestre (1 o 2) | 1 |
| `SemesterText` | Texto semestre | S1 / H1 |
| `Season` | Estación del año | Invierno |
| `RelativeDayLabel` | Etiqueta relativa del día | Hoy / Ayer / Mañana |
| `RelativeMonthLabel` | Etiqueta relativa del mes | Este Mes / Mes Pasado |

---

## ⚡ Funciones Preconfiguradas por País

El archivo también incluye atajos preconfigurados. Si tu país es Colombia no necesitas escribir todos los parámetros:

```dax
-- Colombia en Español (2020-2030, Año Fiscal Enero, Con festivos)
DateDim = Calendar_CO_ES()

-- Colombia en Inglés
DateDim = Calendar_CO_EN()

-- Otros países disponibles:
-- Calendar_US_ES(), Calendar_US_EN()
-- Calendar_MX_ES(), Calendar_MX_EN()
-- Calendar_BR_ES(), Calendar_BR_EN()
-- Calendar_DE_ES(), Calendar_DE_EN()
-- ... (ver archivo fuente para lista completa)
```

---

## 💡 Ejemplos Prácticos

### Ejemplo 1 — Tu caso: Colombia, Año Fiscal Enero, Español
```dax
DateDimension = 
    SmartCalendarUDF(
        DATE(2023, 1, 1),
        DATE(2028, 12, 31),
        1,        -- Enero es el primer mes del año fiscal
        "CO",     -- Colombia (18 festivos Ley Emiliani)
        TRUE(),   -- Sí incluir festivos
        "ES"      -- Etiquetas en Español
    )
```

### Ejemplo 2 — México, Año Fiscal en Abril, Sin festivos
```dax
DateDimension = 
    SmartCalendarUDF(
        DATE(2020, 1, 1),
        DATE(2030, 12, 31),
        4,        -- Año fiscal empieza en Abril
        "MX",     -- México
        FALSE(),  -- Sin festivos
        "ES"      -- Español
    )
```

### Ejemplo 3 — Estados Unidos, para reporte en Inglés
```dax
DateDimension = 
    SmartCalendarUDF(
        DATE(2020, 1, 1),
        DATE(2030, 12, 31),
        10,       -- Año fiscal empieza en Octubre (gov. fiscal year US)
        "US",     -- USA
        TRUE(),   -- Con festivos
        "EN"      -- Inglés
    )
```

### Ejemplo 4 — Usando la función preconfigura de Colombia
```dax
DateDimension = Calendar_CO_ES()
```

---

## 🗓️ Festivos de Colombia (Ley Emiliani) que calcula automáticamente

| # | Festivo | Tipo |
|---|---------|------|
| 1 | Año Nuevo (Ene 1) | Fijo |
| 2 | Reyes Magos (6 Ene → lunes siguiente) | Emiliani |
| 3 | San José (19 Mar → lunes siguiente) | Emiliani |
| 4 | Jueves Santo | Móvil (Pascua -3) |
| 5 | Viernes Santo | Móvil (Pascua -2) |
| 6 | Día del Trabajo (May 1) | Fijo |
| 7 | Ascensión del Señor | Móvil (Pascua +39 → lunes) |
| 8 | Corpus Christi | Móvil (Pascua +60 → lunes) |
| 9 | Sagrado Corazón | Móvil (Corpus +8 → lunes) |
| 10 | San Pedro y San Pablo (Jun 29 → lunes) | Emiliani |
| 11 | Independencia (Jul 20) | Fijo |
| 12 | Batalla de Boyacá (Ago 7) | Fijo |
| 13 | Asunción de la Virgen (Ago 15 → lunes) | Emiliani |
| 14 | Día de la Raza (Oct 12 → lunes) | Emiliani |
| 15 | Todos los Santos (Nov 1 → lunes) | Emiliani |
| 16 | Independencia de Cartagena (Nov 11 → lunes) | Emiliani |
| 17 | Inmaculada Concepción (Dic 8) | Fijo |
| 18 | Navidad (Dic 25) | Fijo |

---

## ⚙️ Parámetro `fiscalYearStartMonth` — Guía Rápida

| Valor | Año Fiscal empieza en | Uso típico |
|-------|----------------------|------------|
| `1` | Enero | Colombia, México, Brasil, la mayoría de LATAM |
| `4` | Abril | Reino Unido, Japón, Canadá (gov.) |
| `7` | Julio | Australia, Nueva Zelanda |
| `10` | Octubre | Gobierno Federal de EE.UU. |

---

## ❓ Preguntas Frecuentes

**¿Puedo cambiar el rango de fechas?**
Sí, solo modifica los parámetros `startDate` y `endDate`. Se recomienda cubrir al menos 2-3 años hacia atrás y adelante de tu período de análisis.

**¿Qué pasa si pongo un país no soportado?**
La columna `IsHoliday` retornará `FALSE` para todos los días. Las demás columnas seguirán funcionando normalmente.

**¿El calendario es dinámico o estático?**
Las columnas como `IsToday`, `IsCurrentMonth`, `Is_MTD`, etc., usan `TODAY()` internamente, por lo que se actualizan automáticamente en cada refresh.

**¿Es compatible con Time Intelligence de Power BI?**
Sí. Marca la columna `Date` como **"Tabla de fechas"** en Power BI y configúrala como la columna de fecha de la dimensión para que funcionen las funciones DATEYTD, SAMEPERIODLASTYEAR, etc.

---

## 🔗 Cómo marcar como Tabla de Fechas en Power BI

1. Selecciona la tabla `DateDimension` en el panel de Campos
2. Ve a **Herramientas de tabla → Marcar como tabla de fechas**
3. Selecciona la columna `Date`
4. ¡Listo! Ahora funciona con todas las funciones Time Intelligence

---

*Archivo generado automáticamente | PowerBi-Recursos/UDF/*
