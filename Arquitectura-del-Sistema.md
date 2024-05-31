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
## [Planificacion](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/wiki/Visi%C3%B3n-del-proyecto)

## Arquitectura - Sprint 1

### Diagrama de Contexto

![contexto](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/assets/142269475/c31ed3b7-792d-47ca-bbed-83034cc5eca8)
### Diagrama de Navegacion

![navegacion](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/assets/142269475/79550dd7-87c4-4751-bf57-f8d2fc14df38)

### Diagrama de Clases (dominio)

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/assets/142316997/c4d61882-9582-40b8-806d-7bd2e55a601a)

### Diagrama Componente - conector

![diagrama_componentes](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/assets/142353132/1d099d46-6e5e-47d9-8b95-656d5801fe4f)

### Diagrama de Despliegue

![Diagrama de despliegue corta estancia SEMANA III drawio](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/assets/142238841/9f3bbcb1-69f2-4ea4-a4f2-a797d8097d98)

## Control de cambios
Formato ejemplo para control de cambios:
| ID | C1 |
|-|-|
| Tipo | Tecnología |
| Cambio | Disponer servicios REST para aplicaciones móviles. |
| Impacto | Ajuste de las rutas de la aplicación para evitar conflictos. |
| Decisión | Hacer uso de API RestDjango que tiene un set de URL propias. |

