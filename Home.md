# Proyecto: Control de Carro con ESP32 vía HTTP y MQTT

Este proyecto implementa un sistema en el que el ESP32 recibe instrucciones a través de peticiones **HTTP** y las publica en un **broker MQTT**.  
El ESP32 puede almacenar credenciales WiFi en memoria, permitiendo reconectarse automáticamente tras un reinicio.  
También se exponen endpoints de configuración y healthcheck para verificar el estado del dispositivo.

---

## Introducción
El ESP32 se configuró para recibir comandos mediante un servidor HTTP y luego publicarlos en un **servidor MQTT**.  
Se probaron diferentes escenarios para validar la persistencia de la configuración y la conectividad:

Este proyecto implementa el control de un carro usando peticiones **HTTP** en lugar de Bluetooth, y la integración con **MQTT** para publicar las instrucciones recibidas.  
El ESP32 puede recibir instrucciones de movimiento (adelante, atrás, giro derecha, giro izquierda) con parámetros de **velocidad** y **duración** (máximo 5 segundos).  
También se exponen endpoints de configuración y healthcheck para verificar el estado del dispositivo.

---

## Introducción
El ESP32 se configuró para recibir comandos a través de un servidor HTTP y luego publicarlos en un **broker MQTT**.  
Se probaron diferentes escenarios para validar la persistencia de la configuración y la conectividad:

-  Prueba de reinicio: se apagó y volvió a encender el ESP32 y se comprobó que las credenciales WiFi se guardaron correctamente en memoria, ya que se reconectó de manera exitosa.  
-  Validación de conexión: pruebas de conectividad al broker y servidor.  
-  Integración con Arduino IDE: verificación de la correcta carga del firmware y conexión del ESP32.  
-  Diagrama de secuencia: se documenta el flujo de comunicación entre el cliente, el ESP32 y el broker MQTT.  

 Aquí se incluyen imágenes de cada prueba realizada:  
![Imagen de WhatsApp 2025-10-01 a las 22 20 55_1b5d1da7](https://github.com/user-attachments/assets/f53269b2-2db0-454b-9702-ec28d93d2796)

![Imagen de WhatsApp 2025-10-01 a las 22 21 01_24f36df3](https://github.com/user-attachments/assets/777f16aa-e955-4c45-b22e-7782e1277e71)
 
![Imagen de WhatsApp 2025-10-01 a las 22 21 55_a7c572ec](https://github.com/user-attachments/assets/8f9a04d7-65bd-4d4e-abdf-bbd0587353d5)

![Imagen de WhatsApp 2025-10-01 a las 22 22 38_f48be849](https://github.com/user-attachments/assets/39879018-3315-4d1c-9f56-a95a183bfdb2)


---

## Endpoints

### `GET /`
Devuelve un formulario HTML para la configuración de WiFi cuando el ESP32 está en modo **Access Point (AP)**.

### `POST /configure`
Recibe un JSON con las credenciales de red WiFi:
```json
{
  "ssid": "NOMBRE_RED",
  "password": "CONTRASEÑA"
}
