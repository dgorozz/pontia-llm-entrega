# Entrega Módulo LLM

*Ejercicio realizado por Daniel Gómez Rodríguez*

## Contenido

Este repositorio contiene la resolución de la práctica final del módulo de *Large Language Models*.

El ejercicio al completo se desarrolla en el archivo `entrega.ipynb`, en formato notebook.

Además, en data se dispone el PDF usado para el RAG y la base de datos vectorial local. A lo largo del notebook se explica cómo se ha generado. En cualquier caso, se puede volver a generar.

Hay una archivo llamado `example.env` donde se define la variable de entorno `GOOGLE_API_KEY` pero se deja vacía. Para poder usar el cuaderno, será necesario completarlo con tu api key obtenida desde Google AI Studio y cambiar el nombre del archivo a `.env` (a secas). Con `load_dotenv()` se cargará, siempre y cuando el nombre del archivo esté correcto.

## Uso

El proyecto es un proyecto UV, por lo que es necesario tenerlo instalado para poder crear el entorno.

Clona el repositorio y ábrelo con la terminal. Ejecuta `uv venv` para crear el entorno y `uv sync` para sincronizar todas las librerías e instalaciones. Con ello, ya se podría lanzar el cuaderno.

Hay algunas librerías de las que no se hacen uso, pero que se han utilizado para practicar algunas cosas (`unstructured` o `openai`, por ejemplo). Igualmente, se mantienen como requisitos.
