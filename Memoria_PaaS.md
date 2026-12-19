# Memoria_PaaS — Caso 3: Docker Compose con IA en Azure App Service

URL prevista de Azure App Service: `https://icspaas-chat.azurewebsites.net`.

## 1. Descripción del despliegue elegido

La arquitectura elegida para el caso 3 de la práctica es una aplicación Docker Compose multicontenedor en Azure App Service para Linux. El contenedor `chat` proporciona una interfaz web Flask, identifica chats por la cookie firmada del navegador, permite editar títulos y persiste conversaciones y mensajes en SQLite. Al enviar un mensaje, `chat` reenvía el historial al contenedor `ia`. Este segundo contenedor valida la petición, consulta Gemini y devuelve el texto generado. La infraestructura se encuentra operativa en Belgium Central.

Durante el despliegue, Azure App Service expuso `chat` en `https://icspaas-chat.azurewebsites.net`; `ia` no publicó puertos al exterior y fue accesible desde `chat` mediante el nombre interno `ia:8000`. Las imágenes se almacenaron en el ACR `acricspaas` y App Service usó una identidad administrada con el rol `AcrPull`. `FLASK_SECRET_KEY` y `GEMINI_API_KEY` se configuraron como App settings; no se incluyen en Compose ni en las imágenes para evitar que se filtren.

![Texto alternativo](capturas/Variables_entorno.png)

Durante ese despliegue, el almacenamiento de App Service estuvo habilitado y Compose montó `${WEBAPP_STORAGE_HOME}/chat` en `/data` para guardar `chats.db`.

El despliegue inicial se bloqueó porque no había capacidad B1 en Spain Central y la cuota B1 era 0 en France Central. En un nuevo intento se eligió Belgium Central y allí se crearon el plan Linux B1, la Web App, el ACR Basic y las dos imágenes.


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

1. Crea un fichero de entorno sin subirlo al repositorio para evitar el filtrado de las claves. Ejemplo:

   ```sh
    GEMINI_API_KEY=CAMBIAR_POR_UNA_CLAVE_NUEVA

    GEMINI_MODEL=gemini-3.1-flash-lite
    FLASK_SECRET_KEY=CAMBIAR_POR_UNA_CLAVE_ALEATORIA
   ```

2. Construye las imágenes y arranca:

    ```sh
    docker compose -f compose.local.yaml up --build -d
    docker compose -f compose.local.yaml ps
    ```
   Resultado:

   ![Texto alternativo](capturas/Contenedores_local.png)

   Esto crea las imágenes añadiendoles el tag por defecto `:latest` como se puede comprobar con el comando `docker images`:

      ![Texto alternativo](capturas/tags.png)

4. La aplicación queda disponible en local `http://localhost:8080`.

5. Se pueden crear chats, renombrarlos con doble clic en la lista y desde el título de la conversación, y probar el envío.

![Texto alternativo](capturas/Interfaz_web.png)

6. Comprueba salud y persistencia:

   ```sh
   curl -fsS http://localhost:8080/healthz
   docker compose -f compose.local.yaml restart chat
   docker compose -f compose.local.yaml logs --tail=100 chat ia
   ```

7. Conserva datos al detener:

   ```sh
   docker compose -f compose.local.yaml down
   ```

   Para borrarlos:

   ```sh
   docker compose -f compose.local.yaml down -v
   ```

El Compose local contiene `build` y un volumen nombrado. Es distinto del [compose.yaml](compose.yaml) enviado a App Service: este último solo tiene imágenes de ACR y volumen bajo `${WEBAPP_STORAGE_HOME}`.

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
Las claves secretas no se incluyen en Compose, sino que se configuran como App settings desde el panel de control web de Azure. App Service -> icspaas-chat. Settings -> Environment variables creas GEMINI_API_KEY con su valor extraido de la página de google.

![Texto alternativo](capturas/Variables_entorno.png)

## 6. Guía paso a paso: despliegue en Azure por consola

### 6.1 Variables y acceso

 Para desplegar, hacen falta permisos para crear ACR y App Service, Azure CLI y Docker Compose disponibles, Python 3 para generar la clave Flask, una clave Gemini válida y cuota en la región elegida.

