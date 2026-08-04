## Fase 1 · Apartado 10 — 🏁 Auditoría y cierre

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Infraestructura Virtual Local (Hyper-V)**
> 🧭 Índice de la fase: [[Fase_1]]
>
> **📍 Cuándo se lee:** **Lo último.** No pases a la fase siguiente sin repasarlo.

---

> [!caution] 🛑 Qué se audita en esta fase
> Que la VM de Windows Server **existe, arranca y es alcanzable**, con Hyper-V correctamente habilitado y la red del laboratorio operativa. Si algo de esto falla, todo lo que construyas encima —el dominio, el cliente— fallará sin dar un error que apunte aquí.

> [!success] ✅ Checklist final

> - [ ] Windows 11 del equipo confirmado como Pro, Enterprise o Education (no Home).
> - [ ] Característica Hyper-V activada (o verificada ya activa) y equipo reiniciado.
> - [ ] ISO de evaluación de Windows Server 2025 descargada.
> - [ ] Conmutador virtual interno `vSwitch-BOOCHANLAB` creado.
> - [ ] IP `10.10.10.1/24` asignada al adaptador `vEthernet (vSwitch-BOOCHANLAB)` en el host.
> - [ ] VM `WindowsServer` creada (Generación 2), 4096 MB RAM, 2 vCPU, disco de 64 GB (VHDX, expansión dinámica).
> - [ ] Adaptador 1 de la VM conectado a `Default Switch` (Internet).
> - [ ] Adaptador 2 de la VM conectado a `vSwitch-BOOCHANLAB` (red interna).
> - [ ] Windows Server 2025 Standard (Desktop Experience) instalado.
> - [ ] IP estática `10.10.10.10/24` configurada en el adaptador de `vSwitch-BOOCHANLAB` dentro de la VM.
> - [ ] Nombre NetBIOS (`BOOCHANLAB`) y Realm (`BOOCHANLAB.LOCAL`) anotados para las próximas fases.
> - [ ] `ping google.com` funciona desde dentro de la VM.
> - [ ] `ping 10.10.10.10` funciona desde tu ordenador (host).

> **Siguiente paso:** Fase 2 — Purga y Preparación del Entorno, donde revisaremos la configuración inicial de Windows Server (nombre de host, actualizaciones, roles innecesarios) y prepararemos el terreno para el rol AD DS.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_1.9_Preguntas]] | [[Fase_1]] | **Fase 2** |
