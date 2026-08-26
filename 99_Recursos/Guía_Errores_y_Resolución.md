# 🚨 Guía de Errores y Resolución — Proyecto Bloque 3 (Windows en local) (Hyper-V / Windows Server 2025)

> [!info] Cómo usar esta guía
> Este documento recoge todos los errores conocidos organizados por fase. Cada error tiene un código único (`Fase.Número`). Si algo no funciona, localiza la fase en la que estás, busca el error que más se parece a lo que ves en pantalla y sigue el procedimiento paso a paso.
>
> A diferencia de Bloque 4 (Azure y AWS) (donde el rescate de un servidor bloqueado pasaba por la consola web de Azure/AWS), en Bloque 3 (Windows en local) **siempre tienes la ventana de la VM en Hyper-V Manager como último recurso**: aunque se rompa la red, el firewall o el acceso remoto, puedes iniciar sesión directamente desde `Conectar...` con el usuario y contraseña locales/de dominio. Es la gran ventaja de trabajar en local.

---

## 🧯 Sección 0 — Problemas Transversales de Hyper-V (léela primero si algo no arranca)

Estos problemas pueden aparecer en cualquier fase porque son de la capa de virtualización, no de una fase concreta. Consúltalos primero si la VM ni siquiera enciende bien.

### Error 0.1 — No aparece la casilla "Hyper-V" o la VM no arranca (virtualización desactivada)

> [!bug] Cuándo se produce
> Al intentar activar la característica Hyper-V o al encender por primera vez cualquier VM (servidor o cliente Windows 11). Puede mostrarse como casilla ausente en "Activar o desactivar características de Windows", o como un error de virtualización al arrancar la VM — especialmente notable con VMs de Generación 2 o con TPM/Secure Boot activados (Windows 11, Fase 8).

> [!caution] ¿Hay que preocuparse?
> **Sí.** Sin virtualización por hardware activada, Hyper-V no puede ejecutar VMs de Generación 2 con normalidad (o directamente no arrancan).

> [!example] Resolución
> 1. Si no aparece la casilla "Hyper-V" en absoluto: comprueba primero la edición de Windows (`Configuración → Sistema → Acerca de`). **Windows 11 Home no incluye Hyper-V** — no hay forma soportada de activarlo en esa edición.
> 2. Si tienes Pro/Enterprise/Education y la casilla existe pero la VM no arranca: reinicia el ordenador físico y entra en la **BIOS/UEFI** (normalmente `Supr`, `F2` o `F10` al arrancar, según fabricante).
> 3. Busca **Intel VT-x**, **AMD-V**, **SVM Mode** o "Virtualization Technology" y actívala. Guarda y reinicia.
> 4. Si el equipo es del aula y **no tienes acceso a la BIOS** (bloqueada por gestión centralizada), esto **no lo puedes resolver tú**: avisa al profesor. La solución pasa por que el departamento de informática del centro la active de antemano en la imagen de los equipos.
> 5. Comprobación alternativa en Windows: `Administrador de tareas → pestaña Rendimiento → CPU` — debe indicar "Virtualización: Habilitada".

---

### Error 0.2 — El conmutador interno (`vSwitch-BOOCHANLAB`) no conecta servidor, cliente y host entre sí

> [!bug] Cuándo se produce
> Cualquier `ping` entre servidor (`10.10.10.10`), cliente Windows (`10.10.10.20`) y host (`10.10.10.1`) falla, en cualquier fase a partir de la 1.

> [!caution] ¿Hay que preocuparse?
> **Sí.** Sin esta red, ninguna fase posterior funciona: ni la administración remota, ni el dominio, ni WireGuard, ni la unión del cliente.

