---
icon: lucide/lightbulb
---

# Conclusiones, problemas encontrados y posibles mejoras

## Conclusiones

La creación de esta documentación con **Zensical** ha permitido presentar la aplicación **Gestión de películas (T0501)** en un formato web claro, estructurado y fácil de mantener junto al propio código. Separar el contenido en páginas Markdown dentro de `docs/` y publicar el sitio automáticamente con GitHub Pages facilita que cualquier usuario pueda entender los requisitos, instalar la aplicación y seguir su funcionamiento paso a paso.

Por su parte, la arquitectura **Modelo-Vista-Controlador (MVC)** de la aplicación mantiene el proyecto ordenado y prepara una buena base para ampliar funcionalidades sin reescribir toda la interfaz.

## Problemas encontrados

- **Desfase en la documentación previa (`README.md`):** al revisar el repositorio de la tarea T0501 se detectó que el `README.md` original describe un proyecto distinto (un *validador de contraseñas*) y hace referencia a dos archivos inexistentes en la carpeta del proyecto (`ventana.ui` y `estilos.qss`).
- **Ausencia de persistencia de datos:** actualmente toda la información se guarda en memoria, por lo que no se conservan los cambios entre ejecuciones.

## Posibles mejoras

1. **Persistencia en archivo o base de datos:** guardar y cargar automáticamente las películas en formato JSON, CSV o SQLite para no perder cambios al cerrar el programa.
2. **Actualización del `README.md` en T0501:** alinear el archivo `README.md` del repositorio del código con la aplicación real de películas y eliminar las referencias a `ventana.ui` y `estilos.qss` (o incorporar dichos archivos si se decide separar el diseño y los estilos).
3. **Búsqueda y filtrado en la lista:** añadir una barra de búsqueda por nombre o director y un filtro por género para manejar catálogos más grandes.
4. **Ordenación y vista de tabla:** sustituir o complementar la lista simple de nombres con una tabla ordenable que muestre también año, director y género.
5. **Validación adicional y confirmación de borrado:** reforzar el aviso de confirmación antes de eliminar una película y definir si director o sinopsis deberían tener validaciones específicas.
6. **Barra de menús y atajos de teclado:** incorporar una barra de menú superior y atajos como `Ctrl+N`, `Supr` o `Esc`.
7. **Estilos visuales (QSS) y pruebas automatizadas:** añadir una hoja de estilos propia para mejorar la apariencia y pruebas unitarias sobre la lógica del modelo y las validaciones del controlador.