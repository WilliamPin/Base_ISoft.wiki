[ ↞Volver](Análisis)

|Requerimientos|
|--|
|Fecha entrega: 15/09/2022|
|Tiempo: 1 hora|
|Responsables: Cristian Felipe (Cliente) y William (Desarrollador)|

|REQUERIMIENTO|NOMBRE|DESCRIPCIÓN|
|--|--|--|
|RQ01| Creación de Articulo| El usuario autorizado para manejo de aplicativo va a poder ingresar un artículo bajo un código correspondiente a su tipo, referencia y serial (si lo tiene).|
|RQ02| Amnistia| el artículo debe poder tener un tiempo de amnistía de máximo 2 días para poder ser devuelto a su propietario.|
|RQ03| Creación del Cliente| su ingreso va a poder guardar los datos del Cliente como lo son: (Nombre completo, Número de identificación, Número de teléfono, Correo electrónico, Código de artículo; El aplicativo automáticamente va a registrar la fecha y la hora de ingreso|
|RQ04| Ingreso de Valores| Podrá registrar el valor neto de ingreso y su método de pago, se generará una factura de compraventa con los datos de (datos de usuario, tipo, fecha y hora, valor neto), si el articulo entra a tiempo de amnistía, se guardará en bodega en amnistía, en caso contrario el artículo ingresa automáticamente a bodega para venta.|
|RQ05| Artículos para Venta| El mismo usuario podrá dar salida a artículos fuera y dentro del tiempo de amnistía, si es fuera, podrá registrar los datos del cliente como: (Nombre completo, Número de identificación, Número de teléfono, Correo electrónico, Código de artículo), Buscará el artículo dependiendo a su tipo, Bodega, referencia y serial (si lo tiene), el aplicativo informara si el articulo se encuentra o no, automáticamente se visualizará el valor neto del mismo, así mismo, el aplicativo va a registrar la fecha y la hora de salida, esta información se depositara en una factura de venta, luego de esto, el aplicativo retirara el articulo dependiendo de si es en bodega en amnistía o bodega para venta.|
|RQ06| Informes| El usuario podrá visualizar informes como: (Bodega en amnistía, Bodega para venta, informes de ventas como (cantidad de artículos ingresados y salientes, valor neto de ingreso y egreso), datos del usuario en inventarios de ingreso y salida).|
