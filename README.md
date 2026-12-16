[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/SCouto/MLOps)

# MLOps · Demos

Código de las demos del módulo de MLOps. Hay tres proyectos, cada uno con su Dockerfile:

| Carpeta | Qué es | Puerto |
|---|---|---|
| `jupyter_docker/` | Entorno Jupyter para entrenar y exportar los modelos | 8888 |
| `digits/` | App Flask que reconoce un dígito escrito a mano | 5005 |
| `faces/` | App Flask que completa la mitad inferior de una cara con 4 modelos | 5010 |

Los ficheros tienen huecos marcados con `<TODO>` que se completan durante las demos. El código completo está en [`solutions/`](solutions/).

## Requisitos

- Docker (Docker Desktop en Windows o Mac). Comprueba que funciona con `docker run hello-world`.
- Este repositorio: `git clone https://github.com/SCouto/MLOps.git` y `cd MLOps`.

Las versiones de las librerías están fijadas (scikit-learn 1.3.1, la misma que trae la imagen de Jupyter). Un modelo guardado con una versión de scikit-learn puede no cargar con otra, así que no las cambies sin volver a entrenar.

## Demo 0 · Jupyter en Docker

```shell
cd jupyter_docker
docker build -t jupyter-local .
docker run -p 8888:8888 -v "$(pwd)":/home/jovyan/work jupyter-local
```

Abre http://localhost:8888. Si pide token, cópialo del log del terminal.

En Windows con `cmd`, usa `%cd%` en lugar de `$(pwd)`. Gracias a `-v`, los modelos que guarde el notebook aparecen en tu carpeta `jupyter_docker`.

| Notebook | Qué hace |
|---|---|
| `plot_digits_classification.ipynb` | Entrena un clasificador SVC con el dataset de dígitos de scikit-learn y lo guarda en `model.pkl` |
| `plot_multioutput_face_completion.ipynb` | Descarga el dataset Olivetti, entrena 4 modelos y los guarda en `models/` |

El notebook de caras descarga el dataset de internet la primera vez.

## Demo 1 · Digits

1. Ejecuta el notebook de dígitos y completa la última celda para guardar el modelo:

   ```python
   joblib.dump(clf, 'model.pkl')
   ```

2. Completa los dos `<TODO>` de `digits/app.py` (cargar el modelo y predecir).

3. Copia el modelo, construye la imagen y arranca la app:

   ```shell
   cd digits
   cp ../jupyter_docker/model.pkl .
   docker build -t digits-app .
   docker run -p 5005:5000 digits-app
   ```

4. Abre http://localhost:5005 y sube las imágenes de `digits/inputs/`.

El modelo tiene que estar en la carpeta `digits` antes del `docker build`, porque el Dockerfile la copia entera en la imagen.

## Demo 2 · Faces

1. Ejecuta el notebook de caras y completa el `<TODO>` para guardar los 4 modelos:

   ```python
   import os
   import joblib

   os.makedirs('models', exist_ok=True)
   for name, estimator in ESTIMATORS.items():
       joblib.dump(estimator, f"models/{name.replace(' ', '_')}_model.pkl")
   ```

   La app espera los ficheros `Extra_trees_model.pkl`, `K-nn_model.pkl`, `Linear_regression_model.pkl` y `Ridge_model.pkl`.

2. Completa los dos `<TODO>` de `faces/app.py` (cargar los 4 modelos y predecir).

3. Copia los modelos, construye la imagen y arranca la app:

   ```shell
   cd faces
   cp -r ../jupyter_docker/models .
   docker build -t faces-app .
   docker run -p 5010:5000 faces-app
   ```

4. Abre http://localhost:5010 y sube una foto de una cara en primer plano.

Esta demo tiene una trampa a propósito: el resultado no es bueno aunque la app no dé ningún error. Se explica en el vídeo de demos.

## Ficheros de modelo

Los `.pkl` no se suben al repositorio (están en `.gitignore`). Se generan al ejecutar los notebooks. El de Extra trees ocupa unos 99 MB, por encima del límite de GitHub.

## Comandos útiles

```shell
docker ps                          # contenedores en marcha
docker logs -f <CONTAINER_ID>      # ver las peticiones que llegan
docker stop <CONTAINER_ID>         # parar un contenedor
```

Si cambias el código, vuelve a hacer `docker build` y `docker run`: el contenedor no ve los cambios por sí solo.
