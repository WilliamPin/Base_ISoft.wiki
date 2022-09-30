| Campo| Artículos de ingreso|
| -----| ---- |
| Codigo| CU01|
| Autor | WilliamPin - 27/09/2022 |
| Nombre | Ingresar Articulo |
| Descripción | El usuario autorizado para manejo de aplicativo va a poder ingresar un artículo bajo un código correspondiente a su tipo, referencia y serial (si lo tiene) |
| Datos entrada| tipo, referencia serial (si lo tiene) |
| Datos salida| N/A |
| Actor | usuario autorizado|
| Requerimiento  base  |RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://github.com/WilliamPin/Base_ISoft/blob/main/Diagrama%20sin%20t%C3%ADtulo.drawio.png)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Seleccione el tipo de articulo |  |
| 2. Seleccione la referencia|   |
| 3. Agregue serial| |
| | 4. Guarde los datos|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. El tipo no esta | 1.1. opción "Agregar nuevo tipo"  |
|  | 1.2. Mensaje en pantalla "Agregue el nuevo tipo"|
|  | 1.3. Volver a la pantalla ingresar artículos|
| 2. La referencia no esta | 2.1. opción "Agregar nueva referencia"  |
|  | 2.2. Mensaje en pantalla "Agregue la nueva referencia"|
|  | 2.3. Volver a la pantalla ingresar artículos|