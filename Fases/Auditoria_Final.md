## 🛡️ Auditoría Final y Hardening (Cierre de Seguridad)

> **[RA.06]** Diseña e implementa soluciones de seguridad perimetral y auditoría de sistemas.

### 📚 Fundamento Teórico: El Principio de "Zero Trust"

Para terminar el proyecto, debemos aplicar la filosofía **Zero Trust** (Confianza Cero). Hasta ahora, hemos priorizado que todo funcione: hemos dejado el servidor accesible desde cualquier interfaz de red para facilitar la configuración inicial. Un administrador profesional, una vez terminado el trabajo, debe "cerrar el castillo" y solo permitir el paso a quien esté dentro de la muralla — en este proyecto, eso significa la red del conmutador `vSwitch-BOOCHANLAB` (`10.10.10.0/24`) y el túnel VPN de administración (`10.20.20.0/24`).

> [!info] Diferencia con BoochanV2/V3
> En los proyectos en la nube (Azure/AWS), este hardening se hacía **fuera** del servidor, restringiendo el Grupo de Seguridad (NSG/Security Group) del proveedor cloud. Aquí no existe ese firewall externo gestionado por un proveedor: **Hyper-V no filtra el tráfico entre las VMs conectadas a un mismo conmutador virtual**, así que el filtrado tiene que hacerse **dentro** del propio Windows Server, con su firewall local nativo: el **Firewall de Windows Defender con Seguridad Avanzada**.

### 📖 Diccionario de Conceptos Clave

- **Hardening:** El proceso de "endurecer" un servidor eliminando servicios innecesarios y cerrando puertos.
- **Whitelist (Lista Blanca):** Configuración que bloquea todo por defecto y solo permite el paso a IPs u orígenes específicos.
- **Zero Trust:** Estrategia de seguridad que asume que la red ya está comprometida y exige verificación constante.
- **Firewall de Windows Defender con Seguridad Avanzada:** Componente nativo de Windows Server que filtra tráfico entrante y saliente mediante reglas de entrada/salida, gestionable por GUI (`wf.msc`) o por PowerShell (`New-NetFirewallRule`, `Get-NetFirewallRule`).
- **Perfil de Firewall (Domain/Private/Public):** Windows aplica un conjunto de reglas distinto según el tipo de red detectado en cada adaptador. En este proyecto, el perfil **Dominio** es el que gobierna el adaptador conectado a `vSwitch-BOOCHANLAB` una vez el servidor está unido a su propio dominio.
- **`Default Switch` (Hyper-V):** Adaptador de red del servidor que le da salida a Internet (para actualizaciones, activación, etc.), equivalente al adaptador NAT de VirtualBox. Es también, potencialmente, la puerta que quedó abierta durante el desarrollo del proyecto si en algún momento se configuró un reenvío de puertos hacia el servidor.

---

### 🛠️ Procedimiento Práctico de Hardening

> [!example] Paso 1: Revisión del adaptador `Default Switch` del servidor
> Antes de tocar el firewall, comprueba en Hyper-V Manager → tu VM `WindowsServer` → **Configuración → Adaptador de red** si tiene algún adaptador adicional conectado a `Default Switch` y, si lo tiene, si en algún momento configuraste reglas NAT de reenvío de puertos en el host (por ejemplo con `Add-NetNatStaticMapping` o `netsh interface portproxy`) para conectar por RDP desde el host durante el desarrollo.
>
> > [!warning] ⚠️ Un reenvío de puertos es tu única "puerta al exterior"
> > Si no configuraste ningún reenvío de puertos, `Default Switch` es unidireccional (solo permite tráfico saliente desde la VM) y no hace falta tocar nada ahí. Si sí configuraste alguno para administrar el servidor cómodamente desde el host, anótalo: es exactamente el tipo de "puerta trasera de comodidad" que hay que revisar en una auditoría final, igual que en la nube se revisaba el Security Group.

