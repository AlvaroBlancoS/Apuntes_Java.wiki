# Paso 1 — Añadir credenciales en `.env/local.env`

Abre el fichero `.env/local.env` y añade estas líneas al final:

```env
# Azure Blob Storage
AZURE_STORAGE_CONNECTION_STRING=DefaultEndpointsProtocol=https;AccountName=TU_CUENTA;AccountKey=TU_CLAVE;EndpointSuffix=core.windows.net
AZURE_STORAGE_CONTAINER_NAME=tu-contenedor
```

> ⚠️ Sustituye `TU_CUENTA`, `TU_CLAVE` y `tu-contenedor` por los valores reales que te dé tu equipo/DevOps.

El fichero quedará así:
```env
AZURE_TENANT_ID=3048dc87-...
AZURE_CLIENT_ID=6e041542-...
AZURE_SECRET=c4a8Q~...

# Azure Blob Storage
AZURE_STORAGE_CONNECTION_STRING=DefaultEndpointsProtocol=https;AccountName=...
AZURE_STORAGE_CONTAINER_NAME=tu-contenedor
```

---

# Paso 2 — Activar Azure en `.../application.yml`

Abre el fichero y pon esto:

```yaml
nttdata:
  green-deal:
    blob-storage:
      persistence:
        enabled: true
      azure:
        enabled: true
        connection-string: ${AZURE_STORAGE_CONNECTION_STRING}
        container-name: ${AZURE_STORAGE_CONTAINER_NAME}
```

> ℹ️ Las variables `${AZURE_STORAGE_CONNECTION_STRING}` y `${AZURE_STORAGE_CONTAINER_NAME}` las coge automáticamente del `local.env` o `service.env` que configuraste en el Paso 1.

---

# Paso 3 — Usar el servicio de blob en tu código

Una vez configurado Azure, cualquier servicio que necesite subir ficheros debe inyectar `BlobStoringService`.

> ℹ️ `BlobStoringService` es una **interfaz**. Spring inyectará automáticamente `AzureS3BlobStoringService` cuando Azure esté activado. Tu código no necesita saber cuál es la implementación.

## Ejemplo completo

```java
import com.nttdata.greendeal.blobStorage.api.BlobStoringService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.web.multipart.MultipartFile;

@Service
@RequiredArgsConstructor
public class MiServicio {

    private final BlobStoringService blobStoringService;

    // SUBIR un fichero
    public String subirImagen(MultipartFile file) throws IOException {
        if (file == null || file.isEmpty()) {
            throw new IllegalArgumentException("El fichero no puede estar vacío");
        }

        byte[] bytes = file.getBytes();
        String blobId = blobStoringService.storeBlob(bytes);

        return blobId; // Guarda este ID en BD para poder recuperar la imagen después
    }

    // RECUPERAR un fichero (devuelve los bytes)
    public byte[] descargarImagen(String blobId) {
        byte[] data = blobStoringService.retrieveBlob(blobId);

        if (data == null) {
            throw new RuntimeException("No se encontró la imagen con ID: " + blobId);
        }

        return data;
    }

    // BORRAR un fichero
    public void borrarImagen(String blobId) {
        blobStoringService.deleteBlob(blobId);
    }

    // SUBIR imagen en Base64 (cuando el frontend manda la imagen como texto)
    public String subirImagenBase64(String base64String) {
        byte[] bytes = blobStoringService.decodeBase64(base64String);

        if (bytes == null) {
            throw new IllegalArgumentException("Base64 inválido");
        }

        return blobStoringService.storeBlob(bytes);
    }

    // RECUPERAR imagen como Base64 (para enviar al frontend)
    public String descargarImagenBase64(String blobId) {
        byte[] bytes = blobStoringService.retrieveBlob(blobId);
        return blobStoringService.encodeBase64(bytes);
    }
}
```

### ¿Qué devuelve `storeBlob()`?
Un **UUID** único (ej: `"a3f2c1d4-..."`). Este ID es lo que hay que guardar en la base de datos para poder recuperar o borrar la imagen después.

### Resumen de métodos

| Método | Para qué sirve |
|---|---|
| `storeBlob(byte[])` | Sube el fichero a Azure y devuelve un ID |
| `retrieveBlob(String blobId)` | Descarga el fichero de Azure por su ID |
| `deleteBlob(String blobId)` | Borra el fichero de Azure por su ID |
| `encodeBase64(byte[])` | Convierte bytes a texto Base64 |
| `decodeBase64(String)` | Convierte texto Base64 a bytes |

---

## ¿Cómo verificar que funciona?

1. Arranca el servicio
2. Abre Swagger en `http://localhost:xxxx/swagger-ui.html`
3. Llama al endpoint que creaste para subir una imagen
4. Comprueba en la base de datos:
```sql
SELECT * FROM public.blob_file ORDER BY id DESC LIMIT 1;
```
El campo `url` tendrá la URL de la imagen en Azure.
