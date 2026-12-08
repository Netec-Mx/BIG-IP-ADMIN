# Laboratorio 4 — Publicación de una aplicación mediante BIG-IP: Pools, Pool Members, Health Monitors, load balancing y Virtual Servers

## Metadatos

| Campo | Valor |
|---|---|
| Duración | 60 minutos |
| Complejidad | Media-alta |
| Nivel de Bloom | Aplicar y analizar |
| Modalidad | Práctica individual en pod Azure |

## Descripción general

En este laboratorio administrarás un segundo servicio web mediante BIG-IP LTM sin interrumpir el Virtual Server del Laboratorio 3. Construirás un pool independiente que utiliza los dos servidores existentes, compararás dos métodos de distribución de conexiones y provocarás una falla de verificación HTTP controlada para comprobar una diferencia fundamental: **un puerto TCP abierto no garantiza que la aplicación responda correctamente**. Finalmente, retirarás temporalmente un servidor del servicio, interpretarás su estado y recuperarás la capacidad original.

El laboratorio no requiere Azure Portal, nuevas máquinas virtuales, nuevas IP ni modificar las VLANs o Self IPs. El servicio del Laboratorio 3 debe permanecer intacto.

## Objetivos de aprendizaje

Al finalizar, podrás:

- [ ] Publicar una segunda aplicación lógica utilizando una VIP:puerto distinta y los mismos servidores físicos.
- [ ] Configurar un pool y un monitor HTTP que valide el código de respuesta, no solamente conectividad TCP.
- [ ] Comparar Round Robin con Ratio (Member), modificando pesos y evaluando estadísticas reales.
- [ ] Diagnosticar una condición en la que TCP responde, pero una ruta HTTP de aplicación falla.
- [ ] Diferenciar un miembro **Offline por monitor** de un miembro **retirado administrativamente**.
- [ ] Recuperar el servicio y comprobar que la publicación inicial permanece operativa.

## Prerrequisitos y acceso

- Laboratorios 1 a 3 completados; BIG-IP VE con interfaces, VLANs y Self IPs operativas.
- Dos servidores web funcionando en `10.1.2.4:80` y `10.1.2.5:80`.
- Cliente Ubuntu con Firefox y `curl`.
- Cuenta administrativa de BIG-IP. Las sesiones SSH del pod pueden entrar directamente en **TMSH**: ejecuta los comandos sin anteponer `tmsh`.
- **No se necesita acceso SSH a los servidores web** ni privilegios en Azure Portal.

| Equipo o componente | Dirección o identificador | Uso |
|---|---|---|
| BIG-IP Management | `10.1.1.200` | TMUI y TMSH desde Ubuntu; acceso público desde Windows según el pod |
| BIG-IP External Self IP | `10.1.3.200` | Red de clientes y dirección de publicación |
| BIG-IP Internal Self IP | `10.1.2.200` | Acceso a servidores y SNAT AutoMap |
| Ubuntu cliente | `10.1.1.246` (eth0), `10.1.3.4` (eth1) | Pruebas HTTP |
| web01 | `10.1.2.4:80` | Pool member |
| web02 | `10.1.2.5:80` | Pool member |
| Servicio previo (Lab 3) | `10.1.3.200:8080` | Servicio de referencia: no modificar |
| **Servicio nuevo (Lab 4)** | **`10.1.3.200:8081`** | Objeto principal del laboratorio |

## Diagrama de topología