> [!example] Resolución — Comprueba en este orden
> **1. ¿Existe el conmutador `vSwitch-BOOCHANLAB` y es de tipo Interno?**
> `Administrador de Hyper-V → Administrador de conmutadores virtuales...` (o `Get-VMSwitch` en PowerShell). Debe existir `vSwitch-BOOCHANLAB` de tipo **Interno**. Si no existe, créalo (ver Fase 1 y [[Comandos_y_Atajos_Hyper-V]]).
>
> **2. ¿El host tiene la IP correcta en `vEthernet (vSwitch-BOOCHANLAB)`?**
> `ipconfig` en el host debe mostrar `10.10.10.1/24` en ese adaptador. Si no aparece, repite `New-NetIPAddress -InterfaceAlias "vEthernet (vSwitch-BOOCHANLAB)" -IPAddress 10.10.10.1 -PrefixLength 24`.
>
> **3. ¿Todas las VMs implicadas apuntan al mismo conmutador?**
> En cada VM: `Configuración de la VM → Adaptador de red → Conmutador virtual`. Debe decir `vSwitch-BOOCHANLAB` en **todas** — servidor y cliente Windows. Es muy fácil crear sin querer un conmutador nuevo distinto al configurar la segunda VM; revisa que el nombre coincide letra por letra.
>
> **4. ¿La IP dentro de la VM es la correcta?**
> Dentro del servidor: `Get-NetIPAddress -AddressFamily IPv4` debe mostrar `10.10.10.10`. Dentro del cliente: `ipconfig` debe mostrar `10.10.10.20`.
>
> **5. ¿El Firewall de Windows Defender del propio ordenador (host o VM) bloquea el ICMP?**
> Si el `ping` falla pero el resto de tráfico funciona, revisa que el perfil de red activo permite "Solicitud de eco ICMPv4" entrante (`Panel de control → Firewall de Windows Defender → Configuración avanzada → Reglas de entrada`).

---

### Error 0.3 — RAM insuficiente / el portátil se congela con la VM encendida

> [!bug] Cuándo se produce
> El equipo del aula se ralentiza mucho o se congela al encender una o varias VMs, especialmente a partir de la Fase 4 (AD DS) o la Fase 8 (con dos VMs encendidas a la vez: servidor + cliente Windows 11).

> [!warning] ¿Hay que preocuparse?
> Depende. No es un error de configuración sino de recursos físicos limitados — muy habitual en portátiles de aula de 8-16 GB compartidos entre varios alumnos y turnos, agravado porque Windows Server con Desktop Experience consume más que un Ubuntu Server headless.

> [!example] Resolución
> 1. Cierra aplicaciones innecesarias del **host** (navegador con muchas pestañas, editores, etc.) antes de encender la VM.
> 2. Comprueba cuánta RAM tiene asignada la VM: `Configuración de la VM → Memoria` (VM apagada). La recomendación de este itinerario es 4096 MB para `WindowsServer` desde el principio — no la subas más de lo necesario.
> 3. Si necesitas trabajar con las dos VMs a la vez (Fase 8) y el equipo no da más de sí, considera apagar por completo (no solo pausar/guardar) la VM que no estés usando en ese momento: clic derecho → `Cerrar sesión...`.
> 4. Como referencia: un portátil de 8 GB totales, con Windows 11 del host ya consumiendo 2-3 GB, deja un margen ajustado pero viable para una VM de 4 GB. Dos VMs de 4 GB simultáneas en un equipo de 8 GB es, casi siempre, demasiado — súbelo con tu profesor si es tu caso.

---

## Fase 1 — Infraestructura Virtual Local (Hyper-V)

---

### Error 1.1 — No aparece la casilla "Hyper-V" en "Activar o desactivar características de Windows"

> [!bug] Cuándo se produce
> Al intentar activar la característica en el Paso 1 de la Fase 1.

> [!warning] ¿Hay que preocuparse?
> Sí. El equipo tiene Windows 11 **Home**, edición que no incluye Hyper-V.

> [!example] Resolución
> No hay forma soportada de activarlo en Home. Necesitas un equipo con Pro/Enterprise/Education, o consultar con el profesor sobre actualización de edición. Ver Error 0.1.

---

### Error 1.2 — El instalador de Windows Server no arranca desde la ISO

> [!bug] Cuándo se produce
> Al encender la VM `WindowsServer` por primera vez tras crearla.

> [!example] Resolución
> 1. Revisa que en `Configuración de la VM → Unidad de DVD` la ISO de Windows Server 2025 esté montada correctamente.
> 2. Si la ISO está bien montada y sigue sin arrancar, revisa que la VM se creó como **Generación 2** (Generación 1 no soporta el arranque UEFI que requiere Windows Server 2025). Si es Generación 1, lo más sencillo es borrarla y recrearla.
> 3. Si el problema persiste, revisa el **Error 0.1** (virtualización BIOS).

---

