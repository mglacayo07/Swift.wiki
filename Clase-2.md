# Introducción a Xcode 

### Sintaxis según las buenas prácticas del programador

Datos importantes comienzan con mayúsculas, como String, class Alumno<br>
variables con minúsculas<br>
Usar tipo camello cuandoSeCreanFuncionesConMuchasPalabras<br>

### Orden de crear el código según las buenas prácticas de un programador

<pre>
   Nombre Clase
   propiedades

	variables simples
	variables complejas	

	inicializadores
	de-init (destructor)

	métodos heredados
	métodos propios

</pre>

# Configurar proyecto en Xcode

Al abrir Xcode tendremos la siguiente pantalla

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/xcode-001.png)

En el primer apartado especificamos para que plataformas vamos a desarrollar la aplicación. (Seleccionar iOS)

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/xcode-002.png)

En el segundo apartado especificamos que tipo de aplicación vamos a desarrollar. (Seleccionar App)

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/xcode-003.png)

Si quisiéramos crear nuestra propia librería podremos seleccionar alguna opción del tercer apartado. (No seleccionar)

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/xcode-004.png)

Damos click en Next una vez que seleccionamos nuestra proyecto para app de solo iOS

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/xcode-005.png)

Product Name: Nombre del proyecto
Organization Identifier: Url de tu proyecto al revés
Bundle Identifier: para identificar la app en el store
Interface: Storyboard
Life Cycle: UIKit App Delegate
Language: Swift
Palomear Use Core Data cuando queremos que nuestra app tenga su propia base de datos

Si quieres sacar tu licencia de developer entra a [https://developer.apple.com/](https://developer.apple.com/)

![](https://github.com/dwimLacayo/swift/blob/main/imagenes/xcode-006.png)

**Panel Izquierda**<br>
Administración del proyecto, grupos, archivos
El archivo más importante es el primero azul que se encarga de la configuración del proyecto<br><br>
**Archivos del Proyecto**<br> 
AppDelegate.swift - es el primero en ejecutarse y tiene la instancia del programa. Ciclo de vida de la aplicación<br>
SceneDelegate.swift - decide cual es la vista con la cual arranca la aplicación. Maneja las vistas de la app<br>
ViewController.swift - código por default para poder iniciar el proyecto (tipo template)<br>
Main.storyboard - canvas o lienzos donde se colocan las vistas de la aplicación<br>
Assests.xcassets - toda la media de imágenes, iconos, videos etc<br>
LaunchScreen.storyboard - Es la bienvenida de la aplicación, se ejecuta en lo que carga la aplicación<br>
Info.plist - Lista de propiedades para indicar permisos y accesos que va a requerir la app para acceder a la información del usuario<br>
Products - todo lo referente a bibliotecas, ya sean nuestras o de terceros<br>

**Panel Central**<br>
Hoja azul es toda la configuración el proyecto

Deployment info indica que tipo de dispositivos voy a utilizar en mi app<br>
Main Interface - cual es el storyboard con el cual la aplicación se está ejecutando<br>
Device Orientation - la orientación que quieres que tenga la app<br>
Status Bar Style - Para ver la barra de hasta arriba de los nuevo dispositivos<br>

App Icons and Launch Images<br>
App Icons Source - los iconos de la app<br>
Launch Screen File - la pantalla de inicio 

### APP DEL DIA: [Proyecto2](https://github.com/mglacayo07/Proyecto2)