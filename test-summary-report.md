
# Resumen de Auditoría QA — CruciWord (Pre-despliegue)

- **Fecha de cierre:** 2026-12-29
- **Entorno probado:** Local (`192.168.100.70:8000`, Chrome escritorio y celular; caché `cruciword-static-v69`)
- **Alcance:** Flujo principal offline-first, temas, aulas/roles, teclado, selector de crucigramas, generador de tablero, sincronización e instalación PWA.

## Estado de ejecución
- **Matriz:** 10 casos (`TC-01` a `TC-10`).
- **Bugs abiertos:** 11 (`BUG-01` a `BUG-11`), con capturas en `evidencia/` y notas en `cw-notas-exploratorias.md`.
- **Bloqueantes:** 1 (`BUG-01` — cruces apretados/encimados y barra horizontal en escritorio).

## Decisión de pase
**NO-GO** para despliegue hasta resolver `BUG-01`. El núcleo offline-first y los topes de aulas/roles respondieron bien, pero el generador de tablero sigue produciendo intersecciones inválidas.

## Próximos pasos
1. Corregir `BUG-01` y revalidar `TC-07`.
2. Resolver `BUG-04` (regresión de *Edición domingo*), `BUG-09`/`BUG-11` (ajustes visuales en móvil) y `BUG-10` (visibilidad de listas en invitado).
3. Repetir smoke test tras el despliegue en Render + Neon.

## Orden de corrección recomendado

1. **Bloqueante (obligatorio para pasar a `GO`):**
   - `BUG-01` (`TC-07`): corregir los cruces apretados/encimados en el generador de tableros y eliminar la barra de desplazamiento horizontal en escritorio.

2. **Alta / Regresiones y experiencia móvil:**
   - `BUG-10` (`TC-04`): ocultar o bloquear el bloque *Listas de palabras* en modo invitado en celular.
   - `BUG-04` (`TC-02`): restaurar el tema *Edición domingo* (regresión visual respecto de *Papel crema*).
   - `BUG-09` (`TC-02`): ajustar el encabezado en celular para que `CRUCIWORD` entre completo sin cortar la letra `D`.
   - `BUG-07` (`TC-04`): aclarar en el mensaje de error cuando un aula alcanza el tope de 10 alumnos.
   - `BUG-08` (`TC-08`): mostrar qué partidas están pendientes por sincronizar y permitir sincronizar o descartar.

3. **Baja / Pulido y consistencia:**
   - `BUG-03` (`TC-06`): unificar el comportamiento de apertura entre *Listas globales* y el botón `JUGAR AHORA`.
   - `BUG-02` (`TC-10`): revisar o explicar por qué `INSTALAR APP` no tiene efecto en entorno local.
   - `BUG-05` (`TC-09`): alinear etiquetas y desplegables en *PACK Y BLOQUE*.
   - `BUG-06` (`TC-05`): sumar una ayuda breve para que se entienda qué hace el botón `CAMBIAR`.
   - `BUG-11` (`TC-09`): ajustar el margen inferior en celular para que el botón `AYUDA` no tape el acordeón.
```[cite: 3]

---

**Qué hacés ahora en 3 pasos:**
1. Reemplazá el contenido de esos dos archivos en `D:\LABURO 26\cruciword-QA-Manual\`.
2. Asegurate de no incluir archivos `.ods` en la carpeta del commit.
3. Subí todo al repo de GitHub con `git add .` → `git commit -m "chore(qa): add CruciWord pre-deploy manual audit (NO-GO)"` → `git push`.