### Error 1.3 — No hay ping a `10.10.10.10` desde el ordenador (host)

> [!bug] Cuándo se produce
> Al ejecutar el Paso 9 de verificación de la Fase 1, tras instalar Windows Server.

> [!caution] ¿Hay que preocuparse?
> **Sí.** Sin esta conexión no podrás administrar el servidor remotamente en las fases siguientes.

> [!example] Resolución
> Consulta el procedimiento completo en el **Error 0.2** de esta guía (Problemas Transversales de Hyper-V).

---

### Error 1.4 — La VM no tiene Internet (`ping google.com` falla) pero sí tiene `10.10.10.10`

> [!bug] Cuándo se produce
> Al verificar la conectividad en el Paso 9 de la Fase 1: el conmutador interno funciona (responde a `10.10.10.10`) pero no hay salida a internet.

> [!info] ¿Hay que preocuparse?
> No es grave — el problema está aislado al adaptador conectado a **`Default Switch`**, no afecta al conmutador interno que ya verificaste.

> [!example] Resolución
> 1. Revisa en `Configuración de la VM → Adaptador de red` que el primer adaptador está conectado a `Default Switch`.
> 2. Si `Default Switch` no aparece en la lista de conmutadores disponibles, reinicia el servicio de Hyper-V en el host (`Restart-Service vmms` como administrador) o reinicia el equipo.
> 3. Si sigue sin funcionar, comprueba también que el propio ordenador anfitrión tiene salida a internet — sin conexión en el host, el NAT del `Default Switch` tampoco puede tenerla.

---

### Error 1.5 — El asistente de instalación solo permite configurar una tarjeta de red

> [!bug] Cuándo se produce
> Durante la instalación de Windows Server, si solo se detecta un adaptador de red en lugar de dos.

> [!warning] ¿Hay que preocuparse?
> Sí, hay que corregirlo antes de continuar — sin el segundo adaptador no podrás fijar la IP `10.10.10.10` en la red correcta.

> [!example] Resolución
> 1. Apaga la VM.
> 2. Revisa el Paso 5 de la Fase 1: la VM debe tener **dos** adaptadores de red configurados **antes** de encender la VM — uno a `Default Switch` y otro a `vSwitch-BOOCHANLAB`. Hyper-V no añade tarjetas de red "en caliente" a un instalador ya arrancado.
> 3. Vuelve a arrancar el instalador desde cero.

---

## Fase 2 — Preparación Inicial del Servidor

---

### Error 2.1 — `Rename-Computer` no pide reinicio y el nombre no cambia

> [!bug] Cuándo se produce
> Al ejecutar el Paso 1 de renombrado del servidor.

> [!info] ¿Hay que preocuparse?
> No, es un error de permisos sencillo de corregir.

> [!example] Resolución
> Cierra PowerShell y vuelve a abrirlo con `Ejecutar como administrador`. Repite el comando `Rename-Computer -NewName "WindowsServer" -Restart`.

---

### Error 2.2 — `New-NetIPAddress` da error "no se puede encontrar el objeto"

> [!bug] Cuándo se produce
> Al ejecutar el Paso 2 de configuración de IP estática.

> [!caution] ¿Hay que preocuparse?
> **Sí.** Sin la IP fija, el dominio de la Fase 4 no se levantará de forma estable.

> [!example] Resolución
> 1. El `ifIndex` indicado no corresponde a ningún adaptador existente. Ejecuta `Get-NetAdapter` de nuevo y confirma el número correcto antes de repetir el comando.
> 2. Si el error es "el objeto ya existe" (de un intento anterior a medias), elimina la IP primero: `Remove-NetIPAddress -InterfaceIndex [n] -Confirm:$false` y repite `New-NetIPAddress`.

---

### Error 2.3 — La IP `10.10.10.10` no responde a `ping` desde el host

> [!bug] Cuándo se produce
> Tras el Paso 2, al verificar la red.

> [!example] Resolución
> El adaptador virtual de la VM no está conectado al conmutador `vSwitch-BOOCHANLAB` correcto en la configuración de Hyper-V. Revisa `Configuración de la VM → Adaptador de red` y confirma que apunta al conmutador correcto. Ver también Error 0.2.

---

### Error 2.4 — `Install-Module -Name PSWindowsUpdate` falla o se queda colgado