Es importante ejecurar los comandos en una misma terminal Bash, ya que se usan variables exportadas que se reutilizan en los pasos posteriores.Se asume que la CLI tiene la suscripción activa:

```sh
az login
```

El primer comando de log devolverá una url y un código que se debe pegar en la página del enlace para hacer lo efectivo.

![Texto alternativo](capturas/Log_Azure.png)
![Texto alternativo](capturas/Log_Azure_ok.png)

Definimos las variables anteriormente mencionadas:

```sh
export RG="rg-ics-paas"
export ACR="acricspaas"
export LOCATION="belgiumcentral"
export PLAN="plan-ics"
export APP="icspaas-chat"
export SKU="B1"
```

Se puede comprobar la disponibilidad de los nombres ACR y Web App antes intentar crearlos de crearlos.
```sh
az acr check-name --name "$ACR" \
  --query "{available:nameAvailable,reason:reason}" --output json

SUB=$(az account show --query id --output tsv)
az rest --method post \
  --url "https://management.azure.com/subscriptions/$SUB/providers/Microsoft.Web/checknameavailability?api-version=2025-03-01" \
  --body "{\"name\":\"$APP\",\"type\":\"Microsoft.Web/sites\"}" \
  --query "{available:nameAvailable,reason:reason,message:message}" \
  --output json
```

Si un nombre no estuviese disponible, habría que eligir otro y actualizar las variables y las referencias de imagen correspondientes antes de continuar. `APP` determina el hostname público `https://icspaas-chat.azurewebsites.net`.

### 6.2 Recursos e imágenes

Todos los recursos se crean en un único grupo, en Belgium Central:

```sh
az group create --name "$RG" --location "$LOCATION"
```

Registra el proveedor si aún no está registrado y espera a que el estado sea `Registered`:

```sh
az provider register --namespace Microsoft.ContainerRegistry
az provider show --namespace Microsoft.ContainerRegistry \
  --query registrationState --output tsv
```

Comprueba de nuevo que el nombre del ACR está disponible y crea el registro Basic:

```sh
az acr check-name --name "$ACR" --query nameAvailable --output tsv
az acr create --resource-group "$RG" --name "$ACR" \
  --location "$LOCATION" --sku Basic
```

Se construyen las imágenes localmente y se publican con Docker (la opción -t añade el tag):

```sh
az acr login --name "$ACR"
docker build -t "${ACR}.azurecr.io/chat:v1" ./chat_service
docker build -t "${ACR}.azurecr.io/ia:v1" ./ai_service
docker push "${ACR}.azurecr.io/chat:v1"
docker push "${ACR}.azurecr.io/ia:v1"
```

Para verifica que los dos repositorios y etiquetas están publicados:

```sh
az acr repository list --name "$ACR" --output table
az acr repository show-tags --name "$ACR" --repository chat --output table
az acr repository show-tags --name "$ACR" --repository ia --output table
```

### 6.3 Compose definitivo

El archivo [compose.yaml](compose.yaml) referencia las imágenes publicadas:

```yaml
image: acricspaas.azurecr.io/chat:v1
image: acricspaas.azurecr.io/ia:v1
```

No se incluyen secretos en Compose. La clave Gemini se añadirá desde Azure Portal y `FLASK_SECRET_KEY` se generará y guardará como App setting en el paso 6.6. 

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

### 6.4 Plan y aplicación multicontenedor

El plan Linux B1 se crea en el mismo grupo que el ACR:

```sh
az appservice plan create \
  --name "$PLAN" --resource-group "$RG" \
  --location "$LOCATION" --is-linux --sku "$SKU"
```

Despliega la Web App con el Compose del apartado 6.3 y una identidad administrada del sistema:

```sh
az webapp create --resource-group "$RG" --plan "$PLAN" \
  --name "$APP" --multicontainer-config-type COMPOSE \
  --multicontainer-config-file compose.yaml \
  --assign-identity '[system]' --acr-use-identity --acr-identity '[system]'
```

### 6.5 Registro privado

