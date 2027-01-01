Original firmware by @donttellmeimcute. 
This repository contains independent experimental builds and modifications for the TYT MD-UV390 Plus.

<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright (c) 2026 lyra XE1POC -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright (c) 2026 lyra XE1POC -->

# MD-UV390 firmware
INFO https://peakt0p.github.io/

A modified firmware for **TYT MD-UV380 / MD-UV390 (5W), Retevis RT3S, and TYT MD-UV390 Plus (10W)**, based on DM32-nxdn-p25, with RadioFoundry improvements and additional features by PEAKT0P.

- **Karina-style Spectrum Analyzer** — live spectrum graph, waterfall, frequency marker, adjustable scan range and resolution, signal threshold, FM monitoring and signal detection.
- **Spectrum hotkeys** — adjustable frequency step, scan points, dwell time, bandwidth, presets, signal skipping and banning, marker-to-peak positioning, frequency tuning and digital signal identification.
- **Digital modes:** DMR, P25, NXDN, YSF, D-STAR, M17 and dPMR (RX only). Experimental modes are identified separately.
- **AUTO digital mode detection** and supported trunking reception features.
- **No-Fast CTCSS/DCS detection**, FM audio improvements and extended scanning tools.

### Karina-style Spectrum Analyzer

A spectrum analyzer inspired by the Karina firmware for UV-K5(8), featuring a live spectrum graph, waterfall, frequency marker, adjustable scan range, signal threshold and FM monitoring.

**Spectrum Hotkeys**

| Key | Function |
|---|---|
| Encoder | Move frequency marker; scroll the range at its edges |
| Up / Down | Shift scan range by 1/8 (long press: 1/2) |
| 1 / 7 | Increase / decrease frequency grid step |
| 2 / 8 | Increase / decrease number of scan points |
| 3 / 9 | Cycle through frequency range presets |
| 4 | Adjust tuning dwell time (3 / 5 / 8 / 12 / 20 ms) |
| 5 | Set scan start and optional end frequency |
| 6 | Toggle 12.5 / 25 kHz bandwidth |
| 0 | Toggle signal monitoring (Listen) |
| * / # | Increase / decrease squelch threshold |
| OK / PTT | Transfer marker or monitored frequency to VFO |
| Long OK | Move marker to signal peak |
| SK1 (hold) | Monitor marker frequency; encoder tunes while held |
| SK2 | Temporarily skip target band |
| Long SK2 | Ban target band or marker |
| Long 0 | Clear all bans and skips |
| Long 6 | Identify signal / detect digital mode |
| Long 7 | Open manual CTCSS/DCS search panel |
| Back | Cancel search, close panel or exit Spectrum |

**Receiver protection:** TX is disabled while Spectrum is active. PTT functions as OK.

---

