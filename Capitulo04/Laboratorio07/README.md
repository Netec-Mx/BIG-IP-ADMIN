# Laboratorio 7 — Administración y recuperación del Control Plane: UCS, usuarios, servicios, logs, estado del sistema y validación de servicios

## Metadatos

| Campo | Valor |
|---|---|
| **Duración** | **60 minutos** |
| Complejidad | Media |
| Modalidad | Individual, práctica real y verificación de resultados |
| Módulo | 4 — Administración del Control Plane |
| Alineación indicada en el laboratorio original | F5CAB4.03, F5CAB4.04, F5CAB4.05, F5CAB4.06, F5CAB4.07, F5CAB4.10 |
| Plataforma | BIG-IP VE del curso; confirmar versión mediante `show sys version` |

## Propósito

Administrarás el mismo BIG-IP de los laboratorios anteriores. **Cada actividad exige ejecutar y comprobar una operación de administración**: respaldar la configuración, probar permisos, inspeccionar servicios, enviar un mensaje Syslog a Ubuntu, correlacionar registros, identificar puertos y revertir los cambios temporales. La recuperación de una configuración completa mediante UCS se estudiará y verificará como procedimiento, **sin ejecutarla**, porque sobrescribiría los servicios construidos en los laboratorios 1–5.

> **No modificar:** IP de Management, Self IP, VLAN, Port Lockdown, interfaces, perfiles, Virtual Servers, pools ni la cuenta `adminazure`. No configurar Ubuntu como servidor DNS o NTP: en nuestra topología no está preparado para ello.

## Topología actual

```mermaid
flowchart LR
    PC["Windows del estudiante"] -->|RDP| U["Ubuntu<br/>eth0: 10.1.1.246<br/>eth1: 10.1.3.4"]
    U -->|"SSH / TMUI"| F["BIG-IP VE<br/>Mgmt: 10.1.1.200<br/>External: 10.1.3.200<br/>Internal: 10.1.2.200"]
    U -->|"HTTP :8080, :8081, :8082<br/>HTTPS :8443"| F
    F --> W1["Web01<br/>10.1.2.4:80"]
    F --> W2["Web02<br/>10.1.2.5:80"]
    F -.->|"Syslog UDP :5514"| U
```

**Cómo ejecutar comandos:** `adminazure@10.1.1.200` entra **directamente a TMSH**. Ejecuta `show`, `list`, `create`, `modify`, `save` sin anteponer `tmsh`. Para Linux en BIG-IP usa `run util bash`, y para regresar a TMSH, `exit`. Los comandos de Ubuntu se ejecutan en su terminal Bash.

## Distribución de los 60 minutos

| Actividad | Tiempo | Evidencia obligatoria |
|---|---:|---|
| 1. Comprobar sistema y aplicación | **5 min** | Estado Standalone/Active y prueba de VS |
| 2. Crear y descargar UCS | **10 min** | Archivo UCS creado, localizado y descargado |
| 3. Usuarios, roles y acceso | **12 min** | Operator con prueba de lectura y denegación de escritura |
| 4. NTP, DNS, SNMP y Syslog | **13 min** | Inspección de tres servicios y envío Syslog real |
| 5. Logs y auditoría | **8 min** | Evento real de seguridad y de cambio administrativo |
| 6. Puertos y servicios | **5 min** | Puertos, proceso y ACL administrativa |
| 7. Reversión y validación final | **7 min** | Objetos temporales eliminados; aplicaciones intactas |
| **Total** | **60 min** | **Todos los objetivos esenciales se comprueban** |

> **Criterio de tiempo:** cada paso contiene solo las operaciones indispensables. Si una prueba falla, registra el resultado y el dato de diagnóstico solicitado; no consumas el tiempo de las demás actividades intentando reparar servicios que no forman parte de nuestra infraestructura.

---

## Actividad 1 — Estado del BIG-IP y continuidad del servicio (5 minutos)

**En Ubuntu Bash:**

```bash
ssh adminazure@10.1.1.200
```

**En BIG-IP TMSH:**

```text
show sys version
show sys failover
show cm sync-status
show ltm virtual
```

**Ejemplos ilustrativos, no salidas garantizadas:**

```text
Sys::Version
  Product  BIG-IP
  Version  21.0.0.3

Failover Status
  ACTIVE

Cm::Sync Status
  Mode    standalone
  Status  Standalone
```

Un BIG-IP puede estar **ACTIVE** (procesando tráfico) y **Standalone** (sin par HA) simultáneamente.

**En otra terminal Ubuntu Bash:**

```bash
for p in 8080 8081 8082; do
  echo -n "HTTP $p: "
  curl --noproxy '*' -s -o /dev/null -w '%{http_code}\n' --connect-timeout 3 "http://10.1.3.200:$p/"
done
curl --noproxy '*' -ks -o /dev/null -w 'HTTPS 8443: %{http_code}\n' https://10.1.3.200:8443/
```