> [!bug] Cuándo se produce
> Al ejecutar el Paso 4 de instalación de actualizaciones.

> [!warning] ¿Hay que preocuparse?
> Sí, bloquea el parcheo del sistema antes de instalar AD DS.

> [!example] Resolución
> 1. Comprueba conectividad: `Test-Connection 8.8.8.8`. El adaptador `Default Switch` no tener salida a internet es la causa más habitual.
> 2. Si PowerShell pide confirmar el repositorio de PowerShell Gallery como "no confiable", responde `S` (Sí) o añade `-Force` al comando.

---

### Error 2.5 — Escritorio Remoto no conecta tras activarlo

> [!bug] Cuándo se produce
> Al intentar conectar por RDP tras el Paso 3 (opcional) de la Fase 2.

> [!example] Resolución
> Repite `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` y comprueba que el usuario con el que te conectas es Administrador local o pertenece al grupo de Usuarios de Escritorio remoto.

---

## Fase 3 — Conectividad VPN (WireGuard para Windows)

---

### Error 3.1 — `wireguard.exe /installtunnelservice` falla con "Address already in use"

> [!bug] Cuándo se produce
> Al instalar el túnel como servicio, si ya hay otra interfaz VPN activa con esa IP de un intento anterior.

> [!info] ¿Hay que preocuparse?
> No. Es un error sencillo y no ha causado ningún daño.

> [!example] Resolución
> ```powershell
> wireguard.exe /uninstalltunnelservice wg0
> wireguard.exe /installtunnelservice C:\WireGuard\wg0.conf
> ```

---

### Error 3.2 — No hay ping entre `10.20.20.1` y `10.20.20.2`

> [!bug] Cuándo se produce
> El túnel arranca sin errores pero el `ping 10.20.20.1` desde el cliente no responde.

> [!warning] ¿Hay que preocuparse?
> Sí. El túnel está mal configurado o el cliente no está en el conmutador interno correcto.

> [!example] Resolución — Comprueba en este orden
> **1. ¿El cliente (o tu PC, en la Opción A) está en el mismo conmutador interno que el servidor?**
> Si usas tu propio PC como cliente de prueba, ya debería estar en `vSwitch-BOOCHANLAB` desde la Fase 1 (IP `10.10.10.1`). Si usas la futura VM cliente, comprueba en `Configuración de la VM → Adaptador de red` que apunta al mismo `vSwitch-BOOCHANLAB` que el servidor.
>
> **2. ¿Están las llaves públicas cruzadas correctamente?**
> - La llave pública del **servidor** debe estar en el fichero de configuración del **cliente**.
> - La llave pública del **cliente** debe estar en el bloque `[Peer]` del `wg0.conf` del **servidor**.
> Comprueba la llave pública real del servidor: `Get-Content C:\WireGuard\publickey`.
>
> **3. ¿Está el túnel activo en el cliente?**
> En la aplicación WireGuard, el botón debe mostrar "Desactivar". Si dice "Activar", el túnel no está conectado.
>
> **4. Verifica el estado del túnel en el servidor:** `wg show`. Si aparece el peer con `latest handshake` reciente, el túnel funciona. Si no hay ningún handshake, las llaves están mal intercambiadas.

---

### Error 3.3 — La llave pública pegada en `wg0.conf` tiene caracteres invisibles

> [!bug] Cuándo se produce
> Al copiar la llave pública desde la app WireGuard y pegarla con `notepad` — especialmente si hay saltos de línea o espacios extra invisibles.

> [!caution] ¿Hay que preocuparse?
> **Sí.** WireGuard no muestra ningún error claro; simplemente no habrá conexión.

> [!example] Resolución
> 1. Verifica el contenido real de la llave:
>    ```powershell
>    Select-String -Path C:\WireGuard\wg0.conf -Pattern "PublicKey"
>    ```
> 2. Debe ser una sola línea limpia, sin espacios ni caracteres `<` o `>`.
> 3. Si hay algo raro, reescribe la línea desde cero en `notepad`.
> 4. Reinicia el túnel:
>    ```powershell
>    wireguard.exe /uninstalltunnelservice wg0
>    wireguard.exe /installtunnelservice C:\WireGuard\wg0.conf
>    ```

---

### Error 3.4 — El cliente no encuentra el `Endpoint`

