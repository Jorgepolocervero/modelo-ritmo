# ¿A qué ritmo voy a salir?

Proyecto didáctico para explorar modelos que estiman el ritmo medio de una carrera. Incluye datos de práctica, visualizaciones y tres notebooks que avanzan desde una regresión lineal hasta la preparación de una exportación de Strava.

## Datos

`carreras_ejemplo_leccion1.csv` contiene 48 salidas de práctica con fecha, distancia, desnivel, pulso medio y ritmo. No es el historial real del corredor. El README original dejaba pendiente repetir el análisis con 710 actividades de Strava; esa exportación todavía debe incorporarse localmente siguiendo la lección 3.

## Recorrido

### 1. Primer modelo

Abre [`01-mi-primer-modelo.ipynb`](01-mi-primer-modelo.ipynb). Presenta una regresión lineal con distancia, desnivel y pulso medio. Separa al azar el 75 % de las salidas para entrenar y el 25 % para probar.

El resultado que acompaña a esta práctica es un MAE de **0,32 min/km** (unos 19 segundos por kilómetro), frente a **1,05 min/km** al predecir siempre la media. El ejercicio introduce la separación entre entrenamiento y prueba, la lectura del MAE y la interpretación de coeficientes con unidades distintas.

### 2. Árboles y bosque

Abre [`02-practica-puente-segundo-modelo.ipynb`](02-practica-puente-segundo-modelo.ipynb). Compara, con 36 salidas para entrenar y 12 para probar, la predicción por la media, la regresión lineal, dos árboles y un bosque aleatorio.

| Modelo | MAE de prueba (min/km) |
| --- | ---: |
| Siempre la media | 1,05 |
| Regresión lineal | 0,32 |
| Árbol sin límite | 0,34 |
| Árbol con `max_depth=3` | 0,30 |
| Bosque aleatorio de 100 árboles | 0,27 |

La práctica muestra el sobreajuste: el árbol sin límite memoriza el entrenamiento y luego rinde peor en datos no vistos. Los resultados de esta práctica usan esa partición y no deben compararse directamente con las métricas de la lección 3.

### 3. Evolución, planificación y Strava

Abre [`03-modelo-ritmo-con-strava.ipynb`](03-modelo-ritmo-con-strava.ipynb). Incluye gráficos cronológicos de ritmo y pulso, histogramas y entradas normalizadas por fecha. Compara modelos con una separación cronológica de entrenamiento, validación y prueba; también permite introducir distancia y desnivel para obtener una estimación de ritmo y tiempo total.

El ritmo estimado es una referencia basada en los datos disponibles, no una recomendación de ritmo objetivo. El pulso medio no se usa para la estimación previa a la salida, porque solo se conoce después de correr. El desnivel positivo acumulado por distancia sirve como aproximación de la exigencia de la ruta, pero no describe las pendientes de cada tramo.

## Incorporar datos de Strava

1. Solicita una exportación de la cuenta desde la web de Strava, en **Configuración → Mi cuenta → Descargar tus datos**.
2. Descomprime el archivo y coloca `activities.csv` en `datos_strava/activities.csv`.
3. En el capítulo de Strava del tercer notebook, revisa los nombres de las columnas y las unidades. Ajusta el mapa si el CSV no usa los nombres esperados.
4. Ejecuta las celdas de preparación. Se guardará `datos_strava/carreras_modelo.csv`.
5. Reinicia el kernel y ejecuta el notebook desde arriba; cargará automáticamente el CSV preparado.

La carpeta `datos_strava/` está en `.gitignore` para no incluir datos personales en Git. La importación real todavía no está verificada con una exportación de Strava en este workspace.

## Requisitos

Python, Jupyter, pandas, matplotlib y scikit-learn.