**Registra E1:** versión, estados, nombre de un VS y códigos HTTP iniciales. Las respuestas pueden variar por iRules o configuración previa; anota los valores reales para compararlos al finalizar.

## Actividad 2 — Respaldo UCS: crear, comprobar y descargar (10 minutos)

**Objetivo:** crear un respaldo UCS real, confirmar que está disponible y descargarlo para una eventual recuperación. No es necesario inspeccionar internamente el archivo ni calcular hashes.

### Paso 1. Crear el UCS (TMSH)

En la sesión SSH de **BIG-IP**, el usuario `adminazure` ya se encuentra en TMSH. Ejecuta **cada comando en una sola línea**:

```text
save sys config
save sys ucs lab07_control_plane.ucs
```

Espera a que finalice la creación del respaldo antes de continuar. `save sys config` guarda los cambios actuales; `save sys ucs` crea el respaldo.

### Paso 2. Comprobar que existe (TMSH)

Sin salir de TMSH, ejecuta **una sola línea**:

```text
run util bash -c "ls -lh /var/local/ucs/lab07_control_plane.ucs"
```

**Ejemplo ilustrativo** (el tamaño y la fecha cambian según el equipo):

```text
-rw------- 1 root root 14M Nov 6 14:40 /var/local/ucs/lab07_control_plane.ucs
```

Si aparece `No such file or directory`, comprueba los nombres disponibles con:

```text
run util bash -c "ls -lh /var/local/ucs/"
```

### Paso 3. Descargar desde TMUI

Desde Firefox en Ubuntu, abre la interfaz web de BIG-IP (`https://10.1.1.200`) y navega a **System > Archives**. Localiza `lab07_control_plane.ucs`, selecciónalo y haz clic en **Download**. Comprueba que el archivo se descargó en Ubuntu.

**Registra E2:** nombre del archivo, tamaño mostrado, presencia en **System > Archives** y descarga satisfactoria.

> **Seguridad:** un UCS puede contener certificados, claves y datos de configuración sensibles. No lo compartas ni lo publiques.

**Para certificación — distingue:** `save sys config` guarda la configuración; `save sys ucs` crea un respaldo; `load sys ucs` sirve para restaurarlo. **No ejecutes `load sys ucs`** durante el laboratorio, porque podría reemplazar la configuración de los laboratorios anteriores.

## Actividad 3 — Probar roles y control de acceso (12 minutos)

**En TMUI:** **System > Users > User List > Create**. Crea una cuenta temporal con contraseña nueva elegida por ti:

| Campo | Valor |
|---|---|
| User Name | `lab07_operator` |
| Role | `Operator` |
| Partition Access | Todas las particiones, si la versión lo permite |
| Shell | `tmsh` |

**En BIG-IP TMSH con `adminazure`:**

```text
list auth user lab07_operator
list auth source
```

**En una segunda terminal de Ubuntu Bash:**

```bash
ssh lab07_operator@10.1.1.200
```

**En la sesión TMSH de Operator:**

```text
show sys version
show ltm pool
create ltm pool lab07_permiso_denegado
```

El último comando es una **prueba controlada de escritura**: el rol Operator normalmente debe rechazarla por falta de autorización. Si por una configuración excepcional se crea el pool, **no lo utilices** y elimínalo después desde la cuenta `adminazure`. Registra la salida exacta, no presupongas el mensaje. Sal de Operator con `quit` o cierra su terminal.

**En Firefox:** intenta iniciar sesión con `lab07_operator` en una ventana privada y observa las secciones de TMUI a las que tiene acceso. No modifiques configuraciones con esa cuenta.

**Registra E3:** rol, shell, resultado de los dos comandos de consulta, del comando de creación y del acceso TMUI. **Explica:** un Operator puede supervisar, pero no debe administrar cambios como un Administrator.

## Actividad 4 — Servicios del Control Plane y prueba Syslog (13 minutos)

### 4.1 Inspección real de NTP, DNS y SNMP (3 min)

**En BIG-IP TMSH:**

```text
list sys ntp
list sys dns
list sys snmp
list sys syslog remote-servers
```

Completa con datos reales:

| Servicio | Configurado / no configurado | Qué **no** demuestra esa consulta |
|---|---|---|
| NTP | | Que el reloj esté sincronizado |
| DNS | | Que los nombres se resuelvan |
| SNMP | | Que un sistema de monitoreo reciba datos |

No agregues `10.1.1.246` como DNS/NTP ni alteres las políticas SNMP existentes.

### 4.2 Prueba real de Syslog remoto (10 min)

