# Proyecto: Diseño e Implementación de un Sistema IoT con Configuración Dinámica de Red WiFi en ESP32

**Autores:** María José García, Axel Daniel Bedoya, Sara Zuluaga  

## Introducción  

En el marco del desarrollo de soluciones de Internet de las Cosas (IoT), los dispositivos deben ofrecer al usuario final mecanismos sencillos y eficientes para su configuración, evitando procesos técnicos complejos como la reprogramación del microcontrolador.  

Con este propósito, se diseñó e implementó una solución IoT basada en el microcontrolador **ESP32**, cuyo objetivo principal es permitir la configuración dinámica de la red WiFi mediante una interfaz amigable.  

La propuesta consiste en que, en ausencia de credenciales almacenadas, el ESP32 inicie en modo *Access Point (AP)* y despliegue un portal cautivo o interfaz web local. A través de este portal, el usuario podrá registrar las credenciales de la red (SSID y contraseña), las cuales se almacenarán en memoria no volátil (EEPROM o SPIFFS), garantizando que el dispositivo pueda reconectarse automáticamente sin necesidad de intervención adicional.  

Este proyecto contempla no solo la implementación técnica en **Arduino**, sino también la aplicación de buenas prácticas de ingeniería, documentación detallada del diseño (diagramas UML, esquemáticos eléctricos y código comentado), y la validación funcional mediante prototipado. Asimismo, se incluye la documentación de los endpoints expuestos para interacción con el sistema, la colección de pruebas en Postman y el repositorio en GitHub con la respectiva Wiki/README.  

En síntesis, esta solución busca demostrar cómo un enfoque metodológico en IoT puede facilitar la usabilidad de los dispositivos conectados, al tiempo que cumple con estándares de diseño, escalabilidad y documentación exigidos en proyectos académicos y profesionales.  

---

- **Prueba de reinicio:** se apagó y volvió a encender el ESP32 y se comprobó que las credenciales WiFi se guardaron correctamente en memoria, ya que se reconectó de manera exitosa.  
- **Validación de conexión:** pruebas de conectividad al broker y servidor.  
- **Integración con Arduino IDE:** verificación de la correcta carga del firmware y conexión del ESP32.  
- **Diagrama de secuencia:** se documenta el flujo de comunicación entre el cliente, el ESP32 y el broker MQTT.  

Aquí se incluyen imágenes de cada prueba realizada:  

