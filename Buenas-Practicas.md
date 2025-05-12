# Buenas Prácticas Implementadas en la Aplicación

Este documento describe las buenas prácticas de desarrollo aplicadas en este repositorio para asegurar un código eficiente, robusto y fácil de mantener.


### Optimización del Acceso a Datos (Repository)

Para optimizar la obtención de datos, se ha implementado un mecanismo de **caché en memoria**:

* Se utiliza un `MutableList<__>` para almacenar los datos ya descargados.
* Esta estrategia **evita realizar peticiones de red redundantes** cuando los mismos datos ya han sido cargados previamente.
* Como resultado, se logra una **reducción significativa en el consumo de memoria y ancho de banda**, además de una **mejora notable en el rendimiento** de la aplicación.

Para manejar las operaciones de red de manera eficiente y evitar bloqueos en la interfaz de usuario, se ha adoptado el uso de **concurrencia con `Dispatchers.IO`**:

* La función `withContext(Dispatchers.IO)` envuelve las operaciones de red y el procesamiento de datos (parsing).
* Esto garantiza que estas tareas se ejecuten en un **hilo de fondo dedicado**, liberando el hilo principal y **previniendo los errores ANR** (Application Not Responding).

La función de suspensión se implementa utilizando `suspendCancellableCoroutine`:

* Esta construcción permite que la función se **suspenda de forma segura** hasta que se reciba una respuesta de la operación asíncrona.
* Mantiene el **patrón asíncrono** de manera clara y gestiona la cancelación de la corrutina de forma adecuada.

### Gestión del Estado y Ciclo de Vida (ViewModel)

En el ViewModel, las operaciones de carga de datos para el listado de álbumes se inician de forma segura utilizando `viewModelScope.launch`:

* `viewModelScope` proporciona un **alcance de corrutina vinculado al ciclo de vida del ViewModel**.
* Esto significa que las corrutinas lanzadas dentro de este alcance se **cancelan automáticamente cuando el ViewModel deja de estar activo**, **previniendo fugas de memoria** y asegurando que no se realicen operaciones innecesarias en segundo plano.
* Al ejecutarse en una corrutina, se **evita el bloqueo del hilo principal**, contribuyendo a una experiencia de usuario fluida.

Para la gestión del estado de las interfaces de usuario , se ha elegido `StateFlow`:

* `StateFlow` es un flujo de estado **eficiente y reactivo**, ideal para representar estados que cambian con el tiempo.
* Ofrece **mayor control sobre la emisión de estados** en comparación con `LiveData`.
* Su naturaleza orientada a los cambios de estado lo hace **óptimo para notificar a la UI solo cuando es necesario actualizarse**.

### Microoptimizaciones en la Interfaz de Usuario (Screen)

En la implementación de la interfaz de usuario (Screen) , se han aplicado varias microoptimizaciones para mejorar el rendimiento:

* **Listas Eficientes con `LazyVerticalGrid`**:
    * Este componente de Compose **solo renderiza los elementos que son actualmente visibles en la pantalla**.
    * A medida que el usuario se desplaza, los elementos que salen de la vista se **reciclan** para mostrar los nuevos.
    * Esta técnica **minimiza significativamente el uso de memoria**, especialmente al trabajar con listas extensas.

* **Carga y Gestión de Imágenes con `rememberImagePainter` (Coil)**:
    * La librería Coil, a través de `rememberImagePainter`, se utiliza para **cargar imágenes de la red de manera eficiente**.
    * Realiza **caché automático de las imágenes tanto en memoria como en disco**, lo que acelera las cargas posteriores.
    * Al estar integrado con el ciclo de vida del Composable, **evita fugas de memoria** al liberar los recursos cuando el componente ya no está activo.

* **Prevención de Recomposiciones Innecesarias**:
    * El uso de `StateFlow` como fuente de datos para la UI contribuye a **evitar recomposiciones innecesarias** de los Composables. La UI solo se actualiza cuando el estado realmente cambia.
    * Se **evita realizar trabajo costoso en el hilo principal**, ya que la lógica de carga y procesamiento se realiza en hilos de fondo.

* **Estructura desacoplada**: 
    * Como parte de la microoptimización se ha separado bien la lógica de UI en funciones composables (DataCoverAlbum, AlbumDetailTabs, TabContentTracks, etc.). Esto reduce recomposiciones innecesarias porque Jetpack Compose puede reusar partes no afectadas por cambios de estado.


### Evitar ANR

* **Concurrencia**:
    * La función `withContext(Dispatchers.IO)` envuelve las operaciones de red y el procesamiento de datos (parsing).
    * Esto garantiza que estas tareas se ejecuten en un **hilo de fondo dedicado**, liberando el hilo principal y **previniendo los errores ANR** (Application Not Responding).

* **control de excepciones**:
    * El uso de estructuras try-catch ayuda a reducir el riesgo de generar ANRs (Application Not Responding) al manejar de forma segura errores inesperados durante la ejecución del código

