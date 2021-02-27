# Colecciones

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
</pre>