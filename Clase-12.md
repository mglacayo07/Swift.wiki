# Colecciones
[colecciones.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2012/colecciones.playground)
<pre>
let nombreAnimes = ["One Piece","Dragon Ball","Naruto","Sworth Art Online","Shingeki no Kiogin"]

//Formas de iterar un arreglo
for index in 0...nombreAnimes.count - 1{
    print(index+1,nombreAnimes[index])
}

print("--------------------")
for index in 0..< nombreAnimes.count{
    print(index+1,nombreAnimes[index])
}

print("--------------------")
for index in nombreAnimes.indices{
    print(index+1,nombreAnimes[index])
}

print("--------------------")
for anime in nombreAnimes{
    print(anime)
}


print("--------------------")
for anime in nombreAnimes{
    print(nombreAnimes.firstIndex(of: anime)!,anime) //Saca el indice
}

print("--------------------")
for (index,anime) in nombreAnimes.enumerated(){ //aqui se hace una tupla
    print(index,anime)
}
</pre>

### Tuplas 
Es un conjunto de valor con diferentes tipos<br>
La tupla nos da el valor (Int, String)

![](https://github.com/dwimLacayo/swift/blob/main/clases/Clase%2012/tuplas.png)

### Arreglos no homogéneos

<pre>
let malaData: [Any] = [0,1,2,"hola"] //Un arreglo Any puede tener cualquier data
print(malaData)

print("--------------------")
for data in malaData{
    print(data) //Se imprime como Any
}

print("--------------------")
let malaDataUno = malaData[0] as! Int
let malaDataDos = malaData[1] as! Int
let malaDataTres = malaData[3] as? Int ?? 0
print(malaDataUno+malaDataDos, malaDataTres)

</pre>

### Diccionarios [diccionarios.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2012/diccionarios.playground)
<String,Int>
<pre>
// Diccionarios
// Dictionary<Key_Type>, <Value_type>

//Dictionary <String,Int>
let numeros = ["uno":1,"dos":2,"tres":3,"cuarto":4]

print(numeros)
print(numeros["dos"])

print(numeros["dos",default:0])

print(numeros["siete",default:0]) //Como no existe nada manda el default

var datos = [String: Int]()
datos["uno"] = 1
datos["dos"] = 2

datos["uno"] = 7000
datos["dos"] = 20

print(datos.count,datos)

print("---------------")
datos.removeValue(forKey: "uno")
print(datos.count,datos)

print("---------------")
datos.removeValue(forKey: "todos")
print(datos.count,datos)

datos["colores"] = 20
datos["quince"] = 15

for key in datos.keys{
    print(key,":",datos[key]!) //Cuando es por llave no sabe si existe
}

print("---------------")
for value in datos.values{
    print(value) //Cuando es por valor sabe que es
}

//Fast enumeration sobre un diccionario
print("---------------")
for dato in datos{
    print(dato.key,":",dato.value)
}
</pre>

### Sets
Conjuntos -> SETS<br>
Los conjuntos no permiten valores repetidos (Útil para Geoposicionamiento)<br>
Los sets no tienen un orden

<pre>
var nones = Set<Int>()

for i in stride(from: 1, through: 10, by: 2){
    nones.insert(i)
}

print(nones.count,nones)

nones.insert(7)
nones.insert(11)
print(nones.count, nones)

nones.remove(7)
print(nones.count, nones)

print(nones.isEmpty)
print(nones.contains(7))
print(nones.contains(5))
</pre>

Operaciones con sets

<pre>
var primos: Set = [2, 3, 5, 7, 11]

print(primos.isSubset(of: nones))
print(primos.isDisjoint(with: nones))

let union = primos.union(nones)
print(primos, nones, union)

let intersection = primos.intersection(nones)
print(primos, nones, intersection)

let diferencia = primos.subtracting(nones)
print(primos, nones, diferencia)
</pre>
### Enumeraciones [enumeraciones.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2012/enumeraciones.playground)
Nos permiten poder crear instancias para hacer referencias de mejor forma.
Las practicas del buen programador nos dicen que los enum deben comenzar con mayusculas
<pre>
enum Calificacion{
    case S
    case B
    case MB
}

var examenEvaluacion: Calificacion
</pre>

Para acceder a la información
<pre>
//Acceder de forma inmediata a un valor
examenEvaluacion = .S
print(examenEvaluacion)

var calificacion = Calificacion.B
print(calificacion)
print(type(of: calificacion))

calificacion = .MB
</pre>

¿Que es un protocolo?<br>
Tenemos una clase A y nuestras subclases B y C<br>
Suponiendo que la clase B quiere acceder a métodos de la clase D<br>
El protocolo te pone "requisitos" para que puedas acceder a ella <br>
![https://github.com/mglacay0/swift/blob/main/clases/Clase%2012/protocolo.png](https://github.com/mglacay0/swift/blob/main/clases/Clase%2012/protocolo.png)

CaseIterable es un protocolo para obtener todos los case
<pre>
enum Rubrica: CaseIterable{
  case NoAprobado
  case AprobadoSuficiente
  case Regular
  case Bueno
  case MuyBueno
  case Excelente
}

//Para obeter todos ellos es necesario usar un protocolo
let datosRubrica = Rubrica.allCases
print(datosRubrica, datosRubrica.count)
</pre>

Swtch Case
<pre>
func evalua(from rubrica: Rubrica){
    switch rubrica {
    case .NoAprobado:
        print(5)
    case .AprobadoSuficiente:
        print(6)
    case .Regular:
        print(7)
    case .Bueno:
        print(8)
    case .MuyBueno:
        print(9)
    case .Excelente:
        print(10)
    //default:
    //    print("NP")
    @unknown default:
        print("NP")
    }
}

print("*********")
var examenParcial = Rubrica.Bueno
evalua(from: examenParcial)
print("*********")
</pre>

Podemos incluir funciones en nuestro `enum`
<pre>
enum Rubrica2: CaseIterable{
  case NoAprobado
  case AprobadoSuficiente
  case Regular
  case Bueno
  case MuyBueno
  case Excelente
    
    func evalua(){
        switch self {
        case .NoAprobado:
            print(5)
        case .AprobadoSuficiente:
            print(6)
        case .Regular:
            print(7)
        case .Bueno:
            print(8)
        case .MuyBueno:
            print(9)
        case .Excelente:
            print(10)
        //default:
        //    print("NP")
        @unknown default:
            print("NP")
        }
    }
}

print("*********")
let datosRubrica2 = Rubrica2.allCases
print(datosRubrica, datosRubrica.count)

var examenParcial2 = Rubrica2.MuyBueno
examenParcial2.evalua()
</pre>

Propiedad Calculada dentro de `enum`
<pre>
enum Rubrica3: CaseIterable{
  case NoAprobado
  case AprobadoSuficiente
  case Regular
  case Bueno
  case MuyBueno
  case Excelente
    var evaluacion : Int{
        switch self {
        case .NoAprobado:
            return 5
        case .AprobadoSuficiente:
            return 6
        case .Regular:
            return 7
        case .Bueno:
            return 8
        case .MuyBueno:
            return 9
        case .Excelente:
            return 10
        //default:
        //    print("NP")
        @unknown default:
            print("NP")
        }
    }
}

print("*********")
var examenParcial3 = Rubrica3.Excelente
print(examenParcial3.evaluacion)

</pre>

Podemos nosotros definir que vamos a imprimir Int o string
<pre>
enum Rubrica4: Int{ //si te mando a imprimir que me das Int
  case NoAprobado
  case AprobadoSuficiente
  case Regular
  case Bueno
  case MuyBueno
  case Excelente
    var evaluacion : Int{
        switch self {
        case .NoAprobado:
            return 5
        case .AprobadoSuficiente:
            return 6
        case .Regular:
            return 7
        case .Bueno:
            return 8
        case .MuyBueno:
            return 9
        case .Excelente:
            return 10
        //default:
        //    print("NP")
        @unknown default:
            print("NP")
        }
    }
}

print("*********")
var examenParcial4 = Rubrica4.Regular
print(examenParcial4.rawValue)

</pre>

<pre>
enum Rubrica5: String{ //si te mando a imprimir que me das Int
  case NoAprobado
  case AprobadoSuficiente
  case Regular
  case Bueno = "MUY CREIDO"
  case MuyBueno
  case Excelente
    var evaluacion : Int{
        switch self {
        case .NoAprobado:
            return 5
        case .AprobadoSuficiente:
            return 6
        case .Regular:
            return 7
        case .Bueno:
            return 8
        case .MuyBueno:
            return 9
        case .Excelente:
            return 10
        //default:
        //    print("NP")
        @unknown default:
            print("NP")
        }
    }
}

print("*********")
var examenParcial5 = Rubrica5.Bueno
print(examenParcial5.rawValue)

var tarea = Rubrica5(rawValue: "MuyBueno")
print(tarea)

</pre>

Se puede definir el primer valor y los demas se inclementan
<pre>
enum Rubrica: Int{
  case NoAprobado = 6
  case AprobadoSuficiente
  case Regular
  case Bueno
  case MuyBueno
  case Excelente
}

let calificacion = Rubrica.Bueno
print(calificacion.rawValue)
</pre>

Podemos asociar 2 `enum`<br>
Cuando un `enum` va a ser asociado con otro enum se debe llamar desde el `enum` asociado<br>
Ej. Asociamos Rubrica con Premio; entonces se llama desde Premio

<pre>
enum Premio{
    case consolacion
    case basico
    case mediano(Rubrica) //El premio mediano se basara en la Rubrica
    case grandote
    case gigante
}

let textPremio = Premio.mediano(.Bueno)
print(textPremio)
print("***********")
</pre>

¿Como hacer que el print regrese "Yo soy un premio mediano por que tuve una rubrica de xx"?

<pre>
enum Rubrica2: Int{
    case NoAprobado = 6
    case AprobadoSuficiente
    case Regular
    case Bueno
    case MuyBueno
    case Excelente
}

enum Premio2{
    case consolacion
    case basico
    case mediano(Rubrica2) //El premio mediano se basara en la Rubrica
    case grandote
}

//extension sirbe para agregar más funcionalidad a una clase, enum, etc
extension Premio2: CustomStringConvertible{
    var description: String{
        var resultado: String
        switch self {
            case .mediano(let rubrica):
                resultado = "Yo soy un premio mediano por que tuve una rubrica de \(rubrica.rawValue)"
            default:
                return "no saco nada"
        }
        return resultado
    }
}

let textPremio2 = Premio2.mediano(.Bueno)
print(textPremio2)

</pre>

Como reto termina el switch para imprimir las demás rubricas

<pre>
let premioConsolacion = Premio2.consolacion(.NoAprobado)
print(premioConsolacion) // Yo soy un premio de consolacion por que tuve una rubrica de 6

let premioBasico = Premio2.basico(.AprobadoSuficiente)
print(premioBasico) // Yo soy un premio basico por que tuve una rubrica de 7

let premioMediano = Premio2.mediano(.MuyBueno)
print(premioMediano) // Yo soy un premio mediano por que tuve una rubrica de 10

let premioGrandote = Premio2.grandote(.Excelente)
print(premioGrandote) // Yo soy un premio grandote por que tuve una rubrica de 11
</pre>

### Structs [struct.playground](https://github.com/mglacayo07/swift/tree/main/clases/Clase%2012/struct.playground)
Las estructuras son tipos de dato por valor <br>
![https://github.com/mglacay0/swift/blob/main/clases/Clase%2012/struct.png](https://github.com/mglacay0/swift/blob/main/clases/Clase%2012/struct.png)
<pre>
struct Animal: CustomStringConvertible{
    var nombre: String
    var edad: Int = 0
    var description: String{
        var mensaje = "Yo me llamo \(self.nombre)"
        if self.edad > 0 {
            mensaje = mensaje + " y tengo \(self.edad) años"
        }
        print(mensaje)
        return mensaje
    }
    
    init(nombre: String) {
        self.nombre = nombre
    }
    
    init(nombre: String, edad: Int){
        self.nombre = nombre
        self.edad = edad
    }
}

let perro = Animal(nombre: "Firulais")
let gato = Animal(nombre: "Neko",edad: 2)

</pre>


