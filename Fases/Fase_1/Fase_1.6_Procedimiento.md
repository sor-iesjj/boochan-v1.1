## Fase 1 · Apartado 6 — 🛠️ Procedimiento práctico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Infraestructura Virtual Local (Hyper-V)**
> 🧭 Índice de la fase: [[Fase_1]]
>
> **📍 Cuándo se lee:** **Con la VM delante.** Aquí está el trabajo.

---

> [!danger] ⚠️ LÉEME ANTES DE EMPEZAR: requisitos bloqueantes
> - **Windows 11 Home NO sirve.** Hyper-V solo está disponible en Windows 11 **Pro, Enterprise o Education**. Si tu equipo del aula tiene Home, esta práctica **no es viable en ese equipo** — avisa al profesor.
> - Activar Hyper-V requiere **permisos de administrador** del sistema operativo y provoca un **reinicio** del equipo.
> - El equipo necesita tener la **virtualización por hardware (VT-x en Intel, AMD-V en AMD)** activada en la BIOS/UEFI. En equipos de aula gestionados centralizadamente, esto a veces está bloqueado — si Hyper-V no se activa o la VM no arranca, es la primera sospechosa.
> - **Si Hyper-V ya está activado** en el equipo (pregunta al profesor o comprueba si aparece "Administrador de Hyper-V" en el menú de inicio): perfecto, salta directamente al Paso 2.
> - **Si no tienes permisos de administrador y Hyper-V no está activado:** no intentes saltarte los permisos. La solución pasa por que el departamento de informática del centro lo active de antemano en las imágenes de los equipos del aula, o que se use un equipo personal con permisos completos.

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`b3-1-infraestructura-virtual-local-hyper-v.md`) con su estructura, vacía.
> 2. **Léete los 10 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Paso 1: Activar la característica Hyper-V (solo si NO está ya activada)
> 1. Comprueba primero que tu Windows 11 es **Pro, Enterprise o Education**: `Configuración → Sistema → Acerca de` → mira el apartado "Especificaciones de Windows".
> 2. Abre **`Panel de control → Programas → Activar o desactivar las características de Windows`** (o busca "Activar características de Windows" en el menú Inicio).
> 3. Marca la casilla **`Hyper-V`** (con todas sus subcasillas: Herramientas de administración de Hyper-V y Plataforma de Hyper-V).
> 4. Pulsa `Aceptar` y espera a que Windows aplique los cambios.
> 5. **Reinicia el equipo** cuando te lo pida — es obligatorio, Hyper-V no queda activo hasta el reinicio.
> 6. Tras reiniciar, busca en el menú Inicio **`Administrador de Hyper-V`** y ábrelo. Si ves la consola con tu equipo listado en el panel izquierdo, la activación ha ido bien.
>
> > [!tip] 💡 Alternativa por PowerShell (como administrador)
> > Si lo prefieres, puedes activar Hyper-V con una sola línea, ejecutada en PowerShell **como administrador**:
> > ```powershell
> > Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
> > ```
> > También pedirá reiniciar el equipo al finalizar.

> [!example] Paso 2: Descarga de la ISO de Windows Server 2025
> 1. Entra en el **Centro de evaluación de Microsoft** (`microsoft.com/es-es/evalcenter`) y busca **Windows Server 2025**.
> 2. Descarga la **ISO de evaluación (180 días)** en español — es totalmente funcional y suficiente para todo el itinerario Bloque 3 (Windows en local).
> 3. Guarda el archivo `.iso` descargado en una carpeta que recuerdes (por ejemplo, `Descargas` o una carpeta específica del proyecto). Pesa varios GB — la descarga puede tardar según la conexión del aula.
>
> > [!warning] ⚠️ No confundas Windows Server con Windows 11
> > Asegúrate de que el nombre del archivo contiene "Server" y "2025". No descargues por error una ISO de Windows 11 (esa es para la futura VM cliente, en una fase posterior).

