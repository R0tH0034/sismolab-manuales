# 🎯 Manual de Usuario: Posicionamiento

Este módulo permite un control cinemático detallado para mover la mesa vibratoria de un punto a otro de manera controlada y suave.


## 1. Parámetros de Posicionamiento
* **Amplitud (mm):** Define la distancia absoluta del trayecto a recorrer.
* **Tiempo (s):** Determina cuánto tiempo le tomará al actuador completar el desplazamiento.
* **Dirección:** Define el sentido del movimiento (Izquierda / Derecha) sobre el eje uniaxial.

> ⚠️ **Consideración Cinemática:** Es fundamental mantener una relación coherente entre amplitud y tiempo. Valores de desplazamiento muy altos en tiempos excesivamente cortos forzarán aceleraciones destructivas. Inversamente, trayectos cortos con tiempos prolongados causarán movimientos lentos ineficientes.

## 2. Escalas y Control
* **Escalas:** Se permite ajustar el remuestreo (`delta_s`). El factor `scale` generalmente no se recomienda modificar en esta vista para mantener la precisión del posicionamiento en milímetros reales.
* **Configuración Serial:** Permite establecer la comunicación (Puerto y Baudrate) con la placa de control.

## 3. Ejecución
* Presione **Generar** para trazar el perfil de movimiento (el cual se previsualizará en la gráfica derecha).
* Presione **Enviar** para transmitir la orden. La ejecución física comenzará tras 5 segundos de espera.
