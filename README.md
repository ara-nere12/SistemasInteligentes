# Predicción y simulación del rendimiento académico

Prototipo de Sistemas Inteligentes que estima el promedio de un semestre universitario a partir de las calificaciones anteriores. La página permite explorar un cierre hipotético, comparar la estimación con una meta y consultar una orientación académica.

## Usar la página

Abre la [demo en GitHub Pages](https://ara-nere12.github.io/SistemasInteligentes/). Elige un semestre, escribe los promedios anteriores en escala de 0 a 10 y pulsa **Calcular estimación**. Puedes fijar una meta y simular la última nota de entrada.

Para abrirla localmente, descarga el repositorio y abre `docs/index.html` en un navegador moderno. Mantén `docs/seguimiento_academico.css` a su lado. El cálculo se realiza en JavaScript dentro del navegador. Los coeficientes ya están incorporados en el HTML, por lo que la consulta funciona sin Colab y sin cargar archivos.

## Reproducir el entrenamiento

1. Descarga `Predicción_y_simulación_del_rendimiento_académico.ipynb` y `datos completos.xlsx`.
2. Abre el notebook en Google Colab y ejecuta las celdas en orden. Cuando se solicite un archivo, selecciona `datos completos.xlsx`. El notebook lee la hoja **Datos limpios**.
3. Consulta la sección **14. Rendimiento final en el conjunto de prueba** para la evaluación de tercero. En la sección **12. Entrenar y exportar los modelos para la pantalla**, se entrenan y evalúan las regresiones de tercero a sexto y se puede descargar `modelos_semestrales.json`.
4. Si quieres actualizar la demo, incorpora los coeficientes y las métricas exportados al bloque `modelos` en `docs/index.html` y publica el cambio. Sustituir únicamente el JSON deja intacto el cálculo de la página.

El notebook usa **Python, NumPy, pandas, openpyxl** para leer Excel, **Matplotlib, scikit-learn, TensorFlow/Keras y joblib**. La carga y descarga usa `google.colab.files`. Si falta una biblioteca en tu sesión, instálala en Colab antes de ejecutar la sección correspondiente.

## Datos y alcance

El historial procede de [Mendeley Data, versión 1](https://data.mendeley.com/datasets/ykzdzxxf2j/1). `data_raw.xlsx` es el archivo inicial y `datos completos.xlsx` contiene la hoja limpia y el reporte de calidad. La hoja limpia contiene **16,498 registros** con promedios de primero a sexto. El notebook multiplica por 2.5 para convertir de 0–4 a 0–10. Los 62 ceros de sexto se excluyen provisionalmente al ajustar el modelo de ese semestre.

Las regresiones de **3.º a 6.º** se evalúan con calificaciones reales reservadas para prueba. Para **7.º y 8.º**, la página reutiliza el modelo de sexto con los cinco promedios más recientes. Son proyecciones exploratorias pendientes de validar. El semáforo combina la estimación y la tendencia mediante reglas difusas y ofrece una orientación académica.

## Resultados de prueba

Cada fila compara ambos métodos con los mismos registros de prueba para ese semestre. El **MAE** mide el error absoluto medio en puntos de calificación.

| Semestre | Registros de prueba | MAE de la regresión | MAE del promedio simple |
|---|---:|---:|---:|
| 3.º | 3,300 | 0.40 | 0.43 |
| 4.º | 3,300 | 0.37 | 0.44 |
| 5.º | 3,300 | 0.35 | 0.43 |
| 6.º | 3,288 | 0.54 | 0.59 |

## Archivos principales

| Archivo | Función |
|---|---|
| `docs/index.html` | Interfaz, predicción, simulación, gráfica y reglas del semáforo. |
| `docs/seguimiento_academico.css` | Diseño, colores y adaptación a pantallas pequeñas. |
| `Predicción_y_simulación_del_rendimiento_académico.ipynb` | Preparación de datos, entrenamiento, evaluación y exportación. |
| `modelos_semestrales.json` | Interceptos, pesos y métricas de las regresiones exportadas. |
| `data_raw.xlsx` y `datos completos.xlsx` | Historial inicial y archivo limpio usado en Colab. |
| `Predicción y simulación del rendimiento académico.pdf` | Presentación del proyecto. |
