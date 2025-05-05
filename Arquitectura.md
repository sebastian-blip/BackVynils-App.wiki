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

      
![carpetas](https://github.com/user-attachments/assets/9ee0c7da-9a7c-4a9b-bcfb-542a614ae3c3)


## Resumen rápido de roles:

| Componente                    | Rol en la app                        |
|-------------------------------|--------------------------------------|
| MainActivity.kt                | Inicia app y navegación             |
| screens/ (UI)                  | Composición visual                  |
| viewmodels/                    | Lógica de estado y negocio          |
| repository/                    | Solicitud de datos (intermediario)  |
| network/NetworkServiceAdapter  | Conexión al backend                 |
| res/                           | Recursos visuales                   |

## Diagrama de contexto

![Diagrama de Contexto](https://github.com/user-attachments/assets/f9d0796b-155e-49be-bf61-15475a2aa2a9)

## Diagrama de clases

![Diagrama de clases](https://github.com/user-attachments/assets/e7796d6a-debf-42be-82bf-d7917989f603)

## Diagrama de paquetes
![WhatsApp Image 2025-05-03 at 9 26 48 PM](https://github.com/user-attachments/assets/db13081d-5187-4588-a1b8-24f8ea8d02ca)
[Diagrama en diagrams.net (draw.io)](https://drive.google.com/file/d/1LnSPu_CHQwhJaFV2609ROJp_S2N8jl_g/view?usp=sharing)


## Modelo GUI 

https://www.figma.com/design/hoJ2IrMLkAUkbVtrmVuZrJ/Vynils-App?node-id=0-1&t=LsNM0Ydzt9MYsSW7-1