**En Ubuntu Bash, terminal A:** inicia un receptor UDP ligero, sin instalar paquetes:

```bash
python3 -u - <<'PY'
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(('10.1.1.246', 5514))
print('Escuchando Syslog UDP 10.1.1.246:5514', flush=True)
try:
    while True:
        data, addr = s.recvfrom(8192)
        print(addr, data.decode(errors='replace').strip(), flush=True)
except KeyboardInterrupt:
    pass
finally:
    s.close()
PY
```

**En BIG-IP TMSH, con `adminazure`:**

```text
modify sys syslog remote-servers add { lab07_udp { host 10.1.1.246 remote-port 5514 } }
list sys syslog remote-servers
run util bash -c "logger -p local0.notice 'LAB07-SYSLOG-TEST control-plane'"
```

Busca `LAB07-SYSLOG-TEST` en Ubuntu. Un ejemplo ilustrativo:

```text
('10.1.1.200', 4xxxx) <...> LAB07-SYSLOG-TEST control-plane
```

Si no llega, comprueba que Ubuntu está escuchando en `10.1.1.246:5514`, que el destino quedó configurado y que el firewall no bloquea UDP. El reenvío puede depender de filtros del servicio. **No modifiques otras configuraciones para forzar el resultado.**

**Registra E4:** inventario NTP/DNS/SNMP y mensaje Syslog observado (o diagnóstico). Deja el receptor abierto solo hasta concluir esta prueba y luego deténlo con **Ctrl+C**.

## Actividad 5 — Auditoría y logs del sistema (8 minutos)

**En BIG-IP TMSH:**

```text
run util bash
```

**En BIG-IP Bash:**

```bash
tail -n 10 /var/log/ltm
grep -i 'lab07_operator' /var/log/secure | tail -n 5
grep -iE 'lab07_operator|lab07_udp' /var/log/audit | tail -n 8
```

Si no hay coincidencias, consulta también `tail -n 20 /var/log/secure` y `tail -n 20 /var/log/audit` para localizar el formato usado por esta versión.

| Registro | Qué se demuestra |
|---|---|
| `/var/log/ltm` | Estado y eventos operativos / LTM |
| `/var/log/secure` | Inicio o rechazo de acceso administrativo |
| `/var/log/audit` | Quién modificó objetos y cuándo |

**Registra E5:** al menos un evento de acceso y uno de cambio de configuración con **fecha/hora, archivo, operación y usuario**. Identifica una severidad visible en `/var/log/ltm` si aparece (`notice`, `warning`, `err`, etc.). No inventes mensajes.

Regresa a TMSH con `exit`.

## Actividad 6 — Puertos y servicios en escucha (5 minutos)

**En BIG-IP TMSH:**

```text
list sys sshd allow
list sys httpd allow
show sys service
run util bash
```

**En BIG-IP Bash:**

```bash
ss -lntup | head -n 25
```

Si `ss` no existe, utiliza `netstat -tulnp | head -n 25`. Regresa a TMSH con `exit`.

**Registra E6:** completa tres filas a partir de la salida real:

| Puerto/protocolo observado | Proceso | Servicio | ¿En qué dirección escucha? |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

**Pregunta de examen:** ¿Por qué no necesariamente aparece `10.1.3.200:8082` en `ss`? Porque los Virtual Servers se gestionan en **TMM**; los sockets de Linux no sustituyen `show ltm virtual`.

## Actividad 7 — Reversión segura y verificación final (7 minutos)

**En BIG-IP TMSH con `adminazure`:**

```text
delete auth user lab07_operator
modify sys syslog remote-servers delete { lab07_udp }
list sys syslog remote-servers
save sys config
```

Si el comando de prueba de escritura creó inesperadamente `lab07_permiso_denegado`, elimínalo **solo si existe**:

```text
list ltm pool lab07_permiso_denegado
delete ltm pool lab07_permiso_denegado
save sys config
```

No ejecutes la eliminación de un objeto inexistente. Confirma desde TMSH que ya no existe `lab07_operator`:

```text
list auth user lab07_operator
```

Una respuesta de «objeto no encontrado» es **correcta después de eliminarlo**.

**En Ubuntu Bash:** repite la prueba de continuidad:

```bash
for p in 8080 8081 8082; do
  echo -n "HTTP $p: "
  curl --noproxy '*' -s -o /dev/null -w '%{http_code}\n' --connect-timeout 3 "http://10.1.3.200:$p/"
done
curl --noproxy '*' -ks -o /dev/null -w 'HTTPS 8443: %{http_code}\n' https://10.1.3.200:8443/
```

**Registra E7:** objetos temporales eliminados y comparación con E1. Debe preservarse el servicio de los laboratorios previos.

### Recuperación mediante UCS: decisión técnica (sin ejecutarla)

