# Auditoría QA Manual — CruciWord (Ronda 1: Pre-despliegue)

Este repositorio reúne la documentación de la **Ronda 1 de testing manual** de **CruciWord** en entorno local (escritorio y celular, caché `cruciword-static-v69`), con alcance en el flujo offline-first, temas, aulas/roles, teclado, selector de crucigramas, generador de tablero, sincronización e instalación PWA. La gestión de listas de 5 columnas (`admin`/`teacher`) quedó fuera de esta pasada. Estado actual: **`NO-GO`** hasta corregir `BUG-01`.

### Índice de archivos

* `cruciword-test-matrix.csv` — Matriz con los 10 casos de prueba (`TC-01` a `TC-10`).
* `bugs/planilla-bugs.csv` — Registro y prioridad de los 11 bugs abiertos (`BUG-01` a `BUG-11`).
* `evidencia/` — Capturas de respaldo de escritorio y móvil.
* `cw-notas-exploratorias.md` — Notas de recorrido inicial y cierre de la pasada.
* `test-summary-report.md` — Resumen ejecutivo, decisión `NO-GO` y orden de corrección recomendado.

### Próximos pasos

Una vez resueltos los hallazgos, seguirá la **revalidación post-fix (Ronda 2)** y el **smoke test** en el entorno desplegado (**Render + Neon**).