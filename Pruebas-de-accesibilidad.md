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

Se personalizó la propiedad `contentDescription` de cada elemento para incluir tanto el **nombre del álbum** como la **fecha de lanzamiento**, logrando una descripción más completa y única por ítem.

## Lista de album

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
|![image](https://github.com/user-attachments/assets/d7bd46d8-b202-456e-b1f4-5efe16a30878) | ![image](https://github.com/user-attachments/assets/00599b70-f7cc-43d4-aa7b-0da60485267a) 
![image](https://github.com/user-attachments/assets/4449a8a4-44ac-45ae-b80a-077f819fedaa) | <img width="260" alt="Captura de pantalla 2025-05-23 a la(s) 12 28 20 p m" src="https://github.com/user-attachments/assets/787f3a13-7541-4c3b-a93e-2b16e1e215a7" />|

Durante las pruebas de accesibilidad con **Android Accessibility Scanner**, se realizaron dos acciones clave:

-Se ajustó correctamente la etiqueta de accesibilidad del botón de navegación "siguiente página"**, eliminando el tipo redundante (`button`) en el `contentDescription`. Esto resolvió la advertencia del tipo **Item type label**.

- ⚠️ **El OCR del escáner detectó fragmentos de texto parcialmente visibles en las portadas de discos**, como `"rubén"`, `"Seis del Solar"`, `"ARSANDO"` o `"Caen"`. Aunque estos textos ya están incorporados correctamente en las etiquetas de accesibilidad (`contentDescription`) de los discos, el escáner los interpreta como texto no expuesto debido a cómo están visualmente dispuestos o embebidos en las imágenes.

Este comportamiento no representa un error funcional de accesibilidad en la app, sino una limitación del reconocimiento óptico de caracteres (OCR) de la herramienta. Se recomienda complementar las pruebas con validación por parte de usuarios reales utilizando lectores de pantalla como TalkBack.

## Detalle Album

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
|![image](https://github.com/user-attachments/assets/71cfcf9c-d0d1-42b1-a10a-b48376011607) | ![image](https://github.com/user-attachments/assets/7df30197-4788-4555-8126-77908d01037a) | <img width="268" alt="Captura de pantalla 2025-05-23 a la(s) 12 33 50 p m" src="https://github.com/user-attachments/assets/2760a4e4-c72c-4fd7-841d-2b9577f43f2d" />|

Durante la evaluación con **Android Accessibility Scanner**, se detectó un problema de descripciones duplicadas (`contentDescription`) en elementos de imagen asociados a la portada del álbum *Buscando América*. Aparecía tanto en la vista de detalle del álbum como en la lista de canciones del mismo, con la descripción genérica:

> **"Cover del álbum"**

Esto activó la advertencia:

> **Item descriptions**  
> Multiple items have the same description.

** ¿Qué se hizo para solucionarlo?**  
Se ajustó la propiedad `contentDescription` para cada imagen, incluyendo información contextual adicional como el nombre de la canción o el propósito del ítem (por ejemplo: `"Portada del álbum Buscando América - canción Desapariciones"`). Esto asegura que cada imagen tenga una descripción única y significativa para usuarios con discapacidad visual.

## Crear premio

| Identificación | Detalle 1 | Ajuste    |
|----------------|-----------|-----------|
|![image](https://github.com/user-attachments/assets/8c202395-7800-45a0-904f-7ea40502120d) | ![image](https://github.com/user-attachments/assets/5fe945fb-13d4-4af0-b585-78f3ee11d438) | <img width="289" alt="Captura de pantalla 2025-05-23 a la(s) 12 37 16 p m" src="https://github.com/user-attachments/assets/ea4e4864-0dd2-4dd5-9773-48c54c621189" /> |

Durante el análisis con **Android Accessibility Scanner**, se identificó un problema de contraste en el botón de acción de la pantalla "Crear Premios". El contraste entre el texto blanco (`#FFFFFF`) y el fondo rosado (`#E57373`) era de **2.99:1**, por debajo del mínimo recomendado de **4.5:1**.

Esto generó la advertencia:

> **Text contrast**  
> Consider increasing this item's text foreground to background contrast ratio.

¿Qué se hizo para solucionarlo?
Se ajustó el color del fondo del botón oscureciendo para resaltar el texto. 




