```mermaid
flowchart LR
    PC["PC Windows<br/>TMUI / PuTTY / RDP"]
    UB["Ubuntu cliente<br/>eth0 10.1.1.246<br/>eth1 10.1.3.4"]
    BIG["BIG-IP VE<br/>Mgmt 10.1.1.200<br/>External 10.1.3.200<br/>Internal 10.1.2.200"]
    V3["VS existente Lab 3<br/>10.1.3.200:8080"]
    V4["VS nuevo Lab 4<br/>10.1.3.200:8081"]
    P4["pool_lab04<br/>Round Robin / Ratio"]
    W1["web01<br/>10.1.2.4:80"]
    W2["web02<br/>10.1.2.5:80"]
    PC -. "RDP" .-> UB
    PC -. "Administración vía Azure" .-> BIG
    UB -->|"HTTP 8080"| V3
    UB -->|"HTTP 8081"| V4
    V3 -. "Servicio existente (sin cambios)" .-> BIG
    V4 --> P4
    P4 --> W1
    P4 --> W2
    BIG -. "Management 10.1.1.0/24" .-> UB
    BIG -. "External 10.1.3.0/24" .-> UB
    BIG -. "Internal 10.1.2.0/24" .-> W1
    BIG -. "Internal 10.1.2.0/24" .-> W2
```

**Nota de lectura:** las dos VIP utilizan la IP externa que ya está asignada a BIG-IP, pero escuchan en puertos distintos. Los pools pueden utilizar los mismos servidores sin duplicar máquinas virtuales. La configuración de los objetos LTM determina cómo se reparte el tráfico de cada servicio.

## Distribución del tiempo

| Actividad | Minutos |
|---|---:|
| 1. Verificación y línea base | 5 |
| 2. Monitor HTTP y pool independiente | 10 |
| 3. Publicación del segundo Virtual Server | 7 |
| 4. Comparación Round Robin vs. Ratio 3:1 | 12 |
| 5. Diagnóstico TCP vs. HTTP | 12 |
| 6. Mantenimiento de un Pool Member | 9 |
| 7. Recuperación y validación | 5 |
| **Total** | **60** |

---

## Paso 1. Verificar que el entorno está preparado (5 minutos)

**Objetivo:** confirmar que el servicio del Laboratorio 3 funciona y que el puerto `8081` está libre.

**Desde Ubuntu Bash**, ejecuta:

```bash
curl -sS -o /dev/null -w 'Lab3 HTTP: %{http_code}\n' --connect-timeout 5 http://10.1.3.200:8080/
curl -sS -o /dev/null -w 'Puerto 8081 antes: %{http_code}\n' --connect-timeout 3 --max-time 5 http://10.1.3.200:8081/
```

- La primera solicitud debe devolver normalmente `200` si el servicio anterior funciona.
- La segunda debe fallar o devolver `000` si no existe un listener en `8081`. **No se espera necesariamente un mensaje específico:** puede haber timeout o rechazo de conexión.

**Desde BIG-IP TMSH**, confirma:

```text
list ltm virtual
show ltm pool
list net self External-IP
```

Comprueba que la Self IP externa sigue siendo `10.1.3.200` y que ninguna configuración existente utiliza el destino `10.1.3.200:8081`.

**Criterio para continuar:** el servicio anterior funciona y la nueva combinación IP:puerto está disponible. Si ya existe un Virtual Server en `8081`, no lo sobrescribas; detén esta actividad para evitar modificar un servicio ajeno.

## Paso 2. Crear un monitor HTTP y un pool independiente (10 minutos)

**Problema que resuelve:** un balanceador necesita distinguir entre un servidor que acepta conexiones y un servidor que realmente devuelve la respuesta esperada de su aplicación.

### 2.1 Crear el monitor

En TMUI, abre **Local Traffic → Monitors → Create**. Establece:

| Campo | Valor |
|---|---|
| Name | `mon_http_lab04` |
| Type | `HTTP` |
| Interval | `5` segundos |
| Timeout | `16` segundos |
| Send String | `GET / HTTP/1.0\r\n\r\n` |
| Receive String | `200 OK` |

Guarda con **Finished**. En algunas versiones, el formulario requiere seleccionar **Advanced** para mostrar todos los campos.

**Desde TMSH**:

```text
list ltm monitor http mon_http_lab04
```

Verifica que `send` incluya la secuencia final `\r\n\r\n` y que `recv` sea `200 OK`.

