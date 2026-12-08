# Laboratorio 2 — Gestión del ciclo de vida de BIG-IP: licencia, volúmenes de arranque y respaldo previo a una actualización

## Metadatos

| Campo | Valor |
|---|---|
| **Duración** | **35 minutos** |
| **Complejidad** | Media |
| **Nivel de Bloom** | Aplicar |
| **Alineación curricular** | F5CAB1: administración inicial, licenciamiento, software y recuperación |
| **Plataforma** | BIG-IP VE en Microsoft Azure |
| **Versión de referencia del pod** | BIG-IP 21.0.0.3; verifique la versión instalada en su equipo |
| **Modalidad** | Práctica individual guiada: configuración por TMUI y comprobación por TMSH |

## Descripción general

En este laboratorio realizará una revisión operativa de su BIG-IP antes de una posible actualización. Identificará los datos de licencia y los módulos disponibles, consultará las ubicaciones de arranque, revisará el inventario de imágenes de software y **generará y descargará un respaldo UCS real**. Finalmente, realizará un cambio de configuración de bajo riesgo, comprobará su efecto y lo revertirá sin alterar la versión que está ejecutándose.

**Alcance:** no se reactiva la licencia, no se instala ninguna ISO, no se cambia el volumen de arranque y no se reinicia BIG-IP. Estas operaciones requieren una imagen compatible, verificación de elegibilidad y una ventana de mantenimiento. El objetivo práctico es dejar el equipo respaldado y listo para planificar esos cambios.

## Objetivos de aprendizaje

- [ ] Identificar **Licensed On**, **Service Check Date**, modalidad de licencia y módulos autorizados.
- [ ] Distinguir módulos **licenciados** de módulos **aprovisionados**.
- [ ] Identificar la versión instalada y el volumen de arranque activo.
- [ ] Reconocer dónde se importan y verifican imágenes de software.
- [ ] Crear un archivo UCS y conservar una copia fuera del BIG-IP.
- [ ] Ejecutar una reversión real y controlada de configuración y relacionarla con un plan de actualización y rollback.

## Prerrequisitos

### Conocimientos requeridos

| Área | Conocimiento |
|---|---|
| BIG-IP | Acceso por TMUI y comandos básicos de consulta en TMSH |
| Redes | Diferencia entre IP pública, Management IP y Self IP |
| Operación | Conceptos de licencia, respaldo, versión instalada y reinicio |

### Acceso y entorno

- Haber completado el Laboratorio 1 y disponer de un BIG-IP operativo.
- Acceder a TMUI directamente desde el navegador de **Windows personal** mediante la **IP pública de Management** asignada al pod.
- Disponer del **cliente Ubuntu** del pod (accesible por escritorio remoto), con terminal, Firefox y OpenSSH.
- Tener usuario administrador en BIG-IP y acceso a TMSH por SSH. **Al conectarse por SSH, la sesión ya presenta TMSH**; los comandos de BIG-IP de esta guía se escriben sin el prefijo `tmsh`.
- Disponer de espacio suficiente en el cliente Ubuntu para descargar el UCS.

## Entorno de laboratorio

### Topología y direccionamiento


## Diagrama 1. Acceso y administración de BIG-IP

```mermaid
flowchart LR
    PC["Windows personal<br/>PuTTY · Navegador · RDP"]
    INTERNET(("Internet"))
    PUBLIC["IP pública<br/>DNAT"]
    BIGIP["BIG-IP Management<br/>10.1.1.200"]
    UBUNTU["Ubuntu · eth0<br/>10.1.1.246"]

    PC --> INTERNET --> PUBLIC -->|"Administración de BIG-IP"| BIGIP
    PC -.->|"Sesión RDP a Ubuntu"| UBUNTU
    BIGIP ---|"Red Management · 10.1.1.0/24"| UBUNTU

    classDef user fill:#EAF2FB,stroke:#2766A3,color:#17395F,stroke-width:2px
    classDef access fill:#F2F4F8,stroke:#718096,color:#243043,stroke-width:2px
    classDef management fill:#F0EAF9,stroke:#8256A7,color:#3E2761,stroke-width:2px

    class PC,UBUNTU user
    class INTERNET,PUBLIC access
    class BIGIP management
```

## Diagrama 2. Tráfico de aplicaciones

