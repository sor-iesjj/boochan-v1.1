## Fase 3 · Apartado 4 — 🎯 ¿Dónde estamos?

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Conectividad VPN (WireGuard para Windows)**
> 🧭 Índice de la fase: [[Fase_3]]
>
> **📍 Cuándo se lee:** **Antes de empezar.** De dónde vienes y a dónde llegas.

---

> [!info] Vienes de Fase 2
> Completaste la preparación inicial del servidor: se llama `WindowsServer`, tiene la IP estática `10.10.10.10` en el conmutador interno `vSwitch-BOOCHANLAB`, y está parcheado con Windows Update. Ahora tienes un servidor limpio, identificado y accesible en esa red interna.

> [!warning] El Problema... ¿o no?
> En las versiones cloud de este proyecto (Azure/AWS), esta fase resuelve un problema real: el servidor tiene una IP pública expuesta a todo internet, y sin VPN cualquier bot podría intentar entrar por fuerza bruta al puerto de administración remota. **Aquí, en tu laboratorio local con Hyper-V, ese problema físicamente no existe:** tu servidor vive dentro de un conmutador interno (`vSwitch-BOOCHANLAB`), aislado de internet y de la red del instituto por diseño — nadie fuera de tu propio PC puede ni siquiera verlo, y mucho menos atacarlo desde internet.

> [!success] Objetivo de esta Fase (y por qué la hacemos igualmente)
> Vamos a instalar **WireGuard para Windows** igualmente, aunque no exista una amenaza real de internet que blindar. ¿Por qué? Porque el objetivo pedagógico de esta fase no es "protegerte de internet" sino **aprender a construir y verificar un túnel VPN cifrado punto a punto** — una habilidad profesional que se necesita tanto si el otro extremo está a un clic (como aquí) como si está a miles de kilómetros (como en las versiones cloud). Cuando más adelante crees la VM cliente Windows 11 en el mismo conmutador interno, ese cliente se conectará al servidor **a través de este túnel WireGuard**, no directamente por `10.10.10.10` — replicando exactamente el mismo modelo de seguridad "Zero Trust" que usarías en un entorno real, aunque técnicamente pudieras saltártelo por estar en la misma red virtual.

> [!tip] Hoja de Ruta
> 1. Instalar la aplicación oficial de WireGuard en el servidor
> 2. Generar pares de llaves criptográficas (servidor + cliente) desde la interfaz gráfica o con `wg.exe`
> 3. Crear el túnel del lado servidor, con el rango de túnel `10.20.20.0/24`
> 4. Preparar la configuración del lado cliente (la usará la futura VM Windows 11, o un cliente de prueba mientras tanto)
> 5. Activar el túnel y verificar con `ping 10.20.20.1` desde el cliente
> 6. Restringir el acceso administrativo remoto para que solo llegue a través del túnel (`10.20.20.1`)
>
> **Resultado Final:** Servidor accesible de forma preferente a través del túnel VPN cifrado. Modelo de seguridad profesional aplicado, aunque el "peligro" real de esta red aislada sea mínimo.
> **Siguiente:** Fase 4 (Dominio) — promocionar Windows Server a Controlador de Dominio con AD DS. Ahora que hay conexión VPN cifrada, puedes instalar servicios críticos.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_3.3_Obligaciones_Grabacion]] | [[Fase_3]] | [[Fase_3.5_Fundamento_Teorico]] |
