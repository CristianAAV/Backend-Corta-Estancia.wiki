## Arquitectura de referencia - inicial

La arquitectura de referencia se encuentra descrita en el siguiente documento:
* [MISW-DA-ArquitecturaReferencia.pdf](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/files/14157751/MISW-DA-ArquitecturaReferencia.pdf)

## [Información del equipo](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/wiki)

## Contexto del problema

Con el auge en los últimos 10 años de las rentas de corta estancia (propiedades que se alquilan a través de plataformas como Airbnb o Booking) ha surgido una nueva actividad que es la administración del alquiler de estas propiedades. Los propietarios de las propiedades delegan en un administrador toda la gestión y la logística que se requiere para prestar un buen servicio a sus clientes.

4201Software quiere participar en una ronda de inversión y esto requiere evolucionar “Corta estancia” para convertirlo en un Producto Mínimo Viable (MVP, por sus siglas en inglés) completamente usable y funcional. Esto implica incluir nuevas funcionalidades, mejorar la interfaz web y la navegación entre pantallas para cautivar a posibles inversionistas. 4201Software ha decidido contactar a la Universidad de los Andes con el fin de conseguir un equipo que le ayude a mejorar su aplicación y lograr su objetivo de presentarse a la ronda de inversión.

La evolución de la aplicación debe permitir lograr los siguientes objetivos:

* Mejorar la interfaz gráfica de la aplicación
* Agregar a la aplicación la planificación del mantenimiento de las propiedades
* Agregar un módulo para que los dueños de propiedades puedan consultar la información de su propiedad
* Mejorar el módulo de ingresos y gastos

## Requerimientos
Dentro del siguiente Enlace encontraremos el [Product Backlog](https://cristian-aav.atlassian.net/jira/software/c/projects/CE1/boards/2/backlog) del proyecto. 
## [Planificacion](https://github.com/CristianAAV/Backend-Corta-Estancia/wiki/Visión-del-proyecto)

## Arquitectura - Sprint 1

### Diagrama de Contexto

![image](https://github.com/CristianAAV/Backend-Corta-Estancia/assets/142316997/bee218e0-b225-40e8-b66a-4b417629d56f)


### Diagrama de Navegacion

![image](https://github.com/CristianAAV/Backend-Corta-Estancia/assets/142316997/0f11e2b0-61bd-4e62-b9b9-69851696af7c)


### Diagrama de Clases (dominio)

![image](https://github.com/CristianAAV/Backend-Corta-Estancia/assets/142316997/2202a1f5-5cf1-4286-a47d-bb1da4cd852f)

### Diagrama Componente - conector

![image](https://github.com/CristianAAV/Backend-Corta-Estancia/assets/142316997/857c6c59-b6dc-43ff-9298-5889647d7143)


### Diagrama de Despliegue


![image](https://github.com/CristianAAV/Backend-Corta-Estancia/assets/142316997/18c94547-9dc3-4e0a-96ad-cc48f176caec)


## Control de cambios
Formato ejemplo para control de cambios:
| ID | C1 |
|-|-|
| Tipo | Tecnología |
| Cambio | Disponer servicios REST para aplicaciones móviles. |
| Impacto | Ajuste de las rutas de la aplicación para evitar conflictos. |
| Decisión | Hacer uso de API RestDjango que tiene un set de URL propias. |