Concede a la identidad de la Web App el rol mínimo `AcrPull` sobre el registro y habilita el uso de la identidad administrada para descargar las imágenes:

```sh
APP_PRINCIPAL=$(az webapp identity show --resource-group "$RG" \
  --name "$APP" --query principalId --output tsv)
ACR_ID=$(az acr show --resource-group "$RG" \
  --name "$ACR" --query id --output tsv)
az role assignment create --assignee-object-id "$APP_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"
az webapp config set --resource-group "$RG" --name "$APP" \
  --always-on true \
  --generic-configurations '{"acrUseManagedIdentityCreds":true}'
```

### 6.6 Secretos y persistencia

Genera una clave Flask y configura los ajustes de la aplicación **sin** incluir `GEMINI_API_KEY`:

```sh
FLASK_SECRET=$(python3 -c 'import secrets; print(secrets.token_urlsafe(48))')

az webapp config appsettings set \
  --resource-group "$RG" \
  --name "$APP" \
  --settings \
    WEBSITES_ENABLE_APP_SERVICE_STORAGE=true \
    GEMINI_MODEL="gemini-3.1-flash-lite" \
    FLASK_SECRET_KEY="$FLASK_SECRET" \
    AI_SERVICE_URL="http://ia:8000" \
    DATABASE_PATH="/data/chats.db" \
  --output none

unset FLASK_SECRET
```

**Pausa para introducir la clave:** se abre la Web App `icspaas-chat` en el Portal de Azure, dentro del grupo `rg-ics-paas`. En **Settings → Environment variables**, se crea `GEMINI_API_KEY`, para pegar allí el valor obtenido de Google y guarda/aplica los cambios; esto hará que la aplicación se reinicie.

![Texto alternativo](capturas/Variables_entorno.png)

`WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` habilita el almacenamiento persistente de App Service. El montaje `${WEBAPP_STORAGE_HOME}/chat:/data` guarda `/data/chats.db` fuera del sistema de archivos efímero del contenedor.

Se pueden comprobar los nombres de los ajustes:

```sh
az webapp config appsettings list \
  --resource-group "$RG" --name "$APP" \
  --query "[].name" --output tsv
```
Mismas variables de entorno que en la captura.

### 6.7 Actualización y comprobación

Se puede comprobar que la Web App está iniciada, que la página carga y que el health check responde:

```sh
az webapp show --resource-group "$RG" --name "$APP" \
  --query '{state:state,host:defaultHostName}' --output json
curl -sS -o /dev/null -w 'health HTTP %{http_code}\n' \
  "https://${APP}.azurewebsites.net/healthz"
curl -sS -o /dev/null -w 'home HTTP %{http_code}\n' \
  "https://${APP}.azurewebsites.net/"
```

**URL pública:** `https://icspaas-chat.azurewebsites.net`.

La IA no tiene URL pública; solo es accesible internamente como `ia:8000`.

### 6.8 Detención y eliminación de recursos

Para eliminar el despliegue completo, se borra el único grupo de recursos:

```sh
az group delete --name "$RG" --yes --no-wait
```

Se puede comprobar que el grupo ya no existe con:

```sh
az group exists --name "$RG"
```

## 7. URL pública

 **https://icspaas-chat.azurewebsites.net**.


## 8. Errores encontrados y cómo resolverlos

### Bloqueos del despliegue

- **Proveedor `Microsoft.ContainerRegistry` no registrado:** en la primera ejecución de `az acr create`, haciendo el tutorial, devolvió el siguiente error:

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

  **Solución:**  registrar el proveedo y consultar su estado hasta que sea `Registered` para poder continuar.

  ```console
  $ az provider register --namespace Microsoft.ContainerRegistry
  Registering is still on-going. You can monitor using 'az provider show -n Microsoft.ContainerRegistry'

  $ az provider show --namespace Microsoft.ContainerRegistry --query registrationState -o tsv
  Registering

  $ az provider show --namespace Microsoft.ContainerRegistry --query registrationState -o tsv
  Registered
  ```

  Una vez el estado pasó a `Registered` se pudo continuar con el tutorial. Solo es necesario registratse una única vez.

