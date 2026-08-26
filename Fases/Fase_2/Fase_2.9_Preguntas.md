## Fase 2 · Apartado 9 — ❓ Preguntas críticas

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Preparación Inicial del Servidor**
> 🧭 Índice de la fase: [[Fase_2]]
>
> **📍 Cuándo se lee:** **Después de la instantánea.** Trabajo de mesa, en tu entrada.

---

> [!help] Preguntas Críticas (Autoevaluación)
> 1. ¿Por qué en Windows Server no hace falta "purgar" nada, a diferencia de Ubuntu Server en Bloque 2 (Ubuntu en local)?
> 2. ¿Qué ocurre si promocionas el servidor a Controlador de Dominio (Fase 4) sin haberlo renombrado antes? ¿Por qué es tan importante hacerlo en este orden?
> 3. ¿Por qué configuramos el DNS del adaptador a `127.0.0.1` en esta fase, si el servicio DNS todavía no existe?
> 4. ¿Qué diferencia hay conceptualmente entre `Default Switch` y `vSwitch-BOOCHANLAB`? Relaciónalo con el NAT y la Red Solo Anfitrión de VirtualBox en Bloque 2 (Ubuntu en local).
> 5. 🔬 **Reto práctico:** Ejecuta `Get-NetIPConfiguration` y compara la salida con `Get-NetIPAddress`. ¿Qué información adicional aporta el primer comando (puerta de enlace, DNS) que el segundo no muestra directamente?
> 6. 🔬 **Reto práctico:** Antes de fijar la IP estática, ¿qué tipo de dirección tenía el adaptador de `vSwitch-BOOCHANLAB` (pista: revisa si empezaba por `169.254`)? Busca qué significa una IP APIPA y por qué aparece cuando no hay ni DHCP ni configuración manual.

---

> [!danger] ⚠️ Las respuestas van en la ENTRADA, no en un documento aparte
> Estas preguntas demuestran que has **entendido** lo que has hecho, y no solo que has sabido copiar comandos. Se contestan **con tus palabras**. Una fase con el procedimiento perfecto y las preguntas en blanco está **incompleta**.

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_2.8_Punto_de_Control]] | [[Fase_2]] | [[Fase_2.10_Auditoria_y_Cierre]] |
