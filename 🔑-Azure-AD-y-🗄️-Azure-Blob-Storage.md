

## 🔑 Azure Active Directory (Azure AD)

**¿Qué es?**
Es el sistema de **identidad y autenticación** de Azure.
Sirve para decirle a Azure: *"Soy yo, esta aplicación, y tengo permiso para hacer cosas."*

**Analogía simple:**
> Es como tu **DNI**. Te identifica, pero no es donde guardas tus cosas.

**Las credenciales que tienes:**
```
AZURE_TENANT_ID   → El "edificio" de tu empresa en Azure (el directorio)
AZURE_CLIENT_ID   → El "nombre" de tu aplicación
AZURE_SECRET      → La "contraseña" de tu aplicación
```

**¿Para qué se usa en este proyecto?**
Para que la app pueda conectarse a servicios de Azure de forma segura.

---

## 🗄️ Azure Blob Storage

**¿Qué es?**
Es el sistema de **almacenamiento de ficheros** de Azure.
Sirve para guardar imágenes, PDFs, vídeos, cualquier fichero.

**Analogía simple:**
> Es como un **disco duro en la nube**. Aquí es donde se guardan las imágenes.

**Las credenciales que necesitas:**
```
AccountName             → El nombre de tu "disco duro" en Azure
AccountKey              → La llave para abrirlo
Connection String       → Todo junto en una sola cadena de texto
Container Name          → La "carpeta" dentro del disco donde guardas los ficheros
```

**Ejemplo de Connection String:**
```
DefaultEndpointsProtocol=https;AccountName=miCuenta;AccountKey=miClave;EndpointSuffix=core.windows.net
```

---

## 📊 Resumen visual

```
Azure AD                          Azure Blob Storage
────────────────────              ────────────────────
¿Quién eres?                      ¿Dónde guardas las cosas?
Identidad / Autenticación         Almacenamiento de ficheros
TENANT_ID, CLIENT_ID, SECRET      AccountName, AccountKey, ContainerName
Como tu DNI                       Como tu disco duro
```

---


