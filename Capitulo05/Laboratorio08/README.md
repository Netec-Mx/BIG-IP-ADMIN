# Laboratorio 8 — Diagnóstico de red y rendimiento en BIG-IP: estadísticas, interfaces, tcpdump, drops, TCP y utilización de recursos


## Metadatos

| Campo | Valor |
|---|---|
| Duración | **60 minutos** |
| Modalidad | **Práctica individual, 100 % ejecutable en el pod** |
| Complejidad | Alta |
| Nivel | Administración y troubleshooting de BIG-IP LTM; preparación para certificación |
| Requisito | Laboratorios 1–7 completados; un único BIG-IP VE operativo |

## Objetivo

Diagnosticar un servicio HTTP en BIG-IP siguiendo **establecer línea base → localizar la falla → capturar evidencia → corregir → verificar**, utilizando TMSH, TMUI, `tcpdump`, estadísticas, registros y QKView. Al finalizar, el estudiante será capaz de distinguir un problema de disponibilidad de pool de un problema de red, observar las conexiones cliente/servidor y justificar sus conclusiones mediante evidencia.

> **Alcance real:** todas las pruebas obligatorias se realizan con los equipos disponibles. No se presupone acceso a Web01/Web02, una segunda instancia BIG-IP, Wireshark, `ab` ni una cuenta de iHealth. El análisis en iHealth es una ampliación opcional fuera de los 60 minutos. La generación de QKView sí forma parte de la práctica.

## Topología existente

```mermaid
flowchart LR
    U["Ubuntu (cliente)\neth0 10.1.1.246\neth1 10.1.3.4"] -->|"HTTP :8083 (Lab 8)"| B["BIG-IP VE\nMgmt 10.1.1.200\nExternal 10.1.3.200\nInternal 10.1.2.200"]
    B -->|"SNAT AutoMap"| P["pool_lab08"]
    P --> W1["Web01\n10.1.2.4:80"]
    P --> W2["Web02\n10.1.2.5:80"]
```

**Objetos existentes que no deben alterarse:** Virtual Servers de laboratorios anteriores en `10.1.3.200:8080`, `:8081`, `:8082` y `:8443` (según los objetos configurados en cada pod), y sus pools, monitores y perfiles. Se creará un servicio **independiente en `:8083`**.

| Acceso | Datos |
|---|---|
| BIG-IP TMUI | `https://10.1.1.200` desde Ubuntu |
| BIG-IP SSH | `ssh adminazure@10.1.1.200` |
| Cliente de pruebas | Terminal Ubuntu |
| Backend | Web01 `10.1.2.4:80` y Web02 `10.1.2.5:80` |

**Cómo interpretar las consolas:** `adminazure` inicia sesión directamente en **TMSH**. En TMSH se escriben `show`, `list`, `create`, `modify`, `delete` sin anteponer `tmsh`. Para utilizar Linux: `run util bash`; para regresar: `exit`. En las secciones se indica explícitamente dónde ejecutar cada comando. Todos los comandos son de una sola línea.

## Distribución de tiempo

| Etapa | Actividad | Tiempo |
|---|---|---:|
| 1 | Crear el servicio aislado y comprobar HTTP | 10 min |
| 2 | Línea base de CPU, memoria, interfaces y conexiones | 7 min |
| 3 | Captura `tcpdump`: cliente, VIP y backend | 10 min |
| 4 | Provocar, diagnosticar y corregir dos fallas | 16 min |
| 5 | Prueba concurrente de límite de conexiones del VS | 7 min |
| 6 | QKView, validación final y limpieza | 10 min |
| **Total** | | **60 min** |

---

## Etapa 1. Preparar un servicio de diagnóstico independiente — 10 min

**Objetivo:** aislar los experimentos para no modificar los Virtual Servers de los laboratorios anteriores.

### 1.1 Comprobar conectividad (Ubuntu Bash)

```bash
curl --noproxy '*' -s -o /dev/null -w 'Web01 HTTP=%{http_code}\n' http://10.1.2.4/
curl --noproxy '*' -s -o /dev/null -w 'Web02 HTTP=%{http_code}\n' http://10.1.2.5/
```

