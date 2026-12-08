# Sistema de cálculo de soluciones

## Descripción del proyecto

Este proyecto consiste en un programa desarrollado en Python y ejecutado en Google Colab que facilita la realización de cálculos químicos relacionados con la preparación de soluciones. También permite llevar un control de los reactivos y equipos disponibles en un laboratorio, registrar los préstamos y devoluciones de instrumentos y guardar un historial de las operaciones realizadas.

## Objetivo

Facilitar los cálculos químicos básicos y la organización de los materiales del laboratorio mediante un programa que permita consultar y actualizar el inventario y registrar los resultados obtenidos.

## Funciones del programa

| Opción | Función | Descripción |
| --- | --- | --- |
| 1 | Calcular masa de soluto | Calcula la masa necesaria a partir de la molaridad, el volumen y la masa molar. |
| 2 | Calcular dilución | Calcula el volumen de solución concentrada y el volumen aproximado de solvente necesario. |
| 3 | Calcular molaridad | Determina la concentración molar de una solución. |
| 4 | Calcular moles | Calcula la cantidad de sustancia a partir de su masa y masa molar. |
| 5 | Calcular porcentaje masa/masa | Determina el porcentaje de soluto presente en una solución. |
| 6 | Devolver instrumentos | Registra la devolución de equipos y actualiza las cantidades disponibles. |
| 7 | Ver historial de cálculos | Muestra las operaciones registradas anteriormente. |
| 8 | Salir | Finaliza la ejecución del programa. |

## Fórmulas utilizadas

- Masa de soluto: `m = M × V × MM`
- Dilución: `V1 = (M2 × V2) / M1`
- Volumen aproximado de solvente: `V2 - V1`
- Molaridad: `M = n / V`
- Moles: `n = m / MM`
- Porcentaje masa/masa: `% m/m = (masa del soluto / masa de la solución) × 100`

Donde `m` es la masa en gramos, `M` la molaridad en mol/L, `V` el volumen en litros, `MM` la masa molar en g/mol y `n` la cantidad de sustancia en moles.

## Requisitos

- Google Colab y una cuenta de Google Drive.
- Python 3.
- Módulos `csv`, `os` y `datetime`, incluidos en Python. No es necesario instalar librerías adicionales.

## Archivos del proyecto

| Archivo | Contenido |
| --- | --- |
| Notebook (.ipynb) | Código principal del programa. |
| README.md | Descripción e instrucciones de uso del proyecto. |
| reactivos.csv | Inventario de reactivos, cantidades, unidades, masas molares y estado. |
| equipos.csv | Inventario de equipos, cantidades, incertidumbres, estado y ubicación. |
| historial_soluciones.csv | Registro de fecha, persona, operación, datos, resultado y equipos utilizados. |

El código utiliza las rutas `/content/drive/MyDrive/reactivos.csv`, `/content/drive/MyDrive/equipos.csv` y `/content/drive/MyDrive/historial_soluciones.csv`. El historial se crea automáticamente al registrar la primera operación.

## Instrucciones de uso

1. Abrir el notebook del proyecto en Google Colab.
2. Conectar Google Drive ejecutando una celda con el siguiente código:

   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```

3. Ejecutar las celdas de creación de `reactivos.csv` y `equipos.csv` únicamente en la primera ejecución o cuando se quiera reiniciar el inventario. Estas celdas sobrescriben los archivos existentes.
4. Ejecutar las celdas de lectura de archivos y definición de las funciones.
5. Ejecutar `inicio()` para mostrar el menú principal.
6. Seleccionar una opción del 1 al 8 e ingresar los datos solicitados.
7. Para preparar soluciones o realizar diluciones, confirmar que se cuenta con los elementos de protección personal solicitados y seleccionar los materiales necesarios.
8. Consultar el historial mediante la opción 7 y finalizar con la opción 8.

## Manejo de inventario y seguridad

En las opciones de masa de soluto y dilución, el programa solicita el nombre de la persona, verifica mediante una pregunta si cuenta con los elementos de protección personal y consulta la disponibilidad de los reactivos y equipos solicitados. Cuando se completa la operación, actualiza los archivos CSV y registra el resultado. También muestra las incertidumbres y ubicaciones de los instrumentos seleccionados.

## Ejemplo de cálculo

Para preparar 100 mL (0.100 L) de una solución de NaCl de 0.1 mol/L, con una masa molar de 58.44 g/mol:

- Molaridad: 0.1 mol/L.
- Volumen final: 0.100 L.
- Masa molar: 58.44 g/mol.
- Resultado: 0.5844 g de NaCl.

## Limitaciones y posibles mejoras

- La opción de masa de soluto debe utilizarse con reactivos registrados en gramos, ya que el código no convierte masas a volúmenes para reactivos líquidos.
- La cantidad de agua calculada es aproximada; en la preparación real se debe completar hasta el volumen final correspondiente.
- La devolución de equipos no comprueba si la persona tenía un préstamo previo ni limita las cantidades al inventario inicial.
- La confirmación de los elementos de protección personal no sustituye los protocolos de seguridad del laboratorio.
- El programa tiene un propósito académico y sirve como apoyo para los cálculos y el control de inventario.
