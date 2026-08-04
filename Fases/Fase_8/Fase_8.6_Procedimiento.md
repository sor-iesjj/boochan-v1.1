## Fase 8 · Apartado 6 — 🛠️ Procedimiento práctico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Integración del Cliente (Windows 11)**
> 🧭 Índice de la fase: [[Fase_8]]
>
> **📍 Cuándo se lee:** **Con la VM delante.** Aquí está el trabajo.

---

> [!example] Paso 1: Configuración de IP y DNS en Windows
> Con Windows 11 ya instalado y arrancado, configura el adaptador conectado a `vSwitch-BOOCHANLAB` con una IP fija dentro del rango del servidor:
>
> 1. Haz clic en el icono de **Red** de la barra de tareas → **"Configuración de red e Internet"**.
> 2. Verás dos adaptadores Ethernet (uno por cada tarjeta de red virtual). Identifica el que corresponde al conmutador interno — normalmente el que no tiene salida a Internet — y haz clic en **"Editar"** junto a "Asignación de IP".
> 3. Cambia "Automático (DHCP)" a **"Manual"**, activa **IPv4** e introduce:
>    - **Dirección IP:** `10.10.10.20`
>    - **Máscara de subred:** `255.255.255.0` (equivalente a `/24`)
>    - **Puerta de enlace:** déjala en blanco (no la necesitas para este adaptador; la salida a Internet la da el otro adaptador, el de `Default Switch`)
>    - **DNS preferido:** `10.10.10.10`
>    - **DNS alternativo:** déjalo vacío en este adaptador
> 4. Pulsa **"Guardar"**.
>
> > [!tip] 💡 Configuración equivalente por PowerShell
> > Si prefieres hacerlo por línea de comandos (como Administrador), identifica primero el índice del adaptador correcto con `Get-NetAdapter` y luego:
> > ```powershell
> > New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.10.20 -PrefixLength 24
> > Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 10.10.10.10
> > ```
> > Sustituye `"Ethernet 2"` por el nombre real del adaptador conectado a `vSwitch-BOOCHANLAB` (compruébalo con `Get-NetAdapter`, verás dos adaptadores Ethernet listados).
>
> > [!tip] 💡 ¿Por qué IP fija y no DHCP?
> > El rol AD DS de este proyecto no está configurado con el rol DHCP adicional (ver Fases 1-7). Por eso asignamos la IP manualmente. Si en una fase anterior activaste el rol DHCP en el servidor, puedes usarlo, pero asegúrate de que la IP resultante siga en el rango `10.10.10.0/24` y de fijar el DNS a `10.10.10.10`.
>
> > [!tip] 💡 Verifica que el DNS funciona
> > Abre PowerShell y ejecuta:
> > ```powershell
> > nslookup BOOCHANLAB.LOCAL
> > ```
> > Si devuelve la IP `10.10.10.10`, el DNS está funcionando. Si dice "no se encuentra el servidor" o "tiempo de espera agotado", revisa que el adaptador conectado a `vSwitch-BOOCHANLAB` esté bien configurado (Paso 0.1) y que el servidor esté encendido.

