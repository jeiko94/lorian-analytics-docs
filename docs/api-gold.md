# Consumir datos Gold

Solicita al administrador del espacio un token de acceso personal (PAT) con acceso a los datos requeridos y la URL de la API de tu entorno. El alcance se limita al espacio de trabajo del token y, si corresponde, a su colección. Guarda el token en un gestor de secretos o en una variable de entorno.

## Primera consulta

```bash
curl --fail-with-body -H "Authorization: Bearer ${LORIAN_PAT}" \
  "${LORIAN_API_URL}/api/public/v1/datasets"
```

Usa el identificador de la consulta Gold del catálogo como `LORIAN_DATASET_ID`.

### Qué devuelve el catálogo

Cada elemento identifica una consulta Gold y describe su último resultado disponible. Ejemplo ficticio:

```json
[
  {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Ventas por región",
    "description": "Ventas consolidadas por región y mes",
    "workspaceName": "Comercial",
    "lastRunAt": "2026-11-30T15:00:00Z",
    "latestVersion": 7,
    "rowCount": 120,
    "columnCount": 3,
    "availableFormats": ["csv", "parquet"]
  }
]
```

El detalle añade `columns` con el nombre, tipo y descripción disponible de cada columna. Cuando aplica, también expone `definitionVersion` y `resultNumber`. La primera identifica la definición que produjo el resultado y el segundo identifica el resultado servido.

| Método y ruta | Uso |
|---|---|
| `GET /api/public/v1/datasets` | Lista los datasets accesibles. |
| `GET /api/public/v1/datasets/{queryId}` | Devuelve el resumen y las columnas. |
| `GET /api/public/v1/datasets/{queryId}/data` | Descarga en streaming. `format=csv` es el valor predeterminado y `format=parquet` selecciona Parquet. `version=N` solicita una versión específica. Si se omite, se usa la última disponible. |

## Descargar un resultado

Consulta `availableFormats` antes de seleccionar el formato. Para repetir una carga o conciliar un periodo, usa el número de resultado que quieres reproducir. Este ejemplo descarga la versión 7 del dataset ficticio.

```bash
curl --fail-with-body -H "Authorization: Bearer ${LORIAN_PAT}" \
  "${LORIAN_API_URL}/api/public/v1/datasets/${LORIAN_DATASET_ID}/data?format=parquet&version=7" \
  --output ventas.parquet
```

## OData

Usa la URL base `/api/public/odata/v1/collections/{collectionId}` con un PAT autorizado para la colección.

- `GET` a la URL base descubre los conjuntos disponibles.
- `GET` a la URL base más `/$metadata` obtiene el esquema.
- `GET` a la URL base más `/{entitySet}` lee filas. Sigue `@odata.nextLink` cuando esté presente. El servidor usa `$skiptoken` para continuar.

```bash
curl --fail-with-body -H "Authorization: Bearer ${LORIAN_PAT}" \
  "${LORIAN_API_URL}/api/public/odata/v1/collections/${LORIAN_COLLECTION_ID}"
```

Usa el nombre del conjunto que devuelve el documento de servicio. Conserva la autorización al seguir el enlace de paginación del mismo servicio. Para un cliente OData que use autenticación Basic, Lorian admite el PAT como usuario o como contraseña. Usa siempre HTTPS.

## Diagnóstico

| Situación | Qué comprobar |
|---|---|
| `401` | Encabezado de autorización, vigencia del token y posible revocación. |
| `404` | Identificador, alcance del token y disponibilidad del resultado o versión. En OData, vuelve a descubrir los conjuntos en el documento de servicio. |
| `invalid_format` | Usa `csv` o `parquet`. Si el formato está restringido por el plan, revisa `availableFormats`. |
| `400` con `invalid_skiptoken` | Usa el enlace de continuación devuelto por OData. |

Los ejemplos se contrastaron con los controladores del backend y requieren credenciales de un entorno para probarse en vivo.
