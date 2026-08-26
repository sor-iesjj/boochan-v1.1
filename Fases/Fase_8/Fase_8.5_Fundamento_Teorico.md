## Fase 8 · Apartado 5 — 📚 Fundamento teórico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Integración del Cliente (Windows 11)**
> 🧭 Índice de la fase: [[Fase_8]]
>
> **📍 Cuándo se lee:** **Antes de teclear.** Los conceptos que necesitas.

---

> [!abstract] 1. Dos VMs, un mismo conmutador virtual interno
> A diferencia de un despliegue en la nube (donde el cliente Windows sería un PC físico del aula conectándose por Internet y VPN), aquí **el cliente Windows 11 es otra máquina virtual** dentro del mismo Hyper-V que el servidor. Ambas VMs comparten exactamente el mismo **conmutador virtual interno `vSwitch-BOOCHANLAB`** — el que ya creaste en la Fase 1 (tipo Interno, host con IP `10.10.10.1/24` en `vEthernet (vSwitch-BOOCHANLAB)`, servidor con IP `10.10.10.10/24`) — un cable de red virtual que conecta servidor, cliente y tu propio ordenador (host). Esto es clave porque los equipos de Consellería de las aulas no dan permisos de administrador sobre el sistema físico (el host): todo lo que se pueda tocar o romper debe vivir *dentro* de las VMs, nunca en el host.

> [!important] 2. ¿Por qué esta vez NO hace falta VPN?
> En Bloque 4 (Azure y AWS) (servidor en la nube), el cliente Windows estaba en un PC físico distinto, conectado a Internet, y necesitaba el túnel WireGuard para "entrar" en la red privada del servidor. Aquí no: el cliente Windows 11 **ya vive dentro del mismo conmutador `vSwitch-BOOCHANLAB` que el servidor** (`10.10.10.0/24`), así que hablan directamente, sin cifrado adicional ni túnel de por medio. El túnel WireGuard (`10.20.20.1` / `10.20.20.2`) que configuraste en fases anteriores sigue existiendo — pero es para el acceso *remoto* de administración desde tu equipo host, no para que el cliente de dominio funcione.

> [!warning] 3. Sincronización Horaria (NTP)
> Kerberos (el sistema de tickets) utiliza marcas de tiempo para evitar ataques. Si el reloj del PC y el del Servidor varían más de **5 minutos (Clock Skew)**, la comunicación se cortará por seguridad y no podrás iniciar sesión. Esto es especialmente fácil que ocurra en Hyper-V: las VMs apagadas o guardadas (*saved state*) pierden la noción del tiempo real y hay que forzar la resincronización al arrancarlas.

> [!important] 4. DNS: El Guía de la Red
> Windows debe usar el DNS del servidor (`10.10.10.10`) para poder encontrar al "Rey" (el Controlador de Dominio, que en Windows Server además es el propio servidor DNS del dominio). Si usa el DNS que le entregue por DHCP el adaptador `Default Switch` (que apunta a Internet), jamás encontrará el servidor `BOOCHANLAB.LOCAL`.

### 📖 Diccionario de Conceptos Clave

> [!quote] Integración de Clientes
> - **Unirse al Dominio:** Proceso de registrar un ordenador cliente en la base de datos central del Directorio Activo (creando su cuenta de equipo).
> - **Clock Skew:** El desfase de tiempo máximo permitido por seguridad (300 segundos = 5 minutos).
> - **RSAT:** Herramientas de administración remota para gestionar el dominio Windows Server desde la interfaz gráfica de Windows 11.
> - **Add-Computer:** Cmdlet de PowerShell que une un equipo a un dominio Active Directory.
> - **`vSwitch-BOOCHANLAB` (Conmutador Virtual Interno):** Conmutador virtual de Hyper-V creado en la Fase 1, tipo *Interno* (Internal), que crea una red privada entre el host y las VMs que se conectan a él — no sale a Internet por sí solo, pero sí es visible desde el host (adaptador `vEthernet (vSwitch-BOOCHANLAB)`, IP `10.10.10.1/24`).
> - **`Default Switch`:** Conmutador virtual que Hyper-V crea automáticamente al instalarse, con NAT integrado hacia la red del host — da salida a Internet a cualquier VM conectada a él.

---

