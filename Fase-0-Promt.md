
# Guía de Análisis del Ecosistema NeoPlus – Fase 0

**Objetivo:** Antes de implementar `logistics-service`, necesitamos entender exactamente qué existe en el proyecto actual (frontend Blazor, microservicio de referencia y librería de componentes) para determinar qué se puede reutilizar, qué patrones seguir y qué nuevas piezas deberían crearse.

**Instrucciones para el agente/desarrollador:**  
Recorre cada sección, examina los archivos y carpetas indicados, y responde a las preguntas. Al final, genera un informe claro y estructurado (puede ser en formato Markdown o JSON) que servirán de entrada para la siguiente fase de diseño e implementación.

---

## 1. Análisis del Frontend – `Client.Web.Blazor`

**Ruta:** `~/projects/neoplus-business-suite/src/clients/Client.Web.Blazor`
**NOTA IMPORTANTE** : Fiajte siempre primero en el ribon enn lso quickaccess ahi estan cotixzaciones, requerimeintos , alamacen y otros fullpage verdaderos, los verdaderos full page no en los tabs, en los tabs solo hay evaluar cotizacion y otros aparte
### 1.1 Estructura general

- Listar todas las carpetas de primer nivel, especialmente `Features`, `Pages`, `Shared`, `Layout`.
- ¿Existe alguna carpeta dedicada a Logística? (ej. `Features/Logistics/`, `Pages/Logistics/`). Si existe, describir qué archivos contiene.
- ¿Hay alguna página o funcionalidad de ejemplo que pueda servir de plantilla para un flujo de logística (maestro-detalle, tabla con acciones, subida de archivos, etc.)? Nombrar archivos concretos.

### 1.2 Componentes reutilizables existentes

Revisar `Shared/` y `Layout/` (y cualquier carpeta de componentes compartidos internos del cliente). Enumerar los componentes Razor (`.razor`) que puedan ser relevantes para logística:

- Tablas con selección, paginación, ordenación.
- Formularios con validación integrada.
- Componentes de carga de archivos (upload).
- Diálogos modales.
- Secciones colapsables o acordeones.
- Vistas de maestro-detalle.
- Visualizador previo de archivos (PDF, XML).
- Indicadores de estado (badges, chips).

Para cada componente, si es posible, anotar algunos parámetros clave (ej. `Items`, `Columns`, `OnEdit`, `OnDelete`, etc.) o simplemente indicar el nombre del fichero y cualquier documentación interna.

### 1.3 Estilo y librerías utilizadas

- ¿Se usa una librería de UI de terceros (MudBlazor, Radzen, Telerik, etc.) o son componentes 100% propios?
- ¿Qué framework CSS se utiliza? (Bootstrap, Tailwind, etc.)
- ¿Hay un estilo visual consistente para las páginas de gestión (encabezados, botoneras, tablas, mensajes de error)?

### 1.4 Navegación y ruteo

- ¿Cómo se definen las rutas? (Atributos `@page`, archivo `Router`, etc.)
- ¿Existe un menú lateral o barra de navegación donde deberían añadirse las nuevas páginas de logística?
- ¿Usan `NavigationManager` o algún servicio personalizado para la navegación?

### 1.5 Comunicación con backend

- Buscar el archivo donde se configura el `HttpClient` (por ejemplo, en `Program.cs` o una extensión de servicio).
- ¿Se inyecta un `HttpClient` con nombre (typed client) o se usa `IHttpClientFactory`?
- ¿Cómo se agregan los headers de autenticación (`Authorization: Bearer...`) y tenencia (`X-Tenant-Token`)? Buscar delegados o middlewares HTTP.
- ¿Hay algún servicio genérico (`ApiClient`, `BaseService`) que encapsula las peticiones HTTP? Nombrarlo.

### 1.6 Organización del código

- ¿El cliente sigue algún patrón? (MVVM con `ViewModels`, `Services`, etc.)
- ¿Dónde se definen los DTOs que mapean las respuestas del servidor? (Carpeta `Models`, `Dtos`, etc.)
- ¿Hay validación de formularios del lado del cliente? (DataAnnotations, FluentValidation, etc.)

**Resultado esperado de la sección 1:**  
Un informe que describa qué componentes/páginas de logística ya existen o podrían reutilizarse, y qué elementos faltarían para implementar los formularios y flujos requeridos (Requerimiento, Cotización, OC, NEA, PECOSA, Guía).

---

## 2. Análisis del microservicio de referencia – `humanresources-service`

**Ruta:** `\\wsl.localhost\Ubuntu-24.04\home\neoplus\projects\neoplus-business-suite\src\services\humanresources-service`

### 2.1 Estructura de capas

- Dentro de cada proyecto (`HumanResourcesService.API`, `Core`, `Infrastructure`, `Tests`), listar todos los archivos `.cs` (al menos los directorios principales).
- Verificar que se sigue la arquitectura hexagonal: en `Core` hay `Models`, `Services` (interfaces), `Interfaces`, `Exceptions`, `Events`. En `Infrastructure` hay `Repositories`, `Data`, `ExternalServices`, etc. En `API` hay `Controllers`, `Middleware`, `Program.cs`.

### 2.2 Ejemplo concreto de un controlador

Seleccionar un controlador representativo (por ejemplo, `WorkerController.cs`) y copiar/pegar la estructura general:
- ¿Qué atributos tiene la clase? (`[ApiController]`, `[Route]`, `[Authorize]`)
- ¿Cómo se reciben los parámetros? (query, body, route)
- ¿Usan `MediatR` o servicios directos inyectados?
- ¿Cómo manejan las respuestas? (`IActionResult`, `ActionResult<T>`, objetos personalizados)
- ¿Usan `FluentValidation` en los parámetros de entrada? (validación automática)

