# 🚀 Automatiza la Integración de Google Antigravity con Power BI MCP Server

Si estás trabajando con **Google Antigravity** y quieres llevar el análisis de datos al siguiente nivel interactuando directamente con tus modelos semánticos de **Power BI**, he diseñado un prompt que automatiza por completo la instalación y configuración del servidor MCP oficial de Microsoft.

## 📋 Requisitos Previos

Antes de suministrar el prompt a tu agente, asegúrate de que tú y tu entorno cumplen con lo siguiente:

1. **Entorno Antigravity**: Debes estar operando dentro de un entorno que soporte servidores MCP (Model Context Protocol) y tenga capacidades de ejecución de comandos.
2. **Git**: Debe estar instalado en tu sistema y accesible globalmente para que el agente pueda clonar el repositorio oficial de GitHub.
3. **Acceso a Internet / GitHub**: Para clonar `https://github.com/microsoft/powerbi-modeling-mcp` y descargar dependencias si el agente decide compilar en lugar de descargar el release.
4. **.NET SDK/Runtime**: Dado que las herramientas de modelado de Microsoft a menudo están construidas en .NET (C#), es muy probable que lo requieras si el código necesita ser compilado localmente o descargado como paquete ZIP/VSIX.
5. **Permisos de Edición de Configuración**: Tu entorno debe permitir que el agente modifique el archivo interno de configuración `mcp_config.json`.
6. **Instancia de Power BI**: Para probar la conexión una vez instalado, es ideal tener Power BI Desktop abierto (o disponer de los permisos para conectarte a un Workspace de Fabric).

## 🤖 El Prompt Mágico

Copia y pega las siguientes instrucciones en tu chat con Antigravity. Este prompt está estructurado utilizando el marco **4D (Define, Discover, Design, Deliver)** para máxima claridad y autonomía del agente:

```text
Define: Actúa como un Ingeniero de Integración MCP experto. Tu misión es instalar, configurar y registrar localmente el 'Power BI Modeling MCP Server' dentro de este entorno de Google Antigravity.

Discover: Analiza el espacio de trabajo actual. Si el repositorio oficial no está presente, clona https://github.com/microsoft/powerbi-modeling-mcp. Identifica los requisitos del sistema y resuelve cualquier dependencia faltante en segundo plano usando la terminal integrada.

Design: Ejecuta la configuración manual. Descarga o compila el paquete VSIX/ZIP, extrae su contenido en un directorio persistente y localiza el ejecutable principal (powerbi-modeling-mcp.exe).

Deliver: Utiliza tus capacidades de IDE para abrir el archivo mcp_config.json (vía 'Manage MCP Servers' -> 'View raw config'). Inyecta la configuración de registro apuntando al ejecutable, añadiendo el argumento --skipconfirmation para habilitar operaciones en lote fluidas. Finalmente, genera un Artifact detallando el estado de la conexión y proporcionando un prompt DAX de prueba.
```

## 🛠️ ¿Por qué funciona esto tan bien?

* **Contexto Claro (Define):** Le damos una identidad al agente, lo cual mejora el enfoque en las acciones de "infraestructura".
* **Manejo de Errores Activo (Discover):** Le pedimos al agente que identifique dependencias y resuelva los errores en la terminal antes de continuar.
* **Auto-Configuración (Deliver):** No tienes que buscar dónde instalar archivos manualmente, el agente lo inyectará directamente habilitando las operaciones de Data Modeling en lote (`--skipconfirmation`).

¡Espero que esto te sea súper útil para potenciar tu flujo de creación de modelos semánticos con IA! Déjame saber si te funciona bien en los comentarios. 👇