> [!example] Paso 3: Crear el conmutador virtual interno `vSwitch-BOOCHANLAB`
> Antes de crear la VM, prepara la red interna. Abre **`Administrador de Hyper-V`**:
> 1. En el panel derecho, pulsa **`Administrador de conmutadores virtuales...`**.
> 2. Selecciona el tipo **`Interno` (Internal)** y pulsa **`Crear conmutador virtual`**.
> 3. Ponle el nombre **EXACTO** `vSwitch-BOOCHANLAB` (mayúsculas y minúsculas tal cual — todas las fases siguientes y la VM cliente usarán este mismo nombre, un error de tecleo aquí rompe la coherencia del proyecto).
> 4. Pulsa `Aplicar` y `Aceptar`.
>
> > [!warning] ⚠️ Asigna IP fija al adaptador que aparece en tu host
> > Al crear el conmutador interno, Windows crea automáticamente en **tu propio ordenador (host)** un adaptador de red nuevo llamado `vEthernet (vSwitch-BOOCHANLAB)`. A diferencia de VirtualBox, este conmutador **no trae DHCP propio**, así que hay que asignarle una IP fija a mano:
> >
> > **Opción A — Panel de Control:**
> > 1. `Panel de control → Redes e Internet → Centro de redes y recursos compartidos → Cambiar configuración del adaptador`.
> > 2. Localiza `vEthernet (vSwitch-BOOCHANLAB)`, clic derecho → `Propiedades` → `Protocolo de Internet versión 4 (TCP/IPv4)` → `Propiedades`.
> > 3. Configura IP manual: **Dirección IP:** `10.10.10.1` · **Máscara de subred:** `255.255.255.0` · deja la puerta de enlace y el DNS en blanco.
> >
> > **Opción B — PowerShell (como administrador), más rápida:**
> > ```powershell
> > New-NetIPAddress -InterfaceAlias "vEthernet (vSwitch-BOOCHANLAB)" -IPAddress 10.10.10.1 -PrefixLength 24
> > ```
> >
> > Con esto, `10.10.10.1` pasa a ser la IP de tu propio ordenador (el host) dentro de esa red privada — la usarás al final para hacer ping al servidor.

> [!example] Paso 4: Creación de la Máquina Virtual `WindowsServer`
> En `Administrador de Hyper-V`, con tu equipo seleccionado en el panel izquierdo:
> 1. Panel derecho → **`Nuevo → Máquina virtual...`** → se abre el asistente.
> 2. Rellena el asistente con estos valores:
>
> | Campo | Valor | Por qué |
> | :--- | :--- | :--- |
> | **Nombre** | `WindowsServer` | Coherencia con el resto de fases y con V2/V3 |
> | **Ubicación** | La que sugiera Hyper-V por defecto (o una carpeta con espacio libre) | Evita problemas de rutas con espacios o discos llenos |
> | **Generación** | `Generación 2` | Compatible con arranque UEFI, requisito de Windows Server 2025 |
> | **Memoria de inicio (RAM)** | `4096 MB` (4 GB), **desmarcando** "Usar memoria dinámica" en este momento inicial | Ver nota de dimensionado abajo |
> | **Configuración de red** | Déjalo en `No conectado` por ahora (lo conectaremos manualmente en el Paso 5, mejor con la VM apagada) | Evita errores en el asistente rápido |
> | **Disco duro virtual** | Crear uno nuevo, `64 GB`, formato **VHDX**, **de expansión dinámica** | 64 GB da margen para el sistema, el rol AD DS, DNS y los ficheros de prácticas, sin reservar de golpe espacio que no se usa |
> | **Opciones de instalación** | `Instalar un sistema operativo desde un archivo de imagen de arranque` → selecciona el `.iso` descargado en el Paso 2 | Permite el arranque asistido del instalador de Windows Server |
>
> 3. Antes de finalizar, revisa el resumen y pulsa **`Finalizar`**.
> 4. Con la VM ya creada pero **apagada**, entra en sus **`Configuración`** → **`Procesador`** y ajusta:
>
> | Campo | Valor | Por qué |
> | :--- | :--- | :--- |
> | **Número de procesadores virtuales** | `2 vCPU` | Suficiente para instalación y prácticas de AD DS; no bloquea al host |
>
> > [!important] 💡 Nota de dimensionado: por qué 4 GB de RAM y 64 GB de disco, y no menos
> > A diferencia de Bloque 2 (Ubuntu en local) (Ubuntu, que empezaba con 2 GB), aquí partimos de **4096 MB** desde el primer momento porque Windows Server 2025 con Desktop Experience, más el rol AD DS que instalarás en una fase posterior, se queda corto de forma casi inmediata con menos memoria — te ahorras tener que subirla a mitad de itinerario. El disco de **64 GB** también es mayor que en la versión Ubuntu (que usaba 20 GB): la propia instalación de Windows Server con interfaz gráfica ocupa bastante más que un Ubuntu Server headless, y hay que dejar margen para actualizaciones y roles.
> > Si tu equipo del aula tiene 8 GB de RAM totales o menos, cierra el resto de aplicaciones (navegador, editor...) antes de encender esta VM — 4 GB dedicados a la VM más el propio Windows 11 del host puede ir muy justo en un equipo de 8 GB.
> > Podrás ajustar la RAM más adelante apagando la VM y editando `Configuración → Memoria` — Hyper-V, igual que VirtualBox, no permite cambiar la memoria de inicio con la VM encendida (salvo que actives memoria dinámica, algo que no usamos en este itinerario para mantener el comportamiento predecible).

