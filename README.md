# Agente OMM — Hotel El Almendro

Proyecto del Examen Final Transversal (EFT) de **Ingeniería de Soluciones con Inteligencia Artificial**.

El agente apoya al área de Operaciones, Mantención y Mejoras del Hotel El Almendro. Permite consultar documentos, comparar plazos entre proveedores y generar borradores de reportes con referencias a las fuentes.

## Archivos

| Archivo | Contenido |
| --- | --- |
| [Colab ejecutado](./EFT_Hotel_El_Almendro%20EXAMENN.ipynb) | Código, pruebas locales y salida de la consulta interactiva. |
| [Informe del EFT](./Informe_EFT_Hotel_El_Almendro_EXAMEN.pdf) | Arquitectura del agente, decisiones técnicas, resultados y conclusiones. |
| [Traza de ejecución](./traza_c08.png) | Duración de las etapas de búsqueda, análisis y generación del reporte. |

## Cómo ejecutar el proyecto

1. [Abrir el notebook en Google Colab](https://colab.research.google.com/github/MLoyolaC/agente-omm-hotel-el-almendro-eft/blob/main/EFT_Hotel_El_Almendro%20EXAMENN.ipynb).
2. Agregar `GOOGLE_API_KEY` en **Secretos** de Colab y habilitar el acceso para el notebook.
3. Ejecutar las celdas en orden. El notebook genera sus propios datos ficticios de prueba.
4. En la sección **24. Chat interactivo**, ingresar esta consulta:

   > Busca los proveedores de Porcelanato Aurora, compara sus plazos de entrega y genera un reporte con el proveedor más rápido.

5. Escribir `salir` y volver a ejecutar la sección **23. Dashboard interactivo de observabilidad** para visualizar la consulta recién registrada.

## Qué cambió en el EFT

- Se agregó una verificación del proveedor, el plazo y la fila que respalda el resultado.
- Se incorporaron indicadores de pertinencia de fragmentos y se distinguió la consistencia entre ejecuciones del cumplimiento de la tarea.
- Se añadieron pruebas locales para comprobar la separación de sesiones y el descarte de una planilla manipulada antes de indexarla.

## Resultado de la prueba interactiva

En la consulta sobre Porcelanato Aurora, el agente identificó a **Cerámica Norte** como el proveedor con menor plazo (**3 días**), citó la **fila 2** de la hoja **Proveedores** y generó un borrador de reporte para revisión humana.

La consulta realizó **4 llamadas a la API** y tardó **18,68 segundos**. De ese tiempo, **3,78 segundos** correspondieron a pausas entre solicitudes. El identificador de la traza es `873b6dfcb2fecc7333dad108590124c8`.

![Traza de la consulta sobre Porcelanato Aurora](./traza_c08.png)

La evidencia guardada corresponde a una consulta interactiva con datos ficticios. Quedaron pendientes la ejecución de la batería comparativa y la prueba controlada de caché.

## Tecnologías

Python, Google Colab, Gemini, LangGraph, OpenTelemetry, Plotly y SQLite.

## Integrantes

- Matías Ignacio Loyola Cornejo
- Matías Manuel Cisternas Stuardo

**Docente:** Michael Palomino  
**Institución:** Duoc UC
