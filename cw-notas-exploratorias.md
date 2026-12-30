# Nota Exploratoria Inicial — CruciWord

- **Alcance:** Pre-despliegue Render + Neon
- **Caché observada:** cruciword-static-v69
- **Fecha:** 2026-12-28 | **Duración:** 10–15 min
- **Entorno / Modo:** Local (`iniciar-servidor.bat`, incógnito inicial; luego ventana normal para contraste)
- **Navegador:** Chrome

## Recorrido rápido
- Portada → tablero → resumen; cambio de tema (*Papel crema*, *Edición domingo*, *Pizarra nocturna*).
- *Papel crema* y *Edición domingo* se ven iguales.
- En *PACK Y BLOQUE* no se entiende qué es `BLOQUE` y hay desalineación entre etiquetas y listas desplegables (`NIVEL` pegado a `CRUCIGRAMA`).
- *LISTAS GLOBALES* es un término técnico; en *Listas globales* la selección abre el crucigrama sola y deja sin sentido a `JUGAR AHORA` (a diferencia de *Crucigramas del curso* y *Packs de práctica*).
- **Alcance real de esta pasada:** se probó creación de usuario (alta exitosa). La gestión de listas de 5 columnas (admin/teacher) queda pendiente para otra corrida.
- **Modo sin conexión (offline):** la app cargó y funcionó con normalidad sin conexión usando la caché `cruciword-static-v69`.

## Primeras impresiones (máx. 3)
1. No queda claro para qué sirve el botón `CAMBIAR` en el teclado *(función en cruces verificada; se mantiene observación por falta de ayuda visible)*.
2. El botón `INSTALAR APP` parece no funcionar.
3. El generador muestra cruces apretados/sin cierre limpio (`BUG-01`).

## Riesgo a vigilar en la matriz
- Cruces con margen/casilla negra (`BUG-01`), instalación PWA (`BUG-02`), coherencia de apertura en *Listas globales* (`BUG-03`) y caché `cruciword-static-v69`.

## Cierre de pasada (2026-12-29)
- Ronda 1 cerrada en estado **`NO-GO`** por `BUG-01` (bloqueante).
- La revisión en celular fue puntual; el exploratorio a fondo en móvil queda pendiente para **Ronda 2**.
- Se sumó `sincronizacionBien_3.png` como evidencia visual del estado final tras reconectar (mejora sugerida para Ronda 2: mostrar aviso explícito de sincronización y evaluar título colapsable).