### 🖥️ Creación de la VM Cliente (Hyper-V)

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`b3-8-integracion-del-cliente-windows-11.md`) con su estructura, vacía.
> 2. **Léete los 6 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Paso 0: Crear la máquina virtual Windows 11
> Antes de tocar nada de dominio, necesitas una segunda VM. Ábrela así, desde el **Administrador de Hyper-V** (o con PowerShell):
>
> 1. En Hyper-V Manager, botón derecho sobre el host → **Nuevo** → **Máquina virtual**.
> 2. **Nombre:** `Cliente-Windows11`.
> 3. **Generación:** **Generación 2** (requerida por Windows 11, que exige UEFI y Secure Boot).
> 4. **Memoria:** `4096 MB` (4 GB). Es el mínimo razonable para que Windows 11 no vaya "a tirones" dentro de una VM; si tu equipo host tiene 16 GB o más, puedes subir a 6144 MB. Puedes dejar activada la memoria dinámica con un mínimo de 2048 MB.
> 5. **Procesadores virtuales:** 2 vCPU (Windows 11 exige al menos 2 núcleos lógicos para instalarse).
> 6. **Configuración de redes (asistente):** en el paso de red del asistente, conecta el primer adaptador a **`vSwitch-BOOCHANLAB`** (el segundo lo añadirás a mano en el Paso 0.1, el asistente solo permite uno).
> 7. **Disco duro virtual:** crea uno nuevo, formato `.vhdx`, tamaño **40 GB** (expansión dinámica, no ocupa los 40 GB reales hasta que se necesiten — importante si tu disco del host anda justo de espacio).
> 8. **Opciones de instalación:** "Instalar un sistema operativo desde un archivo de imagen de arranque" → selecciona la ISO de Windows 11.
> 9. Al terminar el asistente, antes de arrancar la VM, ve a **Configuración de la VM → Seguridad** y comprueba que **Secure Boot** está activado (plantilla "Microsoft Windows") y que **TPM virtual** está habilitado — Windows 11 los exige para instalarse.
> 10. Arranca la VM e instala el sistema con una **cuenta local** (no uses cuenta Microsoft — así evitas depender de Internet durante la instalación; en el asistente de configuración de Windows 11 usa `Sin conexión a internet para la instalación (I don't have internet)` si es necesario).
>
> > [!tip] 💡 ¿Por qué 4 GB de RAM y 40 GB de disco?
> > Es la configuración mínima recomendada por Microsoft para Windows 11 (4 GB RAM / 64 GB disco), ajustada a la baja en disco porque en este laboratorio no vamos a instalar software pesado adicional — solo el sistema, RSAT y las herramientas de red. Si tu equipo host tiene recursos de sobra, generosidad extra en RAM (6-8 GB) hace que la experiencia sea más fluida.

> [!example] Paso 0.1: Configurar los dos adaptadores de red de la VM
> Con la VM apagada, ve a **Configuración de la VM → Agregar hardware → Adaptador de red** (para añadir el segundo) y configura **dos adaptadores** en total:
>
> | Adaptador | Conmutador virtual | Para qué sirve |
> | :--- | :--- | :--- |
> | **Adaptador de red 1** | **`vSwitch-BOOCHANLAB`** — el mismo conmutador interno que ya creaste en la Fase 1 | Hablar con el servidor: dominio, DNS, SMB, Kerberos |
> | **Adaptador de red 2** | **`Default Switch`** — el conmutador NAT que Hyper-V crea de fábrica | Salida a Internet: activación de Windows, Windows Update, descarga de RSAT |
>
> > [!important] ⚠️ Selecciona exactamente `vSwitch-BOOCHANLAB` y `Default Switch`, no crees conmutadores nuevos
> > No hace falta crear ningún conmutador nuevo ni inventar un nombre propio: en el desplegable "Conmutador virtual" del Adaptador de red 1, elige **`vSwitch-BOOCHANLAB`** — el mismo conmutador interno que configuraste manualmente en la Fase 1 y al que ya está conectado el servidor `WindowsServer`. En el Adaptador de red 2, elige **`Default Switch`**, el que ya viene preinstalado con Hyper-V. Al compartir exactamente el mismo conmutador interno, servidor, cliente y tu propio ordenador (a través de `vEthernet (vSwitch-BOOCHANLAB)`) se ven entre sí sin ningún paso adicional. Usar un conmutador distinto al de la Fase 1 (por ejemplo, crear uno nuevo "por probar") es el error más habitual de esta fase — el cliente se instalaría bien, pero jamás encontraría al servidor.
>
> > [!tip] 💡 ¿Por qué añadimos `Default Switch` si el proyecto es "todo local"?
> > Decisión de diseño: sin salida a Internet, Windows 11 no puede activarse, no puede descargar actualizaciones ni instalar las **RSAT** (Paso 8, más abajo, requiere descargar un paquete desde los servidores de Microsoft). El adaptador conectado a `Default Switch` resuelve esto sin comprometer la seguridad del laboratorio: `Default Switch` usa NAT, una salida *unidireccional* — nadie desde fuera puede entrar hacia la VM a través de él salvo que configures explícitamente un reenvío de puertos, cosa que no vamos a hacer en el cliente. El tráfico de dominio (DNS, Kerberos, SMB) sigue viajando exclusivamente por el adaptador conectado a `vSwitch-BOOCHANLAB`, nunca por `Default Switch`.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_8.4_Donde_Estamos]] | [[Fase_8]] | [[Fase_8.6_Procedimiento]] |
