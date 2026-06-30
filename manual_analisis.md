# 📊 Manual de Usuario: Análisis

El módulo de análisis permite la evaluación post-ensayo mediante la superposición gráfica de los datos de control (comando enviado) y los datos reales experimentados por la mesa (monitoreados por acelerómetros).


## 1. Preparación de los Datos
Para realizar la comparación, los datos extraídos de los sensores (acelerogramas) deben ser convertidos a registros de **desplazamiento** mediante herramientas externas (procesamiento numérico) antes de ser cargados aquí.

## 2. Carga y Sincronización
* **Archivo 1:** Se destina a cargar el registro original de comando (el mismo archivo `.txt` usado en el ensayo).
* **Archivo 2:** Se destina al archivo procesado proveniente de los sensores.

## 3. Factores de Ajuste Físico
Al escalar un sismo en los módulos anteriores (`scale`), tanto la amplitud como el vector de tiempo sufren modificaciones. Para que las gráficas coincidan en la post-evaluación, se deben utilizar los siguientes ajustadores:
* **Factor de Amplitud:** Corrige las diferencias de escala en el eje Y (desplazamiento).
* **Factor de Tiempo:** La alteración del tiempo en la simulación es dependiente del factor de amplitud usado, rigiéndose bajo la proporción de aceleración de la gravedad: $1 / (	ext{factor amplitud})^2$.
* **Inicio (s):** Permite corregir desfases temporales (retrasos en la activación de sensores o tiempo de latencia de 5s), ajustando el punto de partida del registro en el eje X para alinear ambas ondas.

## 4. Visualización
* **Generar Gráfica:** Traza ambas curvas (Archivo 1 y Archivo 2) en el lienzo derecho. Esto permite a los estudiantes evaluar el amortiguamiento de la mesa, el porcentaje de error mecánico o las distorsiones inerciales del sistema físico.
