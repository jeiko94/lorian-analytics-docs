# Arquitectura y operación

Lorian organiza el trabajo por organización y espacio de trabajo. El frontend React consume una API .NET. Los workers atienden tareas de procesamiento asíncrono mediante colas. El almacenamiento de objetos conserva los archivos y SQL Server conserva metadatos operativos. DuckDB y Parquet forman parte del procesamiento analítico.

| Etapa | Función |
|---|---|
| Ingesta y Bronze | Incorpora archivos o datos de conectores y conserva la entrada del procesamiento. |
| Silver | Aplica recetas de transformación y materializa datos preparados. |
| Gold | Ejecuta consultas analíticas y materializa resultados versionados. |
| Consumo | Tableros, API de descarga y feeds OData. |

## Operar una corrida

1. Revisa en el monitor la etapa y la tabla afectadas.
2. Consulta los avisos y el detalle del fallo. Si la regla del flujo envió filas a cuarentena, revísalas antes de reintentar.
3. Tras corregir el origen o la receta, confirma que la corrida terminó y comprueba qué versión de Gold está disponible para consumidores.
4. Para integraciones reproducibles, registra la versión descargada. Si el consumidor usa la última versión, verifica también su actualización tras la corrida.

El diseño para alojar Bronze, Silver y Gold en contenedores del cliente debe tratarse como trabajo de ubicación de capas y validarse por entorno antes de ofrecerlo.
