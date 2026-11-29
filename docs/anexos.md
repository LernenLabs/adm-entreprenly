# Anexos

Esta sección reúne las evidencias de las cuatro entregas de **Entreprenly**. Los anexos incluyen el informe, los artefactos de diseño y planificación, los repositorios, los servicios desplegados y los videos finales del TB2.

## Anexo A — Repositorio del Project Report

Repositorio utilizado por Lernen Labs para la elaboración colaborativa del informe y el registro de contribuciones del AV1 al TB2:

Enlace: https://github.com/LernenLabs/adm-entreprenly

## Anexo B — Registro de entrevistas de needfinding

Grabación de las entrevistas realizadas a los segmentos objetivo de comerciantes y clientes finales, reutilizadas y revisadas para el contexto móvil de Entreprenly:

Enlace: https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a972_upc_edu_pe/IQBA6K2q8EbuRLHJ6wHhv5MRAdAfXThRK4dopwDyqkN16uI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=gqzS76

## Anexo C — Impact Mapping

Mapa de impacto elaborado en UXPressia para relacionar el objetivo de negocio, los segmentos Comerciante y Cliente final, los impactos esperados, los entregables móviles y las User Stories:

Enlace: https://uxpressia.com/w/ZwzpS/i/Is5FJ?impactView=impact-map&tagId=noTag

La versión exportada empleada en el informe está disponible en [Impact_Mapping_Mobile.png](images/capitulo2/Impact_Mapping_Mobile.png).

## Anexo D — Artefactos del Bounded Context Profile

Diagramas descritos en la sección 2.6.1:

- [Diagrama de componentes de Profile](images/capitulo2/profile-component.png).
- [Diagrama de clases de Profile](images/capitulo2/profile-class-diagram.svg).
- [Diagrama de base de datos con énfasis en Profile](images/capitulo2/profile-database-diagram.png).

## Anexo E — Artefactos del Bounded Context Inventory

Diagramas descritos en la sección 2.6.2:

- [Diagrama de componentes de Inventory](images/capitulo2/inventory-component.png).
- [Diagrama de clases de Inventory](images/capitulo2/inventory-class-diagram.svg).
- [Diagrama de base de datos con énfasis en Inventory](images/capitulo2/inventory-database-diagram.png).

## Anexo F — Artefactos de diseño estratégico

Principales diagramas utilizados para representar la identificación, interacción y arquitectura de los Bounded Contexts de Entreprenly:

- [Big Picture EventStorming](images/capitulo2/paso4.svg).
- [Unión de Bounded Contexts](images/capitulo2/Entreprenly%20Open%20Source%20-%20BC%20union.jpg).
- [Software Architecture Context Level Diagram](images/capitulo2/structurizr-104049-EntreprenlySystemContext.png).

## Anexo G — Diseño en Figma

