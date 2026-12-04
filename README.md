# Natural-Scenes-Classification-MLP-VS-CNN
## Clasificación Automática de Escenarios Naturales con Deep Learning (MLP vs. CNN)

Prototipo funcional de clasificación automática de imágenes basado en redes neuronales profundas, desarrollado bajo la metodología **CRISP-DM**. El proyecto compara el desempeño de un modelo base Perceptrón Multicapa (**MLP**) frente a una Red Neuronal Convolucional (**CNN**) regularizada para categorizar entornos naturales con alta similitud visual.

> **Dato curioso / Evolución del proyecto:** Este repositorio representa la continuación y escalamiento técnico y/o acádemico de mi desarrollo previo con redes densas: [Multilayer-Perceptron-Neural-Network](https://github.com/PaulaComputing/Multilayer-Perceptron-Neural-Network-), llevando los fundamentos del Perceptrón Multicapa hacia arquitecturas convolucionales aplicadas a visión por computador.

- **Asignatura:** Técnicas Avanzadas de Machine Learning I (TLY1102)
- **Autores:** Contribuidores del repositorio y proyecto en Google Colab
- **Fecha:** Noviembre 2026
- **Tecnologías:** Python 3, TensorFlow / Keras, Scikit-Learn, KaggleHub, Matplotlib, Seaborn

---

## Descripción del Problema y Metodología

La etiquetación manual de fotografías de entornos naturales en plataformas de turismo o monitoreo ambiental es costosa y propensa a errores, especialmente ante escenarios con paletas cromáticas y estructuras visuales similares (como nieve, roca y cielo despejado).

Siguiendo el estándar **CRISP-DM**, se diseñó una variante experimental controlada a partir del dataset *Intel Image Classification* (Kaggle):
- **Clases seleccionadas (3):** `Bosque` (*forest*), `Glaciar` (*glacier*) y `Montaña` (*mountain*).
- **Preprocesamiento:** Redimensionamiento uniforme a $128 \times 128 \times 3$ píxeles y partición estratificada (80% entrenamiento / 20% validación + conjunto `seg_test` independiente).
- **Reproducibilidad:** Semilla global fijada en `SEMILLA = 42`.
- **Arquitecturas evaluadas:**
  1. **Modelo Base (MLP):** Procesamiento plano de píxeles para establecer una línea base y evidenciar sus limitaciones espaciales.
  2. **Modelo Mejorado (CNN Regularizada):** Incorpora bloques convolucionales con *Data Augmentation*, *Batch Normalization*, *Dropout*, regularización *L2* y *Early Stopping*.

---

## KPIs del Proyecto

- **KPI 1 (Precisión Global):** Alcanzar un *Accuracy* $\ge 88\%$ en el conjunto independiente `seg_test`, superando en al menos 10 puntos porcentuales al modelo base MLP.
- **KPI 2 (Reducción de Confusión Crítica):** Disminuir en al menos un 50% los errores cruzados entre las clases `Glaciar` y `Montaña` respecto al MLP.
- **KPI 3 (Generalización y Eficiencia):** Lograr una arquitectura más compacta en parámetros que el MLP y mantener una brecha de sobreajuste (*Train Accuracy - Val Accuracy*) menor al 5%.

---

## Cómo Explorar y Ejecutar el Proyecto

Para proteger la integridad del archivo original y permitir que realices tus propias pruebas sin alterar este repositorio, la ejecución debe realizarse **únicamente de forma local** en tu equipo o subiendo una copia personal a tu cuenta de Google Colaboratory.

### Opción 1: Clonar y explorar en Visual Studio Code (Local)

1. Abre una terminal en tu computadora (o dentro de VS Code) y clona el repositorio:
   ```bash
   git clone [https://github.com/](https://github.com/)<TU-USUARIO>/<NOMBRE-DEL-REPOSITORIO>.git

Ingresa a la carpeta del proyecto y ábrelo en VS Code:

Bash
cd <NOMBRE-DEL-REPOSITORIO>
code .
Asegúrate de tener instalada la extensión oficial de Jupyter y Python en VS Code.

Selecciona tu entorno virtual/kernel de Python e instala las dependencias necesarias (tensorflow, kagglehub, scikit-learn, pandas, matplotlib, seaborn) antes de ejecutar las celdas.

Opción 2: Descargar y ejecutar en Google Colab (Recomendado para GPU T4)
El notebook está configurado para descargar automáticamente el dataset desde Kaggle mediante kagglehub y crear la estructura de directorios (data/, models/, images/):

Haz clic en el archivo .ipynb dentro de este repositorio y presiona el botón Download raw file (ícono de descarga) para guardarlo en tu escritorio.

Ingresa a Google Colaboratory.

En el menú superior, selecciona Archivo > Subir cuaderno (File > Upload notebook) y elige el archivo descargado desde tu equipo.

Activa la aceleración por hardware en Entorno de ejecución > Cambiar tipo de entorno de ejecución > GPU T4.

Ejecuta las celdas secuencialmente.
