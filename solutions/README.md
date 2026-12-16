# Soluciones de las demos

Código completo de las tres demos del módulo. En la raíz del repositorio están las versiones con `<TODO>` que se completan durante los vídeos.

| Carpeta | Qué cambia respecto a la versión con TODO |
|---|---|
| `jupyter_docker/` | Los notebooks guardan los modelos con `joblib.dump` (`model.pkl` y `models/*.pkl`) |
| `digits/app.py` | Carga `model.pkl` y llama a `model.predict` |
| `faces/app.py` | Carga los 4 modelos de `models/` y predice la mitad inferior de la cara |

Para usar una solución, copia el fichero encima del de la raíz (por ejemplo `cp solutions/digits/app.py digits/app.py`) y sigue los pasos del README principal.

Cada `app.py` incluye un bloque comentado marcado como `MEJORA` que se activa en la demo para enseñar el problema de entrenamiento vs. serving.