### 2.2 Crear el pool

En TMUI, abre **Local Traffic → Pools → Pool List → Create**:

| Campo | Valor |
|---|---|
| Name | `pool_lab04` |
| Health Monitors | `mon_http_lab04` (mover a Active) |
| Load Balancing Method | `Round Robin` |
| Member 1 | `10.1.2.4` / puerto `80` |
| Member 2 | `10.1.2.5` / puerto `80` |

Pulsa **Add** después de capturar cada miembro, y finalmente **Finished**. Si los nodos ya existen por el Laboratorio 3, selecciónalos desde la lista de nodos: no es necesario duplicarlos.

**Desde TMSH**:

```text
list ltm pool pool_lab04
show ltm pool pool_lab04 members
```

**Resultado esperado:** ambos miembros disponibles después de los primeros ciclos del monitor. Si alguno aparece Offline, comprueba el acceso HTTP directo desde **BIG-IP TMSH** (sin entrar a Bash):

```text
run util bash -c "curl -I http://10.1.2.4/"
run util bash -c "curl -I http://10.1.2.5/"
```

En cada servidor Apache se espera una línea semejante a `HTTP/1.1 200 OK`. El parámetro `-I` envía una solicitud **HEAD**, mientras que el monitor del pool envía **GET**. Si el servidor devuelve un código diferente o no acepta HEAD, comprueba la respuesta GET mediante:

```text
run util bash -c "curl -sS -o /dev/null -w '%{http_code}\n' http://10.1.2.4/"
run util bash -c "curl -sS -o /dev/null -w '%{http_code}\n' http://10.1.2.5/"
```

**Criterio para continuar:** los dos servidores responden a GET con `200` y ambos miembros del pool están disponibles. Si GET funciona y el monitor marca Offline, revisa la configuración del monitor antes de continuar.

## Paso 3. Publicar un segundo Virtual Server (7 minutos)

**Problema que resuelve:** publicar dos servicios lógicos diferentes utilizando los mismos recursos físicos, con políticas de entrega independientes.

En TMUI, abre **Local Traffic → Virtual Servers → Virtual Server List → Create**:

| Campo | Valor |
|---|---|
| Name | `vs_lab04` |
| Type | `Standard` |
| Destination Address/Mask | `10.1.3.200` / máscara de host (`255.255.255.255`) |
| Service Port | `8081` |
| Protocol | `TCP` |
| HTTP Profile (Client) | `http` |
| TCP Profile | `tcp` (predeterminado, confirmar) |
| Source Address Translation | `Auto Map` |
| Default Pool | `pool_lab04` |

Selecciona **Advanced** si necesitas mostrar perfiles y traducción de origen. Finaliza la creación.

**En BIG-IP TMSH**:

```text
list ltm virtual vs_lab04
show ltm virtual vs_lab04
```

Confirma `destination ...:8081`, el pool `pool_lab04`, un perfil TCP, un perfil HTTP y `source-address-translation { type automap }`.

**En Ubuntu Bash**:

```bash
curl -v --connect-timeout 5 http://10.1.3.200:8081/
curl -sS -o /dev/null -w 'Lab3: %{http_code}\n' http://10.1.3.200:8080/
```

**Resultado esperado:** el servicio nuevo devuelve `HTTP 200`; el servicio anterior continúa respondiendo. El segundo `curl` permite detectar accidentalmente un cambio que afectó el laboratorio anterior.

## Paso 4. Comparar Round Robin y Ratio (Member) (12 minutos)

**Problema que resuelve:** cuando los dos servidores tienen capacidades distintas, repartir las conexiones por igual puede no ser la mejor política. Ratio permite asignar pesos estáticos.

### 4.1 Línea base con Round Robin

Desde **Ubuntu Bash** ejecuta 40 solicitudes independientes. Cada ejecución de `curl` crea un proceso nuevo para reducir la reutilización de conexiones del cliente:

