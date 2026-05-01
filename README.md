# Aplicación de análisis de vehículos

Esta aplicación web fue creada usando Streamlit.

Permite visualizar datos de anuncios de venta de coches utilizando gráficos interactivos.

Funcionalidades:

- Visualizar un histograma del kilometraje de los vehículos
- Visualizar un gráfico de dispersión entre kilometraje y precio

Tecnologías utilizadas:

- Python
- Streamlit
- Pandas
- Plotly Express


### Pasos para lanzar la applicacion

* Para seguir buenas practicas hay que crear un virtual environment con Python
* Lanzar el entorno virtual
* Instalar las dependencias listadas en el `requirements.txt`
* Ejecutar la app

```bash
$ python3 -m venv venv
```

> Dependiendo del tipo de shell que estes usando es el activate que te saldra#!/bin/bash

```bash
$ source venv/bin/activate.sh
$ pip install -r requirements.txt
```

La app corre en `http://localhost:8501`
```bash
$ streamlit run app.py
```
