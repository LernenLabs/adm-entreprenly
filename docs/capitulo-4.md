# Capítulo IV: Product Implementation & Validation

Este capítulo documenta la implementación y validación de Entreprenly en el curso Aplicaciones para Dispositivos Móviles. Para el hito TB1 se presenta el Sprint 1, orientado a la aplicación Android nativa y a su integración con los servicios de la plataforma. Se reutilizan la Landing Page y el backend del proyecto anterior, conservando sus responsabilidades y revisando su compatibilidad con los requisitos móviles del capítulo II. El WhatsApp Bridge conecta las cuentas de los comerciantes con Chatbot BC y permite el intercambio de mensajes y comprobantes con los clientes.

El trabajo combina la configuración de los proyectos, el desarrollo por Bounded Context y la consolidación de evidencias para el Sprint Review. Las decisiones de planificación se presentan en las secciones 4.2.1.1 a 4.2.1.3; las evidencias de desarrollo, pruebas, ejecución, servicios, despliegue y colaboración se organizan en las secciones 4.2.1.4 a 4.2.1.9. Los resultados de las entrevistas de validación y las evaluaciones heurísticas corresponden a la sección 4.3.

El criterio del TB1 exige una Landing Page desplegada, un backend desplegado con al menos el 70 % del alcance requerido y la presentación de las pantallas core de la aplicación. La reutilización del código constituye una base de trabajo; el porcentaje de avance y el cumplimiento funcional se sustentan con las evidencias de la revisión del sprint.

## 4.1. Software Configuration Management

En esta sección se describe cómo el equipo **Lernen Labs** gestiona la configuración de los productos de Entreprenly. Se presentan las herramientas del entorno de trabajo (4.1.1), la organización de los repositorios y el flujo de ramas (4.1.2), las convenciones de código por lenguaje (4.1.3) y la configuración de despliegue de la Landing Page, la aplicación Android y los servicios web (4.1.4).

### 4.1.1. Software Development Environment Configuration

En esta sección se detallan las herramientas, frameworks y plataformas que el equipo utiliza para el desarrollo colaborativo de Entreprenly. Se consideran las actividades de Project Management, Requirements Management, Product UX/UI Design, Software Development, Software Testing, Software Documentation y Software Deployment.

**Project Management**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>Miro</strong></td><td>Gestión del Product Backlog y del Sprint Backlog. El tablero organiza las HUs y sus Work-items con los estados <em>To Do</em>, <em>In Process</em>, <em>To Review</em> y <em>Done</em>.</td><td>https://miro.com/app/board/uXjVEel-fbI=/</td></tr>
  <tr><td><strong>Google Meet</strong></td><td>Reuniones de planificación, revisión y coordinación del equipo.</td><td>https://meet.google.com/</td></tr>
</table>

**Requirements Management**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>Miro</strong></td><td>Registro de User Stories, story points, sprint asignado y estado de cada HU, junto con los artefactos de Event Storming del capítulo II.</td><td>https://miro.com/</td></tr>
  <tr><td><strong>Gherkin</strong></td><td>Redacción de los criterios de aceptación de las User Stories con la estructura <code>Dado – Cuando – Entonces</code>.</td><td>https://cucumber.io/docs/gherkin/</td></tr>
</table>

**Product UX/UI Design**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>Figma</strong></td><td>Diseño de wireframes, mock-ups, prototipos y Style Guidelines. La página <strong>Mobile</strong> reúne las pantallas de la aplicación Android y la página <strong>Web</strong>, las referencias de la Landing Page.</td><td>https://www.figma.com/design/aZv1YLCkMN17TLsgGsDJdR/Entreprenly</td></tr>
</table>

**Software Development**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>Android Studio</strong></td><td>IDE para el desarrollo, la ejecución en emulador y la depuración de la aplicación Android.</td><td>https://developer.android.com/studio</td></tr>
  <tr><td><strong>Kotlin / Jetpack Compose</strong></td><td>Lenguaje y toolkit de UI declarativa de la aplicación móvil, con Material 3 y Navigation Compose.</td><td>https://developer.android.com/compose</td></tr>
  <tr><td><strong>Retrofit / OkHttp</strong></td><td>Consumo de los servicios REST del backend desde la aplicación Android.</td><td>https://square.github.io/retrofit/</td></tr>
  <tr><td><strong>Spring Boot / Java</strong></td><td>Desarrollo de los RESTful Web Services organizados por Bounded Context con DDD y CQRS.</td><td>https://spring.io/projects/spring-boot</td></tr>
  <tr><td><strong>PostgreSQL</strong></td><td>Base de datos relacional del backend: local en desarrollo y Supabase en el entorno desplegado.</td><td>https://www.postgresql.org/</td></tr>
  <tr><td><strong>Docker</strong></td><td>Empaquetado del backend en la imagen <code>entreprenly-platform</code> (puerto <code>8092</code>).</td><td>https://www.docker.com/</td></tr>
  <tr><td><strong>HTML5 / Tailwind CSS / JavaScript</strong></td><td>Desarrollo de la Landing Page; Node.js se utiliza para compilar la hoja de estilos de Tailwind.</td><td>https://tailwindcss.com/</td></tr>
  <tr style="text-align:center;"><td><strong>Node.js / Express / whatsapp-web.js</strong></td><td>Ejecución del WhatsApp Bridge, sesiones por comerciante, vinculación mediante QR y comunicación con los webhooks de Chatbot BC.</td><td>https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge</td></tr>
  <tr><td><strong>Git / GitHub</strong></td><td>Control de versiones y alojamiento de los repositorios de la organización Lernen Labs.</td><td>https://github.com/LernenLabs</td></tr>
</table>

**Software Testing**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>JUnit 5 / Mockito</strong></td><td>Pruebas unitarias y de integración de los servicios y agregados del backend.</td><td>https://junit.org/junit5/</td></tr>
  <tr><td><strong>Spring Boot Test / MockMvc</strong></td><td>Pruebas de los controladores REST: códigos HTTP, serialización JSON y manejo de errores.</td><td>https://docs.spring.io/spring-boot/reference/testing/</td></tr>
  <tr><td><strong>JUnit / Compose UI Test</strong></td><td>Pruebas unitarias e instrumentadas de la aplicación Android.</td><td>https://developer.android.com/develop/ui/compose/testing</td></tr>
  <tr><td><strong>Swagger UI / Postman</strong></td><td>Verificación manual de los endpoints desplegados con datos de muestra.</td><td>https://www.postman.com/</td></tr>
</table>

**Software Documentation**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>Swagger / OpenAPI</strong></td><td>Documentación de los endpoints del backend mediante SpringDoc OpenAPI.</td><td>https://adm-entreprenly-backend.onrender.com/swagger-ui.html</td></tr>
  <tr><td><strong>Markdown</strong></td><td>Redacción del informe del proyecto y de los README de cada repositorio.</td><td>https://www.markdownguide.org/</td></tr>
</table>

**Software Deployment**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Propósito de uso</th><th>Ruta de Referencia / Descarga</th></tr>
  <tr><td><strong>GitHub Pages / GitHub Actions</strong></td><td>Publicación automática de la Landing Page en cada push a <code>main</code>.</td><td>https://pages.github.com/</td></tr>
  <tr><td><strong>Render</strong></td><td>Despliegue del backend como servicio Docker.</td><td>https://render.com/</td></tr>
  <tr><td><strong>Supabase</strong></td><td>Base de datos PostgreSQL del backend desplegado.</td><td>https://supabase.com/</td></tr>
</table>

**Configuración local del backend**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;">
    <th>Herramienta</th><th>Versión</th><th>Uso</th>
  </tr>
  <tr><td style="vertical-align:middle; text-align:center;">Java JDK</td><td style="vertical-align:middle; text-align:center;">26</td><td>Lenguaje del backend.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Spring Boot</td><td style="vertical-align:middle; text-align:center;">4.0.6</td><td>WebMVC, JPA, Security, Validation.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">PostgreSQL</td><td style="vertical-align:middle; text-align:center;">15+</td><td>Local en desarrollo; Supabase en el entorno desplegado.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Maven Wrapper</td><td style="vertical-align:middle; text-align:center;">—</td><td>Compilación con `./mvnw spring-boot:run` y `./mvnw clean package`.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">JWT + BCrypt</td><td style="vertical-align:middle; text-align:center;">jjwt 0.12.6</td><td>Autenticación por token.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">SpringDoc OpenAPI</td><td style="vertical-align:middle; text-align:center;">3.0.3</td><td>Swagger UI.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Docker</td><td style="vertical-align:middle; text-align:center;">—</td><td>Imagen `entreprenly-platform` en puerto `8092`.</td></tr>
</table>

- Crear la base local `daop-entreprenly` antes del primer arranque; las tablas se crean al iniciar.
- Configuración por `.env.example` → `.env` o variables de entorno. API base `/api/v1`, Swagger local `http://localhost:8092/swagger-ui.html`.

**Configuración de la aplicación Android**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;">
    <th>Herramienta</th><th>Versión</th><th>Uso</th>
  </tr>
  <tr><td style="vertical-align:middle; text-align:center;">Android Gradle Plugin</td><td style="vertical-align:middle; text-align:center;">9.4.1</td><td>Compilación con `./gradlew assembleDebug`.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Kotlin</td><td style="vertical-align:middle; text-align:center;">2.2.10</td><td>Lenguaje de la aplicación; compatibilidad con Java 11.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Jetpack Compose (BOM)</td><td style="vertical-align:middle; text-align:center;">2026.02.01</td><td>UI declarativa con Material 3.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Navigation Compose</td><td style="vertical-align:middle; text-align:center;">2.9.5</td><td>Navegación entre pantallas por Bounded Context.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Retrofit / OkHttp</td><td style="vertical-align:middle; text-align:center;">3.0.0 / 4.12.0</td><td>Cliente HTTP y registro de peticiones.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">DataStore Preferences</td><td style="vertical-align:middle; text-align:center;">1.1.7</td><td>Persistencia local de la sesión y las preferencias.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Android SDK</td><td style="vertical-align:middle; text-align:center;">min 30 / target 37</td><td>Compatibilidad desde Android 11.</td></tr>
</table>

### 4.1.2. Source Code Management

Para la gestión del código fuente y el seguimiento de modificaciones, el equipo **Lernen Labs** utiliza GitHub como plataforma principal y Git como sistema de control de versiones distribuido. Cada producto de la solución tiene un repositorio independiente dentro de la organización, y el informe del proyecto se mantiene en un repositorio propio.

**Repositorios del Proyecto**

| Producto               | URL del Repositorio                                    |
| :--------------------: | :----------------------------------------------------: |
| **Organización**       | https://github.com/LernenLabs                          |
| **Reporte**            | https://github.com/LernenLabs/adm-entreprenly          |
| **Landing Page**       | https://github.com/LernenLabs/adm-entreprenly-landing  |
| **Aplicación Android** | https://github.com/LernenLabs/adm-entreprenly-frontend |
| **Web Services**       | https://github.com/LernenLabs/adm-entreprenly-backend  |
| **WhatsApp Bridge**    | https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge |

**Estrategia de Flujo de Trabajo: GitFlow**

El equipo implementa el modelo GitFlow para organizar el desarrollo colaborativo. Este flujo permite trabajar en varios Bounded Contexts en paralelo sin afectar la estabilidad de la rama principal.

- **main**: rama principal con el código en estado de producción. Cada versión integrada aquí se etiqueta con su número de versión.
- **develop**: rama base de desarrollo, donde se integran las funcionalidades terminadas antes de pasar a `main` al cierre de cada sprint.
- **feature**: ramas temporales para desarrollar una funcionalidad o un Bounded Context; se crean desde `develop` y se fusionan nuevamente en ella.
- **release**: ramas para preparar un lanzamiento, con ajustes menores y correcciones finales.
- **hotfix**: ramas creadas desde `main` para corregir errores críticos del entorno de producción.

**Convenciones de Nombres para Ramas**

- **Feature Branches**: `feature/[bounded-context]` o `feature/[descripcion]` (por ejemplo, `feature/inventory`, `feature/chatbot` o `feature/render-deploy-hook`).
- **Release Branches**: `release/v[Major.Minor.Patch]`.
- **Hotfix Branches**: `hotfix/[descripcion-error]`.

**Versionamiento Semántico**

El equipo adopta Semantic Versioning 2.0.0 para nombrar los lanzamientos, con el formato MAJOR.MINOR.PATCH:

1. MAJOR: se incrementa con cambios incompatibles en la API.
2. MINOR: se incrementa al añadir funcionalidad compatible con versiones anteriores.
3. PATCH: se incrementa con correcciones de errores compatibles con versiones anteriores.

**Estándar de Mensajes de Commit**

Para asegurar un historial de cambios legible y facilitar la automatización, se utiliza la especificación de Conventional Commits para todos los mensajes de commit. La estructura utilizada es [tipo]:[descripción breve], empleando los siguientes prefijos:

- feat: Incorporación de una nueva funcionalidad.
- fix: Corrección de un error o bug.
- docs: Modificaciones exclusivamente en la documentación.
- style: Cambios de formato o estética que no afectan la lógica del código.
- refactor: Reestructuración de código que no añade funciones ni corrige errores.
- test: Adición o actualización de pruebas.

Los repositorios de la aplicación Android y del backend validan este formato con el workflow `commit-policy.yml` de GitHub Actions.

### 4.1.3. Source Code Style Guide & Conventions

Se establecen las guías de estilo y convenciones de codificación adoptadas por el equipo de Lernen Labs para el desarrollo de los productos digitales que conforman la solución **Entreprenly**. El objetivo es garantizar que el código fuente sea legible, mantenible y coherente entre todos los miembros del equipo, independientemente del componente o capa de la arquitectura en la que se trabaje. Como regla general, **toda nomenclatura de elementos en el código fuente se redacta en inglés**, incluyendo nombres de variables, clases, métodos, componentes, atributos y comentarios técnicos.

Las referencias adoptadas para cada lenguaje y tecnología utilizada en la solución se detallan a continuación.

#### HTML

Para el desarrollo del Landing Page de Entreprenly, el equipo adopta como referencia principal la **HTML Style Guide and Coding Conventions** de W3Schools y la **Google HTML/CSS Style Guide**.

Las convenciones aplicadas son las siguientes:

- Se utiliza **HTML5** como estándar de marcado, declarando siempre el `DOCTYPE` al inicio del documento: `<!DOCTYPE html>`.
- Los nombres de los elementos y atributos se escriben en **minúsculas** (`<section>`, `<article>`, `class="hero-section"`).
- Los atributos se encierran siempre entre **comillas dobles**: `class="hero-section"` y `alt="Entreprenly logo"`.
- Se incluyen los atributos `lang` en la etiqueta `<html>` para indicar el idioma de la página: `<html lang="es">`.
- Todas las imágenes incluyen el atributo `alt` con una descripción significativa, como parte del enfoque de accesibilidad (a11y) del proyecto.
- Se utiliza **indentación de 2 espacios** para mantener la legibilidad del árbol de elementos.
- Los elementos de bloque se escriben en líneas separadas; los elementos en línea pueden mantenerse en una misma línea si el resultado es conciso.
- Se evita el uso de estilos en línea (`style=""`); todo el estilo visual se delega a las clases utilitarias de **Tailwind CSS** y a la hoja de estilos generada.
- Los comentarios se utilizan para delimitar secciones principales del documento: `<!-- Hero Section -->`.

#### CSS

Para el estilo visual del Landing Page de Entreprenly, el equipo utiliza **Tailwind CSS v4** bajo un enfoque _utility-first_. La hoja de estilos final `styles.css` se genera a partir de `src/input.css` mediante la CLI de Tailwind (`tailwindcss --minify`), por lo que no se escribe CSS a mano salvo casos puntuales.

Las convenciones aplicadas son las siguientes:

- El estilo se compone directamente en el marcado mediante **clases utilitarias** de Tailwind (`flex`, `px-4`, `text-center`, `md:grid-cols-3`), evitando hojas de estilo manuales extensas.
- Las **variantes responsive** (`sm:`, `md:`, `lg:`) se utilizan para aplicar los principios de Responsive Web Design bajo un enfoque mobile-first.
- Cuando se requiere una clase propia, su nombre se escribe en **kebab-case** y se evita el uso de selectores de ID para estilos.
- Los **tokens de diseño** (colores, tipografías y espaciados) se centralizan en la configuración de Tailwind y en variables CSS dentro de `src/input.css`, manteniendo la consistencia con el Design System.
- Las unidades relativas (`rem`, `em`) se prefieren sobre `px` para valores de tipografía y espaciado, garantizando escalabilidad y accesibilidad.
- Se evita el uso de `!important`; las especificidades se gestionan mediante el orden natural de las utilidades de Tailwind.

#### JavaScript

La Landing Page utiliza JavaScript para la interacción de presentación; el WhatsApp Bridge utiliza Node.js y Express para la integración con WhatsApp. Ambos componentes aplican las siguientes convenciones de JavaScript.

Las convenciones aplicadas son las siguientes:

- Se utiliza `const` para valores que no cambian y `let` para valores que pueden reasignarse; se evita el uso de `var`.
- Los nombres de variables y funciones se escriben en **camelCase**: `getUserData`, `handleButtonClick`.
- Las funciones se declaran como **arrow functions** cuando no requieren su propio contexto `this`: `const fetchData = () => { ... }`.
- Los strings se definen usando **template literals** cuando se requiere interpolación: `` `Hello, ${userName}` ``.
- El código se organiza en funciones con una única responsabilidad, evitando bloques de lógica demasiado extensos.
- Se incluyen comentarios descriptivos en funciones no triviales, explicando el propósito y no el mecanismo.

En el bridge, las llamadas al backend utilizan JSON y `async/await`; los eventos de WhatsApp se relacionan con el propietario de la sesión mediante `ownerEmail`. Las URLs y los tokens se configuran por variables de entorno. `.env` y los archivos de autenticación de WhatsApp se excluyen del control de versiones.

#### Kotlin

Para el desarrollo de la aplicación Android de Entreprenly, el equipo adopta las **Kotlin Coding Conventions** oficiales y la **Android Kotlin Style Guide** como referencias principales.

Las convenciones aplicadas son las siguientes:

- Los nombres de **clases, interfaces, objetos y enumeraciones** se escriben en **PascalCase**: `ChatOrder`, `ProductRepository`, `OrderStatus`.
- Los nombres de **funciones, propiedades y variables** se escriben en **camelCase**: `loadProducts()`, `isLoading`.
- Las **constantes** (`const val` y valores inmutables de nivel superior) se escriben en **UPPER_SNAKE_CASE**: `MAX_RETRY_ATTEMPTS`.
- Los nombres de **archivos** coinciden con la clase principal que contienen y usan **PascalCase**: `ChatScreen.kt`, `ChatbotViewModels.kt`.
- Se prefiere `val` sobre `var` y los tipos **no nulos**; los valores opcionales se manejan con `?.`, `?:` y `let`, evitando el operador `!!`.
- Se utilizan **data classes** para recursos y valores del dominio, y **sealed classes** o enumeraciones para representar estados finitos.
- Las operaciones asíncronas se implementan con **corrutinas** y `suspend fun`, y su resultado se expone a la UI mediante `StateFlow`.
- Se aplica **indentación de 4 espacios** y un máximo de 100 caracteres por línea.

#### Jetpack Compose y arquitectura Android

Además de las convenciones de Kotlin, el equipo sigue las **Compose API guidelines** y la arquitectura recomendada por Android para organizar la aplicación.

Las convenciones aplicadas son las siguientes:

- Las funciones `@Composable` que emiten UI se nombran en **PascalCase** como sustantivos: `OrderDetailScreen`, `ProductCard`.
- Las pantallas siguen el patrón `[Feature]Screen` y sus ViewModels el patrón `[Feature]ViewModel`.
- Cada Composable recibe un parámetro `modifier: Modifier = Modifier` como primer parámetro opcional, y el estado se eleva al ViewModel (_state hoisting_).
- Los colores, la tipografía y los espaciados se toman del tema de **Material 3**, en coherencia con las Style Guidelines del capítulo III.
- Los paquetes se escriben en **minúsculas** y se organizan por bounded context con la estructura `online.entreprenly.entreprenlyapp.[boundedcontext].[layer]`, con las capas `domain`, `application`, `infrastructure` e `interfaces` (`ui/screens`, `ui/components`, `ui/viewmodels`, `ui/navigation`).
- La navegación de cada contexto se define en su propio archivo `[Feature]Navigation.kt` y se registra en el grafo principal de la aplicación.

#### Java y Spring Boot

Para el desarrollo de los RESTful Web Services de Entreprenly, el equipo adopta la **Google Java Style Guide** y las convenciones de **Spring Boot Features** como referencias principales.

Las convenciones aplicadas son las siguientes:

