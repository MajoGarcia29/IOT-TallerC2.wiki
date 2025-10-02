# Proyecto: Diseño e Implementación de un Sistema IoT con Configuración Dinámica de Red WiFi en ESP32”

Autores: Maria Jose Garcia, Axel Daniel Bedoya, Sara Zuluaga

## Introducción

En el marco del desarrollo de soluciones de Internet de las Cosas (IoT), los dispositivos deben ofrecer al usuario final mecanismos sencillos y eficientes para su configuración, evitando procesos técnicos complejos como la reprogramación del microcontrolador. Con este propósito, se diseñó e implementó una solución IoT basada en el microcontrolador **ESP32**, cuyo objetivo principal es permitir la configuración dinámica de la red WiFi mediante una interfaz amigable.  

La propuesta consiste en que, en ausencia de credenciales almacenadas, el ESP32 inicie en modo *Access Point (AP)* y despliegue un portal cautivo o interfaz web local. A través de este portal, el usuario podrá registrar las credenciales de la red (SSID y contraseña), las cuales se almacenarán en memoria no volátil (EEPROM o SPIFFS), garantizando que el dispositivo pueda reconectarse automáticamente sin necesidad de intervención adicional.  

Este proyecto contempla no solo la implementación técnica en **Arduino**, sino también la aplicación de buenas prácticas de ingeniería, documentación detallada del diseño (diagramas UML, esquemáticos eléctricos y código comentado), y la validación funcional mediante prototipado. Asimismo, se incluye la documentación de los endpoints expuestos para interacción con el sistema, la colección de pruebas en Postman y el repositorio en GitHub con la respectiva Wiki/README.  

En síntesis, esta solución busca demostrar cómo un enfoque metodológico en IoT puede facilitar la usabilidad de los dispositivos conectados, al tiempo que cumple con estándares de diseño, escalabilidad y documentación exigidos en proyectos académicos y profesionales.


---
-  Prueba de reinicio: se apagó y volvió a encender el ESP32 y se comprobó que las credenciales WiFi se guardaron correctamente en memoria, ya que se reconectó de manera exitosa.  
-  Validación de conexión: pruebas de conectividad al broker y servidor.  
-  Integración con Arduino IDE: verificación de la correcta carga del firmware y conexión del ESP32.  
-  Diagrama de secuencia: se documenta el flujo de comunicación entre el cliente, el ESP32 y el broker MQTT.  

 Aquí se incluyen imágenes de cada prueba realizada:  
<img src="https://github.com/user-attachments/assets/f53269b2-2db0-454b-9702-ec28d93d2796" alt="Imagen 1" width="300"/>

<img src="https://github.com/user-attachments/assets/777f16aa-e955-4c45-b22e-7782e1277e71" alt="Imagen 2" width="300"/>

![Imagen de WhatsApp 2025-10-01 a las 22 21 55_a7c572ec](https://github.com/user-attachments/assets/8f9a04d7-65bd-4d4e-abdf-bbd0587353d5)

![Imagen de WhatsApp 2025-10-01 a las 22 22 38_f48be849](https://github.com/user-attachments/assets/39879018-3315-4d1c-9f56-a95a183bfdb2)


---

## Endpoints

### `GET /`
Devuelve un formulario HTML para la configuración de WiFi cuando el ESP32 está en modo **Access Point (AP)**.

### `POST /configure`
Recibe un JSON con las credenciales de red WiFi:
```
json
{
  "ssid": "NOMBRE_RED",
  "password": "CONTRASEÑA"
}
``` 



# Manejo de credenciales en memoria no volátil (NVS)

Cuando el usuario ingresa un SSID y password:
prefs.putString("ssid", ssid);
prefs.putString("password", pass);
Eso guarda en la NVS (parte de la memoria Flash).
Es decir, queda grabado como:


```arduino
"ssid" → MiWiFi
"password" → 12345678
``` 

Luego, cuando el ESP32 arranca otra vez:

```cpp
String ssid = prefs.getString("ssid", "");
String pass = prefs.getString("password", "");
``` 

Se recuperan esos valores desde la memoria Flash:

Si existen → el ESP32 se conecta automáticamente al WiFi.
Si no existen → arranca en modo AP para pedir credenciales.
El uso de Preferences permite cumplir con el requisito de usar memoria no volátil para almacenar la configuración.

## Diagrama de Secuencia

A continuación se muestra el flujo de comunicación entre el **cliente**, el **ESP32** y el **broker MQTT**.  


<img src="https://github.com/user-attachments/assets/635b2645-ed5f-479f-ac7e-9184d2ba450f" alt="Diagrama de flujo" style="width:30%;"/>



---