```mermaid
flowchart LR
    UBUNTU["Ubuntu · eth1<br/>10.1.3.4"]
    BIGIP["F5 BIG-IP LTM<br/>External: 10.1.3.200<br/>Internal: 10.1.2.200"]
    WEB01["Web01<br/>10.1.2.4:80"]
    WEB02["Web02<br/>10.1.2.5:80"]

    UBUNTU -->|"VLAN External · 10.1.3.0/24"| BIGIP
    BIGIP -->|"VLAN Internal · 10.1.2.0/24"| WEB01
    BIGIP -->|"VLAN Internal · 10.1.2.0/24"| WEB02

    classDef client fill:#EAF2FB,stroke:#2766A3,color:#17395F,stroke-width:2px
    classDef bigip fill:#FCEBEA,stroke:#CB453E,color:#732820,stroke-width:2px
    classDef server fill:#EAF7ED,stroke:#35875A,color:#20563A,stroke-width:2px

    class UBUNTU client
    class BIGIP bigip
    class WEB01,WEB02 server
```

### Componentes de software

| Componente | Versión / configuración de referencia | Función |
|---|---|---|
| BIG-IP VE | TMOS 21.0.0.3 | Dispositivo administrado |
| Microsoft Azure | Pod asignado al estudiante | Infraestructura de las máquinas virtuales |
| Ubuntu Desktop / Linux | Versión instalada en el pod | Cliente de administración y almacenamiento del respaldo |
| OpenSSH | Instalado en Ubuntu | Conexión a TMSH y descarga del UCS cuando se admita SCP |
| Firefox | Instalado en Ubuntu | Acceso alternativo por Management IP privada |
| Navegador en Windows | Navegador disponible | Acceso principal por IP pública |
| PuTTY en Windows | Versión disponible | Acceso SSH público opcional |
| Imagen ISO BIG-IP | **No requerida para esta práctica** | Se explica su gestión sin instalar software |

### Verificación previa (2 minutos, incluida en el Paso 1)

1. Abra TMUI en Windows mediante `https://<IP_PUBLICA_BIGIP>`.
2. En Ubuntu, compruebe que la interfaz de gestión responde:

```bash
curl -sk -o /dev/null -w 'HTTP %{http_code}\n' https://10.1.1.200/tmui/login.jsp
```

**Resultado esperado:** `HTTP 200`. Si su pod no responde, avise al instructor antes de continuar.

## Instrucciones paso a paso

### Paso 1 — Examinar licencia y Service Check Date (5 minutos)

**Objetivo:** reconocer los campos que muestra TMUI y complementar con TMSH la información de licencia que no aparece en la pantalla.

1. Desde Windows, entre a TMUI mediante la IP pública de Management de su pod y abra **System > License > Summary**.
2. En la sección **General Properties**, identifique únicamente los campos que muestra esta pantalla:

   | Campo en TMUI | Valor observado |
   |---|---|
   | License Type | |
   | Licensed Date | |
   | Active Modules (identifique LTM y modalidad de Marketplace) | |
   | Optional Modules (si aparecen) | |

   **No busque `Service Check Date`, `Licensed Version` ni `Platform ID` en esta pantalla:** estos datos se consultarán desde TMSH. La pestaña **Module Allocation** presenta información distinta; no es necesaria para completar esta tabla.

3. Desde PuTTY en Windows o SSH desde Ubuntu, conecte con BIG-IP. La sesión abre directamente en **TMSH**. Ejecute los comandos siguientes **sin agregar `tmsh` delante**:

   ```text
   show sys license
   show sys version
   show sys clock
   ```

4. Consulte la salida de los comandos y complete esta segunda tabla:

   | Campo consultado en TMSH | Valor observado |
   |---|---|
   | Licensed Version (`show sys license`) | |
   | Licensed On (`show sys license`) | |
   | Service Check Date (`show sys license`) | |
   | Platform ID (`show sys license`) | |
   | Versión realmente instalada (`show sys version`) | |
   | Fecha y hora actuales (`show sys clock`) | |

5. Compare **Licensed Date** (TMUI) con **Licensed On** (TMSH). En el pod de referencia, ambos muestran **18 de octubre de 2017**. Compruebe que **Service Check Date** corresponde a otro dato: **5 de octubre de 2017** en el pod de referencia, aunque el reloj del dispositivo indique 2026.

**Interpretación:** `Licensed Date` / `Licensed On` es la fecha histórica registrada en la licencia. `Service Check Date` se relaciona con la elegibilidad de determinadas actualizaciones de software; **no es por sí misma una fecha de vencimiento**. `show sys clock` indica la fecha actual. `Licensed Version` tampoco es necesariamente la versión TMOS que está ejecutándose.

