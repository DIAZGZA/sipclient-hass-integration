El repositorio TECH7Fox/sipclient-hass-integration es una integración personalizada para Home Assistant que te permite realizar y recibir llamadas SIP directamente desde el panel de control de Home Assistant, utilizando la tecnología WebRTC. Su principal ventaja es que simplifica enormemente la configuración de red, ya que no necesitas abrir puertos en tu router ni configurar certificados SSL complejos para que funcione en un navegador moderno .

Es importante notar que este proyecto parece haber sido sucedido por TECH7Fox/sipcore-hass-integration, que es la versión más activa y con más funcionalidades (como videollamadas, tonos de llamada personalizados y tarjetas Lovelace específicas) . El repositorio que consultas es una versión más antigua, pero los conceptos generales de configuración y requisitos son muy similares.

📋 Requisitos
Para que esta integración funcione, necesitas cumplir con los siguientes requisitos:

Software:

Home Assistant: Una instalación funcional.

Servidor PBX/SIP: Necesitas una centralita telefónica (PBX) que soporte SIP sobre WebSocket (WSS). El proyecto está diseñado para funcionar con cualquier PBX, pero la documentación y las herramientas asociadas suelen estar optimizadas para Asterisk (existe un add-on oficial de TECH7Fox para ello) o FreePBX .

HTTPS: Aunque la integración simplifica la red, para que el navegador permita el acceso al micrófono y a la cámara (WebRTC), es imprescindible que Home Assistant sea accesible a través de HTTPS. Sin esto, el navegador bloqueará la funcionalidad .

Hardware:

Dispositivo con Navegador Moderno: Solo necesitas un dispositivo (PC, tablet, móvil) con un navegador actualizado que soporte WebRTC (Chrome, Firefox, Safari, Edge, etc.).

Micrófono y Altavoces: El dispositivo desde el que usarás Home Assistant debe tener estos periféricos para poder mantener la conversación.

⚙️ Puntos clave para la configuración
La configuración se divide en dos partes: preparar el servidor PBX y configurar la integración en Home Assistant.

Preparar el Servidor PBX (ej. Asterisk/FreePBX):

Habilitar WebSocket Seguro (WSS): Debes asegurarte de que tu PBX tenga habilitado el servidor web seguro (WSS), generalmente en el puerto 8089. La configuración de FreePBX, por ejemplo, requiere habilitar el servidor mini-HTTP con TLS y especificar la ruta de los certificados .

Crear una Extensión SIP: Necesitas crear una extensión para que Home Assistant se registre como si fuera un teléfono. Esta extensión debe tener configurado el transporte WSS y, crucialmente, habilitar el cifrado (DTLS/SRTP) para que el audio viaje de forma segura a través del navegador .

Configurar la Integración en Home Assistant:

Instalación: Instala la integración a través de HACS o manualmente (copiando la carpeta custom_components).

Añadir la Integración: Ve a Ajustes > Dispositivos y Servicios, pulsa en Añadir Integración y busca "SIP Client".

Datos de Conexión: La integración te pedirá los datos para conectarse a tu PBX:

Host/Servidor: La dirección IP o el dominio de tu PBX.

Puerto: El puerto WSS (normalmente 8089).

Usuario/Extensión: El número de extensión que creaste (ej. 100).

Contraseña: La contraseña que asignaste a esa extensión en el PBX.

Una vez configurada, podrás usar tarjetas de Lovelace (como custom:sip-call-card en la versión más nueva) para hacer y recibir llamadas directamente desde tu panel de control .

Espero que esta explicación te sirva para entender el propósito y los pasos necesarios para poner en marcha esta integración. Si tienes dudas con algún paso en concreto, puedo intentar ayudarte a detallarlo más.