**Esperado:** `HTTP=200` en ambos. Si Ubuntu no tiene ruta hacia la red interna, **no cambies rutas**: ejecuta estas mismas pruebas desde BIG-IP TMSH mediante `run util bash -c "curl -I http://10.1.2.4/"` y repite para `.5`.

### 1.2 Crear los objetos (BIG-IP TMSH)

Antes de cada `create`, comprueba que el objeto no exista; si ya fue creado por una ejecución anterior, **no lo dupliques**:

```text
list ltm pool pool_lab08
list ltm monitor http mon_lab08
list ltm virtual vs_lab08_http
```

Si aparecen como inexistentes, ejecuta en este orden:

```text
create ltm monitor http mon_lab08 defaults-from http
create ltm pool pool_lab08 members add { 10.1.2.4:80 10.1.2.5:80 } monitor mon_lab08 load-balancing-mode round-robin
create ltm virtual vs_lab08_http destination 10.1.3.200:8083 ip-protocol tcp pool pool_lab08 profiles add { tcp http } source-address-translation { type automap }
```

> Si un objeto ya existe, **consulta su configuración** con `list` antes de continuar. No reemplaces un objeto de otro laboratorio.

### 1.3 Validar (BIG-IP TMSH y Ubuntu)

```text
show ltm pool pool_lab08 members
show ltm virtual vs_lab08_http
```

Desde **Ubuntu**:

```bash
curl --noproxy '*' -s -w '\nHTTP %{http_code}\n' http://10.1.3.200:8083/
```

**Esperado:** respuesta `WEB01` o `WEB02` y HTTP `200`; los dos members deben estar `available`. En TMUI utiliza **Local Traffic → Network Map** para identificar `vs_lab08_http`, `pool_lab08` y los miembros.

**Evidencia:** nombre del VS, dirección:puerto, pool y estado de sus miembros.

---

## Etapa 2. Interpretar CPU, memoria, interfaces y estado del servicio — 7 min

**Objetivo:** obtener una línea base de BIG-IP y saber **qué número buscar, dónde encontrarlo y qué significa**. Solo se anotan los campos indicados; no copies las salidas completas. Los valores de ejemplo se obtuvieron de un BIG-IP de este curso y **pueden variar en tu pod**.

> **Importante:** esta etapa es de **observación**. No cambies parámetros de CPU, memoria, interfaces ni discos. Si un valor llama tu atención, regístralo como *indicio*, no como falla demostrada.

### 2.1 CPU: identificar utilización actual y núcleos — 2 min

En la consola **TMSH**:

```text
show sys cpu
```

Busca **dos lugares** en la salida:

**A. Primera tabla: `System CPU Usage(%)`**

```text
System CPU Usage(%)  Current  Average  Max(since ...)
Utilization                4        4             48
```

- **Current:** utilización global actual. Anota este valor.
- **Average:** promedio mostrado por BIG-IP. Es una referencia, no necesariamente el promedio de esta actividad.
- **Max:** máximo desde la fecha que indica el encabezado; **no significa** que la CPU esté actualmente al 48 %.

**B. Sección `Sys::Host CPUs`**

```text
CPU: 1 ...
User                      9
System                    3
Idle                     84
Iowait                    0
Util% (last 5 sec)       12
```

Busca el campo **`Util% (last 5 sec)`** de cada CPU (`CPU: 0`, `CPU: 1`, etc.) e identifica **el núcleo más ocupado**. `Idle` es tiempo inactivo e `Iowait` es espera de operaciones de entrada/salida. No necesitas transcribir todos los núcleos.

**Ejemplo real:** CPU global actual **4 %**, CPU individual más ocupada **12 %**. **Interpretación:** no se observa saturación de CPU en ese momento. Esta salida de CPU de host no reemplaza la medición específica de TMM.

### 2.2 Memoria: separar TMM, otros procesos y swap — 2 min

```text
show sys memory
```

**Detente en el encabezado** `Memory Used(%)`. No necesitas revisar las cientos de líneas de `Sys::SubSystem Memory`.

```text
Memory Used(%)     Current  Average  Max(...)
TMM Memory Used          5        5       5
Other Memory Used       97       97      97
Swap Used               28       15      29
```