Port de DM32-nxdn-p25 para el **TYT MD-UV380 / MD-UV390 de 5 W** y el **MD-UV390 Plus de 10 W**. Parte del código de XE1POC y usa los controladores STM32F405, HR_C6000 y AT1846S de RadioFoundry. Conserva los avisos de autoría de los dos proyectos e incorpora la corrección de sintonía del AT1846S de [RadioFoundry #1166](https://github.com/RadioFoundry/RadioFoundry/pull/1166).

## Recepción P25 en redes simulcast

La compensación experimental de ecos viene activada en el receptor P25 Fase 1, tanto en canales convencionales como en el canal de control y la voz FDMA de sistemas troncales. No requiere editar el codeplug. El módem estima el efecto de los símbolos vecinos durante la sincronización y solo aplica la corrección si reduce el error. Al perder la sincronización o cambiar de frecuencia descarta esos coeficientes.

Se probó con audio de discriminador a 8 kHz y ecos simulados. La entrada del módem carece de muestras I/Q, así que esta mejora tiene límites frente a distorsión LSM intensa. Falta validarla en redes reales. La transmisión no cambia.

## Recepción y potencia

En el Plus de 10 W, los perfiles de módem por software como P25 y NXDN usan la copia FM del HR_C6000. El modelo de 5 W conserva la ruta anterior. Falta confirmar la recepción en equipos físicos.

En ambos modelos, **Settings → Talk & listen → Master power** define la potencia de los canales en **Default**. Los canales con una potencia explícita la conservan. En **Quick (∗) → 1** cada pulsación avanza un nivel. Las tablas de fábrica incluyen nueve niveles y el último vuelve al primero.

Gracias a [PEAKT0P](https://github.com/donttellmeimcute/MD-UV390-firmware/issues/8) por los tres parches y a RadioFoundry por el cambio de recepción [#1747](https://github.com/RadioFoundry/RadioFoundry/pull/1747).

## Imágenes

| Modelo | Opción | Nombre de imagen |
| --- | --- | --- |
| Retevis RT3S 5W |
| MD-UV390 de 5 W | `POWER=5w` | `rfoundry-mduv380-uv390-<commit>-<perfil>.bin` |
| MD-UV390 Plus de 10 W | `POWER=10w` | `rfoundry-mduv380-10w-uv390-<commit>-<perfil>.bin` |

Confirma la potencia con la etiqueta del radio o su caja. El selector de banda del amplificador y la retroiluminación intercambian pines entre ambas placas. El marcador de la memoria de fábrica es ambiguo y aparece como aviso en Diagnóstico. La compilación usa el mapa de pines y las tablas de potencia de cada placa y conserva la protección que exige calibración de fábrica válida para transmitir.

## Compilación

Instala Git, Python 3, GNU Make y Arm GNU Toolchain 15.2.Rel1 (GCC 15.2.1). `python3 build.py` compila cuatro imágenes: perfiles `clean` y `debug` para 5 W y 10 W. Cada imagen se entrega con su manifiesto JSON compatible con el web flasher. Usa `python3 build.py --power 10w` para compilar solo la potencia de 10 W; `--cross` permite indicar la ruta al prefijo `arm-none-eabi-`.

El perfil `clean` desactiva `CONFIG_AIR_RAW`, `CONFIG_BACKLIGHT_TEST`, `CONFIG_DEBUGLINK` y `CONFIG_SATELLITE_TLE`. El perfil `debug` activa DEBUGLINK, AIR_RAW y la página **Settings → Advanced → Backlight tests** para medir el PWM de la retroiluminación; es una imagen de diagnóstico. `--air-raw` compila solo el perfil debug dentro de `dist/air-raw/`.

El programa prepara el código de DM32-nxdn-p25 en el commit `f72c12bdd51845379db373ddcb5a7e7f4395e67c`, conserva su revisión de RadioFoundry y aplica los cambios de este repositorio. `dist/` contiene los binarios, manifiestos, sumas SHA-256, procedencia y avisos de licencia. GitHub Actions publica las imágenes como artefactos de compilación. Carga el manifiesto JSON correspondiente en el [web flasher](https://peakt0p.github.io/dm32-web-cps-flasher/en/index.html); los cuatro perfiles se identifican como **Experimentales**.


## Ajustes de audio y pantalla

Las dos variantes incluyen los ajustes compartidos de [DM32-nxdn-p25 `82dc0e33`](https://github.com/donttellmeimcute/DM32-nxdn-p25/commit/82dc0e338316430a7db650a18bfd5a26917e370d), aplicados sobre el port existente:

- **Settings → Talk & listen → D-STAR TX tone:** `Normal`, `Low cut` y `Bright`. `Normal` conserva el procesamiento anterior. Los otros perfiles reducen graves y dan más presencia a la voz antes de codificarla, con protección de nivel. La selección se guarda y se toma al iniciar la siguiente transmisión D-STAR. La mejora percibida en un Icom requiere comparación con radios reales.
- **Settings → Display → Theme → Night Shift Green** (en español, **Noche (verde)**) muestra texto e indicadores verdes sobre negro. Al cambiar de tema se recuperan los colores personalizados.
- **Settings → Display → Theme → Black/orange:** fondo negro con letras y números naranja en Home y menús. Conserva los ajustes anteriores de color para cuando selecciones otro tema.

Los ajustes conservan la disposición de los datos guardados. Los parches del audio recibido, las tablas de potencia, la calibración y los pines específicos de las versiones de 5 W y 10 W siguen aplicándose. `provenance.json` identifica tanto la base del port como el commit de los ajustes compartidos.

## Talk Around y acceso directo al VFO

En **Ajustes → Teclas**, puedes asignar **Modo directo (Talk Around)** a la pulsación corta
o larga de una tecla programable. En un canal convencional FM o DMR con desplazamiento,
transmite en la frecuencia de recepción. Pulsa la tecla otra vez para recuperar el desplazamiento.

Mantén pulsado **Back** para ir al VFO que ya tienes configurado en el radio.
La pulsación corta sigue retrocediendo en los menús.

En D‑STAR se recupera el indicativo al incorporarse tarde a una llamada. **Ajustes → Mi radio**
permite configurar el sufijo de hasta cuatro caracteres. Gracias a **9V1BF** por las pruebas de interoperabilidad.

## Escaneo de recepción

Desde el VFO, **Tools → Scan → Start scan** recorre todas las bandas de recepción habilitadas y salta los huecos que el radio no puede sintonizar. **Scan low / Scan high** (Desde / Hasta) permite guardar límites en bandas distintas. Mantén ambos en **Auto** para barrer todas las bandas activas; **Tools → RX past bands** habilita las extensiones de recepción.

| Configuración | Cobertura RX de las variantes de 5 W y 10 W |
| --- | --- |
| Bandas nominales | 136–174 y 400–480 MHz |
| RX past bands activado | 134–174, 200–260 y 400–520 MHz |

Estos límites corresponden a las ventanas de la [hoja de datos del AT1846S, tabla 5-1](https://file.elecfans.com/web1/M00/E4/B5/pIYBAGBIcWGAfo0qAAf9v-_4Cfg792.pdf#page=6). Este hardware no cubre continuamente 16–1120 MHz. La sensibilidad fuera de las bandas nominales depende de los filtros y la antena, y requiere validación en banco. El escaneo conserva el modo elegido al recorrer las bandas, y cancelarlo restaura la frecuencia, el modo y el desplazamiento TX iniciales. La transmisión mantiene sus límites de 136–174 y 400–480 MHz.

### Frequency Scan y Morse de serie

Las dos imágenes incluyen **Tools → Frequency Scan** (**Escaneo cercano** en español) y **Tools → Morse**. También aparecen en **Quick → Signals** y en la búsqueda T9 de Home; esta reconoce Frequency Scan, monitor, nearby, sweep, Morse, CW y practice.

Frequency Scan busca señales con un barrido por pasos y un umbral RSSI, prueba los modos seleccionados y permite detenerse para escuchar o guardar un canal **RX Only**. **All RX bands** recorre las bandas activas de la tabla anterior; también puedes elegir una banda o limitar Desde / Hasta. La frecuencia mostrada es el punto de sintonía del barrido. No es un contador instantáneo de banda ancha ni mide distancia: reducir el rango acorta la espera entre visitas, y elevar el umbral puede omitir transmisores débiles aunque estén cerca.

Mientras esta herramienta posee el receptor, el controlador bloquea la transmisión, incluidas las rutas FM, DMR, tonos, AFSK y escrituras de diagnóstico al RF/módem. No inicia la sesión si ya hay una transmisión activa o pendiente. Al salir, el núcleo restaura el canal anterior y libera el bloqueo.

Morse ofrece **práctica por el altavoz**, decodificación de **envolventes RF con portadora manipulada** y envío explícito de tonos por **FM (F2A)**. La recepción por envolvente no decodifica un tono Morse dentro de una portadora FM continua. Al enviar, el micrófono queda silenciado, los espacios del texto conservan la portadora con el tono apagado, y siguen vigentes los límites de frecuencia, calibración, canal RX Only e inhibición de TX. Cancelar o pulsar PTT termina el envío; también se aplican sus límites de tiempo.

Las pruebas del controlador real con registros y pines simulados verifican ambas potencias, el bloqueo RX y la manipulación de tonos sin abrir el micrófono antes de apagar el amplificador. Las pruebas del núcleo cubren decodificación, práctica y cancelación. La sensibilidad, el audio y la desviación RF siguen pendientes de medición en radios físicos. Para una compilación personalizada, `CONFIG_MONITOR_SCAN=n` y `CONFIG_CW=n` permiten retirar cada módulo por separado; `build.py` genera las imágenes estándar con ambos incluidos.

### Satellite Tracking

Entra a **Herramientas → Satélite** para consultar pases y compensar Doppler en FM. Está incluido tanto en la imagen 5 W (MD-UV380/390 y RT3S de la misma placa) como en la 10 W. Instala datos TLE recientes con `tools/satellite_tle.py` desde el árbol preparado en `.build/firmware`. El manual de ese árbol está en `docs/user/18-satellite.md`. En radios sin GPS, configura la fuente de posición y proporciona una hora UTC válida mediante el enlace a la computadora. Falta la prueba en radios físicos.

## Estado

Incluye FM, DMR, P25, NXDN y YSF, además de M17 y D-STAR experimentales. M17 usa el decodificador de punto fijo de Codec 2 para caber en la RAM del STM32. El HR_C6000 aproxima en TX los pulsos de M17 y D-STAR con su filtro de DMR. Los tiempos de procesamiento y la interoperabilidad por RF de ambos modos quedan pendientes de comprobar en el TYT. En estas imágenes están desactivados la red USB, SFR y el repetidor de dúplex dividido para dejar memoria al firmware. Se conserva el puerto USB CDC para el CPS y hotspot.

### Recepción P25 en la MD-UV390 Plus de 10 W

El port usa el discriminador del HR_C6000 para recibir P25 Fase 1 en la Plus de 10 W, con o sin GPS. El demodulador de software recupera la temporización y los niveles de cada símbolo para el canal de control y la voz. Al volver a recepción o cambiar de frecuencia se descartan las muestras pendientes de la sintonía anterior. El cambio se aplica al seleccionar un canal P25 convencional o un sistema P25 troncalizado.

En el [reporte original](https://github.com/RadioFoundry/RadioFoundry/issues/1001) la radio de 10 W seguía detectando sincronía después de perder la voz. Las pruebas con señal simulada cubren llamadas consecutivas, seguimiento de asignaciones y retorno al control. La reproducción por el altavoz de una Plus de 10 W queda pendiente de confirmación en el equipo.

### Motorola Capacity Plus · experimental

El editor de código abierto incluido en el árbol de compilación reutiliza la ficha de **DMR Tier III** para guardar un sistema **Capacity Plus** de un solo sitio. Cada sistema conserva su propia configuración. Esta opción sigue llamadas de grupo y permite probar el PTT en redes propias o autorizadas. La interoperabilidad por radio sigue pendiente de una prueba con repetidor real.

1. Crea un sistema nuevo y activa **Motorola Capacity Plus** en la sección de radio. No uses itinerancia ni registro de Tier III.
2. Añade una fila por repetidor con su LCN físico (1–8), frecuencia de recepción y código de color. Marca al menos una fila como control. El radio busca el canal de reposo en las frecuencias programadas y sigue sus cambios.
3. Asocia el canal al sistema, selecciona un contacto de grupo (1–255) y configura la lista de grupos de recepción. Prueba primero en solo recepción.
4. Para probar transmisión, programa el ID asignado por el administrador (1–65535) y la frecuencia TX de cada repetidor. Habilita TX en el sistema y el canal, además de **Permitir PTT de grupo en Capacity Plus**. Espera un anuncio reciente del canal de reposo libre. Si ya hay una llamada, suelta el PTT y espera otro anuncio.

Se han probado tramas sintéticas, audio simulado, selección del slot y bloqueo de PTT. Quedan fuera de esta versión Linked Capacity Plus, acceso restringido RAS, llamadas privadas, datos, emergencia y entrada por PTT a una llamada en curso. Conserva una copia del codeplug y usa un firmware y un editor compatibles.

### Corrección de transmisión DMR Tier III

Las variantes de 5 W y 10 W incluyen la corrección compartida de acceso Tier III. Al recibir una asignación de canal, la voz y los datos esperan la sincronización de la red sin enviar una activación de repetidor Tier II. El sistema determina el timeslot y el ID de transmisión: las preferencias de slot de un contacto convencional no reemplazan la asignación, y un ID válido configurado para el sistema funciona aunque el ID general esté vacío. Un canal Tier III conserva la temporización de estación base aunque sus frecuencias RX y TX sean iguales.

Las pruebas de regresión reproducen los fallos anteriores y verifican la espera de sincronización, el slot asignado, el ID del sistema y la transmisión de voz y datos. La falta real de sincronización sigue impidiendo transmitir; las comprobaciones de codeplug, autorización del sistema, calibración y límites de frecuencia siguen aplicándose. La confirmación por RF requiere un sistema Tier III y radios físicos.

La compilación verifica el espacio de flash y RAM, analiza las pilas y comprueba que el binario cabe antes de los sectores del códec. Quedan pendientes las pruebas en radios físicos de 5 W y 10 W, incluida la validación de audio, GPS en versiones con módulo, potencia y modos digitales en VHF/UHF.

En el MD-UV380 y el MD-UV390 se reportó señal de RX sin audio en NXDN, M17, YSF y D-STAR. El port usa la FIFO del HR_C6000 para reproducir audio decodificado durante la copia FM. Una prueba en un TYT confirmó que volvió a oírse la voz, con cortes. El firmware ahora rellena la FIFO desde una tarea independiente, añade 8 ms de reserva y deja salir el audio pendiente al terminar la llamada. El simulador verifica la continuidad con decodificación irregular y el cierre de la ruta antes de transmitir o cambiar de modo. La fluidez de esta versión queda por medir en ambos radios.

Después de compilar, ejecuta `make -C .build/firmware/tests/host -j4` para repetir las pruebas del simulador, incluidos los flujos de interfaz, los protocolos y el modelo del HR_C6000.

## Licencias

El port se distribuye bajo [GPL-3.0-or-later](LICENSE). Los parches procedentes de RadioFoundry conservan su [licencia MIT](LICENSE-RadioFoundry.txt) y avisos de autoría.

## Primera instalación de prueba

Respalda el codeplug con el CPS de TYT. Conserva el firmware original de la variante exacta para restaurar el radio. Las imágenes de este repositorio se empaquetan sin el códec propietario. Para instalar desde el firmware de fábrica con `rfoundry`, proporciona el archivo original compatible mediante `--stock`. Usa el binario y su manifiesto del mismo paquete, y selecciona explícitamente la potencia de la etiqueta con `--option POWER=5w` o `--option POWER=10w`. Entra en DFU manteniendo PTT y SK1 al encender.

Consulta [las instrucciones de instalación de RadioFoundry](https://radiofoundry.org/docs/user/02-installing) y [la referencia de la familia MD-UV380](https://radiofoundry.org/radios/mduv380).

## AUTO digital reception

Select **AUTO** in the VFO mode tile or the memory channel editor, then tune to a digital voice or control frequency. AUTO probes the decoders included in the installed build. In **Tools → Frequency Scan**, the held signal shows the detected mode, signaling identifiers and the control or voice frequency when available. **Save RX Only** stores the frequency as an AUTO memory. Add that memory through the zone editor.

AUTO uses the radio's receive-only interlock. The DMR Tier III follower can use a matching programmed control channel and its logical channel table. It can also follow an absolute frequency grant. P25 Phase 1 uses its identifier tables. NXDN Type-C uses site broadcasts where frequency assignments are available. An unresolved grant stays on the control frequency. A saved AUTO memory reacquires the system when selected. PTT and subscriber access are disabled while AUTO owns the receiver.

The host simulator exercises invalid control CRCs, an unlisted talkgroup, a missing mapping, an absolute grant on another frequency, PTT during a call, loss of signal, and return to the original VFO. Phase 2 TDMA voice is unavailable in this decoder. Field checks are still needed for acquisition time, weak signals, audio and grant following on each board and modem revision. A single receiver probes modes sequentially and may miss short transmissions.

### Entering a missing grant channel

Open **Tools → Frequency Scan** while AUTO is receiving a control channel, then select **Missing channel**. In **Map channel**, press OK, enter the voice frequency in MHz and press OK again. The radio stores up to eight receive mappings per control frequency, keyed by protocol and by the complete grant channel number. Selecting the same control frequency in the VFO or a saved AUTO memory uses the same entries. Existing programmed plans and broadcast identifiers still work. P25 overrides are for Phase 1 FDMA. An advertised TDMA grant remains unsupported.

### P25 display and receive diagnostics

Both power profiles now show the control frequency and site NAC on a P25 trunked channel.
The voice frequency appears during a grant. On a narrow screen it temporarily replaces the
control frequency. A search shows `NAC ---` until the site is confirmed.

On an active P25 channel, collect a read-only snapshot with
`python3 .build/firmware/tools/rfoundry_debug.py --port COM10 view --section air`
and repeat with `--section p25`. Substitute the actual port. Take both snapshots before
and during a known clear call, with the same antenna, channel and receiver settings.

- The 10 W discriminator path reports `airp.sw.locked`, `airp.sw.scale`, `airp.sw.offset`
  and `airp.sw.since_sync`. Scale and offset use the software modem's fixed-point values.
  The last field counts symbols since timing recovery and saturates at 65535.
- The hardware correlator reports `airp.rf.outer16` and `airp.rf.sync_o`, the applied
  level and the last measured outer level in sixteenths of a count. A software
  receiver bypasses that correlator, so those chip values do not describe its signal.
- For additional bench commands, `python3 build.py --power 10w --air-raw` builds a
  separate diagnostic image in `dist/air-raw/`. Normal snapshot reads do not require
  the bench build. Use only a matching power profile and manifest.

### P25 ADP (ARC4-40)

Las variantes de 5 W y 10 W permiten seleccionar una clave P25 ADP de diez dígitos hexadecimales en el CPS. El canal convencional transmite y recibe con esa clave y su ID. El seguidor troncalizado usa la clave para recepción.
