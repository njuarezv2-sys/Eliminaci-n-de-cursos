# Eliminaci-n-de-cursos
Uso de listas, funciones y modularizaciòn
# Listas de ejemplo para eliminar curso
cursos_lista = ["Matemática", "Programación", "algebra lineal"]
notas_lista = [85, 70, 78]

def borrar_curso():
    if not cursos_lista:
        print("No hay cursos registrados.")
        return
    
    print("\nCursos registrados:")
    for i, c in enumerate(cursos_lista):
        print(f"{i+1}. {c} - Nota: {notas_lista[i]}")

    try:
        num = int(input("Ingrese el número del curso a eliminar: "))
        if 1 <= num <= len(cursos_lista):
            conf = input(f"¿Seguro que desea borrar '{cursos_lista[num-1]}'? (s/n): ").lower()
            if conf == "s":
                print(f"Curso '{cursos_lista.pop(num-1)}' eliminado.")
                notas_lista.pop(num-1)
            else:
                print("Operación cancelada.")
        else:
            print("Número inválido.")
    except ValueError:
        print("Debe ingresar un número válido.")


borrar_curso()
