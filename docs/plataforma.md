# Guía de la plataforma

El espacio de trabajo reúne fuentes, conjuntos de datos, recetas, flujos y tableros. Las colecciones agrupan activos y pueden acotar el acceso de las integraciones.

## Del origen al resultado

1. **Incorpora datos.** Carga un archivo o configura una conexión a un origen compatible. La conexión describe de dónde se extrae el dato y permite volver a incorporarlo.
2. **Inspecciona la entrada.** Usa el diagnóstico y el perfil de columnas para revisar tipos, valores y problemas de calidad antes de definir reglas.
3. **Prepara las tablas.** Usa recetas para aplicar pasos como normalizar fechas, convertir tipos y deduplicar. Las plantillas permiten reutilizar una preparación en varios flujos.
4. **Prueba y publica.** En Flujos de datos, prepara un borrador, revisa el resultado de la prueba y publícalo según las reglas de aprobación aplicables. Consulta los avisos y las filas en cuarentena cuando corresponda.
5. **Construye Gold.** Define una consulta sobre las fuentes preparadas y ejecútala para obtener un resultado que pueda consumirse por versión.
6. **Comparte el resultado.** Crea gráficas y tableros en Lorian, habilita consumo por API u OData, o configura un destino compatible para entregar resultados.

## Dónde trabajar

| Módulo | Pregunta que resuelve |
|---|---|
| Catálogo y archivos | ¿Qué datos tengo y cómo se ven? |
| Conexiones | ¿De qué fuente obtengo los datos? |
| Recetas y plantillas | ¿Qué reglas de preparación puedo volver a aplicar? |
| Flujos de datos | ¿Qué tablas se procesan, qué versión está publicada y qué ocurrió en una corrida? |
| Gold | ¿Qué resultado analítico está disponible y qué columnas contiene? |
| Tableros | ¿Cómo exploro o presento el resultado? |
| Destinos y tokens | ¿Cómo lo recibe otro sistema y qué acceso tiene? |