> [!example] Paso 2: Sincronización de Tiempo
> Ejecuta este comando en **PowerShell como Administrador**:
>
> *(Para abrirlo como Administrador: pulsa `Windows + X` → "Terminal de Windows (Administrador)" o busca "PowerShell" en el menú inicio, clic derecho → "Ejecutar como administrador")*
>
> > [!info] 📚 Diccionario de Comandos: Recuerda que también tienes explicados los comandos vitales de Windows (`w32tm`, `nslookup`, `Add-Computer`) en el [[Diccionario_Comandos_Sistema]].
>
> ```powershell
> w32tm /resync /force
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`w32tm`:** Es la herramienta de gestión del tiempo de Windows. El parámetro `/resync /force` obliga al PC a emparejar su reloj con el del Controlador de Dominio inmediatamente, ignorando cualquier restricción.
>
> > [!caution] ⚠️ VMs apagadas o en estado guardado
> > Si dejaste la VM del cliente apagada o con el estado guardado durante días, su reloj interno se habrá quedado "congelado" en el momento de pararla. Al reanudarla, ejecuta este paso sin falta antes de intentar unirte al dominio.

> [!example] Paso 3: Unión al Dominio
> Puedes hacerlo de dos formas equivalentes. Se recomienda la de PowerShell, más rápida y menos propensa a errores de clic:
>
> **Opción A — PowerShell (recomendada):**
> ```powershell
> Add-Computer -DomainName "BOOCHANLAB.LOCAL" -Credential BOOCHANLAB\Administrator -Restart
> ```
> Te pedirá la contraseña del `Administrator` del dominio (`P@ssw0rd`) en una ventana emergente. Al confirmarla, la VM se une al dominio y se reinicia automáticamente.
>
> **Opción B — Interfaz gráfica:**
> 1. Abre **Configuración** (tecla `Windows + I`).
> 2. Ve a **Cuentas** → **Acceso profesional o educativo** → **Conectar** → **"Unir este dispositivo a un dominio local de Active Directory"**.
> 3. Introduce el nombre de dominio: `BOOCHANLAB.LOCAL`
> 4. Introduce credenciales: `Administrator` y `P@ssw0rd`
> 5. Si aparece el mensaje **"Bienvenido al dominio BOOCHANLAB"**, el proceso ha sido correcto.
> 6. **Reinicia el equipo** cuando te lo pida. Este paso es obligatorio.
>
> > [!important] 💡 El reinicio es obligatorio
> > Sin reiniciar, Windows no aplica los cambios del dominio. Al volver a encender el PC, en la pantalla de inicio de sesión verás la opción de iniciar sesión con un usuario del dominio.

> [!example] Paso 4: Primer Inicio de Sesión con Usuario del Dominio
> > [!caution] ⚠️ El servidor debe estar encendido y `vSwitch-BOOCHANLAB` conectado
> > Al iniciar sesión con `BOOCHANLAB\user1`, Windows necesita contactar con el servidor en `10.10.10.10` para validar las credenciales. Comprueba que la VM `WindowsServer` está arrancada y que el adaptador conectado a `vSwitch-BOOCHANLAB` del cliente sigue conectado (icono de red sin aspa roja) antes de introducir el usuario y la contraseña.
>
> En la pantalla de inicio de sesión de Windows, introduce las credenciales del usuario del dominio. Fíjate en el formato correcto:
>
> - **Usuario:** `BOOCHANLAB\user1`  *(el nombre NetBIOS del dominio, una barra invertida `\`, y el nombre de usuario)*
> - **Contraseña:** `P@ssw0rd`
>
> > [!warning] ⚠️ La barra invertida `\`, no la barra normal `/`
> > La barra invertida se escribe con la tecla que tiene el símbolo `\` en tu teclado (normalmente junto al `Intro` o junto al `0`). Si usas la barra normal `/`, no funcionará.

> [!example] Paso 5: Instalación de RSAT (Herramientas de Administración)
> RSAT permite gestionar usuarios y grupos del dominio directamente desde Windows 11, con una interfaz gráfica. Requiere el adaptador conectado a `Default Switch` activo (Paso 0.1) para descargar el paquete desde Internet. Instálalo así:
>
> **Opción A — Características opcionales (gráfico):**
> 1. Ve a **Configuración** → **Aplicaciones** → **Características opcionales**.
> 2. Haz clic en **"Ver características"**.
> 3. Busca `RSAT` en el cuadro de búsqueda.
> 4. Instala **"RSAT: Herramientas de Servicios de dominio de Active Directory y Lightweight Directory"**.
> 5. Pulsa **"Instalar"** y espera a que termine.
>
> **Opción B — PowerShell (como Administrador):**
> ```powershell
> Get-WindowsCapability -Name RSAT.ActiveDirectory* -Online | Add-WindowsCapability -Online
> ```
>
> Una vez instalado, encontrarás las herramientas buscando **"Usuarios y equipos de Active Directory"** en el menú Inicio.

> [!example] Paso 6: Mapeo de Carpetas de Red
> Con el usuario del dominio iniciado, conecta las carpetas del servidor como si fueran discos locales. Abre **PowerShell** o el **Símbolo del sistema** y ejecuta:
> ```cmd
> net use Z: \\WindowsServer.BOOCHANLAB.LOCAL\prueba1 /user:BOOCHANLAB\user1
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`Z:`**: Asigna una letra de unidad libre (como un disco duro más).
> > - **`\\WindowsServer.BOOCHANLAB.LOCAL\prueba1`**: Es la ruta UNC (la dirección de la carpeta en la red). Usamos el nombre del servidor en lugar de la IP para que Windows use Kerberos (el sistema de tickets seguro) en lugar de un protocolo más antiguo y menos fiable (NTLM).
> > - **`/user:BOOCHANLAB\user1`**: Especifica con qué identidad del dominio queremos entrar.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_8.5_Fundamento_Teorico]] | [[Fase_8]] | [[Fase_8.7_Resolucion_Problemas]] |