```bash
for i in $(seq 1 40); do
  curl -sS -o /dev/null --connect-timeout 5 --max-time 10 \
    -H 'Connection: close' "http://10.1.3.200:8081/?rr=$i"
done
```

En TMUI abre **Statistics → Module Statistics → Local Traffic → Pools** y selecciona `pool_lab04` (la ubicación concreta de estadísticas puede variar). Compara el incremento de conexiones/solicitudes de ambos miembros. También puedes usar:

```text
show ltm pool pool_lab04 members
```

**Interpretación:** con ambos miembros sanos, Round Robin debería aproximarse a una distribución 50/50 de *nuevas conexiones*. Los contadores son acumulativos: registra el valor antes y después de la prueba, en lugar de esperar que sean exactamente 20 y 20.

### 4.2 Cambiar a Ratio (Member)

En esta versión de TMUI, el método de balanceo y los miembros se administran desde la pestaña **Members** del pool. Los valores mostrados en la columna **Ratio** son informativos; para modificarlos debes abrir cada miembro.

1. Abre **Local Traffic → Pools → Pool List** y haz clic en **`pool_lab04`**.
2. Selecciona la pestaña **Members**.
3. En la sección superior **Load Balancing**, despliega **Load Balancing Method** y selecciona **Ratio (member)**.
4. Haz clic en **Update**, justo debajo de esa sección. Esto guarda el método del pool, **pero todavía no cambia los ratios de los servidores**.
5. En la tabla **Current Members**, haz clic en el enlace **`10.1.2.4:80`** (columna **Member**). En la pantalla de propiedades del miembro localiza **Ratio**, establece **3** y pulsa **Update**.
6. Regresa a **`pool_lab04` → Members**. Haz clic en **`10.1.2.5:80`**, establece **Ratio = 1** y guarda con **Update**.
7. Regresa a la pestaña **Members** y comprueba los valores de ambas filas:

| Miembro | Ratio configurado | Interpretación |
|---|---:|---|
| `10.1.2.4:80` (web01) | 3 | Peso relativo de tres unidades |
| `10.1.2.5:80` (web02) | 1 | Peso relativo de una unidad |

**Importante:** no utilices **Priority Group** ni **Connection Limit** para esta actividad; son parámetros diferentes. **Priority Group Activation** permanece en **Disabled**.

**Desde BIG-IP TMSH**, verifica el método y los pesos:

```text
list ltm pool pool_lab04
```

Localiza `load-balancing-mode ratio-member` y, dentro de `members`, el valor `ratio 3` correspondiente a `10.1.2.4:80`. El segundo miembro conserva `ratio 1` (su valor predeterminado puede no mostrarse explícitamente en la salida).

**Criterio de éxito:** TMUI muestra **Ratio (member)** como método y la columna **Ratio** muestra **3** y **1**, respectivamente. La tabla de miembros también debe mostrar ambos indicadores de estado en verde antes de comenzar la medición.

Repite 40 solicitudes nuevas desde Ubuntu:

```bash
for i in $(seq 1 40); do
  curl -sS -o /dev/null --connect-timeout 5 --max-time 10 \
    -H 'Connection: close' "http://10.1.3.200:8081/?ratio=$i"
done
```

Anota los incrementos de los contadores de miembros. **Resultado esperado:** una tendencia cercana al 75% para web01 y 25% para web02; no exijas 30/10 exactos porque la selección y los contadores pueden depender de conexiones existentes y del tráfico de fondo.

**Pregunta de análisis:** ¿cuándo convendría una relación 3:1 en producción? Ejemplo: un servidor con mayor capacidad de CPU o memoria que otro.

## Paso 5. Diagnóstico: ¿TCP disponible significa aplicación saludable? (12 minutos)

**Objetivo:** demostrar que un monitor TCP puede declarar disponible un servicio cuyo recurso HTTP específico falla. No detendremos Apache ni modificaremos el sistema operativo de los backends.