**Resultado esperado:** se identifican los campos reales de TMUI y TMSH y se explica por qué las fechas de licencia pueden ser antiguas sin que esto pruebe que la licencia de Marketplace esté vencida.

> **Seguridad:** no copie ni publique la Registration Key completa en las evidencias.

### Paso 2 — Reconocer las opciones de reactivación (3 minutos)

**Objetivo:** localizar el procedimiento de reactivación sin interrumpir el pod.

1. En **System > License**, examine si existe la opción **Re-activate**.
2. Identifique los métodos disponibles en la interfaz: automático (requiere comunicación con servicios de licenciamiento) y manual (intercambio de datos de activación).
3. Responda: ¿qué verificaría antes de reactivar una licencia en un ambiente productivo? Considere modalidad de licencia, elegibilidad de software, conectividad y ventana de mantenimiento.

**Resultado esperado:** reconoce el procedimiento y sus requisitos. **No seleccione una opción que inicie la reactivación ni modifique la licencia.**

### Paso 3 — Revisar módulos aprovisionados y recursos (4 minutos)

**Objetivo:** diferenciar capacidad licenciada y servicios realmente habilitados.

1. En TMUI, abra **System > Resource Provisioning**.
2. Identifique el nivel del módulo **LTM** y observe si hay otros módulos habilitados.
3. Desde TMSH ejecute:

```text
list sys provision
show sys provision
```

4. Complete:

| Módulo | ¿Figura en la licencia? | Nivel aprovisionado |
|---|---|---|
| LTM | | |
| Otro módulo visible (si existe) | | |

**Resultado esperado:** identifica LTM y distingue `none`, `minimum`, `nominal` y otros niveles disponibles en la instalación. **No cambie ningún nivel de aprovisionamiento**, ya que podría reiniciar servicios.

### Paso 4 — Identificar boot locations (5 minutos)

**Objetivo:** localizar el volumen activo y evaluar si existe un volumen alternativo para una actualización futura.

1. En TMUI, abra **System > Software Management > Boot Locations**.
2. Registre el volumen activo y cualquier otro volumen disponible.
3. Desde TMSH ejecute:

```text
show sys software status
```

4. Complete solamente las filas que aparezcan realmente en su equipo:

| Volumen observado | Versión | ¿Activo? | Estado |
|---|---|---|---|
| | | | |
| | | | |

5. Determine cuál es el volumen que **no debe sobrescribirse** durante una actualización: el que aparece como activo.

**Resultado esperado:** puede distinguir `Active` de `complete` y reconoce que no deben suponerse nombres fijos como `HD1.1` o `HD1.2` sin consultar la instalación.

**No pulse Activate ni reinicie el equipo.**

### Paso 5 — Revisar imágenes de software e integridad (4 minutos)

**Objetivo:** reconocer el proceso de preparación de una ISO sin transferir archivos grandes.

1. En TMUI, abra **System > Software Management > Image List**.
2. Observe las imágenes existentes. No importe ninguna imagen.
3. Desde TMSH consulte:

```text
list sys software image
```

4. Si existen imágenes, anote el nombre, versión y compilación de una de ellas. Si la lista está vacía, registre **«sin imágenes importadas»**.
5. Responda: ¿por qué se debe comparar el hash publicado por F5 con el hash de una ISO antes de instalarla?

**Resultado esperado:** distingue **imagen ISO importada**, **software instalado en un volumen** y **volumen activo**. Una imagen en Image List no significa que el sistema la esté ejecutando.

> **Nota:** la transferencia de ISO, el checksum real y la instalación no forman parte de esta sesión de 35 minutos. Su duración depende del tamaño del archivo, el almacenamiento y el soporte de actualización de la licencia.

### Paso 6 — Crear y descargar un respaldo UCS (8 minutos)

**Objetivo:** generar un respaldo real de configuración y guardar una copia fuera de BIG-IP.

1. Desde TMUI, abra **System > Archives**.
2. Seleccione **Create**.
3. Asigne el nombre `lab02-preupgrade.ucs` y conserve las demás opciones de respaldo conforme a la configuración de su pod. Confirme la creación.
4. En la lista **Archives**, localice el archivo y utilice la opción de **Download** para guardarlo en el equipo desde el que está navegando. Si trabaja desde Windows, guárdelo en una carpeta local del curso.
5. Desde TMSH verifique:

