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