### 2.3 Configuración de la API en `Program.cs`

- Buscar cómo se registran los servicios de cada capa (por ejemplo, `builder.Services.AddCoreServices()`, `AddInfrastructure()`).
- ¿Cómo se añade el `DbContext`? (cadena de conexión, provider PostgreSQL, etc.)
- ¿Qué middlewares se usan? (excepción, tenencia, autenticación)
- ¿Cómo se configura Swagger?

### 2.4 Modelos y Base de Datos

- Revisar la carpeta `Core/Models` o `Infrastructure/Data`. ¿Las entidades de dominio son las mismas que se usan en la base de datos? ¿O hay separación entre entidades de dominio, DTOs y entidades de EF?
- ¿El `DbContext` está en `Infrastructure/Data` y se llama `HumanResourcesDbContext`? ¿Usa herencia de alguna clase base (ej. `BaseDbContext`)?
- ¿Cómo se implementa la multi-tenencia? (filtro global en el `DbContext`, columna `TenantId`, etc.)
- ¿Hay migraciones? ¿Se generan con el comando estándar de EF Core?

### 2.5 Servicios de negocio e inyección de dependencias

- Buscar interfaces en `Core/Services` y sus implementaciones (¿están en `Core/Services` o en `Infrastructure/Services`?).
- ¿Cómo se registran? (Scoped, Transient, Singleton)
- ¿Usan patrón Repositorio? ¿Los repositorios heredan de una interfaz genérica?

### 2.6 Eventos y mensajería

- ¿Existe una carpeta `Events` en `Core`? ¿Contiene eventos de integración?
- ¿Hay uso de RabbitMQ? ¿En `Infrastructure` hay publicadores/consumidores?
- ¿Implementan Outbox Pattern? (tabla `OutboxMessages`, background service)

### 2.7 Generación de documentos en el microservicio

- ¿Hay algún servicio que genere PDFs o archivos? (posiblemente no en HR, pero si existe, documentarlo).
- Si no hay, ¿cómo se comunican con `export-service`? (HTTP client)

**Resultado esperado de la sección 2:**  
Un mapeo detallado de la arquitectura que debe replicarse exactamente en `logistics-service`, incluyendo nombres de clases, patrones de inyección y manejo de multi-tenencia.

---

## 3. Análisis de la librería de componentes – `blazor-components`

**Ruta:** `~/projects/blazor-components`

### 3.1 Estructura

- Listar todas las carpetas bajo `NeoPlus.UiKit.Web/Components/` (vemos que hay `Actions`, `Data`, `Inputs`, `Layout`, `Overlays`, `Presentation`, `Security`, `Template`, `Templates`).
- Para cada subcarpeta, listar los componentes `.razor` que contiene.

### 3.2 Componentes relevantes para Logística

Identificar y describir los componentes que podrían usarse directamente en los formularios de logística. Por ejemplo, dentro de `Inputs` buscar:
- `NeoTextBox`
- `NeoNumericInput`
- `NeoDatePicker`
- `NeoSelect` / `NeoComboBox`
- `NeoFileUpload` (si existe)
- `NeoGrid` / `NeoTable` (en `Data` probablemente)
- `NeoFormSection` / `NeoPanel` (en `Layout` o `Presentation`)

Para cada componente relevante, anotar:
- Nombre del archivo `.razor` y su namespace.
- Parámetros principales (pueden verse en el código o documentación si existe `GUIA_COMPONENTES.md`).
- Un ejemplo rápido de uso si hay documentación.

### 3.3 Documentación sobre componentes

- Revisar `GUIA_COMPONENTES.md` en la raíz de `blazor-components`. Extraer información de uso y directrices.
- Revisar `Docs/` si existe.

### 3.4 Validación y estado

- ¿Los componentes de entrada incluyen validación integrada? (ej. `ValidationMessage`, parámetros `IsValid`, `ErrorMessage`)
- ¿Siguen algún patrón de binding? (`@bind-Value`)

**Resultado esperado de la sección 3:**  
Una tabla con los componentes que ya están disponibles y que pueden ser utilizados directamente para construir las páginas de logística, y la identificación de huecos (componentes que faltan, como un visor XML o una tabla comparativa especializada).

---

## 4. Integración con el ecosistema y otros servicios

### 4.1 Consumo de productos desde `product-catalog-service`

- Averiguar cómo otros microservicios consumen el catálogo de productos. ¿Existe un cliente HTTP tipificado o una interfaz en `Common.Infrastructure`?
- ¿Hay constantes para los endpoints de otros servicios? (ej. `ServiceEndpoints.ProductCatalog`)

### 4.2 Flujo de autenticación

- ¿Cómo se obtienen los roles y permisos del usuario? ¿Se validan en el API Gateway o en cada microservicio?
- En el frontend, ¿hay directivas de autorización que oculten/muestren secciones según el rol?

---

## 5. Informe final del análisis

El agente/desarrollador debe generar un documento consolidado con:

1.  Lista de páginas/full‑pages de logística que ya existen (si las hay).
2.  Componentes Blazor reutilizables (nombre, carpeta, breve descripción).
3.  Patrones de implementación del microservicio extraídos de `humanresources-service` (con ejemplos de código cortos si es posible).
4.  Lista de huecos detectados (qué nuevas páginas o componentes hay que crear).
5.  Recomendaciones sobre cómo proceder sin romper nada (por ejemplo, si se debe crear una nueva carpeta `Features/Logistics`, cómo agregar rutas, etc.).

Con este informe, podremos ajustar definitivamente el diseño del `logistics-service` y generar las fases de implementación de manera precisa y segura.