| Campo | ¿Qué significa? | Ejemplo real | ¿Qué anotar? |
|---|---|---:|---|
| `TMM Memory Used` | Memoria asignada a procesamiento de tráfico | **5 %** | Porcentaje actual |
| `Other Memory Used` | Memoria usada fuera de TMM | **97 %** | Porcentaje actual; señalar si es alto |
| `Swap Used` | Espacio de intercambio ocupado | **28 %** | Porcentaje actual; observar si aumenta con el tiempo |

En la sección `Sys::Host Memory (bytes)` también puedes consultar los tamaños:

```text
TMM:   Total 3.8G    Used 199.2M
Other: Total 27.5G   Used 26.6G
Total: Total 31.4G   Free 4.5G
Swap:  Total 999.9M Used 278.7M
```

**Interpretación del ejemplo:** TMM tiene poco consumo; `Other Memory Used` está en **97 %** y el swap en **28 %**. Ambos merecen seguimiento, **pero no demuestran por sí solos** que exista una fuga de memoria o degradación: es necesario investigar cachés, procesos, evolución temporal y actividad de swap.

### 2.3 Disco e interfaces: buscar espacio disponible y errores — 1 min

En TMSH:

```text
show sys disk
show net interface 1.1
show net interface 1.2
```

**Atención:** `show sys disk` muestra tamaños configurados de volúmenes/directorios y **no el porcentaje de espacio usado**. Para ver el espacio libre real, ejecuta desde TMSH en una sola línea:

```text
run util bash -c "df -h"
```

En `df -h`, busca **`Use%`** y **`Avail`** para las particiones que correspondan a `/var`, `/shared` y `/config` (pueden aparecer bajo otros puntos de montaje). Registra la partición con **mayor `Use%`**; si no se distingue algún montaje, consigna el que ves, sin inventar porcentajes.

En las interfaces, localiza estas columnas:

```text
Name  Status   Bits In   Bits Out   Pkts In   Pkts Out   Drops   Errs   Media
1.1     up       32.1M      24.4M     39.7K      43.8K        0      0   10000T-FD
1.2     up       97.9K     126.5K       133        160        0      0   10000T-FD
```

- `Status up`: interfaz operativa.
- `Pkts In/Out`: contadores acumulados de tráfico; deberían aumentar con nuevas solicitudes.
- `Drops` y `Errs`: anota los valores iniciales. Lo importante es si **aumentan**, no solo que sean diferentes de cero.
- `Media 10000T-FD`: velocidad/duplex informados; no debes modificar este ajuste.

### 2.4 Estado del servicio y breve prueba — 2 min

En TMSH:

```text
show ltm virtual vs_lab08_http
show ltm pool pool_lab08 members
```

Identifica si el Virtual Server está **`available` / `enabled`**, cuántos Pool Members aparecen disponibles y el contador de conexiones **totales** (si se muestra). Las conexiones **actuales** pueden estar en cero aun cuando el servicio funcione.

En **Ubuntu Bash**, genera diez solicitudes:

```bash
for i in $(seq 1 10); do curl --noproxy '*' -s -o /dev/null http://10.1.3.200:8083/; done
```

Vuelve a consultar en TMSH:

```text
show ltm virtual vs_lab08_http
show net interface 1.1
show net interface 1.2
```

Observa si aumentaron las conexiones **totales** o los contadores de paquetes. **No es obligatorio que CPU o memoria cambien:** diez solicitudes HTTP simples pueden ser demasiado breves para verse reflejadas en su intervalo de muestreo.

### 2.5 Hoja de registro: anota solamente lo siguiente

| Indicador (comando) | Ejemplo real / referencia | Tu valor inicial | Tu valor posterior (si aplica) | Interpretación breve |
|---|---|---|---|---|
| CPU global `Current` (`show sys cpu`) | 4 % | ____ | — | ¿Baja o elevada en esta muestra? ____ |
| CPU individual más ocupada: `Util%` | CPU 1: 12 % | CPU __: __ % | — | ¿Un núcleo sobresale? ____ |
| `TMM Memory Used` | 5 % | ____ % | — | ¿TMM muestra presión evidente? ____ |
| `Other Memory Used` | 97 % | ____ % | — | ¿Requiere seguimiento? ____ |
| `Swap Used` | 28 % | ____ % | — | ¿Dato de ocupación, no de actividad? ____ |
| Disco: mayor `Use%` (`df -h`) | **No se obtiene de `show sys disk`** | Montaje __ / __ % | — | ¿Hay poco espacio disponible? ____ |
| Interfaz `1.1`: `Status / Drops / Errs` | `up / 0 / 0` | ____ / ____ / ____ | ____ / ____ / ____ | ¿Aumentaron drops/errores? ____ |
| Interfaz `1.2`: `Status / Drops / Errs` | `up / 0 / 0` | ____ / ____ / ____ | ____ / ____ / ____ | ¿Aumentaron drops/errores? ____ |
| VS `vs_lab08_http`: estado / total de conexiones | `available` (si hay backend sano) | ____ / ____ | ____ / ____ | ¿Procesó tráfico? ____ |
| Pool `pool_lab08`: miembros disponibles | 2 de 2 | ____ de 2 | — | ¿Servicio disponible? ____ |

