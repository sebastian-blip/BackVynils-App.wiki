## Conclusiones Comparativas de Rendimiento: Pixel 8 vs. Pixel 9 Pro

Este documento presenta una comparación del rendimiento de la aplicación en dispositivos Pixel 8 y Pixel 9 Pro, basada en el análisis de Heap Dumps (memoria) y CPU Traces (uso del procesador).

### Pixel 8 Memoria 

![Pixel 8 Memoria](https://github.com/user-attachments/assets/b6c6541b-6437-4aa3-9857-54d4c295d38a)

### Pixel 9 Memoria 

![Pixel 9 Memoria](https://github.com/user-attachments/assets/267aad15-5792-4a8b-b457-5ce13425f07b)



### Análisis de Memoria (Heap Dumps)

* **Tamaño del Heap:** El tamaño total del heap asignado a la aplicación fue consistente entre ambos dispositivos: ~1.45 GB en el Pixel 8 y ~1.41 GB en el Pixel 9 Pro. Esto sugiere una gestión de memoria base similar en ambos modelos.

* **`EmojiCompat`:** La biblioteca `androidx.emoji2.text.EmojiCompat` mostró un uso de memoria retenida idéntico de aproximadamente 352 MB en ambos dispositivos, señalándola como un área clave para la optimización. La alta retención constante sugiere que la forma en que se cargan o gestionan los recursos de emojis podría ser ineficiente.

* **`LoadedApk`:** Se observó una diferencia significativa en la memoria retenida por `android.app.LoadedApk`. El Pixel 9 Pro retuvo ~35.5 MB, mientras que el Pixel 8 solo ~11.1 MB. Esta variación podría deberse a diferencias en la implementación del sistema operativo, la gestión de procesos o el estado específico de la aplicación en el momento de la captura en cada dispositivo. Si el alto consumo en el Pixel 9 Pro es consistente, merecería una investigación para identificar posibles fugas de referencias relacionadas con la gestión de paquetes de la aplicación.

* **Jetpack Compose:** El uso de memoria asociado a las clases de Jetpack Compose fue comparable entre ambos dispositivos, lo que sugiere un patrón de uso de la interfaz de usuario similar. Es importante seguir las mejores prácticas de gestión del estado en Compose para evitar la retención innecesaria de objetos.

### Pixel 8 Cpu

![cpupixel8](https://github.com/user-attachments/assets/40ddb34a-aed6-496c-a82a-1af21f1590ad)

### Pixel 9 Cpu

![pixel9procou](https://github.com/user-attachments/assets/6ae603de-b3d6-4816-a05c-271bec37947c)


### Análisis de CPU (CPU Traces)

El análisis de las trazas del CPU requiere la exploración de las siguientes pestañas en Android Studio para identificar los "hotspots":

* **Línea de Tiempo del CPU:** Observar los picos de uso del CPU, especialmente en el hilo "**Main**", y correlacionarlos con las interacciones del usuario.
* **Pestaña Summary:** Proporciona una visión general del uso del CPU por hilo.
* **Pestaña Top Down:** Muestra las llamadas a funciones comenzando desde la parte superior de la pila, indicando el tiempo total dedicado a cada función y sus hijos.
* **Pestaña Flame Chart:** Ofrece una representación visual jerárquica del tiempo de ejecución de las funciones, donde la anchura de los bloques indica el consumo de tiempo.
* **Pestaña Bottom Up:** Agrupa las llamadas a funciones por la función llamada, mostrando el tiempo total acumulado en esas llamadas.

**Próximos Pasos (CPU):** Para ambos dispositivos, se recomienda:

1.  **Seleccionar rangos de tiempo específicos** en la línea de tiempo del CPU que correspondan a interacciones lentas o con alto consumo de batería.
2.  **Explorar las pestañas "Top Down", "Flame Chart" y "Bottom Up"** buscando funciones dentro del paquete de la aplicación (`com.example.vinyls`) que presenten un alto "Total Time" o bloques anchos y prominentes.
3.  **Comparar las funciones identificadas como "hotspots"** entre el Pixel 8 y el Pixel 9 Pro para detectar patrones de rendimiento consistentes o diferencias específicas de cada dispositivo.
4.  **Analizar el hilo principal ("Main")** para identificar cualquier trabajo de larga duración que pueda estar bloqueando la interfaz de usuario.

### Resumen Comparativo y Próximos Pasos Generales

* **Memoria:** El uso general de la memoria es similar, con la gestión de `EmojiCompat` como un área clave para la optimización en ambos dispositivos. La diferencia en `LoadedApk` en el Pixel 9 Pro requiere una mayor investigación.

* **CPU:** Un análisis detallado de las trazas del CPU en ambos dispositivos es necesario para identificar los "hotspots" específicos de la aplicación. Comparar estos "hotspots" permitirá enfocar los esfuerzos de optimización del rendimiento del procesador.

La optimización del rendimiento debe abordar los hallazgos tanto del análisis de memoria como del CPU para garantizar una experiencia de usuario fluida y eficiente en una variedad de dispositivos.