> [!bug] Cuándo se produce
> Al intentar levantar el túnel desde el cliente, si el `Endpoint` del fichero de configuración está mal escrito.

> [!example] Resolución
> Recuerda que en Bloque 3 (Windows en local) el `Endpoint` **no** es una IP pública de internet, sino la IP del **conmutador interno** del servidor:
> ```ini
> Endpoint = 10.10.10.10:51820
> ```
> Ejecuta `Get-NetIPAddress` en el servidor y confirma que `10.10.10.10` sigue asignada.

---

## Fase 4 — Aprovisionamiento del Dominio (AD DS nativo)

---

### Error 4.1 — Error "El nombre de equipo del equipo local no coincide con..." o similar

> [!bug] Cuándo se produce
> Al ejecutar `Install-ADDSForest` en el Paso 2.

> [!caution] ¿Hay que preocuparse?
> **Sí.** El servidor no se renombró correctamente en la Fase 2, o el reinicio del renombrado no se completó antes de instalar AD DS.

> [!example] Resolución
> Ejecuta `$env:COMPUTERNAME` y confirma que devuelve `WindowsServer`. Si no, repite el Paso 1 de la Fase 2 (`Rename-Computer`) y su reinicio antes de reintentar.

---

### Error 4.2 — Error "La dirección IP no está configurada estáticamente"

> [!bug] Cuándo se produce
> Al ejecutar `Install-ADDSForest`.

> [!example] Resolución
> El adaptador de `vSwitch-BOOCHANLAB` sigue con IP dinámica o APIPA (`169.254.x.x`). Repite la configuración de IP estática de la Fase 2 (`New-NetIPAddress`) antes de reintentar.

---

### Error 4.3 — `Install-ADDSForest` se detiene con un error de prerrequisitos (`Test-ADDSForestInstallation`)

> [!bug] Cuándo se produce
> Cuando el asistente de promoción falla antes de completarse.

> [!caution] ¿Hay que preocuparse?
> **Sí.** Si la promoción no terminó, el dominio no existe o está a medias.

> [!example] Resolución
> Lee el último mensaje de error visible en pantalla — PowerShell describe en texto claro (en español si el sistema lo está) qué requisito previo no se cumplió. Las causas más frecuentes:
> - **RAM insuficiente asignada a la VM:** amplía la RAM en `Configuración de la VM → Memoria` (VM apagada) y reintenta.
> - **Nombre NetBIOS ya existe** en la red (poco probable en un laboratorio aislado, pero puede ocurrir si quedó un dominio anterior a medio provisionar): elimina restos con `Uninstall-ADDSDomainController -Force` si aplica, o restaura un checkpoint anterior a la Fase 4.

---

### Error 4.4 — El servidor no responde tras el reinicio automático de `Install-ADDSForest`

> [!bug] Cuándo se produce
> Justo después de que el cmdlet termine y reinicie la VM.

> [!info] ¿Hay que preocuparse?
> No. El primer arranque tras la promoción tarda más de lo habitual mientras se inicializan los servicios de AD DS.

> [!example] Resolución
> Espera 2-3 minutos adicionales antes de intentar reconectar. Es normal.

---

### Error 4.5 — `Resolve-DnsName` no encuentra el registro SRV de Kerberos

> [!bug] Cuándo se produce
> Al ejecutar el Paso 4 de verificación del DNS.

> [!caution] ¿Hay que preocuparse?
> **Sí.** Es uno de los errores más críticos del proyecto. Sin el DNS correcto, el dominio no resolverá nombres y ningún cliente podrá unirse.

> [!example] Resolución
> 1. Ejecuta `Get-Service DNS` y confirma que está `Running`.
> 2. Revisa `Get-DnsClientServerAddress -InterfaceAlias "*BOOCHANLAB*" -AddressFamily IPv4` — debe apuntar a `127.0.0.1` o a la propia IP `10.10.10.10` (ambos valores son válidos, ambos apuntan al propio servidor).
> 3. Si apunta a otra cosa (por ejemplo, un DNS del `Default Switch`), corrígelo:
>    ```powershell
>    Set-DnsClientServerAddress -InterfaceAlias "[nombre del adaptador]" -ServerAddresses "127.0.0.1"
>    ```

---

## Fase 5 — Gestión de Identidades

---

### Error 5.1 — `Get-ADUser user1` devuelve error "Cannot find an object"

