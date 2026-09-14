## 🔑 AWS IAM (Identity and Access Management)

**¿Qué es?**
Es el sistema de **identidad y autenticación** de Amazon.
Sirve para decirle a AWS: *"Soy yo, esta aplicación, y tengo permiso para hacer cosas."*

**Analogía simple:**
> Es como tu **DNI**. Te identifica, pero no es donde guardas tus cosas.

**Las credenciales que tienes:**
```
AWS_ACCESS_KEY_ID       → El "nombre de usuario" de tu aplicación
AWS_SECRET_ACCESS_KEY   → La "contraseña" de tu aplicación
```

**¿Para qué se usa en este proyecto?**
Para que la app pueda conectarse a servicios de AWS de forma segura.

---

## 🗄️ AWS S3 (Simple Storage Service)

**¿Qué es?**
Es el sistema de **almacenamiento de ficheros** de Amazon.
Sirve para guardar imágenes, PDFs, vídeos, cualquier fichero.

**Analogía simple:**
> Es como un **disco duro en la nube**. Aquí es donde se guardan las imágenes.

**Las credenciales que necesitas:**
```
AWS_ACCESS_KEY_ID       → Quién eres (viene de IAM)
AWS_SECRET_ACCESS_KEY   → Tu contraseña (viene de IAM)
BUCKET_NAME             → La "carpeta principal" donde guardas los ficheros
REGION                  → En qué zona del mundo está el disco (ej: eu-west-1)
```

---

## 📊 Resumen visual — AWS

```
AWS IAM                           AWS S3
────────────────────              ────────────────────
¿Quién eres?                      ¿Dónde guardas las cosas?
Identidad / Autenticación         Almacenamiento de ficheros
ACCESS_KEY_ID, SECRET_ACCESS_KEY  BucketName, Region
Como tu DNI                       Como tu disco duro
```

---

## 📊 Comparativa Azure vs AWS

```
Concepto                Azure                        AWS
────────────────────    ─────────────────────────    ──────────────────────
Autenticación           Azure AD                     IAM
Almacenamiento          Azure Blob Storage            S3
"Carpeta principal"     Container                     Bucket
Credenciales auth       TENANT_ID, CLIENT_ID, SECRET  ACCESS_KEY, SECRET_KEY
Credenciales storage    AccountName + AccountKey      ACCESS_KEY + SECRET_KEY (mismas)
```

> 💡 **Diferencia clave**: En AWS, las mismas credenciales (ACCESS_KEY + SECRET_KEY) sirven tanto para autenticarse como para acceder a S3. En Azure son cosas separadas.