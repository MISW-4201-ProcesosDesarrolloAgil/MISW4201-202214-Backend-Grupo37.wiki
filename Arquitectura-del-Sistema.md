# Arquitectura del Sistema

Se define como equipo que solo el líder de desarrollo se encargará de la creación, la manipulación y la gestión de las ramas,
 para esto se deberán crear las ramas indicadas en la sección de [Flujo de Trabajo](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo37/wiki/Flujo-de-Trabajo ).
### [Tablero de Jira](https://misodreamteam.atlassian.net/jira/software/c/projects/MDT/boards/2/backlog?view=detail&selectedIssue=MDT-15&issueLimit=100)

### Información del equipo de desarrollo 

|Proyecto|Grupo|
|--------|-------|
|E-Porra| Grupo 37|

### Integrantes
|Nombre|Rol|
|------|---|
|Juan David Portilla Montealegre |Product Owner |
|Vladimir Alexander Yirsa Aperador|Scrum Master |
|Andrés Eduardo Cárdenas Jaramillo|Desarrollador Senior Backend |
|Juan Sebastian Sanchez L.|Desarrollador Senior Backend |

### Contexto del Problema 

E-Porra es una compañía que ofrece servicios de casa de apuestas a través de una plataforma computacional para escritorio, la cual ofrece como principal modelo de negocio realizar apuestas en deportes de tipo carrera donde no hay marcadores y existe un podio del primer lugar al tercero si él caso. Dado lo anterior la organización de E-Porra ha pensado en aumentar la cantidad de clientes a los que su servicio les llega, por lo tanto, se requiere ofrecer nuevas formas de capturar clientes para lo cual las directivas de la compañía deciden que se debería construir una nueva plataforma que esté abierta a todo el público en la web ofreciendo así, las mismas características de la plataforma actual y además de ello se debería apostar a otro tipo de eventos como aquellos donde se da el ganador a través de un marcador ya que allí se encuentra un grupo grande deportes y eventos deportivos que a su vez ayudaran a aumentar la cantidad de clientes de manera orgánica, ofreciendo nuevos servicios que le permitan a E-porra crecer. 

El objetivo principal de este proyecto es la migración o la transferencia tecnológica de una aplicación de escritorio a una plataforma web, y una aplicación móvil donde el cliente pueda apostar desde cualquier lugar y en cualquier momento sin ninguna restricción. Para lo anterior se requiere rediseñar la plataforma de escritorio que existe en la actualidad con el fin de construir una plataforma que esté disponible 24/7.  

La primera fase de este proyecto será realizar la migración de todas las características de la plataforma de escritorio a la plataforma web, agregando la posibilidad de apostar a eventos deportivos tipo marcador. 

### [Requerimientos](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo37/wiki/Requerimientos)
#### Requerimientos Funcionales
- El sistema permitirá al usuario administrador ver una pantalla principal con la descripción de “E-porra”. 
- El sistema permitirá al usuario administrador ver un listado de eventos deportivos que tiene registrados. 
- El sistema permitirá al usuario administrador crear, editar, terminar o borrar un evento deportivo. 
- El sistema permitirá al usuario administrador registrar un competidor con el nombre y la probabilidad que tiene de ganar el evento deportivo (un valor entre 0 y 1) 
- El sistema permitirá al usuario administrador ver el detalle de un evento deportivo. 
- El sistema permitirá al usuario administrador crear una apuesta asociada a un evento deportivo, ingresando el valor apostado, el nombre del apostador, y el competidor al que le aposto. 
- El sistema permitirá al usuario administrador ver, crear, editar, o eliminar una apuesta. 
- El sistema permitirá al usuario administrador marcar un evento deportivo como terminado. 
#### Requerimientos No Funcionales
- El backend del sistema debe desarrollarse en Python y Flask. 
- El frontend del sistema debe desarrollarse en Angular.
- El manejador de versiones del sistema debe ser en Git. 
- El repositorio remoto del sistema debe estar en Github. 
- Los Manejadores de integración continua del sistema deben ser Github-Actions, y Jenkins. 
- La documentación del sistema debe estar en la wiki de Github. 
- La gestión del proyecto del sistema debe estar en Jira. 

### Control de Cambios

|ID|Tipo|Cambio|Impacto|Decision|Fecha|
|----|---|-----|-------|--------|------|
|C1| Arquitectura | Cambio en la vista de informacion | Medio | Se realizaron varios cambios en donde se tenia en cuenta el nuevo modelo de base de datos para poder manejar el aplicativo de E-Porra, ya que habian unas clases que no eran necesarias y se decisio quitar, ademas de modificar unas relaciones existentes| 2022-09-03|


### Estructura de Arquitectura General
- [Arquitectura - Inicial](https://uniandes-my.sharepoint.com/:w:/g/personal/js_sanchezl12_uniandes_edu_co/EVgYcX9s1_5NoD-JtZ-h-yEBABYwusHSnbG9ZnmhyO9SQA?e=Izhc7m)
- Arquitectura - Sprint 1
- Arquitectura - Sprint 2
- Arquitectura - Sprint 3