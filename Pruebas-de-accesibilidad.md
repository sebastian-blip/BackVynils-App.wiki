# Mejoras de Accesibilidad en la Aplicación Vinyls

Este documento resume los ajustes realizados en la aplicación con el objetivo de mejorar la accesibilidad. Se abordaron distintas áreas clave que impactan la experiencia de personas con discapacidades y usuarios de tecnologías asistidas como lectores de pantalla.

## Login

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
| ![img1](https://github.com/user-attachments/assets/5ef1c495-9892-4157-857d-056e4b1c6f5d) | ![img2](https://github.com/user-attachments/assets/7753322b-a1dd-464e-84d5-62a4d9ae2307) | <img width="239" alt="Captura de pantalla 2025-05-23 a la(s) 11 44 35 a m" src="https://github.com/user-attachments/assets/9b87101f-bdcf-49df-8035-993bc287121f" /> |


Aumentamos el contraste entre el texto y el fondo:

* Cambiamos el color del botón de envío de #E57373 a un tono más oscuro como #D32F2F.
* Mantenemos el texto en blanco (#FFFFFF), lo que asegura un ratio de contraste mínimo de 4.5:1 como exige WCAG 2.1 AA

Esto garantiza que el texto del botón sea claramente visible sobre su fondo.

## Home

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
| ![image](https://github.com/user-attachments/assets/f0a7920c-c5e3-4c4c-941c-ad0f85ba5d9f) | ![image](https://github.com/user-attachments/assets/3e73de12-318a-4d83-90ca-aab68b658cb9) | <img width="306" alt="Captura de pantalla 2025-05-23 a la(s) 11 48 30 a m" src="https://github.com/user-attachments/assets/9ccfd721-fc1d-4cd6-b7fa-4119ee573ac3" /> |

Android Accessibility Scanner identificó que múltiples elementos de tipo imagen —como los avatares de artistas y las portadas de álbumes— compartían descripciones genéricas:

* `"Avatar de"`
* `"Cover del álbum"`

Este tipo de descripciones no aporta suficiente información para usuarios que utilizan lectores de pantalla, ya que no permiten diferenciar fácilmente entre elementos similares.

**Acción tomada:**  
Se actualizaron las `contentDescription` de cada imagen para que fueran **únicas y descriptivas**, incluyendo el nombre del artista o el título del álbum junto con el nombre del intérprete.

## Lista de artistas

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
| <img width="257" alt="Captura de pantalla 2025-05-23 a la(s) 11 53 17 a m" src="https://github.com/user-attachments/assets/192f1bfd-9215-4edc-a96c-751a1df53a6e" /> | <img width="258" alt="Captura de pantalla 2025-05-23 a la(s) 11 53 10 a m" src="https://github.com/user-attachments/assets/539b919b-9e22-4df1-a4f5-80234873b8bc" /> |  |

En la prueba realizada sobre la pantalla de listado paginado de artistas, la herramienta Android Accessibility Scanner no arrojó ninguna sugerencia. Esto significa que no se detectaron problemas evidentes relacionados con accesibilidad como contraste, descripciones duplicadas o etiquetas ausentes.

## Detalle de artista

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
| ![image](https://github.com/user-attachments/assets/3684f66f-eeaf-498a-89dd-661f4c0fd670) | ![image](https://github.com/user-attachments/assets/0e57d3ed-c058-431e-8855-4601753cb4cf) | <img width="264" alt="Captura de pantalla 2025-05-23 a la(s) 12 14 52 p m" src="https://github.com/user-attachments/assets/b9be4bfc-5fa5-4bcc-8e53-3e1d8d877d91" />|

Durante el escaneo con **Android Accessibility Scanner**, se encontró que varios elementos de texto tenían la misma `contentDescription`. Por ejemplo:

- `Lanzamiento: 1984-08-01` para *Buscando América*
- `Lanzamiento: 1984-08-01` para *Poeta del pueblo*

Esto generó la siguiente advertencia:

> **Item descriptions**  
> Multiple items have the same description.

---

#### 📌 Causa e implicaciones

El problema surge cuando los elementos en una lista visualmente se ven distintos (por nombre, imagen, contexto), pero comparten exactamente la misma descripción accesible. Esto provoca ambigüedad para los usuarios que dependen de lectores de pantalla como **TalkBack**, dificultando la navegación y comprensión de los contenidos.

---

#### ✅ Solución aplicada

Se personalizó la propiedad `contentDescription` de cada elemento para incluir tanto el **nombre del álbum** como la **fecha de lanzamiento**, logrando una descripción más completa y única por ítem.

---

#### 🛠️ Ejemplo implementado

```kotlin
Text(
    text = "Lanzamiento: 1984-08-01",
    modifier = Modifier.semantics {
        contentDescription = "Buscando América lanzado el 1 de agosto de 1984"
    }
)








