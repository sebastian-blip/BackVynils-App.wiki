| Nombre                         | Ubicación (url/directorio)                                      | Propósito                                                                     |
|---------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------|
| BackVynils-App        | https://github.com/sebastian-blip/BackVynils-App | Gestionar los cambios y avances del código del proyecto del curso             |
| Repositorio local de desarrollo | /ruta/al/repositorio/decadamiembro/BackVynils-App                  | Gestionar los cambios y avances del código que se hagan localmente            |



| Nombre rama  | Propósito  |
|-------------|---------------------------------------------------------------------------------------------|
| main        | Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios. |
| develop     | Contiene el código en desarrollo e integración. Todas las funcionalidades se integran aquí mediante “pull requests” aprobados tras revisión de código y pruebas locales. |
| release     | Preparar y estabilizar una nueva versión del proyecto antes de su liberación. Antes de pasar a esta rama, se deben ejecutar pruebas en diferentes versiones de dispositivos y APIs de Android. |
| feature/*   | Se usa para desarrollar nuevas funcionalidades. Cada rama parte de develop y, una vez lista, se integra a develop mediante “squash and merge” tras aprobación del equipo. |
