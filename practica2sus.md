# piton-2
practica 2
import practica2 as p  # Asumiendo que este módulo contiene funciones adicionales
# Si no existe, puedes eliminar esta línea

def elegir_frase():
    frase = input("Elige la frase: ")
    return frase

def convertir_lista(frase):
    return frase.split()

def convertir_mayusculas(lista):
    return [palabra.upper() for palabra in lista]

def contar_palabra(lista):
    palabra = input("¿Qué palabra quieres contar en la frase?: ")
    cantidad = lista.count(palabra)
    print(f"La palabra '{palabra}' aparece {cantidad} veces.")

def reemplazar_palabra(frase):
    antigua = input("¿Qué palabra quieres reemplazar?: ")
    nueva = input("¿Por cuál palabra la quieres reemplazar?: ")
    frase_modificada = frase.replace(antigua, nueva)
    print("Frase modificada:", frase_modificada)
    return frase_modificada

def menu():
    frase = ""
    lista = []
    entrar = True

   while entrar:
        print("\nBienvenido al modificador de cadenas")
        print("1 :: Ingrese una frase")
        print("2 :: Lista de palabras")
        print("3 :: Convertir cada palabra a mayúsculas")
        print("4 :: Contar cuántas veces aparece una palabra")
        print("5 :: Reemplazar una palabra por otra")
        print("6 :: Salir")

  try:
            op = int(input("Seleccione una opción: "))
        except ValueError:
            print("Por favor, ingrese un número válido.")
            continue

  if op == 1:
            frase = elegir_frase()
            lista = convertir_lista(frase)
        elif op == 2:
            if lista:
                print("Lista de palabras:", lista)
            else:
                print("Primero ingrese una frase.")
        elif op == 3:
            if lista:
                mayusculas = convertir_mayusculas(lista)
                print("Palabras en mayúsculas:")
                for palabra in mayusculas:
                    print(palabra)
            else:
                print("Primero ingrese una frase.")
        elif op == 4:
            if lista:
                contar_palabra(lista)
            else:
                print("Primero ingrese una frase.")
        elif op == 5:
            if frase:
                frase = reemplazar_palabra(frase)
                lista = convertir_lista(frase)
            else:
                print("Primero ingrese una frase.")
        elif op == 6:
            print("Gracias por usar el programa.")
            entrar = False
        else:
            print("Opción no válida. Intente de nuevo.")

# Ejecutar el menú
menu()

