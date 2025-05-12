Resultado pruebas estáticas 

Herramienta Lint


![WhatsApp Image 2025-05-11 at 10 09 21 PM](https://github.com/user-attachments/assets/a73373e1-2bb5-46f0-a921-fdcc02576872)

## Resultado de las Inspecciones 

La captura muestra el panel **Inspections** de Android Studio para el proyecto **BackVynyls-App**, con el perfil de inspección **Project Default** activo. En total, el IDE ha detectado:

- **52 advertencias** (warnings) de diversa gravedad.  
- **15 advertencias leves** (“weak warnings”), que apuntan a mejoras de estilo o rendimiento no críticas.  
- **672 errores ortográficos** en archivos Markdown o comentarios (typos).

### Desglose por categoría

1. **Android → Lint → Performance (3 weak warnings)**  
   Uso de `State<T>` genérico en Jetpack Compose; se recomienda `rememberSaveable` o `derivedStateOf` para optimizar recomposiciones.

2. **Android Lint: Correctness (7 warnings)**  
   Posibles problemas de ejecución (nulos, permisos, APIs mal usadas). Conviene atenderlos de inmediato.

3. **Unused resources (7 warnings)**  
   Colores definidos en `colors.xml` (purple_200, purple_500, purple_700, teal_200, teal_700, black, white) que no se usan: se pueden eliminar.

4. **Android Lint: Productivity (2 warnings)**  
   Sugerencias para agilizar el desarrollo (atajos, refactors automáticos…).

5. **Android Lint: Usability (15 warnings)**  
   - 1× “Icon format does not match the file extension”  
   - 14× “Image defined in density-independent drawable folder”  
   Indica imágenes mal ubicadas o con extensión incorrecta para sus carpetas `drawable-*-dpi`.

6. **JVM languages / Java / Kotlin**  
   – Advertencias de compilador: imports sin usar, APIs obsoletas, posibles incompatibilidades de tipos, etc.

7. **Markdown (2 weak warnings) y Proofreading (672 typos)**  
   Errores de ortografía o estilo en la documentación del proyecto.

---

> **Inspección destacada:**  
> `Use TOML Version Catalog Instead`  
>  
> Se sugiere migrar la gestión de dependencias de Gradle a un **Version Catalog** (`libs.versions.toml`), que centraliza todas las versiones en un solo fichero y ofrece autocompletado y mantenimiento más sencillo.

---

**Próximos pasos recomendados**  
1. Corregir primero las advertencias de **Correctness** y **Performance**.  
2. Eliminar recursos no usados y ajustar las imágenes a sus carpetas `drawable-*-dpi`.  
3. Resolver los typos y aplicar los “quick-fixes” (Alt+Enter) en Kotlin/Java.  
4. Considerar la migración al **Version Catalog** para modernizar tu configuración de Gradle.
