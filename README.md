# Control parking · Demostración

El sitio web es un panel público de demostración para Peugeot 408 y SEAT Ibiza.

En la web, los dos vehículos muestran «Sin información». No se infiere su ubicación. La web no contiene matrículas, correos, credenciales ni históricos privados. No consulta Telpark, Gmail ni repositorios privados.

Sitio estático sin dependencias, JavaScript ni solicitudes externas. Publicación mediante GitHub Pages desde `main` y `/ (root)`.

URL: https://iirgithub.github.io/Control-parking-web/

## Control de aparcamiento en Node-RED

[Descargar el flujo de Node-RED](node-red/control-ubicacion-coche.json). El flujo se ejecuta en tu instalación de Node-RED. El panel de GitHub Pages es una demostración independiente.

### Instalación

1. Importa el JSON desde **Menú → Importar** en la pestaña **Ambilight**.
2. Conecta tu nodo **Correos Telpark** a **Control ubicación coche**. El nodo de correo entrega el remitente en `msg.from` y el asunto en `msg.topic`.
3. Conecta **Orden parking a Ambilight01** al nodo existente **link out 17**, que enlaza con **Envío a Ambilight01**. También puedes conectarlo directamente a ese nodo MQTT si están en la misma pestaña.
4. Si estás sustituyendo la instalación anterior, deja el correo y la salida MQTT conectados a una sola versión del control. Desconecta la rama antigua **Entrada / Salida** del nodo de correo y pulsa **Desplegar**.

### Funcionamiento

**Control ubicación coche** filtra los correos de `messages@telpark.com` y guarda `estancia` en el contexto del nodo. **Orden parking a Ambilight01** traduce la salida al comando MQTT que recibe Ambilight.

| Evento | Estado o salida del control | Orden a Ambilight |
| --- | --- | --- |
| Correo «Entrada en aparcamiento» | Guarda `estancia = true` | Ninguna |
| Comprobación diaria a las 07:45 con `estancia = true` | Emite `dentro` | `prk1` enciende el aviso |
| Comprobación diaria a las 07:45 con `estancia = false` o sin estado | Sin salida | Ninguna |
| Correo «Salida del aparcamiento» | Guarda `estancia = false` y emite `fuera` | `co00` apaga la tira |

Las 07:45 corresponden a la hora local del servidor de Node-RED. La variable se conserva entre reinicios si el almacén de contexto predeterminado está configurado en disco.

### Prueba manual

1. Pulsa **Simular entrada del coche** y a continuación **Comprobación diaria 07:45**. Ambilight debe encenderse. En el panel Debug debe aparecer `prk1`.
2. Pulsa **Simular salida del coche**. Ambilight debe apagarse y en Debug debe aparecer `co00`.
3. Pulsa de nuevo **Comprobación diaria 07:45**. El flujo debe quedar sin salida.

Los dos Inject de simulación modifican el mismo estado que los correos reales.
