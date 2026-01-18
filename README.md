# API REST - Prediccion de ventas de helados

## Descripcion
Modelo de Regresion Lineal (scikit-learn) que predice ventas de helados segun la temperatura.
La prediccion se consume mediante una API REST.

## Archivos
- datos_helados.csv: dataset
- entrenar_modelo.py: entrena y guarda modelo_helados.pkl
- app.py: API REST con Flask
- requirements.txt: dependencias

## Entrenamiento
pip install -r requirements.txt
python entrenar_modelo.py

## Ejecutar en local
python app.py

## Probar endpoint
POST /predict
Body JSON:
{"temperatura": 30}
