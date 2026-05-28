Bitácora técnica - Semana 12
Scripts, respaldos y reportes
1. Datos generales
Nombre del estudiante: Cristian David Ramirez Cuervo

Grupo: noche

Fecha: 27/05/2026

Modalidad: Individual

2. Objetivo de la práctica
Automatizar tareas repetitivas en la finca rural: validar datos, calcular totales y promedios, generar reportes, crear respaldos y presentar resultados visuales en un dashboard.

3. Contexto del problema
La finca debía organizar su producción semanal de leche, maíz y alimento. Hacerlo manualmente generaba errores y pérdida de información. Con un script se automatiza el proceso y se asegura evidencia técnica.

4. Exploración del proyecto
4.1 Carpetas identificadas
Carpeta	Función
data	Contiene los archivos CSV con datos de producción.
src	Código fuente en Python.
docs	Documentación técnica y guías.
outputs/reportes	Reportes TXT y JSON generados.
outputs/respaldos	Copias de seguridad del CSV.
outputs/logs	Archivos de log de ejecución.
outputs/dashboard	Dashboard HTML con resultados visuales.


4.2 Evidencia
📂 Guardar captura en evidencias/01-explorador-vscode.png

5. Ejecución del diagnóstico
Comando:

bash
python src/diagnostico_entorno.py
Resultado: Python y sistema operativo detectados, carpetas revisadas, archivo base OK.

📂 Evidencia: evidencias
6. Ejecución del script principal
Comando:

bash
python src/main.py
Mensajes: validación completada, resultados generados, rutas de reporte, respaldo y dashboard.

Archivos generados:

Archivo	Ubicación	Para qué sirve
Reporte TXT	outputs/reportes	Resumen semanal para lectura humana
Resumen JSON	outputs/reportes	Datos estructurados para otros sistemas
Respaldo CSV	outputs/respaldos	Copia de seguridad del archivo original
Dashboard HTML	outputs/dashboard	Visualización clara de resultados


📂 Evidencia: evidencias

7. Análisis del reporte
Nombre: reporte_semanal_2026-05-27_xxx.txt  
Ubicación: outputs/reportes/

Respuestas:

Total semanal de leche: 169 litros.

Promedio diario de leche: 24.14 litros.

Mayor producción: Jueves (27.5 litros).

Menor producción: Domingo (21.0 litros).

Alertas:

Domingo: leche baja (21 litros).

Sábado: consumo alto de alimento (14 kg).

Decisión: ajustar alimentación y manejo en días de baja producción.

📂 Evidencia: evidencias

8. Análisis del respaldo
Nombre: respaldo_produccion_finca_2026-05-27_xxx.csv  
Ubicación: outputs/respaldos/

Respuestas:

Se respaldó el archivo produccion_finca.csv.

Incluye fecha y hora para evitar sobrescribir.

Reduce el riesgo de perder datos originales.

📂 Evidencia: evidencias

9. Dashboard visual
Archivo: outputs/dashboard/index.html

Respuestas:

Se entiende mejor la tendencia y los indicadores visuales.

Ventaja: interpretación rápida y clara.

Mejora sugerida: añadir gráficos comparativos.

📂 Evidencia: evidencias

10. Caso con errores
Comando:

bash
python src/main.py --data data/produccion_finca_con_errores.csv
Errores:

Fila	Problema	Por qué afecta
3	Fecha inválida	No se puede ordenar cronológicamente
2	Leche negativa	No tiene sentido en producción
4	Texto en leche	No se puede calcular
6	Responsable vacío	No hay trazabilidad


Conclusión: validar datos es esencial para decisiones correctas.

📂 Evidencia: evidencias

11. Modificación de datos
Dato modificado: leche del lunes.
Antes: 24.5 litros.
Después: 30.0 litros.
Cambio: aumentó el total y el promedio.
Razón: la entrada afecta directamente la salida.

📂 Evidencia: evidencias

12. Reto de mejora
Mejora elegida: Nueva alerta cuando la lluvia sea mayor a 50 mm.

Por qué es útil: Permite anticipar problemas de campo (inundaciones, afectación de cultivos, dificultades en el manejo de animales).

Archivo a modificar: analizador.py (sección de alertas).

Resultado esperado: Que en el reporte TXT y en el dashboard aparezca una alerta clara cuando se detecte lluvia excesiva.

📂 Evidencia: evidencias

13. Conclusión personal
Aprendí que un script automatiza tareas repetitivas y evita errores humanos. Los respaldos protegen datos originales, los reportes convierten registros en información útil y el dashboard facilita la interpretación visual. La validación de datos es crítica para no tomar decisiones equivocadas. Usar VS Code y la terminal me enseñó a ejecutar proyectos de forma profesional. Este conocimiento se aplica en fincas, tiendas o colegios para organizar información y reducir riesgos de pérdida.

14. Checklist de entrega
✅ Bitácora completa.

✅ Captura del proyecto abierto en VS Code (evidencias/01-explorador-vscode.png).

✅ Captura del diagnóstico (evidencias/02-diagnostico.png).

✅ Captura del script principal (evidencias/03-ejecucion-principal.png).

✅ Captura del reporte (evidencias/04-reporte-txt.png).

✅ Captura del respaldo (evidencias/05-respaldo.png).

✅ Captura del dashboard (evidencias/06-dashboard.png).

✅ Captura del caso con errores (evidencias/07-errores.png).

✅ Captura de la modificación de datos (evidencias/08-modificacion-datos.png).

✅ Captura del reto de mejora (evidencias/09-reto-mejora.png).

✅ Taller práctico respondido.

✅ Conclusión personal escrita.