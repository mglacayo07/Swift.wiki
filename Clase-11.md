# Repaso de swift

### NOTAS PREVIAS AL CÓDIGO

[https://www.indiehackers.com/](https://www.indiehackers.com/)

[https://repl.it/](https://repl.it/)  ----- Herramienta para aprender de manera grupal código

REPL -> lee evalua imprime

[https://llvm.org/](https://llvm.org/)<br>
LLV - > Low Level Virtual Machine<br>
Es un stack de compiladores que nos permite tener varias versiones
llvm.org

### Crear Playground - en el repositorio esto corresponde a clase_11.playground

`let` define constantes por lo que son inmutables<br>
`var` define variables mutables (puede cambian su valor)

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/Clase%2011/clase11_a.png)
1. **¿Quién es más rápido a la hora de consultar el valor en memoria?**<br>
--Cuando llamamos un `let` solo hacemos un ciclo de reloj porque la dirección de memoria es la misma<br>
--Cuando llamamos un `var` la memoria podría cambiando por lo que no es un ciclo de reloj<br>
**RESPUESTA**: las variables `let` son más rápidas. Siempre debemos preguntarnos cuando 

2. **Variables más usadas en swift** <br>
String Bool Int Double Float<br>
todo por default en número es Double

3. **Inferencia de datos**<br>
Análisis léxico - significa que lo que revisa en hola es primero como esta escrito. Si es un objeto<br>
Análisis sintáctico - revisa que se escribe como va el lenguaje, después que vea si tiene un problema<br>
Análisis semántico - <br>
Después del análisis swift infiere el tipo de dato por lo que estamos guardando en memoria
Un let no puede cambiar de valor

<pre>
let saludo = "hola"
x = Int(saludo) //Esto regresa un nil porque no se puede cambiar el valor de saludo
</pre>

Optionals es la capacidad que tienen nuestras variables para manejar valores nulos

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/Clase%2011/clase11_b.png)<br>
En swift todo es un objeto.

4. **Declarar una variable** 
let o var<br>
Nombre<br>
: <br>
Tipo de dato<br>
=<br>
Valor
<pre>
  let data: String = "Esto es un data"
</pre>

5. **Alias**<br>
Podemos crear "renombrar" un tipo de dato 
<pre>
  typealias USDollars = Double
  let cantidad: USDollars  = 34.4
  print(cantidad)
</pre>

6. **Valores numéricos**<br>
En swift todo es double por default
<pre>
5 + 4   //infija
+ 5 4   //prefija
5 4 +   //postfija
</pre> 

Promoción automática de literales. Son valores y los suma
<pre>
 let suma = 5 + 3 
 print(suma)
</pre>

Inferencia. infiere que el primero es int y el segundo es double y no lo puede hacer la suma por semántica (int con int, double con double)
<pre>
 let izq = 5
 let der = 4.5
 print(izq + der) //marca error no puede sumar int con double
</pre>

7. **Casting** <br>
as  convierte del lado derecho a lo que esta al lado izquierdo<br>
as! convierte del lado derecho a lo que esta al lado izquierdo porque estoy seguro que se puede<br>
as? convierte del lado derecho a lo que esta al lado izquierdo aunque no estoy seguro que se puede

8. **Nulos** <br>
Con el operador ? podemos facultar una variable a tomar el valor de nulo

Nil Coalescing Operator 
<pre>
var nombre Alumno: String?
nombreAlumno = nil

if nombreAlumno != nil{
  print(nombreAlumno!)
}else{
  print("nombreAlumno no tiene valor")
}
</pre>

Esto `if` anterior se resume con el operador `??`
<pre>
print(nombreAlumno ?? "nombreAlumno tiene un nil")
</pre>

Optional Binding If let
<pre>
nombreAlumno = "yui"
if let nombreTemp = nombreAlumno{
    print(nombreTemp)
}else{
    print("tiene un nil")
}
</pre>
Después de salir del if la variable nombreTemp se borra del stack y deja de existir

Usando funciones
<pre>
func nombreFuncion(_ nombreAlumno: String?){
    if let nombreAlumno = nombreAlumno{
        print(nombreAlumno)
    }else{
        print("error!!!")
    }
}
</pre>

Guard Binding.<br>
El guard let hace que salgas de la función en caso de que la variable sea nulo.

<pre>
func valida(_ nombreParametro: String?) -> String{
    guard let nombreAlumno = nombreParametro else{ //Crea la variable nombreAlumno con el dato de nombreParametro
        return "Hay nulo" //En caso de que sea nulo te regresa de aqui la data
    }
    print("Mi variable sigue viva \(nombreAlumno)")
    
    return "ok"
}
</pre>

9. **Array**
Es un conjunto de datos del mismo tipo de dato<br>
Se puede declarar de distintas formas un array
<pre>
let primos: Array<Int>

let primos2: [Int]
let primos3: [Int] = [2,3,5,7]

let primosNombres: [String] = ["two","three","five","seven"]

func saluda(nombre: String) -> String{
    return "Hola \(nombre)"
}

for item in primosNombres{
  print(saluda(nombre: item))
}

//Esta funcion espera un array
func saluda2(nombre: [String]) -> String{
    return "Hola \(nombre[0])"
}

print(saluda2(nombre: primosNombres))
</pre>