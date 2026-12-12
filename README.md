# sipclient-hass-integration

SIP Over WebRTC for Home Assistant

This integration allows you to make and receive SIP calls from your Home Assistant dashboard using WebRTC.
This way you don't need to setup SSL, forward ports or any other network configuring to make it work.
It should just work, on any modern browser on any device. This also allows the use any PBX, not just Asterisk.

[![Añadir repositorio a Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=sipclient-hass-integration&category=integration)

[![Abrir en el Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=sipclient-hass-integration&category=integration)

## 🚀 Instalación

### Opción 1: Marketplace (Home Assistant 2026.11+)

[![Añadir repositorio a Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=sipclient-hass-integration&category=integration)

**Pasos manuales:**
1. Ve a **Ajustes > Marketplace** y acepta el aviso inicial si es la primera vez.
2. Pulsa **"Add from link"** (Añadir desde enlace) en la esquina superior derecha.
3. Pega la URL: `https://github.com/DIAZGZA/sipclient-hass-integration`
4. Selecciona **Integration** como tipo y confirma.
5. Busca **SIP Client** en el Marketplace, pulsa **Instalar** y sigue el flujo de configuración.

### Opción 2: HACS (Home Assistant 2026.10 o anterior)

1. Abre **HACS** > **Integraciones** > **⋮** > **Repositorios personalizados**.
2. Añade la URL: `https://github.com/DIAZGZA/sipclient-hass-integration`
3. Categoría: **Integration**.
4. Busca **SIP Client** en HACS, instálalo y reinicia Home Assistant.

### Opción 3: Instalación Manual

1. Descarga la carpeta `custom_components/sipclient` de este repositorio.
2. Cópiala a `config/custom_components/` en tu Home Assistant.
3. Reinicia Home Assistant.
4. Ve a **Ajustes > Dispositivos y Servicios > Añadir integración** y busca **SIP Client**.


   
# Todo
- [ ] Implement popup buttons (service calls, dtmf?)
- [ ] Create logo
- [ ] Add DTMF support
- [ ] Add cancel call support
- [ ] Add hold call support
- [ ] Update documentation
    - [ ] Add guide to create custom cards
- [ ] Add direct video support
- [ ] Add sensors for endpoint (like call state)
