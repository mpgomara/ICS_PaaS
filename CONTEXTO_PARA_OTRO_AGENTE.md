# Contexto para continuar el proyecto

Este archivo resume el estado conocido del proyecto y las decisiones relevantes de la conversación para que otro agente pueda continuar el trabajo sin asumir que el historial de chat está disponible.

## Proyecto

`ICS_PaaS` es una práctica de despliegue PaaS con Docker Compose y una aplicación de chat con Gemini:

- `chat_service/` contiene la interfaz web Flask, la API del chat y persistencia SQLite.
- `ai_service/` contiene el servicio Flask que envía el historial de conversación a Gemini.
- `compose.local.yaml` es la configuración local y `compose.yaml` la configuración multicontenedor de Azure App Service.
- La documentación principal es `Memoria_PaaS.md`; `Memoria_PaaS.pdf` es el PDF generado desde esa memoria.

Lee los archivos actuales antes de editarlos. En particular, el usuario ha revertido anteriormente algunas ediciones propuestas a `Memoria_PaaS.md`; no vuelvas a aplicarlas automáticamente.

## Estado de Azure

El usuario pidió liberar todos los recursos de Azure después de corregir la práctica. El 17-12-2026 se inspeccionó la suscripción activa `Azure for Students` y se encontró un único grupo, `rg-ics-paas`, en Belgium Central. Contenía únicamente:

- ACR Basic `acricspaas`
- Plan Linux B1 `plan-ics`
- Web App `icspaas-chat`

Se eliminó `rg-ics-paas`, se esperó a que terminara la operación y se verificó:

- `az group exists --name rg-ics-paas` devolvió `false`.
- `az resource list` y `az group list` no devolvieron recursos ni grupos.

Por tanto, el estado conocido al terminar esa limpieza es que la suscripción no tiene grupos ni recursos. Antes de cualquier operación futura en Azure, vuelve a comprobar `az account show`, `az group list` y `az resource list`; no des por hecho que este estado sigue igual. No recrees recursos sin una petición expresa.

## Historial importante del despliegue

- La región final utilizada fue Belgium Central. Hubo intentos anteriores en Spain Central y France Central con problemas de capacidad/cuota B1.
- ACR Tasks falló con `TasksOperationsNotAllowed`; las imágenes se construyeron localmente y se subieron con Docker.
- La topología desplegada más recientemente usó un único grupo de recursos, `rg-ics-paas`.
- El usuario debe introducir personalmente `GEMINI_API_KEY` desde Azure Portal. Nunca pidas, leas, registres ni muestres el valor de esa clave.
- En la última ejecución de la aplicación, la página y `/healthz` respondieron HTTP 200, pero las peticiones de chat fallaron: la app devolvió HTTP 502 y los logs mostraron que Gemini devolvía HTTP 503. Esto no demuestra por sí solo si la clave es inválida o si Gemini estaba temporalmente indisponible.
- Los chats de prueba se eliminaron. Los logs temporales habilitados para diagnóstico se desactivaron antes de borrar Azure.
- El ACR Basic y el plan B1 podían generar costes; actualmente esos recursos fueron eliminados.

## Documentación y PDF

- El usuario autorizó actualizar la memoria y luego regenerar el PDF. El PDF se generó desde `Memoria_PaaS.md` con 15 páginas y se comprobó que podía leerse.
- La memoria actual del workspace puede haber cambiado desde esa generación. En la última inspección, el final de `Memoria_PaaS.md` aún describía `rg-ics-paas`, ACR, plan y Web App como activos, aunque Azure ya se había limpiado el 17-12-2026. Comprueba el contenido antes de afirmar que el PDF o la memoria reflejan el estado real.
- No regeneres el PDF si el usuario no lo solicita o si antes no se acuerda actualizar la memoria.

## Estado local observado

En la última inspección de `git status --short` había modificaciones locales sin confirmar en:

- `Memoria_PaaS.md`
- `Memoria_PaaS.pdf`
- `ai_service/Dockerfile`
- `chat_service/Dockerfile`

Preserva esas modificaciones. No restaures ni sobrescribas cambios ajenos al encargo. `compose.yaml` y `compose.local.yaml` no aparecían como modificados en esa última inspección. Comprueba `git status` de nuevo antes de editar.

## Reglas prácticas para el siguiente agente

1. Responde en español, salvo que el usuario pida otro idioma.
2. Usa enlaces Markdown con rutas absolutas del workspace al mencionar archivos existentes.
3. Haz cambios precisos y verifica los que realices.
4. No reveles secretos. El usuario gestiona personalmente la clave Gemini.
5. Antes de cambios destructivos en Azure, inspecciona el inventario actual y limita la acción al alcance pedido.
6. La ubicación de la práctica es `/workspaces/ICS_PaaS`.