**Conclusión de la Etapa 2 (completa una frase):** “Mi BIG-IP muestra CPU __ %, memoria TMM __ %, Other Memory __ %, swap __ %, interfaces __, y el servicio HTTP __. El indicador que revisaría con más detalle es __ porque __”.

**Criterio de logro:** identificaste correctamente los campos y registraste un valor real por indicador. No se califica que todos los porcentajes sean bajos, sino **que interpretes los datos sin confundir ocupación, actividad y disponibilidad**.

---

## Etapa 3. Capturar el tráfico HTTP completo — 10 min

**Objetivo:** distinguir el flujo **cliente → Virtual Server** del flujo **BIG-IP → Pool Member**, como se practicó anteriormente con SNAT AutoMap y X-Forwarded-For.

### 3.1 Iniciar la captura (BIG-IP Bash, terminal SSH A)

Desde TMSH:

```text
run util bash
```

En Bash ejecuta **una sola línea**:

```bash
tcpdump -nni 0.0 -s 0 -w /var/tmp/lab08_flujo.pcap 'tcp and ((host 10.1.3.4 and port 8083) or (host 10.1.2.4 and port 80) or (host 10.1.2.5 and port 80))'
```

Deja la captura en ejecución. **No elimines el filtro:** evita capturar tráfico innecesario en `0.0`.

### 3.2 Generar las solicitudes (Ubuntu Bash)

Abre otra terminal en Ubuntu:

```bash
for i in $(seq 1 12); do curl --noproxy '*' -s -o /dev/null "http://10.1.3.200:8083/?lab08=$i"; done
```

Regresa a la captura de BIG-IP y detenla con **Ctrl+C**.

### 3.3 Examinar el PCAP sin Wireshark (BIG-IP Bash)

```bash
ls -lh /var/tmp/lab08_flujo.pcap
tcpdump -nn -r /var/tmp/lab08_flujo.pcap | head -25
```

Para encontrar el identificador HTTP, en Bash:

```bash
tcpdump -nn -A -r /var/tmp/lab08_flujo.pcap 2>/dev/null | grep -B 8 -A 12 'lab08='
```

El parámetro `-B 8` muestra las ocho líneas **anteriores** a `lab08=` (incluida normalmente la línea IP origen → destino); `-A 12` muestra las doce **posteriores**. Si una cabecera o la línea IP queda fuera de la ventana, amplía `-B` o consulta el PCAP sin `grep`. Esta prueba solo mostrará los paquetes realmente presentes en el archivo.

**Debes identificar:**

- Cliente `10.1.3.4` → VIP `10.1.3.200:8083`.
- BIG-IP `10.1.2.200` → Web01 `10.1.2.4:80` o Web02 `10.1.2.5:80`, si SNAT AutoMap se aplica al flujo.
- Una solicitud `GET /?lab08=`. Las solicitudes `GET / HTTP/1.0` sin marcador pueden proceder de los Health Monitors.

**Importante:** `tcpdump` de un flujo HTTP no cifrado permite examinar cabeceras; el `X-Forwarded-For` solo aparecerá si el perfil HTTP aplicado al VS tiene activada su inserción. El laboratorio 8 **no depende de esa cabecera**, pero se puede recordar la prueba del Laboratorio 5.

**Evidencia:** anota dos pares origen/destino y explica por qué son diferentes. Opcional: descarga el PCAP y ábrelo en Wireshark para observar `tcp.flags.syn==1` y `tcp.flags.reset==1`; no es requisito.

