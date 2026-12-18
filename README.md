# Cuadros

App para ver los cuadros de presupuesto de cada obra y llevar sus versiones (y subir versiones desde la app).

- App: https://handeress.github.io/Cuadros/ (código público, sin datos). Demo: `?demo`.
- Datos: repo privado `handeress/Bitacora-datos`, carpeta `cuadros/`. Los escribe Claude con `herramientas/cuadros.py`; lo que se sube desde la app va aparte en `cuadros/app/` (solo lo escribe la app) y la app lo une al mostrar.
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
- 1.4 (03/12/2026): botón ⬆ Subir cuadro (inicio) y ⬆ Subir nueva versión (en cada cuadro): PDF o fotos desde el celular o el PC; arma las hojas (800 y 2000 px), propone la versión siguiente, total, IVA, estado y cambios. Escribe solo en `cuadros/app/` (subidas.json + imágenes) con la llave de la Bitácora, en un commit; si otro aparato sube al tiempo, reintenta sin pisar. El PDF se lee con pdf.js (jsDelivr) solo al subir.
- 1.5 (03/12/2026): Imágenes y documentos: en cada cuadro (quedan marcados con la versión que se estaba viendo) y en el inicio para lo general del proyecto (contrato, cotizaciones, fotos). Botones 📷 Fotos y 📎 Documentos; las fotos se guardan en JPG de 2000 px con miniatura, los documentos tal cual (PDF, Excel, Word, DWG, IFC…, hasta 40 MB). Tocar abre (foto ampliada, PDF en pestaña en el PC); 📤/⤓ comparte o descarga; ✕ quita. Lista en `cuadros/app/adjuntos.json` (`adjuntos[] {id, el: 'cuadro:<proyecto>/<cuadro>' | 'proyecto:<id>', v, nombre, tipo img|doc, ext, tam, ruta, mini, fecha, creado}`, `borrados {id: fecha}`), archivos en `cuadros/app/adjuntos/<id>/`. Código común en `adjuntos.js` (igual en Fabricación).
- 1.6 (03/12/2026): adjuntos.js con atributos propios (no chocan con los botones de la app); mismo archivo en Planos, Fabricación y Muebles.
- 1.7 (17/12/2026): uso.js 2.0 (diagnóstico, sin contenido): archivos que no cargan con su código, cargas lentas, ítems abiertos por código, avisos mostrados, errores, pantallas y versión por equipo. Sube a Bitacora-datos/uso/cuadros/ con la llave de la Bitácora; lo lee herramientas/diagnostico.py.
