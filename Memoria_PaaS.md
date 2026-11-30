# Memoria_PaaS — Caso 3: Docker Compose con IA en Azure App Service

> Estado: el proyecto está preparado y probado localmente. No se ha creado un despliegue real en una suscripción Azure desde este entorno. Las URLs reales, nombres de recursos y capturas deben completarse al ejecutar los comandos desde una cuenta propia.

## 1. Descripción del despliegue elegido

Se implementa el caso 3 de la práctica: una aplicación Docker Compose multicontenedor desplegada en Azure App Service para Linux. El contenedor `chat` proporciona una interfaz web Flask, identifica chats por la cookie firmada del navegador, permite editar títulos y persiste conversaciones y mensajes en SQLite. Al enviar un mensaje, `chat` reenvía el historial al contenedor `ia`. Este segundo contenedor valida la petición, consulta Gemini y devuelve el texto generado.

Azure App Service expone una única URL pública correspondiente al puerto 8080 de `chat`. El contenedor `ia` no publica puertos al exterior y es alcanzable desde `chat` mediante el nombre interno `ia:8000`. Las imágenes se almacenan en ACR y se descargan desde App Service. La clave Gemini se configura como App setting, nunca en Compose ni en una imagen. Para persistencia, se habilita el almacenamiento de App Service y se monta una carpeta del directorio `${WEBAPP_STORAGE_HOME}` en `/data`, donde se guarda `chats.db`.

Los recursos usados son un grupo de recursos, Azure Container Registry, un plan Linux App Service B1 y una aplicación web Linux con configuración Docker Compose. App Service administra la plataforma y los contenedores; el usuario administra las imágenes, secretos, configuración y datos. El despliegue se realiza por Azure CLI, dejando el portal solo para comprobar recursos y aplicaciones.

## 2. Arquitectura y comunicación

```text
Usuario
  |
  | HTTPS
  v
Azure App Service, URL única
  |
  +-- chat :8080 (Flask + SQLite)
       |
       | red interna Compose, http://ia:8000
       v
     ia :8000 (Flask)
       |
       | HTTPS
       v
     API Gemini
```

La comunicación comprobada es:

1. El navegador crea o selecciona un chat.
2. `chat` guarda el mensaje del usuario en SQLite.
3. `chat` envía hasta 40 mensajes de historial a `POST http://ia:8000/v1/chat`.
4. `ia` transforma el historial al formato Gemini, añade la clave mediante cabecera y espera la respuesta.
5. `ia` devuelve JSON con `reply`.
6. `chat` guarda la respuesta como mensaje `model` y la muestra al navegador.

## 3. Contenedores e imágenes

| Imagen | Base Docker Hub | Dockerfile | Función |
|---|---|---|---|
| `<ACR>.azurecr.io/chat:v1` | `python:3.12-slim` | `chat_service/Dockerfile` | Web, rutas API y SQLite |
| `<ACR>.azurecr.io/ia:v1` | `python:3.12-slim` | `ai_service/Dockerfile` | Adaptador privado a Gemini |

Se añadieron Flask, Gunicorn y Requests a las dependencias. Gunicorn sirve cada aplicación. Se añadió validación de entradas, límites de longitud, sesiones firmadas por Flask y conexiones SQLite controladas por petición. La interfaz permite crear, renombrar y eliminar chats; se pueden renombrar con doble clic tanto desde la lista como desde el título abierto. Enter envía el mensaje y Shift+Enter inserta un salto de línea.

El Dockerfile de `chat`:

1. Parte de Python slim.
2. Instala dependencias.
3. Copia la aplicación, plantillas y recursos estáticos.
4. Expone el puerto 8080.
5. Arranca Gunicorn enlazado a `0.0.0.0:8080`.

El Dockerfile de `ia`:

1. Parte de Python slim.
2. Instala dependencias.
3. Copia `app.py`.
4. Expone el puerto 8000.
5. Arranca Gunicorn enlazado a `0.0.0.0:8000`.

No se utiliza Docker Hub para el despliegue en Azure: las imágenes finales se construyen en ACR mediante `az acr build` y el Compose solo referencia el registro privado.

## 4. Prueba local

Requisitos: Docker Engine y Docker Compose v2, y una clave Gemini válida recién creada.

1. Crea un fichero de entorno sin subirlo al repositorio:

   ```sh
   cp .env.example .env
   ```

2. Edita `.env` y sustituye las claves ficticias.

3. Construye y arranca:

   ```sh
   docker compose -f compose.local.yaml up --build -d
   docker compose -f compose.local.yaml ps
   ```

   **[Insertar aquí la captura `05-compose-local.png`: salida de `docker compose ps` con ambos servicios saludables.]**

