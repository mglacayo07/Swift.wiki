# Funciones, Estructuras, Clases

Consulta en linea de comandos

Consulta en la aplicación

### Closure (Función anónima) [closure.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2013/closure.playground)
 
**Declaración** <br>
se comienza con llave, parámetros, y finalmente return. Se identifica por el comando `in`

<pre>
/*
 {
 (<#parametros#>) -> <#return-type#> in
 <#statements#>
 }
 */

let closure1 = { () -> Void in
    print("HOLA MUNDO")
}

</pre>

**Firma de la Función**<br>
![https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2013/closure.png](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2013/closure.png)<br>

**Closure con 1 parámetro**
Aqui tenemos una firma que nos esta pidiendo un parámetro string y no devuelve nada
<pre>
let closure2 = {(name: String) -> Void in
    print("Hola\(name)")
}
closure2("Maria")
</pre>

**Closure como función**
Esta función nos pide una función que pase como parámetro un string y no devuelva nada. closure2 cumple con los parametros de `TestCloure`
<pre>
func TestCloure (funcion: (String) -> Void){
    funcion("Cadena")
}

TestCloure(funcion: closure2)
</pre>

![https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2013/closures_firmas.png](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2013/closures_firmas.png)<br>

**RETO**<br>
Recibe 2 números enteros y que devuelva 1 double y un entero, el double es la division y el entero es la suma. Intenta realizarlo, si quieres ver la solución consulta el repositorio: [reto_closure.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2013/reto_closure.playground)

**Trailing Closure**
Se reciben 2 parámetros, el primero es un entero y el segundo es un closure que no recibe ni devuelve nada
<pre>
func imprimeClosure(num:Int,closure:()->Void){
    for _ in 0..<num{
        closure()
    }
}

let closure = {()->Void in
    print("HOLA MUNDO")
}

imprimeClosure(num: 5, closure: closure)
imprimeClosure(num: 2, closure: {print("Adios ...")})

//AHORA SI UN Trailing Clouser
//Aquí se da por entendido que es un closure y que se ejecuta al final. 
imprimeClosure(num: 4){
    print("Trailing")
}</pre>
Ejemplo de Trailing closure
<pre>
func imprimeClosure_2(num:Int, closure: (_: String)->Void){
    for _ in 0..< num{
        closure("pura función")
    }
}

imprimeClosure_2(num: 4){
    print("hola desde \($0)")
}
</pre>
![https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2013/closure%20trailing.png](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2013/closure%20trailing.png)

### Closures & Array<br>
Iterando un arreglo con closures. `map` es una función para iterar natural de swift
<pre>
let alumnos = ["Maria","Lulu","Richie","Martha"]

alumnos.map{ nombre in
    print("Hola \(nombre)")
}
print("---------------")
alumnos.map{
    print("Hola alumnos \($0)")
}
</pre>

Mapea array y crear closure que recibe string y regresa string 
<pre>
print("---------------")
var mensajes = alumnos.map{
    (nombre: String) -> String in
        return "Bienvenido \(nombre)"
}

for mensaje in mensajes{
    print(mensaje)
}
</pre>
EJERCICIO solución [ejercicio_clase13.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2013/ejercicio_clase13.playground)
1. Crear arreglo de 100 números
2. 2 closures - Uno dice si es pares y otro si es nones
3. Usar .map
4. imprime si es par y otro que imprime los nones

### STRUCT [api.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2013/api.playground)<br>
Ejemplo de una api de StarWars que trae los nombres de los personajes desde la página [https://swapi.dev/](https://swapi.dev/)
<pre>
struct StarWarsPeople: Codable{
  var name: String
}

struct Results: Codable{
    var results: [StarWarsPeople]
    var count: Int
}
import Foundation

let url = URL(string: "https://swapi.dev/api/people/")!

URLSession.shared.dataTask(with: url) { (data, response, error) in
    if let error = error{
        print("Error",error)
    }else{
       if let data = data{
            do{
                let jsonDecoder = JSONDecoder()
                let parsedJSON = try jsonDecoder.decode(Results.self, from: data)
                print(parsedJSON.count)
                for person in parsedJSON.results{
                    print(person.name)
                }
            }catch{
                print("error")
            }
        }        
    }
}.resume()
</pre>