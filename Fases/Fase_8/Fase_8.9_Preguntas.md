## Fase 8 · Apartado 9 — ❓ Preguntas críticas

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Integración del Cliente (Windows 11)**
> 🧭 Índice de la fase: [[Fase_8]]
>
> **📍 Cuándo se lee:** **Después de la instantánea.** Trabajo de mesa, en tu entrada.

---

> [!help] Preguntas Críticas (Autoevaluación)
> 1. ¿Por qué en este proyecto el cliente Windows no necesita el túnel WireGuard para unirse al dominio, a diferencia de Bloque 4 (Azure y AWS)?
> 2. ¿Qué sucede técnica y exactamente si hay más de 5 minutos de diferencia horaria entre cliente y servidor?
> 3. ¿Para qué sirven las herramientas **RSAT** en esta infraestructura, y por qué necesitas el adaptador conectado a `Default Switch` para instalarlas?
> 4. ¿Qué riesgo de seguridad existiría si, en lugar de un segundo adaptador conectado a `Default Switch`, hubieras usado un único adaptador de tipo "Externo" (*External Switch*) conectado directamente a la red física del centro?
> 5. 🔬 **Reto práctico:** Con `user1` iniciado en Windows, crea un archivo de texto en la unidad `Z:` (por ejemplo `prueba_user1.txt`). Sin cerrar Windows, entra al servidor por RDP o PowerShell remoto (puedes hacerlo desde el propio host a través del túnel WireGuard) y comprueba el archivo en la ruta compartida `prueba1`. ¿Ves el archivo? ¿Qué usuario y permisos NTFS aparecen como propietario? ¿Coincide con lo que configuraste en la Fase 5?
> 6. 🔬 **Reto práctico:** Con `user1` logueado y la unidad `Z:` mapeada, **desconecta el Adaptador de red 1** (`vSwitch-BOOCHANLAB`) de la VM cliente desde Hyper-V Manager (Configuración de la VM → Adaptador de red 1 → Ninguno, o desmarca la conexión de red en el menú rápido de la VM), sin cerrar sesión de Windows. Intenta abrir un archivo de la unidad `Z:`. ¿Qué error aparece? ¿Qué diferencia hay con lo que le pasaría a un usuario real de empresa cuya "carpeta compartida desaparece" por caerse la VPN?

---

> [!danger] ⚠️ Las respuestas van en la ENTRADA, no en un documento aparte
> Estas preguntas demuestran que has **entendido** lo que has hecho, y no solo que has sabido copiar comandos. Se contestan **con tus palabras**. Una fase con el procedimiento perfecto y las preguntas en blanco está **incompleta**.

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_8.8_Punto_de_Control]] | [[Fase_8]] | [[Fase_8.10_Auditoria_y_Cierre]] |