4. Abre `http://localhost:8080`.

5. Crea al menos dos chats, renombra uno con doble clic en la lista y otro desde el título de la conversación, y prueba el envío con Enter y los saltos de línea con Shift+Enter.

   **[Insertar aquí la captura `06-interfaz-chats.png`: interfaz con varios chats y títulos editables.]**

   **[Insertar aquí la captura `07-chat-gemini.png`: intercambio real de mensajes con Gemini, sin datos personales.]**

6. Comprueba salud y persistencia:

   ```sh
   curl -fsS http://localhost:8080/healthz
   docker compose -f compose.local.yaml restart chat
   docker compose -f compose.local.yaml logs --tail=100 chat ia
   ```

   **[Insertar aquí la captura `08-persistencia-reinicio.png`: chats visibles después de reiniciar `chat`.]**

7. Conserva datos al detener:

   ```sh
   docker compose -f compose.local.yaml down
   ```

   Para borrarlos:

   ```sh
   docker compose -f compose.local.yaml down -v
   ```

El Compose local contiene `build` y un volumen nombrado. Es distinto del [compose.yaml](compose.yaml) enviado a App Service: este último solo tiene imágenes de ACR y volumen bajo `${WEBAPP_STORAGE_HOME}`.

## 5. Compose enviado a Azure

El contenido utilizado para App Service es:

```yaml
services:
  ia:
    image: REPLACE_ACR.azurecr.io/ia:v1
    environment:
      GEMINI_API_KEY:
      GEMINI_MODEL: gemini-3.1-flash-lite
    expose:
      - "8000"
    restart: unless-stopped

  chat:
    image: REPLACE_ACR.azurecr.io/chat:v1
    depends_on:
      - ia
    environment:
      AI_SERVICE_URL: http://ia:8000
      DATABASE_PATH: /data/chats.db
      FLASK_SECRET_KEY:
    ports:
      - "8080:8080"
    volumes:
      - ${WEBAPP_STORAGE_HOME}/chat:/data
    restart: unless-stopped
```

Se conserva `depends_on` con una condición de salud local, aunque App Service puede ignorarla; los dos contenedores se encuentran al mismo tiempo y `chat` maneja temporalmente el error si `ia` todavía no está listo. Los healthchecks verifican `/healthz` en ambos contenedores.

## 6. Despliegue en Azure por consola

### 6.1 Variables y acceso

