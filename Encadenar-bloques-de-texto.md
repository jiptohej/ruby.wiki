# Encadenamiento de ficheros de texto
1. Los ficheros son almacenados en caracteres en codificación establecida
1. Cada fichero representa un bloque
1. Cada fichero almacena:
   1. El número de bloque
   1. El digest del bloque anterior
   1. Los datos o información 
   1. El número de cálculos habidos en la obtención del bloque
## Ejemplo de bloque
```
bloque 13:digest bloque anterior:ac896f1f4cbb939d8beb1ad30f8e2877984084fbc34c97de5d53697e7edcd36c
11 c
21 c
 3 c
 5 c
iteraciones: 24
```

Dado que cada uno de los bloques está caracterizado por un tamaño (que puede observarse en el bloque **que le sigue**)

El encadenamiento de bloques de texto **mediante digest**, permite disponer de los bloques para su posterior tratamiento de forma sencilla; cosa que no ocurre cuando el encadenamiento se realiza mediante documentos pdf; ya que este último es de tratamiento más complicado que el tratamiento de un fichero de texto.

## Generación de un bloque
A continuación se muestra la función que genera un bloque; por ejemplo el fichero **bloque/13** al que se le suministran los argumentos:
* nr_bloque (13)
* md5_anterior (ac896f1f4cbb939d8beb1ad30f8e2877984084fbc34c97de5d53697e7edcd36c
* datos (**11 c** \n** 21 c** \n **3 c** \n **5 c** \n)

```ruby
   def genBlock (nr_bloque, md5_anterior, datos)
      md5 = Digest::MD5.new
      pista = 0
      loop do
         pista += 1
         mensaje = "bloque "
         mensaje += nr_bloque.to_s
         mensaje +=  ":digest bloque anterior:"  + md5_anterior + "\n"
         mensaje += datos
         mensaje += "iteraciones: "
         mensaje += pista.to_s
         mensaje += "\n"

         # crear un fichero con  el mensaje y de nombre #{nr_bloque} 
         File.open("bloque/#{nr_bloque.to_s}", "w") do |f|
                      f.write("#{mensaje}")
         end
         sha256 = Digest::SHA256.file "bloque/#{nr_bloque.to_s}"
         md5sum = sha256.hexdigest

         car = md5sum[0]
         if car == 'a'
                 h = [ md5sum.to_s, mensaje ]
         end
         return h  if car == 'a'
      end
   end



```
