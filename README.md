# Masterclass de Ciencia de Datos — Glassdoor Data Science Jobs

Dos notebooks de introducción a la ciencia de datos (en español, para audiencia sin
background técnico), construidos alrededor de un único problema de negocio:
ayudar al equipo de Talento a pasar de un reclutamiento reactivo a uno proactivo,
usando datos de mercado y la API de Claude.

- `sesion_1_entendiendo_el_mercado.ipynb` — exploración del dataset y preguntas de negocio sobre el salario.
- `sesion_2_estimacion_y_mensaje_ia.ipynb` — estimador de salario + generación de correos de atracción de talento con Claude.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Dataset

Coloca el CSV descargado de [Kaggle — Jobs Dataset from Glassdoor](https://www.kaggle.com/datasets/thedevastator/jobs-dataset-from-glassdoor)
en la carpeta `data/`. Ambos notebooks leen `data/eda_data.csv` (el archivo del
dataset que ya incluye salario limpio, seniority, rol simplificado y habilidades
como columnas binarias — es el que usan las dos sesiones).

## API de Claude (solo Sesión 2)

La Sesión 2 llama a la API de Claude para generar correos de atracción de talento.
La clave nunca se escribe en el código — se carga desde un archivo `.env`:

```bash
cp .env.example .env
# abre .env y reemplaza el valor de ejemplo por tu clave real
```

`.env` está excluido en `.gitignore`, así que nunca se sube a git ni se comparte
por accidente. Alternativa sin archivo `.env`: exportar la variable directamente
en la terminal antes de abrir Jupyter (`export ANTHROPIC_API_KEY="tu-clave-aquí"`).

Si no tienes la clave a mano, el notebook sigue funcionando: muestra un ejemplo
de correo pre-generado en su lugar, para que la clase no se detenga.

Para controlar el costo, la generación de correos corre solo sobre una muestra
de 5 candidatos, nunca sobre el dataset completo.

## Correr los notebooks

```bash
jupyter notebook
```

o desde VS Code / JupyterLab, seleccionando el kernel del entorno `.venv`.
