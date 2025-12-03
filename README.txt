Tiendita Camila Delivery - Panel Web

Estructura:
- index.html / dashboard.html : Dashboard administrador (PC), con mapa + pedidos en la misma página.
- control.html : Panel de control para crear y gestionar pedidos (versión general).
- mobile/index.html : Versión pensada para abrir desde el celular (usuario / repartidor).

Ambas vistas se conectan al broker MQTT de HiveMQ Cloud:
- Host: df56cd3114a1455792eda7834d926803.s1.eu.hivemq.cloud
- Puerto WebSocket TLS: 8884
- Path: /mqtt
- Usuario: Camidealy
- Password: Mila1234
