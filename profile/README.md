# GARZ · PinEat 🍽️

**PinEat** es una red social gastronómica: los usuarios publican **recetas**, **reseñas** de restaurantes y **eventos**, se unen a **grupos** e interactúan con likes y comentarios.

La desarrolló el grupo **GARZ** como proyecto integrador de 3.º BH en la Escuela Superior de Informática (ESI, UTU), Uruguay, 2024. Abarca todo el ciclo: análisis y diseño, base de datos, backend con microservicios, frontend, infraestructura y un plan de empresa.

## Arquitectura

```mermaid
flowchart LR
    FE["Frontend<br/>diseno-web"] --> U["api-usuarios<br/>:8003"]
    FE --> P["api-posts<br/>:8002"]
    FE --> G["api-grupos<br/>:8001"]
    BO["Backoffice<br/>:8004"] --> DB[("MySQL<br/>pineatDB")]
    U --> DB
    P --> DB
    G --> DB
```

## Repositorios

| Repo | Qué es | Tecnologías |
|---|---|---|
| [diseno-web](https://github.com/garz-org/diseno-web) | Frontend de la red social, en español e inglés | HTML, CSS, JavaScript, jQuery |
| [api-usuarios](https://github.com/garz-org/api-usuarios) | Registro, login OAuth2, perfiles y amistades | Laravel 8, Passport |
| [api-posts](https://github.com/garz-org/api-posts) | Publicaciones, comentarios, likes, eventos y reseñas | Laravel 8 |
| [api-grupos](https://github.com/garz-org/api-grupos) | Grupos, roles y miembros | Laravel 8 |
| [backoffice](https://github.com/garz-org/backoffice) | Panel de administración con ABM de todo el sistema | Laravel 8, Blade |
| [pineatDB](https://github.com/garz-org/pineatDB) | Modelo de datos, datos de prueba y permisos | MySQL |
| [docker](https://github.com/garz-org/docker) | Entorno completo con un solo comando | Docker Compose |
| [ansible](https://github.com/garz-org/ansible) | Aprovisionamiento del servidor y respaldos automáticos | Ansible, cron, Google Cloud Storage |
| [centOS7](https://github.com/garz-org/centOS7) | Instalación y configuración del servidor | CentOS 7, Kickstart |

La organización de las tareas está en el [tablero del proyecto](https://github.com/orgs/garz-org/projects/1/views/1).

## Equipo

| Integrante | Rol | Trabajo principal |
|---|---|---|
| **Anna Mourelle** | Coordinadora | Infraestructura (Ansible, Docker), APIs, backoffice, frontend y base de datos |
| **Zoé Cardoso** | Sub-coordinadora | Frontend, organización del tablero del proyecto y plan de empresa (Formación Empresarial) |
| **Gonzalo Gaite** | Miembro | Base de datos y documentación de Análisis y Diseño de Aplicaciones |