```text
list sys ucs
```

6. Compruebe que el archivo descargado existe y tiene un tamaño distinto de cero. **No lo restaure** durante el laboratorio.

**Resultado esperado:** existe `lab02-preupgrade.ucs` en BIG-IP y una copia fuera del equipo.

**Consideración de seguridad:** un UCS puede incluir contraseñas, claves y otros datos sensibles. No lo suba a repositorios públicos ni lo comparta con otros estudiantes.

**Si la creación o descarga tarda más de lo previsto:** conserve el respaldo local de BIG-IP, anote el paso pendiente y continúe con el Paso 7. No interrumpa servicios para terminarlo.

### Paso 7 — Simular un cambio y practicar su reversión (4 minutos)

**Objetivo:** realizar un cambio administrativo real, comprobarlo y recuperar el estado original. Este ejercicio reproduce, a pequeña escala, las tres fases de un procedimiento de actualización: **línea base → cambio → validación y reversión**. No simula un cambio de versión ni sustituye el rollback de software mediante un volumen de arranque anterior.

**Escenario empresarial:** antes de una actualización, el equipo de operaciones necesita comprobar que sabe identificar una configuración original y devolverla a ese estado si una intervención no cumple los criterios de aceptación.

#### A. Registrar el estado previo (1 minuto)

1. Mantenga abierta la sesión administrativa mediante la **Management IP `10.1.1.200`**. **No utilice la Self IP externa como único acceso de recuperación.**
2. En TMUI abra **Network > Self IPs > External-IP** y observe la configuración actual. No cambie dirección IP, VLAN, Traffic Group ni Port Lockdown.
3. En TMSH, ejecute:

   ```text
   list net self External-IP
   ```

4. Anote el valor **original** de `description`, si aparece. Si no existe una descripción, registre **sin descripción**. Verifique además que `address` es `10.1.3.200/24` y anote el modo `allow-service`.

#### B. Ejecutar y verificar un cambio controlado (1 minuto)

5. Desde TMSH, cambie **únicamente la descripción** de la Self IP externa:

   ```text
   modify net self External-IP description "LAB02-CAMBIO-TEMPORAL"
   list net self External-IP
   ```

6. Compruebe que aparece `LAB02-CAMBIO-TEMPORAL` y que **la dirección `10.1.3.200/24`, la VLAN `External` y Port Lockdown siguen iguales**. Este cambio no debería interrumpir la conectividad.

#### C. Practicar la reversión (1 minuto)

7. Restaure la descripción que anotó en el apartado A:

   - **Si originalmente no tenía descripción:**

     ```text
     modify net self External-IP description ""
     ```

   - **Si tenía una descripción:** sustituya el texto de ejemplo por el valor original exacto:

     ```text
     modify net self External-IP description "DESCRIPCION_ORIGINAL"
     ```

8. Verifique la recuperación:

   ```text
   list net self External-IP
   ```

   El valor de `description` debe coincidir con el registrado en el apartado A. **No restaure el UCS para deshacer este cambio menor**; la reversión directa es más rápida y evita sobrescribir otras configuraciones del dispositivo.

#### D. Comprobar que el servicio sigue disponible (1 minuto)

9. Desde Ubuntu, ejecute:

   ```bash
   curl -sk -o /dev/null -w 'Management HTTPS: %{http_code}\n' https://10.1.1.200/tmui/login.jsp
   ```

   **Resultado esperado:** `Management HTTPS: 200` (o una respuesta HTTP de autenticación/redirección válida, según el estado de la sesión).

10. Complete esta tabla de evidencia:

   | Comprobación | Resultado esperado | Resultado obtenido |
   |---|---|---|
   | Descripción después del cambio | `LAB02-CAMBIO-TEMPORAL` | |
   | Descripción después de la reversión | Igual al valor original | |
   | Dirección de la Self IP | `10.1.3.200/24` sin cambios | |
   | Port Lockdown | Igual al valor original | |
   | Acceso HTTPS a Management | Responde | |

**Pregunta de análisis:** ¿por qué no utilizamos `load sys ucs` para recuperar una simple descripción? Porque restaurar un UCS puede sustituir gran parte de la configuración y afectar servicios; aquí basta con deshacer el cambio puntual.

