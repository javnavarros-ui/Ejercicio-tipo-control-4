# Ejercicio-tipo-control-4
Ejercicio tipo control 4 para prueba 4
# Sistema de Gestión de Inventario
# Programa simple hecho como ejercicio de práctica
# Programación en Python - Control 4

inventario = {}

# -----------------------------
# Función para agregar producto
# -----------------------------
def agregar_producto():
    print("\n--- AGREGAR PRODUCTO ---")

    nombre = input("Ingrese nombre del producto: ")

    # Validar que no esté repetido
    if nombre in inventario:
        print("El producto ya existe. Intente con otro nombre.")
        return

    # Validar categoría
    categoria = input("Ingrese categoría (Electrónica, Muebles, Ropa): ")
    categorias_validas = ["Electrónica", "Muebles", "Ropa"]

    if categoria not in categorias_validas:
        print("Categoría inválida. Intente nuevamente.")
        return

    # Validar cantidad
    try:
        cantidad = int(input("Ingrese cantidad disponible: "))
        if cantidad < 0:
            print("Cantidad inválida. Debe ser un número mayor o igual a 0.")
            return
    except ValueError:
        print("Debe ingresar un número entero para la cantidad.")
        return

    # Guardar en el inventario
    inventario[nombre] = {
        "categoria": categoria,
        "cantidad": cantidad
    }

    print("¡Producto agregado con éxito!")


# -----------------------------
# Función para buscar producto
# -----------------------------
def buscar_producto():
    print("\n--- BUSCAR PRODUCTO ---")
    nombre = input("Ingrese nombre del producto: ")

    if nombre in inventario:
        producto = inventario[nombre]
        print(f"El producto pertenece a la categoría: {producto['categoria']} "
              f"y tiene una cantidad disponible de: {producto['cantidad']}")
    else:
        print("El producto no se encuentra.")


# -----------------------------
# Función para eliminar producto
# -----------------------------
def eliminar_producto():
    print("\n--- ELIMINAR PRODUCTO ---")
    nombre = input("Ingrese nombre del producto: ")

    if nombre in inventario:
        del inventario[nombre]
        print("¡Producto eliminado con éxito!")
    else:
        print("¡No se pudo eliminar el producto!")


# -----------------------------
# Función para mostrar menú
# -----------------------------
def mostrar_menu():
    print("\nMENU PRINCIPAL")
    print("1. Agregar producto.")
    print("2. Buscar producto.")
    print("3. Eliminar producto.")
    print("4. Salir.")


# -----------------------------
# Función principal (main)
# -----------------------------
def main():
    opcion = 0

    while opcion != 4:
        mostrar_menu()
        try:
            opcion = int(input("Ingrese opción: "))
        except ValueError:
            print("Debe ingresar un número!")
            continue

        if opcion == 1:
            agregar_producto()
        elif opcion == 2:
            buscar_producto()
        elif opcion == 3:
            eliminar_producto()
        elif opcion == 4:
            print("Programa terminado...")
        else:
            print("¡Debe ingresar una opción válida!")


# Inicio del programa
main()
