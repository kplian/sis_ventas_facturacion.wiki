# Central COMIBOL (Exportación)
# Exportación Minera

## Ventas
Elegimos la opción **ventas**, para la emisión de las facturas de exportación y la opción 

**Exportación Minera**, para el inicio de la elaboración de la factura de exportación, el sistema mostrara en un interfaz tres ventanas de estado de ejecución de la factura En Registro, finalizados y Anulados, en la otra interfaz los atributos contenidos para cada tipo de transacción, tal como se muestra en la imagen siguiente:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis1.png)


Una vez ejecutado el ícono **nuevo**, el sistema iniciará la elaboración de la factura a través del formulario de ventas con los campos a ser llenados, algunos por defecto ya creados, otros opcionales y los de campo obligatorio señalados con asterisco (*), las flechas en la imagen indican el acceso a opciones de selección, abrir y/o guardar haciendo Click en cada una de ellas tal como se muestra a continuación:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis2.png)


1. Registramos y/o elegimos al cliente del banco de datos del sistema.
2. Registramos el NIT del cliente y/o aparecerá automáticamente de la base de datos.
3. Ingresamos el ICOTERM y puerto de destino.
4. Seleccionamos el tipo de moneda a utilizar en la operación.
5. Ingresamos el tipo de cambio a la fecha de la operación.
6. La fecha de factura mostrará por defecto la del día de la operación.
7. El campo de la sucursal el sistema los generara de forma automática.
8. Registra información complementaria para la factura a cerca de unidades, cantidades, órdenes, despachos y otros que sean necesarios de aclarar.
9. En este campo se elegirá el tipo de moneda a aplicar para en el cobro, que para la facturación exportación será en moneda extranjera.
10. Este campo registra el monto de la transacción efectuada, que necesariamente debe ser igual al total del campo 13, de lo contrario no podrá ser guardado generando el sistema un mensaje por la diferencia.
11. Ingresando al detalle, por defecto el sistema ejecuta los atributos de la transacción los cuales se pueden seleccionar como ser: tipo de producto, mineral, unidad de medida, ingresamos el peso bruto, ley mineral, pesos finos y cotización del mineral en base a lo cuales se generara un total del valor bruto de la exportación.
12. Este valor total bruto aparecerá automáticamente en el campo de valor bruto al cual se suman Transporte FOB, Seguros FOB y otros FOB para obtener un total FOB.
13. Ingresamos los campos del Transporte CIF, Seguros CIF y Gastos portuarios para obtener un Total de valor CIF, monto total de la transacción que debe ser igual al campo 10, luego ejecutamos guardar generándose automáticamente el número de la factura y número de orden.

Una vez guardado el Formulario de Venta, aparecerá el registro de la factura como se muestra en la imagen siguiente:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis3.png)

1. Muestra el estado de ejecución en el que se encuentra la factura.
2. Podemos imprimir la factura en borrador para la verificación de algún dato, como se muestra en la imagen siguiente.
3. Pasa al siguiente estado de factura finalizados.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis4.png)

Verificada la factura, pasando al campo siguiente, será finalizada.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis5.png)

1. Estado de elaboración de la factura en estado Finalizados.
2. Ícono siguiente, opción que permite pasar al estado finalizado.
3. Ícono que permite la impresión de la factura oficial concluida.

Previamente el sistema desplegara una ventana mostrando el estado, al funcionario responsable en la administración y el campo para algún proveído, que a solo guardar la factura estará finalizada con código de control generado.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis6.png)

Ejecutando Click en el ícono Imprimir la factura de exportación se encuentra en estado de impresión en un original más tres copias.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis7.png)

Una vez finalizado la elaboración de una factura, esta puede contener algún error o no ser realizada la transacción comercial, por lo que es necesaria la anulación de la factura elaborada. En este caso procederemos a su anulación de la siguiente manera:

1. Hacemos Click en ícono Anular, la factura elaborada debe encontrarse en estado finalizado para poder ser anulado.
2. En el ícono Imprimir podemos imprimir o verificar el reporte de la factura anulada.
3. En la ventana de Anulados verificamos la factura anulada y su estado, como se muestra en la imagen siguiente:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis8.png)

Haciendo Click en el ícono Imprimir en la ventana de anulados y sobre la factura anulada obtendremos el reporte de la factura.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis9.png)

Reporte de la Factura de Exportación anulada.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/sis10.png)