> [!bug] Cuándo se produce
> Al verificar el Punto de Control de la Fase 5.

> [!example] Resolución
> Ejecuta `Get-ADUser -Filter *` para listar todos los usuarios del dominio y localizar errores de nombre o de OU. Revisa que el `-Path` usado en `New-ADUser` no tenga un error tipográfico en la notación DN.

---

### Error 5.2 — "The password does not meet the length, complexity, or history requirement"

> [!bug] Cuándo se produce
> Al crear un usuario con `New-ADUser` con una contraseña que no cumple la política de complejidad de AD.

> [!info] ¿Hay que preocuparse?
> No. Usa una contraseña con mayúsculas, minúsculas, números y símbolos, como `P@ssw0rd`.

---

### Error 5.3 — "An attempt was made to add an object to the directory with a name that is already in use"

> [!bug] Cuándo se produce
> Al intentar crear un usuario o grupo que ya fue creado en un intento anterior de esta fase.

> [!info] ¿Hay que preocuparse?
> No. Solo hay que eliminar el objeto existente y volver a crearlo.

> [!example] Resolución
> ```powershell
> Remove-ADUser user1 -Confirm:$false
> Remove-ADUser user2 -Confirm:$false
> Remove-ADGroup Policia -Confirm:$false
> Remove-ADGroup Bomberos -Confirm:$false
> ```
> Después vuelve a ejecutar los pasos de creación desde el principio.

---

### Error 5.4 — "Insufficient access rights to perform the operation"

> [!bug] Cuándo se produce
> Al ejecutar cualquier cmdlet `New-AD*`.

> [!example] Resolución
> La sesión de PowerShell no se está ejecutando como Administrador, o el usuario no tiene privilegios de Admins. del dominio. Abre PowerShell con "Ejecutar como administrador" y confirma la sesión.

---

### Error 5.5 — `New-ADOrganizationalUnit` falla con "already exists"

> [!bug] Cuándo se produce
> Al crear las OUs del Paso 1, si ya existen de una ejecución anterior.

> [!example] Resolución
> Comprueba antes con `Get-ADOrganizationalUnit -Filter 'Name -eq "Departamentos"'`, o continúa sin volver a crearla.

---

## Fase 6 — Almacenamiento con Cuotas (FSRM)

---

### Error 6.1 — `Get-FsrmQuota` da error "The specified path does not exist"

> [!bug] Cuándo se produce
> Se aplicó la cuota antes de crear la carpeta, o hay un error tipográfico en la ruta.

> [!example] Resolución
> Verifica con `Test-Path "C:\ShareData\Prueba1"` y repite `New-FsrmQuota` con la ruta correcta.

---

### Error 6.2 — El cmdlet `New-FsrmQuotaTemplate` no se reconoce

> [!bug] Cuándo se produce
> Al intentar crear la plantilla de cuota en el Paso 3.

> [!example] Resolución
> El rol FSRM no está instalado o el módulo no se ha importado. Ejecuta `Get-WindowsFeature FS-Resource-Manager` para confirmar la instalación e `Import-Module FileServerResourceManager`.

---

### Error 6.3 — Un usuario sigue escribiendo por encima de 5 GB en la carpeta

> [!bug] Cuándo se produce
> Tras aplicar la cuota, si el límite no bloquea la escritura.

> [!example] Resolución
> Se aplicó una plantilla con `-SoftLimit`, o la carpeta tiene otra cuota distinta aplicada encima. Ejecuta `Get-FsrmQuota -Path "C:\ShareData\Prueba1" | Select SoftLimit, Size` y confirma que `SoftLimit` es `False`.

---

### Error 6.4 — `New-FsrmQuota` da error "A quota already exists for this path"

> [!bug] Cuándo se produce
> Al aplicar la cuota, si ya se aplicó en un intento anterior.

> [!example] Resolución
> Ejecuta `Set-FsrmQuota -Path "C:\ShareData\Prueba1" -Template "Limite5GB-Estricto"` para actualizarla, o `Remove-FsrmQuota` y vuelve a crearla.

---

## Fase 7 — Seguridad Avanzada (NTFS y Access-Based Enumeration)

---

### Error 7.1 — `user2` sigue viendo `Prueba3` en el Explorador