---

## Etapa 4. Diagnosticar dos fallas reales y recuperarlas — 16 min

**Regla:** modifica solo `mon_lab08`, `pool_lab08` y `vs_lab08_http`. No alteres el monitor HTTP predeterminado ni los objetos de laboratorios anteriores.

### Caso A — El monitor declara indisponible una aplicación que sí responde (8 min)

**1. Introducir la falla (BIG-IP TMSH):**

```text
modify ltm monitor http mon_lab08 recv "LAB08_CADENA_INEXISTENTE"
```

**2. Esperar al menos un ciclo de monitorización; comprobar:**

```text
show ltm pool pool_lab08 members
show ltm virtual vs_lab08_http
list ltm virtual vs_lab08_http connection-limit
```

Desde Ubuntu:

```bash
curl --noproxy '*' -s -o /dev/null -w 'HTTP=%{http_code} ERROR=%{errormsg}\n' --connect-timeout 3 --max-time 6 http://10.1.3.200:8083/
```

**Resultado:** los miembros pueden pasar a `offline`, por lo que el VS pierde disponibilidad. El cliente podría recibir reset, timeout u otro error; **no hay un único síntoma garantizado**.

**3. Localizar la causa (BIG-IP TMSH):**

```text
list ltm monitor http mon_lab08 recv
list ltm pool pool_lab08 monitor
```

**4. Corregir y volver a verificar:**

```text
modify ltm monitor http mon_lab08 recv none
show ltm pool pool_lab08 members
```

Espera a que los Health Monitors vuelvan a marcar ambos miembros como disponibles. Desde Ubuntu repite el `curl` y confirma HTTP `200`.

**Pregunta:** ¿por qué `Web01` puede responder HTTP 200 y simultáneamente aparecer `offline` dentro del pool?

### Caso B — Un member está deshabilitado administrativamente (8 min)

**1. Deshabilitar solo Web02 dentro del pool de prueba (BIG-IP TMSH):**

```text
modify ltm pool pool_lab08 members modify { 10.1.2.5:80 { session user-disabled } }
show ltm pool pool_lab08 members
```

**2. Generar diez solicitudes desde Ubuntu:**

```bash
for i in $(seq 1 10); do curl --noproxy '*' -s http://10.1.3.200:8083/; echo; done
```

**Esperado:** normalmente todas las respuestas nuevas procederán de Web01, siempre que esté disponible y no exista persistencia. **Deshabilitar un member no equivale a apagar el servidor**: el VS puede seguir atendiendo solicitudes.

**3. Recuperar y verificar (BIG-IP TMSH):**

```text
modify ltm pool pool_lab08 members modify { 10.1.2.5:80 { session user-enabled } }
show ltm pool pool_lab08 members
```

Desde Ubuntu, repite las diez peticiones para comprobar que Web01 y Web02 vuelven a participar. No se exige alternancia exacta si hay conexiones reutilizadas.

**Preguntas:** ¿qué diferencia hay entre `session user-disabled` y un member marcado `offline` por un monitor? ¿Cuál prueba describe un problema administrativo y cuál un problema de disponibilidad?

---

## Etapa 5. Comprobar un límite REAL de conexiones simultáneas — 7 min

**Objetivo:** demostrar con conexiones reales que `connection-limit` establece un máximo de conexiones simultáneas y **no** un máximo de solicitudes acumuladas. No necesitas instalar `ab`, `nc` ni otra herramienta: solo Ubuntu Bash y TMSH. El límite se aplicará exclusivamente a `vs_lab08_http` (`10.1.3.200:8083`), sin afectar los Virtual Servers anteriores.

> **Por qué se usa el límite del Virtual Server:** si limitamos únicamente Web01, BIG-IP puede enviar las conexiones adicionales a Web02 y todas las solicitudes responderían correctamente. En el VS el efecto es más sencillo de medir: todas las conexiones entrantes comparten el mismo límite. En el examen, distingue *VS connection limit*, *pool member connection limit* y *connection rate limit*.

### 5.1 Verificar el valor inicial y localizar los contadores — 1 min

**BIG-IP TMSH:**

```text
list ltm virtual vs_lab08_http connection-limit
show ltm virtual vs_lab08_http
```

