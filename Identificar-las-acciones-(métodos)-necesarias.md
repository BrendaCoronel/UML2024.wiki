En un diagrama de clases, las acciones o métodos son funciones que realizan una tarea o un conjunto de tareas dentro de una clase. Pueden ser operaciones que los objetos de la clase pueden llevar a cabo, como agregar un producto a una compra, calcular el total de una compra, o incluso cambiar el estado de un cliente.

En un diagrama de clases UML, las acciones generalmente se colocan en la parte inferior de la clase, debajo de los atributos con el elemento de rombo.
[Recursos para diagramas](https://www.lucidchart.com/pages/es/que-es-un-diagrama-entidad-relacion#discoveryTop)

En base a las clases identificadas (Cliente, Producto, Compra, Empleado, etc.), algunas acciones pueden ser:

# Cliente:

registrarse(): Método para registrar un cliente en el sistema.
actualizarDatos(): Método para actualizar los datos del cliente.
verCompras(): Ver el historial de compras del cliente.

# Producto:

actualizarStock(): Actualizar el stock del producto después de una compra.
aplicarDescuento(): Aplicar un descuento al producto si hay promociones.
verDetalles(): Ver los detalles del producto.

# Compra:

agregarProducto(): Método para agregar un producto a la compra.
calcularTotal(): Método para calcular el total de la compra.
confirmarCompra(): Confirmar la compra y realizar el pago.

# Empleado (y sus subclases como Gerente y Vendedor):

registrarEmpleado(): Método para registrar a un empleado.
asignarTareas(): Método para asignar tareas a un empleado.
generarReporte(): Método para generar un reporte de ventas o desempeño.
mostrarVentas(): Método para mostrar las ventas realizadas por un vendedor.

# Posible código para umple con los métodos agregados a sus clases (adaptar a umple)

```class Cliente {
  String id_cliente;
  String nombre;
  String apellido;
  Integer edad;
  String genero;
  String email;
  String telefono;
  
  // Métodos (Acciones)
  void registrarse();
  void actualizarDatos();
  void verCompras();
}

class Producto {
  String id_producto;
  String nombre_producto;
  String descripcion;
  Float precio;
  Integer stock;
  String tamanio;
  String color;
  
  // Métodos (Acciones)
  void actualizarStock();
  void aplicarDescuento();
  void verDetalles();
}

class Categoria {
  String id_categoria;
  String nombre_categoria;
  
  // Métodos (Acciones)
  void verProductos();
}

class Compra {
  String id_compra;
  Date fecha;
  
  // Métodos (Acciones)
  void agregarProducto(Producto p);
  Float calcularTotal();
  void confirmarCompra();
}

class Detalle_Compra {
  String id_detalle;
  Integer cantidad;
  Float precio_unitario;
  
  // Métodos (Acciones)
  Float calcularSubtotal();
}

class Empleado {
  String id_empleado;
  String nombre_empleado;
  String puesto;
  String telefono;
  
  // Métodos (Acciones)
  void registrarEmpleado();
  void asignarTareas();
}

class Gerente extends Empleado {
  String area_responsable;
  
  // Métodos (Acciones)
  void generarReporte();
}

class Vendedor extends Empleado {
  Integer ventas_realizadas;
  
  // Métodos (Acciones)
  void mostrarVentas();
}
```
# Ajustar la base de datos y el código en Python:

### Luego de agregar las acciones, necesitamos integrarlas en la base de datos SQLite y el código de Python, seguir estos pasos:

1. Actualizar la base de datos SQLite: Para que las operaciones como actualizarStock(), agregarProducto(), calcularTotal(), etc., estén reflejadas en la base de datos, necesitas crear las consultas SQL dentro de los métodos. Por ejemplo:

* actualizarStock(): Esta acción podría actualizar el campo stock en la tabla Producto de la base de datos.
* calcularTotal(): Este método podría realizar una consulta para sumar los precios de los productos en la tabla Compra.

2. Modificar las clases en Python para incluir estas acciones: Ejemplo de cómo se podria escribir las clases en Python con las acciones que acabamos de definir:

```import sqlite3

class Cliente:
    def __init__(self, id_cliente, nombre, apellido, edad, genero, email, telefono):
        self.id_cliente = id_cliente
        self.nombre = nombre
        self.apellido = apellido
        self.edad = edad
        self.genero = genero
        self.email = email
        self.telefono = telefono

    def registrarse(self):
        # Lógica para registrar un cliente en la base de datos
        pass

    def actualizarDatos(self):
        # Lógica para actualizar los datos del cliente
        pass

    def verCompras(self):
        # Lógica para ver las compras realizadas
        pass


class Producto:
    def __init__(self, id_producto, nombre_producto, descripcion, precio, stock, tamanio, color):
        self.id_producto = id_producto
        self.nombre_producto = nombre_producto
        self.descripcion = descripcion
        self.precio = precio
        self.stock = stock
        self.tamanio = tamanio
        self.color = color

    def actualizarStock(self, cantidad):
        # Actualiza el stock en la base de datos
        conn = sqlite3.connect('tienda.db')
        cursor = conn.cursor()
        cursor.execute("UPDATE Producto SET stock = stock - ? WHERE id_producto = ?", (cantidad, self.id_producto))
        conn.commit()
        conn.close()

    def aplicarDescuento(self, descuento):
        # Aplica un descuento al producto
        self.precio -= self.precio * (descuento / 100)


class Compra:
    def __init__(self, id_compra, fecha):
        self.id_compra = id_compra
        self.fecha = fecha

    def agregarProducto(self, producto, cantidad):
        # Agrega un producto a la compra
        pass

    def calcularTotal(self):
        # Calcula el total de la compra sumando el precio de los productos
        pass

    def confirmarCompra(self):
        # Confirma la compra y la guarda en la base de datos
        pass
```
