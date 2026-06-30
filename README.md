# IDS_ActF2_POO_GregorioGomez
App simple de gestion de asistencia en alumnos de jardin de niños


print ("........................................................")
print ("      GESTION DE ASISTENCIA JARDIN DE NIÑOS      ")
print ("........................................................")

# En Python la clase se decalara con el uso de palabra clave "class"

class Alumnos: # Declaracion de clases POO 

# el uso del constructor init, se expresa con doble guion de lo contrario no se ejecuta

    def __init__(self, nombre, edad, grado, grupo): # Atributos
        self.nombre = nombre
        self.edad = edad
        self.grado = grado
        self.grupo = grupo
        self.asistencia = False # por defecto el alumno empieza en ausente
    
    def registrar_asistencia(self):    # registro de asistencia (metodos)
        self.asistencia = True 
        print(f"-> Registro de asistencia para {self.nombre}.")
            
    def mostrar_info (self):
        self.estado = "presente" if self.asistencia else "ausente"
        
        print ("\n ---- Datos del alumno ----")
        print (f"Nombre: {self.nombre} - Edad {self.edad} años")
        print (f"Nivel {self.grado}{self.grupo}")
        print (f"Asistencia: {self.estado}")
        
    
    
 # la Instanciación se coloca fuera de la clase y pegado al margen
 # el programa se corre pero no muestra los datos si este no se encuentra alineado
    
        
    # Instanciación, Creación de objetos

alumno1 = Alumnos ("Sofía Martinez", 5, "2°" , "A")
alumno2 = Alumnos ("Jorge Sanchez", 6, "3°",  "A")
alumno3 = Alumnos ("Rocio Hernandez", 6, "3°", "B")
alumno4 = Alumnos ("Christian Lopez", 4, "1°", "A")
        
Lista_alumnos = [alumno1, alumno2, alumno3, alumno4]

print("\n--- Asistencia inicial ---")
for alumno in Lista_alumnos:
    alumno.mostrar_info()

    # Registro de asistencia
    
print("\n * Registrando asistencia... * \n")
    
alumno1.registrar_asistencia()
alumno2.registrar_asistencia()
alumno3.registrar_asistencia()
alumno4.registrar_asistencia()

print("\n * Estado de asistencia actualizado * \n")
for alumno in Lista_alumnos:
    alumno.mostrar_info()