### 5.1 Registrar el funcionamiento correcto

En BIG-IP TMSH:

```text
show ltm pool pool_lab04 members
list ltm monitor http mon_http_lab04
```

Ambos miembros deben estar disponibles; el monitor envía `GET /` y exige `200 OK`.

### 5.2 Introducir una falla controlada en la comprobación de aplicación

En TMUI navega a **Local Traffic → Monitors → mon_http_lab04** y cambia **Send String** a:

```text
GET /lab04-ruta-inexistente HTTP/1.0\r\n\r\n
```

Mantén **Receive String** = `200 OK`. Pulsa **Update**.

Esto hace que el monitor solicite un recurso que normalmente no existe. Apache suele responder `404 Not Found`; el puerto TCP/80 puede seguir abierto, pero el monitor HTTP debe marcar a los miembros como no disponibles una vez vencido el timeout.

En BIG-IP TMSH verifica:

```text
show ltm pool pool_lab04 members
```

**Desde Ubuntu Bash**, comprueba la diferencia mediante la nueva VIP:

```bash
curl -v --connect-timeout 5 --max-time 10 http://10.1.3.200:8081/
```

Si ambos miembros están Offline, el Virtual Server puede dejar de atender correctamente solicitudes; el tipo exacto de error depende de la configuración y de cómo BIG-IP maneje conexiones existentes.

### 5.3 Comparar con un monitor TCP

En TMUI abre **Local Traffic → Pools → pool_lab04 → Properties**. Reemplaza temporalmente el monitor activo `mon_http_lab04` por el monitor integrado **`tcp`**, y pulsa **Update**.

Espera unos ciclos y consulta:

```text
list ltm pool pool_lab04
show ltm pool pool_lab04 members
```

**Resultado esperado:** si los servidores siguen aceptando TCP/80, los miembros vuelven a Available, aunque la ruta `/lab04-ruta-inexistente` no exista.

Desde Ubuntu, prueba el recurso inexistente en el servicio nuevo:

```bash
curl -sS -o /dev/null -w 'Recurso inexistente HTTP: %{http_code}\n' \
  http://10.1.3.200:8081/lab04-ruta-inexistente
```

Una respuesta `404` junto con un monitor TCP en verde demuestra que **alcanzabilidad TCP y salud de aplicación son cosas diferentes**.

**Si la ruta inesperadamente existe o devuelve `200`,** elige otro nombre de ruta inexistente y vuelve a repetir el ensayo. El objetivo es comprobar la diferencia entre una respuesta HTTP no deseada y la apertura del puerto TCP.

### 5.4 Restaurar el monitor HTTP correcto

En TMUI, edita `mon_http_lab04` y restaura:

```text
GET / HTTP/1.0\r\n\r\n
```

En **Local Traffic → Pools → pool_lab04 → Properties**, vuelve a seleccionar exclusivamente `mon_http_lab04` como monitor activo y pulsa **Update**.

Comprueba que ambos miembros vuelven a Available.

**Concepto comprobado:** un monitor TCP responde «¿el servicio acepta conexiones?». Un monitor HTTP con cadena de recepción permite comprobar «¿el servicio devuelve la respuesta esperada?».

## Paso 6. Mantenimiento controlado de un miembro (9 minutos)

**Objetivo:** diferenciar un miembro averiado de uno que el administrador retira intencionalmente de la rotación.

En TMUI abre **Local Traffic → Pools → pool_lab04 → Members**. Selecciona `10.1.2.5:80` y usa **Disable** (o la opción **Disabled** dentro del estado del miembro, según la versión).

En TMSH:

```text
show ltm pool pool_lab04 members
list ltm pool pool_lab04
```

**Observación:** el miembro retirado administrativamente puede seguir sano según el monitor, pero no debe recibir nuevas conexiones ordinarias. Las sesiones activas y ciertos casos con persistencia pueden conservarse. Por eso *Disabled* no equivale a «el servidor está averiado». <https://techdocs.f5.com/en-us/bigip-14-1-0/big-ip-local-traffic-management-basics-14-1-0/enabling-and-disabling-local-traffic-objects.html>

