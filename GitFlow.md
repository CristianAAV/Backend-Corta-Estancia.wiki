| Nombre del Repositorio | Ubicación | Propósito Repositorio |
| --- | --- | --- |
| MISW4201-202411-Backend-Grupo17 | [« Ubicación » ](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo17/wiki/GitFlow)| Desarrollar el código fuente del backend de la aplicación |
| MISW4201-202411-Frontend-Grupo17 | [« Ubicación » ](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo17)| Desarrollar el código fuente del frontend de la aplicación |



### Ramas

| Nombre Rama | Propósito |
| --- | --- |
| Master / Main | Esta rama contiene el paquete de funcionalidades entregadas al cliente. |
| Release | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente. Aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código. |
| Develop | En esta rama se integran los cambios desarrollados en cada feature. |


### Acuerdos

| Acción | Quién | Cuándo | Dónde |
| --- | --- | --- | --- |
| **Crear Rama** | Cualquier Miembro del Equipo | Al iniciar una nueva tarea | Localmente en la máquina del miembro del equipo |
| **Uso de Nomenclatura de Ramas** | Todos los Miembros del Equipo | Durante todo el ciclo de desarrollo | Localmente en la máquina de cada miembro del equipo |
| **Realizar Merge en Desarrollo** | Cualquier Miembro del Equipo | Después de completar desarrollo en una rama | Remoto |
| **Realizar Merge en Release** | Responsable de Liberaciones | Después de completar pruebas en una release | Remoto |
| **Realizar Merge en Master (Producción)** | Responsable de Liberaciones | Después de completar pruebas y aprobación | Remoto |
| **Realizar Pull Request** | Cualquier Miembro del Equipo | Antes de realizar un merge | Remoto |
| **Buenas Prácticas en Commits** | Todos los Miembros del Equipo | Durante todo el ciclo de desarrollo | Localmente en la máquina de cada miembro del equipo. |

### Buenas Prácticas para Commits

| **Buenas Prácticas** | **Ejemplo de Commit** | **Descripción** |
| --- | --- | --- |
| **1. Legibilidad Descriptiva** | `git commit -m "Agregar función de autenticación"` | Los mensajes de commit deben ser claros y descriptivos, proporcionando información sobre el cambio realizado. |
| **2. Relacionados con la Tarea** | `git commit -m "Corregir validación de formularios"` | Cada commit debe estar vinculado directamente a una tarea o funcionalidad específica, facilitando el seguimiento del progreso del proyecto. |
| **3. Tamaño Moderado** | `git commit -m "Refactorizar función de ordenamiento"` | Los commits deben ser de tamaño moderado, abordando una única tarea o funcionalidad para mantener el historial de cambios coherente. |
| **4. Evitar Cambios Innecesarios** | `git commit -m "Eliminar código no utilizado"` | Se deben evitar commits que incluyan cambios irrelevantes o no relacionados con la tarea actual, manteniendo la coherencia en el historial de cambios. |
| **5. No Subir Código con Errores** | `git commit -m "Corregir bug de acceso no autorizado"` | Antes de realizar un commit, es esencial asegurarse de que el código compile correctamente y pase todas las pruebas para evitar subir cambios con errores. |


### Convenciones para el nombramiento de las ramas

- **Feature:** `feature/nombre-descriptivo`
- **Fix:** `fix/nombre-descriptivo`
- **Hotfix:** `hotfix/nombre-descriptivo`
- **Release:** `release/version-numero`
- **Chore:** `chore/nombre-descriptivo`
- **Test:** `test/nombre-descriptivo`
- **Docs:** `docs/nombre-descriptivo`

| Nombre de la Rama | Propósito |
| --- | --- |
| `feature/nueva-funcionalidad` | **Feature:** Implementación de una nueva funcionalidad basada en el "nombre-descriptivo". Por ejemplo, en esta rama se estaría trabajando en la adición de una nueva funcionalidad al sistema. |
| `fix/correccion-error-formulario` | **Fix:** Corrección de un error específico relacionado con la validación de formularios. La rama aborda y soluciona problemas específicos relacionados con el formulario en la aplicación. |
| `hotfix/correccion-error-produccion` | **Hotfix:** Corrección urgente de un error crítico en producción. La rama se crea para solucionar inmediatamente un bug grave que afecta la estabilidad del sistema en el entorno de producción. |
| `chore/actualizacion-dependencias` | **Chore:** Tareas rutinarias o de mantenimiento, como la actualización de dependencias del proyecto. La rama podría implicar la actualización de bibliotecas externas utilizadas en el proyecto. |
| `test/agregar-pruebas-unitarias` | **Test:** Adición de pruebas unitarias al código existente para mejorar la cobertura. La rama se utiliza para agregar pruebas unitarias y mejorar la calidad del código. |
| `docs/actualizacion-documentacion` | **Docs:** Actualización de la documentación basada en el "nombre-descriptivo". Por ejemplo, esta rama se usaría para reflejar cambios en la documentación relacionada con la API del sistema. |


