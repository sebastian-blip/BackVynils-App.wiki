## Conclusiones Comparativas de Rendimiento: Pixel 8 vs. Pixel 9 Pro

Este documento presenta una comparación del rendimiento de la aplicación en dispositivos Pixel 8 y Pixel 9 Pro, basada en el análisis de Heap Dumps (memoria) y CPU Traces (uso del procesador).

### Pixel 8 Memoria 

![Pixel 8 Memoria](https://github.com/user-attachments/assets/b6c6541b-6437-4aa3-9857-54d4c295d38a)

### Pixel 9 Memoria 

![Pixel 9 Memoria](https://github.com/user-attachments/assets/267aad15-5792-4a8b-b457-5ce13425f07b)



### Análisis de Memoria (Heap Dumps)

* **Tamaño del Heap:** El tamaño total del heap asignado a la aplicación fue consistente entre ambos dispositivos: ~1.45 GB en el Pixel 8 y ~1.41 GB en el Pixel 9 Pro. Esto sugiere una gestión de memoria base similar en ambos modelos.

* **`EmojiCompat`:** La biblioteca `androidx.emoji2.text.EmojiCompat` mostró un uso de memoria retenida idéntico de aproximadamente 352 MB en ambos dispositivos, señalándola como un área clave para la optimización. La alta retención constante sugiere que la forma en que se cargan o gestionan los recursos de emojis podría ser ineficiente.


* **Jetpack Compose:** El uso de memoria asociado a las clases de Jetpack Compose fue comparable entre ambos dispositivos, lo que sugiere un patrón de uso de la interfaz de usuario similar. Es importante seguir las mejores prácticas de gestión del estado en Compose para evitar la retención innecesaria de objetos.

### Pixel 8 Cpu

![cpupixel8](https://github.com/user-attachments/assets/40ddb34a-aed6-496c-a82a-1af21f1590ad)

### Pixel 9 Cpu

![pixel9procou](https://github.com/user-attachments/assets/6ae603de-b3d6-4816-a05c-271bec37947c)


### Conclusiones Comparativas: CPU (CPU Traces) - Pixel 8 vs. Pixel 9 Pro:

* **Patrones de Uso del CPU: Basándonos en las capturas que me mostraste, ambos dispositivos mostraron actividad en el hilo principal ("Main") y en otros hilos del sistema y de trabajo.

* **Duración de la Grabación: La duración de la grabación del Pixel 9 Pro (51.39 segundos) fue ligeramente mayor que la del Pixel 8 (alrededor de 41.78 segundos). Esto significa que la traza del Pixel 9 Pro podría contener más eventos y un panorama más extenso del uso del CPU durante un período más largo.


### Resumen Comparativo y Próximos Pasos Generales

* **Memoria**: El uso de memoria general parece similar entre el Pixel 8 y el Pixel 9 Pro, La optimización de EmojiCompat probablemente beneficiaría a ambos dispositivos por igual.

* **Cpu**: La visualización de la línea de tiempo del uso del CPU tanto en el Pixel 8 como en el Pixel 9 Pro no revela picos de uso sostenido y extremadamente altos en el hilo principal que indiquen problemas graves de rendimiento a primera vista. Ambos dispositivos muestran actividad en el hilo principal ("Main") que corresponde probablemente a la interacción con la interfaz de usuario, así como actividad en otros hilos de fondo.
