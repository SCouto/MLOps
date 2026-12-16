FROM jupyter/scipy-notebook:latest

WORKDIR /home/jovyan/work

COPY . /home/jovyan/work

EXPOSE 8888

# scikit-learn fijado: la app que sirve el modelo debe usar la misma version
RUN pip install pandas matplotlib scikit-learn==1.3.1 joblib==1.3.2

CMD ["start-notebook.sh", "--NotebookApp.token=''"]

