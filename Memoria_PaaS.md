# Memoria_PaaS — Caso 3: Docker Compose con IA en Azure App Service

URL pública Azure App Service `https://icspaas-chat.azurewebsites.net`

> Los nombres y salidas corresponden a esta suscripción. Al reproducir los pasos en otra cuenta, comprueba los nombres globales y adapta los valores propios de la suscripción. Ejecuta los bloques de Azure en una misma terminal Bash para conservar las variables exportadas.

## 1. Descripción del despliegue elegido

La arquitectura elegida para el caso 3 de la práctica es una aplicación Docker Compose multicontenedor en Azure App Service para Linux. El contenedor `chat` proporciona una interfaz web Flask, identifica chats por la cookie firmada del navegador, permite editar títulos y persiste conversaciones y mensajes en SQLite. Al enviar un mensaje, `chat` reenvía el historial al contenedor `ia`. Este segundo contenedor valida la petición, consulta Gemini y devuelve el texto generado. La infraestructura se encuentra operativa en Belgium Central.

Azure App Service expone la URL pública `https://icspaas-chat.azurewebsites.net` en el puerto 8080 de `chat`. El contenedor `ia` no publica puertos al exterior y es alcanzable desde `chat` mediante el nombre interno `ia:8000`. Las imágenes están almacenadas en el ACR `acricspaas`; App Service usa una identidad administrada con el rol `AcrPull`. `FLASK_SECRET_KEY` y `GEMINI_API_KEY` están configuradas como App settings; no se incluyen en Compose ni en las imágenes. El almacenamiento de App Service está habilitado y Compose monta `${WEBAPP_STORAGE_HOME}/chat` en `/data` para guardar `chats.db`.

El despliegue inicial se bloqueó porque no había capacidad B1 en Spain Central y la cuota B1 era 0 en France Central. En un nuevo intento se eligió Belgium Central y allí se crearon el plan Linux B1, la Web App, el ACR Basic y las dos imágenes. Los secretos de runtime ya están configurados, los endpoints responden correctamente y los recursos permanecen activos.

## 2. Configuración de los contenedores y comunicación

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

La comunicación comprobada en Azure y en local es:

1. El navegador crea o selecciona un chat.
2. `chat` guarda el mensaje del usuario en SQLite.
3. `chat` envía hasta 40 mensajes de historial a `POST http://ia:8000/v1/chat`.
4. `ia` transforma el historial al formato Gemini, añade la clave mediante cabecera y espera la respuesta.
5. `ia` devuelve JSON con `reply`.
6. `chat` guarda la respuesta como mensaje `model` y la muestra al navegador.

## 3. Imágenes Docker y cambios realizados

| Imagen | Base Docker Hub | Dockerfile | Función |
|---|---|---|---|
| `<ACR>.azurecr.io/chat:v1` | `python:3.12-slim` | `chat_service/Dockerfile` | Web, rutas API y SQLite |
| `<ACR>.azurecr.io/ia:v1` | `python:3.12-slim` | `ai_service/Dockerfile` | Adaptador privado a Gemini |

Las imágenes parten de `python:3.12-slim`. Las dependencias se declaran con versiones fijadas en `chat_service/requirements.txt` y `ai_service/requirements.txt`: Flask y Gunicorn en ambas, y Requests en `chat`. Gunicorn sirve cada aplicación. En ambos Dockerfiles, `PYTHONDONTWRITEBYTECODE=1` evita generar bytecode `.pyc` y `PYTHONUNBUFFERED=1` hace que los logs de Python se emitan sin esperar a que se vacíe el búfer. La clave Gemini se inyecta en tiempo de ejecución y no se copia en la imagen.

Se añadió validación de entradas, límites de longitud, sesiones firmadas por Flask y conexiones SQLite controladas por petición. La interfaz permite crear, renombrar y eliminar chats; se pueden renombrar con doble clic tanto desde la lista como desde el título abierto. Enter envía el mensaje y Shift+Enter inserta un salto de línea.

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

