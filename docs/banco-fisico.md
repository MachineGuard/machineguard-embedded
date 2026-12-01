# Banco físico

Pruebas del firmware sobre hardware real. El nodo se armó en protoboard.

- **24/11/2026:** prueba **sin red**, sin `secrets.h`. Sensor, pulsador y LEDs.
- **26/11/2026:** enlace por Wi-Fi con Edge, sin Core. Ver [Enlace con Edge](#enlace-con-edge).
- **29/11/2026:** entrega de Edge a Core en Render. Ver [Entrega a Core](#entrega-a-core).

## Componentes

| Componente | Detalle |
|---|---|
| Placa | ESP32 DevKit V1 de 30 pines, USB-C, puente USB-serie CP2102 |
| Sensor | DHT22 en módulo, con su resistencia de pull-up incluida |
| Indicadores | LEDs de 5 mm verde, amarillo (ámbar), rojo y azul |
| Resistencias | 220 Ω para verde, amarillo y rojo; 100 Ω para el azul, que con 220 Ω casi no se ve |
| Pulsador | Mini pulsador de 2 pines |
| Montaje | Protoboard de 400 puntos, jumpers macho-macho y macho-hembra, cable USB-A a USB-C |

El buzzer pasivo KY-006 no se conectó. El firmware normal lo deja deshabilitado y
[hardware.md](hardware.md) pide una resistencia en serie de 1 kΩ que no está en el kit.

## Montaje

La ESP32 queda fuera de la protoboard porque es demasiado ancha para la de 400
puntos. Sus pines se llevan a la protoboard con jumpers macho-hembra.

| Pin de la ESP32 | Conexión |
|---|---|
| 3V3 | Riel + |
| GND | Riel − |
| D4 | Señal del DHT22. Sus pines + y − van a los rieles |
| D25 / D26 / D27 / D33 | Pata larga del LED verde / amarillo / rojo / azul. La pata corta va al riel − a través de su resistencia |
| D14 | Una pata del pulsador. La otra va al riel − |

Cada LED ocupa dos filas seguidas del mismo lado de la protoboard: el jumper del GPIO y
la pata larga comparten una fila, y la pata corta y la resistencia comparten la siguiente.

## Carga del firmware

- En Windows, el CP2102 necesitó el *CP210x Universal Windows Driver* de Silicon Labs.
  Windows Update no lo encontró.
- Se compiló y cargó primero el firmware normal sin `secrets.h`. El contador `RAM=`
  subió con cada lectura.
- Para ver los valores, se cargó el perfil de prueba sin red (`Build-Firmware.ps1
  -OfflineSimulation`), que imprime cada lectura y cada pulsación.

## Resultados

| Prueba | Resultado |
|---|---|
| Lectura del DHT22 | Correcta cada 10 s: entre 30,1 y 30,4 °C y entre 68,6 y 72,9 % de humedad, en interior |
| Pulsación corta | Detectada (`SIM_SHORT`) y adelanta la siguiente lectura |
| Pulsación de 5 s | Detectada (`SIM_HOLD`) |
| LED azul (D33) | Parpadeo rápido continuo: sin red, el nodo se mantiene en modo vinculación |
| LED amarillo (D26) | Parpadeo de aproximadamente 1 s: sin enlace con Edge |
| LED rojo (D27) | Fijo al desconectar la señal del DHT22 de D4; se apaga al reconectarla |
| LED verde (D25) | Probado el 26/11 con el enlace con Edge: encendido fijo. Ver abajo |

El registro serie está en [evidencia/registro-serie-banco-2026-11-24.txt](evidencia/registro-serie-banco-2026-11-24.txt).
El identificador de arranque quedó redactado porque incluye la MAC de la placa.

## Enlace con Edge

Prueba del 26/11/2026 con el firmware normal, sin Core.

### Configuración

- **Red:** zona con cobertura móvil de Windows, dedicada al banco, con contraseña
  (WPA2) y en 2,4 GHz. La laptop tiene la IP `192.168.137.1` en esa red.
- **Edge:** corre en la laptop con `EDGE_BIND_HOST=192.168.137.1`, así que solo
  escucha en la red del banco. No tiene `MACHINEGUARD_API_URL`.
- **Nodo:** se registró en Edge como `ESP32-BANCO-01`, con un intervalo de 10 s,
  mediante `POST /api/v1/edge/sensor-nodes`.
- **Credenciales:** la credencial del nodo se copió directamente a `secrets.h`,
  que no se publica. La clave administrativa y la base de Edge quedaron fuera del
  repositorio.
- **Firmware:** se compiló con HTTP de banco dedicado: `MG_EDGE_TLS=false`,
  `MG_DEDICATED_BANK_HTTP=true` y `MG_EDGE_HOST` con la IP privada. NTP queda
  vacío, así que el firmware omite `capturedAt` y Edge asigna la hora.

### Resultados

| Prueba | Resultado |
|---|---|
| Conexión Wi-Fi | El nodo se unió a la red del banco (IP `192.168.137.147`) |
| Estado en Edge | `ESP32-BANCO-01` aparece `ONLINE` |
| Lecturas | Una cada 10 s, unos 29,6 °C y 71–73 % de humedad, con estado `CALIBRATED` y `LOCAL_COMMITTED` |
| Entrega a Core | `PENDING`, como se espera: no hay Core configurado |
| Cola del nodo | `RAM=0`. `LOCAL_PENDING` sube con cada acuse de Edge |
| LED verde (D25) | Encendido fijo. El azul y el amarillo se apagan |

![Nodo físico armado en protoboard con el LED verde encendido durante el enlace con Edge](evidencia/banco-edge-2026-11-26.jpg)

La evidencia está en [evidencia/edge-banco-2026-11-26.txt](evidencia/edge-banco-2026-11-26.txt).
El `bootId` de cada `sampleId` quedó redactado porque incluye la MAC de la placa.

### Problema encontrado: la banda de 5 GHz

Con el firmware cargado, el nodo no se conectaba: `RAM=` subía y `LOCAL_PENDING`
seguía en 0. Un escaneo desde la placa mostró que no veía la red del banco.

La laptop estaba conectada al Wi-Fi de la casa por 5 GHz, y Windows emitía la
zona con cobertura en esa misma banda. La ESP32 solo usa 2,4 GHz. Se resolvió
cambiando la banda preferida del adaptador Wi-Fi a 2,4 GHz y reiniciando la zona.

## Entrega a Core

Prueba del 29/11/2026 (hora de Lima) con Core desplegado en Render. En la base de
Edge las horas están en UTC, así que esta prueba figura como 30/11. Se usaron el
mismo nodo, firmware, red del banco y base de Edge que el 26/11.

### Configuración

- Edge recibió `MACHINEGUARD_API_URL`, `EDGE_DEVICE_CREDENTIAL` y
  `EDGE_DEVICE_CREDENTIAL_EXPIRES_AT` como variables de entorno. Edge no carga
  `.env` por sí solo: las definió un script local, fuera del repositorio.
- Se conservaron `EDGE_GATEWAY_ID` y `EDGE_DATABASE_PATH` para mantener la cola
  pendiente del 26/11. La base se copió antes de empezar.

### Resultados

"Confirmada" significa que Core devolvió a Edge un acuse válido. Pedro Lecca lo
verificó en la base de datos de Core a las 21:43: 41 lecturas del 26/11 con su
hora original y 117 de esta prueba por variable, sin duplicados. Las lecturas
posteriores a esa revisión constan solo por el acuse que Core devolvió a Edge.

| Prueba | Resultado |
|---|---|
| Lecturas del 26/11 | 41 de 41 confirmadas |
| Lecturas de esta prueba | 187 de 187 con acuse de Core al detener Edge, cerca de las 21:55 |
| Total | 228 de 228 lecturas recibidas por Edge, con acuse de Core |
| Cola de Edge | 0 pendientes, 0 perdidas en Edge y 0 en cuarentena |
| Estabilidad | 6 muestras, una por minuto (21:35:26 a 21:40:26): conexión y credencial `CONFIRMED`, 0 pendientes y nodo `ONLINE` |
| Contadores del nodo (21:40:42) | `CORE_CONFIRMED=31`, `LOCAL_PENDING=70`, `RAM_OVERFLOW=131` |

`LOCAL_PENDING` cuenta los acuses que el nodo recibió como `PENDING`. No baja
cuando Edge entrega después esas lecturas a Core, así que no es la cola actual.

![Nodo físico durante la entrega a Core, con los LEDs verde y amarillo encendidos](evidencia/banco-core-2026-11-29.jpg)

La foto es de las 21:43. El **verde** indica que el sensor funciona, que hay enlace
con Edge y que el nodo no está reintentando envíos; no indica la entrega a Core. El
**amarillo** avisa de las lecturas perdidas: parpadea mientras `RAM_OVERFLOW` sea
mayor que 0, y ese contador solo vuelve a 0 al reiniciar la placa. A las 21:47:48
Edge tenía 0 pendientes, y el nodo, `CORE_CONFIRMED=74` y `RAM_OVERFLOW=131`.

La evidencia está en [evidencia/core-banco-2026-11-29.txt](evidencia/core-banco-2026-11-29.txt).
No incluye credenciales, `sampleId` ni la MAC de la placa.

### Problemas encontrados

- **Lecturas descartadas en el nodo:** la placa estuvo encendida con Edge apagado.
  Su cola en RAM se llenó y descartó 131 lecturas (`RAM_OVERFLOW=131`), que no se
  pueden recuperar. Las 0 pérdidas de la tabla son solo las de Edge.
- **Horas incorrectas:** al arrancar Edge, el nodo entregó 60 lecturas en 3 s, de
  las 21:33:37 a las 21:33:39 (id 42 a 101). Como no hay NTP, Edge les asignó la
  hora de llegada. Sus valores son los medidos, pero su hora no es la de la
  medición, y así llegaron a Core.
- **Primeros envíos sin confirmar:** entre las 21:33:39 y las 21:34:23 Edge
  registró `NETWORK_OR_INVALID_RESPONSE`. Reintentó solo y Core confirmó desde las
  21:34:26. Una causa posible es que Core superara los 5 s de espera de Edge, pero
  el registro no permite confirmarlo.

Para evitar los dos primeros, enciende primero la red del banco, luego Edge y al
final la placa.

## Observaciones

- En una prueba se contaron unas 23 pulsaciones cortas en 6 s. Falta confirmar si
  el pulsador rebota y una pulsación se cuenta varias veces.
- La temperatura no se contrastó con un termómetro de referencia.
- El firmware no informa por el puerto serie si el Wi-Fi está conectado. Para
  diagnosticarlo hubo que cargar temporalmente un escáner de redes.

## Pendiente

- Comparar el DHT22 con un termómetro de referencia (3 pares de valores). No se
  hizo el 29/11 porque no había un termómetro disponible.
- Hora NTP en el nodo, para que las lecturas en cola conserven su hora de medición.
- TLS entre el nodo y Edge, y persistencia de NVS entre reinicios sobre hardware.
