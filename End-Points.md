### Pedidos
`app.get('/api/pedcab/estado/:est', pedcabController.findbyEstado);`<br/>
Devuelve los pedidos en un estado en particular

`app.get('/api/pedcab/vendedor/:ven/estado/:est', pedcabController.findbyEstadoxVen);`<br/>
Devuelve los pedidos de un vendedor en un estado determinado.<br/>
<br/>
Los estados que nos interesan son:<br/>

* 0 - Pendiente de aprobación por ventas (Verifica principalmente los precios). Una vez aprobado pasa a estado 2.
* 1 - Espera ( en general esperando que llegue un contenedor cuando llegue pasa nuevamente a estado 0)
* 2 - Pendiente de aprobación por créditos y cobranzas (revisa ctacte y saldos) Una vez aprobado pasa a estado 4
* 4 - Pendiente de Preparación, una vez enviado a preparar al deposito pasa a estado 5
* 5 - En preparación en deposito.
* 10 - Rechazado 


### Ctas. Ctes. Clientes
`app.get('/api/ctacli/cli/:id_cli', ctacliController.getCtaPenxCli);`<br/>
Este devuelve la cuenta pendiente de un cliente.

`app.get('/api/ctacli/cli/:id_cli/:fve', ctacliController.getCtaPenxCli);`<br/>
Este devuelve la cuenta pendiente de un cliente vencida al :fve (fecha de vencimiento)<br/>

### Packings
`app.get('/api/packings/id/:id_art', packingController.getPackingxArt);`<br/>
Devuelve los packing para el articulo :id_art.

`app.get('/api/articulos/id/:id/:id_pack', articulosController.findOne);`<br/>
Devuelve el articulo con sus variantes, cada una con el stock disponible y la url de la imagen (Igual que la versión anterior pero desde el packing)<br/>
La versión anterior sin :id_pack sigue funcionando y devuelve el disponible en deposito, al igual que
este endpoint con :id_pack=0

### Precios
`app.get('/api/precio/id_articulo/:id_articulo/id_conpag/:id_conpag/id_cliente/:id_cliente'`

* **:id_articulo**  es el Id (no el código de facturación.
* **:id_conpag**  es el id de la condicion de pago (puede descontar o aumentar)
* **:id_cliente**   es el id del cliente, por si tuviera algún descuento extra.

Este es el precio sugerido, el vendedor lo puede modificar y quedara sujeto a aprobación por parte de la empresa.
Los precios son por articulo (todas las variantes salen lo mismo)

### Provincias
`app.get('/api/provincia', provinciaController.find);`<br/>
`app.get('/api/provincia/id/:id', provinciaController.findOne);`

### Expresos
`app.get('/api/expresos', expresosController.find);`<br/>
`app.get('/api/expresos/id/:id', expresosController.findOne);`