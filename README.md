# Proyecto: Predecir Ventas Telefono Celular

Modelo predictivo que cubra las necesidades, para potenciar la
marca y realizar una venta más efectiva de equipos de comunicacion.

# Estructura
```
sales/
├─ src/
│  ├─ make_dataset.py
│  ├─ train_model.py
│  └─ predict_model.py
├─ notebooks/
│  ├─ Building.ipynb
│  └─ model.ipynb
├─ data/
├─ models/
├─ requirements.txt
├─ config.yaml
└─ .gitignore
```
# Pasos para la ejecución
## Paso 1: Clonar el Proyecto
```
git clone https://github.com/<USER>/salesDMC.git
```
## Paso 2: Instalar los pre-requisitos
```
cd salesDMC/

pip install -r requirements.txt
```
## Paso 3: Ejecutar las pruebas en el entorno
```
python src/make_dataset.py
python src/train_model.py
python src/predict_model.py
```
## Paso 4: Guardar los cambios en el Repo
```
git add .

git commit -m "Pruebas Finalizadas"

git push
```
