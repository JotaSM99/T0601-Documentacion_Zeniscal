---
icon: lucide/layers
---

# Arquitectura y diseño de la aplicación

La aplicación está estructurada siguiendo el patrón **Modelo-Vista-Controlador (MVC)** y arranca desde el fichero `main.py`. Esta separación permite aislar la gestión de datos, la interfaz gráfica y la lógica de interacción.

## Estructura del proyecto

```text
[carpeta-peliculas-T0501]/
├── main.py                        # Punto de entrada: inicializa la aplicación Qt y conecta las capas
├── modelo.py                      # Modelo: estructura de datos y almacenamiento en memoria
├── vista.py                       # Vista: ventanas, lista, formulario y botones con PySide6
├── controlador.py                 # Controlador: eventos, validaciones y coordinación MVC
└── README.md                      # Documentación previa del repositorio (pendiente de actualizar)
```

## Responsabilidad de cada capa

### Punto de entrada (`main.py`)
Crea la instancia de la aplicación PySide6, construye los componentes del modelo, la vista y el controlador, y lanza el bucle de eventos de la interfaz gráfica.

### Modelo
- Gestiona la colección de películas **en memoria** durante la ejecución.
- Contiene los datos de cada película: `nombre`, `año`, `director`, `género` y `sinopsis`.
- Carga al inicio las cinco películas de ejemplo: *El padrino*, *Interestelar*, *Pulp Fiction*, *Cadena perpetua* y *Origen*.

- Métodos:

  - `obtener_modelo()`: Devuelve un QStringListModel únicamente con las claves (nombres) para alimentar el QListView.
  - `obtener_peliculas()`: Devuelve una copia superficial (copy()) del diccionario interno.
  - `agregar_pelicula(nombre, anio, director, genero, sinopsis)`: Recorta espacios del nombre; devuelve False si está vacío o ya existe como clave. Si es válido, inserta la entrada y devuelve True.
  - `modificar_pelicula(indice, nombre, anio, director, genero, sinopsis)`: Localiza la clave original por posición, evita colisiones si cambia de nombre y reconstruye el diccionario (nuevo_diccionario) para conservar la posición original en el listado.
  - `eliminar_pelicula(indice)`: Comprueba el rango del índice, elimina la entrada correspondiente por clave y devuelve True o False.

### Vista
Implementa la interfaz de escritorio directamente en código Python con **PySide6**:

- **Ventana principal (`Gestión de películas`):** contiene la lista con los nombres de las películas y los botones **Nueva película**, **Eliminar** y **Salir** (sin barra de menús).
- **Formulario de película:** recoge los campos *Nombre*, *Año*, *Director*, *Género* (selector cerrado) y *Sinopsis*, adaptando sus botones según se esté creando (**Añadir**) o editando (**Modificar** y **Eliminar película**), además de **Salir app**.
- **Cuadros de diálogo:** avisos de validación/selección y confirmaciones antes de cerrar la aplicación.

### Controlador
- Conecta las señales de la vista (clics en botones y doble clic sobre la lista) con las operaciones sobre el modelo.
- Aplica las reglas de validación antes de guardar cambios:
  - Nombre obligatorio (no vacío).
  - No se permiten nombres duplicados.
  - Año opcional, pero si se rellena debe estar entre `1888` y `2100`.
- Mantiene sincronizada la lista de la ventana principal tras cada alta, modificación o borrado.

## Flujo de interacción

```text
Usuario (clic / doble clic)
        │
        ▼
      Vista (PySide6) ──► Controlador (valida reglas y coordina) ──► Modelo (datos en memoria)
        ▲                                                                     │
        └──────────────────── actualización de la lista ◄─────────────────────┘
```

## Diseño de datos de una película

| Campo | Tipo / Formato | Obligatorio | Validación / Valores permitidos |
| --- | --- | --- | --- |
| **Nombre** | Texto | Sí | No vacío y sin duplicados en el listado |
| **Año** | Número entero (opcional) | No | Puede dejarse vacío; si se indica, entre `1888` y `2100` |
| **Director** | Texto | No | - |
| **Género** | Lista cerrada | Sí | Acción, Ciencia ficción, Comedia, Crimen, Drama, Fantasía, Terror, Thriller |
| **Sinopsis** | Texto largo | No | - |