Antes de crear recursos, comprueba los requisitos: una suscripción Azure activa con permisos para crear ACR y App Service, Azure CLI y Docker Compose disponibles, Python 3 para generar la clave Flask, una clave Gemini válida y una región con cuota disponible. Si todavía no tienes las herramientas, sigue las guías oficiales de [instalación de Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) y [Docker Engine](https://docs.docker.com/engine/install/). El plan `B1` tiene coste mientras exista; revisa precios y cuotas y elimina los recursos al terminar si ya no los necesitas (apartado 6.8).

Ejecuta los comandos en una misma terminal Bash, porque las variables exportadas se reutilizan en los pasos posteriores. Inicia sesión y comprueba la suscripción activa:

```sh
az login
az account list --output table
az account set --subscription "<SUBSCRIPCIÓN>"
az account show --query "{subscription:name, id:id, tenant:tenantId}" --output table
az version
docker version
docker compose version
```

Sustituye `<SUBSCRIPCIÓN>` por el nombre o identificador correcto. Define los valores de este despliegue:

```sh
export LOCATION="westeurope"
export RG="rg-ics-chat-gemini"
export ACR="<ACR_UNICO>"
export PLAN="plan-ics"
export APP="<APP_UNICA>"
export SKU="B1"
```

`ACR` debe ser único globalmente, en minúsculas y compuesto por letras y números. `APP` también debe ser único globalmente porque formará parte de `https://<APP>.azurewebsites.net`. Cambia los nombres de ejemplo si ya están ocupados. Comprueba la disponibilidad del nombre ACR:

```sh
az acr check-name --name "$ACR" --query nameAvailable --output tsv
```

El resultado esperado es `true`. La creación y configuración se hace con Azure CLI; el portal se puede usar después para revisar los recursos y obtener las capturas requeridas.

### 6.2 Recursos e imágenes

Primero crea el grupo de recursos, que contendrá los componentes del ejemplo:

```sh
az group create --name "$RG" --location "$LOCATION"
az group show --name "$RG" --query "{name:name, location:location}" --output table
```

Después crea el ACR con SKU Basic:

```sh
az acr create --resource-group "$RG" --name "$ACR" --sku Basic
```

Construye las dos imágenes en ACR, desde la raíz del repositorio. Cada ruta final es el contexto de construcción que contiene el Dockerfile del servicio:

```sh
az acr build --registry "$ACR" --image chat:v1 ./chat_service
az acr build --registry "$ACR" --image ia:v1 ./ai_service
```

Espera a que ambos comandos terminen correctamente. Comprueba que existen los dos repositorios y la etiqueta `v1`:

```sh
az acr repository list --name "$ACR" --output table
az acr repository show-tags --name "$ACR" --repository chat --output table
az acr repository show-tags --name "$ACR" --repository ia --output table
```

La lista debe mostrar `chat` e `ia`, y cada consulta de etiquetas debe incluir `v1`. Si una imagen falta, repite el `az acr build` correspondiente antes de continuar.

**[Insertar aquí la captura `01-acr-imagenes.png`: salida de `az acr repository list` mostrando las imágenes `chat` e `ia`.]**

### 6.3 Compose definitivo

Abre [compose.yaml](compose.yaml) en el editor. Reemplaza `REPLACE_ACR` en las dos referencias de imagen por el valor de `$ACR`, sin `https://` ni rutas adicionales:

```yaml
image: <ACR_UNICO>.azurecr.io/chat:v1
image: <ACR_UNICO>.azurecr.io/ia:v1
```

Guarda el fichero y comprueba que las dos imágenes llevan el mismo nombre de registro y la etiqueta `v1`, y que ya no aparece `REPLACE_ACR`. No añadas `GEMINI_API_KEY`, `FLASK_SECRET_KEY`, contraseñas ni tokens al Compose. No cambies los puertos, las rutas de datos ni `AI_SERVICE_URL`: son los valores definidos para la comunicación entre servicios.

### 6.4 Plan y aplicación multicontenedor

El plan Linux define la capacidad y el nivel de servicio. Crea el plan y comprueba el SKU:

```sh
az appservice plan create \
  --name "$PLAN" --resource-group "$RG" \
  --is-linux --sku "$SKU"
az appservice plan show \
  --resource-group "$RG" --name "$PLAN" \
  --query "{name:name, location:location, kind:kind, sku:sku.name}" \
  --output table
```

Ahora crea la Web App configurada para cargar el Compose:

```sh
az webapp create \
  --resource-group "$RG" \
  --plan "$PLAN" \
  --name "$APP" \
  --multicontainer-config-type compose \
  --multicontainer-config-file compose.yaml
```

Comprueba que se creó y anota el hostname que asignó Azure:

```sh
az webapp show \
  --resource-group "$RG" --name "$APP" \
  --query "{name:name, state:state, host:defaultHostName, location:location}" \
  --output table
```

La aplicación todavía puede no iniciar: falta autorizar la descarga de las imágenes y configurar los App settings en los siguientes pasos.

**[Insertar aquí la captura `02-recursos-azure.png`: resultado de CLI que confirme el plan Linux y la aplicación web creados.]**

**[Insertar aquí la captura `03-compose-app-service.png`: configuración Docker Compose multicontenedor activa en App Service, sin datos sensibles.]**

### 6.5 Registro privado

App Service necesita permiso para descargar las imágenes privadas. Para esta práctica se usa temporalmente el usuario administrador de ACR. En producción es preferible una identidad administrada con el rol mínimo necesario.

```sh
az acr update --name "$ACR" --admin-enabled true
ACR_USER=$(az acr credential show --name "$ACR" --query username -o tsv)
ACR_PASS=$(az acr credential show --name "$ACR" --query 'passwords[0].value' -o tsv)

az webapp config container set \
  --resource-group "$RG" \
  --name "$APP" \
  --container-registry-url "https://$ACR.azurecr.io" \
  --container-registry-user "$ACR_USER" \
  --container-registry-password "$ACR_PASS"

unset ACR_PASS ACR_USER
```

No escribas ni captures `ACR_PASS`. Desactiva el usuario administrador únicamente cuando hayas configurado y probado un mecanismo alternativo de acceso para App Service.

**[Esta comprobación puede incluirse junto con la captura `03-compose-app-service.png`; no captures ni publiques credenciales del registro.]**

### 6.6 Secretos y persistencia

Los App settings se inyectan como variables de entorno. La siguiente secuencia pide la clave Gemini sin mostrarla mientras se escribe, genera una clave Flask nueva y configura el modelo y la ruta de SQLite. Ejecútala en una terminal Bash interactiva:

```sh
read -rsp "Pega la clave API Gemini: " GEMINI_KEY
printf '\n'
FLASK_SECRET=$(python3 -c 'import secrets; print(secrets.token_urlsafe(48))')

az webapp config appsettings set \
  --resource-group "$RG" \
  --name "$APP" \
  --settings \
    WEBSITES_ENABLE_APP_SERVICE_STORAGE=true \
    GEMINI_API_KEY="$GEMINI_KEY" \
    GEMINI_MODEL="gemini-3.1-flash-lite" \
    FLASK_SECRET_KEY="$FLASK_SECRET" \
    AI_SERVICE_URL="http://ia:8000" \
    DATABASE_PATH="/data/chats.db"

unset GEMINI_KEY FLASK_SECRET
```

La clave Gemini debe ser válida y no estar expuesta anteriormente. `GEMINI_MODEL` debe estar habilitado para la clave y soportar `generateContent`; el valor probado para este proyecto es `gemini-3.1-flash-lite`. No ejecutes `echo "$GEMINI_KEY"` ni muestres valores secretos al hacer capturas.

`WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` habilita el almacenamiento persistente de App Service. El montaje `${WEBAPP_STORAGE_HOME}/chat:/data` guarda `/data/chats.db` fuera del sistema de archivos efímero del contenedor. Al reiniciarlo o recrearlo, los datos deben conservarse.

Comprueba que se han guardado los nombres de los ajustes sin mostrar sus valores:

```sh
az webapp config appsettings list \
  --resource-group "$RG" --name "$APP" \
  --query "[].name" --output tsv
```

Confirma que aparecen `GEMINI_API_KEY`, `GEMINI_MODEL`, `FLASK_SECRET_KEY`, `AI_SERVICE_URL`, `DATABASE_PATH` y `WEBSITES_ENABLE_APP_SERVICE_STORAGE`. No uses una consulta que imprima valores secretos en una captura.

**[Insertar aquí la captura `04-app-settings.png`: nombres de los App settings configurados; ocultar completamente los valores secretos, en especial `GEMINI_API_KEY` y `FLASK_SECRET_KEY`.]**

### 6.7 Actualización y comprobación

Una vez configurado el acceso a ACR y los App settings, guarda la configuración Compose para que App Service descargue las imágenes con sus ajustes finales. Repite este paso cada vez que cambies las referencias de imagen o el Compose:

```sh
az webapp config container set \
  --resource-group "$RG" \
  --name "$APP" \
  --multicontainer-config-type compose \
  --multicontainer-config-file compose.yaml

az webapp restart --resource-group "$RG" --name "$APP"
```

Espera a que se inicien los contenedores y comprueba el estado de la Web App:

```sh
az webapp show \
  --resource-group "$RG" --name "$APP" \
  --query "{state:state, host:defaultHostName}" --output table
```

Activa el registro de contenedores antes de consultar los eventos de arranque:

```sh
az webapp log config \
  --resource-group "$RG" --name "$APP" \
  --docker-container-logging filesystem
```

Obtén la URL pública y prueba el endpoint de salud:

```sh
HOST=$(az webapp show --resource-group "$RG" --name "$APP" \
  --query defaultHostName --output tsv)
printf 'https://%s\n' "$HOST"
curl -fsS "https://$HOST/healthz"
```

Abre `https://$HOST` en el navegador. Crea un chat, envía un mensaje a Gemini y comprueba que aparece una respuesta. Si `/healthz` no devuelve `{"status":"ok"}` o no aparece la página, revisa los logs antes de cambiar la configuración.

Sigue los logs en tiempo real:

```sh
az webapp log tail --resource-group "$RG" --name "$APP"
```

El comando permanece conectado; pulsa `Ctrl+C` para salir. Comprueba que aparecen eventos de `chat` e `ia` o los mensajes de diagnóstico disponibles. No incluyas secretos ni tokens en las capturas.

Para comprobar la persistencia, crea un chat y un mensaje, reinicia la aplicación y vuelve a comprobarlos:

```sh
az webapp restart --resource-group "$RG" --name "$APP"
curl -fsS "https://$HOST/healthz"
```

El reinicio puede tardar. Si falla el primer `curl`, espera unos segundos y vuelve a probar. La conversación debe seguir en la lista después de recargar la página.

**URL pública real (completar tras el despliegue):** `https://<HOST_REAL>`.

No existe URL pública para `ia`. Solo `chat` está publicado por el puerto 8080; el nombre `ia` solo pertenece a la red interna de Compose.

**[Insertar aquí la captura `10-url-publica.png`: aplicación abierta desde el navegador usando la URL real de App Service.]**

**[Insertar aquí la captura `09-logs-app-service.png`: salida de `az webapp log tail` con los eventos de los contenedores, sin claves ni tokens.]**

### 6.8 Detención y eliminación de recursos

Detener la Web App no elimina el plan ni el ACR y no necesariamente detiene los cargos. Cuando termines y ya no necesites conservar estos recursos, revisa primero qué contiene el grupo:

```sh
az resource list --resource-group "$RG" --output table
az group show --name "$RG" --query "{name:name, location:location}" --output table
```

La eliminación del grupo borra permanentemente la Web App, el plan, el registro y sus imágenes. Ejecuta el comando solo si `$RG` es el grupo exclusivo de esta práctica y ya no necesitas sus recursos o datos:

```sh
az group delete --name "$RG" --yes --no-wait
```

`--no-wait` devuelve el control antes de que termine el borrado. Puedes comprobar su estado con `az group exists --name "$RG"`; no elimines grupos que contengan recursos ajenos a esta práctica.

## 7. Capturas necesarias

Las capturas se insertan en los apartados donde se ejecutan y explican los pasos correspondientes. Esta lista sirve como índice de comprobación para preparar el ZIP. No se deben usar capturas simuladas ni mostrar secretos:

1. `01-acr-imagenes.png` — imágenes del registro ACR, en el apartado 6.2.
2. `02-recursos-azure.png` — plan y aplicación creados, en el apartado 6.4.
3. `03-compose-app-service.png` — Compose multicontenedor activo, en el apartado 6.4.
4. `04-app-settings.png` — nombres de ajustes con valores secretos ocultos, en el apartado 6.6.
5. `05-compose-local.png` — `docker compose ps`, en el apartado 4.
6. `06-interfaz-chats.png` — interfaz con chats y títulos, en el apartado 4.
7. `07-chat-gemini.png` — conversación real, en el apartado 4.
8. `08-persistencia-reinicio.png` — mensajes conservados tras reiniciar, en el apartado 4.
9. `09-logs-app-service.png` — logs de App Service, en el apartado 6.7.
10. `10-url-publica.png` — aplicación abierta con su URL pública, en el apartado 6.7.

Los textos entre corchetes marcan el lugar previsto; reemplázalos por las imágenes reales al completar el despliegue. No se han generado capturas porque todavía no existe un despliegue en Azure.

## 8. Errores y soluciones

- **Diseño inicial erróneo:** se habían descrito Azure Container Apps, pero la práctica pide Docker Compose en Azure App Service para el caso 3. Se corrigió la arquitectura, Compose, persistencia y comandos.
- **Clave expuesta:** la clave proporcionada originalmente debe revocarse. La solución la recibe únicamente como `GEMINI_API_KEY` de App Service y no la escribe en archivos ni imágenes.
- **App Service no hace build:** se eliminó `build` del Compose desplegado. Las imágenes se crean antes con `az acr build` y solo se despliegan desde ACR.
- **Persistencia:** se habilita `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` y se monta `${WEBAPP_STORAGE_HOME}/chat:/data`, evitando perder SQLite al reiniciar.
- **IA no accesible:** `ia` no publica puertos. `chat` usa el nombre DNS interno `ia:8000`.
- **`depends_on` limitado:** App Service puede no respetar el orden de inicio. El endpoint de chat devuelve un error controlado si la IA todavía no está disponible y permite reintentar.
- **Nombres únicos:** ACR y nombre de App Service deben ser únicos en Azure; no se deben copiar literalmente los ejemplos.
- **Límites o cuota de Gemini:** una clave puede carecer de cuota o el modelo puede no estar disponible. En ese caso se revisa el modelo y el estado del proveedor sin guardar la clave en Git.

## 9. Componentes y configuración final

| Componente | Uso |
|---|---|
| Grupo de recursos | Agrupa plan, aplicación y configuración |
| ACR | Aloja `chat:v1` e `ia:v1` |
| Plan App Service Linux B1 | Ejecuta la aplicación Docker Compose |
| Aplicación web multicontenedor | Expone una URL única y mantiene la red interna |
| App settings | Configuran Gemini, Flask y SQLite |
| `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` | Habilita el almacenamiento persistente |
| `${WEBAPP_STORAGE_HOME}/chat:/data` | Conserva `chats.db` |

La entrega final debe ser un único ZIP con PDF, Markdown, capturas, Dockerfiles y Compose. Los archivos generados están en el ZIP sin contener secretos reales. Completa las capturas y la URL real antes de entregar.
