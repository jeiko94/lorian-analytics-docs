# Arquitectura y operación

Lorian organiza el trabajo por organización y espacio de trabajo. El frontend React consume una API .NET. Los workers atienden tareas de procesamiento asíncrono mediante colas. El almacenamiento de objetos conserva los archivos y SQL Server conserva metadatos operativos. DuckDB y Parquet forman parte del procesamiento analítico.

```mermaid
flowchart LR
  A[Archivos y conexiones] --> B[Bronze]
  B --> C[Recetas y motor de transformación]
  C --> D[Silver]
  D --> E[Consultas y resultados Gold]
  E --> F[Tableros]
  E --> G[API y OData]
  E --> H[Publicaciones a destinos]
```

| Etapa | Función |
|---|---|
| Ingesta y Bronze | Incorpora archivos o datos de conectores y conserva la entrada del procesamiento. |
| Silver | Aplica recetas de transformación y materializa datos preparados. |
| Gold | Ejecuta consultas analíticas y materializa resultados versionados. |
| Consumo | Tableros, API de descarga y feeds OData. |

## Componentes

- **API y aplicación.** Reciben solicitudes, validan acceso y coordinan operaciones de archivos, recetas, flujos y consultas Gold.
- **Workers y colas.** Separan del tráfico interactivo tareas como análisis de archivos, sincronización de conectores, transformación y acumulación. El estado de las corridas permite seguir su progreso.
- **Motor analítico.** El planificador convierte reglas de transformación en pasos ejecutables. DuckDB procesa tablas y archivos Parquet para preparar datos, ejecutar consultas Gold y calcular resultados de gráficas.
- **Persistencia.** Los archivos y resultados residen en almacenamiento de objetos. El catálogo conserva referencias a versiones, definiciones y estados. Una versión de definición describe el cálculo y una versión de resultado identifica una ejecución materializada.
- **Acceso externo.** El consumo Gold usa tokens con alcance de espacio y, cuando aplica, colección. Los tableros usan la sesión y los permisos de Lorian.

## Operar una corrida

1. Revisa en el monitor la etapa y la tabla afectadas.
2. Consulta los avisos y el detalle del fallo. Si la regla del flujo envió filas a cuarentena, revísalas antes de reintentar.
3. Tras corregir el origen o la receta, confirma que la corrida terminó y comprueba qué versión de Gold está disponible para consumidores.
4. Para integraciones reproducibles, registra la versión descargada. Si el consumidor usa la última versión, verifica también su actualización tras la corrida.

El diseño para alojar Bronze, Silver y Gold en contenedores del cliente debe tratarse como trabajo de ubicación de capas y validarse por entorno antes de ofrecerlo.

Consulta la [guía de operación](operacion.md) para revisar una corrida, aislar fallos y verificar qué versión consume una integración.
