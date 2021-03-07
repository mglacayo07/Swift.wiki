### Notas Previas

**Principios S.O.L.I.D**
* S = Single Responsibility Principle
* O = Open/Close Principle
* L = Liskov Substitution Principle
* I = Interface Segregation Principle
* D = Dependency Version Principle

**WebSocket**<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/websocket_firebase.png)

# FireBase
**Paso 0.** Crear proyecto en FireBase<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/firebase0.png)<br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/firebase1.png)<br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/firebase2.png)<br>![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/firebase3.png)<br>
**Paso 1.** Crear nuestro proyecto en Xcode y lo ejecutamos para ver que todo esta en orden<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/xcode1.png)<br>
**Paso 2.** Abrir la terminal en la ruta de nuestro proyecto<br>
**Paso 3.** Ejecutamos los siguientes comandos
<pre>
pod init
sudo nano Podfile 
</pre>
Editamos nuestro archivo y ponemos el siguiente código:
<pre>
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'firebase' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for firebase
    pod 'Firebase/Auth'
    pod 'Firebase/Core'
    pod 'Firebase/Database'
    pod 'Firebase/Storage'
    pod 'FirebaseUI/Storage'

end
</pre>
Guardamos el archivo, cerramos nuestro proyecto en xcode, instalamos los `pod` y abrimos desde la consola nuestro proyecto
<pre>
pod install
open firebase.xcworkspace 
</pre>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2014/comandos.png)<br>
**Paso 5.** Descargar de nuestro aplicación en firebase nuestro GoogleService-Info.plist y lo agregamos a nuestro proyecto
IMEAGEN DEL DIRECTORIO
**Paseo 6.** En el Archivo AppDelegate.swift agregamos el siguiente código:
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
**Paseo 7.** Crearemos un usuario en nuestro proyecto de firebase, pase ello agregamos el siguiente código en ViewController.swift
<pre>
import UIKit
import Firebase

class ViewController: UIViewController {
    
    let email: String = "mg@yui.mx"
    let password: String = "abc1234"
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        createUser(email:email,password:password)
    }
    
    func createUser(email:String, password: String){
        Auth.auth().createUser(withEmail: email, password: password) { (result, error) in
            if let error = error{
                print("Error \(error)")
            }else{
                print("Usuario creado: \(result?.user.uid)")
            }
        }
        
    }
}
</pre>
Ejecutamos el código y revisamos la consola. Debe estar el usuario creado en nuestro proyecto de firebase.
**Paseo 8.** Creamos nuestras funciones de inicio de sesión y de cerrar sesión
<pre>
    
    func singIn(email:String,password: String){
        Auth.auth().signIn(withEmail: email, password: password) {
            (result, error) in
            if let error = error{
                print("Error \(error)")
            }else{
                print("Usuario autenticado: \(result?.user.uid)")
            }
        }
    }
    
    func singOut(){
        do{
            try Auth.auth().signOut()
        }catch{
            print("Error")
        }
        
    }
</pre>
**Paseo 9.** Creamos en nuestro Main.storyboard nuestra vista para iniciar sesión
IMAGESNES AQUI

pod install

