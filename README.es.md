# VoiceRAG: Un Patrón de Aplicación para RAG + Voz Usando Azure AI Search y la API en Tiempo Real GPT-4o para Audio

[![Abrir en GitHub Codespaces](https://img.shields.io/static/v1?style=for-the-badge&label=GitHub+Codespaces&message=Open&color=brightgreen&logo=github)](https://github.com/codespaces/new?hide_repo_select=true&ref=main&skip_quickstart=true&machine=basicLinux32gb&repo=860141324&devcontainer_path=.devcontainer%2Fdevcontainer.json&geo=WestUs2)
[![Abrir en Dev Containers](https://img.shields.io/static/v1?style=for-the-badge&label=Dev%20Containers&message=Open&color=blue&logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/Azure-Samples/aisearch-openai-rag-audio)

Este repositorio contiene un ejemplo de cómo implementar soporte RAG en aplicaciones que usan voz como interfaz de usuario, impulsado por la API en tiempo real GPT-4o para audio. Describimos el patrón con más detalle en [esta publicación de blog](https://aka.ms/voicerag), y puedes ver esta aplicación de ejemplo en acción en [este video corto](https://youtu.be/vXJka8xZ9Ko).

* [Características](#características)
* [Diagrama de Arquitectura](#diagrama-de-arquitectura)
* [Primeros Pasos](#primeros-pasos)
  * [GitHub Codespaces](#github-codespaces)
  * [VS Code Dev Containers](#vs-code-dev-containers)
  * [Entorno Local](#entorno-local)
* [Implementando la Aplicación](#implementando-la-aplicación)
* [Servidor de Desarrollo](#servidor-de-desarrollo)
* [Orientación](#orientación)
* [Recursos](#recursos)
* [Obtener Ayuda](#obtener-ayuda)

## Características

* **Interfaz de voz**: La aplicación usa el micrófono del navegador para capturar entrada de voz, y la envía al backend donde es procesada por la API en Tiempo Real GPT-4o de Azure OpenAI.
* **RAG (Generación Aumentada por Recuperación)**: La aplicación usa el servicio Azure AI Search para responder preguntas sobre una base de conocimientos, y envía los documentos recuperados a la API en Tiempo Real GPT-4o para generar una respuesta.
* **Salida de audio**: La aplicación reproduce la respuesta de la API en Tiempo Real GPT-4o como audio, usando las capacidades de audio del navegador.
* **Citas**: La aplicación muestra los resultados de búsqueda que se utilizaron para generar la respuesta.

### Diagrama de Arquitectura

El `RTClient` en el frontend recibe la entrada de audio, la envía al backend Python que usa un objeto `RTMiddleTier` para interactuar con la API en tiempo real de Azure OpenAI, e incluye una herramienta para buscar en Azure AI Search.

![Diagrama del patrón RAG en tiempo real](docs/RTMTPattern.png)

Este repositorio incluye infraestructura como código y un `Dockerfile` para implementar la aplicación en Azure Container Apps, pero también se puede ejecutar localmente siempre que los servicios de Azure AI Search y Azure OpenAI estén configurados.

## Primeros Pasos

Tienes varias opciones para comenzar con esta plantilla. La forma más rápida de comenzar es con [GitHub Codespaces](#github-codespaces), ya que configurará todas las herramientas por ti, pero también puedes [configurarlo localmente](#entorno-local). También puedes usar un [contenedor de desarrollo de VS Code](#vs-code-dev-containers)

### GitHub Codespaces

Puedes ejecutar este repositorio virtualmente usando GitHub Codespaces, que abrirá un VS Code basado en web en tu navegador:

[![Abrir en GitHub Codespaces](https://img.shields.io/static/v1?style=for-the-badge&label=GitHub+Codespaces&message=Open&color=brightgreen&logo=github)](https://github.com/codespaces/new?hide_repo_select=true&ref=main&skip_quickstart=true&machine=basicLinux32gb&repo=860141324&devcontainer_path=.devcontainer%2Fdevcontainer.json&geo=WestUs2)

Una vez que el codespace se abra (esto puede tardar varios minutos), abre una nueva terminal y procede a [implementar la aplicación](#implementando-la-aplicación).

### VS Code Dev Containers

Puedes ejecutar el proyecto en tu Contenedor de Desarrollo local de VS Code usando la [extensión Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers):

1. Inicia Docker Desktop (instálalo si aún no está instalado)
2. Abre el proyecto:

    [![Abrir en Dev Containers](https://img.shields.io/static/v1?style=for-the-badge&label=Dev%20Containers&message=Open&color=blue&logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/azure-samples/aisearch-openai-rag-audio)
3. En la ventana de VS Code que se abre, una vez que aparezcan los archivos del proyecto (esto puede tardar varios minutos), abre una nueva terminal, y procede a [implementar la aplicación](#implementando-la-aplicación).

### Entorno Local

1. Instala las herramientas necesarias:
   * [Azure Developer CLI](https://aka.ms/azure-dev/install)
   * [Node.js](https://nodejs.org/)
   * [Python >=3.11](https://www.python.org/downloads/)
      * **Importante**: Python y el gestor de paquetes pip deben estar en el path en Windows para que funcionen los scripts de configuración.
      * **Importante**: Asegúrate de poder ejecutar `python --version` desde la consola. En Ubuntu, es posible que necesites ejecutar `sudo apt install python-is-python3` para vincular `python` con `python3`.
   * [Git](https://git-scm.com/downloads)
   * [Powershell](https://learn.microsoft.com/powershell/scripting/install/installing-powershell) - Solo para usuarios de Windows.

2. Clona el repositorio (`git clone https://github.com/Azure-Samples/aisearch-openai-rag-audio`)
3. Procede a la siguiente sección para [implementar la aplicación](#implementando-la-aplicación).

## Implementando la Aplicación

Los siguientes pasos aprovisionarán recursos de Azure e implementarán el código de la aplicación en Azure Container Apps.

1. Inicia sesión en tu cuenta de Azure:

    ```shell
    azd auth login
    ```

    Para usuarios de GitHub Codespaces, si el comando anterior falla, intenta:

   ```shell
    azd auth login --use-device-code
    ```

1. Crea un nuevo entorno azd:

    ```shell
    azd env new
    ```

    Ingresa un nombre que se usará para el grupo de recursos.
    Esto creará una nueva carpeta en la carpeta `.azure`, y la establecerá como el entorno activo para cualquier llamada a `azd` en adelante.

1. (Opcional) Este es el punto donde puedes personalizar la implementación configurando variables de entorno azd, para [usar servicios existentes](docs/existing_services.md) o [personalizar la elección de voz](docs/customizing_deploy.md).

1. Ejecuta este único comando para aprovisionar los recursos, implementar el código y configurar la vectorización integrada para los datos de ejemplo:

   ```shell
   azd up
   ````

   * **Importante**: Ten en cuenta que los recursos creados por este comando incurrirán en costos inmediatos, principalmente del recurso AI Search. Estos recursos pueden acumular costos incluso si interrumpes el comando antes de que se ejecute por completo. Puedes ejecutar `azd down` o eliminar los recursos manualmente para evitar gastos innecesarios.
   * Se te pedirá que selecciones dos ubicaciones, una para la mayoría de los recursos y otra para el recurso OpenAI, que actualmente es una lista corta. Esa lista de ubicaciones se basa en la [tabla de disponibilidad de modelos OpenAI](https://learn.microsoft.com/azure/ai-services/openai/concepts/models#global-standard-model-availability) y puede quedar desactualizada a medida que cambie la disponibilidad.

1. Después de que la aplicación se haya implementado exitosamente, verás una URL impresa en la consola. Navega a esa URL para interactuar con la aplicación en tu navegador. Para probar la aplicación, haz clic en el botón "Start conversation", di "Hola", y luego haz una pregunta sobre tus datos como "¿Cuál es la política de denunciantes para Contoso electronics?" Ahora también puedes ejecutar la aplicación localmente siguiendo las instrucciones en [la siguiente sección](#servidor-de-desarrollo).

## Servidor de Desarrollo

Puedes ejecutar esta aplicación localmente usando ya sea los servicios de Azure que aprovisionaste siguiendo las [instrucciones de implementación](#implementando-la-aplicación), o apuntando la aplicación local a [servicios existentes](docs/existing_services.md).

1. Si implementaste con `azd up`, deberías ver un archivo `app/backend/.env` con las variables de entorno necesarias.

2. Si *no* usaste `azd up`, necesitarás crear un archivo `app/backend/.env` con las siguientes variables de entorno:

   ```shell
   AZURE_OPENAI_ENDPOINT=wss://<tu nombre de instancia>.openai.azure.com
   AZURE_OPENAI_REALTIME_DEPLOYMENT=gpt-4o-realtime-preview
   AZURE_OPENAI_REALTIME_VOICE_CHOICE=<elige uno: echo, alloy, shimmer>
   AZURE_OPENAI_API_KEY=<tu clave api>
   AZURE_SEARCH_ENDPOINT=https://<tu nombre de servicio>.search.windows.net
   AZURE_SEARCH_INDEX=<tu nombre de índice>
   AZURE_SEARCH_API_KEY=<tu clave api>
   ```

   Para usar Entra ID (tu usuario cuando se ejecuta localmente, identidad administrada cuando se implementa) simplemente no establezcas las claves.

3. Ejecuta este comando para iniciar la aplicación:

   Windows:

   ```pwsh
   pwsh .\scripts\start.ps1
   ```

   Linux/Mac:

   ```bash
   ./scripts/start.sh
   ```

4. La aplicación está disponible en [http://localhost:8765](http://localhost:8765).

   Una vez que la aplicación esté en ejecución, cuando navegues a la URL anterior deberías ver la pantalla de inicio de la aplicación:
   ![captura de pantalla de la aplicación](docs/talktoyourdataapp.png)

   Para probar la aplicación, haz clic en el botón "Start conversation", di "Hola", y luego haz una pregunta sobre tus datos como "¿Cuál es la política de denunciantes para Contoso electronics?"

## Orientación

### Costos

Los precios varían por región y uso, por lo que no es posible predecir los costos exactos para tu uso.
Sin embargo, puedes probar la [calculadora de precios de Azure](https://azure.com/e/a87a169b256e43c089015fda8182ca87) para los recursos siguientes.

* Azure Container Apps: Plan de consumo con 1 núcleo de CPU, 2.0 GB RAM. Precios con Pago por Uso. [Precios](https://azure.microsoft.com/pricing/details/container-apps/)
* Azure OpenAI: Nivel estándar, modelos gpt-4o-realtime y text-embedding-3-large. Precio por 1K tokens usados. [Precios](https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/)
* Azure AI Search: Nivel estándar, 1 réplica, nivel gratuito de búsqueda semántica. Precio por hora. [Precios](https://azure.microsoft.com/pricing/details/search/)
* Azure Blob Storage: Nivel estándar con ZRS (almacenamiento redundante de zona). Precio por almacenamiento y operaciones de lectura. [Precios](https://azure.microsoft.com/pricing/details/storage/blobs/)
* Azure Monitor: Nivel de pago por uso. Costos basados en datos ingeridos. [Precios](https://azure.microsoft.com/pricing/details/monitor/)

Para reducir costos, puedes cambiar a SKUs gratuitos para varios servicios, pero esos SKUs tienen limitaciones.

⚠️ Para evitar costos innecesarios, recuerda eliminar tu aplicación si ya no está en uso,
ya sea eliminando el grupo de recursos en el Portal o ejecutando `azd down`.

### Seguridad

Esta plantilla usa [Identidad Administrada](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview) para eliminar la necesidad de que los desarrolladores administren estas credenciales. Las aplicaciones pueden usar identidades administradas para obtener tokens de Microsoft Entra sin tener que administrar credenciales. Para garantizar las mejores prácticas en tu repositorio, recomendamos que cualquiera que cree soluciones basadas en nuestras plantillas se asegure de que la configuración de [escaneo de secretos de GitHub](https://docs.github.com/code-security/secret-scanning/about-secret-scanning) esté habilitada en sus repositorios.

### Notas

>Datos de ejemplo: Los documentos PDF utilizados en esta demostración contienen información generada usando un modelo de lenguaje (Azure OpenAI Service). La información contenida en estos documentos es solo para fines de demostración y no refleja las opiniones o creencias de Microsoft. Microsoft no hace representaciones ni garantías de ningún tipo, expresas o implícitas, sobre la integridad, exactitud, confiabilidad, idoneidad o disponibilidad con respecto a la información contenida en este documento. Todos los derechos reservados a Microsoft.

## Recursos

* [Publicación de blog: VoiceRAG](https://aka.ms/voicerag)
* [Video de demostración: VoiceRAG](https://youtu.be/vXJka8xZ9Ko)
* [Documentación de Azure OpenAI en Tiempo Real](https://github.com/Azure-Samples/aoai-realtime-audio-sdk/)

### Obtener Ayuda

Esta es una muestra creada para demostrar las capacidades de las aplicaciones modernas de IA Generativa y cómo se pueden construir en Azure. Para obtener ayuda con la implementación de esta muestra, por favor publica en [GitHub Issues](/issues). Si eres empleado de Microsoft, también puedes publicar en [nuestro canal de Teams](https://aka.ms/azai-python-help).

Este repositorio está respaldado por los mantenedores, _no_ por el Soporte de Microsoft,
así que por favor usa los mecanismos de soporte descritos anteriormente, y haremos nuestro mejor esfuerzo para ayudarte.

Para preguntas generales sobre el desarrollo de soluciones de IA en Azure,
únete a la Comunidad de Desarrolladores de Azure AI Foundry:

[![Discord de Azure AI Foundry](https://img.shields.io/badge/Discord-Azure_AI_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)
[![Foro de Desarrolladores de Azure AI Foundry](https://img.shields.io/badge/GitHub-Azure_AI_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)
