# Consumir datos Gold

Solicita al administrador del espacio un token de acceso personal (PAT) con acceso a los datos requeridos y la URL de la API de tu entorno. El alcance se limita al espacio de trabajo del token y, si corresponde, a su colección. Guarda el token en un gestor de secretos o en una variable de entorno.

## Primera consulta

```bash
curl --fail-with-body -H "Authorization: Bearer ${LORIAN_PAT}" \
  "${LORIAN_API_URL}/api/public/v1/datasets"
```

Usa el identificador de la consulta Gold del catálogo como `LORIAN_DATASET_ID`.

| Método y ruta | Uso |
|---|---|
| `GET /api/public/v1/datasets` | Lista los datasets accesibles. |
| `GET /api/public/v1/datasets/{queryId}` | Devuelve el resumen y las columnas. |
| `GET /api/public/v1/datasets/{queryId}/data` | Descarga en streaming. `format=csv` es el valor predeterminado y `format=parquet` selecciona Parquet. `version=N` solicita una versión específica. Si se omite, se usa la última disponible. |

```bash
curl --fail-with-body -H "Authorization: Bearer ${LORIAN_PAT}" \
  "${LORIAN_API_URL}/api/public/v1/datasets/${LORIAN_DATASET_ID}/data?format=parquet" \
  --output ventas.parquet
```

## OData

Usa la URL base `/api/public/odata/v1/collections/{collectionId}` con un PAT autorizado para la colección.

- `GET` a la URL base descubre los conjuntos disponibles.
- `GET` a la URL base más `/$metadata` obtiene el esquema.
- `GET` a la URL base más `/{entitySet}` lee filas. Sigue `@odata.nextLink` cuando esté presente. El servidor usa `$skiptoken` para continuar.

## Diagnóstico

Un `401` requiere comprobar el encabezado de autorización y la vigencia del token. Ante un `404` de OData, vuelve a consultar el documento de servicio para confirmar el nombre y que el conjunto esté disponible para ese token. Un `$skiptoken` inválido devuelve `400`.

Los ejemplos se contrastaron con los controladores del backend y requieren credenciales de un entorno para probarse en vivo.