> [!bug] Cuándo se produce
> Tras activar ABE, el usuario sin permisos sigue viendo la carpeta protegida.

> [!caution] ¿Hay que preocuparse?
> **Sí.** Es el fallo central de esta fase — invalida toda la protección.

> [!example] Resolución
> El permiso NTFS del grupo `Bomberos` (o de un grupo genérico como "Usuarios autenticados") no se eliminó antes de aplicar ABE. Ejecuta `icacls "C:\ShareData\Prueba3"` y revisa que solo aparezcan `Policia`, `Administradores` y `SYSTEM`. Si aparece otro grupo con acceso, quítalo con `icacls "C:\ShareData\Prueba3" /remove:g "Grupo"`.

---

### Error 7.2 — `user1` ve la carpeta pero no puede entrar ni crear archivos

> [!bug] Cuándo se produce
> Tras aplicar permisos NTFS y crear el recurso compartido.

> [!example] Resolución
> El permiso a nivel de recurso compartido (share) no incluye a `Policia`, o el permiso NTFS quedó en solo lectura. Revisa `Get-SmbShareAccess "Prueba3"` y confirma `FullAccess` para `BOOCHANLAB\Policia`; revisa también que el permiso NTFS sea `M` (Modify), no `R` (Read).

---

### Error 7.3 — `New-SmbShare` da error "The parameter is incorrect" con `-FolderEnumerationMode`

> [!bug] Cuándo se produce
> Al crear el recurso compartido con ABE en el Paso 2.

> [!example] Resolución
> Error tipográfico en el valor del parámetro (debe ser exactamente `AccessBased` o `Unrestricted`). Revisa la sintaxis exacta con `Get-Help New-SmbShare -Parameter FolderEnumerationMode`.

---

### Error 7.4 — `icacls /inheritance:r` deja la carpeta sin ningún acceso, ni siquiera para el Administrador

> [!bug] Cuándo se produce
> Al romper la herencia sin encadenar inmediatamente el `/grant` para Administradores y SYSTEM.

> [!example] Resolución
> Vuelve a ejecutar el Paso 1 completo, en el orden indicado: primero conceder acceso a Administradores/SYSTEM, después tocar cualquier otro permiso.

---

## Fase 8 — Integración del Cliente (Windows 11)

---

### Error 8.1 — "No se encuentra el dominio" al unirse

> [!bug] Cuándo se produce
> Al intentar unir la VM cliente al dominio en el Paso 3.

> [!caution] ¿Hay que preocuparse?
> **Sí.**

> [!example] Resolución
> Revisa el Paso 0.1 de la Fase 8: el Adaptador de red 1 de la VM cliente debe estar conectado a `vSwitch-BOOCHANLAB`, exactamente igual que en el servidor. Consulta también el Error 0.2 de esta guía.

---

### Error 8.2 — "No se encuentra el dominio" aunque la red parece bien

> [!bug] Cuándo se produce
> El adaptador de red está correcto pero el DNS del cliente apunta al adaptador de `Default Switch` en lugar de al servidor.

> [!example] Resolución
> Comprueba que el DNS preferido del adaptador conectado a `vSwitch-BOOCHANLAB` es `10.10.10.10` (Paso 1 de la Fase 8). Verifica con:
> ```powershell
> nslookup BOOCHANLAB.LOCAL
> ```
> Debe devolver `10.10.10.10`.

---

### Error 8.3 — "Error de relación de confianza" al autenticarse

> [!bug] Cuándo se produce
> Desfase horario (Clock Skew) superior a 5 minutos entre cliente y servidor — muy típico en Hyper-V tras reanudar una VM que estuvo apagada o en estado guardado varios días.

> [!warning] ¿Hay que preocuparse?
> Sí. Ningún usuario podrá autenticarse hasta que los relojes estén sincronizados.

> [!example] Resolución
> 1. Abre PowerShell **como Administrador**.
> 2. Fuerza la sincronización: `w32tm /resync /force`.
> 3. Si persiste, comprueba la hora del servidor: dentro del servidor, ejecuta `Get-Date` y compárala con la del cliente.

---

### Error 8.4 — La unidad de red `Z:` desaparece al reiniciar Windows

> [!bug] Cuándo se produce
> El mapeo de la unidad no se marcó como persistente.

> [!info] ¿Hay que preocuparse?
> No.

