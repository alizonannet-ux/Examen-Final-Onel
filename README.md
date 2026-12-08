# Examen-Final-Onel
Proyecto final de redes en Cisco Packet Tracer: topología (.pkt), configuración de WLC/WLANs y scripts de routers y switches. Alizon Nova (Matrícula: 20260505)

## Descripción del Proyecto

Este proyecto consiste en el diseño, implementación y verificación de una infraestructura de red empresarial simulada en **Cisco Packet Tracer**, integrando segmentación mediante VLANs, enrutamiento entre VLANs, enrutamiento estático, servicios DHCP y conectividad inalámbrica gestionada a través de un Wireless LAN Controller (**WLC**).

### Alcance técnico implementado
- **Conmutación y Segmentación (Capa 2 y Capa 3):** Configuración de VLANs (`2` a `6`) en switches de acceso (`SW1`–`SW4`) y enrutamiento inter-VLAN mediante interfaces virtuales (SVI) en el switch multicapa `SMC1`.
- **Enrutamiento y Conectividad WAN:** Configuración de rutas estáticas entre `SMC1`, `R3-DHCP`, `R1`, `R2` e `ISP` para garantizar conectividad total entre subredes internas, servidores (`5.5.74.128/25`) y salida hacia Internet (`8.8.8.8`).
- **Infraestructura Inalámbrica (WLC):** Implementación de redes WLAN (`Campus`, `Corporativos`, `Biblioteca`) en el segmento `5.5.72.0/23` con autenticación **WPA2-PSK** y gestión centralizada de puntos de acceso (`AP-BIBLIOTECA` y `AP-LOBBY`).
- **Documentación y Scripts:** Respaldo ordenado de las configuraciones CLI por dispositivo dentro de la carpeta `SCRIPTS/` junto con el archivo de topología (`.pkt`).