Busca **`connection-limit`** (normalmente `0`, sin límite) y en las estadísticas **conexiones actuales (`Current Connections`)** frente a **conexiones totales (`Total Connections`)**. Si el límite inicial no es `0`, anota su valor para restaurarlo exactamente al terminar.

### 5.2 Prueba A: ocho conexiones simultáneas SIN límite — 2 min

**En Ubuntu Bash, terminal A**, ejecuta este bloque. Cada proceso abre su propio socket TCP, envía una petición HTTP y mantiene abierto el descriptor durante 12 segundos:

```bash
for i in $(seq 1 8); do
  ( exec 3<>/dev/tcp/10.1.3.200/8083 || exit
    printf 'GET /?limite=%s HTTP/1.1\r\nHost: 10.1.3.200\r\nConnection: keep-alive\r\n\r\n' "$i" >&3
    echo "Socket $i iniciado"
    sleep 12
    exec 3<&-
    exec 3>&-
  ) &
done
wait
```

**Mientras está en ejecución**, en la terminal SSH de BIG-IP (TMSH), ejecuta inmediatamente:

```text
show ltm virtual vs_lab08_http
show sys connection cs-server-addr 10.1.3.200 cs-server-port 8083
```

**Observa:** el número de conexiones del lado cliente y el contador de conexiones actuales. Una solicitud `GET` puede terminar aunque el socket siga abierto; por ello registra lo que realmente muestre BIG-IP, no supongas que los ocho sockets permanecerán activos los 12 segundos. Es posible que el backend o el perfil TCP/HTTP cierre antes algunas conexiones.

### 5.3 Prueba B: limitar el Virtual Server a dos conexiones — 2 min

**En BIG-IP TMSH:**

```text
modify ltm virtual vs_lab08_http connection-limit 2
list ltm virtual vs_lab08_http connection-limit
```

**Repite el mismo bloque de ocho sockets** de la prueba A desde Ubuntu. Mientras se ejecuta, observa de nuevo en BIG-IP:

```text
show ltm virtual vs_lab08_http
show sys connection cs-server-addr 10.1.3.200 cs-server-port 8083
```

**Compara A frente a B:** el límite configurado es `2`. BIG-IP no debe admitir más conexiones concurrentes de las permitidas para ese VS; las conexiones excedentes pueden rechazarse, permanecer pendientes o experimentar un timeout, según el procesamiento TCP y el momento exacto de medición. Que Bash imprima «Socket iniciado» **no confirma por sí solo que la petición HTTP haya sido procesada**. La evidencia decisiva es la combinación de estadísticas del VS, tabla de conexiones y comportamiento de las solicitudes. <u>No se exige un número fijo de errores.</u>

| Evidencia que debes anotar | Prueba A: sin límite | Prueba B: límite 2 |
|---|---|---|
| `connection-limit` configurado | ____ | `2` |
| Máximo de `Current Connections` observado | ____ | ____ |
| Entradas client-side visibles en `show sys connection` | ____ | ____ |
| ¿Hubo conexiones rechazadas, pendientes o cerradas? | ____ | ____ |
| ¿Se incrementó `Total Connections`? | ____ | ____ |

**Si las conexiones se cierran tan rápido que no puedes contar ninguna:** repite la prueba mientras observas inmediatamente las estadísticas; toma como resultado válido la configuración del límite y explica que un HTTP `GET` breve no garantiza conexiones concurrentes persistentes. **No inventes un rechazo que no ocurrió.**

### 5.4 Restaurar la configuración y comprobar HTTP — 2 min

**En BIG-IP TMSH**, vuelve al valor inicial (si era `0`):

```text
modify ltm virtual vs_lab08_http connection-limit 0
list ltm virtual vs_lab08_http connection-limit
```

**En Ubuntu Bash:**

```bash
curl --noproxy '*' -s -o /dev/null -w 'HTTP=%{http_code}\n' http://10.1.3.200:8083/
```

**Esperado:** `HTTP=200`; `connection-limit 0` significa **sin límite explícito configurado**. Si el valor inicial era distinto de `0`, restaura ese valor en lugar de `0`.

**Responde:**