> [!example] Paso 5: Configuración de Red — dos conmutadores virtuales
> Con la VM `WindowsServer` creada pero **aún apagada**, entra en sus **`Configuración`**:
>
> 1. En el panel izquierdo verás un **`Adaptador de red`** ya creado por el asistente (el que dejamos en "No conectado" en el Paso 4). Selecciónalo y en **`Conmutador virtual`**, elige **`Default Switch`**. Pulsa `Aplicar`.
> 2. Pulsa **`Agregar hardware`** en la parte superior del panel izquierdo → selecciona **`Adaptador de red`** → **`Agregar`**.
> 3. En este segundo adaptador, en **`Conmutador virtual`**, elige el que creaste en el Paso 3: **`vSwitch-BOOCHANLAB`**. Pulsa `Aplicar` y `Aceptar`.
>
> Resultado: la VM tendrá **dos adaptadores de red**, uno colgado del `Default Switch` (Internet, DHCP automático) y otro colgado de `vSwitch-BOOCHANLAB` (red interna aislada, donde configurarás la IP fija durante la instalación).
>
> > [!tip] 💡 ¿Por qué no hace falta desactivar ningún DHCP aquí?
> > En VirtualBox había que acordarse de desactivar el DHCP de la red Solo-Anfitrión para poner la IP a mano sin sorpresas. En Hyper-V, un conmutador **Interno** nunca trae DHCP propio — así que no hay nada que desactivar, simplemente configurarás la IP estática desde dentro de Windows Server en el Paso 6.

> [!example] Paso 6: Instalación de Windows Server 2025 desde la ISO
> Enciende la VM (`Iniciar`) y abre su ventana de **`Conectar`**. Hyper-V arrancará el instalador desde la ISO.
>
> 1. **Idioma y formato:** elige `Español (España)` y el diseño de teclado `Español`.
> 2. Pulsa **`Instalar ahora`**.
> 3. **Selección del sistema operativo — aquí está una decisión importante:**
>    - Elige la imagen **`Windows Server 2025 Standard (Desktop Experience)`**.
>    - No elijas la versión sin "(Desktop Experience)" — esa sería Server Core, que en este itinerario dejamos para más adelante (ver el apartado teórico "Desktop Experience o Server Core" más arriba).
> 4. Acepta los términos de licencia.
> 5. **Tipo de instalación:** `Personalizada: instalar solo Windows (avanzado)`.
> 6. **Particiones:** selecciona el disco virtual de 64 GB (aparecerá como espacio sin asignar) y pulsa `Siguiente` — el instalador crea las particiones necesarias automáticamente.
> 7. Espera a que termine la instalación y la VM se reinicie sola una o varias veces.
> 8. **Contraseña de administrador:** al primer arranque, Windows te pedirá definir la contraseña de la cuenta `Administrador`. Elige una segura y **anótala** — la necesitarás en cada práctica.
> 9. Inicia sesión con `Administrador` y la contraseña que acabas de definir.
>
> > [!tip] 💡 Windows Server activará "temporalmente" solo
> > Al usar la ISO de evaluación, Windows Server queda activo en modo evaluación durante 180 días — más que suficiente para todo el curso. No hace falta introducir ninguna clave de producto durante la instalación (pulsa "No tengo clave de producto" si te la pide).

