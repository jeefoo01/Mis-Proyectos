import sqlite3

DB_NAME = "stock.db"

def conectar():
    return sqlite3.connect(DB_NAME)

def crear_tabla():
    conexion = conectar()
    cursor = conexion.cursor()

    cursor.execute("""
        CREATE TABLE IF NOT EXISTS productos (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nombre TEXT NOT NULL,
            categoria TEXT NOT NULL,
            stock INTEGER NOT NULL,
            precio REAL NOT NULL
        )
    """)

    conexion.commit()
    conexion.close()

def agregar_producto():
    nombre = input("Nombre del producto: ")
    categoria = input("Categoría: ")
    stock = int(input("Stock: "))
    precio = float(input("Precio: "))

    conexion = conectar()
    cursor = conexion.cursor()

    cursor.execute("""
        INSERT INTO productos (nombre, categoria, stock, precio)
        VALUES (?, ?, ?, ?)
    """, (nombre, categoria, stock, precio))

    conexion.commit()
    conexion.close()

    print("Producto agregado correctamente.")

def listar_productos():
    conexion = conectar()
    cursor = conexion.cursor()

    cursor.execute("SELECT * FROM productos")
    productos = cursor.fetchall()

    conexion.close()

    if len(productos) == 0:
        print("No hay productos cargados.")
        return

    for producto in productos:
        print(f"ID: {producto[0]} | Nombre: {producto[1]} | Categoría: {producto[2]} | Stock: {producto[3]} | Precio: ${producto[4]}")

def buscar_producto():
    nombre = input("Ingrese el nombre a buscar: ")

    conexion = conectar()
    cursor = conexion.cursor()

    cursor.execute("SELECT * FROM productos WHERE nombre LIKE ?", (f"%{nombre}%",))
    productos = cursor.fetchall()

    conexion.close()

    if len(productos) == 0:
        print("No se encontraron productos.")
        return

    for producto in productos:
        print(f"ID: {producto[0]} | Nombre: {producto[1]} | Categoría: {producto[2]} | Stock: {producto[3]} | Precio: ${producto[4]}")

def actualizar_stock():
    producto_id = int(input("Ingrese el ID del producto: "))
    nuevo_stock = int(input("Ingrese el nuevo stock: "))

    conexion = conectar()
    cursor = conexion.cursor()

    cursor.execute("UPDATE productos SET stock = ? WHERE id = ?", (nuevo_stock, producto_id))

    conexion.commit()
    conexion.close()

    print("Stock actualizado correctamente.")

def eliminar_producto():
    producto_id = int(input("Ingrese el ID del producto a eliminar: "))

    conexion = conectar()
    cursor = conexion.cursor()

    cursor.execute("DELETE FROM productos WHERE id = ?", (producto_id,))

    conexion.commit()
    conexion.close()

    print("Producto eliminado correctamente.")

def menu():
    crear_tabla()

    while True:
        print("\n--- Sistema de Stock ---")
        print("1. Agregar producto")
        print("2. Listar productos")
        print("3. Buscar producto")
        print("4. Actualizar stock")
        print("5. Eliminar producto")
        print("6. Salir")

        opcion = input("Seleccione una opción: ")

        if opcion == "1":
            agregar_producto()
        elif opcion == "2":
            listar_productos()
        elif opcion == "3":
            buscar_producto()
        elif opcion == "4":
            actualizar_stock()
        elif opcion == "5":
            eliminar_producto()
        elif opcion == "6":
            print("Programa finalizado.")
            break
        else:
            print("Opción incorrecta. Intente nuevamente.")

if __name__ == "__main__":
    menu()
