---
icon: lucide/file-text
---

# Descripción de la aplicación

**Gestión de películas** es una aplicación de escritorio desarrollada en **Python** con el framework gráfico **PySide6** (Qt para Python). Permite visualizar, añadir, modificar y eliminar películas desde una interfaz gráfica compuesta por una ventana principal de listado y una ventana de detalle para altas y ediciones.

## Funcionalidades principales

- **Listado de películas:** la ventana principal (`Listado de películas`, con el encabezado **Gestión de películas**) muestra los nombres de las películas registradas en un componente `QListView`.
- **Datos iniciales de ejemplo:** al arrancar la aplicación se cargan automáticamente cinco películas en memoria (*El padrino*, *Interestelar*, *Pulp Fiction*, *Cadena perpetua* y *Origen*) con su año, director, género y sinopsis.
- **Alta de nuevas películas:** el botón **Nueva película** abre una ventana de formulario vacía titulada **Nueva película** con el botón **Añadir**.
- **Edición mediante doble clic:** al hacer doble clic sobre un elemento del listado se abre la ventana titulada **`Modificar: <nombre>`**, con los datos precargados y el botón **Modificar** junto a **Eliminar película**.
- **Eliminación de registros:** es posible borrar una película desde la ventana principal (mostrando un aviso informativo si no hay ninguna seleccionada) o directamente desde la ventana de detalle al editarla.
- **Validaciones integradas:**
  - El campo **Nombre** no puede quedar vacío y se limpia de espacios sobrantes al inicio y final (`strip()`).
  - No se permiten películas duplicadas con el mismo nombre exacto.
  - El campo **Año de creación** es opcional; si se introduce un valor, utiliza un validador numérico `QIntValidator(1888, 2100)`.
- **Cierre con confirmación:** los botones **Salir** (ventana principal) y **Salir app** (ventana de detalle) muestran un cuadro de confirmación antes de cerrar la aplicación.

## Alcance actual

Los datos residen únicamente **en memoria** dentro de un diccionario de Python durante la ejecución del programa; no existe persistencia en ficheros ni base de datos, por lo que cualquier alta, cambio o borrado se pierde al cerrar la aplicación. Tampoco dispone de barra de menús: toda la interacción se realiza mediante botones y doble clic sobre la lista.