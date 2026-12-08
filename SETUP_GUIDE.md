# Setup Guide General

![Imagen 1](images/setup_guide/imagen01.png)

**BIG IP Administrator**

**[BIG-IP-ADMIN]**

[https://github.com/Netec-Mx/BIG-IP-ADMIN](https://github.com/Netec-Mx/BIG-IP-ADMIN)

Despliegue en Microsoft Azure · Topología real para los laboratorios 1–9

Versión 2.0  \|  17 de noviembre de 2026  \|  Documento de operación para instructor

Repositorio de referencia: https://github.com/Netec-Mx/BIG-IP-ADMIN

## Propósito y criterio de entrega

Construir y verificar, desde cero, cuatro máquinas virtuales de Azure y la red común para que los participantes inicien el Laboratorio 1 sin instalar infraestructura adicional durante las clases. La configuración inicial deja BIG-IP licenciado, sus interfaces y Self IP listas, Ubuntu accesible por RDP y dos servidores HTTP operativos. No se crean Virtual Servers, pools, monitores ni perfiles de las prácticas antes del Lab 1.  *El anexo operativo A–I al final del documento proporciona los pasos de portal, validaciones y correcciones necesarios para un despliegue autónomo.*

**ALCANCE**  Una sola instancia BIG-IP (sin segundo equipo HA). Las actividades de HA del curso se trabajan como análisis; la guía no aprovisiona un par. El setup no aplica errores intencionales ni ejecuta ejercicios de los Labs 1–9.

## 0. Decisiones importantes antes de comenzar

- La versión BIG-IP 21.0.0.3.Confirmar disponibilidad de la imagen y licenciamiento del plan elegido en Azure Marketplace.

- En Azure, el gateway de cada subred /24 es la dirección .1 reservada por la plataforma. Las direcciones .0, .1, .2, .3 y .255 no se pueden asignar a las VM. Web01 .4 y Web02 .5 sí son direcciones asignables.

- No se habilita acceso SSH a Web01/Web02 para participantes: el instructor puede preparar ambos sistemas mediante consola Azure o Run Command. El alumno prueba los servicios por HTTP a través de BIG-IP.

## 1. Inventario de recursos y diagrama lógico

![Imagen 2](images/setup_guide/imagen02.png)

*Figura 1. Rutas separadas de administración y tráfico de aplicación.*

| Elemento | Interfaz o función | Dirección privada / puerto | Azure subnet |
|---|---|---|---|
| BIG-IP VE | Management (NIC principal) | 10.1.1.200/24 | snet-management |
| BIG-IP VE | External / 1.1 | 10.1.3.200/24 (principal)<br>10.1.3.201/24 (secundaria, Lab 9) | snet-external |
| BIG-IP VE | Internal / 1.2 | 10.1.2.200/24 | snet-internal |
| Ubuntu Desktop | eth0 · RDP y SSH administrativo | 10.1.1.246/24 | snet-management |
| Ubuntu Desktop | eth1 · cliente de aplicaciones | 10.1.3.4/24 | snet-external |
| Web01 | HTTP backend | 10.1.2.4:80 | snet-internal |
| Web02 | HTTP backend | 10.1.2.5:80 | snet-internal |

Relaciones: Windows → [RDP restringido] → Ubuntu eth0 → Ubuntu eth1 → [VIP BIG-IP 10.1.3.200:puerto] → BIG-IP Internal 10.1.2.200 → Web01 / Web02. Windows → [SSH/HTTPS restringidos] → BIG-IP Management 10.1.1.200. Las interfaces Management, External e Internal pertenecen al mismo BIG-IP.

DISEÑO DE VIP  Los laboratorios 1–8 y la mayoría de las actividades del Lab 9 utilizan 10.1.3.200 con puertos distintos (8080, 8081, 8082, 8083, 8443, etc.). El Lab 9 Etapa 3 utiliza 10.1.3.201 como dirección adicional reservada para comparar un VS específico (8087) con un wildcard (todos los puertos). Azure debe tener esta IP como configuración privada secundaria de la NIC External y TMOS debe tener su Self IP correspondiente; no se debe crear wildcard en 10.1.3.200 porque interceptaría servicios previos.

## 2. Prerrequisitos y tamaños de VM

| VM | Tamaño de referencia | NIC | Imagen / disco |
|---|---|---|---|
| BIG-IP | Standard_D8s_v5: 8 vCPU / 32 GiB | 3 | F5 BIG-IP VE Azure admitida, licencia válida |
| Ubuntu Desktop | D2s_v5: 2 vCPU / 8 GiB | 2 | Ubuntu Server 22.04 LTS + escritorio, disco ≥ 64 GiB |
| Web01 | B2s o D2s_v5 (según cuota) | 1 | Ubuntu Server 22.04 LTS, ≥ 30 GiB |
| Web02 | B2s o D2s_v5 (según cuota) | 1 | Ubuntu Server 22.04 LTS, ≥ 30 GiB |

**NO USAR D4S_V5 PARA BIG-IP**  Según la tabla actual de Microsoft, Standard_D4s_v5 permite como máximo DOS NIC; este laboratorio exige TRES. Standard_D8s_v5 permite cuatro, aunque se usarán tres. Verificar que el plan F5 seleccionado admita el tamaño, que haya cuota regional y que el costo resulte aceptable.

- Acceso a una suscripción Azure, permisos para crear Resource Group, VNet, NIC, NSG, direcciones IP públicas y VM, así como cuota de vCPU.

- Cuenta MyF5, oferta Marketplace o licencia BYOL compatible con BIG-IP VE y módulo LTM. Nunca almacenar claves de registro en el repositorio.

- Dirección IPv4 pública del instructor (ejemplo: X.X.X.X/32) para las reglas NSG de administración. No sustituir por Any o 0.0.0.0/0.

- Una llave SSH autorizada y contraseña robusta o método aprobado para acceder a VM. Registrar la pareja de llaves de manera segura.

- Si la oferta Marketplace despliega una imagen/edición distinta, registrar versión y edición reales y comprobar los módulos disponibles.

## 3. Crear el Resource Group y VNet desde Azure Portal

**1.** Iniciar sesión en https://portal.azure.com. Buscar Resource groups → Create; elegir la suscripción y crear rg-f5-bigip-labs en la región definida para todas las VM (por ejemplo East US, sujeto a disponibilidad).

**2.** Buscar Virtual networks → Create. Nombre vnet-f5-labs, mismo Resource Group y región. En IP addresses definir Address space 10.1.0.0/16.

**3.** Crear exactamente las tres subnets: snet-management 10.1.1.0/24, snet-external 10.1.3.0/24 y snet-internal 10.1.2.0/24. Guardar y comprobar que no se solapan.

**4.** Mantener las opciones de gateway/NAT/Route Table por defecto para la maqueta. No agregar un UDR 0.0.0.0/0 hacia BIG-IP: BIG-IP no será router de salida general de los servidores.

**5.** Confirmar que las tres subnets están en la misma VNet y región. Anotar los Resource IDs solo para inventario administrativo.

**COMPROBACIÓN**  En Virtual networks → vnet-f5-labs → Subnets deben aparecer exactamente los tres prefijos. Azure ofrece rutas de sistema entre subredes de la misma VNet; no hace falta una Route Table adicional para la topología de los laboratorios.

### 3.1. Habilitar salida a Internet para instalar paquetes (Azure 2026)

Desde 2026, las subredes nuevas pueden ser privadas por defecto: no se debe asumir que Web01 y Web02 tienen salida a Internet solo por estar en una VNet. Esto afecta apt update, instalación de Apache, escritorio de Ubuntu, activación y actualizaciones. Antes de crear las VM, decidir y documentar el método de egreso.

**1.** En el portal crear una Public IP Standard Static llamada pip-f5-egress, sin asociarla a VM. Crear un recurso NAT Gateway llamado nat-f5-setup en el mismo Resource Group y región.

**2.** En NAT Gateway → Outbound IP, asociar pip-f5-egress. En Subnets, seleccionar snet-management y snet-internal de vnet-f5-labs; ambas subnets pueden compartir el mismo NAT Gateway.

**3.** Mantener las reglas Outbound de NSG permitiendo TCP 80 y 443 a los repositorios/servicios autorizados, así como DNS si se usa un resolvedor accesible. Comprobar desde Ubuntu o Run Command el acceso a repositorios antes de instalar paquetes.

**4.** Finalizado el aprovisionamiento, decidir si mantener NAT Gateway (tiene costo) o retirarlo si no se requieren actualizaciones/activación posteriores. Si se retira, registrar que apt, MyF5 e iHealth necesitarán un mecanismo de salida alternativo.

**ALTERNATIVA**  Si ya existe un NAT Gateway, Azure Firewall, repositorio interno o salida corporativa aprobada, utilizarlo en vez de desplegar otro recurso. No recurrir a PIP públicas en Web01 y Web02 solo para instalar paquetes.

## 4. Crear NSG: reglas exactas y exposición mínima

![Imagen 3](images/setup_guide/imagen03.png)

*Figura 2. Flujo de reglas NSG por origen y destino.*

Crear NSG separados en Network security groups → Create, mismo Resource Group/región. Asociarlos a subnets O a NIC (recomendado en este procedimiento: a subnets). Evitar duplicar NSG en ambos niveles salvo que las dos políticas permitan expresamente el mismo flujo.

| NSG | Subnet | Regla de entrada permitida | Origen |
|---|---|---|---|
| nsg-f5-management | snet-management | TCP 22, 443 → 10.1.1.200 | IP pública del instructor /32 |
| nsg-f5-management | snet-management | TCP 3389 → 10.1.1.246 | IP pública del instructor /32 |
| nsg-f5-management | snet-management | TCP 22, 443 → 10.1.1.200 | 10.1.1.246/32 (Ubuntu) |
| nsg-f5-external | snet-external | TCP 8080–8090, 8443–8445 → 10.1.3.200 y 10.1.3.201 | 10.1.3.4/32 |
| nsg-f5-internal | snet-internal | TCP 80 → 10.1.2.4 y 10.1.2.5 | 10.1.2.200/32 |
| nsg-f5-internal | snet-internal | TCP 443 (opcional, solo backend HTTPS) | 10.1.2.200/32 |

**1.** Entrar en nsg-f5-management → Inbound security rules → Add. Para cada regla definir Source = IP Addresses, Source IP (publica/32 o IP privada indicada), Destination = IP Addresses, Destination IP, Service/Protocol TCP, Destination port y Action Allow. Dar prioridades diferentes (100, 110, 120).

2. En nsg-f5-external permitir desde Ubuntu 10.1.3.4/32 los puertos de prácticas hacia 10.1.3.200 y, para Lab 9 Etapa 3, los puertos 8087 y 8088 hacia 10.1.3.201. Verificar también la regla de salida y los Effective security rules. No abrir un rango de puertos a Internet.

**3.** Crear en nsg-f5-internal los permisos HTTP de los backends con prioridad 100; el puerto 443 es condicional y NO es requisito de los Labs 1–9 actuales.

**4.** Ir a Virtual network → vnet-f5-labs → Subnets; seleccionar cada subnet, asociar el NSG con nombre correspondiente y guardar.

**5.** Verificar que no hay reglas explícitas Allow SSH/RDP/HTTPS con Source Any hacia direcciones públicas. Azure tiene reglas predeterminadas AllowVNetInBound y DenyAllInBound; comprobar Effective security rules cuando haya dudas.

**SEGURIDAD**  Si las IP públicas se asocian a las NIC de Management, el NSG se evalúa sobre el destino privado tras la traducción de Azure. Los backends no necesitan IP pública. En uso profesional se recomienda VPN/Bastion/jump host en lugar de exposición directa de Management; para el laboratorio cualquier publicación debe limitarse al /32 del instructor.

## 5. Crear NIC de BIG-IP y sus direcciones IP privadas

![Imagen 4](images/setup_guide/imagen04.png)

*Figura 3. Correspondencia entre NIC de Azure e interfaces de TMOS.*

**1.** En Network interfaces → Create, crear nic-bigip-mgmt en vnet-f5-labs/snet-management con Private IP = Static 10.1.1.200. Esta será la NIC principal de la VM. Crear Public IP Standard Static pip-f5-mgmt y asociarla solo si se requiere acceso remoto restringido.

2. Crear nic-bigip-external en snet-external con IP privada principal estática 10.1.3.200. En la NIC, entrar a Settings → IP configurations → Add, crear ipconfig-lab09-secondary como IP privada secundaria Static 10.1.3.201 (misma snet-external, sin IP pública). Esta IP debe estar asignada a la NIC de BIG-IP, no a Ubuntu ni a una nueva NIC. Reservarla exclusivamente para la Etapa 3 del Lab 9 (specific/wildcard VS).

**3.** Crear nic-bigip-internal, subnet snet-internal, Private IP = Static 10.1.2.200. Sin Public IP.

**4.** En la configuración de cada NIC BIG-IP: IP configurations → IP forwarding → Enabled. Se utiliza una NVA; habilitar forwarding en NIC de datos y verificar el estado. No habilitar forwarding en las NIC de Ubuntu o los backends.

5. Verificar las configuraciones de Azure: NIC Management 10.1.1.200; NIC External con dos configuraciones IP (10.1.3.200 principal y 10.1.3.201 secundaria); NIC Internal 10.1.2.200. Registrar MAC, NIC, subnet y nombre de cada ipconfig. La secundaria no agrega una cuarta NIC.

**ORDEN DE NIC**  La documentación F5 exige mapear las vNIC de Azure a Management, interface 1.1 y 1.2. NO asumirlo únicamente por nombres: después del primer arranque comprobar el mapeo por MAC desde Azure y TMOS.

## 6. Desplegar BIG-IP VE con tres NIC

**1.** Azure Marketplace → buscar F5 BIG-IP Virtual Edition. Seleccionar la oferta BYOL o PAYG autorizada por la organización, verificar requisitos y aceptación de términos. Evitar asumir que un SKU o build de ejemplos antiguos sigue disponible.

**2.** Crear vm-bigip-1 en rg-f5-bigip-labs, región de la VNet, tamaño con mínimo 3 NIC soportadas; referencia Standard_D8s_v5. Seleccionar autenticación admitida por la oferta y disco del tamaño predeterminado del fabricante (no reducirlo).  Importante: Azure Portal no permite seleccionar las tres NIC precreadas al crear una VM nueva; la ruta operativa es crearla con una NIC principal y agregar las secundarias tras Deallocate, como se detalla en el Anexo A.

**3.** Seleccionar nic-bigip-mgmt como NIC primaria durante el despliegue. Si Portal solo admite una NIC inicial, terminar la creación, DETENER (deallocate) la VM y, en VM → Networking → Network interface → Attach network interface, adjuntar nic-bigip-external y nic-bigip-internal en ese orden.

**4.** Iniciar la VM, esperar el arranque de servicios BIG-IP y abrir Serial Console/Boot diagnostics en caso de problemas. No continuar hasta comprobar el mapeo mgmt / 1.1 / 1.2.

**5.** Abrir https://<IP-publica-Management> desde el equipo instructor (solo si se asignó PIP y NSG restringe su acceso). Completar las tareas iniciales: contraseña de admin, hostname BIGIP-1, licencia vigente, LTM provisionado. Usar SSH para validar en TMSH.

6. En TMUI, Network → VLANs → Create, crear external en 1.1 (untagged) e internal en 1.2 (untagged), si faltan. En Network → Self IPs → Create, configurar self_external (10.1.3.200/24, VLAN external), self_lab09_secondary (10.1.3.201/24, VLAN external) y self_internal (10.1.2.200/24, VLAN internal). Asignar traffic-group-local-only y aplicar Port Lockdown según política del curso; la Self IP secundaria NO debe dar acceso de administración. La IP adicional debe coincidir con la ipconfig secundaria de Azure.

**7.** Para Port Lockdown, usar el nivel aprobado por el curso y confirmar conectividad. La funcionalidad de laboratorio exige acceso a los Virtual Servers por sus puertos, no que la Self IP acepte administración por External.

**8.** Guardar en TMUI con Save Config o mediante save sys config desde TMSH. No crear pools, nodes, Virtual Servers o perfiles personalizados todavía.

```text
show sys version
show sys license
list sys provision
show net interface
list net vlan
list net self
list sys management-ip
list sys management-route
save sys config
```

Resultado esperado: Management 10.1.1.200; Self IP External principal 10.1.3.200/24; Self IP External secundaria 10.1.3.201/24 (Lab 9); Self IP Internal 10.1.2.200/24. Las interfaces 1.1 y 1.2 están up, la licencia funciona y LTM está provisionado. En TMSH, list net self debe mostrar ambas Self IP External. El usuario adminazure entra directamente en TMSH: NO anteponer «tmsh» a los comandos.

### Verificación adicional de la IP del Lab 9 (realizar antes del Lab 1)

En Azure: nic-bigip-external → IP configurations debe mostrar ipconfig1 = 10.1.3.200 y ipconfig-lab09-secondary = 10.1.3.201; ambas Static y en snet-external. No asignar IP pública a ninguna de ellas.

```text
list net self self_external
list net self self_lab09_secondary
show net interface 1.1
```

Desde Ubuntu, ip route get 10.1.3.201 debe indicar su interfaz External (10.1.3.4). Una prueba TCP/HTTP contra 10.1.3.201:8087 NO tiene por qué funcionar antes del Lab 9, porque todavía no existe ese Virtual Server; no confundir ausencia del servicio con falta de red. En el Lab 9, verificar la disponibilidad cuando los VS estén creados.

![Imagen 5](images/setup_guide/imagen05.png)

*Figura adicional. 10.1.3.201 pertenece a la misma NIC External y se reserva para el wildcard del Laboratorio 9.*

## 7. Crear Ubuntu de administración y pruebas (dos NIC)

**1.** Crear nic-ubuntu-mgmt con IP estática 10.1.1.246/24 en snet-management y nic-ubuntu-external con IP estática 10.1.3.4/24 en snet-external. Asignar PIP Standard Static pip-ubuntu-rdp únicamente a nic-ubuntu-mgmt para la sesión RDP del instructor/participante si no hay VPN.

**2.** Crear vm-ubuntu-client con Ubuntu Server 22.04 LTS x64, tamaño de referencia D2s_v5, disco 64 GiB, ssh-key/password autorizada y NIC primaria nic-ubuntu-mgmt.

**3.** Detener (deallocate), adjuntar nic-ubuntu-external como secundaria, iniciar. Verificar desde consola Azure/SSH que ambas interfaces tienen las IP esperadas. DHCP en el invitado suele recibir las direcciones estáticas que Azure asignó a las NIC.

**4.** Preparar escritorio y xrdp utilizando SSH o Azure Run Command. Instalar herramientas de prueba desde los repositorios Ubuntu, sin instalar “ab” si no se utilizará.

**5.** Desde Windows, conectar mediante RDP a la IP pública de Ubuntu (TCP/3389 restringido en NSG). Abrir Firefox. Comprobar acceso por navegador a https://10.1.1.200 dentro del escritorio Ubuntu.

```text
# En Ubuntu Server, con usuario sudo
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y \
  xubuntu-desktop xrdp firefox curl openssh-client \
  openssl tcpdump netcat-openbsd dnsutils iproute2
sudo systemctl enable --now xrdp
sudo adduser xrdp ssl-cert
# Ejecutar como el usuario con el que se iniciara la sesion RDP:
echo xfce4-session > ~/.xsession
sudo systemctl restart xrdp
ip -br addr
ip route
curl --noproxy '*' -k -I https://10.1.1.200/
```

**RED LINUX**  No imponer eth0/eth1 si Ubuntu muestra nombres ens*. Registrar la correspondencia real por IP y MAC. En Azure, la VM secundaria puede requerir configurar netplan; si ya recibe 10.1.3.4 por DHCP, no añadir un YAML que duplique la configuración. La ruta default suele salir por Management; 10.1.3.0/24 debe aparecer como ruta conectada por la interfaz External. Utilizar “netplan try” desde consola antes de cambios persistentes.

## 8. Crear Web01 y Web02 en Azure

**1.** Crear nic-web01 en snet-internal con 10.1.2.4 Static; crear nic-web02 con 10.1.2.5 Static. Sin Public IP.

**2.** Crear vm-web01 y vm-web02 con Ubuntu Server 22.04 LTS x64, tamaño de referencia B2s/D2s_v5, disco ≥30 GiB y sus respectivas NIC. Habilitar Boot diagnostics y Azure VM Run Command para aprovisionamiento sin SSH del participante.

**3.** En Azure Portal → Virtual machines → vm-web01 → Run command → RunShellScript, instalar Apache y publicar una portada identificable. Repetir en vm-web02 con su propio identificador.

**4.** Mantener Apache escuchando HTTP/80 en ambas VM. No activar redirección HTTP→HTTPS ni autenticación en la ruta /. El monitor HTTP requiere que la raíz responda de forma consistente.

**5.** Conservar las VM sin IP pública y sin acceso SSH abierto para participantes. Registrar el estado systemctl y la versión real instalada.

```text
# Web01: ejecutar en Run Command de vm-web01
sudo apt update && sudo apt install -y apache2 curl
printf '<h1>WEB01</h1>\n<p>10.1.2.4</p>\n' | sudo tee /var/www/html/index.html
sudo systemctl enable --now apache2
sudo apache2ctl configtest
curl -sS -i http://127.0.0.1/ | head -n 12

# Web02: ejecutar en Run Command de vm-web02
sudo apt update && sudo apt install -y apache2 curl
printf '<h1>WEB02</h1>\n<p>10.1.2.5</p>\n' | sudo tee /var/www/html/index.html
sudo systemctl enable --now apache2
sudo apache2ctl configtest
curl -sS -i http://127.0.0.1/ | head -n 12
```

Resultado esperado en cada VM: “Syntax OK”, servicio active, respuesta HTTP 200 y texto WEB01 o WEB02 según corresponda. No suponer que los backends son accesibles directamente desde Ubuntu: están en la subnet Internal; BIG-IP puede verificarlos desde su interfaz Internal.

## 9. Conectividad de extremo a extremo: Azure → BIG-IP → Web

![Imagen 6](images/setup_guide/imagen06.png)

*Figura 4. Secuencia de comprobaciones antes de iniciar el Laboratorio 1.*

### 9.1. Validación desde Ubuntu (antes del Lab 1)

```text
ip -br address
ip route
ping -c 2 10.1.1.200
ping -c 2 10.1.3.200
curl --noproxy '*' -k -I https://10.1.1.200/
# Este puerto aun NO tiene un Virtual Server antes del Lab 1:
curl --noproxy '*' --max-time 3 http://10.1.3.200:8080/
```

Esperado: IP Management 10.1.1.246, External 10.1.3.4, rutas conectadas, TMUI accesible y conectividad de datos hacia 10.1.3.200. La última solicitud puede fallar; es correcto si todavía no se construyó el VS del laboratorio. No crear VS artificialmente para “pasar” esta prueba.

### 9.2. Validación desde BIG-IP TMSH y Bash

```text
# En TMSH BIG-IP
show net interface 1.1
show net interface 1.2
list net vlan
list net self
list ltm virtual
list ltm pool

# Acceso temporal a Bash, si el rol lo permite:
run util bash
curl --noproxy '*' -sS http://10.1.2.4/
curl --noproxy '*' -sS http://10.1.2.5/
exit
```

Esperado: ambas interfaces up, VLAN y Self IP correctas, Web01 y Web02 HTTP 200 y contenido diferente. “list ltm virtual” y “list ltm pool” sin objetos de ejercicios en la base limpia. Si curl no llega al backend, revisar NIC Internal 10.1.2.200, NSG, Apache y política de rutas.

## 10. Configuraciones de Azure que suelen bloquear las prácticas

| Síntoma observado | Causa probable | Comprobación y corrección |
|---|---|---|
| TMUI público inaccesible | PIP/NSG Management/servicio httpd | Validar PIP asociada a nic-bigip-mgmt; origen público /32; TCP443; acceso por Ubuntu a 10.1.1.200. |
| Ubuntu RDP no conecta | xrdp sin iniciar o TCP3389 bloqueado | systemctl status xrdp, NSG Management a 10.1.1.246 desde /32, PIP de Ubuntu. |
| Ubuntu no llega a 10.1.3.200 | NIC secundaria no configurada o NSG External | ip -br a e ip route; comprobar 10.1.3.4 y regla externa. |
| BIG-IP no llega a Web01/02 | Interfaz/VLAN Internal o NSG Internal | curl desde Bash BIG-IP, Apache localhost, NIC 10.1.2.200 y NSG TCP80. |
| VS creado, pero HTTP falla | VS, pool, monitor, SNAT o NSG | show ltm virtual/pool, show sys connection, capturas tcpdump; comprobar SNAT AutoMap del ejercicio. |
| LTM aparece sin licencia | Oferta/licencia aún no activada | show sys license y System → License; no instalar módulos fuera del plan. |
| Cambio de NIC rompe BIG-IP | Orden 1.1/1.2 mal asignado | Comparar MAC en Azure con show net interface; corregir con consola disponible. |
| Host Linux pierde acceso tras netplan | Ruta predeterminada duplicada | Consola Azure y netplan try; conservar una única default route preferente. |

## 11. Estado de preparación para los Labs 1–9

| Componente | Estado requerido para entregar | No preparar aún |
|---|---|---|
| Azure | 3 subnets, NSG, 3 NIC BIG-IP (External con IP secundaria .201), 2 NIC Ubuntu, NIC de Web01/02, IP estáticas | UDR de HA o rutas externas innecesarias |
| BIG-IP | Management, LTM, VLAN External/Internal, Self IP y consola accesibles | Pools, VS, persistence, iRules, perfiles de labs |
| Ubuntu | RDP, navegador, Bash, SSH, curl, OpenSSL, netcat | Programas de carga opcionales no usados |
| Web01/Web02 | Apache en HTTP/80, contenido WEB01/WEB02 | HTTPS backend, SSH de alumnos |
| Lab 6 HA | Evidencias de análisis o simulación del instructor | Segundo BIG-IP / failover real |
| Labs posteriores | Permisos y puertos de prácticas; espacio para PCAP/QKView/UCS | Fallas inyectadas y resultados preconfigurados |

## 12. Checklist de aceptación antes de liberar el entorno

☐  rg-f5-bigip-labs, vnet-f5-labs y tres subnets correctos y documentados.

☐  NSG aplicados y revisados: acceso público limitado a /32, RDP solo Ubuntu, Management solo BIG-IP.

☐  vm-bigip-1 con 3 NIC y 4 IP privadas: 10.1.1.200, 10.1.3.200, 10.1.3.201 (secundaria External) y 10.1.2.200; mapeo 1.1/1.2 confirmado.

☐  BIG-IP activo, licencia válida, LTM provisionado, dos VLAN y dos Self IP configuradas.

☐  Ubuntu con IP 10.1.1.246 y 10.1.3.4, RDP operativo, Firefox y curl disponibles.

☐  vm-web01 responde WEB01 HTTP/80 desde BIG-IP; vm-web02 responde WEB02 HTTP/80 desde BIG-IP.

☐  No hay Virtual Servers, pools, Health Monitors ni perfiles de práctica creados anticipadamente.

☐  IP pública, llaves de acceso y credenciales guardadas fuera del repositorio; instructor conoce método de recuperación.

☐  Se tomó un backup UCS del estado base listo (si procede), sin contener credenciales publicadas.

☐  Se documentaron versión real BIG-IP, tamaños de VM, región, fecha, costos y nombres de recursos.

☐  Se confirmó un método de salida explícito para apt y licenciamiento (NAT Gateway, red corporativa o espejo interno).

☐  Se verificó que los puertos 8080–8090 y 8443–8445 serán permitidos desde Ubuntu conforme a la agenda.

☐  Se dejó el entorno estable, sin errores inyectados, para iniciar el Lab 1.

## 13. Operación, seguridad y reversión

**1.** Guardar el inventario de IP/NIC/NSG y el resultado de pruebas de conectividad. No incluir PIP reales, credenciales ni registration keys en GitHub.

**2.** Crear un UCS de la configuración base vía System → Archives (si la licencia y versión lo permiten). Descargarlo a almacenamiento privado del instructor; contiene secretos.

**3.** Tomar un snapshot/backup compatible con la plataforma de las VM Linux después de instalar Apache y herramientas. Para BIG-IP preferir el procedimiento de backup recomendado por F5 y no reemplazarlo por un snapshot de disco sin validación.

**4.** Antes de una nueva cohorte, restaurar el estado base de BIG-IP y comprobar nuevamente Web01/Web02. No aplicar simultáneamente cambios de varios laboratorios en una plataforma compartida.

**5.** Al terminar el curso, apagar o desasignar VM para reducir costo de cómputo, teniendo en cuenta que discos y Public IP Standard pueden seguir generando cargos. Eliminar recursos únicamente si ya no se necesitarán.

## 14. Referencias técnicas verificables

Documentación del curso: https://github.com/Netec-Mx/BIG-IP-ADMIN

F5: Microsoft Azure VNet – Multi-NIC BIG-IP VE: https://clouddocs.f5.com/cloud/public/v1/azure/Azure_multiNIC.html

Microsoft: Gestión de interfaces y IP forwarding: https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface

Microsoft: Reglas y prioridades de NSG: https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

Microsoft: IP reservadas en subredes Azure: https://learn.microsoft.com/en-us/azure/networking/design-guide/ip-planning

Microsoft: tamaños de VM Dsv5 y máximo de NIC: https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series

Microsoft: Ubuntu Linux con múltiples interfaces: https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/linux-vm-multiple-virtual-network-interfaces-configuration

Microsoft: egreso en subnets privadas nuevas (2026): https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access

Origen: Setup Guide General adjunta (revisión del 19 de octubre de 2026), adaptada a la topología real de laboratorios desplegados en Azure.

## ANEXO OPERATIVO · Recorrido autónomo de despliegue

Este anexo convierte los puntos críticos del setup en instrucciones ejecutables. Recorrerlo junto con las secciones 3–9 del documento: no sustituye el inventario ni cambia las IP del curso. Los nombres de pestañas pueden variar ligeramente según la oferta Marketplace y la interfaz actual de Azure Portal.

### A. Preparar Azure Portal sin depender de un entorno previo

**1.**  Entrar en portal.azure.com con una cuenta que pueda crear redes, NIC, NSG, IP pública, NAT Gateway y máquinas virtuales. En el selector superior confirmar la suscripción correcta. Abrir Subscriptions → seleccionar la suscripción → Overview y registrar Subscription ID y región autorizada en el inventario privado.

**2.**  En la búsqueda global escribir Resource groups → Create. En Basics introducir Subscription, rg-f5-bigip-labs y la región única elegida. Pulsar Review + create → Create. Buscar el grupo, abrir Overview y confirmar Succeeded/Active; de ser necesario, recargar.

**3.**  En Virtual networks → Create, seleccionar el grupo; nombre vnet-f5-labs; en IP addresses usar 10.1.0.0/16 y agregar snet-management 10.1.1.0/24, snet-external 10.1.3.0/24, snet-internal 10.1.2.0/24. Revisar → Create. Abrir Subnets y comparar con la tabla.

| Campo | Valor exacto | Validación |
|---|---|---|
| VNet | vnet-f5-labs / 10.1.0.0/16 | Estado Succeeded; 3 subredes |
| Management | snet-management / 10.1.1.0/24 | Gateway Azure .1 reservado |
| External | snet-external / 10.1.3.0/24 | Permite .200 y .201 |
| Internal | snet-internal / 10.1.2.0/24 | Permite .4 y .5 |

**4.**  Abrir Virtual networks → vnet-f5-labs → Subnets: revisar cada rango y que no se haya asignado delegación o una política que impida adjuntar las NIC. Si el portal pide crear NAT Gateway, seguir la sección 3.1; confirmar salida HTTP/HTTPS antes de instalar Ubuntu y Apache.

**COMPROBACIÓN**  No se validan los Virtual Servers en este momento: el Lab 1 debe comenzar sin VS, pools ni monitores previamente creados.

### B. NSG: crear reglas, comprobar la prioridad y probar un bloqueo

**1.**  Crear nsg-f5-management, nsg-f5-external y nsg-f5-internal desde Network security groups → Create; misma región/VNet. Ir a vnet-f5-labs → Subnets y asociar a cada subnet el NSG correspondiente. Guardar las tres asociaciones.

**2.**  Para añadir una regla, abrir el NSG → Settings → Inbound security rules → Add. Introducir: Source = IP Addresses; Source IP addresses = origen indicado; Source port ranges = *; Destination = IP Addresses; Destination IP = host destino; Service = Custom; Protocol = TCP; Destination port ranges = puertos; Action = Allow; Priority = número exclusivo; Name = identificador claro.

| NSG / Origen | Destino / servicio | Puertos / prioridad |
|---|---|---|
| Management · instructor X.X.X.X/32 | 10.1.1.200 BIG-IP | TCP 22,443 / 100 |
| Management · instructor X.X.X.X/32 | 10.1.1.246 Ubuntu | TCP 3389 / 110 |
| Management · 10.1.1.246 | 10.1.1.200 BIG-IP | TCP 22,443 / 120 |
| External · 10.1.3.4 | 10.1.3.200 | TCP 8080–8090,8443–8445 / 100 |
| External · 10.1.3.4 | 10.1.3.201 | TCP 8087,8088 / 110 |
| Internal · 10.1.2.200 | 10.1.2.4 y 10.1.2.5 | TCP 80 / 100 |

Precaución: la regla por defecto AllowVNetInBound puede permitir tráfico entre subredes de la misma VNet aunque no exista una regla personalizada. No asumir segmentación estricta entre Management, External e Internal solo por crear tres NSG; si el cliente exige aislamiento, añadir denegaciones explícitas probadas sin bloquear el tránsito del laboratorio.

**3.**  Tras iniciar las VM, entrar en Network Watcher → Effective security rules (o Network interface → Effective security rules), elegir nic-bigip-mgmt / nic-ubuntu-mgmt / nic-bigip-external y comprobar las reglas efectivamente aplicadas. Si hay NSG en NIC y en subnet deben permitir ambas capas.

**4.**  Abrir Network Watcher → IP flow verify (o NSG diagnostics). Elegir origen/destino y TCP/puerto, comprobar decisión Allow o Deny y nombre de regla. Probar al menos: instructor→Ubuntu:3389 (Allow); Ubuntu 10.1.3.4→BIG-IP 10.1.3.200:8083 (Allow de NSG, aunque no exista aún VS); un origen público NO autorizado→Management:22 (Deny).

**COMPROBACIÓN**  Una comprobación Allow de NSG NO significa que el servicio acepte la conexión: antes del Lab 1 no debe existir un listener en 8083. En cambio, un Deny de NSG explica por qué una conexión no puede siquiera llegar al equipo.

### C. BIG-IP Marketplace y asociación real de tres NIC

**1.**  Marketplace → buscar “F5 BIG-IP Virtual Edition”. Abrir el editor F5 y escoger una oferta compatible con la licencia disponible y con despliegue multi-NIC. Antes de Create, confirmar modalidad BYOL/PAYG, versión, región, aceptación de términos y costos. No sustituir otra appliance/servicio por BIG-IP VE si la oferta correcta no está disponible.

**2.**  En Create virtual machine → Basics, seleccionar rg-f5-bigip-labs, nombre vm-bigip-1, región elegida, zona/opciones soportadas y tamaño compatible con TRES NIC (por ejemplo D8s_v5, sujeto a compatibilidad de la oferta). Elegir método SSH o contraseña aprobado. En Networking seleccionar vnet-f5-labs, snet-management, IP primaria 10.1.1.200; usar nic-bigip-mgmt si el flujo lo permite o dejar que el portal cree la NIC de gestión y después establecer su IP privada estática correcta.

**3.**  Pulsar Review + create → Create. Al finalizar, VM → Networking / Network settings → comprobar qué NIC quedó PRIMARY y su MAC/IP privada. Registrar los campos. No confundir la interfaz pública del portal con la IP privada de la VM.

**4.**  Ir a VM → Overview → Stop y confirmar el estado Stopped (deallocated). Después VM → Networking → Attach network interface: asociar nic-bigip-external y nic-bigip-internal creadas previamente. Si el portal no ofrece esta acción o no admite la NIC, usar el procedimiento oficial de Azure CLI descrito abajo; no seguir al siguiente paso hasta ver TRES NIC adjuntas.

```bash
# Azure Cloud Shell (Bash) - alternativa para adjuntar NIC ya creada
az vm deallocate -g rg-f5-bigip-labs -n vm-bigip-1
az vm nic add -g rg-f5-bigip-labs --vm-name vm-bigip-1 --nics nic-bigip-external
az vm nic add -g rg-f5-bigip-labs --vm-name vm-bigip-1 --nics nic-bigip-internal
az vm start -g rg-f5-bigip-labs -n vm-bigip-1
az vm nic list -g rg-f5-bigip-labs --vm-name vm-bigip-1 -o table
```

**5.**  Si la imagen/plantilla del Marketplace instala BIG-IP mediante Azure Resource Manager o exige su propio despliegue multi-NIC, seguir el método compatible de F5 (enlace en Referencias) y evitar adjuntar NIC mediante un flujo incompatible. El criterio de aprobación sigue siendo: 3 NIC, Mgmt 10.1.1.200, External 10.1.3.200 y 10.1.3.201 secundaria, Internal 10.1.2.200.

**6.**  En Azure → Network interfaces → nic-bigip-external → IP configurations, pulsar Add y crear ipconfig-lab09-secondary: Private Static 10.1.3.201; no añadir otra NIC. Abrir nic-bigip-external → Overview / Properties y guardar MAC/IP en la hoja de inventario.

**7.**  Iniciar BIG-IP; abrir Serial console/Boot diagnostics si es necesario. Entrar por TMUI/SSH con método autorizado. Identificar interfaces “mgmt”, “1.1”, “1.2”; confirmar sus MAC frente a Azure antes de crear VLAN y Self IP. Ejecutar los comandos de la sección 6 del Setup Guide. No asociar la IP 10.1.3.201 a una NIC de Ubuntu.

```bash
# Consola TMSH de BIG-IP; no escribir prefijo tmsh
show sys version
show net interface
list net vlan
list net self
list ltm virtual
list ltm pool
```

**COMPROBACIÓN**  Esperado: 1.1 y 1.2 up; Self IP 10.1.3.200 y 10.1.3.201 en External, 10.1.2.200 en Internal. No deberían existir VS ni pools de ejercicios. Si la interfaz física no corresponde a 1.1/1.2, corregir el mapeo antes de crear objetos.

### D. Preparar Ubuntu con dos NIC, escritorio y XRDP

**1.**  Crear Ubuntu con nic-ubuntu-mgmt PRIMARY en snet-management y 10.1.1.246 Static, sin abrir el puerto 3389 a Internet indiscriminadamente. Si se usa IP pública Standard Static, asociar solo a nic-ubuntu-mgmt y limitar su NSG al /32 del instructor. Tamaño de referencia D2s_v5 o alternativa con al menos 2 NIC.

**2.**  Tras desplegar Ubuntu, desasignarla y adjuntar nic-ubuntu-external (10.1.3.4 en snet-external), volver a iniciar. En VM → Networking deben aparecer 2 NIC; guardar MAC de ambas. El portal nunca se toma como prueba de que Linux usa las interfaces correctamente.

**3.**  Ingresar por Azure Run Command o por SSH desde origen autorizado. Ejecutar ip -br link, ip -br address, ip route y ip route get 10.1.3.200. Identificar cuál ens* tiene 10.1.1.246 y cuál 10.1.3.4. Si la NIC secundaria no tiene IPv4, aplicar el YAML de muestra adaptando el nombre de interfaz identificado.

```bash
# Solo si la NIC secundaria NO tiene 10.1.3.4 por DHCP
ip -br address
ls /etc/netplan/
# Sustituir ens5 por el nombre REAL de la NIC External
sudo tee /etc/netplan/61-external-f5.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    ens5:
      dhcp4: false
      addresses: [10.1.3.4/24]
EOF
sudo chmod 600 /etc/netplan/61-external-f5.yaml
sudo netplan generate
sudo netplan try
ip route get 10.1.3.200
```

No editar la interfaz Management ni agregar un gateway predeterminado a External. Si el instalador Cloud-init ya administra ens5 desde otro YAML, no duplicar la definición: editar el archivo/gestor existente desde una consola de rescate. Netplan try permite confirmar o revertir cambios temporales.

**4.**  Instalar escritorio y XRDP desde Run Command o SSH, después comprobar el servicio. El acceso RDP utiliza el usuario Linux local, no las credenciales Azure del navegador.

```bash
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y xfce4 xfce4-goodies xrdp   firefox curl openssh-client openssl tcpdump netcat-openbsd dnsutils iproute2
sudo systemctl enable --now xrdp
sudo adduser xrdp ssl-cert
# Ejecutar estas dos líneas como el USUARIO que iniciará RDP:
printf 'xfce4-session\n' > ~/.xsession
chmod 644 ~/.xsession
sudo systemctl restart xrdp
sudo systemctl is-active xrdp
sudo ss -lntp | grep 3389
```

**5.**  Desde Windows abrir Conexión a Escritorio remoto / mstsc, escribir la PIP de Ubuntu (no 10.1.1.246 desde Internet), seleccionar sesión Xorg si aparece y autenticarse con el usuario Linux. Ver escritorio XFCE y abrir Firefox. En una terminal ejecutar curl -kI https://10.1.1.200/.

**COMPROBACIÓN**  Esperado: RDP muestra escritorio; xrdp figura active y escucha TCP/3389; la ruta a 10.1.3.200 sale por la NIC External. Si aparece pantalla negra, comprobar .xsession, xrdp-sesman, permisos y reiniciar solamente el servicio XRDP.

### E. Web01 y Web02: creación, instalación y contraste desde BIG-IP

**1.**  Crear vm-web01 con nic-web01 10.1.2.4 Static y vm-web02 con nic-web02 10.1.2.5 Static, ambas en snet-internal; sin IP pública. Habilitar Run Command y Boot diagnostics al crearlas.

**2.**  Para cada VM: Virtual machines → nombre → Run command → RunShellScript. Ejecutar instalación y HTML único de la sección 8. Revisar el panel de salida: Apache “Syntax OK”, systemctl active y HTTP/1.1 200 OK.

**3.**  En BIG-IP abrir SSH a Management desde Ubuntu (o desde Windows autorizado), ejecutar run util bash y probar curl HTTP a 10.1.2.4 y 10.1.2.5; la salida del primero debe identificar WEB01 y la del segundo WEB02.

**4.**  Si falla: verificar NIC/IP de Azure, Apache con Run Command, escucha TCP 80 (sudo ss -lntp), NSG Effective security rules, y retorno/rutas del entorno. No instalar SSH ni abrir 22 de Web01/Web02 a los alumnos para resolver esta prueba.

| Comprobación | Resultado de aceptación | Si falla |
|---|---|---|
| Apache en Web01 | HTTP 200 y cuerpo WEB01 | Run Command, apache2ctl, NSG Internal |
| Apache en Web02 | HTTP 200 y cuerpo WEB02 | Run Command, apache2ctl, NSG Internal |
| BIG-IP → Web01/02 | Ambas respuestas desde BIG-IP Bash | IP Self Internal, ruta, reglas NSG |
| Ubuntu → TMUI | Respuesta HTTPS de TMUI | IP/NIC Mgmt, NSG, servicio httpd |

### F. Verificar la IP secundaria 10.1.3.201 sin crear VS antes del Lab 1

**1.**  En Azure, nic-bigip-external → Settings → IP configurations: comprobar dos configuraciones privadas estáticas: 10.1.3.200 PRIMARY y 10.1.3.201 SECONDARY. Deben pertenecer a la misma NIC/subnet.

**2.**  En BIG-IP TMSH ejecutar list net self y confirmar la existencia de self_lab09_secondary 10.1.3.201/24 asociada a VLAN External. Si falta, crearla mediante GUI: Network → Self IPs → Create; nombre self_lab09_secondary, IP 10.1.3.201, Netmask 255.255.255.0, VLAN external, Port Lockdown = Allow None; guardar. Evitar crear dos Self IP con la misma IP.

**3.**  Desde Ubuntu, ejecutar ip route get 10.1.3.201: debe elegir la interfaz External con origen 10.1.3.4. Validar también que Azure Network Watcher no muestra bloqueo NSG para 10.1.3.201:8087 desde 10.1.3.4.

**4.**  No exigir HTTP 200 a 10.1.3.201:8087 en el Setup: el Virtual Server se crea en el Lab 9. La prueba definitiva del puerto 8087/8088 se ejecutará en ese laboratorio. Este criterio evita falsos errores y no adelanta las tareas de los alumnos.

### G. Matriz de recuperación: síntomas y solución ordenada

| Síntoma | Comprobar en este orden | Resultado que confirma la causa |
|---|---|---|
| VM no acepta NIC adicional | VM Deallocated → tamaño admite NIC → NIC libre / misma región-VNet | VM lista con 3 NIC (BIG-IP) o 2 (Ubuntu) |
| SSH/TMUI no llega | PIP o red privada → NSG efectivo → IP Management → servicio | TCP 22/443 permitido, respuesta o login |
| RDP no conecta | PIP Ubuntu → NSG 3389 → systemctl xrdp → ss -lntp | 3389 listening y escritorio visible |
| RDP abre pantalla negra | sesión XFCE, ~/.xsession, log xrdp-sesman | sesión gráfica al reconectar |
| Ubuntu no ve External | NIC adjunta → IP por MAC → netplan → ip route get | 10.1.3.4 y salida por NIC secundaria |
| BIG-IP no llega a backends | interfaz 1.2 → Self IP Internal → NSG → Apache | curl WEB01 y WEB02 desde BIG-IP |
| Lab 9 IP .201 sin tráfico | Azure IP config secundaria → Self IP → NSG → existencia VS | Setup correcto sin listener; VS se crea en Lab 9 |
| APT falla | salida a Internet/NAT → DNS → Outbound NSG | apt update termina sin error de red |

Para investigar un flujo entre dos VM, abrir Network Watcher → Connection troubleshoot, elegir Source VM, destino IP y puerto TCP. Registrar si la herramienta indica Unreachable por NSG, ruta o proceso remoto. Para una simple revisión de permisos, utilizar Effective security rules. No modificar globalmente la política de salida ni desactivar firewalls como atajo.

### H. Prueba de aceptación independiente: liberar el laboratorio 1

Una segunda persona debe ejecutar esta validación desde el equipo Windows sin usar cuentas administrativas de los backends y sin crear objetos LTM. Marcar cada verificación solo después de obtener el resultado medido.

| No. | Acción reproducible | Debe verse |
|---|---|---|
| 01 | Portal → RG/VNet/subnets | 1 RG, 1 VNet y 3 subredes correctas |
| 02 | Abrir BIG-IP → NIC y Azure IP configurations | 3 NIC; External .200 principal y .201 secundaria |
| 03 | Abrir RDP desde Windows hacia Ubuntu | Escritorio XFCE sin error |
| 04 | Ubuntu: ip -br addr; ip route get 10.1.3.200 | 10.1.1.246 y 10.1.3.4 en NIC correctas |
| 05 | Ubuntu: abrir https://10.1.1.200 en Firefox | Interfaz administrativa BIG-IP |
| 06 | BIG-IP: show net interface; list net self | 1.1 y 1.2 UP; .200/.201/.200 en VLAN correctas |
| 07 | BIG-IP Bash: curl http://10.1.2.4/ | HTTP 200, WEB01 |
| 08 | BIG-IP Bash: curl http://10.1.2.5/ | HTTP 200, WEB02 |
| 09 | BIG-IP: list ltm virtual; list ltm pool | Sin VS ni pools de los Labs 1–9 |
| 10 | Network Watcher / NSG: acceso y bloqueo | 3389, 22, 443 autorizados; no autorizado denegado |

Si una verificación falla, NO liberar el pod. Registrar pantalla/comando, síntoma y corrección aplicada. Una vez que pasan las diez pruebas, guardar las credenciales en el gestor aprobado, obtener copia privada UCS de la configuración base, registrar fecha y región y entregar únicamente el acceso autorizado a los participantes.

### I. Fuentes oficiales para tareas de Portal, NIC y diagnóstico

F5 – Microsoft Azure Multi-NIC BIG-IP VE: https://clouddocs.f5.com/cloud/public/v1/azure/Azure_multiNIC.html

Azure – Agregar y quitar interfaces de VM: https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface-vm

Azure – Crear Linux VM con varias NIC: https://learn.microsoft.com/en-us/azure/virtual-machines/linux/multiple-nics

Azure Network Watcher – Effective security rules: https://learn.microsoft.com/en-us/azure/network-watcher/effective-security-rules-overview

Azure Network Watcher – Connection troubleshoot: https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview
