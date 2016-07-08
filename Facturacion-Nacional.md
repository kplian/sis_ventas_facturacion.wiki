## Facturación Nacional:

**Ventas.**
Elegimos la opción **ventas**, para la emisión de las facturas nacionales, que tienen una interfaz similar para el departamento de La Paz (Ventas con Factura Manual - Oficina central COMIBOL (Nacional)) y Oruro (Nacional Computarizada Minera - VINTO (Nacional)), seleccionando al que corresponda, mostrará tres ventanas para la factura a elaborar: **En Registro, Finalizados y Anulados**. Haciendo Click en **nuevo** ingresamos a la ventana **en registro** para la elaboración de la factura generándose automáticamente el número de la factura y número de orden. 

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc1.png)

Una vez ingresado, el sistema abrirá el Formulario de Venta con los siguientes campos, algunos por defecto ya creados, otros opcionales y los de campo obligatorio señalados con (*), como se muestra a continuación:

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc2.png)

Las flechas indican el acceso a opciones de seleccionar, abrir y/o guardar haciendo Click en cada una de ellas.

1. Registramos y/o elegimos al cliente del banco de datos del sistema.
2. Registramos el NIT del cliente y/o aparecerá automáticamente de la base de datos.
3. Campo opcional para la aclaración de alguna observación.
4. La fecha de factura mostrará por defecto la del día de la operación.
5. Los campos 5, 6 y 7 por lo general el sistema los genera de forma automática.
8. En este campo se elegirá el tipo de moneda a aplicar para el cobro, que para la facturación nacional será en Bolivianos.
9. Este campo registra el monto de la transacción, que necesariamente debe ser igual al del campo 16, de lo contrario no podrá ser guardado generando el sistema un mensaje por la diferencia.
10. Campo para el registro en el caso de haber alguna exención (descuento en ventas, etc) en la transacción, se   dejara en cero de no haber ninguna.
11. Ingresando al detalle, por defecto el sistema en este campo muestra el producto y/o servicio a seleccionar.
12. En este campo se seleccionará el detalle (concepto en la factura) del producto y/o servicio a la venta.
13. Descripción de algún detalle adicional para complementar el detalle anterior.
14. Campo para el registro de la cantidad física según la unidad de medida del producto y/o servicio.
15. Registrará el precio del producto y/o servicio.
16. Monto total de la transacción, debe ser igual al campo 9, luego ejecutamos guardar.
  
Una vez guardado el Formulario de Venta, aparecerá el registro de la factura como se muestra en el gráfico siguiente:

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc3.png)

1. Muestra la factura en proceso con los campos registrados en la interfaz Formulario de Venta.
2. Hacemos Click en Siguiente para pasar al estado Finalizados.
3. Hacemos Click en imprimir para el reporte de la factura en borrador como se muestra en el gráfico siguiente:

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc4.png)

Pasado al campo siguiente de la factura, será finalizado obteniéndose la factura oficial a ser emitida:


 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc5.png)

1. Con la opción siguiente es finalizada la elaboración de la factura que permanecerá en este estado.
2. Ícono que pasa al estado finalizado
3. Ícono que reporta e imprime la factura finalizada con la generación del Código de Control para su emisión, como se muestra a continuación:

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc6.png)

Una vez finalizado la elaboración de una factura, esta puede contener algún error o no ser realizada la transacción comercial, por lo que es necesaria la anulación de la factura elaborada. En este caso procederemos a su anulación de la siguiente manera:

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc6.png)

1. La factura elaborada debe encontrarse en estado finalizado para poder ser anulado.
2. Procedemos a anular la factura haciendo Click en el ícono anular y esta desaparecerá del campo 1 y se ira al estado anulados.
3. En el ícono imprimir podemos imprimir o verificar haciendo Click el reporte de la factura anulada como sigue:

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc7.png)

 ![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_fc8.png)