Desde Ubuntu genera 12 solicitudes:

```bash
for i in $(seq 1 12); do
  curl -sS -o /dev/null --connect-timeout 5 --max-time 10 \
    -H 'Connection: close' "http://10.1.3.200:8081/?maintenance=$i"
done
```

Consulta los contadores de ambos miembros. **Resultado esperado:** el miembro habilitado procesa las nuevas conexiones; el miembro deshabilitado deja de recibir conexiones ordinarias nuevas. Si los servidores muestran páginas idénticas, utiliza los contadores del pool para comprobarlo.

**Compara los estados:**

| Situación | Qué significa | Acción típica |
|---|---|---|
| Monitor HTTP falla | La comprobación de aplicación no es satisfactoria | Investigar aplicación, red o monitor |
| Miembro Disabled | El administrador lo retira de nuevas conexiones ordinarias | Mantenimiento planificado |
| Miembro Available y Enabled | Puede participar en el balanceo | Operación normal |

**Recuperación obligatoria:** en TMUI, selecciona `10.1.2.5:80` y pulsa **Enable**. Verifica que ambos miembros están disponibles y habilitados.

## Paso 7. Recuperar la configuración de referencia y validar (5 minutos)

1. En **Local Traffic → Pools → Pool List → pool_lab04 → Members**, selecciona **Round Robin** en **Load Balancing Method** (sección **Load Balancing**) y pulsa **Update**.
2. En **Current Members**, abre el enlace `10.1.2.4:80`, cambia **Ratio** a **1** y pulsa **Update**. Comprueba que `10.1.2.5:80` permanezca en **1**.
3. Confirma que el monitor activo es **`mon_http_lab04`**, con `GET /` y `recv 200 OK`.
4. Confirma que ambos miembros están **Enabled** y **Available**.
5. Conserva el nuevo servicio `vs_lab04` para posteriores ejercicios; **no borres `vs_web_lab` ni alteres `10.1.3.200:8080`**.

**Desde BIG-IP TMSH**:

```text
list ltm pool pool_lab04
show ltm pool pool_lab04 members
list ltm monitor http mon_http_lab04
show ltm virtual vs_lab04
save sys config
```

**Desde Ubuntu Bash**:

```bash
curl -sS -o /dev/null -w 'Lab3: %{http_code}\n' http://10.1.3.200:8080/
curl -sS -o /dev/null -w 'Lab4: %{http_code}\n' http://10.1.3.200:8081/
```

**Criterio de éxito:** ambos servicios devuelven `200`; en `pool_lab04` hay dos miembros Available/Enabled, Round Robin y monitor HTTP activo.

## Validación final

| Evidencia | Resultado que debes comprobar | Completado |
|---|---|---|
| Segundo Virtual Server | `vs_lab04` escucha en `10.1.3.200:8081` | [ ] |
| Monitor HTTP | `mon_http_lab04` envía `GET /` y exige `200 OK` | [ ] |
| Pool independiente | `pool_lab04` tiene web01 y web02 | [ ] |
| Round Robin | Los incrementos de distribución son aproximadamente equilibrados | [ ] |
| Ratio 3:1 | web01 recibe mayor proporción de conexiones nuevas que web02 | [ ] |
| Monitor HTTP fallido | Los miembros pueden marcarse Offline aunque el puerto TCP esté abierto | [ ] |
| Monitor TCP | Los miembros pueden estar Available aunque un recurso HTTP devuelva `404` | [ ] |
| Mantenimiento | Un miembro Disabled deja de recibir nuevas conexiones ordinarias | [ ] |
| Recuperación | Monitores, ratios, estados y ambos servicios operativos | [ ] |

## Solución de problemas

### `8081` no responde después de crear el Virtual Server

