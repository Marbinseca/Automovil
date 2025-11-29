# Análisis de Precios de Automóviles

Este proyecto presenta un análisis de datos exploratorio (EDA) y la implementación de un modelo de regresión lineal para predecir el precio de los automóviles a partir de sus características. El análisis se realiza en un entorno de Jupyter Notebook (`car.ipynb`).

## 📜 Descripción del Proyecto

El notebook realiza un proceso completo de análisis de datos, que incluye:

1. **Carga y Limpieza de Datos**: Carga de un dataset desde Google Drive, traducción de columnas al español y manejo de valores nulos.
2. **Análisis Exploratorio (EDA)**: Visualización de las relaciones entre las características de los vehículos y su impacto en el precio, utilizando gráficos interactivos con Plotly.
3. **Modelado y Evaluación**: Entrenamiento de un modelo de regresión lineal con Scikit-learn para predecir precios y evaluación de su rendimiento con métricas como MAE, MSE y R².

## 🛠️ Tecnologías Utilizadas

- **Python**
- **Pandas** y **NumPy** para la manipulación de datos.
- **Plotly** para visualizaciones interactivas.
- **Scikit-learn** para el modelo de machine learning.
- **gdown** para descargar el dataset desde Google Drive.

## 🚀 Cómo Ejecutar el Proyecto

Puedes ejecutar este proyecto de tres maneras diferentes, dependiendo de tu preferencia.

### Opción 1: Entorno Local (Recomendado)

Esta es la forma tradicional de ejecutar un proyecto de ciencia de datos en tu propia máquina.

1. **Clona el repositorio:**

   ```bash
   git clone <URL-del-repositorio>
   cd <nombre-del-repositorio>
   ```

2. **Crea un entorno virtual (recomendado):**

   ```bash
   python -m venv venv
   En Linux/macOS: source venv/bin/activate
   En Windows: venv\Scripts\activate
   ```

3. **Instala las dependencias:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Inicia Jupyter Notebook:**

   ```bash
   jupyter notebook car.ipynb
   ```

### Opción 2: VSCode con Extensión de Google Colab

Si prefieres la comodidad de VSCode pero quieres usar el poder de cómputo de Google Colab, puedes usar la extensión de Google Colab.

1. **Instala la extensión**: Busca e instala la extensión **"Google Colab"** desde el Marketplace de VSCode.
2. **Abre el notebook**: Abre el archivo `car.ipynb` en VSCode.
3. **Conéctate al kernel de Colab**:
   - En la esquina superior derecha del notebook, haz clic en "Seleccionar Kernel".
   - Elige la opción **"Conectar a un entorno de ejecución de Google Colab"**.
   - Se te pedirá que inicies sesión con tu cuenta de Google.
4. **Ejecuta las celdas**: Una vez conectado, puedes ejecutar las celdas del notebook como lo harías normalmente. El código se ejecutará en un servidor de Google Colab.

### Opción 3: Google Colab (en el navegador)

Esta es la opción más sencilla si no quieres instalar nada en tu máquina.

1. **Abre Google Colab**: Ve a [colab.research.google.com](https://colab.research.google.com).
2. **Sube el notebook**:
   - Haz clic en `Archivo` > `Subir notebook...`.
   - Selecciona el archivo `car.ipynb` de tu computadora.
3. **Ejecuta el código**: Ejecuta las celdas del notebook en orden. El dataset se descargará automáticamente desde Google Drive.

## 📊 Dataset

El conjunto de datos se obtiene de una fuente pública en Google Drive y contiene 29 columnas con características de 201 vehículos, como marca, estilo, peso, caballos de fuerza y precio. El notebook se encarga de descargarlo automáticamente.

## ⚠️ Nota Importante sobre la Visualización

Es posible que algunos gráficos interactivos (especialmente los de Plotly) no se rendericen correctamente al ver el notebook directamente en GitHub. Para asegurar una experiencia de visualización óptima e interactiva, se recomienda utilizar **nbviewer**.

👉 **[Haga clic aquí para ver el notebook en nbviewer](https://nbviewer.org/github/Marbinseca/Automovil/blob/main/car.ipynb)**
