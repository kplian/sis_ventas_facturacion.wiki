# VINTO (EXPORTACIÓN)
# Venta Computarizada Exportación

## Ventas.

Elegimos la opción **ventas**, para la emisión de las facturas de exportación y la opción **Venta Computarizada Exportación**, para el inicio de la elaboración de la factura de exportación, el sistema mostrara en un interfaz tres ventanas de estado de ejecución de la factura En Registro, finalizados y Anulados, tal como se muestra en la imagen siguiente:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp1.png)

Una vez ejecutado haciendo Click en el ícono **nuevo**, el sistema iniciará la elaboración de la factura a través del formulario de ventas, con los campos algunos por defecto ya creados, otros opcionales y los de campo obligatorio señalados con asterisco (*), las flechas en la imagen indican el acceso a opciones de selección, abrir y/o guardar haciendo Click en cada una de ellas tal como se muestra a continuación:
![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp2.png)

1. Registramos y/o elegimos al cliente del banco de datos del sistema.
2. Registramos el NIT del cliente y/o aparecerá automáticamente de la base de datos.
3. Ingresamos el ICOTERM y puerto de destino.
4. Seleccionamos el tipo de moneda a utilizar en la operación.
5. Ingresamos el tipo de cambio a la fecha de la operación.
6. La fecha de factura mostrará por defecto la del día de la operación.
7. El campo de la sucursal el sistema los generara de forma automática.
8. Registra información complementaria para la factura a cerca de número de las unidades, cantidades, órdenes, despachos y otros que sean necesarios de aclarar.
9. En este campo se elegirá el tipo de moneda a aplicar para en el cobro, que para la facturación exportación será en moneda extranjera.
10. Este campo registra el monto de la transacción efectuada, que necesariamente debe ser igual al total del campo 26, de lo contrario no podrá ser guardado generando el sistema un mensaje por la diferencia.
11. Ingresando al detalle, por defecto el sistema en este campo muestra el producto de exportación a seleccionar.
12. En este campo se seleccionará el detalle (concepto en la factura) del producto de exportación a la venta.
13. Descripción de algún detalle adicional para complementar el detalle anterior.
14. Campo para el registro de la cantidad física según la unidad de medida del producto a exportar.
15. La unidad del producto, será cargado por el sistema de forma automática, sin embargo también puede ser seleccionado.
16. Registrará el precio del producto o material.
17. Monto total de la transacción, debe ser igual al campo 26 y 10.
18. Ingresa el valor bruto del material a ser exportado.
19. Ingresa el transporte FOB de la exportación.
20. Ingresa el seguro FOB de la exportación.
21. Ingresa ortos gastos FOB.
22. El sistema totalizará el Valor FOB.
23. Ingresa el transporte CIF de la exportación.
24. Ingresa el seguro CIF de la exportación.
25. Ingresa los gastos portuarios de la exportación.
26. El sistema totalizará el Valor CIF, siendo este valor idéntico al del campo 10, luego ejecutamos guardar generándose automáticamente el número de la factura y número de orden.

Una vez guardado el Formulario de Venta, aparecerá el registro de la factura como se muestra en la imagen siguiente:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp3.png)

1. Muestra el estado de ejecución en el que se encuentra la factura.
2. Podemos imprimir la factura en borrador para la verificación de algún dato, como se muestra en la imagen siguiente.
3. Pasa al siguiente estado de factura finalizados.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp4.png)

Previamente el sistema desplegara una ventana mostrando el estado, al funcionario responsable en la administración y el campo para algún proveído, que a solo guardar la factura estará finalizada con código de control generado.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp5.png)

Verificada la factura, pasando al campo siguiente, será finalizada.


![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp6.png)

1. Estado de elaboración de la factura en estado Finalizados.
2. Ícono que permite la impresión de la factura oficial concluida.
3. Ícono siguiente, opción que permitió pasar al estado finalizado.

Ejecutando Click en el ícono Imprimir la factura de exportación se encuentra en estado de impresión en un original más tres copias.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp7.png)

Una vez finalizado la elaboración de una factura, esta puede contener algún error o no ser realizada la transacción comercial, por lo que es necesaria la anulación de la factura elaborada. En este caso procederemos a su anulación de la siguiente manera:

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp8.png)

1. Hacemos Click en ícono Anular, la factura elaborada debe encontrarse en estado finalizado para poder ser anulado.
2. En el ícono Imprimir podemos imprimir o verificar el reporte de la factura anulada.
3. En la ventana de Anulados verificamos la factura anulada y su estado, como se muestra en la imagen anterior:

Haciendo Click en el ícono Imprimir en la ventana de anulados y sobre la factura anulada obtendremos el reporte de la factura.

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp9.png)

El sistema genera también por las ventas efectuadas el correspondiente Libro de Ventas estándar de acuerdo al modelo publicado por la Administración Tributaria, tal como muestra la siguiente imagen: 

![](https://github.com/kplian/sis_ventas_facturacion/blob/master/documentacion/img/s_exp10.png)