- Comprueba con `show ltm virtual vs_lab04` que está Enabled y Available.
- Verifica `list ltm virtual vs_lab04` y que apunta a `pool_lab04`.
- Comprueba que `show ltm pool pool_lab04 members` presenta al menos un miembro Available.
- Confirma desde Ubuntu que la prueba usa **HTTP y puerto `8081`**, no HTTPS ni `8080`.
- Si la conexión expira, desde BIG-IP Bash puede revisarse el tráfico con `tcpdump -nni 0.0 'host 10.1.3.4 and tcp port 8081'`. Para ingresar a Bash desde TMSH usa `run util bash`; sal con `exit`.

### Los miembros permanecen Offline

- Desde **BIG-IP TMSH**, ejecuta `run util bash -c "curl -I http://10.1.2.4/"` y `run util bash -c "curl -I http://10.1.2.5/"`. Deben responder normalmente `HTTP/1.1 200 OK`. Si HEAD no funciona, usa los comandos GET del Paso 2; un resultado HEAD distinto de 200 no demuestra por sí solo que el monitor HTTP GET esté fallando.
- Examina `list ltm monitor http mon_http_lab04` y confirma la solicitud `GET /` y la cadena `recv`.
- Si cambiaste el monitor a la ruta inexistente, **restaura `GET /`** antes de continuar.
- Confirma que el monitor activo del pool sea el HTTP correcto, no uno dejado temporalmente en la prueba.

### Los contadores no muestran exactamente 50/50 o 75/25

- Registra **deltas** (valor después menos valor antes), porque las estadísticas pueden acumular actividad anterior.
- Asegúrate de que los dos miembros estén disponibles y habilitados.
- Los algoritmos distribuyen conexiones bajo condiciones específicas; no garantizan una secuencia idéntica de respuestas HTTP, especialmente con conexiones reutilizadas o actividad adicional.
- Repite la medición con un número mayor de solicitudes nuevas si necesitas una tendencia más clara.

### Una prueba de mantenimiento afecta la respuesta

- Rehabilita inmediatamente el miembro desde TMUI.
- Confirma que el monitor HTTP volvió a su configuración válida.
- Comprueba los dos servicios (`8080` y `8081`). No cambies las Self IPs ni los objetos del laboratorio anterior como medida de recuperación.

## Limpieza y estado final

**No elimines los objetos al terminar.** Deja el entorno preparado para el siguiente laboratorio:

- Servicio anterior `10.1.3.200:8080`: sin cambios.
- Servicio nuevo `10.1.3.200:8081`: operativo.
- `pool_lab04`: Round Robin, dos miembros habilitados, ratios `1:1`.
- `mon_http_lab04`: envío `GET /`, recepción `200 OK`.
- Configuración guardada con `save sys config`.

No es necesario detener Apache, reiniciar BIG-IP, modificar ACLs, cambiar Port Lockdown ni entrar a Azure Portal.

## Resumen técnico

En esta práctica comprobaste que los objetos LTM pueden compartir servidores y, aun así, aplicar políticas diferentes a cada servicio. Un **monitor TCP** responde si se puede establecer una conexión, mientras que un **monitor HTTP** puede detectar un resultado de aplicación incorrecto. **Round Robin** tiende a repartir nuevas conexiones equitativamente y **Ratio (Member)** asigna pesos proporcionales. Finalmente, **Disabled** representa una decisión operativa deliberada y no debe confundirse con un fallo detectado por el monitor.

## Referencias oficiales

- [F5 — About Pools y métodos de balanceo](https://techdocs.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-basics-11-6-0/4.html)
- [F5 — Enabling and Disabling Local Traffic Objects](https://techdocs.f5.com/en-us/bigip-14-1-0/big-ip-local-traffic-management-basics-14-1-0/enabling-and-disabling-local-traffic-objects.html)
- [F5 — Referencia de comandos TMSH](https://clouddocs.f5.com/cli/tmsh-reference/latest/)
