---
icon: lucide/list-checks
---

# Requisitos mínimos

## Ejecución de la aplicación (T0501)

- **Sistema operativo:** Windows, Linux o macOS con entorno gráfico de escritorio.
- **Python:** `Python 3.13` (o superior).
- **Gestor de paquetes:** `pip` (incluido habitualmente con Python).
- **Dependencia externa:** `PySide6` (`6.12.0`) o superior. El proyecto utiliza los módulos `PySide6.QtCore`, `PySide6.QtGui` y `PySide6.QtWidgets`, además del módulo estándar `sys`.
- **Requisitos de equipo y red:** cualquier ordenador capaz de ejecutar un entorno Python y una ventana Qt; no requiere conexión a Internet tras instalar `PySide6` ni servidor de base de datos.

## Generación de esta documentación (T0601)

- **Python:** versión `3.11` o superior.
- **Git:** necesario para subir el repositorio a GitHub y desplegar en GitHub Pages.
- **IDE recomendado:** PyCharm.
- **Dependencias de desarrollo:** `zensical` y `mkdocstrings-python` (recomendado instalarlas en un entorno virtual separado).

Para comprobar las versiones instaladas en tu equipo:

```bash
python --version
python -m pip --version
git --version