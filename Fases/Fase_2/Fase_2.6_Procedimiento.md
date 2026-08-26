## Fase 2 · Apartado 6 — 🛠️ Procedimiento práctico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Preparación Inicial del Servidor**
> 🧭 Índice de la fase: [[Fase_2]]
>
> **📍 Cuándo se lee:** **Con la VM delante.** Aquí está el trabajo.

---

> [!important] 🔌 Antes de empezar: Conéctate al servidor
> Todos los comandos de esta fase se ejecutan **dentro de tu VM `WindowsServer`**, no en tu PC físico (el host de Hyper-V). Puedes trabajar directamente en la ventana de **Conexión** de Hyper-V Manager (`Conectar...` sobre la VM), o bien, si ya tienes red funcionando, abrir PowerShell en tu PC físico y usar PowerShell Remoto:
> ```powershell
> Enter-PSSession -ComputerName 10.10.10.10 -Credential (Get-Credential)
> ```
> Sustituye por el usuario administrador que creaste durante la instalación de Windows Server en la Fase 1.
>
> > [!tip] 💡 ¿Consola de Hyper-V o PowerShell Remoto?
> > La consola de Hyper-V (`Conectar...`) siempre funciona, incluso si la red todavía no está bien configurada — es la única opción viable en los primeros pasos de esta fase, antes de fijar la IP. PowerShell Remoto es más cómodo (puedes copiar y pegar comandos largos desde tu propio editor) pero requiere que el conmutador interno ya esté operativo y el firewall lo permita. Si tienes dudas de cuál usar, empieza siempre por la consola de Hyper-V.

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`b3-2-preparacion-inicial-del-servidor.md`) con su estructura, vacía.
> 2. **Léete los 5 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Paso 1: Renombrar el Equipo
> Abre PowerShell **como Administrador** dentro de la VM (clic derecho sobre el icono de PowerShell → `Ejecutar como administrador`).
>
> > [!info] 📚 Diccionario de Comandos: Para entender la sintaxis exacta y ver ejemplos de los cmdlets de red y sistema que usaremos en esta fase, consulta el [[Diccionario_Comandos_Sistema]].
>
> ```powershell
> # Comprueba el nombre actual (genérico, tipo WIN-XXXXXXXXXXX)
> $env:COMPUTERNAME
>
> # Renombra el equipo y reinicia para aplicar el cambio
> Rename-Computer -NewName "WindowsServer" -Restart
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`Rename-Computer`:** Cambia el nombre del equipo tanto a nivel NetBIOS como en la configuración de red interna de Windows. A diferencia de Linux (donde bastaba editar `/etc/hostname` y aplicar sin reiniciar), Windows **exige un reinicio completo** para que el nuevo nombre se propague a todos los servicios del sistema.
> > - **`-Restart`:** Evita el paso manual de reiniciar tú mismo; la VM se reiniciará automáticamente en cuanto el cmdlet aplique el cambio.
> >
> > La VM tardará uno o dos minutos en reiniciarse. Vuelve a conectarte con la consola de Hyper-V cuando termine.

> [!example] Paso 2: Configuración de la Identidad de Red (IP Estática)
> Tras el reinicio, vuelve a abrir PowerShell como Administrador. Primero identifica qué adaptador de red corresponde al conmutador interno `vSwitch-BOOCHANLAB`:
> ```powershell
> # Lista todos los adaptadores de red con su índice (ifIndex) y estado
> Get-NetAdapter
> ```
> > [!tip] 💡 ¿Qué adaptador anoto si aparecen varios?
> > Verás **dos adaptadores distintos**, uno por cada conmutador virtual conectado a la VM:
> > - El conectado a `vSwitch-BOOCHANLAB` → sin IP asignada todavía, o con una IP APIPA tipo `169.254.x.x`. **Es el que usaremos.**
> > - El conectado a `Default Switch` → con una IP dinámica asignada por el NAT de Hyper-V, típicamente `172.x.x.x`. No lo toques, ya funciona por DHCP y da salida a internet.
> >
> > Si tienes dudas de cuál es cuál, compara los nombres de conmutador en `Configuración` de la VM en Hyper-V Manager con la columna `InterfaceDescription` de la salida anterior.
>
> Anota el valor de `ifIndex` del adaptador correcto (por ejemplo, `4`) y úsalo en el siguiente comando:
> ```powershell
> # Sustituye 4 por el ifIndex real de tu adaptador conectado a vSwitch-BOOCHANLAB
> New-NetIPAddress -InterfaceIndex 4 -IPAddress 10.10.10.10 -PrefixLength 24
> ```
>
> > [!caution] ⚠️ Si el comando devuelve un error de "objeto ya existe"
> > Si ya habías intentado fijar una IP antes y algo falló a medias, `New-NetIPAddress` puede quejarse de que el objeto ya existe. Elimina la IP anterior antes de reintentar:
> > ```powershell
> > Remove-NetIPAddress -InterfaceIndex 4 -Confirm:$false
> > New-NetIPAddress -InterfaceIndex 4 -IPAddress 10.10.10.10 -PrefixLength 24
> > ```
>
> Ahora fija el DNS de ese mismo adaptador a `127.0.0.1` — el propio servidor:
> ```powershell
> Set-DnsClientServerAddress -InterfaceIndex 4 -ServerAddresses "127.0.0.1"
> ```
>
> > [!important] 💡 ¿Por qué apuntar el DNS a `127.0.0.1` si todavía no hay servicio DNS instalado?
> > Es una preparación deliberada para la Fase 4. Cuando promociones el servidor a Controlador de Dominio con `Install-ADDSForest -InstallDNS`, el propio asistente instalará y activará el servicio **DNS Server** en esta misma máquina. Dejar el adaptador ya apuntando a `127.0.0.1` desde ahora evita un paso de reconfiguración posterior y refuerza la idea de que, en un dominio Active Directory, **el Controlador de Dominio se consulta siempre a sí mismo** para resolver nombres del dominio — el mismo principio que en Bloque 2 (Ubuntu en local) se lograba con `chattr +i` sobre `resolv.conf`. Hasta la Fase 4, este ajuste no tiene efecto práctico (todavía no hay ningún servicio DNS escuchando en el `127.0.0.1` de esta VM), pero deja el terreno preparado.
>
> Verifica la configuración aplicada:
> ```powershell
> Get-NetIPAddress -InterfaceIndex 4 -AddressFamily IPv4
> Get-DnsClientServerAddress -InterfaceIndex 4
> ```

> [!example] Paso 3 (Opcional, justificado): Activar Escritorio Remoto
> A partir de ahora vas a administrar el servidor con mucha frecuencia. Si prefieres trabajar desde una ventana de Escritorio Remoto en lugar de la consola de Hyper-V (más cómoda para copiar/pegar y usar varias ventanas), actívalo:
> ```powershell
> # Habilita las conexiones de Escritorio Remoto
> Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
>
> # Habilita la regla de firewall correspondiente
> Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
> ```
> > [!tip] 💡 ¿Es esto imprescindible?
> > No. Es totalmente opcional y no afecta a ninguna fase posterior del proyecto. Lo justificamos aquí porque, a diferencia de SSH en Linux (que ya viene instalado y activo por defecto tras marcar la casilla en el instalador), Windows Server **no tiene ningún servicio de administración remota activo de fábrica** salvo que lo actives explícitamente. Si prefieres seguir trabajando siempre desde la consola de Hyper-V, puedes saltarte este paso sin ningún problema.
> >
> > **Nota de seguridad:** en un entorno de producción real, activar RDP siempre debe ir acompañado de restringir el acceso por IP o por VPN (como harás en la Fase 3). En este laboratorio interno, `vSwitch-BOOCHANLAB` ya aísla el tráfico de la red del instituto.

> [!example] Paso 4: Instalación de Actualizaciones de Windows Update
> Antes de instalar cualquier rol crítico como AD DS (Fase 4), parchea el sistema. El módulo `PSWindowsUpdate` no viene instalado por defecto; lo instalamos desde el repositorio oficial de PowerShell Gallery (usa el `Default Switch`, que da salida a internet):
> ```powershell
> # Instala el proveedor NuGet si el sistema lo solicita
> Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
>
> # Instala el módulo de gestión de Windows Update
> Install-Module -Name PSWindowsUpdate -Force
>
> # Busca e instala todas las actualizaciones disponibles, reiniciando si hace falta
> Get-WindowsUpdate -Install -AcceptAll -AutoReboot
> ```
>
> > [!caution] ⚠️ Este proceso puede tardar bastante
> > Dependiendo de cuántas actualizaciones haya pendientes desde la imagen ISO original, este paso puede tardar entre 10 y 40 minutos, e incluir uno o varios reinicios automáticos (por el parámetro `-AutoReboot`). Es normal. No apagues la VM manualmente durante este proceso.
> >
> > **Si `Install-Module` falla por falta de conexión:** comprueba que el adaptador `Default Switch` está conectado (`Configuración de la VM → Redes` en Hyper-V Manager) y que puedes hacer `Test-Connection 8.8.8.8` desde dentro de la VM. El conmutador interno `vSwitch-BOOCHANLAB` (`10.10.10.10`) **no** da salida a internet por diseño — solo el `Default Switch` lo hace.
>
> Cuando termine, verifica que no quedan actualizaciones pendientes:
> ```powershell
> Get-WindowsUpdate
> ```
> Si la lista sale vacía, el sistema está al día.

> [!example] Paso 5: Verificación Final de Identidad y Red
> Confirma que todo quedó correctamente aplicado:
> ```powershell
> # Debe devolver: WindowsServer
> $env:COMPUTERNAME
>
> # Debe mostrar 10.10.10.10/24 en el adaptador de vSwitch-BOOCHANLAB
> Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -like "10.10.10.*" }
> ```

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_2.5_Fundamento_Teorico]] | [[Fase_2]] | [[Fase_2.7_Resolucion_Problemas]] |
