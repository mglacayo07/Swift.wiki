# Introducción a Xcode
### Crear un nuevo playground en blanco
<pre>
import UIKit
var str = "Hello,playground"
</pre>
UIKit importa todo lo regrerente a UIKit, vistas, botones, etiquetas, sliders, en resumen todo lo visual

Para declarar las variables unicamente se utiliza `var`, se infiere el tipo de dato y es estricto, una vez definido un tipo de dato no se puede redefinir.

<pre>
var color = "rojo"   // Se toma como string
color = 10           //Marcara error porque no se puede redefinir
</pre>

Para definir variables que vana estar utilizandose en la ejecución y son constantes, es decir, no cambiaran de valor se definen con `let`

<pre>
let edad = 28
</pre>

### Tipos de datos básicos -> String, Int, Double, Float, Bool

Declaración de una variable

<pre>
var respuesta: String = "Verdadero" // var nombre_de_variable: tipo_de_dato = "valor asignado a la variable"
</pre>

### Tipos de dato por valor

En estos tipos de datos se afecta únicamente a la copia que se esta utilizando, estos tipos de dato se usan cuando no requieres herencia<br>
`struct` es un tipo de dato por valor, por lo que solo se afecta la copia que se utiliza. <br>
En swift se pueden crear tipos de datos propios con Struct.<br>
Los Struct están en la pila(Stack)

<pre>
struct Animal {
  var nombre String
}
</pre>

### Tipos de dato por referencia

Se afecta directamente la clase; aqui se habla de espacios de memoria, estos tipos de dato se usan cuando requieres herencia<br>
¿Cuando se usan estos tipos de datos?
  1. Cuando es necesario tener la herencia (`class`)
  2. Si y solo si hay que modelar datos o van a pasar por varias capas y van a ser modificados
  3. Cuando hay que modificar en tiempo de ejecución el objeto

<pre>
class Coche{
   
    var marca: String
    
    init(marca: String){
        self.marca = marca
}
</pre>

Si se usan clases hay que poner `let` ya que no va a cambiar la dirección de memoria
<pre>
   let vocho = Coche(marca: "vw")
   let michi = Animal(nombre: "ToWi")
</pre>

### NOTAS ADICIONALES
Las clases generan leak memory si no se libera la memoria<br>
`Enum` - Tipos enumerados<br>
weak, strong, unowed   ARC automatic reference count

### APP DEL DIA: [Proyecto1](https://github.com/mglacayo07/Proyecto1)