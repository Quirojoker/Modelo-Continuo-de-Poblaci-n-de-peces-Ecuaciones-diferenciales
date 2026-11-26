# Taller 05: Modelos Continuos de Población de Peces

Proyecto desarrollado en **Python** para el curso de **Modelamiento Matemático**, enfocado en el modelado, resolución numérica y análisis de dinámicas poblacionales de peces en tiempo continuo.

## Fundamento de los modelos

Los modelos continuos describen la tasa de cambio instantánea de la población $P(t)$ respecto al tiempo $t$ mediante ecuaciones diferenciales ordinarias (EDO):

* **Crecimiento exponencial continuo:**
  $$\frac{dP}{dt} = r P$$

* **Crecimiento logístico continuo** (con tasa intrínseca $r$ y capacidad de carga $K$):
  $$\frac{dP}{dt} = r P \left(1 - \frac{P}{K}\right)$$

* **Modelos con cosecha o pesca** (extracción constante o proporcional), evaluando puntos de equilibrio, estabilidad y umbrales críticos de explotación.

## Contenido del repositorio

* Cuaderno de Jupyter / scripts con la formulación de los modelos continuos, solución analítica o numérica, análisis de equilibrios y gráficas de trayectorias poblacionales.
* `.gitignore`: Exclusión de archivos temporales, caché y entornos virtuales.

## Herramientas utilizadas

* **Python 3** y **Jupyter Notebook**
* **NumPy** y **SciPy** (cálculo numérico y solución de EDOs)
* **Matplotlib** (visualización de dinámicas poblacionales)
* 
