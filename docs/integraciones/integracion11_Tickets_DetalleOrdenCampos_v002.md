# INT-11 · Tickets · DetalleOrdenCampos · v002

- Integración: INT-11
- Versión: v002
- Repositorio / rama: `JIVMBLT/updated_code` · `main`
- SHA del commit final: `3c266e2a996afae4a707f18387eb680ee65f0cbf`
- Estado final: **COMPLETADA** (alcance parcial acordado: secciones 1 y 2; la sección 3 se trabaja en una versión posterior)

## Objetivo solicitado
Reordenar los campos del detalle del Ticket (pantalla «Detalle» abierta, por ejemplo, desde Notificaciones). En esta versión: sección 1 «Datos generales» y sección 2 «Reporte y atención». La sección 3 queda para la siguiente versión.

## Comportamiento anterior
Los campos se mostraban en una cuadrícula automática (una columna en celular), sin renglones definidos. «Tipo equipo», «Referencia zona operativa», «Tiempo llegada», «Tiempo solución» y «SLA / excede» estaban en las secciones 3 y 4.

## Comportamiento final
Sección 1 · Datos generales (cada renglón se divide en tantas columnas como campos tiene, también en celular):
1. Ticket · Folio · Estado ticket
2. Proyecto · Equipo (siguen siendo enlaces)
3. Tipo equipo · Referencia zona operativa
4. Zona · Ciudad · Prioridad

Sección 2 · Reporte y atención:
1. Fecha reporte · Hora reporte
2. Fecha llegada · Hora llegada · Tiempo llegada
3. Fecha cierre · Hora cierre · Tiempo solución
4. Técnico · SLA / excede
5. Supervisor
6. Persona que atiende
7. Ejecutivo Call Center

Cambios de etiqueta y movimientos derivados:
- «Hora solución» pasa a llamarse «Hora cierre» (mismo dato).
- Los campos movidos (Tipo equipo, Referencia zona operativa, Tiempo llegada, Tiempo solución, SLA / excede) ya no se repiten en las secciones 3 y 4.
- Sección 3 «Diagnóstico» queda con: Estatus inicial, Estatus final, Responsabilidad, Causa falla y **Zona de falla** (campo `zona_de_falla` de `tickets`, agregado en v002 inmediatamente después de Causa falla; el resto de la sección está pendiente de reordenar).
- Sección 4 «Descripción y cierre» queda con: Descripción, Causa, Acción en cierre (sin reordenar).

## Módulos afectados
Detalle de Ticket del frontend (`core/details.js`, función de armado del detalle de ticket). El mismo detalle se usa desde Notificaciones, Tickets y los enlaces a ticket de otras pantallas.

## Archivos
Nuevos: `docs/integraciones/integracion11_Tickets_DetalleOrdenCampos_v001.md`.
Modificados: `core/details.js` (nuevo ayudante de cuadrícula por renglones, estilos de renglón y reordenamiento de secciones 1 y 2), `index.html` (versión de caché de `details.js`: `20261219-ticket-detalle-v002`), `docs/integraciones/README.md`.
Eliminados: ninguno.

## Cambios por capa
- **Frontend**: ver arriba. No se tocaron las columnas Seguimiento Especial, chat ni validación Vo.Bo.
- **Backend LAB**: SIN CAMBIOS.
- **API**: SIN CAMBIOS (mismos campos que ya recibía el detalle).
- **SQLite/SQL**: SIN CAMBIOS.
- **Dummy**: SIN CAMBIOS.
- **Permisos/alcances**: SIN CAMBIOS. No se crean pantallas, rutas ni permisos; `DIRECTOR_GENERAL` conserva la misma visibilidad del detalle de ticket que antes.
- **Navegación**: SIN CAMBIOS.
- **Filtros/búsqueda/paginación**: no aplica.

## Elementos expresamente NO modificados
Cabecera del ticket, tarjeta «Seguimiento Especial», chat/comentarios, validación Vo.Bo., pantalla «Resumen del día» (tiene su propio detalle de ticket en `modules/resumen-dia`), demás detalles (proyecto, equipo).

## Pruebas ejecutadas
| Tipo | Prueba | Resultado |
|---|---|---|
| Estática | Revisión de sintaxis de `core/details.js` | PASS |
| Regresión | Batería `tests/lab_*.cjs` (sin `package_guard`) y smoke `tests/lab_*.py` | PASS |
| Navegador (v002) | Mismo método: «Zona de falla» aparece justo después de «Causa falla» en Diagnóstico; sin errores de página | Ejecutado manualmente |
| Navegador (v001) | Chromium headless contra servidor local (script ad hoc, **no incluido en el repo**), usuario LAB R01, datos del ticket de la captura inyectados en la prueba: los renglones salen en el orden y con las columnas pedidas en celular (390 px) y escritorio; Proyecto y Equipo siguen siendo enlaces; sin errores de página | Ejecutado manualmente |

## Pruebas no ejecutadas
- E2E automatizado versionado: NO EJECUTADO.
- Prueba con datos reales de producción (Aiven): NO EJECUTADO.
- Verificación en iPhone real: NO EJECUTADO (se verificó con un viewport de 390 px).

## Riesgos o pendientes
- Sección 3 y 4 por reordenar (siguiente versión).
- `zona_de_falla` existe en la tabla `tickets` del LAB; no se pudo verificar que la API de producción la devuelva en `/api/tickets/{id}` (el backend de producción no está en este repositorio). Si no la devuelve, el campo se verá con «—».
- En el LAB, el detalle de ticket recibe la respuesta del ticket envuelta en `data.ticket` y por eso muestra campos vacíos; es una diferencia anterior a esta integración entre el LAB y producción y no se modificó.
- Con tres columnas en celular, valores muy largos se parten en varias líneas.

## Estado final
COMPLETADA
