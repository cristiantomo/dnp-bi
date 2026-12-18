# SIMPLE

Simulador de Priorización Municipal para la Energización. Muestra los municipios de Colombia, permite filtrarlos y calcula una priorización con el método TOPSIS.

El diccionario de datos está en `datos/Diccionario de datos.pdf`. Describe las columnas del archivo de municipios y el archivo geográfico del mapa.

## Requisitos

- Python 3.10 o superior.
- Conexión a internet para ver el mapa base. Los datos del simulador están en la carpeta `datos` y no hace falta una base de datos aparte.

## Instalar

En la carpeta del proyecto:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

En Windows, active el entorno con `.venv\Scripts\activate`.

## Correr en local

Con el entorno activado:

```bash
python -m streamlit run app.py
```

Se abre en el navegador en http://localhost:8501.

Para usar otro puerto:

```bash
python -m streamlit run app.py --server.port 8502
```

Para detenerlo, pulse Ctrl+C en esa terminal. Si cambió un archivo de `datos`, cierre la aplicación y vuelva a lanzarla.
