# 📁 Manual de Usuario: Lectura de Archivos

Este módulo permite el ingreso de registros de desplazamiento correspondientes a eventos sísmicos reales o sintéticos para su reproducción en la mesa vibratoria.


## 1. Carga de Archivos
* **Seleccionar Archivo:** Al presionar este botón, se abre el explorador del sistema para cargar un archivo de texto (`.txt`) con la serie de datos de desplazamiento en centímetros. Es indispensable que el archivo mantenga un formato de ingreso fijo.
* **Previsualización:** En la parte inferior izquierda se encuentra un área de texto que permite visualizar los datos numéricos crudos cargados, garantizando la correcta importación.
* **Gráfica Principal (Derecha):** Presenta una vista previa visual de la serie original superpuesta con los puntos resampleados.

## 2. Configuración de Escalas
* **`delta_s`:** Define el intervalo de remuestreo del registro de desplazamientos en el eje vertical (ajusta la separación entre los puntos de datos).
* **`scale` (Factor de Escala):** Parámetro esencial que escala tanto la amplitud como el vector de tiempo del evento sísmico. Esto adapta el sismo a las condiciones operativas y dimensiones físicas de la mesa vibratoria.

## 3. Configuración Serial
* **Puerto Serial:** Se debe indicar el puerto al que está conectada la placa Arduino (`COMx` en Windows o `/dev/ttyUSBx` en Linux).
* **Baud Rate:** Define la velocidad de comunicación (bps). Debe coincidir estrictamente con el código interno de Arduino para evitar pérdidas de paquetes.

## 4. Ejecución
1. Presiona **Resamplear** cada vez que modifiques una escala o cargues un archivo nuevo. Esto actualiza el vector de datos internamente.
2. Presiona **SEND** para iniciar la transmisión al hardware. La simulación comenzará automáticamente tras un retardo de seguridad de 5 segundos.
