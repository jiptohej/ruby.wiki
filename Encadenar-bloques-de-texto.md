@torre
El encadenamiento de bloques de texto mediante digest, permite disponer de los bloques para su posterior tratamiento de forma sencilla; cosa que no ocurre cuando el encadenamiento se realiza mediante documentos pdf.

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
