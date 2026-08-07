

# Godehashed
Una herramienta de Go que utiliza la API de dehashed.com para buscar activos comprometidos. Los resultados pueden compilarse luego en un archivo CSV para su análisis posterior.

## Captura de pantalla

![](screenshot.jpg)

## API de Dehashed

Debe proporcionar una clave API a la herramienta. Consulte apikey_template.txt para ver un ejemplo.

## Instalación

Para instalar la herramienta en la línea de comandos, ejecute el siguiente comando. Su $GOPATH debe estar ya configurado.

```go get https://github.com/an00byss/godehashed```

## Uso
./godehashed -s email -i apikey.txt -e SOMEDOMAIN -o leaks.csv

```
Godehashed Usage():
-e string  
Correo electrónico que estamos buscando  
-i string  
Nombre de la clave API a importar.  
-n string  
Nombre que estamos buscando.  
-o string  
Nombre del archivo de salida, se generará en formato CSV.  
-p int  
Número de teléfono que estamos buscando  
-s string  
Especifique qué estamos buscando: "name", "email", "phone", "username" o "list". Luego agregue la bandera correspondiente.  
-u string  
Nombre de usuario que estamos buscando
-l list  
Buscar una lista de correos electrónicos.
```

|       Término de búsqueda         |Ejemplos                         |
|----------------|-------------------------------|
|Correo electrónico|`godehashed -s email -i apikey.txt -e SOMEDOMAIN.com -o leaks.csv`            |
|Lista          |`godehashed -s list -e email -i apikey.txt -l list.txt -o leaks.csv`|
|Nombre de usuario          |`godehashed -s username -i apikey.txt -u USERNAME -o leaks.csv`            |
|Nombre          |`godehashed -s name -i apikey.txt -n "Name" -o leaks.csv`|
|Teléfono          |`godehashed -s phone -i apikey.txt -p "phonenumber" -o leaks.csv`|

## Aviso

```
[!] Descargo de responsabilidad legal: El uso de godehashed para atacar
objetivos sin consentimiento previo mutuo es ilegal. Es responsabilidad
del usuario final cumplir con todas las leyes locales, estatales y federales aplicables. Los desarrolladores no
asumen ninguna responsabilidad y no se hacen responsables por cualquier mal uso o daño causado.
```