1. ¿Por qué enviar 100 solicitudes secuenciales no demuestra un límite de 2 conexiones simultáneas?
2. ¿Por qué limitar solo Web01 no garantiza errores si Web02 sigue disponible?
3. ¿Qué diferencia existe entre `connection-limit 2` y una limitación de dos conexiones *por segundo*?

**Criterio de éxito:** configuraste el límite, generaste conexiones concurrentes con herramientas existentes, observaste los contadores y recuperaste el funcionamiento del servicio. La evidencia y su interpretación importan más que provocar un error concreto.

---

## Etapa 6. Generar QKView, validar y limpiar — 10 min

### 6.1 Generar diagnóstico (BIG-IP Bash)

Desde TMSH, entra a Bash:

```text
run util bash
```

Genera un archivo QKView (puede tomar varios minutos):

```bash
qkview -f /var/tmp/lab08.qkview
```

Comprueba su existencia:

```bash
ls -lh /var/tmp/lab08.qkview
```

Si el comando muestra una ruta de salida distinta, **usa la que muestre el propio sistema**. No se exige un tamaño fijo: varía por versión, módulos y logs. No abras ni publiques el contenido del QKView: puede contener información sensible.

**iHealth:** el estudiante debe saber que un QKView puede cargarse en <https://ihealth.f5.com/> para obtener diagnósticos; la carga no es obligatoria porque requiere cuenta y procesamiento externo. La práctica obligatoria es **generar y localizar** el archivo.

### 6.2 Inspeccionar los últimos eventos (BIG-IP Bash)

```bash
tail -20 /var/log/ltm
```

Busca eventos de health monitor y cambios en la disponibilidad del pool. **No confundas un evento histórico con una falla que continúa activa.** Regresa a TMSH con `exit`.

### 6.3 Validar estado final (BIG-IP TMSH)

```text
show ltm pool pool_lab08 members
list ltm pool pool_lab08 members
show ltm virtual vs_lab08_http
list ltm virtual vs_lab08_http connection-limit
```

Desde Ubuntu:

```bash
curl --noproxy '*' -s -w '\nHTTP=%{http_code}\n' http://10.1.3.200:8083/
```

**Esperado:** HTTP `200`, los dos members `available`, `connection-limit` del VS restaurado a su valor inicial, sin `user-disabled`, con el monitor recuperado.

### 6.4 Limpiar solo objetos del Lab 8 (BIG-IP TMSH)

Una vez registrada la evidencia, elimina el servicio temporal **en este orden**:

```text
delete ltm virtual vs_lab08_http
delete ltm pool pool_lab08
delete ltm monitor http mon_lab08
save sys config
```

Para evitar llenar el disco, puedes eliminar las capturas y el QKView en **BIG-IP Bash** después de anotar el resultado:

```text
run util bash
```

```bash
rm -f /var/tmp/lab08_flujo.pcap /var/tmp/lab08.qkview
```

```bash
exit
```

**No borres archivos UCS ni perfiles, pools o VS creados en otros laboratorios.**

---

## Hoja de evidencias y criterios de aprobación

| Competencia | Evidencia mínima | Hecho |
|---|---|---|
| Crear y validar servicio LTM independiente | HTTP 200 en `:8083` y dos members `available` | ☐ |
| Línea base | CPU, memoria, disco, errores/drops de interfaces | ☐ |
| Flujo de datos | PCAP con dos lados del flujo y una petición marcada | ☐ |
| Health Monitor | Evidencia de member down, causa y corrección | ☐ |
| Control administrativo | Member deshabilitado/habilitado y efecto en tráfico | ☐ |
| Rendimiento | Pruebas A/B de conexiones simultáneas, límite del VS en 2 y restauración | ☐ |
| Diagnóstico | QKView creado, logs consultados y entorno limpio | ☐ |

**Cierre técnico (responder en una o dos líneas cada uno):**

1. Si Web01 responde por HTTP directamente, pero el pool lo muestra `offline`, ¿qué revisarías primero?
2. Si un Virtual Server recibe conexiones, pero los members no muestran actividad, ¿cuáles son tres comprobaciones prioritarias?
3. ¿Por qué `10.1.3.4 → 10.1.3.200:8083` y `10.1.2.200 → 10.1.2.4:80` son dos conexiones diferentes?
4. ¿Cuál es la diferencia entre `configured state` y `availability state`?
5. ¿Qué aporta un QKView y qué no puede sustituir?

