# Artefacto Semana 15 - README final

## Nombre del proyecto
Artefacto Reto Visual - Comunicación de resultados con recursos visuales

## Problema contextual
Se necesitaba analizar los datos de producción rural de varias fincas a partir de un archivo CSV, generar un reporte con indicadores clave (totales por producto, por finca y promedios por zona), y crear un gráfico que permitiera visualizar los resultados de forma clara para comunicarlos al equipo y a la comunidad.

## Solución propuesta
Se desarrollaron dos scripts en Python: `main.py` que procesa los datos, calcula los indicadores y genera un reporte de texto; y `generar_visual.py` que crea un gráfico de barras con la producción total por producto. Ambos scripts fueron corregidos para usar los nombres reales de las columnas del CSV y las variables correctas.

## Integrantes y roles

| Rol | Integrante |
|---|---|
| Coordinador / Programador | David Calderón Vásquez |
| Documentador / Tester / Diseñador visual | Juan José Villamil |

## Entorno utilizado

- VS Code como editor de código
- Python 3.12
- Sistema operativo Windows

## Requisitos

- Python 3.8 o superior
- pandas
- matplotlib

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
python src/main.py
python src/generar_visual.py
```

## Resultados generados

- `resultados/reporte_resultados.txt` — Reporte con totales por producto, por finca y promedios por zona.
- `resultados/grafico_resultados.png` — Gráfico de barras con la producción total por producto.

## Evidencias

Las pruebas están documentadas en `evidencias/pruebas.md` y la bitácora de errores y ajustes en `evidencias/bitacora.md`.

## Conclusión

El equipo aprendió a identificar y corregir errores comunes en Python como NameError (variables mal escritas), KeyError (columnas inexistentes) y falta de return en funciones. También aprendió que la comunicación de resultados mejora combinando reportes numéricos con gráficos visuales, y que documentar cada error facilita el trabajo colaborativo y la replicabilidad del proceso.