> [!example] Paso 2: Activar y configurar el Firewall de Windows Defender en el servidor
> Conéctate al servidor (por RDP a través del túnel WireGuard, PowerShell remoto, o directamente desde la consola de Hyper-V) y ejecuta en **PowerShell como Administrador**:
> ```powershell
> # Asegura que el firewall está activo en los tres perfiles
> Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
>
> # Política por defecto del perfil de Dominio: bloquear entrante, permitir saliente
> Set-NetFirewallProfile -Profile Domain -DefaultInboundAction Block -DefaultOutboundAction Allow
>
> # El túnel WireGuard debe poder recibir el "primer contacto" desde fuera
> New-NetFirewallRule -DisplayName "WireGuard VPN" -Direction Inbound -Protocol UDP -LocalPort 51820 -Action Allow
>
> # Servicios de dominio (Kerberos, DNS, LDAP, SMB, LDAPS, RPC dinámico...) SOLO desde la red del laboratorio
> New-NetFirewallRule -DisplayName "AD DS - Solo LAN BOOCHANLAB" -Direction Inbound `
>     -RemoteAddress 10.10.10.0/24 -Action Allow `
>     -Protocol TCP -LocalPort 88,53,389,445,636,3268,3269
>
> New-NetFirewallRule -DisplayName "AD DS - Solo LAN BOOCHANLAB (UDP)" -Direction Inbound `
>     -RemoteAddress 10.10.10.0/24 -Action Allow `
>     -Protocol UDP -LocalPort 88,53,389,123
>
> # RPC dinámico (necesario para varias funciones de AD DS: replicación, gestión remota...)
> New-NetFirewallRule -DisplayName "AD DS - RPC dinamico LAN BOOCHANLAB" -Direction Inbound `
>     -RemoteAddress 10.10.10.0/24 -Action Allow -Protocol TCP -LocalPort RPC
>
> # Y también desde el rango del túnel WireGuard (administración remota ya autenticada)
> New-NetFirewallRule -DisplayName "AD DS - Solo VPN WireGuard" -Direction Inbound `
>     -RemoteAddress 10.20.20.0/24 -Action Allow -Protocol TCP -LocalPort 88,53,389,445,636,3268,3269,3389
> ```
>
> > [!tip] 💡 ¿Por qué restringir por puerto y por origen en vez de solo por origen?
> > En BoochanV1 (Linux/`ufw`) autorizábamos rangos enteros porque `ufw` con `deny incoming` por defecto ya bloqueaba todo lo demás, y mantener una lista de puertos de dominio era una fuente de errores. En Windows Server, el Firewall de Windows Defender ya trae **reglas predefinidas por grupo de servicio** (el grupo "Active Directory Domain Services", visible en `wf.msc`) que cubren automáticamente los puertos correctos; aquí las reconstruimos explícitamente para que el alumno vea qué puertos concretos usa AD DS (88 Kerberos, 53 DNS, 389 LDAP, 445 SMB, 636 LDAPS, 3268/3269 Catálogo Global, RPC dinámico). El resultado final es equivalente en espíritu al `ufw allow from 10.10.10.0/24` de BoochanV1: solo la red del laboratorio y la VPN pueden hablar con los servicios de dominio del servidor, todo lo demás queda bloqueado por la política `DefaultInboundAction Block`.
>
> > [!note] 💡 El puerto de WireGuard queda abierto "a todos" a propósito
> > El puerto `51820/udp` debe seguir aceptando conexiones desde cualquier origen: es la puerta por la que el túnel VPN establece la conexión inicial. Una vez dentro del túnel, el tráfico ya viaja cifrado y autenticado con clave pública — por eso es seguro dejarlo abierto, a diferencia de SMB o RDP en claro.
>
> > [!tip] 💡 Alternativa gráfica: `wf.msc`
> > Todo lo anterior también se puede hacer desde el snap-in gráfico **"Firewall de Windows Defender con Seguridad Avanzada"** (ejecuta `wf.msc`): en el panel izquierdo, **Reglas de entrada** → **Nueva regla...**, y en el asistente eliges Puerto o Programa, el ámbito ("Ámbito" → ámbito remoto → "Estas direcciones IP" → `10.10.10.0/24`), y la acción "Permitir la conexión". Es exactamente el mismo resultado que los cmdlets de PowerShell, solo que paso a paso con ventanas.

