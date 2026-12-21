---
icon: lucide/book-open
---

# Manual de uso

Esta guía explica cómo utilizar todas las opciones disponibles en **Gestión de películas**.

> **Nota sobre las capturas:** guarda las imágenes en `docs/assets/` con los nombres indicados (o cambia la ruta si usas otros nombres, respetando mayúsculas y minúsculas).

## 1. Ventana principal

Al ejecutar `python main.py` se abre la ventana **Gestión de películas**. En ella aparece el listado con los nombres de las películas cargadas inicialmente (*El padrino*, *Interestelar*, *Pulp Fiction*, *Cadena perpetua* y *Origen*).

No existe barra de menús: todas las acciones se realizan desde los botones inferiores y con doble clic sobre la lista.

![Ventana principal Gestión de películas](assets/Pantalla_Principal.png)

| Acción | Cómo activarla | Resultado |
| --- | --- | --- |
| Añadir película | Botón **Nueva película** | Abre el formulario vacío |
| Editar película | Doble clic sobre un nombre de la lista | Abre el formulario con los datos cargados |
| Eliminar película | Seleccionar una entrada + botón **Eliminar** | Elimina la película; si no hay nada seleccionado, muestra un aviso |
| Cerrar aplicación | Botón **Salir** | Muestra confirmación antes de cerrar |

## 2. Añadir una nueva película

1. Pulsa **Nueva película** en la ventana principal.
2. Completa los campos del formulario:
   - **Nombre:** obligatorio y único (no puede repetirse ni quedar vacío).
   - **Año:** opcional; si se escribe, debe ser un número entre `1888` y `2100`.
   - **Director:** nombre de la dirección de la película.
   - **Género:** selecciona una opción entre *Acción*, *Ciencia ficción*, *Comedia*, *Crimen*, *Drama*, *Fantasía*, *Terror* y *Thriller*.
   - **Sinopsis:** resumen de la trama.
3. Pulsa **Añadir**. La nueva película se incorporará inmediatamente a la lista principal.

![Formulario de alta de película](assets/Nueva_Pelicula.png)

## 3. Consultar o modificar una película

1. Haz **doble clic** sobre el nombre de una película en la lista principal.
2. Se abrirá el mismo formulario precargado con sus datos actuales.
3. Realiza los cambios necesarios y pulsa **Modificar** para guardarlos en memoria.

En modo edición también aparecen los botones:

- **Eliminar película:** borra directamente la película que estás editando.
- **Salir app:** cierra la aplicación completa previa confirmación.

![Formulario de edición de película](assets/Editar_Pelicula.png)

## 4. Eliminar una película

Tienes dos formas de borrar un registro:

- Desde la **ventana principal:** selecciona una película en la lista y pulsa **Eliminar**. Si pulsas sin haber seleccionado ninguna, la aplicación muestra un mensaje de aviso.
- Desde el **formulario de edición:** pulsa **Eliminar película**.

![Aviso al intentar eliminar sin selección](assets/Eliminar_Pelicula.png)

## 5. Validaciones y avisos de error

Al añadir o modificar, la aplicación comprueba los datos introducidos y evita guardar registros inválidos:

- No permite dejar el campo **Nombre** vacío.
- No permite añadir o renombrar una película con un **nombre ya existente**.
- No acepta valores en **Año** fuera del rango `1888–2100` (salvo dejar el campo vacío).

![Ejemplo de aviso de validación](assets/Validacion.png)

## 6. Salir de la aplicación

Al pulsar **Salir** (en la ventana principal) o **Salir app** (desde el formulario de edición), se muestra un diálogo de confirmación para evitar cierres accidentales.

> **Importante:** los datos se almacenan únicamente en memoria. Al cerrar la aplicación se perderán las películas añadidas o modificadas, y en la siguiente ejecución volverán a cargarse las cinco películas de ejemplo.

![Diálogo de confirmación al salir](assets/Salir.png)