> [!example] Paso 7: Configuración de la red interna — IP estática `10.10.10.10`
> Ya dentro de Windows Server (Escritorio → `Administrador del servidor` se abre solo):
>
> 1. Abre **`Panel de control → Redes e Internet → Centro de redes y recursos compartidos → Cambiar configuración del adaptador`**.
> 2. Verás dos adaptadores de red (uno para cada conmutador que conectaste en el Paso 5). Identifica cuál es cuál: el que tiene IP automática ya asignada (algo tipo `172.x.x.x`) es el del `Default Switch` (Internet) — **no lo toques**. El otro, sin IP o con una IP de enlace local (`169.254.x.x`), es el de `vSwitch-BOOCHANLAB`.
> 3. Clic derecho sobre el adaptador de `vSwitch-BOOCHANLAB` → `Propiedades` → `Protocolo de Internet versión 4 (TCP/IPv4)` → `Propiedades`.
> 4. Configura manualmente:
>    - **Dirección IP:** `10.10.10.10`
>    - **Máscara de subred:** `255.255.255.0`
>    - **Puerta de enlace predeterminada:** déjalo **en blanco** (esta tarjeta no da salida a Internet, para eso ya está el `Default Switch`).
>    - **Servidor DNS preferido:** déjalo en blanco por ahora (se configurará más adelante al instalar el propio DNS del dominio con el rol AD DS).
> 5. Pulsa `Aceptar` en ambas ventanas.
>
> > [!tip] 💡 También puedes hacerlo por PowerShell
> > Si prefieres la línea de comandos (abre `PowerShell como administrador` dentro de la VM), identifica primero el índice del adaptador correcto con `Get-NetAdapter`, y luego:
> > ```powershell
> > New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.10.10 -PrefixLength 24
> > ```
> > (Sustituye `"Ethernet 2"` por el nombre real que veas en `Get-NetAdapter` para el adaptador conectado a `vSwitch-BOOCHANLAB`.)

> [!example] Paso 8: El dominio de todo el proyecto — `BOOCHANLAB.LOCAL`
> No hace falta ejecutar ningún comando todavía: esta es solo información que debes **anotar y recordar**, porque la usarás en la Fase 2 y sobre todo al aprovisionar el rol AD DS.
>
> | Concepto | Valor en Bloque 3 (Windows en local) |
> | :--- | :--- |
> | **Nombre NetBIOS** | `BOOCHANLAB` |
> | **Realm (dominio completo)** | `BOOCHANLAB.LOCAL` |
> | **Nombre de la VM servidor** | `WindowsServer` |
> | **Conmutador virtual interno** | `vSwitch-BOOCHANLAB` |
> | **IP del servidor (red interna)** | `10.10.10.10` |
> | **IP de tu host en esa red** | `10.10.10.1` |
> | **Rango reservado para la futura VM cliente Windows 11** | `10.10.10.20` (se confirmará en la fase correspondiente) |
>
> Recuerda por qué usamos `.LOCAL`: es una zona reservada para redes privadas que nunca debe intentar resolverse en Internet — perfecta para un laboratorio que vive dentro de tu propio ordenador.

