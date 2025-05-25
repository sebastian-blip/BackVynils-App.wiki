# 📊 Reporte Comparativo de Rendimiento: Pixel 9 vs Pixel 8


## 🧠 Uso de Memoria


### 📱 Pixel 9

- **Uso de memoria estable**:
  - Consumo controlado, sin picos repentinos.
  - Comportamiento de asignación y liberación ordenado.
  - No se evidencian **leaks** ni presión de GC (Garbage Collector).

![pixel9memoria](https://github.com/user-attachments/assets/4fb42f4f-414f-4c4b-bc38-a3f5aeb6766a)



### 📱 Pixel 8

- **Mayor consumo de memoria**:
  - Presión constante sobre el Garbage Collector.
  - Liberaciones frecuentes que indican sobrecarga de objetos temporales.
  - Comportamiento más errático con posible fragmentación de heap.

![pixel8memory](https://github.com/user-attachments/assets/f91ab0aa-60cc-4c5a-a44f-a6a0d8d49d8f)



### ✅ Conclusión Memoria:
- El **Pixel 9** presenta una gestión de memoria más eficiente, estable y con menos intervención del GC.
- El **Pixel 8** muestra mayor esfuerzo en recolección y más asignaciones, lo que puede reflejar menos eficiencia en el manejo de recursos.

---

## ⚙️ Uso de CPU

### 📱 Pixel 9
- **Hilos activos:** `30`
- **Análisis:**
  - Uso sostenido del hilo `main`, sin bloqueos.
  - Flujo profundo pero consistente, baja dispersión.
  - Actividad secundaria mínima.

![pixel9cpu](https://github.com/user-attachments/assets/264f2dd1-589c-4b02-9eec-22f875cc6279)


### 📱 Pixel 8
- **Hilos activos:** `23`
- **Análisis:**
  - Uso más prolongado del hilo `main`.
  - Hilos adicionales (`kotlinx.coroutines`, `FinalizerDaemon`, `binder`) con actividad alta.
  - Mayor fragmentación de ejecución, menor coherencia en los hilos.

![pixel8cpu](https://github.com/user-attachments/assets/f4f0400a-de66-4a10-85ee-4c208aa32237)


### ✅ Conclusión CPU:
- El **Pixel 9** ejecuta la operación más rápido y con menor dispersión de tareas, reflejando mejor optimización.
- El **Pixel 8** necesita más tiempo y más hilos para completar el mismo proceso, lo que indica una menor eficiencia.

---

## 🧾 Conclusión General

| Métrica      | Pixel 9 🟢 | Pixel 8 🔵 |
|--------------|------------|------------|
| Estabilidad Memoria | Alta       | Media-Alta  |
| Eficiencia CPU | Alta       | Media      |

> 💡 **El Pixel 9 tiene un rendimiento superior en ambos aspectos (CPU y memoria), completando tareas más rápido y con menos recursos.**