- Los nombres de **clases** se escriben en **PascalCase**: `ProjectController`, `UserRepository`, `AuthenticationService`.
- Los nombres de **métodos y variables** se escriben en **camelCase**: `findProjectById()`, `currentUser`.
- Los nombres de **constantes** se escriben en **UPPER_SNAKE_CASE**: `DEFAULT_PAGE_SIZE`.
- Los nombres de **paquetes** se escriben en **minúsculas** y se organizan por bounded context, siguiendo la estructura: `online.entreprenly.platform.[boundedcontext].[layer]`. Los bounded contexts implementados son `iam`, `profile`, `inventory`, `sales`, `subscription`, `chatbot` y `shared`. Por ejemplo: `online.entreprenly.platform.iam.interfaces.rest`, `online.entreprenly.platform.chatbot.domain.model.aggregates`.
- La arquitectura interna de cada bounded context sigue el patrón de capas: `interfaces` (controllers), `application` (services, command handlers), `domain` (entities, value objects, repositories interfaces) e `infrastructure` (JPA repositories, external adapters).
- Los **endpoints** de los controladores REST se nombran en **kebab-case** y en plural para recursos: `/api/v1/projects`, `/api/v1/users`.
- Los **métodos HTTP** se emplean de acuerdo con su semántica RESTful: `GET` para consultas, `POST` para creación, `PUT` para actualización completa, `PATCH` para actualización parcial y `DELETE` para eliminación.
- Se utilizan **anotaciones estándar** de Spring Boot: `@RestController`, `@Service`, `@Repository`, `@Entity`, `@Value`, entre otras.
- Se aplica **indentación de 4 espacios** de acuerdo con la Google Java Style Guide.
- Los **comentarios Javadoc** se incluyen en todas las clases públicas y en los métodos cuya lógica no sea autoexplicativa.

#### Gherkin (Acceptance Criteria)

Para la redacción de los criterios de aceptación de las User Stories (detallados en el Capítulo II), el equipo adopta el estilo **Gherkin** en su variante en español (`Dado – Cuando – Entonces`). Las pruebas automatizadas se implementan con **JUnit** sobre los servicios y agregados del backend y sobre la lógica de la aplicación Android.

Las convenciones aplicadas son las siguientes:

- Cada escenario se redacta en **español**, en **tiempo presente y tercera persona**.
- La estructura `Dado – Cuando – Entonces` se respeta estrictamente: `Dado` define el contexto inicial, `Cuando` describe la acción del usuario o del sistema y `Entonces` especifica el resultado esperado.
- Se utiliza `y` para añadir condiciones adicionales dentro de un mismo bloque, evitando repetir la palabra clave principal.
- Los nombres de los escenarios son descriptivos y comunican el comportamiento esperado sin referirse a detalles de implementación.
- Se evita la lógica condicional dentro de un mismo escenario; cada escenario cubre un único camino de ejecución (happy path o unhappy path).

**Ejemplo de criterio de aceptación de una User Story:**

```gherkin
Dado que el comerciante está en la pantalla "Agregar producto" del módulo Inventario
Cuando ingresa nombre, precio por unidad, stock inicial, categoría y tipo "Por unidad" y presiona "Guardar"
Entonces el producto se registra en el inventario y aparece en la lista de productos
```

### 4.1.4. Software Deployment Configuration

En esta sección se especifica la configuración de despliegue de cada producto digital de **Entreprenly**: **Landing Page**, **Aplicación Android** y **RESTful Web Services**. Para cada producto se documenta el camino desde el repositorio de código fuente hasta su publicación; las capturas del despliegue se presentan en la sección 4.2.1.8.

**Productos desplegados y URLs públicas**

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;"><th>Producto</th><th>Tecnología / Plataforma de despliegue</th><th>URL pública</th></tr>
  <tr><td>Landing Page</td><td>HTML5 + Tailwind CSS / GitHub Pages</td><td>https://lernenlabs.github.io/adm-entreprenly-landing/</td></tr>
  <tr><td>Aplicación Android</td><td>Kotlin + Jetpack Compose / APK generado con Gradle</td><td>Instalación en emulador o dispositivo con Android 11 o superior</td></tr>
  <tr><td>RESTful Web Services (API)</td><td>Spring Boot + Docker / Render + Supabase</td><td>https://adm-entreprenly-backend.onrender.com/swagger-ui.html</td></tr>
  <tr style="text-align:center;"><td>WhatsApp Bridge</td><td>Node.js + Chromium / Docker Compose; acceso desde el backend mediante túnel HTTPS</td><td><code>http://localhost:3001</code> en el equipo anfitrión; URL del túnel configurada en el backend</td></tr>
</table>

**Deployment Diagram (C4 Model)**

El diagrama de despliegue, elaborado en la sección 2.5.3.3, muestra cómo se distribuyen la Landing Page, la aplicación móvil, los servicios web y la base de datos en sus entornos de ejecución.

<p align="center">
  <img src="images/capitulo2/Deployment Diagram.png" alt="Deployment Diagram de Entreprenly (C4 Model)" width="600"/>
</p>

#### Landing Page (GitHub Pages)

La Landing Page se desarrolla con **HTML5**, **Tailwind CSS** y **JavaScript**, y se publica con **GitHub Pages** mediante el workflow `deploy.yml` de **GitHub Actions**.

1. El workflow se ejecuta en cada push a la rama `main`.
2. El job `build` instala las dependencias con Node.js 20 y ejecuta `npm run build` para generar la hoja de estilos de Tailwind.
3. El sitio se empaqueta con `actions/upload-pages-artifact` y el job `deploy` lo publica con `actions/deploy-pages` en el entorno `github-pages`.
4. La publicación se valida accediendo a https://lernenlabs.github.io/adm-entreprenly-landing/.

#### Aplicación Android

La aplicación se construye con **Gradle** desde Android Studio o desde la línea de comandos.

1. Clonar el repositorio `adm-entreprenly-frontend` y abrirlo en Android Studio.
2. La URL del backend se define en `app/build.gradle.kts` con el campo `API_BASE_URL`, que apunta a `https://adm-entreprenly-backend.onrender.com/`.
3. Generar el APK con `./gradlew assembleDebug`.
4. Instalar el APK en un emulador o dispositivo con Android 11 (API 30) o superior y verificar el inicio de sesión contra el backend desplegado.

#### RESTful Web Services (Render + Supabase)

El backend se despliega con Docker por perfiles `default/cloud/prod`.

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;">
    <th>Variable</th><th>Valor</th>
  </tr>
  <tr><td style="vertical-align:middle; text-align:center;">SPRING_PROFILES_ACTIVE</td><td><code>cloud</code> en Render, <code>prod</code> en Cloud Run.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">DATABASE_HOST / PORT / NAME / USER / PASSWORD</td><td>Pooler Supabase en Render (<code>5432/postgres</code>); Cloud SQL por socket en producción.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">JWT_SECRET</td><td>Secreto largo aleatorio.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">PUBLIC_API_URL</td><td>URL pública del servicio para Swagger.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">CLOUD_SQL_CONNECTION_NAME</td><td>Solo Cloud Run (<code>project:region:instance</code>) con rol <code>roles/cloudsql.client</code>.</td></tr>
</table>

1. Crear en Render un servicio web de tipo Docker conectado al repositorio `adm-entreprenly-backend`.
2. Registrar las variables de entorno anteriores con el perfil `cloud` y las credenciales del pooler de Supabase.
3. Render construye la imagen a partir del `Dockerfile` y publica el servicio.
4. Validar el despliegue en `https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html`.

Como alternativa, el backend puede desplegarse en **Cloud Run + Cloud SQL** con un trigger que construye el `Dockerfile` y publica una nueva revisión en cada push a `main`. El plan gratuito de Render se suspende tras unos 15 minutos sin tráfico, por lo que la primera petición posterior puede tardar alrededor de un minuto.

#### WhatsApp Bridge (Docker + túnel HTTPS)

El repositorio [adm-entreprenly-whatsapp-bridge](https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge) incluye un `Dockerfile` basado en Node.js 20 con Chromium y un `docker-compose.yml` que publica el puerto 3001. El volumen `wwebjs_auth` conserva las sesiones al reiniciar el contenedor. La [guía DEPLOY.md](https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge/blob/main/DEPLOY.md) documenta la conexión con Render.

| Configuración | Componente | Propósito |
| :---: | :---: | :---: |
| `BACKEND_URL_AP` | Bridge | URL del backend del curso móvil, con el prefijo `/api/v1`; para el servicio documentado: `https://adm-entreprenly-backend.onrender.com/api/v1`. |
| `BACKEND_URL_DAOP` | Bridge | URL del backend del curso anterior, cuando se conserva ese entorno. |
| `DEFAULT_BACKEND=ap` | Bridge | Selección del backend móvil para recibir los mensajes entrantes. El código admite los turnos `ap` y `daop`. |
| `BRIDGE_TOKEN` / `SWITCH_TOKEN` | Bridge | Token compartido para la integración y clave para cambiar el backend activo. |
| `PORT` / `WHATSAPP_BROWSER_PATH` | Bridge | Puerto HTTP y ruta de Chromium; Docker configura Chromium en `/usr/bin/chromium`. |
| `WHATSAPP_BRIDGE_BASE_URL` | Backend | URL HTTPS del túnel hacia el bridge. |
| `WHATSAPP_BRIDGE_TOKEN` / `WHATSAPP_ENABLED=true` | Backend | Mismo token de integración que el bridge y activación del envío por WhatsApp. |

1. Copiar `.env.example` a `.env` en el repositorio del bridge y configurar el backend móvil y los tokens.
2. Ejecutar `docker compose up -d --build`. Como alternativa, usar Node.js 20 o superior con `npm install` y `npm start`.
3. Consultar `http://localhost:3001/health` y abrir el túnel con `cloudflared tunnel --url http://localhost:3001` o `ngrok http 3001`.
4. Registrar la URL HTTPS resultante en `WHATSAPP_BRIDGE_BASE_URL` del backend de Render. Si cambia la URL del túnel, actualizar esta variable.
5. Desde la aplicación, solicitar la vinculación y escanear el QR con WhatsApp. El backend consulta al bridge por propietario y recibe las actualizaciones de QR y estado.

Las sesiones se mantienen por comerciante. El equipo anfitrión y el túnel deben permanecer activos durante la demostración; la URL del túnel depende del entorno de ejecución.

## 4.2. Landing Page & Mobile Application Implementation

La implementación se organiza en cuatro componentes de Lernen Labs. La Landing Page presenta Entreprenly y sus planes; la aplicación Android permite al comerciante operar desde su dispositivo; el backend expone los servicios REST de IAM, Profile, Inventory, Sales, Chatbot y Subscription; y el WhatsApp Bridge comunica el canal de WhatsApp con Chatbot BC.

