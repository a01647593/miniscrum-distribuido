# MiniScrum Distribuido

## Objetivo

MiniScrum Distribuido es una aplicacion web distribuida para gestionar tareas Scrum, predecir puntos con un servicio de Python y guardar la informacion en MySQL mediante un API Gateway en Node.js.

## Arquitectura

Navegador -> Node Gateway -> PHP API -> MySQL
Navegador -> Node Gateway -> Python ML API

## Servicios

- gateway: frontend y API Gateway.
- php-api: CRUD de tareas.
- python-ml: prediccion de puntos Scrum.
- mysql: base de datos relacional.

## Endpoints principales

- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/:id/status
- POST /api/predict

## Base de datos

Tabla principal: tasks.

## Como ejecutar localmente

docker compose up --build

## URL desplegada

(http://miniscrumdistribuido-ayhan-docker-compos-b1d6ee-10-14-255-90.traefik.me/)

## Evidencias

Agregar capturas de:
- aplicacion funcionando
- tareas guardadas
- contenedores activos
- repositorio con commits

## Retrospectiva

Que salio bien: la aplicacion quedo separada por servicios y el flujo entre frontend, API Gateway, PHP, Python y MySQL funciono correctamente.

Que fue dificil: arreglar los errores de deploy en dokploy

Que mejoraria: agregar mas validaciones, mejor manejo de errores y mas funcionalidades para la gestion de tareas.


1. Por que el navegador no se conecta directamente a MySQL?

Porque MySQL no expone una interfaz web segura para el navegador, el navegador debe hablar con una API que valide y controle el acceso a los datos.

2. Que ventaja tiene separar el servicio PHP del servicio Python?

Porque cada servicio cumple una responsabilidad distinta: PHP gestiona el CRUD y Python hace la predicción. Eso facilita mantenimiento y cambios independientes.

3. Que funcion cumple el API Gateway?

Recibe las peticiones del navegador y las dirige al servicio correcto, ya sea PHP o Python.

4. Que pasaria si el servicio Python deja de funcionar?

Fallaría la predicción de puntos Scrum, pero el CRUD de tareas podría seguir funcionando si PHP y MySQL siguen activos.

5. Que diferencia hay entre ejecutar localmente con Docker Compose y desplegar en Dockploy?

Localmente se usa Docker Compose para probar y desarrollar en la computadora, en Dockploy se despliega en un servidor remoto con una URL pública.

6. Que parte del sistema representa la capa de datos?

MySQL

7. Que parte representa la capa de presentacion?

El frontend servido por el Gateway

8. Que parte representa la logica de negocio?

Principalmente PHP para el CRUD y Python para la predicción, el Gateway coordina el acceso entre ambos.