> [!example] Paso 3: Verificar las reglas aplicadas
> ```powershell
> Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
> Get-NetFirewallRule -DisplayName "AD DS*" | Select-Object DisplayName, Enabled, Direction, Action
> Get-NetFirewallRule -DisplayName "WireGuard VPN" | Get-NetFirewallAddressFilter
> ```
> Deberías ver el perfil `Domain` con `DefaultInboundAction: Block` y las reglas `AD DS - Solo LAN BOOCHANLAB`, `AD DS - Solo VPN WireGuard` y `WireGuard VPN` habilitadas (`Enabled: True`).
>
> > [!caution] ⚠️ No cierres tu propia sesión remota sin comprobar antes
> > Si estás conectado por RDP o PowerShell remoto desde una IP que **no** está dentro de `10.10.10.0/24` ni `10.20.20.0/24` (por ejemplo, si te conectaste directamente desde el host sin pasar por `vSwitch-BOOCHANLAB` ni por el túnel), al aplicar `DefaultInboundAction Block` te quedarás fuera del servidor. Verifica siempre desde qué IP estás conectado (`quser` o `Get-NetTCPConnection -State Established` en el propio servidor) antes de aplicar la política por defecto, y ten siempre a mano la **consola de Hyper-V** (que no depende de la red) como vía de rescate.

> [!example] Paso 4: Auditoría Local de Servicios
> Ejecuta este comando en PowerShell del servidor para verificar que no hay "polizontes" o servicios desconocidos escuchando en red:
> ```powershell
> # Listar procesos que escuchan en red con su nombre
> Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess |
>     Sort-Object LocalPort | ForEach-Object {
>         $_ | Add-Member -NotePropertyName ProcessName -NotePropertyValue (Get-Process -Id $_.OwningProcess).ProcessName -PassThru
>     }
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`Get-NetTCPConnection -State Listen`:** Equivalente PowerShell nativo de `ss -tunlp` / `netstat -ano`, lista todos los puertos TCP en escucha.
> > - **`OwningProcess`:** El PID del proceso dueño de ese puerto; se resuelve a nombre (`lsass`, `dns`, `svchost` con el módulo Netlogon/SMB, etc.) con `Get-Process`.
>
> Compara la salida con las reglas del Paso 3: cualquier puerto que aparezca en escucha y no esté cubierto por una regla de entrada permitida explícitamente (o que no reconozcas) merece investigación.

---

### ❓ Preguntas Críticas de Cierre
1. ¿Por qué en este proyecto el hardening final se hace con el Firewall de Windows Defender dentro del servidor, y no con un firewall externo como en BoochanV2/V3?
2. ¿Qué diferencia de seguridad hay entre dejar el puerto `51820/udp` abierto "a cualquiera" y dejar el puerto `445` (SMB) abierto "a cualquiera"? ¿Por qué el primero es aceptable y el segundo no?
3. Si después de aplicar `DefaultInboundAction Block` ya no puedes conectar por RDP al servidor, ¿qué es lo primero que deberías comprobar sobre tu propia conexión?
4. ¿Qué significa que un servidor esté "bastionado" (*Hardened*)?
5. Según `Get-NetTCPConnection -State Listen`, ¿qué proceso u servicio es normalmente el dueño del puerto 445?
6. Si en algún momento configuraste un reenvío de puertos hacia el servidor a través de `Default Switch` para administrarlo desde el host, ¿por qué debe revisarse esa regla en una auditoría final, aunque el Firewall de Windows Defender ya esté activo dentro de la VM?

---

> [!success] 🏁 Proyecto Finalizado
> ¡Enhorabuena! Has construido una infraestructura híbrida profesional, segura y escalable, esta vez completamente local sobre Hyper-V: dos VMs comunicándose por un conmutador virtual interno aislado (`vSwitch-BOOCHANLAB`). Has pasado de tener un servidor vacío a un Controlador de Dominio Windows Server con cuotas de disco, permisos NTFS granulares y un cliente Windows 11 integrado, todo ello protegido por el Firewall de Windows Defender con Seguridad Avanzada, que solo confía en la red del laboratorio (`10.10.10.0/24`) y en el túnel cifrado WireGuard (`10.20.20.0/24`).
