**Paso 1.** Crear nueva app en xcode<br>
**Paso 2.** Crear nuestros pods<br>
<pre>
  pod 'Firebase/Storage'
  pod 'FirebaseUI/Storage'
</pre>
**Paso 3.** Abrimos nuestro archivo .xcworkspace<br>
**Paso 4.** Ir a nuestro proyecto de Firebase a la ventana de Storage->Rules cambiar el código por `if true`<br><br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/2%20Rules.png)<br>
**Paso 5.** Creamos una nueva app en Firebase y ponemos nuestro archivo de GoogleService-Info.plist en nuestro archivo<br>
**Paso 6.** Ejecutamos nuestra app para verificar que todo este en orden<br>
**Paso 7.** Agregamos a nuestro Main.storyboard un imageView y un button<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/3%20image%20button.png)<br>
**Paso 8.** Conectamos nuestra imagen y la acción del botón con el controlador<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/4%20vistacontrolador.png)<br>
**Paso 9.** Agregamos el código a nuestro botón<br>
<pre>
import UIKit

class ViewController: UIViewController{

    @IBOutlet var userImageView: UIImageView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
    }
    
    @IBAction func uploadImage(_ sender: UIButton){
        let userImagePicker = UIImagePickerController() //Abre una vista que permite elegir algun elemento de las fotos
        
        //Implementamos los métodos del controlador
        userImagePicker.delegate = self //Los métodos que vayamos a desarrollar los manejara el ViewController
        userImagePicker.sourceType = .photoLibrary //Cual va a ser mi fuente
        userImagePicker.mediaTypes = ["public.image"] //Arreglo de cadenas de los posibles medios a escoger
        present(userImagePicker, animated: true, completion: nil)
    }
}

extension ViewController: UIImagePickerControllerDelegate{
    
}

extension ViewController: UINavigationControllerDelegate{
    
}
</pre>
**Paso 10.** Ejecutamos nuestra app<br> 
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/5%20ejecucion1.png)<br> 
**Paso 10.** Agregamos el código en nuestra extension ViewController: UIImagePickerControllerDelegate<br> 
<pre>
import UIKit

class ViewController: UIViewController{

    @IBOutlet var userImageView: UIImageView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
    }
    
    @IBAction func uploadImage(_ sender: UIButton){
        let userImagePicker = UIImagePickerController() //Abre una vista que permite elegir algun elemento de las fotos
        
        //Implementamos los metodos del controlador
        userImagePicker.delegate = self //Los metodos que vayamos a desarrollar los manejara el ViewController
        userImagePicker.sourceType = .photoLibrary //Cual va a ser mi fuente
        userImagePicker.mediaTypes = ["public.image"] //Arreglo de cadenas de los posibles medios a escoger
        present(userImagePicker, animated: true, completion: nil)
    }
    
    func uploadImageFirebase(imageData: Data){
        
    }
}

extension ViewController: UIImagePickerControllerDelegate{
    func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) {
        if let userImage = info[UIImagePickerController.InfoKey.originalImage] as? UIImage, let optimizedImageData = userImage.jpegData(compressionQuality: 0.6){
            uploadImageFirebase(imageData: optimizedImageData)
        }
        picker.dismiss(animated: true, completion: nil)
        //optimizedImageData de la imagen que acabo de escoger vamos a comprimirla a la calidad del 60%
    }
}

extension ViewController: UINavigationControllerDelegate{
    
}
</pre>
**Paso 11.** Creamos nuestra variable para conexión a la base de datos y completamos la funcion para subir la imagen<br> 
<pre>

import Firebase
import CoreServices
import FirebaseUI
.
.
.
class ViewController: UIViewController{

    @IBOutlet var userImageView: UIImageView!
    
    let storage = Storage.storage()
.
.
.
    func uploadImageFirebase(imageData: Data){
        let storageRef = storage.reference()
        let imageRef = storageRef.child("images").child("profile").child("userProfile.jpg")
        
        //Le decimos que tipo de información queremos subir
        let uploadMetaData = StorageMetadata()
        uploadMetaData.contentType = "image/jpeg"
        
        //MEtodo para subir la información
        imageRef.putData(imageData,metadata: uploadMetaData){
            (metadata,error) in
            if let error = error{
                print("Error \(error.localizedDescription) ")
            }else{
                print("Image metadata: \(String(describing: metadata))")
            }
        }
    }
.
.
.
}
</pre>
**Paso 12.** Ejecutamos la app para subir una imagen, sin embargo solo veremos en la consola como subio<br> 
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/7%20subioimagen.png)<br> 
**Paso 13.** Creamos la función para descargar el archivo y ponerlo en el imageView. Tambien definimos una imagen para el [placeholder](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/notfound.jpeg) en caso de que no encuentre la imagen<br> 
<pre>
class ViewController: UIViewController{
.
.
.

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        downloadImageFirebase()
    }

.
.
.

    func downloadImageFirebase(){
        let storageRef = storage.reference()
        let imageDowmloadRef = storageRef.child("images/profile/userProfile.jpg")
        let placeHolderImage = UIImage(named: "notfound")
        
        userImageView.sd_setImage(with: imageDowmloadRef,placeholderImage: placeHolderImage)
        
        imageDowmloadRef.downloadURL { (url, error) in
            if let error=error{
                print("Error \(error.localizedDescription) ")
            }else{
                print("URL: \(String(describing: url))")
            }
        }
    }
}
</pre>
**Paso 14.** Ejecutamos la app <br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/8%20ejecutar%202.png)![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/9%20ejecutar%202b.png)<br>
**Paso 15.**  Agregamos un collectionView en nuestro Main.storyboard<br>
**Paso 16.**  Agregamos un identifier a nuestra celda del collectionView<br>
**Paso 17.**  Agregamos el dataSource y el delegate a nuestro ViewController.swift<br>
**Paso 18.**  Agregamos un extension a nuestro ViewController.swift
<pre>
extension ViewController: UICollectionViewDataSource{
    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return 3
    }
    
    func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "celda", for: indexPath)
        cell.backgroundColor = .purple
        return cell
    }
    
}

extension ViewController: UICollectionViewDelegate{
    
}
</pre>
**Paso 19.** Ejecutamos nuestra app y deben pintarse 3 cuadritos<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/10%20cuadritos.png)<br>
**Paso 20.** Hacemos un nuevo archivo de Cocoa Touch imageCollectionViewCell abilitando el XIB file<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/11%20crear%20clase.png)
**Paso 21.** Agregamos el identifier `imageCellXIB` a nuestra celda en el archivo XIB 
**Paso 22.** Agregamos un label a la celda para verificar que se estará mostrando
**Paso 23.** Agregamos la celda a nuestro ViewController.swif
<pre>
.
.
.

class ViewController: UIViewController{
.
.
.
    @IBOutlet var collection: UICollectionView!
.
.
.
    override func viewDidLoad() {
        super.viewDidLoad()
        let nib = UINib.init(nibName: "imageCollectionViewCell", bundle: nil)
        collection.register(nib, forCellWithReuseIdentifier: "imageCellXIB")
        downloadImageFirebase()
    }
.
.
.
}

.
.
.
extension ViewController: UICollectionViewDataSource{
    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return 3
    }
    
    func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "imageCellXIB", for: indexPath) as! imageCollectionViewCell
        cell.backgroundColor = .purple
        
        return cell
    }
    
}
</pre>
**Paso 24.** Ejecutamos la app<br>
![](https://github.com/mglacayo07/swift/blob/main/imagenes/Clase%2016/12%20ejecutar.png) 