**Relación con una actualización real:** si una versión nueva falla después de activarla, la estrategia de recuperación puede incluir volver a arrancar desde el volumen anterior, siempre que siga íntegro y arrancable. **Esa acción NO se ejecuta en este laboratorio.** El respaldo UCS del Paso 6 constituye una protección adicional, pero no reemplaza un volumen de arranque sano.

**Resultado esperado:** el estudiante realizó un cambio real, verificó su efecto, lo revirtió y comprobó que conserva el acceso de administración.

## Validación y pruebas (2 minutos)

Marque los resultados obtenidos:

- [ ] Se identificaron **Licensed On** y **Service Check Date** sin confundirlos con la fecha actual.
- [ ] Se confirmó que LTM está licenciado y se revisó su aprovisionamiento.
- [ ] Se identificó el volumen activo.
- [ ] Se revisó Image List sin instalar ninguna versión.
- [ ] Se creó `lab02-preupgrade.ucs` y se conservó una copia fuera de BIG-IP (o se documentó la descarga pendiente).
- [ ] Se ejecutó y verificó un cambio temporal en la descripción de `External-IP`.
- [ ] Se revirtió el cambio y se comprobó que el estado original y el acceso administrativo se conservaron.
- [ ] El BIG-IP continúa operativo en su versión inicial.

Desde TMSH puede comprobar el estado sin modificarlo:

```text
show sys version
show sys software status
list sys provision ltm
```

## Solución de problemas

### Problema 1 — La opción de descarga del UCS no está disponible

Confirme que el archivo figure en **System > Archives**, que el usuario tiene permisos administrativos y que el navegador no haya bloqueado la descarga. No deshabilite controles de seguridad del navegador ni cambie permisos del sistema sin autorización. Puede utilizar la descarga desde el navegador Windows personal si ese acceso está habilitado.

### Problema 2 — No aparece un segundo volumen de arranque

Es una condición posible: el inventario depende de la imagen y configuración del BIG-IP. Registre los volúmenes existentes y **no cree ni elimine volúmenes durante esta práctica**. Una actualización real necesitará revisar espacio y estrategia de instalación antes de proceder.

### Problema 3 — La pantalla Image List está vacía

No es un error. Significa que no hay imágenes ISO disponibles en el repositorio de software local. Registre el resultado; la actividad es de inspección.

### Problema 4 — La licencia muestra fechas antiguas

No interprete `Licensed On` ni `Service Check Date` como si fueran la fecha del sistema o la fecha de vencimiento de una suscripción horaria de Azure. Documente modalidad, módulos y versión instalada. La posibilidad de actualizar a una versión específica requiere una validación independiente.

### Problema 5 — BIG-IP deja de responder

No reinicie el pod ni modifique el aprovisionamiento. Utilice el acceso alternativo de administración configurado durante el Laboratorio 1 y comunique el incidente al instructor.

## Limpieza

**No elimine el archivo `lab02-preupgrade.ucs` de BIG-IP ni la copia descargada.** Puede necesitarlo en ejercicios posteriores. No hay cambios de versión, de volumen de arranque ni de licenciamiento que revertir.

## Resumen

En este laboratorio identificó las características de licencia, aprovisionamiento y software del BIG-IP y realizó una operación real de administración del ciclo de vida: **crear y conservar un respaldo UCS**. También reconoció las boot locations, distinguió las imágenes importadas de las versiones instaladas y documentó cómo preparar una actualización y una posible recuperación sin arriesgar la disponibilidad del pod.

### Relación con los objetivos de certificación

| Área | Competencia practicada |
|---|---|
| Licenciamiento | Interpretación de datos de licencia y Service Check Date |
| Administración de software | Inventario de boot locations e imágenes |
| Operación y continuidad | Respaldo UCS, preparación y planificación de rollback |
| Verificación | Consulta de estado mediante TMUI y TMSH |

### Recursos adicionales

- [F5 BIG-IP System Essentials — Software Management](https://techdocs.f5.com/en-us/bigip-21-1-0/big-ip-system-essentials/software-management.html)
- [F5 BIG-IP 21.1 — Consideraciones para instalar software](https://techdocs.f5.com/en-us/bigip-21-1-0/big-ip-release-notes/big-ip-install.html)
- [F5 TMSH — sys ucs](https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/sys/sys_ucs.html)
- [F5 TMSH — sys software image](https://clouddocs.f5.com/cli/tmsh-reference/latest/modules/sys/sys_software_image.html)