En un escenario de desastre, el comando de restauración sería:

```text
load sys ucs lab07_control_plane.ucs
```

**No ejecutes este comando.** Reemplaza la configuración y puede interrumpir el equipo; requiere respaldo válido, credenciales/material criptográfico compatibles, preparación y autorización. Esta práctica confirma que el UCS fue creado, que aparece en la interfaz y que puede descargarse; no realiza una prueba de integridad criptográfica ni una restauración integral.

---

## Lista de comprobación para el estudiante

- [ ] E1: BIG-IP Active/Standalone y VS funcionando.
- [ ] E2: UCS creado, localizado en System > Archives y descargado.
- [ ] E3: Operator probado con lectura permitida y escritura rechazada (o resultado documentado).
- [ ] E4: NTP/DNS/SNMP inspeccionados y Syslog probado hacia Ubuntu.
- [ ] E5: acceso y cambio administrativo identificados en logs.
- [ ] E6: tres puertos/procesos identificados.
- [ ] E7: objetos temporales eliminados y servicios previos intactos.

## Preguntas de examen — Autoevaluación

1. ¿Cuál es la diferencia entre `save sys config`, `save sys ucs` y `load sys ucs`?
2. ¿Por qué `ACTIVE` y `Standalone` pueden aparecer simultáneamente?
3. ¿Qué evidencia demuestra que un rol no posee permisos de escritura?
4. ¿Por qué `list sys ntp` no garantiza sincronización horaria?
5. ¿Qué diferencia hay entre configurar un destino Syslog y demostrar que un mensaje llegó?
6. ¿Qué archivos revisarías para autenticación, cambios administrativos y eventos LTM?
7. ¿Por qué los Virtual Servers pueden no aparecer en `ss -lntup`?
8. ¿Qué problema evitarías al no cargar el UCS sobre este BIG-IP?

## Respuestas y criterios de interpretación

1. `save sys config` guarda el estado de configuración; `save sys ucs` genera un respaldo UCS; `load sys ucs` restaura su contenido y puede reemplazar el estado actual.
2. `ACTIVE` describe el procesamiento local del tráfico; `Standalone` significa que no hay par HA/ConfigSync operativo.
3. Una operación de lectura permitida y una operación de creación rechazada con un mensaje de autorización, comprobadas con el usuario Operator y sin alterar objetos de producción.
4. Porque lista los servidores configurados, pero no el estado efectivo de sincronización. Para ello se necesita inspeccionar el servicio NTP y la fuente seleccionada.
5. La entrada en `sys syslog remote-servers` acredita configuración; observar `LAB07-SYSLOG-TEST` en Ubuntu demuestra recepción efectiva del mensaje.
6. `/var/log/secure` (accesos), `/var/log/audit` (acciones administrativas), `/var/log/ltm` (eventos del sistema y LTM).
7. Los listeners de Virtual Servers son gestionados por TMM, mientras `ss` examina sockets del sistema anfitrión.
8. Evitar sobrescribir la configuración de los laboratorios anteriores, perder acceso o interrumpir los Virtual Servers. La restauración exige un contexto de recuperación controlado.

## Si una prueba no funciona

| Problema | Acción de diagnóstico rápida |
|---|---|
| SSH a BIG-IP falla | Verifica `10.1.1.246` y conectividad a `10.1.1.200`; no abras ACL por tu cuenta. |
| Aparece error con `tmsh show` | Ya estás en TMSH: escribe solo `show ...`. |
| UCS no se crea | Revisa espacio libre con `run util bash -c "df -h /var/local/ucs"`; no borres otros respaldos. |
| SCP falla | Descarga desde TMUI; no modifiques el shell de `adminazure`. |
| Operator no conecta | Comprueba el shell y ACL SSHD; conserva evidencia del mensaje. |
| No llega Syslog | Valida que Ubuntu escucha en UDP 5514 y el destino está configurado; no alteres servicios externos. |
| No hay coincidencias en logs | Consulta las últimas líneas y registra el período exacto y el resultado real. |

## Recursos oficiales F5

- [F5 TMSH Reference](https://clouddocs.f5.com/cli/tmsh-reference/latest/)
- [F5 — Working with UCS archives](https://techdocs.f5.com/en-us/bigip-16-0-0/big-ip-secure-vault-administration/working-with-ucs-archives.html)
- [F5 — BIG-IP System Essentials: Archives](https://techdocs.f5.com/en-us/bigip-16-1-0/big-ip-system-essentials/archives.html)

**Resultado:** laboratorio de 60 minutos con operaciones reales de respaldo, permisos, inspección de servicios, Syslog, auditoría, puertos y reversión. Solo la restauración integral UCS queda como procedimiento analizado por seguridad.
