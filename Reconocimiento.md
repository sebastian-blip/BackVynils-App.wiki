# Informe de Pruebas – Firebase Test Lab 
link: https://console.firebase.google.com/u/1/project/vynils-697ff/testlab/histories/bh.4269bdc39e848515?hl=es-419


---

## Estado General

- Resultado de la prueba: Correcta
- Total de problemas encontrados: 5 problemas menores
- No se reportaron errores críticos ni fallas de ejecución.

---

## Accesibilidad

### Tipos de problemas detectados:
| Tipo de problema       | Problemas menores | Advertencias | Sugerencias |
|------------------------|-------------------|--------------|-------------|
| Contraste bajo         | 4                 | 0            | 0           |
| Etiquetas de contenido | 1                 | 0            | 0           |
| Tamaño de objetivos    | 0                 | 0            | 0           |
| Otros                  | 0                 | 0            | 0           |

### Detalles:

#### Contraste bajo (4)
Se identificaron problemas de contraste bajo en varias vistas, lo que podría dificultar la lectura para usuarios con discapacidades visuales.  

#### Etiquetas de contenido (1)
Un elemento no tiene una etiqueta de contenido accesible.  

---

## Rendimiento

### Métricas observadas:

- **Uso de CPU:** Pico máximo cercano al 20%, con un promedio entre 5% y 15% durante la ejecución.
- **Memoria RAM:** Inicial de ~50 KiB, alcanzando un pico de ~200 KiB y manteniéndose estable.
- **Red:** No se observaron picos de transmisión o recepción, indicando bajo uso de red en este escenario.


---

## Conclusiones

- La app funciona correctamente bajo pruebas Robo sin fallos de ejecución.
- Existen mejoras necesarias en accesibilidad, especialmente en contraste de texto y etiquetado de componentes.
- El consumo de recursos se mantiene estable y dentro de los límites esperados.


---

**Anexos:**  
- Capturas de pantalla de errores de contraste  
![contraste](https://github.com/user-attachments/assets/437b8fdc-1bfd-4411-a46c-35e90ed25d4a)

- Gráfica de uso de CPU y memoria  
![cpu](https://github.com/user-attachments/assets/514fe77c-d20e-408c-b380-9c277b6cde8a)

- Video de navegación Robo  
https://storage.googleapis.com/test-lab-ywx6sfjx515yu-m5r9awdx8dd8z/web-build_20250524_h7t3/redfin-30-en_US-portrait/video.mp4