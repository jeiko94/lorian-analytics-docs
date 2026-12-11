# Operación de flujos y consumo

## Antes de publicar

- Comprueba que la fuente corresponde al periodo esperado y que sus columnas clave siguen presentes.
- Prueba el borrador y compara filas, claves y totales de negocio. Por ejemplo, registra cuánto cambia el total al apartar registros inválidos.
- Revisa el impacto en modelos Gold y consumidores si cambias nombres o tipos de columnas.

## Cuando una corrida se retrasa o falla

| Síntoma | Qué revisar | Qué confirmar al recuperar |
|---|---|---|
| No hay datos nuevos | Estado del origen, última sincronización y calendario de ejecución. | Llegó la entrada esperada y el flujo la procesó. |
| Una tabla falla | Etapa, mensajes y cambios de esquema. | La regla corregida procesa la tabla con los tipos esperados. |
| Hay datos en cuarentena | Regla que apartó las filas, volumen y efecto sobre los totales. | El equipo aceptó el descarte o corrigió el dato de origen. |
| Un tablero sigue mostrando datos anteriores | Última corrida de Gold y versión servida por la fuente del tablero. | El consumidor está leyendo el resultado esperado. |
| Una integración pierde acceso | Vigencia del token, espacio y colección autorizada. | El catálogo devuelve únicamente los datasets esperados. |

Al reportar un incidente, incluye el identificador de la corrida, la etapa, la hora, la versión esperada y el código de error disponible. Mantén las credenciales y los datos de clientes fuera del reporte.

## Consumidores recurrentes

Registra el identificador del dataset y la versión que importaste. Para reconciliar informes, conserva también el esquema y los conteos que verificaste. En descargas por lotes, completa la transferencia antes de reemplazar el archivo que usan tus procesos. Consulta la [API Gold](api-gold.md) para fijar una versión explícita.