- **Creación plan:** se intento la creación del plan en la región spaincentral con el siguiente resultado
  ```console
  $ az appservice plan create --name plan-ics \
      --resource-group rg-ics-chat-gemini \
      --location spaincentral --is-linux --sku B1
  WARNING: Creating App Service Plan 'plan-ics' (Linux, SKU: B1).
  ERROR: No available instances to satisfy this request. App Service is attempting to increase capacity. Please retry your request later or consider enabling Async Scaling on your app service plan: aka.ms/async-scaling. If urgent, this can be mitigated by deploying this to a new resource group.
  ```
  Posteriormente en francecentral con resultado similar, hasta probar en belgiumcentral.
  ```console
  $ az appservice plan create --name plan-ics \
      --resource-group rg-ics-appservice \
      --location belgiumcentral --is-linux --sku B1
  WARNING: Creating App Service Plan 'plan-ics' (Linux, SKU: B1).
  "geoRegion": "Belgium Central"
  "provisioningState": "Succeeded"
  "sku": {"name": "B1", "tier": "Basic"}
  "status": "Ready"
  ```

- **API:** durante las pruebas se produgeron errores a la hora de alcanzar la API de Gemini comprobadas con los logs:
  ```console
  az webapp log tail --resource-group rg-ics-paas --name icspaas-chat

  [...]
  2026-12-03T19:59:18.937587717Z [2026-12-03 19:59:18,936] WARNING in app: AI service request failed: 502 Server Error: BAD GATEWAY for url: http://ia:8000/v1/chat
  2026-12-03T19:59:18.882862057Z [2026-12-03 19:59:18,882] WARNING in app: Gemini request failed with HTTP 503
  ```
Comprobado también en las métricas aportadas por el proveedor de la clave (Google). A la izquierda datos de una primera prueba con respuestas de la API; derecha respuestas con 503:

![Pruebas previas](capturas/Grafica_API_1.png)
![Texto alternativo](capturas/Grafica_API_2.png)

Aquí una captura de una de las pruebas:

![Pruebas previas](capturas/Interfaz_web.png)


### Correcciones y precauciones

- **Disponibilidad inicial de la IA y `depends_on`:** App Service puede iniciar los contenedores en distinto orden y no garantiza `depends_on`. Si `chat` intenta llamar a `ia` antes de que esté lista, hay que revisar los logs de ambos contenedores y reintentar la petición cuando `ia:8000` responda. El servicio de chat devuelve un error controlado en lugar de guardar una respuesta inventada.
- **Persistencia de SQLite:** se habilite `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` y Compose monta `${WEBAPP_STORAGE_HOME}/chat:/data`. Se verificó que un chat temporal sobrevivió al reinicio de App Service y luego se eliminó.

## 9. Componentes Azure, persistencia y estado final

| Componente | Estado / uso |
|---|---|
| `rg-ics-paas` (Belgium Central) | Activo; contiene todos los recursos del despliegue |
| ACR Basic `acricspaas` | Activo; contiene `chat:v1` e `ia:v1` |
| Plan App Service Linux B1 `plan-ics` | Creado y Ready en Belgium Central |
| Web App `icspaas-chat` | Creada; hostname `icspaas-chat.azurewebsites.net` |
| Identidad administrada de la Web App | Activa; rol `AcrPull` asignado al ACR |
| App settings | Configurados: `WEBSITES_ENABLE_APP_SERVICE_STORAGE`, `WEBSITE_HTTPLOGGING_RETENTION_DAYS`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `FLASK_SECRET_KEY`, `AI_SERVICE_URL` y `DATABASE_PATH` |
| `${WEBAPP_STORAGE_HOME}/chat:/data` | Habilitado y configurado; confirmada persistencia tras reiniciar App Service |

La persistencia depende de dos configuraciones de App Service usadas conjuntamente: `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` habilita el almacenamiento persistente, y el volumen del servicio `chat` monta `${WEBAPP_STORAGE_HOME}/chat` en `/data`. La aplicación guarda SQLite en `/data/chats.db`. El servicio `ia` no necesita volumen ya que se limita a atender las peticiones de Gemini.
