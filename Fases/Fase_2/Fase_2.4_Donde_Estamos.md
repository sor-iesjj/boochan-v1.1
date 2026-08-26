## Fase 2 · Apartado 4 — 🎯 ¿Dónde estamos?

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Preparación Inicial del Servidor**
> 🧭 Índice de la fase: [[Fase_2]]
>
> **📍 Cuándo se lee:** **Antes de empezar.** De dónde vienes y a dónde llegas.

---

> [!info] Vienes de Fase 1
> Creaste una máquina virtual con **Windows Server 2025** en Hyper-V, con dos conmutadores virtuales conectados: `Default Switch` (NAT integrado de Hyper-V, para salir a internet) y `vSwitch-BOOCHANLAB` (conmutador interno, host `10.10.10.1/24`, servidor `10.10.10.10/24`). La VM está encendida y accesible desde la Conexión de pantalla de Hyper-V. Pero acaba de instalarse "de fábrica": nombre genérico tipo `WIN-XXXXXXXXXXX`, sin IP fija en el conmutador interno, sin actualizaciones aplicadas.

> [!warning] El Problema
> A diferencia de Ubuntu (donde había que **purgar** Samba preinstalado), Windows Server no trae ningún servicio de directorio ni de archivos preinstalado que estorbe — el "problema" aquí es de otra naturaleza. El servidor tiene un nombre aleatorio que nadie reconocería en un log ni en una consulta DNS, no tiene IP fija en la red donde vivirá el dominio, y puede tener vulnerabilidades de seguridad sin parchear desde el día de creación de la imagen ISO.

> [!success] Objetivo de esta Fase
> **Identidad:** Renombrar el servidor a `WindowsServer`, el nombre que usará todo el proyecto Bloque 3 (Windows en local). **Red:** Fijar la IP estática `10.10.10.10/24` en el adaptador conectado a `vSwitch-BOOCHANLAB`. **Higiene:** Aplicar Windows Update para partir de un sistema parcheado antes de instalar ningún rol crítico como AD DS (Fase 4).

> [!tip] Hoja de Ruta
> 1. Conectar a la VM (consola de Hyper-V o PowerShell Remoto)
> 2. Renombrar el equipo con `Rename-Computer` a `WindowsServer`
> 3. Configurar la IP estática `10.10.10.10/24` en el adaptador de `vSwitch-BOOCHANLAB` con `New-NetIPAddress`
> 4. Apuntar el DNS del propio adaptador a `127.0.0.1` (se explica por qué, aunque el DNS real no existirá hasta la Fase 4)
> 5. (Opcional, justificado) Activar Escritorio Remoto para administración cómoda
> 6. Instalar actualizaciones de Windows Update
> 7. Reiniciar y verificar identidad y red
>
> **Resultado Final:** Servidor con nombre `WindowsServer`, IP fija `10.10.10.10` en la red interna del laboratorio, y parches de seguridad al día.
> **Siguiente:** Fase 3 (Conectividad VPN) — instalarás WireGuard para Windows para cifrar la comunicación con la futura VM cliente Windows 11.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_2.3_Obligaciones_Grabacion]] | [[Fase_2]] | [[Fase_2.5_Fundamento_Teorico]] |
