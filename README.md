# PM Quantum Audio

Sistema profesional de transmisión de audio IP bidireccional (full duplex) entre dos estudios, gratuito y de código abierto.

- WebRTC P2P con códec Opus, sin servidor de audio intermedio.
- Señalización automática gratuita mediante broker MQTT público; código de sala compartido entre Punto A y Punto B.
- DSP local en el navegador: paso alto, EQ de 3 bandas, compresor, ganancia, limitador y monitorización.
- Medidores TX/RX con pico y clipping, mutes independientes, 4 perfiles Opus, estadísticas reales de WebRTC, grabación local descargable y diagnóstico con prueba STUN.
- Coste cero: sin cuotas, sin suscripciones, sin APIs de pago. Publicado con GitHub Pages.

Limitaciones: sin servidor TURN, algunas redes con NAT simétrico o firewall estricto pueden impedir la conexión P2P directa. En iPhone, Safari exige HTTPS y permiso de micrófono, y la ejecución en segundo plano está limitada por iOS.
