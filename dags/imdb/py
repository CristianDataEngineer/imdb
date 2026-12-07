```python
from airflow.sdk import dag,task
from databricks.sdk import WorkspaceClient

origen = "/home/crist/projects/airflow-databricks/source/"
destino = "/Volumes/imdb/landing/raw/"
archivos = ["title.ratings.tsv.gz","title.principals.tsv.gz","title.basics.tsv.gz","name.basics.tsv.gz"]

@dag(schedule=None)
def upload_to_databricks():
    @task
    def subir(archivo):
        w = WorkspaceClient()
        with open(origen + archivo, "rb") as f:
            w.files.upload(destino + archivo, f, overwrite=True)
    subir.expand(archivo=archivos)

upload_to_databricks()
