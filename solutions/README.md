# Soluciones de las demos

Código completo de las demos. En la raíz del repositorio están las versiones con `<TODO>` que se completan en el vídeo.

| Fichero | Qué tiene |
|---|---|
| `jupyter_docker/plot_digits_classification.ipynb` | Guarda el modelo con `joblib.dump(clf, 'model.pkl')` |
| `jupyter_docker/plot_multioutput_face_completion.ipynb` | Guarda los 4 modelos en `models/` con los nombres que espera la app |
| `digits/app.py` | Carga `model.pkl`, predice y corrige las imágenes en blanco sobre negro |
| `faces/app.py` | Carga los 4 modelos y normaliza la entrada a [0, 1] como en el entrenamiento |

## Cómo usarlas

Copia la solución encima del fichero de la raíz y sigue los pasos del README principal. Por ejemplo, para digits:

```shell
cp solutions/digits/app.py digits/app.py
```

Para los notebooks, cópialos a `jupyter_docker/` antes de arrancar Jupyter.

## Resultado esperado

- Digits: 97 % de acierto en test. Con las 6 imágenes de `digits/inputs/` acierta 5 (el `dos.png` sale como 8, porque tiene un trazo muy distinto al del dataset).
- Faces: Extra trees, K vecinos y Ridge dan una mitad inferior con forma de cara. La regresión lineal sale con mucho ruido porque sobreajusta.