No se utiliza Docker Hub para el despliegue en Azure: las imágenes finales se publican en ACR y el Compose solo referencia el registro privado. En esta suscripción `az acr build` fue denegado por una política de ACR Tasks, así que las imágenes se construyeron localmente y se subieron con `docker push`.

No se publicó una copia de estas imágenes en Docker Hub. Los nombres usados en el registro requerido para Azure son `acricspaas.azurecr.io/chat:v1` y `acricspaas.azurecr.io/ia:v1`.

## 4. Guía paso a paso: prueba local

Requisitos: Docker Engine y Docker Compose v2, y una clave Gemini válida recién creada.

1. Crea un fichero de entorno sin subirlo al repositorio:

   ```sh
   if [ ! -f .env ]; then cp .env.example .env; fi
   ```

2. Edita `.env` si acabas de crearlo y sustituye las claves ficticias. El comando anterior conserva cualquier `.env` que ya existiera.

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

En la revisión del 03-12-2026, ambos servicios locales estuvieron `healthy` y `/healthz` devolvió `{"status":"ok"}`. Se creó un chat temporal, se reinició `chat` y el chat seguía disponible (HTTP 200); se eliminó el chat y se ejecutó `docker compose down`, conservando el volumen. Las pruebas unitarias pasaron: 2 pruebas de `chat` y 3 de `ia`. No se hizo otra llamada local de prueba a Gemini; el intercambio real con Gemini se verificó en Azure en el apartado 6.7.

## 5. Docker Compose de Azure: configuración y contenido

El Compose desplegado está adaptado a la sintaxis documentada para App Service y referencia el ACR actual:

```yaml
version: "3.8"
services:
  ia:
    image: acricspaas.azurecr.io/ia:v1
    environment:
      GEMINI_MODEL: gemini-3.1-flash-lite
    restart: unless-stopped

  chat:
    image: acricspaas.azurecr.io/chat:v1
    environment:
      AI_SERVICE_URL: http://ia:8000
      DATABASE_PATH: /data/chats.db
    ports:
      - "8080:8080"
    volumes:
      - "${WEBAPP_STORAGE_HOME}/chat:/data"
    restart: unless-stopped
```

