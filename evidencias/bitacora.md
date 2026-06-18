# Bitácora de errores y ajustes

| Nº | Archivo | Error encontrado | Mensaje o pista del error | Causa identificada | Ajuste aplicado | Resultado |
|---:|---|---|---|---|---|---|
| 1 | src/main.py | NameError: name 'DATAFILE' is not defined | `df = pd.read_csv(DATAFILE)` | La variable constante se llama `DATA_FILE` (con E), no `DATAFILE` (sin E). Se escribio mal el nombre. | Se cambio `DATAFILE` por `DATA_FILE` en la funcion `cargar_datos()`. | El archivo CSV se carga correctamente. |
| 2 | src/main.py | KeyError: 'producto' y 'cantidad_total' / 'fincas' | `df.groupby("producto")["cantidad_total"]` y `df.groupby("fincas")` | Las columnas reales del CSV son `producto` (si existe) pero `cantidad_total` no existe (la real es `cantidad`), y `fincas` esta en plural pero la real es `finca` en singular. | Se cambio `cantidad_total` por `cantidad` y `fincas` por `finca`. | Los groupby y sum se ejecutan sin error. |
| 3 | src/main.py | TypeError: construye_reporte() no retorna valor | `reporte = construir_reporte(...)` queda como `None` | La funcion `construir_reporte()` no tenia `return lineas` al final. | Se agrego `return "\n".join(lineas)` al final de `construir_reporte()`. | La variable `reporte` contiene el texto completo. |
| 4 | src/generar_visual.py | KeyError: 'cantidades' | `df.groupby("producto")["cantidades"].sum()` | La columna `cantidades` no existe; la columna real se llama `cantidad` (en singular). | Se cambio `cantidades` por `cantidad`. | El grafico se genera correctamente. |
| 5 | src/generar_visual.py | NameError: name 'GRAPH_PATH' is not defined | `plt.savefig(GRAPH_PATH)` | La variable constante se llama `GRAPH_FILE`, no `GRAPH_PATH`. Se uso un nombre incorrecto. | Se cambio `GRAPH_PATH` por `GRAPH_FILE`. | El grafico se guarda en la ruta correcta. |

## Reflexión técnica

**¿Qué aprendiste al corregir los errores?**
Aprendi a leer con cuidado los mensajes de traceback de Python. Un NameError indica que una variable no esta definida (por error de ortografia), un KeyError indica que la columna no existe en el DataFrame, y un TypeError puede indicar que una funcion no retorna un valor esperado. Tambien aprendi que siempre debo ejecutar primero el script de exploracion para conocer los nombres reales de las columnas antes de modificar los demas archivos.

**¿Qué comando te ayudó más a validar el proyecto?**
El comando `python src/main.py` para ejecutar el programa principal y verificar que el reporte se genere sin errores, y `python src/generar_visual.py` para confirmar que el grafico se crea correctamente. Tambien fue util revisar la carpeta `resultados/` con `ls resultados` para confirmar que los archivos de salida existan.

**¿Qué mejorarías si tuvieras más tiempo?**
Agregaria un bloque `try-except` en cada funcion para capturar errores y mostrar mensajes mas claros al usuario. Tambien añadiria una validacion al inicio de cada script para verificar que el archivo CSV existe antes de intentar leerlo, y registraria automaticamente los errores en un archivo de log en lugar de solo imprimirlos en consola.
