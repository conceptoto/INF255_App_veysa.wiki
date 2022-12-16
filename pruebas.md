## 1. Prueba "Comprador pide un producto"
#### Descripción: 
- Prueba que consiste en el comprador ingresando un pedido para cierto producto de la sección "catálogo".

#### Precondiciones para la prueba:
- El comprador ingresa como invitado al sistema.

#### Pasos para realizar la prueba:
1. El comprador ingresa a la sección "catálogo".
2. Selecciona uno de los productos disponibles, lo que lo lleva a una página con información específica del mismo.
3. En esta sección clickea el botón "Realizar pedido", llevándole a una página formulario.
4. Ingresa todos los datos necesarios y realiza el pedido.

#### Entradas:
- Corresponde a 1. En la sección de inicio se clickea el botón Catálogo.
- Corresponde a 2. En la sección Catálogo se clickea uno de los productos desplegados en la página.
- Corresponde a 3. En la sección Información Específica se clickea el botón realizar pedido.
- Corresponde a 4. En la sección Pedido se ingresan los datos del usuario y se clickea el botón ingresar pedido.

#### Salidas:
-  Corresponde a 1. La API de productos realiza una request HTTP de tipo GET/Productos/{tienda}  
para obtener todos los productos de la tienda.
- Corresponde a 2. La API de productos realiza una request HTTP de tipo GET/Productos/{id} para obtener la información del producto seleccionado.
- Corresponde a 3. Usando la misma información que en el paso anterior se construye parte del formulario.
- Corresponde a 4. La API de pedidos realiza un request HTTP de tipo POST/Pedidos para ingresar el pedido.

#### Resultado:
- Luego de realizar la prueba, se espera que la API de Pedidos guarde la información relevante de la reserva en formato .json.


## 2. Prueba "Administrador revisa veces que se ha vendido un producto"

#### Descripción:
- Prueba que consiste en que el administrador quiere ver a cantidad de veces que se ha vendido cada producto dentro de la sección "Listado de ventas".

#### Precondiciones para la prueba:
- El administrador se encuentra loggeado en el sistema. 

#### Pasos para realizar la prueba:
1. El administrador ingresa al listado de ventas.
2. En esta página existe un scroll web que se encarga de desplazarse por todos los productos de la tienda. El administrador elije el producto a revisar y lo clickea.

#### Entradas:
- Corresponde a 1. En la página de inicio del administrador se clickea el botón Listado de ventas.
- Corresponde a 2. En la página de listado de ventas se clickea el uno de los productos desplegados en la barra.
 
#### Salidas:
-  Corresponde a 1. La API de productos realiza una request HTTP de tipo GET/productos/{tienda} para obtener todos los productos de la tienda.
- Corresponde a 2. La API de productos realiza una request HTTP de tipo GET/productos/{id} para obtener la información del producto deseado, en esta se encuentran las veces que este se ha vendido y otra información relevante.

#### Resultado:
- Luego de realizar la prueba, se espera que la API de productos retorne tanto el producto como la cantidad de veces que se ha vendido en formato .json. Además, esta información se mostraría en la página WEB.


## 3. Prueba "Funcionario quiere ver información de pedidos"
#### Descripción:
- Prueba que consiste en que el Funcionario quiere ver toda la información importante referente a un pedido

#### Precondiciones para la prueba:
- El Funcionario se encuentra loggeado en el sistema. 

#### Pasos para realizar la prueba:
1. El Funcionario ingresa a la sección "Pedidos"
2. Selecciona uno de los tantos Pedidos disponibles

#### Entradas:
- Corresponde a 1. En la sección de inicio se clickea el botón "Pedidos"
- Corresponde a 2. En la sección "Pedidos" se clickea un pedido especifico dentro del listado.

#### Salidas:
-  Corresponde a 1. La API de productos realiza una request HTTP de tipo GET/pedidos/{tienda} para obtener todos los pedidos de la tienda.
- Corresponde a 2. La API de productos realiza una request HTTP de tipo GET/pedidos/{id} para obtener la información del pedido seleccionado.

#### Resultado:
- Luego de realizar la prueba, se espera que la API de Pedidos retorne toda la información referente del pedido seleccionado en formato .json y además que esta se muestre en la página WEB


## 4. Prueba "Funcionario quiere ingresar un producto"
#### Descripción:
- Prueba que consiste en que el Funcionario quiere poder ingresar un producto al catálogo de la tienda.

#### Precondiciones para la prueba:
- El Funcionario se encuentra loggeado en el sistema. 

#### Pasos para realizar la prueba:
1. El Funcionario ingresa a la sección "Inventario".
2. En la sección inventario ingresa al formulario para agregar productos.
3. Ingresa los datos del nuevo producto/material (más detalle en la sección Servicios de la Wiki) e ingresa este al sistema.

#### Entradas:
- Corresponde a 1. En la sección de inicio se clickea el botón "Inventario"
- Corresponde a 2. En la sección "Inventario" se clickea el botón "agregar producto/material"
- Corresponde a 3. Se llena el formulario y se clickea el botón "ingresar producto/material"

#### Salidas:
-  Corresponde a 1. La API de productos realiza una request HTTP de tipo GET/productos/{tienda} para obtener todos los productos/materiales de la tienda y construir la vista de inventario.
- Corresponde a 3. La API de productos o insumos realiza una request HTTP de tipo POST/Productos o POST/Insumos para poder ingresar el nuevo producto/material.

#### Resultado:
- Luego de realizar la prueba, se espera que la BD de Productos tenga un nuevo producto/material.

## 5. Prueba "Comprador Hace uso de la barra de búsqueda"
#### Descripción:
- Prueba que consiste en que el comprador quiere buscar un producto especifico dentro de la sección "catalogo"

#### Precondiciones para la prueba:
- El comprador ingresa como invitado al sistema.

#### Pasos para realizar la prueba:
1. El comprador ingresa a la sección "Catalogo"
2. Busca producto especifico dentro de la barra de búsqueda
3. Selecciona producto a buscar

#### Entradas:
- Corresponde a 1. En la sección de inicio se clickea el botón Catalogo.
- Corresponde a 2. En la sección Catalogo se clickea la barra de búsqueda y se ingresa nombre del producto a buscar
- Corresponde a 3. En la sección Catalogo se selecciona el producto especificado

#### Salidas:
-  Corresponde a 1. La API de productos realiza una request HTTP de tipo GET/productos/{tienda} para obtener todos los productos de la tienda.
- Corresponde a 2. La API de productos realiza una request HTTP de tipo GET/productos/{tienda}/{nombre}[^1] para obtener el producto a buscar.

#### Resultado:
- Luego de realizar la prueba, se espera que la API de Productos retorne el/los productos que se está/n buscando y además que se muestre/n en la página WEB.

[^1]: Esta request aún no se implementa