# 〰️ Manual de Usuario: Señal Senoidal

Este módulo está destinado a definir vectores de posicionamiento armónicos para ejecutar simulaciones senoidales puras, útiles para caracterizar el equipo o ensayar estructuras a frecuencias específicas.


## 1. Parámetros de la Señal
La interfaz calcula matemáticamente la onda en base a cuatro parámetros ingresados en formato decimal:
* **Frecuencia (Hz):** Número de ciclos por segundo. 
* **Período (s):** Tiempo para completar un ciclo. 
  > 💡 **Nota:** La frecuencia y el período son inversamente proporcionales ($f = 1/T$). Al modificar uno, el sistema actualizará automáticamente el otro para evitar inconsistencias.
* **Amplitud (mm):** Desplazamiento máximo desde el punto de equilibrio.
* **Duración (s):** Tiempo total que durará la simulación en la mesa vibratoria.

## 2. Configuración de Escalas y Hardware
* **Escalas (`delta_s`, `scale`):** Al igual que en la lectura de archivos, permiten ajustar el remuestreo de los puntos y la escala general de la onda generada.
* **Configuración Serial:** Selecciona el puerto (ej. `COM3`) y el Baud Rate (ej. `250000`) para emparejar la comunicación con la Raspberry/Arduino del laboratorio.

## 3. Monitorización y Ejecución
* **Previsualización:** El lienzo derecho grafica inmediatamente la curva generada frente a los puntos resampleados a ser enviados. En la parte inferior izquierda se provee un esquema referencial teórico sobre el significado de amplitud y período.
* **Resamplear:** Obligatorio de pulsar tras ajustar parámetros para regenerar el arreglo de datos.
* **SEND:** Envía el vector final a la máquina. El actuador iniciará su movimiento tras 5 segundos.
