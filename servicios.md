Se ha realizado el siguiente trabajo para los servicios, código disponible en la carpeta AvanceProyecto.

## Insumos[^1], API restful que se comunica con la base de datos BD11_INSUMOS, cuenta con las requests

- GET/Insumos, la cual retorna todos los insumos.
- POST/Insumos, la cual ingresa un nuevo insumo.
- PUT/Insumos, la cual actualiza un insumo específico.
- GET/Insumos/{id}, la cual retorna un insumo según su ID.
- DELETE/Insumos/{id}, la cual cambia es estado de Insumo.Activo a false.

La BD contiene la tabla Insumos, esta tiene los campos:
- CodigoInsumos, id del insumo
- Nombre, nombre del insumo
- Stock, cantidad que se tiene del insumo
- Descripcion, descripcion del insumo
- Link_Imagen, link a la imagen del insumo
- Tienda, tienda a la que pertenece el insumo
- Precio, valor que tiene comprar el insumo
- Activo, indica si el insumo se encuentra en uso


## Pedidos[^1], API restful que se comunica con la base de datos BD11_PEDIDOS, cuenta con las requests

- GET/Pedidos, la cual retorna todos los Pedidos.
- POST/Pedidos, la cual ingresa un nuevo Pedido.
- PUT/Pedidos, la cual actualiza un Pedido específico.
- GET/Pedidos/{id}, la cual retorna un Pedido según su ID.
- DELETE/Pedidos/{id}, la cual cambia es estado de Pedido.Activo a false.

La BD contiene la tabla Pedidos, esta tiene los campos

- CodigoPedidos, id del pedido
- CodigoProductos, clave foranea con el id del producto al que corresponde el pedido
- Precio, valor del pedido
- Tienda, tienda a la que corresponde el pedido
- NombreCliente, nombre del cliente que realiza el pedido
- CorreoCliente, correo del cliente que realiza el pedido
- CelularCliente celular del cliente que realiza el pedido
- Fecha, fecha de ingreso del pedido
- Estado, estado del pedido
- Activo, indica si el pedido aun es relevante


## Productos[^1], API restful que se comunica con la base de datos BD11_PRODUCTOS, cuenta con las requests

- GET/Productos, la cual retorna todos los Productos.
- POST/Productos, la cual ingresa un nuevo Producto.
- PUT/Productos, la cual actualiza un Producto específico.
- GET/Productos/{id}, la cual retorna un Producto según su ID.
- DELETE/Productos/{id}, la cual cambia el estado de Producto.Activo a false.

La BD contiene la tabla Productos, esta tiene los campos[^2]
- CodigoProductos, id del producto
- CodigoInsumos, clave foranea compuesta de multiples ids de insumos
- Nombre, nombre del producto
- Precio, precio del producto
- Cantidad, stock del producto
- TiempoFabricacionEstimado, tiempo estimado que demora la elaboración del producto.
- Activo, indica si el producto está en uso

[^1]: Se intentan implementar requests de forma GET/XXXX/{Tienda}, pero no se logra antes de la entrega.

[^2]: Falta agregar el campo "Veces que se ha vendido", esto se resolverá la próxima entrega.