> [!example] Resolución
> ```powershell
> net use Z: \\WindowsServer.BOOCHANLAB.LOCAL\prueba1 /user:BOOCHANLAB\user1 /persistent:yes
> ```

---

### Error 8.5 — RSAT no se descarga / se queda "buscando actualizaciones"

> [!bug] Cuándo se produce
> El adaptador conectado a `Default Switch` de la VM cliente no está conectado o no tiene salida a internet.

> [!example] Resolución
> Comprueba que el Adaptador de red 2 está conectado en `Configuración de la VM → Adaptador de red` y que el host tiene internet.

---

### Error 8.6 — Las dos VMs no se ven entre sí aunque ambas tienen un adaptador "interno"

> [!bug] Cuándo se produce
> El cliente está conectado a un conmutador interno distinto (por ejemplo, uno creado por error) en lugar de `vSwitch-BOOCHANLAB`.

> [!example] Resolución
> Corrígelo en `Hyper-V Manager → Configuración de la VM → Adaptador de red → Conmutador virtual`: selecciona `vSwitch-BOOCHANLAB`, el mismo que usa el servidor. Ver también Error 0.2.

---

### Error 8.7 — `Add-Computer` falla con "No se puede contactar con el dominio"

> [!bug] Cuándo se produce
> Al ejecutar el Paso 3 de unión al dominio.

> [!example] Resolución
> Igual que los errores 8.1/8.2: fallo de conectividad o de DNS hacia `10.10.10.10`. Verifica primero con `nslookup BOOCHANLAB.LOCAL` y `Test-Connection 10.10.10.10` antes de reintentar la unión.

---

## Auditoría Final — Hardening

---

### Error F.1 — Te quedas fuera del servidor al aplicar `DefaultInboundAction Block`

> [!bug] Cuándo se produce
> Si estás conectado por RDP o PowerShell remoto desde una IP que no está dentro de `10.10.10.0/24` ni `10.20.20.0/24` (por ejemplo, si te conectaste directamente desde el host sin pasar por `vSwitch-BOOCHANLAB` ni por el túnel) y aplicas la política de bloqueo por defecto en el perfil de Dominio.

> [!caution] ¿Hay que preocuparse?
> **Sí**, aunque en Bloque 3 (Windows en local) el rescate siempre está disponible: puedes recuperar el acceso abriendo la ventana **`Conectar...`** de la VM en Hyper-V Manager e iniciando sesión localmente, sin depender de ningún mecanismo de red.

> [!example] Resolución
> 1. Abre la ventana de la VM `WindowsServer` en Hyper-V Manager (`Conectar...`) e inicia sesión con el `Administrator` del dominio.
> 2. Revisa las reglas activas:
>    ```powershell
>    Get-NetFirewallRule -DisplayName "AD DS*" | Select-Object DisplayName, Enabled, Direction, Action
>    ```
> 3. Añade o corrige la regla que falte, por ejemplo si necesitas permitir tu rango:
>    ```powershell
>    New-NetFirewallRule -DisplayName "Rescate temporal" -Direction Inbound -RemoteAddress [tu-rango] -Action Allow -Protocol TCP -LocalPort 3389
>    ```
> 4. Antes de volver a aplicar la política de bloqueo, verifica siempre desde qué IP estás conectado con `quser` o `Get-NetTCPConnection -State Established` en el propio servidor.

---

### Error F.2 — Reenvío de puertos (NAT estático) olvidado en el `Default Switch`

> [!bug] Cuándo se produce
> Si en algún momento del proyecto configuraste una regla de reenvío de puertos (`Add-NetNatStaticMapping` o `netsh interface portproxy`) en el `Default Switch` del servidor para administrarlo cómodamente desde el host, y la olvidas revisar en el cierre de seguridad.

> [!warning] ¿Hay que preocuparse?
> Sí, es la única "puerta trasera" real que puede haber quedado abierta en un laboratorio local — el equivalente a una regla mal cerrada en el Security Group de la nube.

> [!example] Resolución
> Revisa en el host si existe algún NAT estático configurado: `Get-NetNatStaticMapping` (si usaste NAT de Hyper-V) o las reglas de `netsh interface portproxy show all`. Elimina cualquiera que ya no necesites, y documenta las que mantengas.

---

*Proyecto Bloque 3 (Windows en local) — Curso 2025/2026*
