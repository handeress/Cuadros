# Cuadros

App para ver los cuadros de presupuesto de cada obra y llevar sus versiones (solo lectura).

- App: https://handeress.github.io/Cuadros/ (código público, sin datos). Demo: `?demo`.
- Datos: repo privado `handeress/Bitacora-datos`, carpeta `cuadros/`. Los escribe Claude con `herramientas/cuadros.py`; la app solo lee.
- Llave: la de la Bitácora (la toma sola en el mismo navegador) o pegada en Ajustes.

## Qué muestra

- Proyectos en chips; cada cuadro con su miniatura, estado, versión, fecha y total.
- Al abrir un cuadro: la última versión, su total, la diferencia con la anterior, la lista de cambios y las hojas (toca para ampliar).
- Botón Descargar: baja el archivo original de la versión que estás viendo (PDF o JPG); si no se guardó, baja sus hojas en JPG.
- Historial de versiones: todas las versiones con total y diferencia; tocar una la muestra (atrás vuelve a la última).

## Formato (`cuadros/indice.json`)

`proyectos[] → {id, nombre, cuadros[] → {id, titulo, grupo, versiones[]}}`. La primera versión es la última.
Versión: `{v, fecha, estado (vigente|aprobado|enviado), total, iva, fuente, drive, cambios[], hojas[{titulo, lo, hi}], archivo}`; `archivo` es el original (`original.pdf` o `original.jpg`) para el botón Descargar.
Cada hoja en `l<n>.jpg` (800 px) y `h<n>.jpg` (2000 px), en `cuadros/<proyecto>/<cuadro>/<versión>/`.

## Versiones

- 1.0 (30/11/2026): Suesca avance de obra (V2, V5), Silvania presupuesto (V1 TAUKAR, V2), Fontanar Muebles presupuesto general (V11, V12 sin imagen).
- 1.1 (30/11/2026): las versiones viejas que quedaron "vigente" se muestran como "Reemplazada".
- 1.2 (30/11/2026): botón Descargar en cada versión (el original en PDF o JPG; si no hay, las hojas en JPG).
- 1.3 (30/11/2026): compartir PDF (WhatsApp u otra app) desde cada versión y "Compartir varios PDF" en el inicio (va la última versión de cada cuadro marcado). Si el original es PDF va tal cual; si es JPG o solo hay hojas, se arma el PDF.
