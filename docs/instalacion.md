---
icon: lucide/terminal
---

# Instalación y ejecución de la aplicación

A continuación se indican los pasos para descargar, preparar y ejecutar la aplicación **Gestión de películas** en local.

## 1. Obtener el código fuente

Clona el repositorio o descomprime la carpeta del proyecto T0501 en tu equipo:

```bash
git clone https://github.com/JotaSM99/Pvmc-App_Peliculas
cd [nombre de la carpeta con el proyecto]
```

## 2. Crear y activar un entorno virtual

Es recomendable aislar las dependencias del proyecto en un entorno virtual:

=== "Windows (PowerShell / CMD)"

    ```bash
    python -m venv .venv
    .venv\Scripts\activate
    ```

=== "Linux / macOS"

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

## 3. Instalar dependencias

Con el entorno virtual activado, instala `PySide6`:

```bash
pip install PySide6
```

*(Si el proyecto dispone de un archivo `requirements.txt`, puedes usar en su lugar `pip install -r requirements.txt`.)*

## 4. Ejecutar la aplicación

Lanza el punto de entrada del programa desde la raíz del proyecto:

```bash
python main.py
```

Al ejecutarse, se abrirá la ventana principal **Gestión de películas** con las cinco películas de ejemplo cargadas en memoria.

## Notas si algo falla

- Si el comando `python` no funciona en Windows, prueba con `py main.py`.
- Si aparece `ModuleNotFoundError: No module named 'PySide6'`, verifica que el entorno virtual está activado antes de ejecutar `python main.py`.
- En caso de usar PyCharm, asegúrate de seleccionar el intérprete del entorno virtual `.venv` en la configuración de ejecución de `main.py`.