## Tabla de contenido
- [Diagrama de clases](#diagrama-de-clases)
- [Diagrama de paquetes](#diagrama-de-paquetes)
- [Diagrama de componentes](#diagrama-de-componentes)

## Diagrama de clases

<a href="https://github.com/user-attachments/assets/ce788db2-ab4f-4715-9b7a-b8992c270234"> <img width="1200" alt="image" src="https://github.com/user-attachments/assets/ce788db2-ab4f-4715-9b7a-b8992c270234" /> </a>

> Para ver una versión más agrandada del diagrama, dar click en la imagen.

Este diagrama describe la relación entre las distintas clases que hacen parte de la aplicación Vinilos, mediante el patrón MVVM. Aquí se puede observar la organización del código en capas con responsabilidades separadas: los Fragments muestran la información y capturan interacciones del usuario, los ViewModels actúan como puente exponiendo datos reactivos mediante LiveData, los Repositories abstraen el origen de los datos, y los RemoteDataSources junto con los ApiServices ejecutan las llamadas HTTP al backend. Esta separación garantiza que cada capa solo conozca a su inmediata adyacente, haciendo el código más mantenible, testeable y escalable.

Algunas convenciones se listan a continuación:

| Ícono | Significado |
|-------|-------------|
| <img width="23" alt="image" src="https://github.com/user-attachments/assets/7e98d426-5316-4597-bf47-717b803c48f1" /> | Clase |
| <img width="23" alt="image" src="https://github.com/user-attachments/assets/88ffc614-869f-47ef-a9e8-bd849c771f17" /> | Interfaz |
| <img width="23" alt="image" src="https://github.com/user-attachments/assets/59bb5eec-f3af-48cc-8aa1-07805a237ef6" /> | Enumeración |

Se debe tener en cuenta que aquellas clases en color azul son las que serán desarrolladas en el Sprint 2, y la clase en color morado será modificada. Además, es importante mencionar que no necesariamente todos los métodos o atributos van a ser implementados en esta fase: todo lo relacionado al _detalle_ de un coleccionista está programado para el Sprint 3, y solo los componentes necesarios para el listado de coleccionistas están planeados para el Sprint 2.

## Diagrama de paquetes
<img width="751" height="611" alt="packages" src="https://github.com/user-attachments/assets/70b1198f-b064-417f-86d7-8e64cefc1a1a" />

## Diagrama de componentes
<img width="1119" height="452" alt="components" src="https://github.com/user-attachments/assets/108511fc-9019-4594-9ae5-61baaf6d0759" />