![Imagen de WhatsApp 2025-10-01 a las 23 14 48_33a94830](https://github.com/user-attachments/assets/e6e1348a-00c6-469c-88ce-fb4c1e1ee90d)
 
<img width="666" height="807" alt="Captura de pantalla 2025-10-06 072545" src="https://github.com/user-attachments/assets/e2e2244b-083b-453e-8cf2-d2786b358691" />

Se registran las credenciales:


<img width="641" height="750" alt="Captura de pantalla 2025-10-06 072624" src="https://github.com/user-attachments/assets/93954c8b-d62f-4c68-9ede-e3f6c5a89e71" />

Muestra mensaje de guardado y reiniciado:
<img width="641" height="730" alt="Captura de pantalla 2025-10-06 072659" src="https://github.com/user-attachments/assets/c0f2aa0e-7373-48eb-892e-f9230740ed59" />


![Imagen de WhatsApp 2025-10-01 a las 22 21 55_a7c572ec](https://github.com/user-attachments/assets/8f9a04d7-65bd-4d4e-abdf-bbd0587353d5)  
![Imagen de WhatsApp 2025-10-01 a las 22 22 38_f48be849](https://github.com/user-attachments/assets/39879018-3315-4d1c-9f56-a95a183bfdb2)  

---

## Puntos importantes del código  
### El handler `send(e)` se encarga de controlar el comportamiento del formulario en la interfaz web del ESP32.  
Su funcionamiento es el siguiente:

1. **Evita la recarga de la página** al presionar el botón **“Guardar”**.  
2. **Envía los datos del formulario** (SSID y contraseña) como un objeto **JSON** al endpoint `/configure` del ESP32.  
3. **Espera la respuesta del ESP32**, por ejemplo: `"Credenciales guardadas correctamente"`.  
4. **Muestra un mensaje** con `alert()` usando el contenido de la respuesta.

### Uso de Preferences (NVS)  
Se almacenan las credenciales en memoria no volátil (flash), lo que permite que el ESP32 recuerde la red WiFi incluso después de reiniciar. Esto es superior a EEPROM, ya que **Preferences** maneja la memoria en bloques y ofrece mayor seguridad.  

### Captive Portal básico con DNS Server  
Se implementa un portal cautivo que redirige cualquier dirección escrita por el usuario al formulario de configuración. Esto facilita la conexión inicial, lo que resulta muy práctico en dispositivos IoT.  

### Funciones  
- `tryConnectSavedWiFi()` → conecta con credenciales guardadas.  
- `startConfigAP()` → levanta el AP de configuración.  
- `handleRoot()`, `handleConfigure()`, `handleStatus()`, `handleReset()` → cada endpoint cumple una función específica.  

### Interfaz Web con HTML y CSS embebido  
La página mostrada al usuario es sencilla pero bien diseñada: incluye formulario limpio, mensajes de estado y validación con JavaScript usando `fetch`.  

### Endpoints REST en JSON  
La implementación de endpoints es acertada, ofreciendo flexibilidad para integraciones:  
- `/configure` → guarda credenciales.  
- `/status` → devuelve estado actual en JSON.  
- `/reset` → borra credenciales y reinicia.  

Esto facilita la integración con aplicaciones móviles o servicios externos.  



---

### GET `/`  
Devuelve un formulario HTML para la configuración de WiFi cuando el ESP32 está en modo **Access Point (AP)**.  

### POST `/configure`  
Recibe un JSON con las credenciales de red WiFi:  

```
{
  "ssid": "NOMBRE_RED",
  "password": "CONTRASEÑA"
}
```

## Manejo de credenciales en memoria no volátil (NVS)

Cuando el usuario ingresa un SSID y contraseña:

```
prefs.putString("ssid", ssid);
prefs.putString("password", pass);
```

Eso guarda en la NVS (parte de la memoria Flash). Es decir, queda grabado como:

```
"ssid" → MiWiFi
"password" → 12345678
```

Luego, cuando el ESP32 arranca otra vez:

```
String ssid = prefs.getString("ssid", "");
String pass = prefs.getString("password", "");

```

Se recuperan esos valores desde la memoria Flash:

- Si existen → el ESP32 se conecta automáticamente al WiFi.

- Si no existen → arranca en modo AP para pedir credenciales.

El uso de Preferences permite cumplir con el requisito de usar memoria no volátil para almacenar la configuración.

### Endpoint `/reset`

Este endpoint se encarga de restablecer el dispositivo a su estado inicial de configuración.  
Al ejecutarlo, realiza los siguientes pasos:

1. **Elimina todas las credenciales almacenadas en la memoria no volátil (NVS)**:  
   - Se borra el espacio de nombres (`prefs.clear()`), eliminando el `ssid` y la `password` guardados.  
   - Esto asegura que el ESP32 ya no recuerde la red WiFi previamente configurada.  

2. **Responde al cliente con un JSON** confirmando la operación**:  
   ```json
   {
     "success": true,
     "message": "Credenciales borradas. Reiniciando..."
   }

3. **Reinicia automáticamente el ESP32 (ESP.restart())**:

Tras el reinicio, como ya no existen credenciales guardadas, el dispositivo arranca en modo Access Point (AP).

De esta forma, el portal cautivo vuelve a estar disponible para configurar nuevas credenciales de red.

<img width="647" height="226" alt="Captura de pantalla 2025-10-02 171145" src="https://github.com/user-attachments/assets/eb97a0d2-4d70-4a82-83ea-828943793aa3" />

![Imagen de WhatsApp 2025-10-01 a las 23 35 05_f3f60396](https://github.com/user-attachments/assets/74666b37-446e-48ae-95a8-096f701c5211)

![Imagen de WhatsApp 2025-10-01 a las 23 35 33_2fea55ff](https://github.com/user-attachments/assets/630f8e0f-3acb-47ea-a3bd-5881197d975a)


## Diagrama de Secuencia

A continuación se muestra el flujo de comunicación entre el cliente y el ESP32.

<img src="https://github.com/user-attachments/assets/635b2645-ed5f-479f-ac7e-9184d2ba450f" alt="Diagrama de flujo" style="width:30%;"/>

El handler `send(e)` se encarga de controlar el comportamiento del formulario en la interfaz web del ESP32.  
Su funcionamiento es el siguiente:

1. **Evita la recarga de la página** al presionar el botón **“Guardar”**.  
2. **Envía los datos del formulario** (SSID y contraseña) como un objeto **JSON** al endpoint `/configure` del ESP32.  
3. **Espera la respuesta del ESP32**, por ejemplo: `"Credenciales guardadas correctamente"`.  
4. **Muestra un mensaje** con `alert()` usando el contenido de la respuesta.