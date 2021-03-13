¿Qué es un genérico?
Tener un tipo de dato general que englobe los datos que tengamos que manejar

<pre>
func intercambiaGenerico<T>(a: inout T, b: inout T){
    let temp = a
    a = b
    b = temp
}
var x: Int = 10
var y: Int = 50

print("Antes x:\(x) y:\(y)")
intercambiaGenerico(a: &x, b: &y)
print("Después x:\(x) y:\(y)")

var a: String = "hola"
var b: String = "mundo"
print("Antes x:\(a) y:\(b)")
intercambiaGenerico(a: &a, b: &b)
print("Después x:\(a) y:\(b)")
</pre>
`inout` hace referencia a una dirección `&a` envia en la función la dirección

<pre>
class Lista<T>{
    var items = [T]()
    
    func add(item: T){
        items.append(item)
    }
    
    func suma() -> T where T: Numeric{
        items.reduce(0,+)
    }
}

var stringLista = Lista<String>()
var intLista = Lista<Int>()

var numeritos = Lista<Int>()
numeritos.add(item: 1)
numeritos.add(item: 2)
numeritos.add(item: 3)
print(numeritos)
print(numeritos.suma())
</pre>

## App Del Día
**Paso 1.** Crea tu proyecto en xcode<br>
**Paso 2.** Crea tu proyecto en firebase y copia el archivo de GoogleService-Info<br>
**Paso 3.** Abrir la consola como indica firebase y después de nuestro pod init en consola agregar los siguientes pods en el archivo Podfile
<pre>
  pod 'Firebase/Firestore'
  pod 'FirebaseFirestoreSwift
  pod 'Firebase/Analytics
</pre>
**Paso 4.** Después de instalar con `pod init` abrimos nuestro archivo con open tuarchivo.xcworkspace<br>
**Paso 5.** Agregar en nuestro Main.storyboard una tabla y un botón<br>
**Paso 6.** Agregar en nuestro View controller el dataSource y el delegate de la tabla<br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2015/1%20%20datasource.png)<br>
**Paso 7.** Agregar la tabla y el botón a nuestro ViewController<br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2015/2%20vistacontrolador.png)<br>
**Paso 8.** Agregamos una celda prototipo en la tabla <br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2015/3%20prototype%20cells.png)<br>
**Paso 9.** Agregamos un Identifier a la celta <br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2015/4%20identifier.png)<br>
**Paso 10.** Agregamos en AppDelegate.swift el import y el configure
<pre>
import Firebase
.
.
.
   func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        FirebaseApp.configure()
        return true
    }
</pre>
**Paso 11.** En ViewController.swift realizamos la declaración de la conexión a la base
<pre>
import Firebase
.
.
.
let db = Firestore.firestore()
</pre>
**Paso 12.** Creamos una función para traer a los usuarios en ViewController.swift
<pre>
    func traerUsuarios(){
        db.collection("users").getDocuments{(snapshot,error) in
            if let error=error{
                print("Error al obtener la lista: \(error.localizedDescription)")
            }else{
                for document in snapshot?.documents{
                    print("\(document.documentID) => \(document.data())")
                }
                
            }
            
        }
    }
<pre>
**Paso 13.**  Hacemos una extensión de UITAbleViewDataSource
<pre>
extension ViewController: UITableViewDataSource{
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return 1
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let celda = tableView.dequeueReusableCell(withIdentifier: "celdaUsuario",for: indexPath)
        
        return celda
    }
}
</pre>
Ejecutamos la app para revisar que esta bien la app
**Paso 14.**  Creamos un nuevo archivo Modelo.swift y agregamos el modelo de nuestra tabla en firebase
<pre>
struct User{
    var id: String
    var nombre: String
    var edad: Int
}
</pre>
**Paso 15.** Agregamos el siguiente código en ViewController.swift
<pre>
import UIKit
import Firebase

class ViewController: UIViewController {

    let db = Firestore.firestore()
    var usuario: [User] = []
    @IBOutlet weak var tabla: UITableView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        traerUsuarios()
        // Do any additional setup after loading the view.
    }

    @IBAction func agregarUsuario(_ sender: UIButton) {
    }
    
    func traerUsuarios(){
        db.collection("users").getDocuments{(snapshot,error) in
            if let error=error{
                print("Error al obtener la lista: \(error.localizedDescription)")
            }else{
                for document in snapshot!.documents{
                    print("\(document.documentID) => \(document.data())")
                    let id = document.documentID as? String ?? ""
                    let diccionario = document.data()
                    let nombre = diccionario["nombre"] as? String ?? "Sin Nombre"
                    let edad = diccionario["edad"] as? Int ?? 0
                    
                    let userTemp = User(id: id, nombre: nombre, edad: edad)
                    self.usuario.append(userTemp)
                }
                self.tabla.reloadData()
            }
            
        }
    }
    
}

extension ViewController: UITableViewDataSource{
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return usuario.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let celda = tableView.dequeueReusableCell(withIdentifier: "celdaUsuario",for: indexPath)
        celda.textLabel?.text = usuario[indexPath.row].nombre
        return celda
    }
}
</pre>
Código Final: [https://github.com/mglacayo07/FirebaseDataBase](https://github.com/mglacayo07/FirebaseDataBase)