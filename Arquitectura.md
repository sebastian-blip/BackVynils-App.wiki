# **Arquitectura**

![arquitectura](https://github.com/user-attachments/assets/8fe264ae-e646-4ea4-87ea-ea64677491e5)


## Explicación del flujo:

  * MainActivity.kt inicia la app y configura la navegación entre pantallas (Screens).

  * Cada pantalla de ui/screens/ se comunica con su correspondiente ViewModel.

  * El ViewModel solicita los datos necesarios al Repository.

  * El Repository usa NetworkServiceAdapter.kt (que utiliza Volley) para hacer las peticiones al Backend API.

  * Los recursos gráficos y de configuración (res/) son utilizados dentro de la UI.

  * Todo el flujo sigue la arquitectura MVVM, desacoplando la vista, la lógica y el acceso a datos.

## Estructura Carpetas

src/
└── main/
    ├── java/
    │   ├── com/example/vinyls/
    │   │   ├── MainActivity.kt
    │   │   └── ui/
    │   │       ├── screens/         # Pantallas de la app (Jetpack Compose)
    │   │       └── viewmodels/       # ViewModels asociados a cada funcionalidad
    │   ├── network/
    │   │   └── NetworkServiceAdapter.kt  # Configuración de conexión con el backend
    │   └── repository/
    │       └── ...                   # Repositorios para la interacción con la API
    └── res/
        ├── drawable/                 # Imágenes, íconos, gráficos
        ├── layout/                   # (No usado en Compose, puede estar vacío o para otros recursos)
        ├── values/                   # Strings, colors, themes, etc.
      

## Resumen rápido de roles:

| Componente                    | Rol en la app                        |
|-------------------------------|--------------------------------------|
| MainActivity.kt                | Inicia app y navegación             |
| screens/ (UI)                  | Composición visual                  |
| viewmodels/                    | Lógica de estado y negocio          |
| repository/                    | Solicitud de datos (intermediario)  |
| network/NetworkServiceAdapter  | Conexión al backend                 |
| res/                           | Recursos visuales                   |