La [documentación de Microsoft sobre Compose en App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-custom-container#configure-multi-container-apps) indica que esta opción está en preview y se retirará el **31 de marzo de 2027**; para nuevos despliegues recomienda sidecars. También indica que `depends_on`, `networks` y opciones no enumeradas pueden ignorarse. Por eso se omitieron `depends_on`, `expose` y los healthchecks del Compose de Azure. El contenedor `ia` escucha internamente en el puerto 8000 y `chat` queda publicado en 8080. Los secretos no se incluyen en Compose, sino que se configuran como App settings.

## 6. Guía paso a paso: despliegue en Azure por consola

### 6.1 Variables y acceso

Se presupone que la suscripción **Azure for Students** ya está tramitada, activa y operativa; esta memoria no incluye pasos para solicitarla o validarla. Para desplegar, hacen falta permisos para crear ACR y App Service, Azure CLI y Docker Compose disponibles, Python 3 para generar la clave Flask, una clave Gemini válida y cuota en la región elegida. Si todavía no tienes las herramientas, sigue las guías oficiales de [instalación de Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) y [Docker Engine](https://docs.docker.com/engine/install/).

`SKU="B1"` identifica el nivel **App Service Basic B1** del plan Linux; no es una opción gratuita. Aunque la suscripción estudiantil esté activa, App Service B1 y el ACR Basic pueden consumir crédito de forma independiente. Consulta el saldo en Cost Management y la [información de precios de App Service Linux](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/); elimina los recursos al terminar si ya no los necesitas (apartado 6.8). La cuota era 0 en France Central durante el primer intento, pero el plan B1 se creó correctamente en Belgium Central.

Ejecuta los comandos en una misma terminal Bash, porque las variables exportadas se reutilizan en los pasos posteriores. Como la suscripción ya se seleccionó anteriormente, basta con iniciar sesión en Azure CLI. Comprueba opcionalmente que la CLI mantiene la suscripción esperada:

```sh
az login
az account show --query "{subscription:name, id:id, tenant:tenantId}" --output table
az version
docker version
docker compose version
```

La sesión comprobada corresponde a Azure for Students y está habilitada. Estos son los nombres y ubicaciones usados realmente:

```sh
export ACR_RG="rg-ics-chat-gemini"
export APP_RG="rg-ics-appservice"
export ACR="acricspaas"
export ACR_LOCATION="belgiumcentral"
export APP_LOCATION="belgiumcentral"
export PLAN="plan-ics"
export APP="icspaas-chat"
export SKU="B1"
```

Los nombres ACR y Web App se comprobaron disponibles antes de crearlos. Los grupos `rg-ics-chat-gemini` y `rg-ics-appservice`, el ACR `acricspaas`, el plan `plan-ics` y la Web App `icspaas-chat` están creados en Belgium Central. Antes del reintento, el registro ACR se comprobó disponible otra vez, ya que el registro creado en el primer intento había sido eliminado.

```sh
az account show --query "{subscription:name, state:state}" --output table
```

`APP` forma parte de `https://icspaas-chat.azurewebsites.net`.

### 6.2 Recursos e imágenes

En el primer intento se usaron Spain Central y France Central; esos grupos se eliminaron. Para probar Belgium Central, se volvieron a crear ambos grupos en esa región:

```sh
az group create --name "$ACR_RG" --location "$ACR_LOCATION"
az group create --name "$APP_RG" --location "$ACR_LOCATION"
```

El nombre `acricspaas` seguía disponible y se creó con SKU Basic:

```sh
az acr check-name --name "$ACR" --query nameAvailable --output tsv
```

Si la comprobación devuelve `false`, elige otro nombre ACR disponible y actualiza `ACR` y las imágenes en `compose.yaml`. Crea entonces el registro:

```sh
az acr create --resource-group "$ACR_RG" --name "$ACR" --sku Basic
```

Se intentó construir las imágenes mediante ACR Tasks:

```sh
az acr build --registry "$ACR" --image chat:v1 ./chat_service
az acr build --registry "$ACR" --image ia:v1 ./ai_service
```

Azure rechazó las operaciones con `TasksOperationsNotAllowed`. El registro de trabajo conservado contiene el código del error, pero no la salida íntegra del CLI; este bloque muestra únicamente el fragmento confirmado:

```console
$ az acr build --registry "$ACR" --image chat:v1 ./chat_service
ERROR: (TasksOperationsNotAllowed)
```

Como alternativa, se construyeron las imágenes localmente, se inició sesión en ACR y se publicaron por Docker:

```sh
docker build -t "${ACR}.azurecr.io/chat:v1" ./chat_service
docker build -t "${ACR}.azurecr.io/ia:v1" ./ai_service
az acr login --name "$ACR"
docker push "${ACR}.azurecr.io/chat:v1"
docker push "${ACR}.azurecr.io/ia:v1"
```

La publicación volvió a terminar correctamente en el ACR recreado. La verificación mostró los repositorios `chat` e `ia`, ambos con la etiqueta `v1`:

```sh
az acr repository list --name "$ACR" --output table
az acr repository show-tags --name "$ACR" --repository chat --output table
az acr repository show-tags --name "$ACR" --repository ia --output table
```

El registro y las imágenes permanecen activos para el despliegue actual.

**[Pendiente: no se guardó una captura `01-acr-imagenes.png`; puede obtenerse ahora desde el listado de repositorios y etiquetas del ACR.]**

### 6.3 Compose definitivo

El archivo [compose.yaml](compose.yaml) referencia las imágenes que se publicaron:

```yaml
image: acricspaas.azurecr.io/chat:v1
image: acricspaas.azurecr.io/ia:v1
```

No se incluyen secretos en el Compose. `GEMINI_API_KEY` y `FLASK_SECRET_KEY` deben configurarse como App settings. Se añadieron `version: "3.8"` y comillas para el volumen según las restricciones documentadas para Compose en App Service.

### 6.4 Plan y aplicación multicontenedor

El primer intento no pudo crear B1 en Spain Central por falta de capacidad. France Central también falló porque la cuota B1 de la suscripción era 0 (detalles en el apartado 8). Después se comprobó que B1 se ofrece en Belgium Central y se probó allí:

```sh
az group create --name "$APP_RG" --location belgiumcentral
az appservice plan create \
  --name "$PLAN" --resource-group "$APP_RG" \
  --location belgiumcentral --is-linux --sku "$SKU"
```

```console
$ az appservice plan create --name plan-ics --resource-group rg-ics-appservice \
    --location belgiumcentral --is-linux --sku B1
WARNING: Creating App Service Plan 'plan-ics' (Linux, SKU: B1).
"geoRegion": "Belgium Central"
"provisioningState": "Succeeded"
"sku": {"name": "B1", "tier": "Basic"}
"status": "Ready"
```

Con el plan creado, se desplegó la Web App usando el Compose del apartado 6.3 y una identidad administrada para ACR:

```console
$ az webapp create --resource-group rg-ics-appservice --plan plan-ics \
    --name icspaas-chat --multicontainer-config-type COMPOSE \
    --multicontainer-config-file compose.yaml \
    --assign-identity '[system]' --acr-use-identity --acr-identity '[system]'
"defaultHostName": "icspaas-chat.azurewebsites.net"
"location": "Belgium Central"
"state": "Running"
```

**Estado real:** existen el plan B1 y la Web App en Belgium Central. La Web App responde actualmente; la incidencia inicial de arranque por ausencia de `FLASK_SECRET_KEY` se resolvió ejecutando el paso 6.6 (detalles en 6.7).

**[Pendiente: captura `02-recursos-azure.png`; el plan y la Web App ya existen y pueden capturarse en Azure.]**

**[Pendiente: captura `03-compose-app-service.png`; Compose está operativo y se puede capturar en Azure.]**

### 6.5 Registro privado

La Web App usa una identidad administrada del sistema para descargar imágenes privadas. Se concedió el rol mínimo `AcrPull` sobre el ACR y se habilitó el uso de esa identidad para la descarga:

```sh
APP_PRINCIPAL=$(az webapp identity show --resource-group "$APP_RG" --name "$APP" --query principalId -o tsv)
ACR_ID=$(az acr show --resource-group "$ACR_RG" --name "$ACR" --query id -o tsv)
az role assignment create --assignee-object-id "$APP_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"
az webapp config set --resource-group "$APP_RG" --name "$APP" \
  --generic-configurations '{"acrUseManagedIdentityCreds":true}'
```

La asignación se verificó y devolvió `AcrPull`. No se habilitó el usuario administrador del ACR ni se guardaron contraseñas de registro en App Service.

### 6.6 Secretos y persistencia

Se ejecutó este paso en la terminal y se guardaron los App settings para Gemini, Flask, el servicio interno y SQLite. No se muestran aquí los valores de secretos. En otra sesión se comprobó que aparecen estos nombres:

```sh
read -rsp "Pega la clave API Gemini: " GEMINI_KEY
printf '\n'
FLASK_SECRET=$(python3 -c 'import secrets; print(secrets.token_urlsafe(48))')

az webapp config appsettings set \
  --resource-group "$APP_RG" \
  --name "$APP" \
  --settings \
    WEBSITES_ENABLE_APP_SERVICE_STORAGE=true \
    GEMINI_API_KEY="$GEMINI_KEY" \
    GEMINI_MODEL="gemini-3.1-flash-lite" \
    FLASK_SECRET_KEY="$FLASK_SECRET" \
    AI_SERVICE_URL="http://ia:8000" \
    DATABASE_PATH="/data/chats.db" \
  --output none

unset GEMINI_KEY FLASK_SECRET
```

La clave Gemini debe ser válida y `GEMINI_MODEL` debe estar habilitado para ella y soportar `generateContent`; el valor probado para este proyecto es `gemini-3.1-flash-lite`. No ejecutes `echo "$GEMINI_KEY"` ni muestres valores secretos al hacer capturas. La clave Gemini que quedó visible anteriormente fue revocada y reemplazada por el usuario; el nuevo secreto está configurado en Azure. Si vuelve a exponerse, repite el proceso de revocación y sustitución.

`WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` habilita el almacenamiento persistente de App Service. El montaje `${WEBAPP_STORAGE_HOME}/chat:/data` guarda `/data/chats.db` fuera del sistema de archivos efímero del contenedor. Al reiniciarlo o recrearlo, los datos deben conservarse.

Comprueba que se han guardado los nombres de los ajustes sin mostrar sus valores:

```sh
az webapp config appsettings list \
  --resource-group "$APP_RG" --name "$APP" \
  --query "[].name" --output tsv
```

La salida contiene `WEBSITES_ENABLE_APP_SERVICE_STORAGE`, `WEBSITE_HTTPLOGGING_RETENTION_DAYS`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `FLASK_SECRET_KEY`, `AI_SERVICE_URL` y `DATABASE_PATH`. Consulta únicamente los nombres, nunca los valores secretos.

**[Pendiente: captura `04-app-settings.png`; captura solo los nombres de los ajustes y oculta todos sus valores.]**

### 6.7 Actualización y comprobación

La Web App recibió el Compose al crearla. Se habilitó `Always On`, el almacenamiento persistente y la identidad administrada para ACR. Antes de configurar los secretos, el primer chequeo no pudo conectar con un contenedor:

```console
$ curl -sS -o /tmp/icspaas-home.txt -w 'HTTP %{http_code}\n' --max-time 20 \
    https://icspaas-chat.azurewebsites.net/
HTTP 503
```

Azure informó que el contenedor `chat` había fallado al iniciar tras tres intentos:

```console
$ az webapp troubleshoot status --resource-group rg-ics-appservice \
    --name icspaas-chat --output json
"action": "StartingSiteContainers"
"lastError": "ContainerFailedToStart"
"lastErrorDetails": "Multi-container unit with image acricspaas.azurecr.io/chat:v1 failed to start after 3 failures"
"state": "Starting"
```

La configuración confirmó que solo había ajustes no secretos para almacenamiento y logs; no había `FLASK_SECRET_KEY`. Se reprodujo localmente el arranque de la misma imagen sin esa variable:

```console
$ docker run --rm acricspaas.azurecr.io/chat:v1
RuntimeError: FLASK_SECRET_KEY must be configured
[ERROR] Reason: Worker failed to boot.
```

La causa del 503 fue que Flask exige la clave de firma antes de arrancar Gunicorn. Tras ejecutar 6.6, Azure inició la aplicación. Se verificaron la página, el health check y una conversación real con Gemini:

```console
$ curl -sS -o /tmp/icspaas-health.txt -w 'health HTTP %{http_code}\n' \
    https://icspaas-chat.azurewebsites.net/healthz
health HTTP 200
{"status":"ok"}

$ curl -sS -o /tmp/icspaas-home.txt -w 'home HTTP %{http_code}\n' \
    https://icspaas-chat.azurewebsites.net/
home HTTP 200
```

Se creó un chat de prueba, se envió un mensaje hasta Gemini y se borró el chat de prueba al terminar:

```console
create chat: HTTP 201
Gemini message: HTTP 201
reply: prueba correcta.
test chat cleanup: HTTP 204
```

La respuesta demuestra comunicación real entre `chat`, `ia` y Gemini. También se comprobó la persistencia creando un chat temporal, reiniciando App Service y verificando que seguía en la lista antes de eliminarlo:

```console
create persistence test chat: HTTP 201, id=2
App Service restart: completed
health after restart: HTTP 200
test chat survived restart: True
persistence test cleanup: HTTP 204
```

`az webapp log tail` había agotado el tiempo de espera durante el arranque inicial; los chequeos HTTP posteriores responden correctamente.

**URL pública:** `https://icspaas-chat.azurewebsites.net` (health check y página responden HTTP 200).

La IA no tiene URL pública; solo es accesible internamente como `ia:8000`.

**[Pendiente: capturas `09-logs-app-service.png` y `10-url-publica.png`; la aplicación ya está operativa y se pueden obtener.]**

### 6.8 Detención y eliminación de recursos

Por indicación del usuario, los recursos de este intento se mantienen activos tras comprobar Belgium Central. El plan B1 y el ACR Basic pueden generar cargos; consulta el consumo en Cost Management. **No se han ejecutado los siguientes comandos.** Si más adelante se decide detener el despliegue y eliminar todo:

```sh
az group delete --name rg-ics-appservice --yes --no-wait
az group delete --name rg-ics-chat-gemini --yes --no-wait
```

`--no-wait` devuelve el control antes de terminar. Comprueba después que ambos grupos ya no existan con `az group exists`.

## 7. URL pública y capturas

### URL pública

El caso 3 publica una sola URL, la de `chat`: **https://icspaas-chat.azurewebsites.net**. La página y `/healthz` responden HTTP 200. `ia` no tiene URL pública; solo es accesible desde la red de Compose como `http://ia:8000`.

### Capturas necesarias

Las capturas se insertan en los apartados donde se ejecutan y explican los pasos correspondientes. Esta lista sirve como índice para preparar el ZIP. No se deben usar capturas simuladas ni mostrar secretos:

1. `01-acr-imagenes.png` — imágenes `chat:v1` e `ia:v1` publicadas en ACR, en el apartado 6.2.
2. `02-recursos-azure.png` — plan B1 y Web App creados en Belgium Central, en el apartado 6.4.
3. `03-compose-app-service.png` — Compose multicontenedor activo, en el apartado 6.4.
4. `04-app-settings.png` — nombres de ajustes con valores secretos ocultos, en el apartado 6.6.
5. `05-compose-local.png` — `docker compose ps`, en el apartado 4.
6. `06-interfaz-chats.png` — interfaz con chats y títulos, en el apartado 4.
7. `07-chat-gemini.png` — conversación real, en el apartado 4.
8. `08-persistencia-reinicio.png` — mensajes conservados tras reiniciar, en el apartado 4.
9. `09-logs-app-service.png` — logs de App Service, en el apartado 6.7.
10. `10-url-publica.png` — aplicación abierta con su URL pública, en el apartado 6.7.

Los textos entre corchetes marcan el lugar previsto; reemplázalos por imágenes reales. No se guardaron capturas durante la ejecución. Los recursos Azure actuales no se han eliminado.

## 8. Errores encontrados y cómo resolverlos

### Bloqueos del despliegue

- **Proveedor `Microsoft.ContainerRegistry` no registrado:** la primera ejecución de `az acr create` falló hasta registrar el proveedor en la suscripción. Esta es la salida que se obtuvo:

  ```console
  $ az acr create --name regicspaas --resource-group icsPaaS --sku Basic
  ERROR
  (MissingSubscriptionRegistration) The subscription is not registered to use namespace 'Microsoft.ContainerRegistry'. See https://aka.ms/rps-not-found for how to register subscriptions.
  Code: MissingSubscriptionRegistration
  Message: The subscription is not registered to use namespace 'Microsoft.ContainerRegistry'. See https://aka.ms/rps-not-found for how to register subscriptions.
  Exception Details: (MissingSubscriptionRegistration) The subscription is not registered to use namespace 'Microsoft.ContainerRegistry'. See https://aka.ms/rps-not-found for how to register subscriptions.
      Code: MissingSubscriptionRegistration
      Message: The subscription is not registered to use namespace 'Microsoft.ContainerRegistry'. See https://aka.ms/rps-not-found for how to register subscriptions.
      Target: Microsoft.ContainerRegistry
  ```

  **Solución:** registrar el proveedor y consultar su estado hasta que sea `Registered`. Esta fue la respuesta del terminal:

  ```console
  $ az provider register --namespace Microsoft.ContainerRegistry
  Registering is still on-going. You can monitor using 'az provider show -n Microsoft.ContainerRegistry'

  $ az provider show --namespace Microsoft.ContainerRegistry --query registrationState -o tsv
  Registering

  $ az provider show --namespace Microsoft.ContainerRegistry --query registrationState -o tsv
  Registered
  ```

  Cuando el estado sea `Registered`, volver a ejecutar la creación del registro:

  ```console
  $ az acr create --name regicspaas --resource-group icsPaaS --sku Basic
  ```

  Si el estado no cambia a `Registered`, consultar de nuevo más tarde. Si Azure deniega el registro, la cuenta necesita permisos para registrar proveedores de recursos; debe hacerlo el administrador de la suscripción.
- **`TasksOperationsNotAllowed` al ejecutar `az acr build`:** la suscripción no permite ACR Tasks. No se soluciona repitiendo el mismo comando ni cambiando de región. La alternativa comprobada fue construir las imágenes en una máquina con Docker, iniciar sesión en el registro y subirlas con `docker push` (comandos del apartado 6.2). Si Docker no está disponible localmente, se puede usar un agente de CI autorizado que construya y publique en ACR. Tras eliminar el registro, hay que recrearlo, volver a iniciar sesión y repetir la construcción y publicación.
- **Sin capacidad/cuota B1 en Spain Central y France Central:** en Spain Central Azure no tenía capacidad para crear el plan; en France Central devolvió límite 0 y uso 0. No era un problema del comando. Se comprobó Belgium Central y el mismo plan se creó allí correctamente (resultado en 6.4). Si la región preferida no admite el SKU, comprobar las regiones con `az appservice list-locations --sku B1` y probar una región compatible; si la cuota de la suscripción sigue a 0, solicitar el aumento al proveedor **App Service** en el [portal de cuotas de Azure](https://aka.ms/azure-quota).
- **`az acr repository list` no conectaba con `acricspaas.azurecr.io` después de la primera limpieza:** era el resultado esperado mientras el ACR estaba eliminado. Se volvió a comprobar la disponibilidad del nombre, se recreó el registro y se publicaron de nuevo las imágenes en el despliegue actual.

  La comprobación posterior a la primera eliminación devolvió este resultado (se omiten detalles de la suscripción):

  ```console
  $ az acr repository list --name acricspaas --output tsv
  WARNING: The resource with name 'acricspaas' ... could not be found in subscription ...
  ERROR: Could not connect to the registry login server 'acricspaas.azurecr.io'.
  ```

- **El contenedor `chat` no inicia y la URL devuelve HTTP 503:** el plan y la Web App se crearon correctamente en Belgium Central, pero Azure informó que `chat` falló al iniciar después de tres intentos. El endpoint de salud no respondió durante el primer intento:

  ```console
  $ curl -sS -o /tmp/icspaas-health.txt -w 'HTTP %{http_code}\n' --max-time 20 \
      https://icspaas-chat.azurewebsites.net/healthz
  HTTP 000
  ```

  La página pública después devolvió:

  ```console
  $ curl -sS -o /tmp/icspaas-home.txt -w 'HTTP %{http_code}\n' --max-time 20 \
      https://icspaas-chat.azurewebsites.net/
  HTTP 503
  ```

  Se comprobó que la lista de App settings solo contenía nombres de ajustes no secretos; faltaba `FLASK_SECRET_KEY`. Al ejecutar la imagen sin esa variable, Gunicorn reprodujo el error:

  ```console
  $ docker run --rm acricspaas.azurecr.io/chat:v1
  RuntimeError: FLASK_SECRET_KEY must be configured
  [ERROR] Reason: Worker failed to boot.
  ```

  **Solución aplicada:** se configuraron `FLASK_SECRET_KEY` y `GEMINI_API_KEY` como App settings mediante el procedimiento de 6.6. Tras el reinicio, `/healthz` y la página devuelven HTTP 200 y una petición real obtuvo respuesta de Gemini (resultados en 6.7). No se deben poner secretos en Compose ni en la imagen.

### Correcciones y precauciones

- **Arquitectura descrita inicialmente como Azure Container Apps:** no correspondía al caso de la práctica, que pide Docker Compose en Azure App Service. Se corrigieron la arquitectura, los comandos y la configuración Compose para reflejar App Service.
- **Clave Gemini expuesta:** el usuario confirmó que revocó la clave que quedó visible y la sustituyó; la nueva clave está configurada como App setting `GEMINI_API_KEY` y una petición real a Gemini tuvo éxito. No se debe guardar la clave en el repositorio, Compose o imagen. En local se mantiene en `.env`, excluido de Git. Si vuelve a exponerse, revócala y sustitúyela; si una clave no tiene cuota o el modelo no está habilitado, revisa el estado del proveedor sin publicar el secreto en logs o capturas.
- **Compose multicontenedor de App Service:** la característica está en preview y Microsoft indica que se retirará el 31-03-2027; recomienda sidecars para despliegues nuevos. Para esta práctica se mantuvo Compose y se retiraron opciones que App Service puede ignorar (`depends_on`, `networks` y healthchecks). Docker Compose local puede mostrar una advertencia de que `version` está obsoleto; es una advertencia de Compose v2, no un fallo de validación. Se conserva `version: "3.8"` en la plantilla de Azure para identificar el formato utilizado. Si el requisito de la práctica cambia, la solución a largo plazo es migrar a sidecars y validar de nuevo la arquitectura.
- **Disponibilidad inicial de la IA y `depends_on`:** App Service puede iniciar los contenedores en distinto orden y no garantiza `depends_on`. Si `chat` intenta llamar a `ia` antes de que esté lista, hay que revisar los logs de ambos contenedores y reintentar la petición cuando `ia:8000` responda. El servicio de chat devuelve un error controlado en lugar de guardar una respuesta inventada.
- **Persistencia de SQLite:** se habilitó `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` y Compose monta `${WEBAPP_STORAGE_HOME}/chat:/data`. Se verificó que un chat temporal sobrevivió al reinicio de App Service y luego se eliminó.
- **Nombres ACR o Web App ocupados:** ambos nombres deben ser globalmente únicos. Ejecutar las comprobaciones de disponibilidad antes de crear recursos y, si un nombre ya está ocupado, elegir otro y actualizar las variables y las referencias de imagen en `compose.yaml`. Hay que comprobarlos de nuevo al reanudar: su disponibilidad anterior no reserva el nombre.

## 9. Componentes Azure, persistencia y estado final

| Componente | Estado / uso |
|---|---|
| `rg-ics-chat-gemini` (Belgium Central) | Activo |
| `rg-ics-appservice` (Belgium Central) | Activo |
| ACR Basic `acricspaas` | Activo; contiene `chat:v1` e `ia:v1` |
| Plan App Service Linux B1 `plan-ics` | Creado y Ready en Belgium Central |
| Web App `icspaas-chat` | Creada; hostname `icspaas-chat.azurewebsites.net`; health check y página HTTP 200 |
| Identidad administrada de la Web App | Activa; rol `AcrPull` asignado al ACR |
| App settings | Configurados: `WEBSITES_ENABLE_APP_SERVICE_STORAGE`, `WEBSITE_HTTPLOGGING_RETENTION_DAYS`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `FLASK_SECRET_KEY`, `AI_SERVICE_URL` y `DATABASE_PATH` |
| `${WEBAPP_STORAGE_HOME}/chat:/data` | Habilitado y configurado; persistencia confirmada tras reiniciar App Service |

La persistencia depende de dos configuraciones de App Service usadas conjuntamente: `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` habilita el almacenamiento persistente, y el volumen del servicio `chat` monta `${WEBAPP_STORAGE_HOME}/chat` en `/data`. La aplicación guarda SQLite en `/data/chats.db`; se verificó que un chat temporal seguía disponible tras reiniciar App Service. El servicio `ia` no necesita volumen: su estado se limita a atender las peticiones de Gemini.

La entrega final debe ser un único ZIP con PDF, Markdown, capturas, Dockerfiles y Compose. Los archivos generados están en el ZIP sin contener secretos reales. La clave Gemini expuesta anteriormente ya fue revocada y sustituida; completa las capturas antes de entregar.
