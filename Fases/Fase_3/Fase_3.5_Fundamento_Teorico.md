## Fase 3 · Apartado 5 — 📚 Fundamento teórico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Conectividad VPN (WireGuard para Windows)**
> 🧭 Índice de la fase: [[Fase_3]]
>
> **📍 Cuándo se lee:** **Antes de teclear.** Los conceptos que necesitas.

---

> [!abstract] 1. Seguridad en Profundidad, incluso cuando "no hace falta"
> En una empresa real nunca confías en que una red sea segura solo por estar "dentro de las cuatro paredes". Este principio se llama **Defensa en Profundidad**: cada capa (red aislada, VPN, autenticación, cifrado) protege aunque las demás fallen. Aquí, el conmutador interno `vSwitch-BOOCHANLAB` de Hyper-V ya te da una capa de aislamiento; WireGuard añade una segunda capa de cifrado y autenticación mutua **por si acaso** — y, sobre todo, para que practiques la técnica que usarás en un despliegue real.

> [!info] 2. ¿Qué es WireGuard? (y qué cambia en Windows respecto a Linux)
> A diferencia de protocolos antiguos (como OpenVPN), WireGuard funciona a muy bajo nivel del sistema operativo. En Linux se integra directamente en el Kernel; en **Windows**, la aplicación oficial `WireGuard.exe` incluye su propio driver de red (`wireguard.dll` / `Tunnel Service`) que consigue un rendimiento equivalente, gestionado a través de una interfaz gráfica o de `wireguard.exe /installtunnelservice`. Utiliza **criptografía de curva elíptica**, asegurando que los datos viajen por un canal 100% blindado — sea ese canal un cable transatlántico o, como en tu caso, un conmutador virtual dentro de tu propio PC.

> [!important] 3. Intercambio de Llaves
> El servidor y el cliente se reconocen mediante un intercambio de llaves:
> *   **Llave Pública:** Se puede compartir (es como la dirección de tu casa).
> *   **Llave Privada:** Es el secreto absoluto. Solo quien posee la llave privada puede descifrar el tráfico que le llega.

> [!note] 4. Dos redes, dos propósitos: no confundas `10.10.10.0/24` con `10.20.20.0/24`
> En este proyecto conviven dos rangos de IP distintos y no deben mezclarse:
> *   **`10.10.10.0/24`** — el conmutador interno `vSwitch-BOOCHANLAB` "físico" de Hyper-V (servidor = `10.10.10.10`). Es el cable de red virtual.
> *   **`10.20.20.0/24`** — la red virtual del **túnel WireGuard** (servidor = `10.20.20.1`, cliente = `10.20.20.2`). Es un cable dentro del cable: una capa de cifrado que viaja encapsulada dentro de la primera.
> Usar rangos claramente distintos es una buena práctica profesional: cuando veas una IP `10.20.20.x` en un log, sabrás al instante que ese tráfico pasó por el túnel cifrado.

### 📖 Diccionario de Conceptos Clave

> [!quote] Terminología VPN
> - **Cifrado Asimétrico:** Sistema que usa una llave para cerrar (pública) y otra distinta para abrir (privada).
> - **Túnel (.conf / Tunnel):** El "cerebro" o archivo maestro que define la red virtual y quién puede entrar en ella. En la app de Windows se llama simplemente "Túnel" y se edita desde la interfaz gráfica.
> - **Peer:** Cada uno de los extremos de la conexión (el servidor y la futura VM cliente Windows 11 son "Peers").
> - **Endpoint:** La dirección donde un peer escucha conexiones. En cloud es una IP pública; aquí es la IP del conmutador interno del servidor (`10.10.10.10`).
> - **Tunnel Service:** El servicio de Windows que WireGuard instala para mantener el túnel activo incluso sin sesión de usuario iniciada, similar a `systemctl enable wg-quick@wg0` en Linux.

---

### 🔓 Firewall Local: por qué aquí no hay "Security Group" que configurar

> [!info] Sin NSG, sin Security Group... sin nada que abrir en un portal cloud
> En Bloque 4 · Azure (Azure) y Bloque 4 · AWS (AWS) esta sección se dedicaba a abrir el puerto 51820/UDP en el firewall del proveedor cloud (NSG o Security Group). **En tu laboratorio local no existe ese firewall perimetral**: el conmutador interno de Hyper-V no filtra tráfico entre el host y las VMs que lo comparten, así que el paquete UDP de WireGuard llega sin obstáculos de un extremo a otro. No tienes ningún portal que abrir.
>
> > [!tip] 💡 Verificación rápida: ¿tiene Windows Server su propio firewall activo?
> > Windows Server incluye el **Firewall de Windows Defender**, activo por defecto en los tres perfiles de red (Dominio, Privado, Público). A diferencia de Ubuntu (donde `ufw` viene desactivado de serie), aquí **sí** puede bloquear el tráfico entrante de WireGuard si no se abre una regla. Comprueba el estado:
> > ```powershell
> > Get-NetFirewallProfile | Select-Object Name, Enabled
> > ```
> > Si los perfiles están `True` (activos, lo normal), necesitarás crear una regla específica para el puerto UDP de WireGuard, como verás en el Paso 2.

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`b3-3-conectividad-vpn-wireguard-para-windows.md`) con su estructura, vacía.
> 2. **Léete los 5 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Al terminar: restringe el acceso administrativo remoto para que pase por el túnel
> Una vez que el túnel VPN funcione y hayas comprobado el `ping 10.20.20.1`, aplica **Zero Trust**: restringe el Escritorio Remoto (o PowerShell Remoto) para que solo escuche en la interfaz del túnel, no en el conmutador interno directo.
>
> **En el servidor:** crea una regla de firewall que permita RDP (puerto 3389) únicamente desde el rango del túnel, y bloquea el acceso directo desde `10.10.10.0/24`:
> ```powershell
> # Elimina/deshabilita el acceso RDP directo desde la red interna sin túnel
> New-NetFirewallRule -DisplayName "Bloquear RDP directo (sin VPN)" -Direction Inbound -Protocol TCP -LocalPort 3389 -RemoteAddress 10.10.10.0/24 -Action Block
>
> # Permite RDP explícitamente solo desde el rango del túnel WireGuard
> New-NetFirewallRule -DisplayName "Permitir RDP vía túnel WireGuard" -Direction Inbound -Protocol TCP -LocalPort 3389 -RemoteAddress 10.20.20.0/24 -Action Allow
> ```
>
> > [!caution] ⚠️ No cierres tu única puerta antes de verificar
> > No apliques este cambio hasta que hayas comprobado el `ping 10.20.20.1` funcionando desde el cliente. Si bloqueas el acceso directo por `10.10.10.0/24` antes de que el túnel esté probado y operativo, te quedarás sin forma de administrar el servidor remotamente — tendrás que recuperar el acceso desde la propia consola de Hyper-V.
>
> A partir de este momento **todas tus conexiones de administración remota usarán la IP del túnel**, no la del conmutador interno:
> ```powershell
> mstsc /v:10.20.20.1
> ```

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_3.4_Donde_Estamos]] | [[Fase_3]] | [[Fase_3.6_Procedimiento]] |