|      Proyecto      |                                    Repositorio                                     |                                                     Base de implementación                                                      |
| :----------------: | :--------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------: |
|    Landing Page    |  [adm-entreprenly-landing](https://github.com/LernenLabs/adm-entreprenly-landing)  | HTML, JavaScript y Tailwind CSS; reutilización de la landing existente y revisión del contenido y los accesos al producto móvil |
| Aplicación Android | [adm-entreprenly-frontend](https://github.com/LernenLabs/adm-entreprenly-frontend) |                             Kotlin y Jetpack Compose; navegación y organización por Bounded Context                             |
|      Backend       |  [adm-entreprenly-backend](https://github.com/LernenLabs/adm-entreprenly-backend)  |                                Java y Spring Boot; servicios REST, JWT y persistencia PostgreSQL                                |
| WhatsApp Bridge | [adm-entreprenly-whatsapp-bridge](https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge) | Node.js, Express y whatsapp-web.js; QR, sesiones por comerciante, mensajes y comprobantes |

El backend se adapta a partir de `daop-entreprenly-web-services` y la landing a partir de `landing-entreprenly`. El frontend móvil se desarrolla como aplicación nativa, tomando las interfaces de la página **Mobile** de Figma como referencia de interacción y estilo. Los repositorios actuales conservan su propia trazabilidad de cambios y colaboración.

Cada integrante lidera un contexto y participa en las revisiones comunes. La integración considera la sesión de IAM, la navegación entre módulos, los contratos de la API y los componentes compartidos. Profile gestiona datos y preferencias del usuario; IAM conserva la responsabilidad sobre identidad y credenciales, por lo que sus operaciones se coordinan mediante los contratos entre contextos.

En Chatbot, el cliente escribe por WhatsApp; el bridge remite el mensaje al webhook del backend y entrega la respuesta al mismo chat. Los comprobantes se reciben como imágenes y se asocian al pedido para su revisión en Android. Las respuestas manuales y las notificaciones de validación salen del backend mediante el bridge. Esta integración soporta US-37, US-38, US-39, US-40 y US-46 del Sprint 1.

La documentación del backend registra un despliegue en Render y una base de datos PostgreSQL en Supabase. La URL de referencia del servicio es [adm-entreprenly-backend.onrender.com](https://adm-entreprenly-backend.onrender.com) y su [Swagger UI](https://adm-entreprenly-backend.onrender.com/swagger-ui.html) constituye el punto de consulta de los contratos. La evidencia de disponibilidad y del alcance entregado se incorpora en la sección 4.2.1.8.

### 4.2.1. Sprint 1

El Sprint 1 comprende las **41 User Stories** acordadas por el equipo en la reunión del 28 de septiembre de 2026. Las historias conservan las estimaciones del Product Backlog y suman **97 story points**. Su distribución cubre la Landing Page, Profile y navegación compartida, Inventory, Chatbot, Subscription y Sales.

IAM se considera un avance previo disponible para la integración. El backend forma parte de la base reutilizada del producto; la Landing Page también se reutiliza, y sus ocho HUs (US-53, US-84 a US-89 y US-94) se incluyen en el Sprint 1 para su revisión y despliegue desde el primer sprint. Estos antecedentes se revisan durante el sprint y se distinguen del esfuerzo correspondiente a las HUs seleccionadas.

El objetivo del sprint es que el comerciante acceda con su cuenta y utilice los recorridos core de la aplicación Android para consultar y actualizar su perfil, gestionar productos y lotes, atender conversaciones y pagos, administrar su suscripción y registrar ventas. La revisión del TB1 incluye la continuidad entre estas pantallas y los servicios desplegados que las soportan.

|            Responsable             |               Aspecto principal               |                                        HUs seleccionadas                                         | Story points |
| :--------------------------------: | :-------------------------------------------: | :----------------------------------------------------------------------------------------------: | :----------: |
|  Chavez Carrasco, Lionel Abraham   | Landing Page, Profile y navegación compartida | US-53, US-84, US-85, US-86, US-87, US-88, US-89, US-94, US-62, US-63, US-67, US-68, US-81, US-75 |      26      |
|    Laura Acosta, Victor Jhosef     |                   Inventory                   |                      US-01, US-05, US-07, US-08, US-03, US-06, US-11, US-13                      |      20      |
| Palma De Los Santos, Elynor Mikela |                    Chatbot                    |                                US-37, US-38, US-39, US-40, US-46                                 |      16      |
|    Villon Amez, Enrique Manuel     |                 Subscription                  |                         US-15, US-16, US-17, US-18, US-20, US-21, US-22                          |      18      |
|      Gonza Morales, Anderson       |                     Sales                     |                         US-28, US-29, US-31, US-32, US-33, US-36, US-97                          |      17      |
|             **Total**              |         **Seis aspectos de trabajo**          |                                       **41 User Stories**                                        |    **97**    |

Las HUs de Profile sobre fotografía, cambio de correo, cambio de contraseña y verificación del teléfono (US-64, US-65, US-66 y US-69) mantienen sus diseños como insumo para siguientes iteraciones. No forman parte de la selección del Sprint 1.

#### 4.2.1.1. Sprint Planning 1

La planificación se realizó por **Google Meet el 28 de septiembre de 2026 a las 10:00 p. m.** (America/Lima), con la selección de HUs y la distribución de responsabilidades por Bounded Context. El sprint se desarrolla del 28 de septiembre al 4 de octubre de 2026 y su resultado se presenta en el TB1 (semana 7). Lionel coordina la consolidación del Sprint 1 y del informe; los cinco integrantes participan en la integración de los recorridos y las revisiones cruzadas.

El registro adapta la estructura del Sprint Planning de `daop-entreprenly` al equipo y al alcance del curso actual. De acuerdo con la [Scrum Guide](https://scrumguides.org/scrum-guide.html), el Sprint Backlog reúne el objetivo, las historias seleccionadas y el plan de trabajo para el incremento.

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse:collapse; text-align:center;">
  <tbody>
    <tr><th>Sprint #</th><td>Sprint 1</td></tr>
    <tr><th colspan="2">Sprint Planning Background</th></tr>
    <tr><th>Date</th><td>2026-09-28</td></tr>
    <tr><th>Time</th><td>10:00 PM</td></tr>
    <tr><th>Location</th><td>Reunión virtual por Google Meet</td></tr>
    <tr><th>Prepared By</th><td>Chavez Carrasco, Lionel Abraham</td></tr>
    <tr><th>Attendees (to planning meeting)</th><td>Chavez Carrasco, Lionel Abraham / Palma De Los Santos, Elynor Mikela / Laura Acosta, Victor Jhosef / Villon Amez, Enrique Manuel / Gonza Morales, Anderson</td></tr>
    <tr><th>Sprint 1 – 1 Review Summary</th><td>Al ser el primer sprint del curso, no existe un sprint anterior que revisar. Se parte de los artefactos corregidos del AV1, de la Landing Page y el backend reutilizados del ciclo anterior y del avance previo de IAM.</td></tr>
    <tr><th>Sprint 1 – 1 Retrospective Summary</th><td>Al ser el primer sprint, no existe retrospectiva previa. La retroalimentación del AV1 se incorpora mediante la reformulación del Problem Statement y el ajuste de las User Stories y el Product Backlog; el equipo acuerda trabajar con liderazgo por Bounded Context y componentes móviles compartidos.</td></tr>
    <tr><th colspan="2">Sprint Goal &amp; User Stories</th></tr>
    <tr><th>Sprint 1 Goal</th><td>Nuestro enfoque está en que el comerciante gestione su perfil, su inventario, sus ventas, sus pedidos por WhatsApp y su suscripción desde la aplicación Android, y en presentar el producto mediante la Landing Page desplegada. Creemos que esto brinda a los dueños de minimarkets, bodegas y puestos de mercado un control diario de su negocio desde el celular. Esto se confirmará cuando un comerciante pueda iniciar sesión, registrar un producto, registrar una venta, revisar un pedido del chatbot y consultar su plan en la aplicación conectada al backend desplegado, y cuando la Landing Page esté disponible en su URL pública.</td></tr>
    <tr><th>Sprint 1 Velocity</th><td>97</td></tr>
    <tr><th>Sum of Story Points</th><td>97</td></tr>
  </tbody>
</table>

**Dependencias e integración**

- IAM proporciona la sesión y la autorización necesarias para las operaciones protegidas.
- Inventory expone productos, lotes y disponibilidad requeridos por Sales y Chatbot.
- Sales conserva la coherencia entre el ticket, el cierre de venta y el Resumen de Caja.
- Chatbot coordina conversaciones y validación de comprobantes con el flujo de pedidos y el stock disponible.
- Subscription controla el plan y su estado; Profile utiliza esa información sin asumir la gestión del cobro.
- Profile conserva las preferencias del comerciante y colabora en la navegación común con US-75 y US-81.

**Criterios de cierre del sprint**

La Definition of Done requiere que cada HU tenga trazabilidad con el requisito del capítulo II, un recorrido móvil consistente con Figma, código revisado e integrado y evidencia de los criterios de aceptación aplicables. La revisión registra los estados de éxito, validación y recuperación; las operaciones que dependen del backend utilizan sus contratos y cuentan con evidencia de ejecución.

Para el TB1, además, se acredita la URL pública de la Landing Page, se presenta el inventario de funcionalidades backend comprometidas y se demuestra al menos el 70 % de ese alcance con servicios desplegados y evidencias asociadas. El cálculo corresponde a funcionalidades verificadas respecto del total acordado para el backend del TB1; su denominador y resultados se documentan en las evidencias de servicios y despliegue. Se muestran las pantallas core y se consolida el informe con Registro de Versiones, Collaboration Insights, Student Outcome, conclusiones, bibliografía y anexos actualizados.

Una pantalla diseñada, un componente reutilizado o una HU con código disponible se registra según su avance; su cierre requiere cumplir los criterios anteriores. Las pruebas y validaciones planificadas se reportan como resultados cuando existe evidencia de su ejecución.

#### 4.2.1.2. Aspect Leaders and Collaborators

En el Sprint 1, el equipo organizó su trabajo en torno a seis aspectos principales: la Landing Page, Profile y la navegación compartida, Inventory, Chatbot, Subscription y Sales. Cada aspecto tiene un líder (**L**) responsable de su avance y de la trazabilidad con sus HUs, y colaboradores (**C**) que apoyan en las dependencias, los componentes comunes y la revisión cruzada. A continuación se presenta la matriz de liderazgo y colaboración (LACX):

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse; text-align:center;">
  <thead>
    <tr>
      <th>Team Member (Last Name, First Name)</th>
      <th>GitHub Username</th>
      <th>Landing Page<br>Leader (L) / Collaborator (C)</th>
      <th>Profile y Navegación Compartida<br>Leader (L) / Collaborator (C)</th>
      <th>Inventory<br>Leader (L) / Collaborator (C)</th>
      <th>Chatbot<br>Leader (L) / Collaborator (C)</th>
      <th>Subscription<br>Leader (L) / Collaborator (C)</th>
      <th>Sales<br>Leader (L) / Collaborator (C)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Chavez Carrasco, Lionel Abraham</td><td>LioTG</td><td>L</td><td>L</td><td>C</td><td>C</td><td>C</td><td>C</td></tr>
    <tr><td>Palma De Los Santos, Elynor Mikela</td><td>elynorpalma</td><td>C</td><td>C</td><td>C</td><td>L</td><td>C</td><td>C</td></tr>
    <tr><td>Laura Acosta, Victor Jhosef</td><td>Zatrynox</td><td>C</td><td>C</td><td>L</td><td>C</td><td>C</td><td>C</td></tr>
    <tr><td>Villon Amez, Enrique Manuel</td><td>enriquevillon25</td><td>C</td><td>C</td><td>C</td><td>C</td><td>L</td><td>C</td></tr>
    <tr><td>Gonza Morales, Anderson</td><td>Ander-U</td><td>C</td><td>C</td><td>C</td><td>C</td><td>C</td><td>L</td></tr>
  </tbody>
</table>

Además de liderar Landing Page y Profile, Lionel coordina el Sprint 1 y consolida el informe (Style Guidelines, Registro de Versiones y Student Outcome). Elynor elaboró la referencia inicial del diseño móvil en Figma. Cada líder mantiene la trazabilidad entre sus HUs, las pantallas, las operaciones de los servicios y las evidencias que aporta al Sprint Review.

#### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog contiene las **41 HUs y 97 story points** seleccionados en la reunión de planificación. Los identificadores y títulos se conservan respecto de la sección 2.4.3; cada HU se desglosa en Work-items específicos de interfaz, lógica e integración y revisión de los criterios de aceptación. Los identificadores S1-T01.1 a S1-T41.3 vinculan cada subtarea con su HU y mantienen el responsable del Bounded Context. Las tareas transversales se presentan después y no agregan story points a la selección.

El seguimiento del sprint se realiza en el [tablero de Miro de Entreprenly](https://miro.com/app/board/uXjVEel-fbI=/) (ver Anexo J), que contiene el Sprint Backlog 1 a nivel de HU y la tabla de Work-items con la HU a la que pertenece cada tarea. Se utilizan los estados de seguimiento **To Do, In Process, To Review y Done**. Al cierre del Sprint 1, las **41 HUs** y sus **127 Work-items** se registran como **Done**.

<p align="center">
  <img src="images/capitulo4/sprint-backlog-1-miro.png" alt="Sprint Backlog 1 en Miro" width="800"/>
</p>

**Figura 4.1:** Sprint Backlog 1 en el [tablero de Miro](https://miro.com/app/board/uXjVEel-fbI=/) con las 41 HUs, su responsable, Bounded Context y estado.

<p align="center">
  <img src="images/capitulo4/sprint-1-work-items-miro.png" alt="Work-items del Sprint 1 en Miro" width="800"/>
</p>

**Figura 4.2:** Work-items del Sprint 1 en Miro, vinculados con su HU, estimación, responsable y estado.

Las horas de la siguiente tabla son **estimaciones iniciales propuestas para desglosar las tareas**, sujetas al refinamiento de los responsables. Se mantienen separadas de los story points y de las horas efectivamente trabajadas. La disponibilidad de las pantallas de Profile en Figma se registra como evidencia de diseño y no implica por sí sola el cierre de la HU.

<!-- pdf:only
\begingroup\footnotesize\setlength{\tabcolsep}{3pt}
-->

<table border="1" cellpadding="6" cellspacing="0" style="width:100%; border-collapse:collapse; text-align:center;">
  <thead>
    <tr><th colspan="8">Sprint # Sprint 1</th></tr>
    <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
    <tr><th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation<br>(Hours)</th><th>Assigned To</th><th>Status</th></tr>
  </thead>
  <tbody>
<tr><td>US-62</td><td>Visualizar perfil actual</td><td>S1-T01.1</td><td>Vista de Mi perfil</td><td>Nombre, biografía, fotografía, correo y preferencias actuales en la pantalla de perfil.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-62</td><td>Visualizar perfil actual</td><td>S1-T01.2</td><td>Consulta autenticada del perfil</td><td>Carga del perfil del usuario de la sesión y redirección al login ante sesión expirada.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-62</td><td>Visualizar perfil actual</td><td>S1-T01.3</td><td>Revisión de consulta y sesión</td><td>Registro de evidencias de los escenarios de visualización exitosa y sesión expirada.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-63</td><td>Actualizar nombre y biografía</td><td>S1-T02.1</td><td>Formulario de nombre y biografía</td><td>Campos con los datos actuales y acción de guardar cambios desde Mi perfil.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-63</td><td>Actualizar nombre y biografía</td><td>S1-T02.2</td><td>Validación y actualización del perfil</td><td>Bloqueo del guardado con nombre vacío, actualización de datos válidos y presentación del perfil actualizado.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-63</td><td>Actualizar nombre y biografía</td><td>S1-T02.3</td><td>Revisión de edición del perfil</td><td>Evidencias del guardado válido y del error de nombre obligatorio sin persistencia de cambios inválidos.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-67</td><td>Configurar preferencias de idioma, zona horaria, tema y moneda</td><td>S1-T03.1</td><td>Idioma de la aplicación</td><td>Selector y persistencia del idioma; actualización inmediata de los textos traducibles sin reiniciar la aplicación.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-67</td><td>Configurar preferencias de idioma, zona horaria, tema y moneda</td><td>S1-T03.2</td><td>Zona horaria del comerciante</td><td>Selector y persistencia de la zona horaria; aplicación de la preferencia a fechas y horas.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-67</td><td>Configurar preferencias de idioma, zona horaria, tema y moneda</td><td>S1-T03.3</td><td>Tema claro y oscuro</td><td>Selección y aplicación inmediata del tema, conservando la preferencia entre sesiones.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-67</td><td>Configurar preferencias de idioma, zona horaria, tema y moneda</td><td>S1-T03.4</td><td>Moneda de presentación</td><td>Selección y persistencia de moneda; formato del Resumen de Caja y del ticket con su símbolo.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-67</td><td>Configurar preferencias de idioma, zona horaria, tema y moneda</td><td>S1-T03.5</td><td>Revisión de las cuatro preferencias</td><td>Evidencias de idioma, zona horaria, tema y moneda, incluida su continuidad entre Profile y Sales.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-68</td><td>Configurar notificaciones</td><td>S1-T04.1</td><td>Controles de avisos</td><td>Opciones para activar o desactivar los tipos de notificación y guardar las preferencias.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-68</td><td>Configurar notificaciones</td><td>S1-T04.2</td><td>Persistencia y permiso de notificaciones</td><td>Aplicación de preferencias a futuros avisos push; explicación del permiso denegado y acceso a Ajustes.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-68</td><td>Configurar notificaciones</td><td>S1-T04.3</td><td>Revisión de preferencias y permisos</td><td>Evidencias de guardado, permiso denegado y salida sin cambios, conservando las preferencias anteriores.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-81</td><td>Navegar entre módulos desde el menú de navegación móvil</td><td>S1-T05.1</td><td>Menú de navegación móvil</td><td>Opciones e indicación del destino seleccionado para los módulos de la aplicación.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-81</td><td>Navegar entre módulos desde el menú de navegación móvil</td><td>S1-T05.2</td><td>Destinos y acceso a Profile</td><td>Conexión de las opciones con su módulo y del bloque de usuario con la pantalla Perfil.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-81</td><td>Navegar entre módulos desde el menú de navegación móvil</td><td>S1-T05.3</td><td>Revisión de destinos de navegación</td><td>Evidencias del acceso desde las opciones del menú y desde el bloque de usuario.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-75</td><td>Acceder a módulos desde accesos directos de la pantalla de Inicio</td><td>S1-T06.1</td><td>Accesos directos de Inicio</td><td>Controles para Ventas, Chatbot, Pedidos, Inventario y Ayuda en la pantalla de Inicio.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-75</td><td>Acceder a módulos desde accesos directos de la pantalla de Inicio</td><td>S1-T06.2</td><td>Destinos y accesibilidad de accesos</td><td>Navegación al módulo correspondiente, nombres accesibles y áreas táctiles para cada acceso directo.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-75</td><td>Acceder a módulos desde accesos directos de la pantalla de Inicio</td><td>S1-T06.3</td><td>Revisión de accesos de Inicio</td><td>Evidencias de los cinco destinos y de las etiquetas y áreas de interacción accesibles.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-01</td><td>Agregar productos</td><td>S1-T07.1</td><td>Formulario de alta de producto</td><td>Nombre, descripción, categoría, tipo de producto, precio y stock inicial, con unidades o kilogramos según corresponda.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-01</td><td>Agregar productos</td><td>S1-T07.2</td><td>Registro unitario y por peso</td><td>Integración con Inventory para Unit Product y Weight Product; validación de los campos obligatorios antes del guardado.</td><td>3</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-01</td><td>Agregar productos</td><td>S1-T07.3</td><td>Revisión de registro de productos</td><td>Evidencias del alta unitaria, del alta por peso y del bloqueo por campos obligatorios vacíos.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-05</td><td>Editar productos</td><td>S1-T08.1</td><td>Formulario de edición de producto</td><td>Carga de los datos del producto seleccionado y presentación de los campos editables.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-05</td><td>Editar productos</td><td>S1-T08.2</td><td>Actualización y tipo inmutable</td><td>Persistencia de los cambios permitidos y bloqueo del cambio de tipo con el mensaje definido en la HU.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-05</td><td>Editar productos</td><td>S1-T08.3</td><td>Revisión de edición de productos</td><td>Evidencias de actualización válida y del intento de modificar el tipo de producto.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-07</td><td>Visualizar detalles de producto</td><td>S1-T09.1</td><td>Pantalla de detalle del producto</td><td>Presentación del tipo, nombre, descripción, código QR, stock total y precio del producto.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-07</td><td>Visualizar detalles de producto</td><td>S1-T09.2</td><td>Consulta y datos incompletos</td><td>Carga del producto desde Inventory y representación de datos ausentes mediante un guion.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-07</td><td>Visualizar detalles de producto</td><td>S1-T09.3</td><td>Revisión del detalle de producto</td><td>Evidencias de todos los datos requeridos y de la presentación de información incompleta.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-08</td><td>Buscar productos</td><td>S1-T10.1</td><td>Buscador y filtro de categoría</td><td>Campo de nombre y selección de categoría en el listado móvil de productos.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-08</td><td>Buscar productos</td><td>S1-T10.2</td><td>Filtrado del catálogo</td><td>Aplicación de los criterios de nombre y categoría sobre los productos del comerciante y actualización del listado.</td><td>3</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-08</td><td>Buscar productos</td><td>S1-T10.3</td><td>Revisión de búsquedas de productos</td><td>Evidencias de coincidencias por nombre y de resultados por categoría.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-03</td><td>Agregar lotes</td><td>S1-T11.1</td><td>Formulario de nuevo lote</td><td>Selección del producto asociado, cantidad y fecha del lote con acción de agregar.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-03</td><td>Agregar lotes</td><td>S1-T11.2</td><td>Registro y validación del lote</td><td>Persistencia del lote con cantidad y fecha válidas; bloqueo y mensajes de campos obligatorios omitidos.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-03</td><td>Agregar lotes</td><td>S1-T11.3</td><td>Revisión de registro de lotes</td><td>Evidencias de alta válida y de intento de registro con datos incompletos.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-06</td><td>Visualizar detalles de lotes</td><td>S1-T12.1</td><td>Pantalla de detalle del lote</td><td>Información del lote seleccionado y su producto asociado en la vista móvil.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-06</td><td>Visualizar detalles de lotes</td><td>S1-T12.2</td><td>Consulta y error de comunicación</td><td>Recuperación de los detalles y mensaje de carga fallida ante timeout o error 500.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-06</td><td>Visualizar detalles de lotes</td><td>S1-T12.3</td><td>Revisión del detalle de lote</td><td>Evidencias de consulta exitosa y del mensaje de error de comunicación definido en la HU.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-11</td><td>Detectar stock agotado</td><td>S1-T13.1</td><td>Reglas de stock bajo y agotado</td><td>Identificación de stock mayor a cero y menor o igual a 5 unidades o kg; identificación de lotes en cero y productos sin stock.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-11</td><td>Detectar stock agotado</td><td>S1-T13.2</td><td>Indicadores y listado de alertas</td><td>Contadores de la campana y de Sin Stock, con identificación del producto y lote afectados.</td><td>3</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-11</td><td>Detectar stock agotado</td><td>S1-T13.3</td><td>Revisión de límites de stock</td><td>Evidencias de alertas de stock bajo, lotes agotados y productos sin stock en sus lotes.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-13</td><td>Visualizar dashboard móvil de lotes</td><td>S1-T14.1</td><td>Dashboard móvil de lotes</td><td>Indicadores Total de Lotes, Lotes Vencidos y Sin Stock; resúmenes por producto y acceso a alertas.</td><td>2</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-13</td><td>Visualizar dashboard móvil de lotes</td><td>S1-T14.2</td><td>Resumen y contador de alertas</td><td>Conteo de lotes de productos existentes, stock total y número de lotes por producto; contador solo cuando existen alertas.</td><td>3</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-13</td><td>Visualizar dashboard móvil de lotes</td><td>S1-T14.3</td><td>Revisión del dashboard de lotes</td><td>Evidencias de indicadores, resúmenes y mensaje No hay alertas pendientes cuando no existen condiciones críticas.</td><td>1</td><td>Victor Laura</td><td>Done</td></tr>
<tr><td>US-37</td><td>Vincular cuenta de WhatsApp Business desde el dispositivo móvil</td><td>S1-T15.1</td><td>Vinculación mediante enlace seguro</td><td>Acción Vincular WhatsApp, apertura de la autorización en WhatsApp Business y retorno a Entreprenly.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-37</td><td>Vincular cuenta de WhatsApp Business desde el dispositivo móvil</td><td>S1-T15.2</td><td>Vinculación alternativa mediante QR</td><td>Presentación del QR para escaneo desde otro dispositivo y registro de la conexión confirmada para habilitar el chatbot.</td><td>3</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-37</td><td>Vincular cuenta de WhatsApp Business desde el dispositivo móvil</td><td>S1-T15.3</td><td>Recuperación de QR expirado</td><td>Descarte del código vencido, mensaje de expiración y generación automática de un nuevo QR.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-37</td><td>Vincular cuenta de WhatsApp Business desde el dispositivo móvil</td><td>S1-T15.4</td><td>Revisión de vinculación de WhatsApp</td><td>Evidencias de autorización por enlace, conexión por QR y recuperación del código expirado.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-38</td><td>Consultar estado de vinculación del chatbot</td><td>S1-T16.1</td><td>Indicador de estado del chatbot</td><td>Presentación de estado activo o desconectado y del número vinculado cuando corresponde.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-38</td><td>Consultar estado de vinculación del chatbot</td><td>S1-T16.2</td><td>Consulta de sesión y revinculación</td><td>Lectura del estado de conexión y habilitación de volver a vincular ante sesión expirada o cierre externo.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-38</td><td>Consultar estado de vinculación del chatbot</td><td>S1-T16.3</td><td>Revisión del estado de conexión</td><td>Evidencias de cuenta activa y de sesión desconectada con opción de revinculación.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-39</td><td>Visualizar conversaciones de clientes en la aplicación móvil</td><td>S1-T17.1</td><td>Listado móvil de conversaciones</td><td>Conversaciones ordenadas de la más reciente a la más antigua con el último mensaje disponible.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-39</td><td>Visualizar conversaciones de clientes en la aplicación móvil</td><td>S1-T17.2</td><td>Consulta de conversaciones y estado vacío</td><td>Carga de conversaciones de la cuenta vinculada y mensaje cuando todavía no existen conversaciones.</td><td>3</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-39</td><td>Visualizar conversaciones de clientes en la aplicación móvil</td><td>S1-T17.3</td><td>Revisión del listado de conversaciones</td><td>Evidencias del orden y último mensaje, y del estado sin actividad de clientes.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-40</td><td>Responder mensajes de clientes desde la aplicación móvil</td><td>S1-T18.1</td><td>Compositor de respuesta</td><td>Campo de mensaje y acción de envío en la conversación activa seleccionada.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-40</td><td>Responder mensajes de clientes desde la aplicación móvil</td><td>S1-T18.2</td><td>Envío y registro en el hilo</td><td>Bloqueo de mensajes vacíos, envío mediante WhatsApp y registro del mensaje enviado en la conversación.</td><td>3</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-40</td><td>Responder mensajes de clientes desde la aplicación móvil</td><td>S1-T18.3</td><td>Revisión de respuestas a clientes</td><td>Evidencias de entrega y registro de respuesta, y de intento de envío sin contenido.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-46</td><td>Validar comprobante de pago desde la aplicación móvil</td><td>S1-T19.1</td><td>Vista de comprobante y pedido</td><td>Presentación del comprobante reportado por el cliente, monto y detalles del pedido asociado.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-46</td><td>Validar comprobante de pago desde la aplicación móvil</td><td>S1-T19.2</td><td>Aprobación manual del pago</td><td>Registro de la aprobación con marca de tiempo y continuidad del flujo de confirmación del pedido.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-46</td><td>Validar comprobante de pago desde la aplicación móvil</td><td>S1-T19.3</td><td>Rechazo y notificación del motivo</td><td>Captura del motivo, registro del rechazo y coordinación con el bot para notificar al cliente los siguientes pasos.</td><td>2</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-46</td><td>Validar comprobante de pago desde la aplicación móvil</td><td>S1-T19.4</td><td>Revisión de validación de comprobantes</td><td>Evidencias de consulta, aprobación con fecha y hora, y rechazo con motivo y notificación.</td><td>1</td><td>Elynor Palma</td><td>Done</td></tr>
<tr><td>US-15</td><td>Seleccionar plan de suscripción</td><td>S1-T20.1</td><td>Selector del Plan Control</td><td>Presentación del plan y señal visual de la opción elegida con acción de continuar.</td><td>2</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-15</td><td>Seleccionar plan de suscripción</td><td>S1-T20.2</td><td>Selección y bloqueo sin plan</td><td>Registro del plan seleccionado y bloqueo del avance con mensaje cuando no existe selección.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-15</td><td>Seleccionar plan de suscripción</td><td>S1-T20.3</td><td>Revisión de selección del plan</td><td>Evidencias de selección del Plan Control y del intento de continuar sin plan.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-16</td><td>Iniciar proceso de suscripción</td><td>S1-T21.1</td><td>Entrada al proceso de suscripción</td><td>Acción de continuar desde el plan seleccionado hacia el recorrido de contratación.</td><td>2</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-16</td><td>Iniciar proceso de suscripción</td><td>S1-T21.2</td><td>Inicio y navegación a facturación</td><td>Registro del inicio con Plan Control y acceso a facturación; bloqueo cuando no se seleccionó un plan.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-16</td><td>Iniciar proceso de suscripción</td><td>S1-T21.3</td><td>Revisión del inicio de suscripción</td><td>Evidencias de continuidad con plan seleccionado y del mensaje al intentar iniciar sin selección.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-17</td><td>Registrar datos de facturación</td><td>S1-T22.1</td><td>Formulario de datos de facturación</td><td>Campos de facturación y acción Continuar al pago con mensajes asociados a los campos inválidos.</td><td>2</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-17</td><td>Registrar datos de facturación</td><td>S1-T22.2</td><td>Validación y registro de facturación</td><td>Persistencia de información válida y acceso al resumen previo al cobro; bloqueo de datos inválidos.</td><td>3</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-17</td><td>Registrar datos de facturación</td><td>S1-T22.3</td><td>Revisión de datos de facturación</td><td>Evidencias de registro válido y de información inválida que impide continuar al pago.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-18</td><td>Procesar cobro de suscripción</td><td>S1-T23.1</td><td>Resumen y acción de pago</td><td>Resumen previo al cobro y acción Pagar y activar suscripción después del registro de facturación.</td><td>3</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-18</td><td>Procesar cobro de suscripción</td><td>S1-T23.2</td><td>Cobro y resultado de activación</td><td>Integración con el servicio de cobro; registro del pago aprobado y bloqueo de activación ante rechazo o datos inválidos.</td><td>3</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-18</td><td>Procesar cobro de suscripción</td><td>S1-T23.3</td><td>Revisión del cobro de suscripción</td><td>Evidencias de cobro aprobado y de error con motivo visible dentro de la misma vista.</td><td>2</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-20</td><td>Visualizar panel de suscripción</td><td>S1-T24.1</td><td>Panel móvil de suscripción</td><td>Datos generales del plan actual y acciones relacionadas con su gestión.</td><td>2</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-20</td><td>Visualizar panel de suscripción</td><td>S1-T24.2</td><td>Consulta de plan y alternativa Free</td><td>Carga del plan vigente; presentación del Plan Free por defecto y acceso a actualizar al Plan Control.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-20</td><td>Visualizar panel de suscripción</td><td>S1-T24.3</td><td>Revisión del panel de suscripción</td><td>Evidencias del plan actual y de la vista del usuario con Plan Free.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-21</td><td>Consultar estado de suscripción</td><td>S1-T25.1</td><td>Etiqueta de estado de suscripción</td><td>Representación del estado real de la suscripción en su resumen móvil.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-21</td><td>Consultar estado de suscripción</td><td>S1-T25.2</td><td>Correspondencia de estados del plan</td><td>Consulta y mapeo de Activa, cancelada, cancelación programada y Plan Free sin presentar estados incorrectos.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-21</td><td>Consultar estado de suscripción</td><td>S1-T25.3</td><td>Revisión de estados de suscripción</td><td>Evidencias de suscripción vigente y de cada estado no activo previsto por la HU.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-22</td><td>Renovar suscripción</td><td>S1-T26.1</td><td>Acción y confirmación de renovación</td><td>Acceso a Renovar suscripción y confirmación de la operación desde el resumen.</td><td>2</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-22</td><td>Renovar suscripción</td><td>S1-T26.2</td><td>Renovación y elegibilidad del plan</td><td>Registro y actualización del vencimiento; bloqueo para Plan Free o suscripción no renovable con mensaje de contratar o reactivar.</td><td>3</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-22</td><td>Renovar suscripción</td><td>S1-T26.3</td><td>Revisión de renovación de suscripción</td><td>Evidencias de renovación válida con nueva fecha y de renovación no permitida.</td><td>1</td><td>Enrique Villon</td><td>Done</td></tr>
<tr><td>US-28</td><td>Buscar productos en el inventario y validar su tipo de medida</td><td>S1-T27.1</td><td>Buscador con autocompletado</td><td>Sugerencias de productos en tiempo real y mensaje Producto no encontrado cuando no existen coincidencias.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-28</td><td>Buscar productos en el inventario y validar su tipo de medida</td><td>S1-T27.2</td><td>Selección por tipo de medida</td><td>Cierre del buscador y apertura de Registrar Peso para Weight Product o Registrar Cantidad para Unit Product.</td><td>3</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-28</td><td>Buscar productos en el inventario y validar su tipo de medida</td><td>S1-T27.3</td><td>Revisión de búsqueda para ventas</td><td>Evidencias de producto por peso, producto unitario y búsqueda sin coincidencias.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-29</td><td>Registrar la cantidad de unidades en el Ticket de Venta</td><td>S1-T28.1</td><td>Diálogo Registrar Cantidad</td><td>Nombre del producto, stock disponible, teclado numérico y acción Confirmar cantidad para unidades enteras.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-29</td><td>Registrar la cantidad de unidades en el Ticket de Venta</td><td>S1-T28.2</td><td>Validación de stock y alta en ticket</td><td>Cálculo del subtotal y adición del ítem; bloqueo por stock insuficiente manteniendo el diálogo abierto para corregir.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-29</td><td>Registrar la cantidad de unidades en el Ticket de Venta</td><td>S1-T28.3</td><td>Revisión de cantidades unitarias</td><td>Evidencias de cantidad válida con subtotal y de cantidad superior al stock sin adición al ticket.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-31</td><td>Gestionar el desglose y cálculo del Ticket de Venta</td><td>S1-T29.1</td><td>Desglose del Ticket de Venta</td><td>Lista de productos, cantidades o pesos, subtotales y monto total acumulado.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-31</td><td>Gestionar el desglose y cálculo del Ticket de Venta</td><td>S1-T29.2</td><td>Cálculo y eliminación de ítems</td><td>Subtotal por precio y cantidad o peso; eliminación inmediata con recálculo del total y conteo de ítems sin confirmación adicional.</td><td>3</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-31</td><td>Gestionar el desglose y cálculo del Ticket de Venta</td><td>S1-T29.3</td><td>Revisión de cálculos del ticket</td><td>Evidencias de subtotales y total, y de eliminación de un producto con recálculo del detalle.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-32</td><td>Seleccionar el método de pago para la transacción</td><td>S1-T30.1</td><td>Selector de método de pago</td><td>Opciones Efectivo y canal digital que agrupa Tarjeta, Yape y Plin para el ticket.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-32</td><td>Seleccionar el método de pago para la transacción</td><td>S1-T30.2</td><td>Registro del canal y validación</td><td>Conservación del medio elegido para la caja; bloqueo de finalización sin método con mensaje visible durante 3 segundos.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-32</td><td>Seleccionar el método de pago para la transacción</td><td>S1-T30.3</td><td>Revisión de métodos de pago</td><td>Evidencias de selección de los canales y del intento de finalizar sin método de pago.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-33</td><td>Finalizar la venta y emitir el comprobante de pago</td><td>S1-T31.1</td><td>Finalización y comprobante de venta</td><td>Acción Finalizar Venta y presentación del resultado y comprobante de la transacción.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-33</td><td>Finalizar la venta y emitir el comprobante de pago</td><td>S1-T31.2</td><td>Registro de venta y actualización de caja</td><td>Integración con /api/v1/sales y /api/v1/cash-registers; suma al canal elegido, bloqueo de ticket vacío y limpieza tras éxito.</td><td>3</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-33</td><td>Finalizar la venta y emitir el comprobante de pago</td><td>S1-T31.3</td><td>Revisión del cierre de venta</td><td>Evidencias del registro y caja, diálogo Venta Exitosa con cierre automático a los 2 segundos o manual, y mensaje de ticket vacío durante 3 segundos.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-36</td><td>Monitorear el Resumen de Caja en tiempo real dentro del panel de ventas</td><td>S1-T32.1</td><td>Resumen de Caja en Ventas</td><td>Valores de Efectivo, canal digital Tarjeta / Yape / Plin y Total del día en el panel de ventas.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-36</td><td>Monitorear el Resumen de Caja en tiempo real dentro del panel de ventas</td><td>S1-T32.2</td><td>Carga y actualización de saldos diarios</td><td>Consulta de /api/v1/cash-registers al ingresar o regresar a Ventas y actualización automática tras cada transacción.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-36</td><td>Monitorear el Resumen de Caja en tiempo real dentro del panel de ventas</td><td>S1-T32.3</td><td>Revisión de persistencia de caja</td><td>Evidencias de ventas sucesivas y de conservación de saldos al navegar entre secciones.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-97</td><td>Consultar el historial de ventas del día</td><td>S1-T33.1</td><td>Historial diario y selector de fecha</td><td>Transacciones de la más reciente a la más antigua con hora, método de pago, cantidad de productos y total en la moneda configurada.</td><td>2</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-97</td><td>Consultar el historial de ventas del día</td><td>S1-T33.2</td><td>Consulta por día de negocio</td><td>Consulta de /api/v1/sales por fecha y actualización al seleccionar otro día; estados Cargando ventas y No hay ventas registradas para este día.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-97</td><td>Consultar el historial de ventas del día</td><td>S1-T33.3</td><td>Revisión del historial de ventas</td><td>Evidencias del día con ventas, cambio de fecha y día sin registros con transición desde el estado de carga.</td><td>1</td><td>Anderson Gonza</td><td>Done</td></tr>
<tr><td>US-53</td><td>Conocer propuesta de valor en landing page</td><td>S1-T34.1</td><td>Hero y beneficios clave</td><td>Headline principal, propuesta de valor y beneficios clave visibles al terminar de cargar la landing page.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-53</td><td>Conocer propuesta de valor en landing page</td><td>S1-T34.2</td><td>Sección de funcionalidades</td><td>Presentación de las características principales del producto al navegar a la categoría de funcionalidades.</td><td>3</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-53</td><td>Conocer propuesta de valor en landing page</td><td>S1-T34.3</td><td>Revisión de la propuesta de valor</td><td>Evidencias de la carga del Hero y de la navegación a la categoría de funcionalidades.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-84</td><td>Visualizar la propuesta de valor</td><td>S1-T35.1</td><td>Mensaje del Hero</td><td>Mensaje «Controla inventario, pedidos y cobros de tu negocio» junto con la acción principal del Hero.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-84</td><td>Visualizar la propuesta de valor</td><td>S1-T35.2</td><td>Renderizado en la URL principal</td><td>Carga completa del Hero al acceder a la URL principal desde escritorio y dispositivos móviles.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-84</td><td>Visualizar la propuesta de valor</td><td>S1-T35.3</td><td>Revisión del Hero</td><td>Evidencias del mensaje principal y de la acción disponible al terminar el renderizado.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-85</td><td>Explorar las funciones principales</td><td>S1-T36.1</td><td>Tarjetas de los cuatro pilares</td><td>Iconos y descripciones de Inventario, Finanzas, Chatbot y Balanza IoT.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-85</td><td>Explorar las funciones principales</td><td>S1-T36.2</td><td>Navegación a la sección de funciones</td><td>Enlace del menú y desplazamiento hacia la sección de funciones de la landing page.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-85</td><td>Explorar las funciones principales</td><td>S1-T36.3</td><td>Revisión de funciones</td><td>Evidencias de los cuatro pilares con su icono y descripción.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-86</td><td>Revisar los planes de suscripción</td><td>S1-T37.1</td><td>Tabla comparativa de planes</td><td>Costo mensual y funcionalidades incluidas en el Plan Free y el Plan Control.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-86</td><td>Revisar los planes de suscripción</td><td>S1-T37.2</td><td>Consistencia con Subscription</td><td>Alineación de precios y beneficios con los planes ofrecidos en la aplicación móvil.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-86</td><td>Revisar los planes de suscripción</td><td>S1-T37.3</td><td>Revisión de planes</td><td>Evidencias de la tabla comparativa con ambos niveles de suscripción.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-87</td><td>Consultar las preguntas frecuentes</td><td>S1-T38.1</td><td>Acordeón de preguntas frecuentes</td><td>Preguntas sobre la balanza IoT y el chatbot con su respuesta desplegable.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-87</td><td>Consultar las preguntas frecuentes</td><td>S1-T38.2</td><td>Comportamiento de expansión</td><td>Expansión de la pregunta seleccionada y cierre de las demás preguntas abiertas.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-87</td><td>Consultar las preguntas frecuentes</td><td>S1-T38.3</td><td>Revisión del FAQ</td><td>Evidencias de la apertura de una respuesta y del cierre de las demás.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-88</td><td>Acceder a la aplicación móvil desde la landing page</td><td>S1-T39.1</td><td>Botón Ingresar</td><td>Acción «Ingresar» visible en la navegación de la landing page.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-88</td><td>Acceder a la aplicación móvil desde la landing page</td><td>S1-T39.2</td><td>Enlace profundo y alternativa de descarga</td><td>Apertura de la aplicación mediante enlace profundo y opciones de descarga cuando no está instalada.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-88</td><td>Acceder a la aplicación móvil desde la landing page</td><td>S1-T39.3</td><td>Revisión del acceso a la aplicación</td><td>Evidencias de los escenarios con la aplicación instalada y sin instalar.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-89</td><td>Descargar la aplicación mediante el botón de acción principal</td><td>S1-T40.1</td><td>Botón Empezar gratis</td><td>Llamado a la acción principal del Hero orientado a la descarga de la aplicación.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-89</td><td>Descargar la aplicación mediante el botón de acción principal</td><td>S1-T40.2</td><td>Enlace según el dispositivo</td><td>Enlace de descarga compatible con el sistema operativo y apertura del registro si la aplicación está instalada.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-89</td><td>Descargar la aplicación mediante el botón de acción principal</td><td>S1-T40.3</td><td>Revisión del llamado a la acción</td><td>Evidencias de la descarga sugerida y de la apertura del registro en la aplicación.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-94</td><td>Desplegar la Landing Page en GitHub Pages</td><td>S1-T41.1</td><td>Build de producción</td><td>Generación de los artefactos optimizados de la landing page sin errores.</td><td>2</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-94</td><td>Desplegar la Landing Page en GitHub Pages</td><td>S1-T41.2</td><td>Despliegue en GitHub Pages</td><td>Publicación del build en GitHub Pages y verificación de la URL pública.</td><td>3</td><td>Lionel Chavez</td><td>Done</td></tr>
<tr><td>US-94</td><td>Desplegar la Landing Page en GitHub Pages</td><td>S1-T41.3</td><td>Revisión del despliegue</td><td>Evidencias de la URL publicada y del procedimiento de reversión ante un despliegue fallido.</td><td>1</td><td>Lionel Chavez</td><td>Done</td></tr>
  </tbody>
</table>

<!-- pdf:only
\endgroup
-->

**Detalle de las estimaciones:** los **127 Work-items** suman **196 horas propuestas**. El desglose conserva el total propuesto previamente para cada HU y distribuye ese esfuerzo entre sus subtareas. Estas horas sirven como base para el refinamiento y la revisión de capacidad del equipo; no acreditan tiempo invertido ni reemplazan los 97 story points de las HUs seleccionadas. Los nombres abreviados de la columna Assigned To corresponden a los integrantes identificados en la sección 4.2.1.2.

**Distribución de Work-items por responsable**

|  Responsable   |     Bounded Context / aspecto      |  HUs   | Work-items | Horas propuestas |
| :------------: | :--------------------------------: | :----: | :--------: | :--------------: |
| Lionel Chavez  | Landing Page, Profile y navegación |   14   |     44     |        57        |
|  Victor Laura  |             Inventory              |   8    |     24     |        40        |
|  Elynor Palma  |              Chatbot               |   5    |     17     |        30        |
| Enrique Villon |            Subscription            |   7    |     21     |        35        |
| Anderson Gonza |               Sales                |   7    |     21     |        34        |
|   **Total**    |         **Seis aspectos**          | **41** |  **127**   |     **196**      |

**Trabajo transversal del Sprint 1**

| Work-item |                                  Entregable                                  |                     Responsable                     |                                 Status                                 |
| :-------: | :--------------------------------------------------------------------------: | :-------------------------------------------------: | :--------------------------------------------------------------------: |
|  S1-X01   |       Repositorios de landing y backend reutilizados bajo Lernen Labs        |           Lionel, con revisión del equipo           |                                  Done                                  |
|  S1-X02   |           Lineamientos de estilo móvil y referencia común en Figma           |      Lionel y Elynor, con revisión del equipo       |                                  Done                                  |
|  S1-X03   |           Wireframes, mock-ups, wireflows y user flows de Profile            |                       Lionel                        |                                  Done                                  |
|  S1-X04   |   Integración de los contextos con IAM, navegación y contratos compartidos   | Cada responsable de BC y Lionel en la consolidación |                                  Done                                  |
|  S1-X05   | Evidencias de ejecución, servicios y despliegue para la meta backend del TB1 |               Cada responsable de BC                |                                  Done                                  |
|  S1-X06   |       Registro de Versiones, Student Outcome e integración del informe       |                       Lionel                        |                                  Done                                  |

En Profile y navegación, el estado **Done** se sustenta en la integración registrada en el frontend, incluida la [implementación de pantallas, preferencias, notificaciones y navegación](https://github.com/LernenLabs/adm-entreprenly-frontend/commit/9e25a06) y la [incorporación de Reddit Sans](https://github.com/LernenLabs/adm-entreprenly-frontend/commit/3bef09c). La evidencia de los demás Bounded Contexts se presenta en las secciones 4.2.1.4 a 4.2.1.9. Las tareas S1-X01 a S1-X06 son actividades de soporte y consolidación; no incorporan nuevas HUs ni duplican las estimaciones del Product Backlog.

**Trazabilidad de Profile:** los diseños se consultan en el [archivo de Entreprenly en Figma](https://www.figma.com/design/aZv1YLCkMN17TLsgGsDJdR/Entreprenly?node-id=0-1&t=AdJBMXva6dlVX206-1) (ver Anexo G), donde los wireflows y los user flows se encuentran separados por HU. La implementación de US-67 se revisa con cada preferencia y US-68 con la configuración de avisos y el permiso del sistema.

#### 4.2.1.4. Development Evidence for Sprint Review

Evidencias del Sprint 1 para Inventory BC. El diseño (wireframes, mockups y wireflows) ya está documentado en 3.1.4; aquí solo se mapea cada historia a pantallas, flujos y servicios.

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;">
    <th>Historia</th><th>Pantallas y flujos (ver 3.1.4)</th><th>Evidencia de avance</th>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-01 Agregar productos</td><td>Agregar con validación de obligatorios y toast de registro.</td><td>Endpoints <code>POST /api/v1/inventory/unit-products</code> y <code>weight-products</code>.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-05 Editar productos</td><td>Detalle con precio, stock y lotes asociados hacia editar.</td><td><code>PUT /api/v1/inventory/unit-products/{id}</code> con invariantes de catálogo.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-07 Visualizar detalles de producto</td><td>Detalle con alerta de stock bajo y lotes activo/agotado.</td><td><code>GET /api/v1/inventory/unit-products/{id}</code> con lotes ordenados por vencimiento.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-08 Buscar productos</td><td>Búsqueda en tiempo real y estado sin resultados con opción de agregar.</td><td>Consulta filtrada por propietario y texto.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-03 Agregar lotes</td><td>Crear lote con producto, número, cantidad, ingreso y vencimiento sin fechas pasadas.</td><td><code>POST /api/v1/inventory/unit-lots</code> y <code>weight-lots</code>.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-06 Visualizar detalles de lotes</td><td>Detalle con estado, fechas y cantidades actual/inicial.</td><td><code>GET /api/v1/inventory/lots</code> y por id.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-11 Detectar stock agotado</td><td>Aviso de agotado que retira el producto de la oferta del chatbot.</td><td><code>GET /api/v1/inventory/stock-alerts</code> con severidad crítica.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-13 Dashboard móvil de lotes</td><td>Contadores Activos, Por vencer y Vencidos con banners amarillo/rojo.</td><td>Panel alimentado por alertas y lotes próximos a vencer.</td>
  </tr>
</table>

Evidencias del Sprint 1 para Sales BC. El diseño móvil se presenta en 3.1.4; el siguiente cuadro relaciona las historias con los contratos del backend documentados para la revisión:

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;">
    <th>Historia</th><th>Pantallas y flujos (ver 3.1.4)</th><th>Evidencia de avance</th>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-28 Buscar productos por medida</td><td>Buscador con autocompletado y selección de flujo según tipo (Unit / Weight).</td><td>Integración con catálogo de inventario y definición de payload de venta.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-29 Registrar cantidad en ticket</td><td>Diálogo Registrar Cantidad con teclado numérico y validación de stock disponible.</td><td>Verificación de stock y cálculo de subtotales en estructura de ítems de venta.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-31 Desglose y cálculo del ticket</td><td>Desglose de ítems, cantidades, subtotales, botón de eliminación y cálculo reactivo del total.</td><td>Modelo de datos de transacción con cálculo de totales en backend.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-32 Seleccionar método de pago</td><td>Selector entre Efectivo y canal Digital (Yape / Plin / Tarjeta) con validación obligatoria.</td><td>Atributo de canal de pago registrado en el esquema de persistencia de ventas.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-33 Finalizar venta y comprobante</td><td>Acción Finalizar Venta, emisión de comprobante y diálogo de confirmación de transacción.</td><td>Endpoint <code>POST /api/v1/sales</code> desplegado y verificado en Swagger.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-36 Monitorear Resumen de Caja</td><td>Panel de ventas con tarjetas de Efectivo, canal Digital y Total acumulado del día.</td><td>Cálculo y persistencia de totales por canal asociados a transacciones del día.</td>
  </tr>
  <tr>
    <td style="vertical-align:middle; text-align:center;">US-97 Consultar historial de ventas</td><td>Listado cronológico de transacciones del día con selector de fecha y estado de carga.</td><td>Endpoints <code>GET /api/v1/sales</code> y <code>GET /api/v1/sales/{saleId}</code> desplegados y verificados.</td>
  </tr>
</table>

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

La evidencia de la suite se relaciona con los archivos de pruebas existentes en los repositorios [backend](https://github.com/LernenLabs/adm-entreprenly-backend) y [Android](https://github.com/LernenLabs/adm-entreprenly-frontend). El backend utiliza JUnit y AssertJ; Android incluye JUnit y dependencias de Compose UI Test y AndroidX Test.

| Componente | Archivos de evidencia | Casos incluidos |
| :---: | :---: | :---: |
| Backend — Chatbot | `ChatbotConversationServiceImplTest.java` | Mensaje entrante, persistencia de conversación y respuesta, reutilización del chat, productos del catálogo, dirección de entrega y recepción de comprobante |
| Backend — Chatbot | `ChatMessageCommandServiceImplTest.java`, `ChatOrderCommandServiceImplTest.java`, `ChatOrderTest.java` | Servicios de mensajes, comandos y estados del pedido |
| Backend — respuestas | `RuleBasedChatbotResponderTest.java`, `RuleBasedProductReplyComposerTest.java` | Respuestas del chatbot y composición de información de productos |
| Backend — Subscription | `SubscriptionTests.java`, `FakePaymentGatewayTests.java` | Estados de suscripción y aprobación o rechazo mediante la pasarela simulada |
| Android — Inventory | `InventoryRulesTest.kt` | Stock por unidad y peso, estados y orden de lotes, búsqueda con tildes y validaciones de productos y fechas |
| Android — Inventory | `InventoryAssemblersTest.kt`, `ProductCommandServiceTest.kt` | Transformación de recursos y comandos de productos |
| Android — Subscription | `SubscriptionRulesTest.kt`, `SubscriptionRepositoryTest.kt`, `SubscriptionFlowTest.kt` | Facturación, vigencia del plan, validación y enmascaramiento de tarjeta, repositorio y recorrido instrumentado |

En backend, los archivos se encuentran bajo `src/test/java/online/entreprenly/platform/`; en Android, bajo `app/src/test/java/online/entreprenly/entreprenlyapp/` y `app/src/androidTest/java/online/entreprenly/entreprenlyapp/`. Las pruebas de Chatbot utilizan repositorios en memoria y un servicio de mensajería que registra los envíos, por lo que no requieren una sesión real de WhatsApp.

Para reproducir la suite, el backend dispone de `mvn test`; Android, de `./gradlew testDebugUnitTest` y `./gradlew connectedDebugAndroidTest` con dispositivo o emulador. Este registro identifica los casos presentes en el código; no incorpora un resultado de ejecución ni un porcentaje de cobertura. Las entrevistas y capturas de 4.3 documentan la validación de la experiencia de uso.

#### 4.2.1.6. Execution Evidence for Sprint Review

- **Inventory BC:**
  - US-01 y US-05: agregar con obligatorios y editar precargado con guardado y toast.
  - US-07 y US-08: detalle con alerta y búsqueda con 2 resultados o estado vacío para agregar.
  - US-03 y US-06: crear lote sin fechas pasadas y detalle con cantidades y fechas.
  - US-11 y US-13: agotado con aviso y retiro de oferta más dashboard con contadores y banners.
- **Sales BC:**
  - US-28, US-29 y US-31: validación de estructura de ítems, cantidades y cálculo de subtotales.
  - US-32 y US-33: registro de transacción de venta exitosa mediante `POST /api/v1/sales` con método de pago seleccionado.
  - US-36 y US-97: consulta de listado de ventas del día e inspección de detalle por identificador mediante `GET /api/v1/sales`.

Ver diseño en 3.1.4; servicios en 4.2.1.7 y despliegue en 4.2.1.8.

Para **Profile**, las capturas de Preferencias y Notificaciones de 3.1.4.3 y 4.3.3 muestran la configuración personal; el código del frontend y la selección US-62, US-63, US-67 y US-68 se relacionan con el backlog del sprint. **Subscription** se representa mediante las pantallas de planes y cobro y las pruebas de reglas y recorrido de 4.2.1.5.

Para **Chatbot y WhatsApp Bridge**, el registro de 4.3.2 contiene dos entrevistas a clientes finales que recorren la consulta de productos, creación del pedido, envío del comprobante y recepción de la confirmación. La entrevista de Sofía identifica expresamente el pago como una simulación. Estas grabaciones constituyen evidencia del recorrido evaluado; los contratos del bridge y del backend se detallan a continuación.

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

Documentación OpenAPI verificada del backend en avance:

- Swagger UI: `https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html`.
- OpenAPI JSON: `https://adm-entreprenly-backend.onrender.com/v3/api-docs`.
- Base local: `http://localhost:8092/swagger-ui.html` con API bajo `/api/v1`.

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse: collapse;">
  <tr style="background-color:#2c3e50; color:white;">
    <th>Grupo</th><th>Endpoints</th>
  </tr>
  <tr><td style="vertical-align:middle; text-align:center;">Inventory</td><td><code>GET/POST /api/v1/inventory/unit-products</code>, <code>weight-products</code>, <code>unit-lots</code>, <code>lots</code>, <code>stock-alerts</code>.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Sales</td><td><code>GET /api/v1/sales</code> (List sales), <code>POST /api/v1/sales</code> (Register a sale), <code>GET /api/v1/sales/{saleId}</code> (Get sale by ID).</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Chatbot / WhatsApp Bridge</td><td style="text-align:center;"><code>GET /api/v1/chatbot/whatsapp/bridge/qr</code>, <code>POST /api/v1/chatbot/whatsapp/bridge/qr</code>, <code>POST /api/v1/chatbot/whatsapp/bridge/status</code>, <code>POST /api/v1/chatbot/whatsapp/webhook</code> y <code>POST /api/v1/chatbot/whatsapp/webhook/receipt</code>.</td></tr>
  <tr><td style="vertical-align:middle; text-align:center;">Transversales</td><td>Auth, suscripción, perfil y chatbot según avance del backend.</td></tr>
</table>

- El avance incluye contextos `inventory` (productos y lotes por unidad/peso con alertas) y base para `iam, sales, subscription, profile, chatbot`.
- Abrir Swagger en nube antes de la demo por el retardo del primer arranque en plan gratuito.

<p align="center">
  <img src="images/capitulo4/services-swagger-home.png" alt="Swagger home" width="800"/>
</p>

**Figura 4.3:** Swagger UI con grupos de endpoints, incluyendo Inventory.

<p align="center">
  <img src="images/capitulo4/services-inventory-endpoint.png" alt="Endpoints Inventory" width="800"/>
</p>

**Figura 4.4:** Endpoints Inventory Lots y Unit Lots con operaciones GET, POST, PUT y DELETE.

<p align="center">
  <img src="images/capitulo4/services-sales-endpoints.png" alt="Endpoints Sales" width="800"/>
</p>

**Figura 4.5:** Endpoints Sales en Swagger UI con operaciones GET y POST para listar, registrar y consultar ventas.

<p align="center">
  <img src="images/capitulo4/services-openapi-json.png" alt="OpenAPI JSON" width="800"/>
</p>

**Figura 4.6:** OpenAPI JSON con versión 3.1.0, servidores local y desplegado, y tags de Inventory.

**Contratos de integración con WhatsApp Bridge**

Los controladores `ChatbotBridgeController` y `ChatbotWebhookController` del backend y el [archivo index.js del bridge](https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge/blob/main/index.js) definen el intercambio entre componentes.

| Emisor → receptor | Operación | Datos y respuesta |
| :---: | :---: | :---: |
| Android → backend | `GET /api/v1/chatbot/whatsapp/bridge/qr` | Sesión autenticada del comerciante; consulta del QR y estado de vinculación |
| Backend → bridge | `GET /qr?email=…&sellerId=…` | Solicitud de sesión por propietario; respuesta con `qr` y `connected` |
| Bridge → backend | `POST /api/v1/chatbot/whatsapp/bridge/qr` y `/status` | QR o estado con `ownerEmail`; las operaciones requieren `X-Bridge-Token` y verifican el acceso del propietario a Chatbot |
| Bridge → backend | `POST /api/v1/chatbot/whatsapp/webhook` | `fromPhone`, `clientName`, `content`, `ownerEmail`; respuesta del bot que el bridge entrega al chat |
| Bridge → backend | `POST /api/v1/chatbot/whatsapp/webhook/receipt` | `fromPhone`, `ownerEmail`, `image` como data URI; asociación del comprobante al pedido |
| Backend → bridge | `POST /send` | `email`, `phone`, `content` y `X-Bridge-Token`; respuesta exitosa con `ok`, o error por token, datos o sesión no vinculada |
| Operador → bridge | `GET /health` | Consulta de disponibilidad y estado de las sesiones |

Los datos del pedido, el stock, la venta y la decisión sobre el pago permanecen en el backend. El bridge conserva la sesión y entrega mensajes. En el flujo entrante, devuelve al cliente la respuesta obtenida del webhook; el backend utiliza `/send` para envíos posteriores, evitando duplicar la respuesta automática.

**Límite de integración identificado:** el backend incluye la desconexión mediante `DELETE /api/v1/chatbot/whatsapp/bridge/session` y una llamada a `POST /disconnect` del bridge. La versión revisada de `index.js` no define esa ruta. El borrado de estado del backend no demuestra el cierre de la sesión real de WhatsApp; esta operación requiere alinear ambos contratos.

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

Despliegues reutilizados y verificados:

- Backend: `https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html` responde con la documentación de servicios.
- Landing: `https://lernenlabs.github.io/adm-entreprenly-landing/` responde con el recorrido Hero, Problema, Features, How it works, Beneficios, Comparativa, Planes, FAQ y Footer.
- WhatsApp Bridge: el repositorio incluye el despliegue con Docker Compose, Chromium, volumen de sesiones y túnel hacia el backend, descrito en 4.1.4. Su disponibilidad se consulta mediante `/health` en la URL configurada para la demostración.
- Flujo: servicio Docker en Render con variables de 4.1.4; abrir primero Swagger en nube y luego validar endpoints de Inventory del Sprint 1.

<p align="center">
  <img src="images/capitulo4/deploy-render-dashboard.png" alt="Dashboard Render" width="800"/>
</p>

**Figura 4.7:** Dashboard del servicio en Render como evidencia de despliegue.

<p align="center">
  <img src="images/capitulo4/deploy-swagger-render.png" alt="Swagger en Render" width="800"/>
</p>

**Figura 4.8:** Swagger respondiendo en la URL de Render como prueba de despliegue funcionando.

<p align="center">
  <img src="images/capitulo4/deploy-landing.png" alt="Landing desplegada" width="800"/>
</p>

**Figura 4.9:** Landing desplegada con Hero y overview operativo.

Las capturas acreditan los entornos publicados que muestran. El repositorio y la guía del bridge documentan su configuración; esta versión del informe no contiene una captura de su anfitrión ni una URL de túnel fija. El alcance funcional desplegado se contrasta con las HUs de 4.2.1.3 y sus evidencias; la cantidad de repositorios o de endpoints no representa por sí sola el porcentaje de cumplimiento del backend.

#### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1, el equipo de **Lernen Labs** coordinó el desarrollo de Entreprenly mediante reuniones de seguimiento y control de versiones en GitHub, integrando aportes en la aplicación móvil, backend, landing page, WhatsApp Bridge y el presente informe. Se trabajó con ramas por funcionalidad integradas hacia `develop` tras revisión colaborativa.

A continuación, se presentan las métricas de **GitHub Insights** que evidencian la actividad, commits y contribuciones de los cinco integrantes durante el sprint:

<p align="center">
  <img src="images/readme/contribuciones_tb1_p1.png" alt="Actividad de commits del informe hasta el TB1" width="800"/>
</p>

<p align="center">
  <img src="images/readme/contribuciones_tb1_p2.png" alt="Contribuciones de los cinco integrantes al informe hasta el TB1" width="800"/>
</p>

Las capturas corresponden a las evidencias incluidas en Project Report Collaboration Insights. Presentan el historial acumulado del informe hasta el TB1, incluido el trabajo previo del AV1; no se interpretan como commits exclusivos del Sprint 1. La responsabilidad por contexto se identifica en 4.2.1.2 y la trazabilidad de las 41 HUs mediante sus 127 Work-items en 4.2.1.3. La colaboración sobre la integración de WhatsApp se consulta en el [historial del bridge](https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge/commits/main/).

### 4.2.2. Sprint 2

El Sprint 2 corresponde al avance AV2 de Entreprenly y se desarrolla del **26 de octubre al 9 de noviembre de 2026**. Su planificación se realizó el **miércoles 21 de octubre de 2026 a las 8:00 p. m. (America/Lima)**. El alcance conserva las **30 HUs y 73 story points** asignados al Sprint 2 en el Product Backlog de la sección 2.4.3 y en el tablero de Miro del Anexo J.

El incremento previsto amplía la gestión de cuenta, los indicadores de Inicio, las operaciones de inventario, el flujo de pedidos por WhatsApp, la gestión de suscripciones y las ventas por peso. La Landing Page y las capacidades del Sprint 1 se utilizan como base de integración. La existencia de código previo no acredita por sí sola la aceptación de una HU del Sprint 2.

**Corte de documentación: 1 de noviembre de 2026.** El sprint está en curso. Las secciones de desarrollo y pruebas identifican la base técnica disponible y los entregables pendientes para el Sprint Review; no constituyen un acta de cierre ni atribuyen al Sprint 2 resultados del TB1.

#### 4.2.2.1. Sprint Planning 2

La planificación parte del incremento presentado en el TB1, del Product Backlog y de las observaciones de validación de la sección 4.3. Se mantiene la organización por Bounded Context para integrar los nuevos recorridos con la sesión autenticada, los servicios y los componentes móviles existentes.

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse:collapse;">
  <tbody>
    <tr><th>Sprint #</th><td>Sprint 2</td></tr>
    <tr><th colspan="2">Sprint Planning Background</th></tr>
    <tr><th>Date</th><td>2026-10-21</td></tr>
    <tr><th>Time</th><td>8:00 p. m. (America/Lima)</td></tr>
    <tr><th>Location</th><td>Medio de reunión pendiente de confirmar.</td></tr>
    <tr><th>Prepared By</th><td>Chavez Carrasco, Lionel Abraham — consolidación del informe.</td></tr>
    <tr><th>Attendees (to planning meeting)</th><td>Asistencia pendiente de confirmar con el registro de la reunión.</td></tr>
    <tr><th>Sprint Period</th><td>Del 26 de octubre al 9 de noviembre de 2026.</td></tr>
    <tr><th>Sprint 2 – 1 Review Summary</th><td>El Sprint 1 documenta 41 HUs y 97 puntos, con recorridos de Profile, Inventory, Sales, Chatbot y Subscription y la Landing Page publicada. El Sprint 2 amplía ese alcance con las 30 HUs de la sección 4.2.2.3. Los archivos de pruebas existentes se conservan como base de regresión; sus resultados requieren un registro de ejecución.</td></tr>
    <tr><th>Sprint 2 – 1 Retrospective Summary</th><td>No se dispone de un acta específica de retrospectiva del Sprint 1. Como insumo se consideran las oportunidades de mejora de 4.3, especialmente la confirmación de acciones, la recuperación ante errores y la orientación en los flujos de WhatsApp. Su inclusión se limita a los criterios de las HUs seleccionadas.</td></tr>
    <tr><th colspan="2">Sprint Goal &amp; User Stories</th></tr>
    <tr><th>Sprint 2 Goal</th><td>Permitir que el comerciante amplíe el control de su negocio desde Android: actualizar datos de su cuenta, consultar indicadores de Inicio, mantener productos y lotes, atender consultas y pagos por WhatsApp, administrar su suscripción y completar ventas por peso. Se verificará mediante los criterios de aceptación de las 30 HUs, recorridos integrados con el backend y evidencias reproducibles de desarrollo y pruebas.</td></tr>
    <tr><th>Sum of Story Points</th><td>73 puntos planificados.</td></tr>
    <tr><th>Sprint 2 Velocity</th><td>Pendiente al cierre: suma de puntos de las HUs aceptadas que cumplan la Definition of Done. Los 73 puntos representan alcance planificado.</td></tr>
  </tbody>
</table>

**Dependencias e integración**

- Profile coordina con IAM el cambio de correo y contraseña; verificar teléfono requiere demostrar el mecanismo de envío y validación del código.
- Inicio consume los datos de Sales, Chatbot e Inventory para US-70, US-71 y US-72; cada contexto conserva la responsabilidad sobre sus datos.
- Inventory mantiene la coherencia del stock al editar o eliminar lotes y productos. US-14 requiere comprobar la entrega de notificaciones y el respeto de las preferencias configuradas en US-68.
- Chatbot consume disponibilidad del catálogo y coordina mensajes, confirmación del pedido, instrucciones de pago y recepción del comprobante. El descuento de stock y registro de la venta del flujo conversacional corresponden a las HUs asignadas al Sprint 3.
- Subscription integra activación, cancelación y métodos de pago con el estado del plan; una pasarela simulada se identifica expresamente como tal.
- Sales integra el peso, la cancelación del ticket, los ingresos por medio de pago y el detalle de ventas. La balanza de US-30 requiere evidencia del dispositivo y su calibración; el ingreso manual no acredita la integración IoT.
- US-93 coordina la persistencia JPA entre los líderes de los contextos, verificando que cada comerciante acceda únicamente a sus propios datos.

**Definition of Done**

Una HU se considera terminada cuando cumple sus criterios del capítulo II, tiene código integrado y revisado, presenta un recorrido consistente con el diseño móvil y adjunta evidencia de ejecución. Las pruebas registran versión del código, entorno, datos de entrada, resultado esperado y obtenido. Los errores de validación y recuperación se incluyen cuando correspondan. El cambio de estado a **Done** requiere esa evidencia; diseños, archivos de pruebas y contratos API aislados no bastan para acreditar el cierre.

#### 4.2.2.2. Aspect Leaders and Collaborators

La siguiente matriz mantiene el liderazgo por contexto documentado en el Sprint 1 como distribución de trabajo para AV2. **L** identifica al líder del aspecto y **C** a quienes colaboran en integración y revisión. La distribución no acredita asistencia a la reunión de planificación.

| Team Member (Last Name, First Name) | GitHub Username | Profile e Inicio | Inventory | Chatbot | Subscription | Sales |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Chavez Carrasco, Lionel Abraham | LioTG | L | C | C | C | C |
| Palma De Los Santos, Elynor Mikela | elynorpalma | C | C | L | C | C |
| Laura Acosta, Victor Jhosef | Zatrynox | C | L | C | C | C |
| Villon Amez, Enrique Manuel | enriquevillon25 | C | C | C | L | C |
| Gonza Morales, Anderson | Ander-U | C | C | C | C | L |

Lionel consolida los indicadores de Inicio con los responsables de sus fuentes y la documentación de estas secciones. Para US-93 se propone a Anderson como coordinador de la evidencia de persistencia, con la participación de los cinco líderes; esta asignación transversal queda sujeta a ratificación del equipo. Cada líder aporta los commits, capturas y resultados de pruebas correspondientes a sus HUs.

#### 4.2.2.3. Sprint Backlog 2

El backlog conserva los identificadores, títulos y estimaciones del Product Backlog. La captura existente del [tablero de Miro de Entreprenly](https://miro.com/app/board/uXjVEel-fbI=/), reproducida en el Anexo J, registra las historias en **To Do**. Ese es el estado de planificación disponible; el estado actual debe contrastarse con el seguimiento del sprint y las evidencias de cada líder.

<p align="center">
  <img src="images/capitulo2/sprint-backlog-2-miro.png" alt="Planificación del Sprint Backlog 2 en Miro con 30 HUs y 73 story points" width="800"/>
</p>

**Distribución del alcance**

| Aspecto | Responsable de referencia | HUs | Story points |
| :--- | :--- | :---: | :---: |
| Profile e Inicio | Lionel Chavez | 7 | 17 |
| Inventory | Victor Laura | 7 | 14 |
| Chatbot | Elynor Palma | 6 | 15 |
| Subscription | Enrique Villon | 5 | 13 |
| Sales | Anderson Gonza | 4 | 11 |
| Persistencia JPA transversal | Anderson Gonza y líderes de BC — coordinación propuesta | 1 | 3 |
| **Total** | **Equipo Lernen Labs** | **30** | **73** |

**User Stories y Work-items propuestos**

Para cada HU se proponen dos Work-items: **.1**, implementación e integración del recorrido; y **.2**, pruebas de aceptación y registro de evidencia. Los identificadores S2-T01.1 a S2-T30.2 permiten relacionar las 60 tareas con su historia. El desglose es una propuesta documental para trasladar al tablero; no implica que las tareas ya estén registradas o ejecutadas. No se asignan horas sin validación de capacidad del equipo. Los story points se contabilizan una sola vez por HU.

| HU | Título | SP | Assigned To | Work-item .1 — desarrollo | Work-item .2 — prueba y evidencia |
| :---: | :--- | :---: | :--- | :--- | :--- |
| US-02 | Editar lotes | 2 | Victor Laura | S2-T01.1: Integrar edición de cantidad y fechas del lote | S2-T01.2: Verificar validaciones, persistencia y stock resultante |
| US-04 | Eliminar lotes | 1 | Victor Laura | S2-T02.1: Integrar confirmación y eliminación del lote | S2-T02.2: Probar cancelación, eliminación y actualización del stock |
| US-95 | Buscar lotes | 2 | Victor Laura | S2-T03.1: Integrar búsqueda de lotes según sus criterios | S2-T03.2: Probar coincidencias y estado sin resultados |
| US-09 | Crear lotes | 3 | Victor Laura | S2-T04.1: Completar creación de lotes según el alcance diferencial de la HU | S2-T04.2: Verificar creación, fechas y cantidades frente a US-03 |
| US-90 | Eliminar productos | 1 | Victor Laura | S2-T05.1: Integrar confirmación y eliminación de productos | S2-T05.2: Comprobar restricciones, cancelación y catálogo actualizado |
| US-12 | Mostrar alertas de estado al visualizar detalles | 2 | Victor Laura | S2-T06.1: Mostrar alertas de estado en el detalle | S2-T06.2: Contrastar estado mostrado con stock y vencimiento |
| US-14 | Recibir notificación de caducidad de lote | 3 | Victor Laura | S2-T07.1: Integrar aviso de caducidad y preferencias de notificación | S2-T07.2: Probar permisos, preferencias y entrega en segundo plano |
| US-19 | Activar suscripción | 3 | Enrique Villon | S2-T08.1: Integrar activación y actualización del estado del plan | S2-T08.2: Probar aprobación, rechazo y persistencia del estado |
| US-23 | Solicitar cancelación de suscripción | 2 | Enrique Villon | S2-T09.1: Integrar solicitud y confirmación previa de cancelación | S2-T09.2: Probar confirmación y retorno sin cancelar |
| US-24 | Cancelar suscripción | 3 | Enrique Villon | S2-T10.1: Aplicar cancelación y reflejar el estado del plan | S2-T10.2: Verificar efecto y persistencia según los criterios de la HU |
| US-25 | Agregar método de pago de suscripción | 3 | Enrique Villon | S2-T11.1: Integrar formulario y registro del método de pago | S2-T11.2: Probar datos inválidos y registro con datos enmascarados |
| US-96 | Gestionar métodos de pago de suscripción | 2 | Enrique Villon | S2-T12.1: Integrar gestión de métodos de pago según la HU | S2-T12.2: Verificar cambios persistidos y errores de operación |
| US-30 | Capturar el peso mediante balanza IoT o ingreso manual | 5 | Anderson Gonza | S2-T13.1: Integrar captura de peso por balanza y entrada manual | S2-T13.2: Probar calibración, desconexión, unidad y cálculo del importe |
| US-34 | Cancelar venta en curso | 1 | Anderson Gonza | S2-T14.1: Integrar cancelación del ticket en curso | S2-T14.2: Verificar que cancelar no registre venta ni descuente stock |
| US-35 | Clasificar automáticamente los ingresos según el medio de pago | 3 | Anderson Gonza | S2-T15.1: Integrar clasificación de ingresos por medio de pago | S2-T15.2: Contrastar los acumulados con las ventas registradas |
| US-98 | Consultar el detalle de una venta registrada | 2 | Anderson Gonza | S2-T16.1: Integrar consulta y vista del detalle de venta | S2-T16.2: Contrastar ítems, importes, medio de pago y propietario |
| US-70 | Visualizar resumen de ventas del día | 2 | Lionel Chavez | S2-T17.1: Integrar resumen del día en Inicio con Sales | S2-T17.2: Contrastar montos y estados de carga, vacío y error |
| US-71 | Visualizar estado del chatbot en la pantalla de Inicio | 2 | Lionel Chavez | S2-T18.1: Integrar estado del chatbot en Inicio | S2-T18.2: Contrastar estado del servicio y cambios de vinculación |
| US-72 | Visualizar alertas de inventario en la pantalla de Inicio | 2 | Lionel Chavez | S2-T19.1: Integrar alertas de Inventory en Inicio | S2-T19.2: Contrastar alertas y estados de carga, vacío y error |
| US-41 | Responder consulta de producto disponible | 3 | Elynor Palma | S2-T20.1: Integrar respuesta de disponibilidad y precio del catálogo | S2-T20.2: Probar producto disponible y cantidades solicitadas |
| US-42 | Sugerir alternativas ante producto no disponible | 2 | Elynor Palma | S2-T21.1: Integrar sugerencias de productos alternativos | S2-T21.2: Probar falta de disponibilidad y catálogo sin alternativas |
| US-43 | Confirmar pedido con el cliente | 3 | Elynor Palma | S2-T22.1: Integrar confirmación del pedido con el cliente | S2-T22.2: Verificar contenido confirmado y transición del pedido |
| US-44 | Recibir instrucciones de pago por WhatsApp | 2 | Elynor Palma | S2-T23.1: Integrar envío de instrucciones de pago | S2-T23.2: Contrastar importe, destino y asociación al pedido |
| US-45 | Reportar comprobante de pago digital | 3 | Elynor Palma | S2-T24.1: Integrar recepción y asociación del comprobante | S2-T24.2: Verificar archivo recibido y tratamiento de entrada inválida |
| US-47 | Notificar resultado de validación al cliente | 2 | Elynor Palma | S2-T25.1: Integrar envío del resultado de validación al cliente | S2-T25.2: Probar aprobación, rechazo y fallo de envío |
| US-93 | Persistir datos mediante JPA por bounded context | 3 | Anderson y líderes de BC (propuesto) | S2-T26.1: Consolidar integración JPA de los contextos participantes | S2-T26.2: Probar persistencia, relaciones y aislamiento por comerciante |
| US-64 | Subir foto de perfil | 3 | Lionel Chavez | S2-T27.1: Integrar selección, carga y actualización de foto | S2-T27.2: Probar imagen válida, archivo inválido y persistencia |
| US-65 | Cambiar email con re-verificación | 3 | Lionel Chavez | S2-T28.1: Integrar cambio de correo con re-verificación en IAM | S2-T28.2: Probar validación, verificación y tratamiento de la sesión |
| US-66 | Cambiar contraseña | 3 | Lionel Chavez | S2-T29.1: Integrar cambio de contraseña mediante IAM | S2-T29.2: Probar credenciales inválidas y acceso con la nueva contraseña |
| US-69 | Registrar y verificar número de teléfono | 2 | Lionel Chavez | S2-T30.1: Integrar registro y verificación del teléfono | S2-T30.2: Probar código correcto, inválido y vencido |

US-03 y US-09 conservan su distinción en el capítulo II; al refinar la creación de lotes se deben cotejar sus criterios para identificar el incremento de US-09 y evitar contabilizar nuevamente el trabajo aceptado en el Sprint 1. El mismo criterio se aplica a las capacidades reutilizadas de US-93.

#### 4.2.2.4. Development Evidence for Sprint Review

La revisión utiliza los repositorios de [Android](https://github.com/LernenLabs/adm-entreprenly-frontend) y [backend](https://github.com/LernenLabs/adm-entreprenly-backend). Las versiones locales consultadas corresponden a los commits **d83b63f** (Android, 5 de octubre de 2026) y **49fab1f** (backend, 3 de octubre de 2026). Son una base anterior al período del Sprint 2; por tanto, la siguiente matriz identifica componentes reutilizables y la evidencia adicional que debe aportar el incremento AV2.

| Aspecto / HUs | Base técnica identificada | Evidencia requerida del Sprint 2 |
| :--- | :--- | :--- |
| Profile — US-64, US-65, US-66, US-69 | Android: `ProfileScreen.kt`, `EditProfileScreen.kt` y operaciones `changeEmail` y `changePassword` de `AccountViewModel`. Backend: `ProfilesController`. | Commit o PR y capturas de carga y persistencia de foto, cambio de correo con re-verificación, cambio de contraseña y verificación del teléfono. Demostrar validaciones, rechazo de código inválido y tratamiento de la sesión al cambiar credenciales. |
| Inicio — US-70, US-71, US-72 | Android: `HomeScreen.kt`; los contextos fuente mantienen los datos de ventas, chatbot e inventario. | Recorrido con datos verificables del comerciante: resumen del día, estado del chatbot y alertas; incluir estados de carga, vacío y error. Vincular cada indicador con la respuesta de su servicio. |
| Inventory — US-02, US-04, US-95, US-09, US-90, US-12, US-14 | Backend: `UnitLotsController`, `WeightLotsController`, `LotsController` y `UnitProductsController`. Android: reglas y pruebas de inventario. | Edición, eliminación confirmada, búsqueda y creación de lotes; eliminación de productos y alertas de estado. Registrar stock antes y después. Para US-14, adjuntar entrega en dispositivo, permiso del sistema y comportamiento con preferencias desactivadas. |
| Chatbot — US-41, US-42, US-43, US-44, US-45, US-47 | Pruebas del compositor de respuestas, del servicio de conversación y de comandos del pedido; contratos del bridge descritos en 4.2.1.7. | Conversación con consulta de disponibilidad y alternativas, confirmación del pedido, instrucciones de pago, recepción del comprobante y comunicación del resultado. Relacionar mensajes con el pedido y ocultar datos personales en las capturas. |
| Subscription — US-19, US-23, US-24, US-25, US-96 | Backend: `SubscriptionsController`, `SubscriptionDashboardController`, `SubscriptionTests` y `FakePaymentGatewayTests`. | Activación y estado del plan, solicitud y confirmación de cancelación, alta y gestión de métodos de pago. Identificar el entorno de pago y adjuntar escenarios de aprobación y rechazo con datos de prueba enmascarados. |
| Sales — US-30, US-34, US-35, US-98 | Android: `SalesScreen.kt`, `SalesViewModel.kt`, `SalesRepositoryImpl.kt` y `SalesApi.kt`. | Lectura de peso con dispositivo y alternativa manual; cancelación sin registrar venta; clasificación por medio de pago y detalle de una venta persistida. Adjuntar datos esperados y obtenidos, unidad de medida y comprobación del stock. |
| Persistencia — US-93 | Backend organizado por Bounded Context con persistencia JPA, reutilizada por los servicios. | Datos creados y consultados tras una nueva sesión o reinicio del servicio, relaciones coherentes y aislamiento entre comerciantes. Adjuntar pruebas de integración y referencia al cambio o validación realizado durante el sprint. |

**Registro pendiente del incremento:** cada líder debe asociar HU, Work-item, commit o PR integrado, archivo o servicio afectado y captura o demostración de ejecución. Al corte de esta sección no se incorpora una evidencia exclusiva del Sprint 2 que permita declarar estas 30 HUs como **Done**. Las capturas del Sprint 1 se mantienen en sus apartados originales.

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

La suite existente sirve como base de regresión para el Sprint 2. El inventario siguiente distingue los casos comprobados en el código de los resultados de ejecución, que deben registrarse contra la versión presentada en AV2.

| Componente | Archivo de prueba existente | Casos identificados y relación con Sprint 2 | Límite de la evidencia |
| :--- | :--- | :--- | :--- |
| Android — Inventory | `InventoryRulesTest.kt` | Estados de lotes en fechas límite, stock por unidad y peso, alertas de stock bajo y validación de cantidades y fechas. Base para US-09 y US-12. | La búsqueda comprobada corresponde a productos; no acredita por sí sola US-95. Tampoco demuestra eliminación, integración REST ni entrega de notificaciones de US-14. |
| Backend — Chatbot | `RuleBasedProductReplyComposerTest.java` | Precio y disponibilidad, total por cantidad, catálogo sin productos agotados y alternativas cuando no se encuentra un producto. Base para US-41 y parte de US-42. | No demuestra el recorrido completo por WhatsApp ni todos los criterios de alternativas ante falta de stock. |
| Backend — Chatbot | `ChatbotConversationServiceImplTest.java`, `ChatOrderCommandServiceImplTest.java`, `ChatOrderTest.java` | Base de servicios de conversación y pedidos inventariada en 4.2.1.5, reutilizable para la regresión de US-43 a US-47. | Requiere contrastar cada criterio con su caso y ejecutar la suite del incremento; los dobles de prueba no acreditan la entrega real del bridge. |
| Backend — Subscription | `SubscriptionTests.java` | `approvedPaymentActivatesSubscription` comprueba activación y vigencia; `declinedPaymentLeavesSubscriptionPendingPayment` conserva el estado pendiente ante rechazo. Base para US-19. | Usa pagos construidos para la prueba; no demuestra un cobro real, cancelación ni gestión de métodos de pago. |
| Backend — pasarela simulada | `FakePaymentGatewayTests.java` | Base de aprobación y rechazo de pagos simulados, inventariada en 4.2.1.5. | Debe reportarse como simulación y acompañarse de evidencia de los flujos nuevos. |
| Android — Subscription | `SubscriptionRulesTest.kt`, `SubscriptionRepositoryTest.kt`, `SubscriptionFlowTest.kt` | Suite unitaria e instrumentada disponible para regresión del contexto, descrita en 4.2.1.5. | Su existencia no acredita por sí sola las cinco HUs del Sprint 2. |

**Casos de aceptación a completar para AV2**

| Identificador | HUs | Verificación requerida | Resultado al corte |
| :---: | :--- | :--- | :---: |
| S2-TS01 | US-64, US-65, US-66, US-69 | Foto válida e inválida; re-verificación de correo; contraseña incorrecta y cambio válido; teléfono con código correcto, inválido y vencido. Verificar sesión y acceso a datos propios. | Pendiente de evidencia |
| S2-TS02 | US-70, US-71, US-72 | Contrastar indicadores con los servicios del comerciante; probar carga, ausencia de datos, error y actualización. | Pendiente de evidencia |
| S2-TS03 | US-02, US-04, US-95, US-09, US-90, US-12 | Guardar y recuperar cambios; cancelar y confirmar eliminación; buscar lotes con y sin resultados; validar fechas, cantidades y estados; comprobar consistencia del stock y aislamiento por propietario. | Pendiente de evidencia |
| S2-TS04 | US-14 | Notificación de vencimiento con permiso concedido y denegado, preferencia activada y desactivada, y aplicación en segundo plano. | Pendiente de evidencia |
| S2-TS05 | US-41, US-42, US-43, US-44, US-45, US-47 | Disponibilidad y alternativas; confirmación e instrucciones de pago; comprobante recibido y asociado al pedido; notificación del resultado al cliente y manejo de fallos de envío. | Pendiente de evidencia |
| S2-TS06 | US-19, US-23, US-24, US-25, US-96 | Activación tras aprobación y estado tras rechazo; solicitud y confirmación de cancelación; alta y gestión de métodos de pago con validación y datos enmascarados. | Pendiente de evidencia |
| S2-TS07 | US-30, US-34, US-35, US-98 | Peso de referencia con balanza calibrada y entrada manual; cancelación sin persistir venta; ingresos por medio de pago; detalle consistente con la venta registrada y acceso del propietario. | Pendiente de evidencia |
| S2-TS08 | US-93 | Persistencia tras nueva sesión o reinicio, consistencia de relaciones y rechazo de lectura o modificación de datos de otro comerciante. | Pendiente de evidencia |

**Reproducción y registro de resultados**

En el repositorio backend se utiliza `mvn test`. En Android, desde PowerShell, se utiliza `.\gradlew.bat testDebugUnitTest` para pruebas locales y `.\gradlew.bat connectedDebugAndroidTest` para pruebas instrumentadas con dispositivo o emulador conectado. Los reportes se consultan en `target/surefire-reports/` del backend y en `app/build/reports/tests/` y `app/build/reports/androidTests/` de Android.

Para el Review se debe conservar por ejecución: fecha y hora, commit, comando, entorno o dispositivo, casos ejecutados, aprobados, fallidos y omitidos, además del reporte y las incidencias. Las verificaciones manuales registran datos de entrada, resultado esperado, resultado observado y captura. Los casos pendientes o bloqueados mantienen ese estado hasta disponer de evidencia.

**Estado de la suite:** esta actualización documental no ejecuta Maven, Gradle ni pruebas con dispositivo y no reporta porcentajes de cobertura o éxito. El resultado del Sprint 2 se completará con los reportes del incremento y la aceptación de las HUs al cierre del período.

#### 4.2.2.6 Execution Evidence for Sprint Review

Durante el Sprint 2 se continuó con la ampliación de las funcionalidades de Entreprenly, tomando como base los componentes desarrollados en el Sprint 1. El avance comprende la gestión de perfil, inventario, ventas, suscripciones y chatbot, así como su integración con los servicios del backend.

Inventory BC:

US-02 y US-04: edición de lotes con actualización de cantidades y fechas, y eliminación mediante confirmación.

US-95 y US-09: búsqueda de lotes con resultados o estado vacío, y creación de nuevos lotes con validación de cantidades y fechas.

US-90 y US-12: eliminación de productos y visualización de alertas de estado según las condiciones del inventario.

US-14: notificaciones de caducidad de lotes considerando los permisos y preferencias del usuario.

Sales BC:

US-30: captura de peso mediante balanza IoT o ingreso manual para el cálculo del importe de venta.

US-34 y US-35: cancelación de ventas en curso sin afectar el stock y clasificación de ingresos según el método de pago.

US-98: consulta del detalle de ventas registradas, incluyendo productos, cantidades, importes y método de pago.

Profile e Inicio BC:

US-64 y US-65: actualización de fotografía de perfil y cambio de correo electrónico mediante re-verificación.

US-66 y US-69: cambio de contraseña y registro de número telefónico con validación.

US-70, US-71 y US-72: visualización del resumen de ventas del día, estado del chatbot y alertas de inventario en la pantalla de Inicio.

Subscription BC:

US-19: activación de suscripción mediante la aprobación del pago y actualización del estado del plan.

US-23 y US-24: solicitud y confirmación de cancelación de suscripción con actualización de su estado.

US-25 y US-96: registro y gestión de métodos de pago, incluyendo validación de datos y visualización de información enmascarada.

Chatbot BC:

US-41 y US-42: respuesta a consultas de disponibilidad de productos y sugerencia de alternativas mediante WhatsApp.

US-43 y US-44: confirmación de pedidos y envío de instrucciones de pago al cliente.

US-45 y US-47: recepción de comprobantes digitales y notificación del resultado de su validación al cliente.

Backend — Persistencia JPA:

US-93: integración de la persistencia de información mediante JPA por Bounded Context, considerando la recuperación de registros y la consistencia de los datos del comerciante.

Los recorridos descritos corresponden al alcance funcional del Sprint 2 y se relacionan con las historias de usuario del Sprint Backlog 2. La implementación se apoya en los componentes existentes de la aplicación Android y los servicios REST del backend.

Ver diseño en 3.1.4; pruebas en 4.2.2.5; servicios en 4.2.2.7 y despliegue en 4.2.2.8.

#### 4.2.2.7 Services Documentation Evidence for Sprint Review

Para el Sprint 2 se revisaron los contratos REST del backend de Entreprenly relacionados con las 30 historias de usuario planificadas. La revisión comprende los servicios de Profile, Inventory, Sales, Subscription y Chatbot, manteniendo como base las operaciones documentadas durante el Sprint 1.

La documentación de los servicios se encuentra disponible mediante SpringDoc OpenAPI:

- Swagger UI: `https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html`.
- OpenAPI JSON: `https://adm-entreprenly-backend.onrender.com/v3/api-docs`.
- Base local: `http://localhost:8092/swagger-ui.html`, con API bajo `/api/v1`.

**Servicios relacionados con el alcance del Sprint 2**

| Grupo                         | Endpoints                                                                                                                                                                                                                                                                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Profile**                   | `GET /api/v1/profiles/{profileId}`, `GET /api/v1/profiles?userId={userId}` y `PUT /api/v1/profiles/{profileId}`. Permiten consultar y actualizar los campos editables del perfil, incluyendo el avatar, relacionados con US-64.                                                                                                     |
| **Subscription**              | `POST /api/v1/subscriptions`, `GET /api/v1/subscriptions/active`, `GET /api/v1/subscriptions/{subscriptionId}`, `POST /api/v1/subscriptions/{subscriptionId}/cancellations` y `POST/GET /api/v1/subscriptions/{subscriptionId}/payments`. Contratos relacionados con la activación y cancelación de suscripciones de US-19 y US-24. |
| **Inventory**                 | `GET /api/v1/inventory-lots`, `GET /api/v1/inventory-lots/{lotId}` y operaciones de creación, consulta, edición y eliminación en `/api/v1/inventory-unit-lots` y `/api/v1/inventory-weight-lots`. Se utilizan como base para las operaciones de lotes contempladas en US-02, US-04, US-09 y US-95.                                  |
| **Inventory — Alertas**       | `GET /api/v1/inventory-stock-alerts` y `GET /api/v1/inventory-stock-alerts/{stockAlertId}`. Permiten consultar las alertas calculadas a partir del estado del inventario, relacionadas con US-12 y US-72.                                                                                                                           |
| **Sales**                     | `GET /api/v1/sales?date=YYYY-MM-DD` y `GET /api/v1/sales/{saleId}`. Permiten recuperar las ventas de una fecha y consultar el detalle de una transacción, relacionados con US-70 y US-98.                                                                                                                                           |
| **Chatbot / WhatsApp Bridge** | Se reutilizan los endpoints de vinculación, consulta de QR y recepción de mensajes y comprobantes documentados en 4.2.1.7, como base para los recorridos de US-41, US-42, US-43, US-44, US-45 y US-47.                                                                                                                              |

**Integración de servicios por Bounded Context**

En **Profile**, el contrato de actualización permite modificar los campos editables del perfil, incluido el avatar. Los cambios de correo electrónico y contraseña, así como la verificación del teléfono de US-65, US-66 y US-69, requieren complementar la integración con los mecanismos de IAM. La actualización del campo de avatar no acredita por sí sola la carga de un archivo de imagen.

En **Subscription**, los servicios permiten consultar el estado de la suscripción, registrar pagos simulados y ejecutar la cancelación del plan. La solicitud de cancelación de US-23 corresponde al recorrido de confirmación previo a ejecutar la operación de US-24. Para US-25 y US-96, la gestión de métodos de pago requiere evidencia adicional de los contratos utilizados para registrar, consultar o modificar dichos métodos.

En **Inventory**, se mantienen las operaciones de productos y lotes del Sprint 1. Para el Sprint 2, estas se relacionan con la edición, eliminación y creación de lotes, la eliminación de productos y la consulta de alertas. La búsqueda de US-95 puede utilizar el listado de lotes disponible, aunque debe verificarse si el filtrado se realiza en Android o mediante una operación específica del backend. La entrega de notificaciones al dispositivo de US-14 requiere una comprobación adicional y no queda acreditada únicamente mediante el servicio de alertas.

En **Sales**, los servicios permiten recuperar transacciones por fecha y consultar sus detalles. Estas consultas proporcionan información para el resumen diario de US-70 y la visualización de US-98. La captura del peso de US-30 y la cancelación del ticket en curso de US-34 corresponden a recorridos que también deben verificarse en la aplicación Android. La clasificación de ingresos de US-35 requiere contrastar los cálculos con las ventas registradas.

En **Chatbot**, se conserva la integración con WhatsApp Bridge presentada durante el Sprint 1. Los webhooks existentes permiten recibir mensajes y comprobantes, mientras que los servicios de conversación y pedidos del backend proporcionan la lógica correspondiente a las consultas de disponibilidad, alternativas, confirmaciones e instrucciones de pago contempladas en el Sprint 2. La existencia de estos contratos no demuestra por sí sola la ejecución completa de los recorridos en WhatsApp.

**Persistencia mediante JPA**

La historia US-93 contempla la persistencia de datos por Bounded Context mediante JPA. Esta funcionalidad corresponde a la capa de infraestructura del backend y no requiere un endpoint REST independiente. Su verificación debe considerar la recuperación de información, la consistencia de las relaciones y el aislamiento de los registros de cada comerciante.

**Evidencias de documentación de servicios**

Los contratos de Inventory, Sales y WhatsApp Bridge ya cuentan con referencias en la sección 4.2.1.7. Para el Sprint 2, la documentación complementaria se concentra en las operaciones de Profile y Subscription, así como en la relación de los servicios existentes con las funcionalidades del nuevo incremento.

Las capturas de Swagger correspondientes al Sprint 2 deben mostrar los grupos de endpoints utilizados, sus métodos HTTP, parámetros y estructuras de solicitud y respuesta. Estas evidencias deben corresponder a la versión del backend presentada durante AV2.

La documentación de los controladores permite identificar las operaciones disponibles en el código fuente, pero su incorporación durante el Sprint 2 y su funcionamiento en el entorno desplegado deben sustentarse mediante las evidencias de desarrollo, pruebas y ejecución de las secciones 4.2.2.4, 4.2.2.5 y 4.2.2.6.

<p align="center">
  <img src="images/capitulo4/deploy-swager-render-tb2.jpeg" alt="Landing page desplegada renovada" width="800"/>
</p>



#### 4.2.2.8 Software Deployment Evidence for Sprint Review

Despliegues reutilizados y verificados:

- Backend: https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html responde con la documentación de servicios.
- Landing Page con diseño y arquitectura de la información actualizados. [Abrir el sitio desplegado](https://lernenlabs.github.io/adm-entreprenly-landing/).
- Flujo: servicio Docker en Render con variables de 4.1.4; abrir primero Swagger en nube y luego validar endpoints de Inventory del Sprint 2.

<p align="center">
  <img src="images/capitulo4/Fig-26-landing-page-reniew.png" alt="Landing page desplegada renovada" width="800"/>
</p>


**Figura.** Landing Page desplegada con el diseño actualizado.


#### 4.2.2.9 Team Collaboration Insights during Sprint

Durante el Sprint 2, el equipo de Lernen Labs coordinó el desarrollo de Entreprenly mediante reuniones de seguimiento y control de versiones en GitHub, integrando aportes en la aplicación móvil, backend, landing page, WhatsApp Bridge y el presente informe. Se trabajó con ramas por funcionalidad integradas hacia develop tras revisión colaborativa.

Las capturas de **GitHub Insights** muestran la actividad acumulada del repositorio del informe disponible para el AV2 e incluyen contribuciones de entregas anteriores.

<p align="center">
  <img src="images/readme/contribuciones_av2_p1.png" alt="Actividad semanal acumulada del repositorio del informe al inicio de noviembre de 2026" width="800"/>
</p>

<p align="center">
  <img src="images/readme/contribuciones_av2_p2.png" alt="Commits acumulados por integrante en el repositorio del informe" width="800"/>
</p>


### 4.2.3. Sprint 3

El Sprint 3 se presenta en el TB2 de noviembre de 2026. El incremento conecta la app Flutter del cliente con el catálogo y los pedidos administrados desde el panel Android del comercio. La revisión consolida también la evidencia de WhatsApp, inventario, suscripciones y la publicación de los componentes del producto.

#### 4.2.3.1. Sprint Planning 3

El objetivo fue permitir que un cliente consulte el catálogo del comercio, arme un pedido de varios productos y consulte su estado. El comerciante debía poder revisarlo y, una vez verificado el pago, registrar la venta con el descuento correspondiente de inventario. Para el cierre se consideraron los recorridos del cliente y del comerciante, contratos de la API y evidencias de despliegue.

El [tablero de Miro](https://miro.com/app/board/uXjVEel-fbI=/) y el Anexo J documentan el alcance planificado. La revisión de código, pruebas y ejecución sustenta lo que se pudo comprobar al cierre.

#### 4.2.3.2. Aspect Leaders and Collaborators

| Integrante | Contexto o responsabilidad | Evidencia |
| --- | --- | --- |
| Chavez Carrasco, Lionel Abraham | Profile, Inicio e integración entre Compras, IAM y el panel del comercio | [Pedidos de Compras](https://github.com/LernenLabs/adm-entreprenly-backend/pull/47), [venta e inventario](https://github.com/LernenLabs/adm-entreprenly-backend/pull/49) y [datos de contacto](https://github.com/LernenLabs/adm-entreprenly-backend/pull/51) |
| Palma De Los Santos, Elynor Mikela | Chatbot, pedidos de WhatsApp y evidencia de validación | [Pedidos de WhatsApp con varias líneas](https://github.com/LernenLabs/adm-entreprenly-backend/pull/44) y [video final de validación](https://youtu.be/we8-5CimAjA) |
| Laura Acosta, Victor Jhosef | Inventory y publicación del catálogo del comercio para Compras | [Catálogo con fotos y disponibilidad](https://github.com/LernenLabs/adm-entreprenly-flutter/pull/15) y [lectura de códigos en inventario](https://github.com/LernenLabs/adm-entreprenly-frontend/pull/54) |
| Villon Amez, Enrique Manuel | Subscription, términos en Android y documentación de servicios | [Términos en Android](https://github.com/LernenLabs/adm-entreprenly-frontend/commit/8c221db) y [evidencia de Swagger en Render](https://github.com/LernenLabs/adm-entreprenly/commit/554b55f) |
| Gonza Morales, Anderson | Sales y reglas de cantidad, total y caja diaria incorporadas a la base del producto | [Cantidades y subtotales en el carrito](https://github.com/LernenLabs/adm-entreprenly-flutter/pull/9) y [caja diaria por medio de pago](https://github.com/LernenLabs/adm-entreprenly-backend/commit/a1c621c) |

#### 4.2.3.3. Sprint Backlog 3

El Product Backlog y la captura de Miro registran **21 historias y 57 story points** para el Sprint 3. La asignación siguiente conserva los identificadores y estimaciones del capítulo II.

| Área | Historias planificadas | Historias | Story points |
| --- | --- | ---: | ---: |
| Inventory | US-10 | 1 | 3 |
| Subscription | US-26, US-27 | 2 | 4 |
| Inicio, soporte y navegación | US-73, US-74, US-76, US-77, US-78, US-79, US-80, US-82, US-83 | 9 | 16 |
| Pedidos, ventas y validación de pagos | US-48, US-49, US-50, US-51, US-52 (Elynor Palma), US-54, US-55 (Anderson Gonza) | 7 | 24 |
| Autenticación y despliegue del backend | US-91, US-92 | 2 | 10 |
| **Total** | | **21** | **57** |

La captura del Anexo J registra la planificación inicial en Miro. Durante la validación del TB2, el equipo revisó la cancelación por expiración del pago (US-51), la descarga del historial de suscripción (US-27) y el recorrido de soporte. Este último incluyó abrir el centro de ayuda (US-76), buscar un artículo (US-77), consultarlo (US-78), reportar un problema (US-79) y comprobar la confirmación del envío (US-80).

#### 4.2.3.4. Development Evidence for Sprint Review

| Incremento | Comportamiento implementado | Evidencia |
| --- | --- | --- |
| Registro y cuenta de Compras | Aceptación de términos, registro, inicio de sesión y consulta de pedidos. La versión de distribución incorpora contacto del cliente y edición desde Cuenta. | [Flutter #22](https://github.com/LernenLabs/adm-entreprenly-flutter/pull/22), [Backend #47](https://github.com/LernenLabs/adm-entreprenly-backend/pull/47) y [Backend #51](https://github.com/LernenLabs/adm-entreprenly-backend/pull/51) |
| Catálogo y carrito | Consulta del catálogo del comercio, fotos y disponibilidad. El carrito permite agregar, cambiar cantidades y quitar productos antes del envío. | [Flutter #15](https://github.com/LernenLabs/adm-entreprenly-flutter/pull/15), [Flutter #17](https://github.com/LernenLabs/adm-entreprenly-flutter/pull/17) y [Flutter #22](https://github.com/LernenLabs/adm-entreprenly-flutter/pull/22) |
| Pedido y estado | Compras envía un pedido de varios productos y permite consultar su estado. El panel Android permite confirmar o cancelar el pedido. | [Backend #47](https://github.com/LernenLabs/adm-entreprenly-backend/pull/47) y [Android #63](https://github.com/LernenLabs/adm-entreprenly-frontend/pull/63) |
| Confirmación y venta | Tras verificar el pago, el comerciante selecciona el medio de pago. El backend actualiza el pedido y registra la venta y el descuento de stock en una transacción. | [Backend #49](https://github.com/LernenLabs/adm-entreprenly-backend/pull/49) |
| WhatsApp | El procesamiento de mensajes conserva todas las líneas del pedido. Este canal tiene su propio recorrido de atención y comprobantes. | [Backend #44](https://github.com/LernenLabs/adm-entreprenly-backend/pull/44) |

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

| Componente | Pruebas y criterios revisados |
| --- | --- |
| Compras (Flutter) | Las 23 pruebas de la compilación v1.0.4 pasaron. Cubren registro seguido de inicio de sesión, coincidencia de contraseñas, edición de datos, carrito de varios productos, reintento del pedido y consulta de su estado. |
| Panel del comercio (Kotlin) | Pasó la tarea `app:testDebugUnitTest`. Las pruebas de pedidos de Compras verifican que se envíe el medio de pago al confirmar y que se lean el nombre y teléfono recibidos del backend. |
| REST API (Spring Boot) | Pasó la suite Maven. `StorefrontOrdersTest` verifica pedidos por unidad y por peso, una sola venta ante reintentos, reversión ante stock insuficiente y acceso al contacto limitado al comercio que recibe el pedido. [Cambios y pruebas del backend](https://github.com/LernenLabs/adm-entreprenly-backend/pull/51) |

Las pruebas de widgets usan un cliente HTTP simulado, según el tipo de prueba descrito en la documentación de Flutter. La suite del backend comprueba los servicios con una base de datos de prueba. La validación de ambos APK juntos en un dispositivo permite comprobar además la instalación, la red y los datos del entorno que recibe el verificador.

#### 4.2.3.6. Execution Evidence for Sprint Review

El video final de App Validation muestra un pedido por WhatsApp desde Flutter y su atención en Android. El enlace se conserva en el [Anexo L](anexos.md#anexo-l--videos-finales-de-la-entrega-tb2).

La revisión del flujo directo de Compras sigue este recorrido:

1. Crear una cuenta, aceptar los términos y entrar al catálogo del comercio.
2. Agregar dos o más productos, revisar las cantidades y enviar el pedido.
3. Abrir el pedido en el panel del comercio y revisar el total y los datos de contacto disponibles.
4. Verificar el pago recibido, seleccionar el medio y confirmar. Consultar la venta en el historial y comparar las existencias con las anteriores al pedido.
5. Volver a Mis pedidos en Compras y actualizar la vista para comprobar el estado.

El caso de stock insuficiente y el reintento se sustentan en las pruebas de la sección 4.2.3.5.

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

La API publicada se puede consultar en [Swagger UI](https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html) y descargar como [OpenAPI JSON](https://adm-entreprenly-backend.onrender.com/v3/api-docs).

| Operación | Contrato |
| --- | --- |
| Consultar catálogo del comercio | `GET /api/v1/public-catalog` |
| Registrar o autenticar al cliente | `POST /api/v1/authentication/customer-sign-up` y `POST /api/v1/authentication/customer-sign-in` |
| Consultar o editar los datos de la cuenta | `GET /api/v1/customers/me` y `PUT /api/v1/customers/me` |
| Enviar el pedido o consultar los pedidos propios | `POST /api/v1/customer-orders` y `GET /api/v1/customer-orders` |
| Consultar o actualizar el pedido desde el comercio | `GET /api/v1/chat-orders/{orderId}` y `PUT /api/v1/chat-orders/{orderId}` |

El envío recibe un identificador de solicitud para recuperar el pedido original si el cliente reintenta. La confirmación registra el medio de pago verificado por el comercio. El catálogo es público y las operaciones de cuenta y pedidos requieren autenticación.

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

| Componente | Despliegue o distribución | Evidencia |
| --- | --- | --- |
| Landing Page | GitHub Pages | [Entreprenly](https://lernenlabs.github.io/adm-entreprenly-landing/) |
| REST API | Render con PostgreSQL en Supabase | [Swagger UI](https://adm-entreprenly-backend.onrender.com/swagger-ui/index.html) y [OpenAPI JSON](https://adm-entreprenly-backend.onrender.com/v3/api-docs) |
| APK de comercio | Entreprenly Kotlin v1.1.4 (6), paquete `online.entreprenly.app` | [Compilación publicada en Firebase App Distribution](https://console.firebase.google.com/project/entreprenly-4c163/appdistribution/app/android:online.entreprenly.app/releases/2c498uee7cn0o) |
| APK de cliente | Entreprenly Compras v1.0.4 (5), paquete `online.entreprenly.compras` | [Compilación publicada en Firebase App Distribution](https://console.firebase.google.com/project/entreprenly-4c163/appdistribution/app/android:online.entreprenly.compras/releases/4a5n0ij3kp2n8) |

Las dos compilaciones figuran en Firebase App Distribution. Los verificadores acceden con la cuenta invitada a cada compilación.

<p align="center">
  <img src="images/capitulo4/deploy-swager-render-tb2.jpeg" alt="Documentación Swagger del backend de Entreprenly en Render" width="730"/>
</p>

**Figura 4.10.** Evidencia de Swagger UI en Render incorporada al informe para el TB2.

#### 4.2.3.9. Team Collaboration Insights during Sprint

Las figuras TB2.1 y TB2.2 en [Project Report Collaboration Insights](../README.md#project-report-collaboration-insights) muestran la actividad acumulada del informe. Los commits y PR de la sección 4.2.3.2 complementan las capturas con la relación entre cada integrante y su contribución verificable en los repositorios del producto.

## 4.3. Validation Interviews

Las entrevistas de validación recogen la experiencia de los dos segmentos objetivo: los comerciantes durante la gestión del negocio desde la aplicación móvil y los clientes finales durante la compra por WhatsApp. Su propósito es identificar dificultades de comprensión, navegación y ejecución de tareas, y relacionar los hallazgos con las necesidades identificadas en el capítulo II. Las preguntas se presentan por segmento en la sección 4.3.1; las respuestas y evidencias se registran en la sección 4.3.2 y sustentan la evaluación de la sección 4.3.3.

### 4.3.1. Diseño de Entrevistas

**Segmento 1: Comerciantes (Dueños de Minimarkets/Mercados)**

1. Después de explorar Entreprenly, ¿qué tareas de su negocio considera que podría realizar con la aplicación?

2. ¿Cómo fue su experiencia al moverse entre Inicio, Inventario, Ventas, Pedidos y Mi perfil?

3. ¿Qué textos, botones o símbolos le resultaron confusos durante el recorrido?

4. ¿Qué dificultades encontró al registrar un producto por unidad o por peso y buscarlo en el inventario?

5. ¿Qué información del resumen de lotes le ayuda a reconocer productos sin stock o próximos a vencer?

6. ¿Cómo comprobó que los productos, las cantidades, el total y el medio de pago de una venta quedaron registrados correctamente?

7. ¿Cómo reconoció si su cuenta de WhatsApp estaba vinculada y si una respuesta al cliente había sido enviada?

8. ¿Qué información necesitaría ver en un pedido para decidir si aprueba o rechaza su comprobante de pago?

9. ¿Qué dudas le surgieron al comparar los planes y revisar los pasos para contratar o renovar una suscripción?

10. ¿Cómo fue su experiencia al actualizar su perfil y configurar las preferencias y notificaciones de la aplicación?

**Segmento 2: Clientes Finales**

1. Después de recorrer la compra por WhatsApp, ¿cómo explicaría los pasos para realizar un pedido en Entreprenly?

2. ¿Cómo interpretó la información sobre los productos, sus precios y las cantidades disponibles durante la conversación?

3. ¿Qué dificultades encontró al consultar por un producto y entender la respuesta del chatbot?

4. ¿Cómo fue su experiencia al indicar la cantidad de un producto vendido por unidad o por peso?

5. ¿Qué información del resumen del pedido le permitió comprobar que los productos, las cantidades y el total correspondían a su compra?

6. Al recibir un aviso de producto agotado o cantidad insuficiente, ¿qué entendió que podía hacer para continuar con su pedido?

7. ¿Qué dudas le surgieron al revisar las instrucciones para pagar su pedido?

8. ¿Cómo comprobó que el comprobante de pago que envió por WhatsApp había sido recibido?

9. ¿Cómo interpretó los mensajes de aprobación o rechazo del pago y el estado en que quedó su pedido?

10. ¿Qué cambiaría del recorrido de compra por WhatsApp para utilizarlo en sus próximas compras?

### 4.3.2. Registro de Entrevistas

A continuación se registran las entrevistas de validación realizadas por segmento. Para cada entrevista se indica el nombre del participante, su edad, su distrito, una captura del video, el enlace a la grabación (con el minuto donde empieza la entrevista y su duración) y un resumen de sus principales comentarios sobre las tareas realizadas. Se realizaron dos entrevistas al Segmento 1 (comerciantes) y una al Segmento 2 (clientes finales).

**Segmento 1: Comerciantes**

- Primera entrevista:

<div align="center">
<div style="font-family: 'Segoe UI', sans-serif; max-width: 680px; margin: 24px auto; border: 1.5px solid #b0bec5; border-radius: 4px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.12);">
  <div style="background-color: #1a6b6b; color: white; padding: 10px 16px; font-weight: 700; font-size: 1.1em; letter-spacing: 0.05em;">Entrevista de Validación – App Móvil</div>
  <div style="background-color: #1a6b6b; padding: 12px 16px 16px;">
    <img src="images/capitulo4/validation1-segment1.png" alt="Captura de la entrevista de validación" style="width: 100%; border-radius: 3px; display: block;">
  </div>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Entrevistado(a):</strong> Hercilio Carrasco Herrera</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Edad:</strong> 59</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Entrevistador(a):</strong> Lionel Chavez Carrasco</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Distrito:</strong> San Miguel, Lima</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Inicio de la entrevista:</strong> 00:24</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Duración:</strong> 09:41</td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Link de la entrevista (Microsoft Stream):</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416151_upc_edu_pe/IQBP-W_XUfEoRYZCVwRaLNJCATXks06Sh8_yPnRqqPLV7lI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=iSmzhu">Ver entrevista</a></td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 10px 14px; border: 1px solid #cfd8dc; line-height: 1.6;">Hercilio recorrió la aplicación sin mayores dificultades y reconoció rápidamente las secciones de Inicio, Inventario, Ventas y Pedidos. Registró un producto por unidad y otro por peso; en este último dudó un momento sobre la unidad de medida, pero lo completó sin ayuda. Lo que más valoró fueron las alertas de lotes sin stock o próximos a vencer, porque hoy revisa esas fechas a mano y a veces se le pasan. También le gustó el chatbot de WhatsApp, ya que sus clientes podrían hacer pedidos sin que él tenga que responder cada mensaje. Al registrar una venta comprobó el total y el medio de pago en el resumen final. Sugirió que los botones y textos sean un poco más grandes para leerlos con facilidad. Calificó con 5 de 5 la probabilidad de usar la aplicación en su negocio.</td></tr>
  </table>
</div>
</div>

- Segunda entrevista:

<div align="center">
<div style="font-family: 'Segoe UI', sans-serif; max-width: 680px; margin: 24px auto; border: 1.5px solid #b0bec5; border-radius: 4px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.12);">
  <div style="background-color: #1a6b6b; color: white; padding: 10px 16px; font-weight: 700; font-size: 1.1em; letter-spacing: 0.05em;">Entrevista de Validación – App Móvil</div>
  <div style="background-color: #1a6b6b; padding: 12px 16px 16px;">
    <img src="images/capitulo4/validation2-segment1.png" alt="Captura de la entrevista de validación" style="width: 100%; border-radius: 3px; display: block;">
  </div>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Entrevistado(a):</strong> María Encarnación Velasquez</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Edad:</strong> 62</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Entrevistador(a):</strong> Lionel Chavez Carrasco</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Distrito:</strong> San Miguel, Lima</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Inicio de la entrevista:</strong> 01:00</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Duración:</strong> 12:45</td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Link de la entrevista (Microsoft Stream):</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416151_upc_edu_pe/IQBDnN2F2sR4Q45gqWIVxSh_AV_5Vca7N9NzFYjrPBQJ32o?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=V9OAOc">Ver entrevista</a></td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 10px 14px; border: 1px solid #cfd8dc; line-height: 1.6;">María exploró la aplicación con interés y comentó que la navegación entre secciones le pareció ordenada y fácil de seguir. Registró productos y realizó una venta sin problemas, y destacó que el resumen le permite revisar las cantidades y el total antes de confirmar. Le gustaron especialmente las alertas de stock y vencimiento, así como el chatbot de WhatsApp para recibir pedidos y comprobantes de pago en un solo lugar. En la revisión de pedidos entendió cómo aprobar o rechazar un comprobante, aunque pidió que la imagen del comprobante se vea más grande. Como sugerencia principal, mencionó que sería útil emitir facturas además de boletas, ya que algunos de sus clientes son negocios que se las solicitan. Calificó con 5 de 5 la probabilidad de usar la aplicación en su negocio.</td></tr>
  </table>
</div>
</div>

**Segmento 2: Clientes finales**

- Primera entrevista:

<div align="center">
<div style="font-family: 'Segoe UI', sans-serif; max-width: 680px; margin: 24px auto; border: 1.5px solid #b0bec5; border-radius: 4px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.12);">
  <div style="background-color: #1a6b6b; color: white; padding: 10px 16px; font-weight: 700; font-size: 1.1em; letter-spacing: 0.05em;">Entrevista de Validación – Chatbot de WhatsApp</div>
  <div style="background-color: #1a6b6b; padding: 12px 16px 16px;">
    <img src="images/capitulo4/val_movil_cliente_2.png" alt="Captura de la entrevista de validación" style="width: 100%; border-radius: 3px; display: block;">
  </div>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Entrevistado(a):</strong> Catherine Villar</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Edad:</strong> 21</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Entrevistador(a):</strong> Elynor Palma</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Distrito:</strong> San Martin</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Inicio de la entrevista:</strong> 0:00</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Duración:</strong> 12:02</td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Link de la entrevista (Microsoft Stream):</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a972_upc_edu_pe/IQAQo6NbfgoWQopNMRPgr2y8AacvNs6HtfVko-w9hyr-fNA?e=ljKMzz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">Ver entrevista</a></td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 10px 14px; border: 1px solid #cfd8dc; line-height: 1.6;">Catherine es estudiante y compra con frecuencia en bodegas y tiendas de conveniencia, aunque nunca había hecho un pedido por WhatsApp. Aun así, completó todo el recorrido de compra con el chatbot: consultó productos, pidió el catálogo y recibió los precios, armó su pedido, envió su comprobante de pago y recibió la confirmación de aprobación. Le pareció una propuesta interesante. Destacó que el pago fue la parte más fácil, porque el chatbot solo le pidió la dirección y la captura del comprobante. También dijo que los mensajes de aprobación del pago son muy claros y bien redactados, y que le permitieron verificar fácilmente que la compra se realizó y que el pedido ya se estaba preparando. El resumen del pedido le sirvió para comprobar la cantidad y el precio de los productos. Como oportunidades de mejora, sugirió que el chatbot muestre el catálogo al iniciar la conversación, que entienda mejor las cantidades escritas en texto o en número, que avise cuando un producto no está disponible y que el catálogo se presente con los productos separados en líneas para leerlo más rápido.</td></tr>
  </table>
</div>
</div>

- Segunda entrevista:

<div align="center">
<div style="font-family: 'Segoe UI', sans-serif; max-width: 680px; margin: 24px auto; border: 1.5px solid #b0bec5; border-radius: 4px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.12);">
  <div style="background-color: #1a6b6b; color: white; padding: 10px 16px; font-weight: 700; font-size: 1.1em; letter-spacing: 0.05em;">Entrevista de Validación – Chatbot de WhatsApp</div>
  <div style="background-color: #1a6b6b; padding: 12px 16px 16px;">
    <img src="images/capitulo4/val_movil_cliente_1.png" alt="Captura de la entrevista de validación" style="width: 100%; border-radius: 3px; display: block;">
  </div>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Entrevistado(a):</strong> Sofia Diaz</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc; width: 50%;"><strong>Edad:</strong> 19</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Entrevistador(a):</strong> Elynor Palma</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Distrito:</strong> Callao</td></tr>
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Inicio de la entrevista:</strong> 12:02</td><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Duración:</strong> 11:34</td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 7px 14px; border: 1px solid #cfd8dc;"><strong>Link de la entrevista (Microsoft Stream):</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a972_upc_edu_pe/IQAQo6NbfgoWQopNMRPgr2y8AacvNs6HtfVko-w9hyr-fNA?e=ljKMzz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">Ver entrevista</a></td></tr>
  </table>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88em;">
    <tr><td style="padding: 10px 14px; border: 1px solid #cfd8dc; line-height: 1.6;">Sofía vive en el Callao y ya había hecho compras por WhatsApp antes. Completó el recorrido sin dificultades: pidió una Coca-Cola, el chatbot registró el pedido con su número de orden y el total, le pidió la dirección de entrega y, después de enviar el comprobante, recibió el mensaje de pago aprobado y pedido en preparación. Le pareció una experiencia muy buena e interactiva, porque toda la compra se hace en el mismo chat. Valoró mucho que el chatbot responda al instante, sin las esperas que suelen tener las tiendas por WhatsApp. Dijo que la información de productos y precios está "muy al alcance", que la cantidad se registró correctamente y que el resumen le permitió comprobar los productos y el total. Los mensajes de aprobación le parecieron muy claros. Lo único que mencionó para el futuro es que la verificación del comprobante funcione con pagos reales, ya que en el prototipo es una simulación. Fuera de eso, consideró que el recorrido está muy bien.</td></tr>
  </table>
</div>
</div>

### 4.3.3. Evaluaciones según heurísticas

En esta sección el equipo evalúa las pantallas de la aplicación móvil de Entreprenly en tres grupos: heurísticas de usabilidad de Nielsen, arquitectura de información e inclusive design. Cada criterio tiene un puntaje del 1 al 5, la evidencia observada (referenciada por figura) y una mejora sugerida.

#### Catálogo de figuras

| Fig.    | Pantalla                                   | Archivo                               |
| ------- | ------------------------------------------ | ------------------------------------- |
| Fig. 1  | Inicio (Dashboard)                         | `Fig-01-panel-de-inicio.png`          |
| Fig. 2  | Lista de productos                         | `Fig-02-lista-de-productos.png`       |
| Fig. 3  | Agregar producto con errores de validación | `Fig-03-agregar-producto-errores.png` |
| Fig. 4  | Lotes con aviso de vencimiento             | `Fig-04-lotes-con-alerta.png`         |
| Fig. 5  | Selector de fecha de vencimiento           | `Fig-05-selector-de-fecha.png`        |
| Fig. 6  | Detalle de lote con alerta                 | `Fig-06-detalle-de-lote-alerta.png`   |
| Fig. 7  | Venta con peso ingresado a mano            | `Fig-07-venta-peso-manual.png`        |
| Fig. 8  | Venta con stock insuficiente               | `Fig-08-venta-stock-insuficiente.png` |
| Fig. 9  | Método de pago                             | `Fig-09-metodo-de-pago.png`           |
| Fig. 10 | Venta registrada                           | `Fig-10-venta-registrada.png`         |
| Fig. 11 | Detalle de pedido del chatbot              | `Fig-11-detalle-de-pedido.png`        |
| Fig. 12 | Rechazar pago con motivo                   | `Fig-12-rechazar-pago.png`            |
| Fig. 14 | Planes sin selección                       | `Fig-14-planes-sin-seleccion.png`     |
| Fig. 15 | Cobro de suscripción rechazado             | `Fig-15-cobro-rechazado.png`          |
| Fig. 16 | Centro de ayuda                            | `Fig-16-centro-de-ayuda.png`          |
| Fig. 17 | Artículo de ayuda                          | `Fig-17-articulo-de-ayuda.png`        |
| Fig. 18 | Configuración de notificaciones            | `Fig-18-notificaciones.png`           |
| Fig. 19 | Inventario sin conexión                    | `Fig-19-inventario-sin-conexion.png`  |
| Fig. 20 | Vincular WhatsApp con código               | `Fig-20-vincular-whatsapp.png`        |
| Fig. 21 | Confirmar eliminación de producto          | `Fig-21-confirmar-eliminacion.png`    |
| Fig. 22 | Preferencias                               | `Fig-22-preferencias.png`             |

#### 4.3.3.1. Heurísticas de usabilidad

Evaluación basada en las 10 heurísticas de Nielsen.

##### Visibilidad del estado del sistema — 5/5

El Inicio, los lotes y los pedidos muestran su estado con etiquetas de color, y la app avisa cuando no hay conexión.

<img src="images/capitulo4/Fig-01-panel-de-inicio.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-06-detalle-de-lote-alerta.png" width="250"> <img src="images/capitulo4/Fig-11-detalle-de-pedido.png" width="250"> <img src="images/capitulo4/Fig-19-inventario-sin-conexion.png" width="250">

**Evidencia:** Fig. 1, Fig. 4, Fig. 6, Fig. 11, Fig. 19.

**Mejora:** Mostrar la hora de la última actualización en el Inicio.

##### Relación entre el sistema y el mundo real — 5/5

Usa palabras del comerciante: "Vender", "Caja", "Boleta", "Yape / Plin", "Vence en 2 días".

<img src="images/capitulo4/Fig-09-metodo-de-pago.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-10-venta-registrada.png" width="250">

**Evidencia:** Fig. 9, Fig. 4, Fig. 10.

**Mejora:** Mostrar el precio por kilo junto al total en los productos por peso.

##### Libertad y control por parte del usuario — 4/5

Los formularios se pueden cerrar y eliminar un producto pide confirmación, pero el panel de rechazo de pago no tiene "Cancelar".

<img src="images/capitulo4/Fig-03-agregar-producto-errores.png" width="250"> <img src="images/capitulo4/Fig-21-confirmar-eliminacion.png" width="250"> <img src="images/capitulo4/Fig-12-rechazar-pago.png" width="250">

**Evidencia:** Fig. 3, Fig. 21, Fig. 12.

**Mejora:** Agregar "Cancelar" al panel de rechazo y "Deshacer" tras eliminar.

##### Consistencia y estándares — 5/5

Todas las pantallas usan la misma cabecera, barra inferior, botones y colores de estado.

<img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-16-centro-de-ayuda.png" width="250">

**Evidencia:** Fig. 2, Fig. 4, Fig. 16.

**Mejora:** Usar el mismo texto ("Guardar") en los botones de confirmación.

##### Prevención de errores — 5/5

Se bloquea guardar con campos vacíos, elegir fechas pasadas, vender sin stock y avanzar sin elegir plan.

<img src="images/capitulo4/Fig-03-agregar-producto-errores.png" width="250"> <img src="images/capitulo4/Fig-05-selector-de-fecha.png" width="250"> <img src="images/capitulo4/Fig-08-venta-stock-insuficiente.png" width="250"> <img src="images/capitulo4/Fig-14-planes-sin-seleccion.png" width="250">

**Evidencia:** Fig. 3, Fig. 5, Fig. 8, Fig. 14.

**Mejora:** Avisar si la fecha de vencimiento de un lote es muy cercana.

##### Reconocer antes que recordar — 5/5

El comerciante elige productos de listas, filtros o QR en vez de recordar nombres o códigos.

<img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-07-venta-peso-manual.png" width="250">

**Evidencia:** Fig. 2, Fig. 7.

**Mejora:** Mostrar los últimos productos vendidos al abrir el buscador.

##### Flexibilidad y eficiencia en el uso — 4/5

Se puede buscar por texto, voz o QR, vincular WhatsApp por código o QR y usar accesos directos.

<img src="images/capitulo4/Fig-01-panel-de-inicio.png" width="250"> <img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-20-vincular-whatsapp.png" width="250">

**Evidencia:** Fig. 1, Fig. 2, Fig. 20.

**Mejora:** Permitir aprobar varios pedidos a la vez.

##### Diseño estético y minimalista — 4/5

Las pantallas son limpias, pero el detalle del pedido junta demasiada información.

<img src="images/capitulo4/Fig-10-venta-registrada.png" width="250"> <img src="images/capitulo4/Fig-11-detalle-de-pedido.png" width="250">

**Evidencia:** Fig. 10, Fig. 11.

**Mejora:** Mostrar la trazabilidad del pedido plegada por defecto.

##### Ayuda a los usuarios a reconocer, diagnosticar y recuperarse de los errores — 5/5

Los errores dicen qué pasó y qué hacer, por ejemplo "Balanza no disponible, ingresa el peso manualmente".

<img src="images/capitulo4/Fig-07-venta-peso-manual.png" width="250"> <img src="images/capitulo4/Fig-08-venta-stock-insuficiente.png" width="250"> <img src="images/capitulo4/Fig-15-cobro-rechazado.png" width="250">

**Evidencia:** Fig. 7, Fig. 8, Fig. 15.

**Mejora:** Enlazar los errores de pago con su artículo de ayuda.

##### Ayuda y documentación — 4/5

Hay un centro de ayuda con buscador y artículos paso a paso, pero solo se llega desde "Más".

<img src="images/capitulo4/Fig-16-centro-de-ayuda.png" width="250"> <img src="images/capitulo4/Fig-17-articulo-de-ayuda.png" width="250">

**Evidencia:** Fig. 16, Fig. 17.

**Mejora:** Agregar un ícono de ayuda en la vinculación de WhatsApp.

#### 4.3.3.2. Arquitectura de información

Evaluación de qué tan fácil es encontrar, entender y usar la información.

##### Is it findable? — 5/5

Las cinco secciones están siempre en la barra inferior e Inventario tiene buscador.

<img src="images/capitulo4/Fig-01-panel-de-inicio.png" width="250"> <img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250">

**Evidencia:** Fig. 1, Fig. 2.

**Mejora:** Agregar un buscador general en el Inicio.

##### Is it accessible? — 4/5

Botones grandes y estados con texto además de color, aunque algunos textos son pequeños.

<img src="images/capitulo4/Fig-09-metodo-de-pago.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-22-preferencias.png" width="250">

**Evidencia:** Fig. 9, Fig. 4, Fig. 22.

**Mejora:** Agregar una opción para agrandar la letra.

##### Is it clear? — 5/5

Cada pantalla tiene un título y una acción principal; los montos se ven grandes.

<img src="images/capitulo4/Fig-09-metodo-de-pago.png" width="250"> <img src="images/capitulo4/Fig-10-venta-registrada.png" width="250">

**Evidencia:** Fig. 9, Fig. 10.

**Mejora:** Ninguna relevante.

##### Is it communicative? — 5/5

Cada acción muestra un mensaje breve y los avisos usan colores según su importancia.

<img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-19-inventario-sin-conexion.png" width="250">

**Evidencia:** Fig. 4, Fig. 19.

**Mejora:** Agregar una vibración corta al confirmar una venta.

##### Is it usable? — 4/5

Las tareas frecuentes toman pocos pasos, pero vincular WhatsApp requiere pasos fuera de la app.

<img src="images/capitulo4/Fig-07-venta-peso-manual.png" width="250"> <img src="images/capitulo4/Fig-20-vincular-whatsapp.png" width="250">

**Evidencia:** Fig. 7, Fig. 20.

**Mejora:** Agregar imágenes de cada paso de la vinculación.

##### Is it credible? — 4/5

Muestra boletas numeradas, trazabilidad de pedidos y el detalle del cobro.

<img src="images/capitulo4/Fig-11-detalle-de-pedido.png" width="250"> <img src="images/capitulo4/Fig-10-venta-registrada.png" width="250"> <img src="images/capitulo4/Fig-15-cobro-rechazado.png" width="250">

**Evidencia:** Fig. 11, Fig. 10, Fig. 15.

**Mejora:** Agregar una nota de pago seguro en el paso de la tarjeta.

##### Is it controllable? — 4/5

El comerciante confirma las acciones importantes y elige qué notificaciones recibir.

<img src="images/capitulo4/Fig-18-notificaciones.png" width="250"> <img src="images/capitulo4/Fig-21-confirmar-eliminacion.png" width="250">

**Evidencia:** Fig. 18, Fig. 21.

**Mejora:** Agregar "Deshacer" después de eliminar.

##### Is it valuable? — 5/5

Permite controlar stock, vencimientos, caja y pedidos de WhatsApp desde el celular.

<img src="images/capitulo4/Fig-01-panel-de-inicio.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-11-detalle-de-pedido.png" width="250">

**Evidencia:** Fig. 1, Fig. 4, Fig. 11.

**Mejora:** Mostrar en el Inicio los lotes que vencen esta semana.

##### Is it learnable? — 4/5

Las pantallas repiten los mismos patrones y hay artículos de ayuda paso a paso.

<img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-17-articulo-de-ayuda.png" width="250">

**Evidencia:** Fig. 2, Fig. 4, Fig. 17.

**Mejora:** Mostrar una guía corta la primera vez que se entra a cada módulo.

##### Is it delightful? — 4/5

La interfaz es ordenada y las pantallas de éxito dan sensación de logro.

<img src="images/capitulo4/Fig-10-venta-registrada.png" width="250"> <img src="images/capitulo4/Fig-01-panel-de-inicio.png" width="250">

**Evidencia:** Fig. 10, Fig. 1.

**Mejora:** Agregar pequeñas animaciones al registrar una venta.

#### 4.3.3.3. Inclusive design

Evaluación de los 7 principios de diseño inclusivo.

##### Principio 1: Proporciona experiencias comparables — 5/5

Se puede buscar por texto, voz o QR, y registrar el peso con balanza o a mano.

<img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-07-venta-peso-manual.png" width="250">

**Evidencia:** Fig. 2, Fig. 7.

**Mejora:** Agregar etiquetas de accesibilidad a los íconos.

##### Principio 2: Considera la situación del usuario — 5/5

Se usa con una mano, funciona sin internet y avisa con la app cerrada.

<img src="images/capitulo4/Fig-07-venta-peso-manual.png" width="250"> <img src="images/capitulo4/Fig-19-inventario-sin-conexion.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250">

**Evidencia:** Fig. 7, Fig. 19, Fig. 4.

**Mejora:** Agregar un modo de alto contraste.

##### Principio 3: Sé consistente — 5/5

Colores, botones y formularios funcionan igual en todos los módulos.

<img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250"> <img src="images/capitulo4/Fig-11-detalle-de-pedido.png" width="250"> <img src="images/capitulo4/Fig-16-centro-de-ayuda.png" width="250">

**Evidencia:** Fig. 2, Fig. 4, Fig. 11, Fig. 16.

**Mejora:** Unificar el texto de los botones de confirmación.

##### Principio 4: Deja al usuario mandar — 4/5

El comerciante elige tema, notificaciones y el motivo al rechazar un pago.

<img src="images/capitulo4/Fig-18-notificaciones.png" width="250"> <img src="images/capitulo4/Fig-22-preferencias.png" width="250"> <img src="images/capitulo4/Fig-12-rechazar-pago.png" width="250">

**Evidencia:** Fig. 18, Fig. 22, Fig. 12.

**Mejora:** Agregar "Cancelar" al panel de rechazo.

##### Principio 5: Ofrece opciones — 5/5

Varias formas de cobrar (efectivo, tarjeta, Yape, Plin) y de vincular WhatsApp.

<img src="images/capitulo4/Fig-09-metodo-de-pago.png" width="250"> <img src="images/capitulo4/Fig-20-vincular-whatsapp.png" width="250">

**Evidencia:** Fig. 9, Fig. 20.

**Mejora:** Permitir mostrar la boleta en pantalla para clientes sin WhatsApp.

##### Principio 6: Prioriza el contenido — 5/5

Lo más importante va primero: el total a cobrar y los lotes por vencer.

<img src="images/capitulo4/Fig-09-metodo-de-pago.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250">

**Evidencia:** Fig. 9, Fig. 4.

**Mejora:** Ninguna relevante.

##### Principio 7: Agrega valor — 5/5

Aprovecha la cámara, el micrófono y las notificaciones del celular.

<img src="images/capitulo4/Fig-02-lista-de-productos.png" width="250"> <img src="images/capitulo4/Fig-04-lotes-con-alerta.png" width="250">

**Evidencia:** Fig. 2, Fig. 4.

**Mejora:** Usar la cámara para fotografiar comprobantes en efectivo.

#### Resumen de puntajes

| Grupo                       | Criterios evaluados | Promedio |
| --------------------------- | ------------------- | -------- |
| Heurísticas de usabilidad   | 10                  | 4.6 / 5  |
| Arquitectura de información | 10                  | 4.4 / 5  |
| Inclusive design            | 7                   | 4.9 / 5  |

En general, la app móvil obtiene buenos resultados en visibilidad del estado, prevención de errores y uso en el contexto real del comerciante. Las principales oportunidades de mejora son agregar "Cancelar" y "Deshacer", simplificar el detalle del pedido, agrandar la letra y guiar mejor la vinculación de WhatsApp.