## Solucionario

1. **Member offline pese a HTTP 200:** examinar el monitor asociado, `send`/`recv`, puerto, intervalo/timeout y respuesta real. Un monitor con `recv` incorrecto puede marcar `offline` un backend sano.
2. **VS con conexiones, members sin actividad:** confirmar pool realmente asociado al VS, estado/monitor de los miembros y perfiles o políticas que afecten la selección; verificar tabla de conexiones y captura de ambos lados para determinar si BIG-IP abre la conexión al servidor.
3. **Dos conexiones:** BIG-IP LTM Standard opera como **Full Proxy**, con lado cliente y lado servidor. SNAT AutoMap puede usar `10.1.2.200` como origen de la conexión al backend.
4. **Configurado vs. disponible:** la configuración administrativa (`enabled`, `disabled`, `user-disabled`) no equivale al estado observado por monitores o accesibilidad (`available`, `offline`, `unknown`).
5. **QKView:** reúne configuración, estadísticas y registros para diagnóstico, soporte y análisis en iHealth; **no corrige automáticamente** la falla ni sustituye pruebas de conectividad, capturas y validaciones.
6. **Caso A:** `recv "LAB08_CADENA_INEXISTENTE"` no coincide con la respuesta de Apache; restaurar `recv none` permite que el monitor HTTP predeterminado considere correcta una respuesta adecuada según sus criterios.
7. **Caso B:** `user-disabled` evita nuevas selecciones del member dentro de ese pool; al habilitarlo otra vez puede volver a ser seleccionado. El estado de monitor es un criterio separado.
8. **Límite de conexiones (Etapa 5):** `connection-limit 2` en el Virtual Server limita las conexiones simultáneas del VS; `0` elimina el límite explícito. Los contadores `Current Connections` muestran actividad puntual y `Total Connections` acumula conexiones históricas. Una secuencia de 100 solicitudes no demuestra simultaneidad. Si se limita solo Web01, Web02 puede seguir recibiendo conexiones. El límite de conexiones simultáneas no es equivalente a un *connection rate limit*, que controla la tasa de conexiones nuevas por unidad de tiempo. La presencia de `Socket iniciado` en Bash no garantiza que BIG-IP completó el HTTP.
9. **Drops/errores:** un contador acumulado no demuestra degradación actual; hay que medir su variación y correlacionarla con síntomas.

## Diagnóstico rápido

| Problema | Revisión |
|---|---|
| `create` indica que el objeto ya existe | Utiliza `list` y no lo recrees sin revisar su contenido |
| HTTP `:8083` no responde | `show ltm virtual vs_lab08_http`, `show ltm pool pool_lab08 members`, SNAT AutoMap y conectividad desde Ubuntu |
| `tcpdump` muestra solo Health Monitors | Identifica `?lab08=` en el PCAP y utiliza el filtro que incluye `:8083` |
| No hay RST en el PCAP | Es normal: no todas las fallas producen reset; documenta el comportamiento real |
| `show sys cpu` no sube con 60 solicitudes | La carga es muy pequeña y breve; la métrica puede muestrearse después del pico |
| La prueba de límite no muestra conexiones simultáneas | HTTP/Apache puede cerrar sesiones antes de los 12 s; repite y observa la tabla en tiempo real, sin deducir falsamente que el límite falló |
| `qkview` tarda o falla | Verifica espacio libre con `show sys disk`, revisa el mensaje concreto, no repitas indiscriminadamente |
| QKView no aparece en la ruta propuesta | Lee la ruta informada por `qkview` y comprueba con `ls` |

## Referencias oficiales

- [Referencia TMSH de BIG-IP](https://clouddocs.f5.com/cli/tmsh-reference/latest/)
- [Referencia de administración de pools y connection-limit](https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/ltm/ltm_pool.html)
- [Capturas tcpdump: capacitación F5](https://clouddocs.f5.com/training/community/adc/html/class4/module1/lab01.html)
- [F5 iHealth](https://ihealth.f5.com/)

**Alcance de certificación:** este laboratorio desarrolla habilidades prácticas de troubleshooting, pero **ningún laboratorio por sí solo garantiza aprobar una certificación**. Debe complementarse con los dominios oficiales del examen, teoría, práctica y evaluación.