Archivo compartido del producto: [Entreprenly en Figma](https://www.figma.com/design/aZv1YLCkMN17TLsgGsDJdR/Entreprenly?node-id=0-1&t=AdJBMXva6dlVX206-1).

Enlace: https://www.figma.com/design/aZv1YLCkMN17TLsgGsDJdR/Entreprenly?node-id=0-1&t=AdJBMXva6dlVX206-1

El archivo reúne en un mismo enlace los artefactos de diseño del equipo: la referencia inicial, los wireframes, mock-ups, wireflows, user flows y el prototipo de la aplicación móvil por Bounded Context, así como las referencias de la Landing Page. Para Profile se incluyen las HUs US-62 a US-69; la selección del Sprint 1 comprende US-62, US-63, US-67 y US-68.

## Anexo H — Repositorios de implementación

URL del Repositorio de Landing Page: https://github.com/LernenLabs/adm-entreprenly-landing

URL del Repositorio del Frontend: https://github.com/LernenLabs/adm-entreprenly-frontend

URL del Repositorio de la App Flutter para Clientes: https://github.com/LernenLabs/adm-entreprenly-flutter

URL del Repositorio del Backend: https://github.com/LernenLabs/adm-entreprenly-backend

URL del Repositorio del WhatsApp Bridge: https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge

Estos repositorios constituyen la referencia de código del curso actual. El dashboard para comerciantes utiliza Kotlin y Jetpack Compose. La app para clientes finales utiliza Flutter. La landing y el backend se adaptan de los proyectos existentes. La documentación del backend registra [Render como URL del servicio](https://adm-entreprenly-backend.onrender.com) y [Swagger UI como referencia de sus contratos](https://adm-entreprenly-backend.onrender.com/swagger-ui.html).

El WhatsApp Bridge utiliza Node.js, Express y whatsapp-web.js para vincular las cuentas de los comerciantes, recibir mensajes y comprobantes y entregar las respuestas del backend. Su [guía de despliegue](https://github.com/LernenLabs/adm-entreprenly-whatsapp-bridge/blob/main/DEPLOY.md) describe Docker y la conexión del backend mediante un túnel HTTPS. La configuración y los contratos se detallan en 4.1.4 y 4.2.1.7.

## Anexo I — Referencia del proyecto anterior

Informe utilizado como antecedente de marca, diseño y estructura documental: [daop-entreprenly](https://github.com/Kauflink/daop-entreprenly). Sus fechas, integrantes y resultados de sprints corresponden al curso anterior; la planificación y las responsabilidades actuales se documentan en el capítulo IV del presente informe.

## Anexo J — Product Backlog y Sprint Backlogs en Miro

Tablero utilizado por Lernen Labs para gestionar el Product Backlog y el seguimiento de los sprints:

Enlace: https://miro.com/app/board/uXjVEel-fbI=/

El tablero contiene el Product Backlog descrito en la sección 2.4.3, el Sprint Backlog 1 y la tabla de Work-items del Sprint 1 vinculada a cada HU, descritos en la sección 4.2.1.3. Las siguientes capturas documentan la planificación de los sprints 2 y 3 y sustentan su asignación en el Product Backlog.

<p align="center">
  <img src="images/capitulo2/sprint-backlog-2-miro.png" alt="Sprint Backlog 2 en Miro con las 30 HUs planificadas" width="800"/>
</p>

**Sprint 2:** 30 HUs y 73 story points, distribuidos entre Profile e Inicio, Inventory, Chatbot, Subscription y Sales con backend. Las historias se registran en estado To Do.

<p align="center">
  <img src="images/capitulo2/sprint-backlog-3-miro.png" alt="Sprint Backlog 3 en Miro con las 21 HUs planificadas" width="535"/>
</p>

**Sprint 3:** 21 HUs y 57 story points, distribuidos entre Inicio, soporte y navegación, Inventory, Chatbot, Subscription y backend. Las historias se registran en estado To Do.

## Anexo K — Servicios desplegados y aplicaciones de prueba

URL de la Landing Page: https://lernenlabs.github.io/adm-entreprenly-landing/

URL del Backend: https://adm-entreprenly-backend.onrender.com

URL de la documentación del Backend (Swagger UI): https://adm-entreprenly-backend.onrender.com/swagger-ui.html

Las compilaciones de prueba son [Entreprenly v1.1.4 (6)](https://console.firebase.google.com/project/entreprenly-4c163/appdistribution/app/android:online.entreprenly.app/releases/2c498uee7cn0o) y [Entreprenly Compras v1.0.4 (5)](https://console.firebase.google.com/project/entreprenly-4c163/appdistribution/app/android:online.entreprenly.compras/releases/4a5n0ij3kp2n8). Para las cuentas invitadas, Firebase ofrece acceso a [Entreprenly](https://appdistribution.firebase.google.com/testerapps/1:237681864803:android:90a8753545eef3327ec856/releases/2c498uee7cn0o) y [Entreprenly Compras](https://appdistribution.firebase.google.com/testerapps/1:237681864803:android:ddd3f58ae6602c667ec856/releases/4a5n0ij3kp2n8). La sección [4.2.3.8 Software Deployment Evidence](capitulo-4.md#4238-software-deployment-evidence-for-sprint-review) documenta la distribución.

## Anexo L — Videos finales de la entrega TB2

- [About the Product de Entreprenly](https://youtu.be/NyaOmaPSD3Q)
- [About the Team de Lernen Labs](https://www.youtube.com/watch?v=9vSLhR4D2Oo)
- [App Validation de Entreprenly](https://youtu.be/we8-5CimAjA)
