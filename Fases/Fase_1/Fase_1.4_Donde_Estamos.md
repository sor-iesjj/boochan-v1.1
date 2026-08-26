## Fase 1 · Apartado 4 — 🎯 ¿Dónde estamos?

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Infraestructura Virtual Local (Hyper-V)**
> 🧭 Índice de la fase: [[Fase_1]]
>
> **📍 Cuándo se lee:** **Antes de empezar.** De dónde vienes y a dónde llegas.

---

> [!info] El Punto de Partida
> No vienes de una fase anterior — esta es la base. En Bloque 4 · Azure y Bloque 4 · AWS alquilabas un servidor en la nube (Azure/AWS). En **Bloque 3 (Windows en local)** vas a construir el mismo servidor, pero **dentro de tu propio ordenador**, usando **Hyper-V**, la tecnología de virtualización que ya trae integrada Windows, para crear "ordenadores dentro del ordenador".

> [!warning] El Problema
> No siempre hay presupuesto (ni conexión a Internet fiable en el aula) para tener una cuenta cloud por alumno. Además, entender cómo funciona la virtualización *local* — la que corre en tu propio hardware — es la base sobre la que luego se entiende la virtualización *en la nube*. Antes de "alquilar" un ordenador virtual a Microsoft o Amazon, tienes que entender cómo se crea uno tú mismo.

> [!success] Objetivo de esta Fase
> Crear una **máquina virtual en Hyper-V** llamada `WindowsServer`, con Windows Server 2025 instalado, con dos conmutadores virtuales (uno para salir a Internet, otro para hablar con la futura VM cliente de Windows 11) y una dirección IP fija en `10.10.10.10`. Este servidor será, en las próximas fases, tu controlador de dominio Active Directory (rol AD DS nativo, sin Samba).

> [!tip] Hoja de Ruta
> 1. Verificar edición de Windows 11 y activar la característica Hyper-V
> 2. Descargar la ISO de evaluación de Windows Server 2025
> 3. Crear el conmutador virtual interno `vSwitch-BOOCHANLAB` y darle IP al host
> 4. Crear la máquina virtual `WindowsServer` con RAM, CPU y disco dimensionados para un portátil de aula
> 5. Conectar los dos conmutadores: `Default Switch` (Internet) + `vSwitch-BOOCHANLAB` (red aislada)
> 6. Instalar Windows Server 2025 desde la ISO, con IP estática `10.10.10.10/24`
> 7. Conocer el nombre de dominio de todo el proyecto: `BOOCHANLAB.LOCAL`
> 8. Verificar que la VM arranca, tiene red, y responde a `ping` desde tu ordenador
>
> **Resultado Final:** Un servidor virtual local con Windows Server 2025, listo, accesible desde tu equipo, y aislado de la red del instituto.
> **Siguiente:** Fase 2 (Purga y Preparación del Entorno) — limpiaremos el servidor de configuración innecesaria y le daremos su identidad de dominio.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_1.3_Obligaciones_Grabacion]] | [[Fase_1]] | [[Fase_1.5_Fundamento_Teorico]] |