> [!example] Paso 9: Verificación Final de la Fase
> Con Windows Server ya instalado y con sesión iniciada:
>
> 1. **Comprueba las dos tarjetas de red.** Abre PowerShell y ejecuta:
>    ```powershell
>    ipconfig
>    ```
>    Deberías ver (al menos) dos adaptadores Ethernet con IP: uno con una IP tipo `172.x.x.x` (el del `Default Switch`) y otro con la IP fija que configuraste, `10.10.10.10` (el de `vSwitch-BOOCHANLAB`).
> 2. **Comprueba la salida a Internet** (usa el adaptador del `Default Switch`):
>    ```powershell
>    ping google.com
>    ```
>    Deberías recibir respuestas sin pérdida de paquetes.
> 3. **Desde tu propio ordenador (el host, fuera de la VM)**, abre PowerShell o `cmd` y haz ping a la IP fija del servidor:
>    ```powershell
>    ping 10.10.10.10
>    ```
>    Deberías recibir respuesta. Esto confirma que el conmutador interno funciona: tu ordenador y la VM se ven entre sí, de forma aislada de la red del instituto.
>
> > [!success] ✅ Si los tres pings responden, la Fase 1 está completa
> > VM arrancada + IP correcta en las dos tarjetas + salida a Internet + ping desde el host. Ya tienes la base sobre la que se construirá el resto del proyecto Bloque 3 (Windows en local).

---

> [!example] 🔌 Paso 10 — EJERCICIO DE VERIFICACIÓN: comprueba tu red desde fuera
> Hasta aquí has configurado la red **y has confiado en que el panel dice la verdad**. Ahora vas a comprobarlo con fuentes **externas e independientes**, que es como se hace de verdad.
>
> > [!info] ¿Qué es una API y por qué la usa un administrador?
> > Una **API** es una web hecha para que la consulte un programa en vez de una persona: en vez de devolverte una página con colores, te devuelve **datos limpios** en formato JSON.
> >
> > ¿Y para qué la quiere un administrador de sistemas? Para **comprobar desde fuera lo que desde dentro no puede ver**. Tu servidor te dirá siempre lo que él cree de sí mismo; un servicio externo te dice **lo que se ve realmente**. Y esa diferencia, cuando aparece, es justo donde está el problema que llevas dos horas buscando.
> >
> > Se consultan con **`curl`**, que ya has usado y que viene instalado en todas partes. Sin programar y sin instalar nada.
>
> **a) Verifica tu cálculo de subred.** Tu red es **`10.10.10.0/24`** (la red interna de Hyper-V que has creado).
> Primero, **a mano y sin ayuda**, escribe en tu entrada de apuntes: máscara decimal, dirección de red, broadcast, número de hosts asignables, primero y último.
> Ahora compruébalo:
> ```bash
> curl "https://networkcalc.com/api/ip/10.10.10.0/24"
> ```
> Si no coincide, **no borres tu respuesta**: déjala y explica en el vídeo dónde te equivocaste. Eso enseña más que acertar.
>
> **b) La IP pública: aquí cae el NAT.** Desde **dentro de la VM**:
> ```bash
> curl "https://api.ipify.org?format=json"
> ```
> Y ahora lo mismo **desde tu ordenador anfitrión**, en otra terminal.
>
> > [!danger] 🤔 Para y explícalo antes de seguir
> > **Sale la MISMA IP en los dos sitios.** Tu VM y tu ordenador comparten la salida a Internet.
> > ¿Por qué? Porque el adaptador **NAT** que configuraste en el Paso 4 hace exactamente eso: la VM sale **disfrazada de tu ordenador**. Para Internet, tu servidor no existe como máquina independiente.
> > **Dilo en voz alta:** ¿podría alguien de fuera conectarse a tu servidor con esa IP? ¿Por qué no?
>
> > [!question] Lo que va a tu entrada de apuntes
> > 1. ¿Coincidió tu cálculo de subred con el de la API? Si no, ¿en qué fallaste?
> > 2. ¿Cuál es la IP privada de tu servidor y cuál la pública? ¿Por qué no son la misma?
> > 3. ¿Por qué una comprobación hecha **desde el propio servidor** vale menos que una hecha desde fuera?
>
> > [!note] 📌 Para saber más
> > La teoría completa de esto está en la práctica **B1.9b — Verificar tu red con APIs públicas** del Bloque 1. Aquí lo aplicas a tu servidor de verdad.
> > Esto explica por qué en las versiones **en la nube** (V2 y V3) las cosas cambian: allí el servidor **sí** tiene IP pública propia y **sí** se puede alcanzar desde fuera. Con eso vienen las ventajas… y los problemas de seguridad.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_1.5_Fundamento_Teorico]] | [[Fase_1]] | [[Fase_1.7_Resolucion_Problemas]] |
